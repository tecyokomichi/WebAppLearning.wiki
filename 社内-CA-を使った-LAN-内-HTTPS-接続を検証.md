# 社内 CA を使った LAN 内 HTTPS 接続を検証
  
<img width="800" alt="gk-ay証明書" src="https://github.com/user-attachments/assets/e56950df-1b5d-44ac-b3e5-3e24b375333d" />
  
## きっかけ
  
- q_nine の開発  
    - https://github.com/tecowl/q_nine/issues/49
    - https://github.com/tecowl/q_nine/issues/50
    - https://github.com/tecowl/q_nine/issues/58
- 
  
## なぜ社外公開経路を社内利用に兼用すべきでないのか  

### 「外部公開経路があるなら内部利用もそれでいいのでは？」という考えについて

#### 経路の信頼レベルが異なる
- HTTPS 通信＝暗号化は保証されるが、「どの経路を通るか」「誰から到達できるか」は別問題。
- 社外公開サーバーは常時攻撃対象になるため、内部利用まで同じ経路に乗せるのは避けるべき。
- 内部経路を分けるのは暗号化強度の問題ではなく、攻撃面・障害影響範囲の分離が目的。

## なぜ内部システムでも HTTPS が必要か
  
「社内 LAN だから HTTP でも安全」という考えは、近年通用しなくなっている。  
社内ネットワークでも、HTTP 通信には数多くのリスクが存在し、HTTPS 化の必要性が強く求められるようになっている。  
  
### なぜ社内でも HTTP は危険？

- HTTP は通信内容が暗号化されず、そのままネットワークを流れる。
- 社内でも同じセグメントにいる第三者や悪意ある攻撃者に内容を盗み見られる・改ざんされる可能性がある。
- テレワークやVPN経由など、「社外から社内に入れる環境」では、よりリスクが高まる。
- 外部脅威が社内ネットワークに直接入ってくることも想定する必要あり。
- 現代の主要ブラウザ（Chrome や Edge）は「HTTPS by default」を推奨しており、社内システムであっても HTTP 通信では警告を表示する。
- ユーザーも安全性に疑問を持つ傾向が強まってきている。
- 
  
### HTTPS 化のメリット
  
- 通信内容が TLS で暗号化され、盗聴や改ざんが事実上不可能になる。
- サーバ証明書でアクセス先の正当性（本物かどうか）が担保され、フィッシングや中間者攻撃（MITM）のリスクを低減。
- 社内向け Web サイトでも、Let’s Encrypt 等の無料証明書やプライベート CA（社内認証機関）などを活用して手軽に HTTPS 化が可能。
- 

### 近年の動向

- もはや「社内だから大丈夫」という認識は危険視されており、社内環境においてもネットワーク保護や HTTPS 化は常識。
- セキュリティリスクは「物理的に建物の中にある」からゼロ、ではなく、内部脅威や設計ミス・踏み台攻撃などにも備える必要あり。
- 今後も HTTPS 化の流れは加速し、社内のどんな小規模アプリやシステムでも必須となる。
- 

以上より、「社内 LAN だから HTTP でも安全」という考えは現在では通用しないため、確実に  HTTPS 化することが推奨される。
  
## どうやって？
- コストはなるべくかけたくない  
- 外部公開で検討してる「Let’s Encrypt」を使えば？ → 外部通信が必要、DNS制約あり  
- 内部だけで完結する仕組みが必要  
- 社内 CA の出番  
- 

## 社内 CA とは？（仕組みと役割）
  
- CA（Certification Authority）＝「証明書を発行・署名する信頼の根」。
- 社内 CAは、社内だけで完結する独自の認証局。
- サーバー証明書に「この通信相手は正しい」とお墨付きを与える。
- 

```
┌──────────────────────────────────────────┐
│          社内認証局（Internal CA）         
│  ├─ CA秘密鍵（ca.key）                    
│  ├─ CA証明書（ca.crt）← クライアントに配布   
│  └─ サーバ証明書を署名（server.crt 署名）    
└──────────────────────────────────────────┘
                 │署名
                 ▼
        ┌───────────────────────────┐
        │ サーバー（Nginx / Node.js）
        │  ├─ server.key           
        │  └─ server.crt（署名済み） 
        └───────────────────────────┘
                 ▲
                 │  信頼（クライアント側に CA 証明書を登録）
                 ▼
        ┌─────────────────────────────┐
        │ クライアントPC / ブラウザ 
        │  └─ ca.crt を信頼済み CA に登録 
        └─────────────────────────────┘

```
RootCA → IntermediateCA → ServerCert の階層構造。

- CA が信頼の起点（root）
- サーバー証明書は CA によって署名される
- クライアントは CA の証明書を信頼リストに登録して通信相手を検証する
- 
  
**社内 CA では RootCA も自社で管理。**
  

### Let's Encrypt との比較  
  
| 項目 | Let's Encrypt | 社内 CA |
|----------|------------|------------|
| 発行対象 | 公開ドメイン | LAN 社内ドメイン|
| 有効期間 | 約90日 | 任意（1〜3年） |
| 更新 | 自動 | スクリプト化可 |
| 信頼配布 | 不要（不要、常に信頼） | クライアント配布が必要 |
| 運用コスト | 低 | 初期構築が必要|
  
- Let’s Encryptは自動更新が便利だが、外部DNS必須。
- 社内CAは自由度が高い代わりに「配布と管理」がカギ。
  
**「q_nine の LAN 環境」であれば社内CAで十分賄える。**

## q_nine における HTTPS 構成
 
