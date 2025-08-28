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
├── example.local.crt
├── example.local.key
├── hoge.local.key
├── hoge.local.key
└── ...
```

- 証明書は 365 日有効の自己署名証明書です。
- サブドメインでも利用できるよう `*.domain.local` の SAN を含めています。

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

### 6. Windows に証明書を登録する

生成した自己署名証明書を Windows のルート証明書ストアに追加すると、ブラウザの警告を回避できます。  

管理者 PowerShell を開き、以下のコマンドを実行してください。

```powershell
certutil -addstore -f "Root" <path>\<作成したCRT>.crt
```

---

## 注意点

- 本証明書は **自己署名証明書** のため、ブラウザでアクセス時に警告が表示される場合があります。  
  信頼できるルート証明書ストアにインポートするか、開発用途に限定して利用してください。
- 本番環境では必ず Let's Encrypt 等の正式な証明書を利用してください。
