# Illumio–Graylog Open Integration Guide

English | [日本語](README.ja.md)

Integrate Illumio traffic and audit logs with Graylog Open through Illumio → S3 → SQS → Vector → Graylog. This guide includes setting up Graylog on a new Linux VM, configuring the integration, and confirming receipt.

The following procedure was validated on Rocky Linux 10.2 running on IBM Cloud. Both log types were received with Graylog Open / Data Node 7.2.0, MongoDB 7.0, Vector 0.59.0 and Illumio SaaS PCE 26.40.2.

Use PowerShell on your local PC, then run the Linux host commands through SSH.

This guide uses **Graylog Open**. Enterprise includes an [AWS S3 Input](https://go2docs.graylog.org/current/getting_in_log_data/aws_s3_input.htm); this example uses Vector to retrieve and transform S3 logs and send them to Open over GELF HTTP.

## Workflow

One Linux VM runs Graylog, Data Node for log storage, MongoDB for configuration storage, and Vector for collecting S3 logs. Docker Compose defines how these services are deployed and started.

1. **Illumio and AWS: prepare S3 export.** Request it through support and confirm that logs arrive in S3.
2. **Local terminal: get the configuration and prepare AWS.** Clone this repository, configure notifications for new S3 logs to SQS, and create the permissions Vector needs to read S3 and SQS.
3. **Linux VM: set up Graylog.** Install Docker and start Graylog, Data Node and MongoDB. Complete the initial setup and create a GELF HTTP input in the Graylog interface.
4. **Linux VM: start Vector.** Vector receives the SQS notifications, retrieves and transforms the S3 logs, and sends them to Graylog.
5. **Graylog interface: verify receipt.** Search for both traffic and audit logs.

The repository separates files by purpose:

| Folder | Contents |
| --- | --- |
| `aws/` | S3 notification and SQS/IAM policy templates |
| `graylog/` | Compose configuration for Graylog, Data Node and MongoDB |
| `vector/` | Vector Compose configuration, AWS environment template and GELF transformation |
| `tests/` | Transformation tests and the synthetic HTTP smoke-test files |
| `docs/images/` | Screenshots used in this walkthrough |

## Before starting

- **Request SaaS S3 export through Illumio support.** Follow their instructions to configure a bucket policy allowing the Illumio replication IAM role. Confirm that `.jsonl.gz` objects arrive in S3 before continuing.
- Windows PowerShell with Git, OpenSSH and an authenticated AWS CLI, with permission to create SQS queues and an IAM user and configure S3 notifications.
- A new Linux VM (x86_64), accessible over SSH with a sudo-capable user. The tested VM has 4 vCPUs, 16 GB RAM (15 GiB reported by the OS) and a 100 GB disk.

For our request, we provided the bucket name, region, AWS account ID, Illumio Organization ID and PCE domain. We also shared the IAM role name and External ID from the CloudFormation setup specified in the support instructions. Use the replication role ARN supplied by support in the bucket policy. The following commands configure notifications on a new bucket dedicated to Illumio logs.

Run the AWS commands in the same PowerShell session, in order.

## 1 Clone the configuration

Clone the repository on your local terminal. Run the following AWS commands on the same terminal.

```powershell
git clone https://github.com/illumio-community/illumio-graylog.git
cd illumio-graylog
```

## 2 Prepare the AWS configuration files

Set the region, bucket name and prefix:

| Variable | Value |
| --- | --- |
| `Region` | The S3 bucket's region; the SQS queues are created here too |
| `Bucket` | The bucket receiving Illumio logs |
| `Prefix` | The object-key prefix up to, but not including, `summaries/` or `auditable/` |

```powershell
$Region = 'ap-northeast-1'
$Bucket = 'example-illumio-logs'
$Prefix = 'pce.example.test/org_id=12345/'
$Account = (aws sts get-caller-identity --query Account --output text --no-cli-pager).Trim()
```

Render the JSON templates. The bundled queue attributes and policies contain the settings used by the working deployment.

```powershell
New-Item -ItemType Directory -Force aws-output | Out-Null
$Utf8 = New-Object System.Text.UTF8Encoding($false)
foreach ($File in Get-ChildItem ./aws/*.json) {
    $Json = [System.IO.File]::ReadAllText($File.FullName)
    $Json = $Json.Replace('111122223333', $Account).Replace('us-east-1', $Region)
    $Json = $Json.Replace('example-illumio-logs', $Bucket)
    $Json = $Json.Replace('pce.example.test/org_id=12345/', $Prefix)
    $Path = Join-Path (Get-Location) ('aws-output/' + $File.Name)
    [System.IO.File]::WriteAllText($Path, $Json, $Utf8)
}
```

## 3 Configure SQS and S3 notifications

Create the notification queue and dead-letter queue, then allow S3 to send notifications:

```powershell
aws sqs create-queue --queue-name graylog-illumio-dlq --attributes file://aws-output/dlq-attributes.json --region $Region --no-cli-pager
Start-Sleep -Seconds 2
$QueueUrl = aws sqs create-queue --queue-name graylog-illumio --attributes file://aws-output/queue-attributes.json --region $Region --query QueueUrl --output text --no-cli-pager
Start-Sleep -Seconds 2
aws sqs set-queue-attributes --queue-url $QueueUrl --attributes file://aws-output/queue-policy-attributes.json --region $Region --no-cli-pager
```

Configure S3 to notify the queue, then verify the saved configuration:

> **Important:** Run the following command only against a **new, dedicated Illumio export bucket with no existing event notifications**. `put-bucket-notification-configuration` replaces the bucket's entire notification configuration; it does not add a destination to the existing configuration.

```powershell
Start-Sleep -Seconds 15
aws s3api put-bucket-notification-configuration --bucket $Bucket --expected-bucket-owner $Account --notification-configuration file://aws-output/s3-notification.json --region $Region --no-cli-pager
aws s3api get-bucket-notification-configuration --bucket $Bucket --expected-bucket-owner $Account --region $Region --no-cli-pager
```

The final output should show the `graylog-illumio` queue ARN under `QueueConfigurations`.

## 4 Create AWS credentials for Vector

Create an IAM user with access to the S3 logs and SQS notifications. Capture its access key in PowerShell and save it under the user's `.aws` folder:

```powershell
aws iam create-user --user-name graylog-illumio-collector --no-cli-pager
aws iam put-user-policy --user-name graylog-illumio-collector --policy-name ReadIllumioS3AndSqs --policy-document file://aws-output/collector-policy.json --no-cli-pager
$Key = aws iam create-access-key --user-name graylog-illumio-collector --output json --no-cli-pager | ConvertFrom-Json
$CredentialFile = Join-Path $env:USERPROFILE '.aws/graylog-illumio.credentials'
New-Item -ItemType Directory -Force (Split-Path $CredentialFile) | Out-Null
$CredentialText = "[default]`naws_access_key_id = $($Key.AccessKey.AccessKeyId)`naws_secret_access_key = $($Key.AccessKey.SecretAccessKey)`n"
[System.IO.File]::WriteAllText($CredentialFile, $CredentialText, $Utf8)
```

## 5 Transfer the Graylog configuration to the host

With AWS ready, set up Graylog. On your local terminal, set `GraylogHost` to the SSH user and address of the new VM, transfer the Compose file and connect.

```powershell
$GraylogHost = 'user@graylog.example'
ssh $GraylogHost 'mkdir -p ~/graylog-docker && chmod 700 ~/graylog-docker'
scp graylog/compose.yaml "${GraylogHost}:graylog-docker/compose.yaml"
ssh $GraylogHost
```

## 6 Install Docker

The SSH session is now on the Graylog host. Follow the [Docker installation commands](https://docs.rockylinux.org/gemstones/containers/docker/) and set the kernel parameter required by Data Node.

```bash
sudo dnf install -y dnf-plugins-core openssl
sudo dnf config-manager --add-repo https://download.docker.com/linux/rhel/docker-ce.repo
sudo dnf install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker
echo 'vm.max_map_count=262144' | sudo tee /etc/sysctl.d/99-graylog.conf
sudo sysctl -p /etc/sysctl.d/99-graylog.conf
sudo docker compose version
```

## 7 Start Graylog

Enter an admin password of at least 16 characters. Input is hidden. Save the shared Graylog / Data Node secret and the password hash to `.env`.

```bash
cd ~/graylog-docker
umask 077
read -r -s -p 'Graylog admin password: ' GRAYLOG_ADMIN_PASSWORD
printf '\n'
printf 'GRAYLOG_PASSWORD_SECRET=%s\nGRAYLOG_ROOT_PASSWORD_SHA2=%s\n' \
  "$(openssl rand -hex 48)" \
  "$(printf '%s' "$GRAYLOG_ADMIN_PASSWORD" | sha256sum | cut -d' ' -f1)" > .env
unset GRAYLOG_ADMIN_PASSWORD
```

Start MongoDB, Data Node and Graylog. The final log output contains the temporary password for the initial setup. If it has not appeared yet, wait briefly and rerun the last command to check the logs.

```bash
sudo docker compose config --quiet
sudo docker compose pull
sudo docker compose up -d
sudo docker compose ps
sudo docker compose logs --tail 100 graylog
```

## 8 Complete first login and create the input

The Compose file exposes the web interface on the VM's loopback address. One way to access it is an SSH tunnel. Open a second PowerShell window on your local PC, set the same SSH destination used in step 5, and run:

```powershell
$GraylogHost = 'user@graylog.example'
ssh -N -o ExitOnForwardFailure=yes -L 127.0.0.1:9000:127.0.0.1:9000 $GraylogHost
```

Leave this window open through the receipt check in step 10. The tunnel runs in the foreground. Continue the remaining terminal commands in the original window; after step 10, press **Ctrl+C** in the tunnel window to close it.

Open [http://localhost:9000](http://localhost:9000) in your local browser and sign in with `admin` and the temporary password shown in the startup logs.

### 8.1 Create the CA

Under **Create new CA**, set **Organization Name** to `Graylog CA` and click **Create CA**.

![Create the CA](docs/images/initial-setup-01-create-ca.png)

### 8.2 Configure automatic certificate renewal

Leave **Renewal Policy** set to `Automatic` and **Certificate lifetime** set to `30 Day(s)`, then click **Create policy**.

![Configure automatic certificate renewal](docs/images/initial-setup-02-renewal-policy.png)

### 8.3 Provision the Data Node certificate

Click **Provision certificate and continue**.

![Provision the Data Node certificate](docs/images/initial-setup-03-provision.png)

### 8.4 Resume Graylog startup

When all four items show green check marks, click **Resume startup**.

![Complete initial configuration and resume startup](docs/images/initial-setup-04-resume-startup.png)

The **Configuration successful** screen appears while Graylog starts. It switches to the normal sign-in screen once the server is ready.

![Wait for Graylog to start](docs/images/initial-setup-05-starting.png)

### 8.5 Sign in to Graylog

Enter `admin` in **Username** and the administrator password you set in step 7 in **Password**, then click **Sign in**.

![Sign in to Graylog](docs/images/initial-setup-06-sign-in.png)

### 8.6 Create the GELF HTTP input

Open **System > Inputs**.

![Open Inputs from the System menu](docs/images/input-01-system-menu.png)

Select **GELF HTTP** and click **Launch new input**, then enter the values below.

![Launch a GELF HTTP input](docs/images/input-02-launch.png)

| Setting | Value |
| --- | --- |
| Title | `Illumio S3` |
| Global | Enabled |
| Bind address | `0.0.0.0` |
| Port | `12202` |
| Bulk receiving | Enabled |
| Max. HTTP chunk size | `1048576` (1 MiB) |
| TLS | Disabled |
| Authorization Header Name | Leave blank |
| Authorization Header Value | Leave blank |
| Authorization Header Value Secondary | Leave blank |

Enter `Illumio S3` in **Title** and `12202` in **Port**.[^gelf-port]

![Input title and listening port](docs/images/input-03-listener.png)

Leave **Enable TLS** unchecked and the TLS fields empty.

![Leave TLS disabled](docs/images/input-04-tls.png)

Enable **Enable Bulk Receiving** and set **Max. HTTP chunk size** to `1048576`. Leave **Authorization Header Name** and both **Authorization Header Value** fields empty.

![Bulk receiving enabled and HTTP size set to 1 MiB in the input editor](docs/images/input-05-bulk.png)[^input-edit]

![Leave authorization header values empty](docs/images/input-06-auth.png)

Click **Launch Input** to open the **Input Setup Wizard**. On **Routing**, do not create or select a stream; click **Next**. This procedure uses the **Default Stream**.

![Continue with the Default Stream](docs/images/input-07-default-stream.png)

On **Launch**, click **Start Input**.

![Start the input](docs/images/input-08-start.png)

Confirm that the input is **RUNNING**. Vector sends to `http://graylog:12202/gelf` on the same Docker network.

![Input running with no input failures](docs/images/input-09-running.png)

## 9 Deploy and start Vector

In the original local PowerShell session used in steps 2–5, return to the repository root and create `vector/.env` with the connection details. The following commands copy files from `vector/` and `tests/` into the same `~/illumio-collector/collector/` folder on the VM, keeping the container paths used below unchanged:

```powershell
$EnvText = [System.IO.File]::ReadAllText((Join-Path (Get-Location) 'vector/env.example'))
$EnvText = $EnvText.Replace('AWS_REGION=us-east-1', "AWS_REGION=$Region")
$EnvText = $EnvText.Replace('https://sqs.us-east-1.amazonaws.com/111122223333/graylog-illumio', $QueueUrl.Trim())
[System.IO.File]::WriteAllText((Join-Path (Get-Location) 'vector/.env'), $EnvText, $Utf8)
ssh $GraylogHost 'mkdir -p ~/illumio-collector/collector && chmod 700 ~/illumio-collector'
scp vector/compose.yaml vector/vector.yaml vector/illumio-to-gelf.vrl tests/tests.json tests/smoke-test.json tests/smoke-input.json vector/.env "${GraylogHost}:illumio-collector/collector/"
scp $CredentialFile "${GraylogHost}:illumio-collector/aws-credentials"
ssh $GraylogHost
```

Run the remaining commands in the Graylog host's SSH session. Install the credentials and set permissions so Vector can read its configuration:

```bash
sudo install -d -m 700 /etc/illumio-graylog
sudo install -o root -g root -m 600 ~/illumio-collector/aws-credentials /etc/illumio-graylog/aws-credentials
rm ~/illumio-collector/aws-credentials
cd ~/illumio-collector/collector
chmod 755 .
chmod 600 .env
chmod 644 compose.yaml vector.yaml illumio-to-gelf.vrl tests.json smoke-test.json smoke-input.json
```

Run each command from the same folder. Confirm successful configuration validation and all eleven passing transformation tests before starting Vector:

```bash
sudo docker compose run --rm vector validate --skip-healthchecks /etc/vector/vector.yaml
sudo docker compose run --rm vector test /etc/vector/vector.yaml /etc/vector/tests.json
sudo docker compose up -d
sudo docker compose ps
```

Check that Vector is running in `docker compose ps`.

## 10 Search the received messages

After a new object arrives in S3, open Graylog **Search**, clear the stream selection, select **Last 24 hours**, and run each query:

```text
product:illumio AND illumio_log_type:flow
product:illumio AND illumio_log_type:audit
```

Seeing both traffic and audit messages confirms receipt. Expand a message to inspect IPs, ports, policy decisions and labels.

[^gelf-port]: This example uses `12202` instead of the GELF HTTP input default of `12201`. You can keep `12201` by setting the destination URI in both `vector/vector.yaml` and `tests/smoke-test.json` to `http://graylog:12201/gelf`.
[^input-edit]: The bulk-settings screenshot was taken on the edit screen, so its button reads **Update input**. For a new input, click **Launch Input**.
