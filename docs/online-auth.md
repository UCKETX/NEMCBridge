# 正版验证转发（`online-mode=true`）接入指南

NEMCBridge 支持后端游戏服务端保持 `online-mode=true`，同时兼容：

- **国际版正版玩家**：继续走微软官方 OIDC 公钥验证，不受任何影响；
- **网易版玩家**：由 NEMCBridge 使用本机 `oidc-signing-key.pem` 签发标准 Bedrock RS256 OIDC Token（包含 `iss`、`aud`、`sub`、`xid`、`xname`、`cpk`、`mid`、`pfid`、`cpid`、`leguuid`）。

> **安全原则**：`oidc-signing-key.pem` 是签名私钥，**永远只留在 NEMCBridge 本机**；需要复制到游戏服或反代机器的只有公钥文件 `jwks.json`。

---

## 一、在 NEMCBridge 控制台一键生成配置（推荐）

1. 打开 NEMCBridge 控制台，在目标国际服配置中勾选 **「正版联合签发（online-mode=true）」** 并保存（数据目录会自动生成私钥 `oidc-signing-key.pem` 与公钥 `jwks.json`）。
2. 点击左侧导航栏的 **「正版验证」** 页面：
   - 选择游戏服的 **操作系统（Linux / Windows / macOS）**、**服务端类型（原版 BDS / Java / 已有 Nginx）** 和 **部署位置（同机 / 独立反代机）**；
   - 点击 **「生成一键安装命令」**（15 分钟有效，可直接粘贴到游戏服终端一键执行，脚本已自动内置本机公钥 `jwks.json`，无需手动传文件），或点击 **「下载离线单文件脚本」** 拷到游戏服运行；
   - 页面会同步给出对应平台的**游戏服务端启动命令**和**一键卸载还原命令**。

> **安全原则**：`oidc-signing-key.pem` 是签名私钥，**永远只留在 NEMCBridge 本机**；生成的脚本与下载接口仅包含公钥 `jwks.json`。

---

## 二、离线使用仓库脚本（Linux / Windows / macOS）

仓库已提供独立脚本（无需修改 NEMCBridge，也无需手动敲 OpenSSL / Nginx / keytool 命令），支持：
- 自动生成带**单域名 `nameConstraints` 约束**的本地 CA（仅允许签发 `authorization.franchise.minecraft-services.net`），签发后**立即销毁 CA 私钥**；
- 自动绕过 `hosts` 合并微软官方公钥与本地 `jwks.json`；
- 内置轻量 HTTPS 反代（`serve` / `-Action Serve`，免装 Nginx，支持热重载 `jwks.json`）；
- 一键生成 Nginx 配置、Java `custom-cacerts`，以及 `uninstall` 一键清理。

### Linux（[`scripts/online-auth/setup-linux.sh`](../scripts/online-auth/setup-linux.sh)，默认 18443 端口，免 root / 免占 443 / 免改 hosts）

```bash
chmod +x scripts/online-auth/setup-linux.sh

# 1) 一键初始化并启动内置 HTTP CONNECT 代理（默认 127.0.0.1:18443；Java 服务端可加 --java-cacerts）
./scripts/online-auth/setup-linux.sh setup --jwks /path/to/jwks.json

# 2) 启动游戏服务端（原版 BDS / Dragonfly，不改系统全局 CA）：
HTTPS_PROXY="http://127.0.0.1:18443" SSL_CERT_FILE="./oidc-proxy/ca-bundle.pem" ./bedrock_server

# Java 服务端（Geyser / WaterdogPE / Nukkit）：
java -Dhttps.proxyHost=127.0.0.1 -Dhttps.proxyPort=18443 \
     -Djavax.net.ssl.trustStore="./oidc-proxy/custom-cacerts" \
     -Djavax.net.ssl.trustStorePassword=changeit -jar server.jar

# 需要清理时：
./scripts/online-auth/setup-linux.sh uninstall && rm -rf ./oidc-proxy
```

### Windows（[`scripts/online-auth/setup-windows.ps1`](../scripts/online-auth/setup-windows.ps1)，零外部依赖，默认 18443 端口）

```powershell
# 1) 一键初始化并启动代理（默认 127.0.0.1:18443，不占 443、不改 hosts；
#    原版 BDS 需管理员 PowerShell，退出时自动恢复 WinHTTP；Java 服务端加 -JavaCacerts 免管理员）
.\scripts\online-auth\setup-windows.ps1 -Action Setup -Jwks .\jwks.json

# 2) 原版 BDS 直接启动 bedrock_server.exe；Java 服务端加代理与 trustStore 参数即可

# 需要清理时：
.\scripts\online-auth\setup-windows.ps1 -Action Uninstall
```

