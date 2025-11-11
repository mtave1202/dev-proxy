# 開発用ローカル証明書の自動生成と利用方法

このリポジトリでは、ローカル開発環境で利用する自己署名証明書を自動生成し、  
`nginx-proxy`（jwilder/nginx-proxy）に渡して HTTPS 通信を行う構成を提供します。

---

## ファイル構成

```
.
├── build-certs         # 証明書生成スクリプト（bash）
├── renew-certs         # 証明書更新スクリプト（bash）
├── domains.txt.sample  # 利用するドメイン一覧のサンプル
├── certs/              # 生成された証明書が格納される
│   ├── example.local.crt
│   ├── example.local.key
│   └── ...
└── docker-compose.yml  # nginx-proxy の定義
```

---

## 使い方

### 0. shared-net ネットワークの準備

本リポジトリの `docker-compose.yml` では外部ネットワーク `shared-net` を利用します。  
事前に以下のコマンドでネットワークを作成してください（初回のみ必要です）。

```bash
docker network create shared-net
```

作成済みかどうかを確認するには以下を実行します。

```bash
docker network ls
docker network inspect shared-net
```

`inspect` の結果に `"Containers": {}` が表示されれば、ネットワークは存在しています（まだコンテナが接続されていない状態です）。

---


### 1. ドメイン一覧の定義

`domains.txt.example` をコピーし、 `domains.txt`を作成してください。
`domains.txt` に開発で利用するドメインを列挙してください。  
空行や `#` で始まるコメント行は無視されます。

例:

```
# 使用するローカルドメイン
example.local
hoge.local
fuga.local
```

---

### 2. 証明書の生成

以下のコマンドを実行すると、各ドメイン用の `.crt` と `.key` が `certs/` に出力されます。

```bash
./build-certs
```

生成例:

```
certs/
├── ca.crt              # ローカルCA証明書（システムに信頼させる）
├── ca.key              # ローカルCA秘密鍵（機密情報）
├── example.local.crt
├── example.local.key
├── hoge.local.crt
├── hoge.local.key
└── ...
```

**注意**: `ca.crt`と`ca.key`はnginx-proxyでは使用されません（ドメイン証明書の署名にのみ使用）。  
nginx-proxyは`<domain>.crt`と`<domain>.key`のペアのみを自動検出します。

- 証明書は 365 日有効で、ローカルCA（認証局）によって署名されています。
- サブドメインでも利用できるよう `*.domain.local` の SAN を含めています。
- 初回実行時に `certs/ca.crt`（ローカルCA証明書）が自動生成されます。

---

### 3. nginx-proxy の設定

`docker-compose.yml` で `certs/` ディレクトリを丸ごと `/etc/nginx/certs` にマウントしています。

```yaml
services:
  nginx-proxy:
    image: jwilder/nginx-proxy
    container_name: dev-proxy
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - /var/run/docker.sock:/tmp/docker.sock:ro
      - ./certs:/etc/nginx/certs:ro
    networks:
      - shared-net

networks:
  shared-net:
    external: true
    name: shared-net
```

- nginx-proxy は `/etc/nginx/certs/<name>.crt` と `<name>.key` のペアを自動で利用します。
- 各コンテナには `VIRTUAL_HOST` を設定してください。

例:

```yaml
services:
  app:
    image: myapp
    environment:
      - VIRTUAL_HOST=app.example.local
```

---

### 4. サブドメインでの利用

`build-certs` は `*.domain.local` のワイルドカードを含む証明書を生成します。  
例えば `example.local` の証明書は `app.example.local` や `api.example.local` にも利用できます。

必要に応じて、シンボリックリンクを作成して `*.domain.local.crt/key` の形式で配置することも可能です。

```bash
ln -sf "certs/example.local.crt" "certs/*.example.local.crt"
ln -sf "certs/example.local.key" "certs/*.example.local.key"
```

---

### 5. 証明書の更新

`renew-certs` を使うと、**有効期限が近い証明書だけ自動で再発行**できます。  

#### 手動実行

```bash
./renew-certs
```

- 既存証明書が残り30日未満になると、自動で更新されます。
- `DAYS_BEFORE_RENEW` 環境変数でしきい値を変更できます（デフォルト:30日）。

#### docker 起動時の自動実行

`docker-compose.yml` に以下を追加すると、起動時と定期的に自動更新されます。

```yaml
services:
  certs-init:
    image: alpine:3.20
    working_dir: /work
    volumes:
      - .:/work
    entrypoint: ["/bin/sh", "-c"]
    command: >
      "chmod +x ./renew-certs &&
       ./renew-certs &&
       exit 0"

  certs-watch:
    image: alpine:3.20
    working_dir: /work
    depends_on:
      - nginx-proxy
    volumes:
      - .:/work
      - /var/run/docker.sock:/var/run/docker.sock
    entrypoint: ["/bin/sh", "-c"]
    command: >
      "chmod +x ./renew-certs &&
       while :; do
         OUT=$(./renew-certs -q || true); echo "$OUT";
         echo "$OUT" | grep -q 'Certificates updated' &&
           docker exec dev-proxy nginx -s reload || true;
         sleep 12h;
       done"
    restart: unless-stopped
```

