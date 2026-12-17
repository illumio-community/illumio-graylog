# Illumio–Graylog Open連携ガイド

[English](README.md) | 日本語

Illumioの通信ログと監査ログを、S3・SQS・Vectorを経由してGraylog Openへ連携します。新しいLinux VMへのGraylog構築、連携設定、受信確認までの手順を説明します。

以下は、IBM Cloud上のRocky Linux 10.2で検証した手順です。Graylog Open / Data Node 7.2.0、MongoDB 7.0系、Vector 0.59.0、Illumio SaaS PCE 26.40.2で受信を確認しました。

手元のPCではPowerShellを使い、SSH接続後はLinuxホストでコマンドを実行します。

この手順は**Graylog Open**向けです。有償のEnterpriseには[AWS S3 Input](https://go2docs.graylog.org/current/getting_in_log_data/aws_s3_input.htm)がありますが、今回はVectorでS3のログを取得・変換し、GELF HTTPでOpenへ送信します。

## 全体の流れ

1台のLinux VMで、Graylog、ログを保存するData Node、設定を保存するMongoDB、S3からログを取り込むVectorを動かします。これらの導入と起動をComposeファイルで揃えるため、Docker Composeを使います。

1. **Illumio・AWS：S3出力を準備する。** サポートへ依頼し、S3にログが届くことを確認します。
2. **手元の端末：構成ファイルを取得し、AWSを設定する。** このリポジトリを`git clone`し、S3の新しいログをSQSへ通知する設定と、VectorがS3・SQSを読むための権限を作ります。
3. **Linux VM：Graylogを構築する。** Dockerを導入し、Graylog・Data Node・MongoDBを起動します。Graylogの管理画面で初回設定とGELF HTTP入力の作成を行います。
4. **Linux VM：Vectorを起動する。** VectorはSQSの通知を受け、S3からログを取得・変換してGraylogへ送ります。
5. **Graylogの画面：受信を確認する。** 通信ログと監査ログの両方を検索します。

リポジトリ内は、用途ごとにファイルを分けています。

| フォルダー | 内容 |
| --- | --- |
| `aws/` | S3通知とSQS・IAMポリシーのテンプレート |
| `graylog/` | Graylog・Data Node・MongoDBのCompose設定 |
| `vector/` | VectorのCompose設定、AWS接続用の環境変数テンプレート、GELFへの変換処理 |
| `tests/` | 変換テストと、合成データを使ったHTTP送信テスト用ファイル |
| `docs/images/` | この手順で使う画面画像 |

## 作業前に用意するもの

- **IllumioサポートにSaaSのS3出力を依頼します。** 案内に従い、Illumioのレプリケーション用IAMロールを許可するバケットポリシーを設定します。S3に`.jsonl.gz`が届くことを確認してから、以下の手順に進みます。
- Git・AWS CLI・ssh・scpが使え、AWS CLIで認証済みのWindows PowerShell。SQSとIAMユーザーを作成し、S3の通知を設定できる権限を使います。
- 新しいLinux VM（x86_64）。今回使った構成は4 vCPU・RAM 16 GB（OS表示15 GiB）・ディスク100 GB。sudo可能なユーザーでSSH接続できること。

依頼時には、バケット名・リージョン・AWSアカウントID、IllumioのOrganization ID・PCEドメインを伝えました。また、案内されたCloudFormationで作成したIAMロール名とExternal IDも共有しました。バケットポリシーに指定するロールARNは、サポートから案内された値を使います。以下は、Illumioログ用に新規作成した専用バケットに通知先を設定する手順です。

AWSのコマンドは同じPowerShell画面で順に実行します。

## 1 構成ファイルを取得する

手元の端末でリポジトリを取得します。続くAWSの設定も、同じ端末で実行します。

```powershell
git clone https://github.com/illumio-community/illumio-graylog.git
cd illumio-graylog
```

## 2 AWSの設定ファイルを作る

リージョン・バケット名・プレフィックスを自分の環境に合わせます。

| 変数 | 入れる値 |
| --- | --- |
| `Region` | S3バケットのリージョン。SQSもここに作成する |
| `Bucket` | Illumioのログが届いているバケット名 |
| `Prefix` | S3のキーの先頭部分。`summaries/`や`auditable/`の直前まで |

```powershell
$Region = 'ap-northeast-1'
$Bucket = 'example-illumio-logs'
$Prefix = 'pce.example.test/org_id=12345/'
$Account = (aws sts get-caller-identity --query Account --output text --no-cli-pager).Trim()
```

JSONテンプレートに値を反映します。キュー属性と権限は、動作した構成の値を同梱ファイルに入れています。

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

## 3 SQSとS3通知を設定する

通知を受けるキューと、処理できなかった通知を残すキューを作成します。S3から通知を送る権限も設定します。

```powershell
aws sqs create-queue --queue-name graylog-illumio-dlq --attributes file://aws-output/dlq-attributes.json --region $Region --no-cli-pager
Start-Sleep -Seconds 2
$QueueUrl = aws sqs create-queue --queue-name graylog-illumio --attributes file://aws-output/queue-attributes.json --region $Region --query QueueUrl --output text --no-cli-pager
Start-Sleep -Seconds 2
aws sqs set-queue-attributes --queue-url $QueueUrl --attributes file://aws-output/queue-policy-attributes.json --region $Region --no-cli-pager
```

S3から作成したキューへ通知するよう設定し、設定結果を確認します。

> **重要：** 以下のコマンドは、**既存のイベント通知がない、新規のIllumioエクスポート専用バケット**に対してのみ実行してください。`put-bucket-notification-configuration`はバケットの通知設定全体を置き換えます。既存の設定に通知先を追加する操作ではありません。

```powershell
Start-Sleep -Seconds 15
aws s3api put-bucket-notification-configuration --bucket $Bucket --expected-bucket-owner $Account --notification-configuration file://aws-output/s3-notification.json --region $Region --no-cli-pager
aws s3api get-bucket-notification-configuration --bucket $Bucket --expected-bucket-owner $Account --region $Region --no-cli-pager
```

最後の出力の`QueueConfigurations`に、`graylog-illumio`のキューARNが表示されれば通知先の設定完了です。

## 4 Vector用のAWS認証情報を作る

S3のログとSQSの通知を読むIAMユーザーを作成します。アクセスキーはPowerShellの変数で受け取り、ユーザープロファイルの`.aws`フォルダーに保存します。

```powershell
aws iam create-user --user-name graylog-illumio-collector --no-cli-pager
aws iam put-user-policy --user-name graylog-illumio-collector --policy-name ReadIllumioS3AndSqs --policy-document file://aws-output/collector-policy.json --no-cli-pager
$Key = aws iam create-access-key --user-name graylog-illumio-collector --output json --no-cli-pager | ConvertFrom-Json
$CredentialFile = Join-Path $env:USERPROFILE '.aws/graylog-illumio.credentials'
New-Item -ItemType Directory -Force (Split-Path $CredentialFile) | Out-Null
$CredentialText = "[default]`naws_access_key_id = $($Key.AccessKey.AccessKeyId)`naws_secret_access_key = $($Key.AccessKey.SecretAccessKey)`n"
[System.IO.File]::WriteAllText($CredentialFile, $CredentialText, $Utf8)
```

## 5 Graylogホストへ構成ファイルを送る

AWSの準備ができたら、Graylogを構築します。手元の端末で`GraylogHost`を新しいVMのSSH接続先に変更し、Composeファイルを送って接続します。

```powershell
$GraylogHost = 'user@graylog.example'
ssh $GraylogHost 'mkdir -p ~/graylog-docker && chmod 700 ~/graylog-docker'
scp graylog/compose.yaml "${GraylogHost}:graylog-docker/compose.yaml"
ssh $GraylogHost
```

## 6 Dockerを入れる

ここからはSSH接続先のGraylogホストで実行します。[Dockerの導入手順](https://docs.rockylinux.org/gemstones/containers/docker/)に沿ってDockerを入れ、Data Nodeに必要なカーネル設定を反映します。

```bash
sudo dnf install -y dnf-plugins-core openssl
sudo dnf config-manager --add-repo https://download.docker.com/linux/rhel/docker-ce.repo
sudo dnf install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker
echo 'vm.max_map_count=262144' | sudo tee /etc/sysctl.d/99-graylog.conf
sudo sysctl -p /etc/sysctl.d/99-graylog.conf
sudo docker compose version
```

## 7 Graylogを起動する

管理者パスワードを16文字以上で入力します。入力は画面に表示されません。GraylogとData Nodeが共通で使うsecretと、パスワードのハッシュを`.env`へ保存します。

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

MongoDB・Data Node・Graylogを起動します。最後のログに初回セットアップ用の一時パスワードが表示されます。まだ表示されなければ、少し待って最後のログ確認コマンドを再実行します。

```bash
sudo docker compose config --quiet
sudo docker compose pull
sudo docker compose up -d
sudo docker compose ps
sudo docker compose logs --tail 100 graylog
```

## 8 初回ログインと受信口の作成

Composeでは、Web画面をVMのループバックアドレスに公開しています。接続方法の一例としてSSHトンネルを使えます。手元のPCで別のPowerShell画面を開き、手順5と同じSSH接続先を指定して実行します。

```powershell
$GraylogHost = 'user@graylog.example'
ssh -N -o ExitOnForwardFailure=yes -L 127.0.0.1:9000:127.0.0.1:9000 $GraylogHost
```

この画面は手順10の受信確認が終わるまで開いたままにします。トンネルは実行中のまま待機します。以降の端末操作は元の画面で続け、手順10の完了後、トンネルの画面で**Ctrl+C**を押して終了します。

手元のブラウザーで[http://localhost:9000](http://localhost:9000)を開き、ユーザー名`admin`と起動ログに表示された一時パスワードでログインします。

### 8.1 CAを作成する

**Create new CA**で、**Organization Name**を`Graylog CA`にし、**Create CA**を押します。

![CAの作成](docs/images/initial-setup-01-create-ca.png)

### 8.2 証明書の自動更新を設定する

**Renewal Policy**は`Automatic`、**Certificate lifetime**は`30 Day(s)`のまま、**Create policy**を押します。

![証明書の自動更新設定](docs/images/initial-setup-02-renewal-policy.png)

### 8.3 Data Nodeへ証明書を配布する

**Provision certificate and continue**を押します。

![Data Nodeへの証明書の配布](docs/images/initial-setup-03-provision.png)

### 8.4 Graylogの起動を再開する

4つの項目が緑のチェックになったら、**Resume startup**を押します。

![初回設定の完了と起動再開](docs/images/initial-setup-04-resume-startup.png)

**Configuration successful**が表示され、Graylogの起動を待つ画面になります。起動すると通常のログイン画面へ切り替わります。

![Graylogの起動待ち](docs/images/initial-setup-05-starting.png)

### 8.5 通常のログイン画面に入る

**Username**に`admin`、**Password**に手順7で設定した管理者パスワードを入力し、**Sign in**を押します。

![通常のログイン画面](docs/images/initial-setup-06-sign-in.png)

### 8.6 GELF HTTP Inputを作成する

**System > Inputs**を開きます。

![SystemメニューからInputsを開く](docs/images/input-01-system-menu.png)

**GELF HTTP**を選び、**Launch new input**を押します。設定画面で次の値を入力します。

![GELF HTTP Inputの作成を開始する](docs/images/input-02-launch.png)

| 設定 | 値 |
| --- | --- |
| Title | `Illumio S3` |
| Global | 有効 |
| Bind address | `0.0.0.0` |
| Port | `12202` |
| Bulk receiving | 有効 |
| Max. HTTP chunk size | `1048576` (1 MiB) |
| TLS | 無効 |
| Authorization Header Name | 空欄 |
| Authorization Header Value | 空欄 |
| Authorization Header Value Secondary | 空欄 |

**Title**に`Illumio S3`、**Port**に`12202`を入力します。[^gelf-port]

![Inputの名前と待ち受けポート](docs/images/input-03-listener.png)

**Enable TLS**はオフ、TLS関連の入力欄は空欄にします。

![TLSをオフにする](docs/images/input-04-tls.png)

**Enable Bulk Receiving**をオン、**Max. HTTP chunk size**を`1048576`にします。**Authorization Header Name**と2つの**Authorization Header Value**は空欄にします。

![Input編集画面でBulkをオン、HTTPサイズを1 MiBに設定](docs/images/input-05-bulk.png)[^input-edit]

![認証ヘッダーの値は空欄](docs/images/input-06-auth.png)

**Launch Input**を押すと、**Input Setup Wizard**が開きます。**Routing**では何も作成・選択せず、**Next**を押します。この手順では**Default Stream**に保存します。

![Default Streamのまま進める](docs/images/input-07-default-stream.png)

**Launch**で**Start Input**を押します。

![Inputを起動する](docs/images/input-08-start.png)

状態が**RUNNING**になれば、受信口の準備は完了です。Vectorは同じDockerネットワークの`http://graylog:12202/gelf`へ送信します。

![InputがRunning、Input Failuresが0になっていることを確認](docs/images/input-09-running.png)

## 9 Vectorを配置して起動する

手順2〜5で使ったローカルPCのPowerShellで、リポジトリのルートに戻り、接続先を反映した`vector/.env`を作成します。次のコマンドで`vector/`と`tests/`のファイルをVM上の同じ`~/illumio-collector/collector/`へ転送するため、以降のコンテナー内の参照パスはこれまでと同じです。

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

ここからはGraylogホストのSSH画面で実行します。認証情報を配置し、Vectorが設定ファイルを読める権限にします。

```bash
sudo install -d -m 700 /etc/illumio-graylog
sudo install -o root -g root -m 600 ~/illumio-collector/aws-credentials /etc/illumio-graylog/aws-credentials
rm ~/illumio-collector/aws-credentials
cd ~/illumio-collector/collector
chmod 755 .
chmod 600 .env
chmod 644 compose.yaml vector.yaml illumio-to-gelf.vrl tests.json smoke-test.json smoke-input.json
```

同じフォルダーで順に実行します。設定検証が成功し、変換テストが11件すべて成功することを確認してから起動します。

```bash
sudo docker compose run --rm vector validate --skip-healthchecks /etc/vector/vector.yaml
sudo docker compose run --rm vector test /etc/vector/vector.yaml /etc/vector/tests.json
sudo docker compose up -d
sudo docker compose ps
```

`docker compose ps`でVectorが起動していることを確認します。

## 10 届いたログを検索する

新しいログがS3に届いたら、Graylogの**Search**でStream選択を空欄、期間を**Last 24 hours**にし、次をそれぞれ検索します。

```text
product:illumio AND illumio_log_type:flow
product:illumio AND illumio_log_type:audit
```

通信ログと監査ログの両方が表示されれば受信を確認できました。ログを開くと、IP、ポート、ポリシー判定、ラベルなどを確認できます。

[^gelf-port]: この例ではGELF HTTP Inputの既定値`12201`を`12202`に変更しています。`12201`のまま使う場合は、`vector/vector.yaml`と`tests/smoke-test.json`の送信先URIを、どちらも`http://graylog:12201/gelf`にします。
[^input-edit]: Bulk設定の画像は編集画面を撮影したため、ボタンが**Update input**になっています。新規作成では**Launch Input**を押します。