### macOS（[`scripts/online-auth/setup-macos.sh`](../scripts/online-auth/setup-macos.sh)，默认 18443 端口，免 sudo）

```bash
chmod +x scripts/online-auth/setup-macos.sh

# 1) 一键初始化并启动代理（默认 127.0.0.1:18443；Java 服务端可加 --java-cacerts）
./scripts/online-auth/setup-macos.sh setup --jwks /path/to/jwks.json

# 2) 启动服务端：
HTTPS_PROXY="http://127.0.0.1:18443" SSL_CERT_FILE="./oidc-proxy/ca-bundle.pem" ./server
```

---

## 三、手动配置参考（原版 BDS / Geyser / WaterdogPE / Dragonfly / Nukkit）

所有开启 `online-mode=true` 的现代基岩版服务端都会向微软 OIDC 服务拉取验签公钥：

- 发现文档：`https://authorization.franchise.minecraft-services.net/.well-known/openid-configuration`
- 公钥列表：`https://authorization.franchise.minecraft-services.net/.well-known/keys`

无需修改服务端程序或安装插件，只需由服主自建一套仅针对该域名的 HTTPS 反代与本地 CA：将 `/.well-known/keys` 合并微软官方公钥与 NEMCBridge 的 `jwks.json` 后返回，其余路径透传给微软官方服务。

> 反代可以部署在游戏服本机（`hosts` 指向 `127.0.0.1`），也可以部署在单独一台机器上供多台游戏服共用（游戏服 `hosts` 指向反代机 IP，并建议防火墙仅放行游戏服来源 IP 访问 443 端口）。

### 第 1 步：用 OpenSSL 生成带「单域名白名单约束」的自签 CA 与站点证书

使用 RFC 5280 `nameConstraints` 将本地 CA **强制锁定只允许签发 `authorization.franchise.minecraft-services.net` 这一个域名**，即使导入系统证书库也不会影响其他任何网站；签发完服务端证书后可直接删除 `ca.key`。

```bash
mkdir -p jwks-certs && cd jwks-certs

# 1) 生成仅限单个域名的本地 CA 配置文件
cat > ca.cnf <<'EOF'
[req]
distinguished_name = dn
x509_extensions = v3_ca
prompt = no

[dn]
CN = Minecraft Local OIDC JWKS CA

[v3_ca]
basicConstraints = critical, CA:TRUE, pathlen:0
keyUsage = critical, keyCertSign, cRLSign
nameConstraints = critical, permitted;DNS:authorization.franchise.minecraft-services.net
EOF

# 2) 生成 CA 私钥与根证书
openssl ecparam -name prime256v1 -genkey -noout -out ca.key
openssl req -new -x509 -days 3650 -key ca.key -out ca.crt -config ca.cnf

# 3) 生成 authorization.franchise.minecraft-services.net 的服务端证书
cat > server.cnf <<'EOF'
[req]
distinguished_name = dn
prompt = no

[dn]
CN = authorization.franchise.minecraft-services.net

[ext]
subjectAltName = DNS:authorization.franchise.minecraft-services.net
keyUsage = critical, digitalSignature
extendedKeyUsage = serverAuth
EOF

openssl ecparam -name prime256v1 -genkey -noout -out server.key
openssl req -new -key server.key -out server.csr -config server.cnf
openssl x509 -req -in server.csr -CA ca.crt -CAkey ca.key -CAcreateserial \
  -out server.crt -days 825 -extfile server.cnf -extensions ext

# 4)（强烈建议）签发完成后销毁 CA 私钥，防止再签出其他证书
rm -f ca.key ca.srl server.csr
```

### 第 2 步：合并公钥列表并配置 HTTPS 反向代理

1. **定期拉取微软官方公钥并与 `jwks.json` 合并**（建议用 cron 每 1~6 小时刷新一次，以跟进微软官方公钥轮换）：
   ```bash
   # 注意：若当前机器已改 hosts 指向本机，请通过公网 DNS 解析微软真实 IP 并传给 curl --resolve，避免回环
   MS_IP="$(dig +short @223.5.5.5 authorization.franchise.minecraft-services.net A | grep -E '^[0-9.]+$' | head -n1)"
   curl -fsSL --resolve "authorization.franchise.minecraft-services.net:443:${MS_IP}" \
     https://authorization.franchise.minecraft-services.net/.well-known/keys \
     | jq --slurpfile local /path/to/jwks.json '.keys += $local[0].keys' \
     > /var/www/oidc/keys.json.tmp && mv /var/www/oidc/keys.json.tmp /var/www/oidc/keys.json
   ```
   > 也可以使用 OpenResty / Caddy / 自写反代在请求到达时实时请求上游并合并，无需定时脚本。