- **certs-init**: 起動時に1回だけ更新を実行  
- **certs-watch**: 稼働中も12時間ごとにチェック＆必要ならnginxリロード  

---

### 6. CA証明書をシステムに信頼させる

生成されたローカルCA証明書（`certs/ca.crt`）をシステムに信頼させることで、  
すべてのドメイン証明書が自動的に信頼され、ブラウザの警告を回避できます。

**重要**: 以前に個別のドメイン証明書（例：`franken.work.local.crt`など）を登録していた場合は、  
先に削除してから新しいCA証明書を登録することを推奨します。

#### Windows の場合

##### 古い証明書の削除（以前に個別証明書を登録していた場合）

1. `certlm.msc`（証明書管理）を開く（管理者権限で実行）
2. 「信頼されたルート証明機関」→「証明書」を展開
3. 以前に登録した個別のドメイン証明書（例：`*.franken.work.local`など）を探す
4. 該当する証明書を右クリック→「削除」

または、PowerShellで削除:
```powershell
# 登録済みの証明書を確認
Get-ChildItem -Path Cert:\LocalMachine\Root | Where-Object { $_.Subject -like "*work.local*" }

# 特定の証明書を削除（サムプリントを指定）
# certutil -delstore "Root" <サムプリント>
```

##### 新しいCA証明書の登録

管理者 PowerShell を開き、以下のコマンドを実行してください。

```powershell
certutil -addstore -f "Root" <path>\certs\ca.crt
```

例:
```powershell
certutil -addstore -f "Root" C:\path\to\dev-proxy\certs\ca.crt
```

##### CA証明書の削除

CA証明書を削除するには、以下のいずれかの方法を使用できます。

**方法1: certlm.msc（証明書管理）を使用**

1. `certlm.msc` を開く（管理者権限で実行）
2. 「信頼されたルート証明機関」→「証明書」を展開
3. 「Local Development CA」または「CN = Local Development CA」という証明書を探す
4. 該当する証明書を右クリック→「削除」

**方法2: PowerShellで削除**

```powershell
# 登録済みのCA証明書を確認
Get-ChildItem -Path Cert:\LocalMachine\Root | Where-Object { $_.Subject -like "*Local Development CA*" }

# サムプリントを取得して削除
$cert = Get-ChildItem -Path Cert:\LocalMachine\Root | Where-Object { $_.Subject -like "*Local Development CA*" }
if ($cert) {
    certutil -delstore "Root" $cert.Thumbprint
}
```

**方法3: certutilで直接削除（サムプリントが分かっている場合）**

```powershell
# サムプリントを確認
certutil -store "Root" | Select-String -Pattern "Local Development CA" -Context 5

# サムプリントを指定して削除
certutil -delstore "Root" <サムプリント>
```

#### Linux / WSL の場合

##### Chrome / Chromium / Edge

1. CA証明書をPEM形式でコピー:
```bash
sudo cp certs/ca.crt /usr/local/share/ca-certificates/local-dev-ca.crt
sudo update-ca-certificates
```

2. ブラウザを再起動してください。

##### Firefox

Firefoxは独自の証明書ストアを使用するため、別途設定が必要です。

1. Firefoxを起動し、`about:preferences#privacy` にアクセス
2. 「証明書」セクションで「証明書を表示」をクリック
3. 「認証局証明書」タブを選択
4. 「インポート」をクリック
5. `certs/ca.crt` を選択してインポート
6. 「この認証局による Web サイトの識別を信頼する」にチェックを入れて「OK」

##### システム全体（推奨）

Debian/Ubuntu系:
```bash
sudo cp certs/ca.crt /usr/local/share/ca-certificates/local-dev-ca.crt
sudo update-ca-certificates
```

RedHat/CentOS系:
```bash
sudo cp certs/ca.crt /etc/pki/ca-trust/source/anchors/local-dev-ca.crt
sudo update-ca-trust
```

macOS:
```bash
sudo security add-trusted-cert -d -r trustRoot -k /Library/Keychains/System.keychain certs/ca.crt
```

---

## 注意点

- 本証明書は **ローカルCAによって署名された証明書** です。  
  初回のみ `certs/ca.crt` をシステムに信頼させることで、すべてのドメイン証明書が自動的に信頼されます。
- 開発用途に限定して利用してください。本番環境では必ず Let's Encrypt 等の正式な証明書を利用してください。
- CA証明書（`ca.crt`）とCA秘密鍵（`ca.key`）は機密情報です。Gitリポジトリにコミットしないよう注意してください。