```
（LAN 内クライアント ⇄ HTTPS ⇄ q_nine サーバ ⇄ 社内 CA）  
┌───────────────────────────┐
│ LAN 内クライアント PC 
│  (ブラウザ + ルート CA 登録済) 
└───────────────────────────┘
          │ HTTPS(443)
          ▼
┌─────────────────────────────────┐
│ q_nine サーバ (Nginx + Node) 
│ /etc/nginx/ssl/qnine.local.crt
└─────────────────────────────────┘
          │ 署名
          ▼
┌───────────────────┐
│ 社内 CA (RootCA) 
│ /home/techno/ca/ 
└───────────────────┘
 ```

## 証明書発行の流れ（OpenSSL）

#### 基本の流れ  
  
**社内 CA ディレクトリ作成**  
```
cd ~
mkdir -p ~/ca/{certs,crl,newcerts,private}
chmod 700 ~/ca/private
touch ~/ca/index.txt
echo 1000 > ~/ca/serial
```
**OpenSSL 設定ファイルを作成**  
```
nano ~/ca/openssl.cnf  
```
  
**openssl.cnf**  
```
[ ca ]
default_ca = CA_default

[ CA_default ]
dir               = ~/ca
database          = $dir/index.txt
new_certs_dir     = $dir/newcerts
certificate       = $dir/certs/ca.crt
serial            = $dir/serial
private_key       = $dir/private/ca.key
default_days      = 825
default_md        = sha256
policy            = policy_loose
x509_extensions   = usr_cert
copy_extensions   = copy

[ policy_loose ]
commonName        = supplied
organizationName  = optional
organizationalUnitName = optional

[ req ]
default_bits        = 4096
distinguished_name  = req_distinguished_name
x509_extensions     = v3_ca

[ req_distinguished_name ]
commonName          = Common Name (eg, server FQDN)
commonName_default  = gk-ay.local

[ v3_ca ]
subjectKeyIdentifier = hash
authorityKeyIdentifier = keyid:always,issuer
basicConstraints = critical, CA:true
keyUsage = critical, digitalSignature, cRLSign, keyCertSign
```
  
**ルート証明書作成**
```
cd ~/ca
openssl genrsa -out private/ca.key 4096
openssl req -x509 -new -nodes -key private/ca.key -sha256 -days 3650 \
  -out certs/ca.crt -subj "/CN=QNine Root CA"
```

**サーバ証明書発行**
- サーバ秘密鍵  
```
openssl genrsa -out private/gk-ay.key 2048
```
    
- 証明書要求（CSR） 作成  
```
openssl req -new -key private/gk-ay.key -out gk-ay.csr -subj "/CN=gk-ay"
```
    
- SAN（Subject Alternative Name）設定ファイルを用意  
```
cat > gk-ay.ext <<EOF
subjectAltName = @alt_names
[alt_names]
DNS.1 = gk-ay
DNS.2 = gk-ay.local
IP.1 = 192.168.0.23
EOF
```
  
- CA で署名してサーバ証明書発行  
```
openssl x509 -req -in gk-ay.csr -CA certs/ca.crt -CAkey private/ca.key \
  -CAcreateserial -out certs/gk-ay.crt -days 825 -sha256 -extfile gk-ay.ext
```
  
**Nginx リバースプロキシ**
```
sudo apt update  
sudo apt install nginx -y
```
  
/etc/nginx/sites-available/gk-ay.conf
```
server {
    listen 443 ssl http2;
    server_name gk-ay gk-ay.local;

    ssl_certificate     /etc/nginx/ssl/gk-ay.crt;
    ssl_certificate_key /etc/nginx/ssl/gk-ay.key;

    # TLS 設定（強い設定）
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_prefer_server_ciphers on;

    # HTTP ヘッダ強化
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    add_header X-Frame-Options SAMEORIGIN;
    add_header X-Content-Type-Options nosniff;

    location / {
        proxy_pass http://127.0.0.1:50504;

        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;   # WebSocket対応
        proxy_set_header Connection "upgrade";    # WebSocket対応

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

# HTTP → HTTPS
server {
    listen 80;
    server_name gk-ay gk-ay.local;
    return 301 https://$host$request_uri;
}
```
  
```
sudo nginx -t
sudo systemctl restart nginx
```
  
**常駐化（systemd） 設定**
- /etc/systemd/system/qnine.service
```
[Unit]
Description=QNine SvelteKit Server
After=network.target

[Service]
ExecStart=/home/techno/.asdf/installs/nodejs/22.14.0/bin/node /home/techno/git/q_nine/build

WorkingDirectory=/home/techno/git/q_nine
Environment=NODE_ENV=production
Environment=PORT=50504
Environment=HOST=0.0.0.0
Environment=DATABASE_URL=mysql://root@127.0.0.1:3306/q_nine_db

Restart=always
User=techno

[Install]
WantedBy=multi-user.target
```
  
反映  
```
sudo systemctl daemon-reload
sudo systemctl enable --now qnine
sudo systemctl status qnine
```
  
**ブラウザから鍵マークが付けば成功**

## クライアントへの信頼ルート配布
  
ルート証明書を各端末に配布し、「信頼されたルート認証局」に登録。
  
## 運用上のポイント
  
- 証明書期限の管理。
- 更新ミスによる「証明書エラー」を防ぐためのチェック手順。
- 新規端末導入時の信頼配布フローをテンプレ化。
- 社内CAキーのバックアップ保管。
- 
  
## 本格運用にむけて
  
- OpenSSL → cfssl や mkcert などのツール利用で効率化。
- 短期証明書＋自動更新スクリプトで Let's Encrypt 並みの快適さへ。
- 自動化
- 

## まとめ
  
- 社内 CA 運用は「内部通信の安全」と「証明書管理の自立化」に直結。
- HTTPS 目的は暗号化だけでなく「信頼の可視化」。
- 適切に運用すれば、LAN 内でも安心・統一的な通信基盤を実現できる。
- 