2. **Nginx 参考配置**（使用外部 DNS `resolver` 绕过本机 `/etc/hosts`，避免透传回环）：
   ```nginx
   server {
       listen 443 ssl;
       server_name authorization.franchise.minecraft-services.net;

       ssl_certificate     /path/to/jwks-certs/server.crt;
       ssl_certificate_key /path/to/jwks-certs/server.key;

       # 返回合并后的公钥列表（微软官方公钥 + NEMCBridge 公钥）
       location = /.well-known/keys {
           default_type application/json;
           alias /var/www/oidc/keys.json;
       }

       # 其余路径（如 /.well-known/openid-configuration）透传给微软真实上游
       location / {
           resolver 223.5.5.5 8.8.8.8 valid=300s ipv6=off;
           set $ms_auth "https://authorization.franchise.minecraft-services.net";
           proxy_pass $ms_auth$request_uri;
           proxy_ssl_server_name on;
           proxy_set_header Host authorization.franchise.minecraft-services.net;
       }
   }
   ```

### 第 3 步：在游戏服机器配置 `hosts`

在游戏服所在机器的 `hosts` 文件添加一行：

```text
<反代机器IP，本机填127.0.0.1> authorization.franchise.minecraft-services.net
```

- Linux：`/etc/hosts`
- Windows：`C:\Windows\System32\drivers\etc\hosts`

### 第 4 步：让游戏服信任 `ca.crt`（按服务端类型选一种）

#### Linux 原版 BDS / Dragonfly（仅影响单个进程，不改系统全局）

```bash
# 将系统根证书与 ca.crt 合并
cat /etc/ssl/certs/ca-certificates.crt /path/to/jwks-certs/ca.crt > /path/to/jwks-certs/ca-bundle.pem

# 启动服务端时通过环境变量指定
SSL_CERT_FILE="/path/to/jwks-certs/ca-bundle.pem" ./bedrock_server
```

#### Windows 原版 BDS

Windows 原版 BDS 使用系统 WinHTTP / Schannel 证书库，不识别 `SSL_CERT_FILE`。由于第 1 步已为 `ca.crt` 加上单域名 `nameConstraints` 且销毁了 `ca.key`，可安全导入受信任根证书（管理员 PowerShell 执行一次）：

```powershell
Import-Certificate -FilePath "C:\path\to\jwks-certs\ca.crt" -CertStoreLocation Cert:\LocalMachine\Root
```

#### Java 服务端（Geyser / WaterdogPE / Nukkit / PowerNukkitX，不改系统全局）

```bash
# 1. 复制一份 JDK 默认 truststore（Windows 路径为 %JAVA_HOME%\lib\security\cacerts）
cp "$JAVA_HOME/lib/security/cacerts" ./custom-cacerts

# 2. 导入 ca.crt
keytool -importcert -alias nemcbridge-jwks \
  -file /path/to/jwks-certs/ca.crt \
  -keystore ./custom-cacerts -storepass changeit -noprompt

# 3. 启动参数指定该 truststore
java -Djavax.net.ssl.trustStore=./custom-cacerts \
     -Djavax.net.ssl.trustStorePassword=changeit \
     -jar geyser.jar
```

---

## 四、服务端插件 / 模组原生双签发源接入规范（免 CA / 免 hosts）

如果服务端支持插件或模组（如 LeviLamina、Geyser、WaterdogPE、Nukkit、Dragonfly 等），开发者也可以直接在服务端实现双签发源验签，无需配置反代、CA 证书或 `hosts`：

1. 加载 NEMCBridge 导出的 `jwks.json`（标准 RSA `RS256` JWKS，包含 `kid` / `n` / `e`）。
2. 当客户端登录包为 `AuthenticationType = 0`（OIDC Token）时：
   - 先按 JWT Header 的 `kid` 使用微软官方 JWKS 验签；
   - 若微软官方 JWKS 中无对应 `kid`，再在本地 `jwks.json` 中按 `kid` 匹配公钥，验证 `RS256` 签名、`nbf` / `exp` 时间窗，以及：
     - `iss` = `"https://authorization.franchise.minecraft-services.net/"`
     - `aud` = `"api://auth-minecraft-services/multiplayer"`
3. 验签通过后，直接读取标准 claims：
   - `xid`：网易确定性数值 XUID
   - `xname`：玩家显示名
   - `cpk`：会话 ECDSA P-384 公钥（用于校验皮肤 JWT 与客户端握手加密）
   - `sub` / `mid` / `pfid` / `cpid`：16 位大写十六进制 PlayFabId
   - `leguuid`：玩家 UUID
