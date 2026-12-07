# Reusable Self-Signed TLS Certificate Guide

Ubuntu / Debian • OpenSSL 3.x • Bash

Service တစ်ခုချင်းစီအတွက် SSL/TLS certificate ထုတ်ရာမှာ command တွေ ပြန်ရေးနေစရာမလိုအောင် reusable script တစ်ခု တည်ဆောက်ထားမယ်။ Nginx, HAProxy, API Server, Database စတဲ့ TLS server တွေအတွက် သုံးနိုင်တယ်။ Certificate ထုတ်တဲ့အပိုင်းက Nginx installation နဲ့ သီးခြားဖြစ်ပြီး service တစ်ခုခုကို install လုပ်ထားဖို့ မလိုပါ။

> ဒီ guide က direct self-signed **server certificate** ထုတ်ဖို့ ဖြစ်ပါတယ်။ Internal Root CA / Intermediate CA တည်ဆောက်တဲ့ guide မဟုတ်ပါ။ Internet-facing production service အတွက် public CA သို့မဟုတ် သက်ဆိုင်ရာ infrastructure က trust လုပ်ထားတဲ့ CA ကို အသုံးပြုပါ။

## 1. Configuration Standard

| Item | Default / Design |
| --- | --- |
| Certificate storage | `/etc/ssl/local-certs/<certificate-name>/` |
| Certificate file | `server.crt` (PEM) |
| Private key file | `server.key` (PEM) |
| Key algorithm | RSA 3072-bit |
| Signature | SHA-256 |
| Validity | 365 days (configurable: 1–3650 days) |
| Identity | DNS / IPv4 / IPv6 Subject Alternative Names (SAN) |
| Certificate purpose | TLS server authentication (`serverAuth`) |
| CA capability | Disabled (`CA:FALSE`) |
| Private key permission | `600`, `root:root` |
| Certificate permission | `644`, `root:root` |
| Existing certificate | Never overwrite automatically |

Directory structure:

```text
/etc/ssl/local-certs/
├── api-dev/
│   ├── server.crt
│   └── server.key
├── database-uat/
│   ├── server.crt
│   └── server.key
└── internal-portal/
    ├── server.crt
    └── server.key
```

Certificate Name က folder name ဖြစ်ပြီး DNS name နဲ့ တူဖို့ မလိုပါ။ Service တစ်ခုချင်းစီအတွက် key pair သီးခြားထုတ်ပါ။

## 2. Prerequisites (One-Time Setup)

```bash
sudo apt update
sudo apt install -y openssl ca-certificates curl
openssl version
```

OpenSSL 3.x နဲ့ Bash 5.x ရှိတဲ့ Ubuntu / Debian system အတွက် ရေးထားပါတယ်။

IP နဲ့ hostname စစ်ချင်ရင်:

```bash
hostname -f
ip -br -4 addr
ip -br -6 addr
```

Certificate ထဲမှာ ထည့်ရမယ့် IP / DNS ဟာ **Client က တကယ်ခေါ်မယ့် TLS endpoint** ဖြစ်ရပါမယ်။ Reverse proxy ရှိရင် client က အသုံးပြုမယ့် domain သို့မဟုတ် VIP ကို ထည့်ပါ။

## 3. Install the Reusable Script (One Time Only)

အောက်က code block တစ်ခုလုံးကို terminal မှာ copy/paste လုပ်ပါ။ Script ကို `/usr/local/sbin/create-self-signed-cert` အဖြစ် သိမ်းပေးပါမယ်။

> Script file ရှိပြီးသားဆိုရင် အောက်က `tee` command က script ကို အစားထိုးမှာ ဖြစ်ပါတယ်။ လက်ရှိ script ကို update လုပ်ချင်မှသာ ပြန် run ပါ။ ထုတ်ထားပြီးသား certificate/key တွေကို script က overwrite မလုပ်ပါ။

```bash
sudo tee /usr/local/sbin/create-self-signed-cert >/dev/null <<'BASH'
#!/usr/bin/env bash
set -euo pipefail
umask 077

BASE_DIR=/etc/ssl/local-certs

fail() {
    printf 'ERROR: %s\n' "$*" >&2
    exit 1
}

[[ $EUID -eq 0 ]] || fail "Run with sudo."
command -v openssl >/dev/null || fail "OpenSSL is not installed."

printf '\n=== Self-Signed TLS Certificate Generator ===\n\n'
read -r -p 'Certificate name (e.g. api-dev): ' NAME
[[ $NAME =~ ^[a-zA-Z0-9][a-zA-Z0-9_-]{0,63}$ ]] ||
    fail "Use 1-64 letters, numbers, hyphens or underscores."

DEST="$BASE_DIR/$NAME"
[[ ! -e $DEST && ! -L $DEST ]] ||
    fail "Already exists: $DEST. Choose a new name."

read -r -p 'DNS names (space-separated, Enter to skip): ' -a DNS_NAMES
read -r -p 'IP addresses (space-separated, Enter to skip): ' -a IP_ADDRS
read -r -p 'Validity in days [365]: ' DAYS
DAYS=${DAYS:-365}
[[ $DAYS =~ ^[1-9][0-9]{0,3}$ ]] && (( DAYS <= 3650 )) ||
    fail "Validity must be 1-3650 days."

SAN_ITEMS=()
DNS_LABEL='[a-zA-Z0-9]([a-zA-Z0-9-]{0,61}[a-zA-Z0-9])?'
DNS_PATTERN="^${DNS_LABEL}(\.${DNS_LABEL})*$"

for DNS in "${DNS_NAMES[@]}"; do
    [[ ${#DNS} -le 253 && $DNS =~ $DNS_PATTERN ]] ||
        fail "Invalid DNS name: $DNS (no URL, port or wildcard)."
    [[ ! $DNS =~ ^[0-9.]+$ ]] ||
        fail "Enter IP addresses in the IP field: $DNS"
    SAN_ITEMS+=("DNS:$DNS")
done

for IP in "${IP_ADDRS[@]}"; do
    [[ $IP =~ ^[0-9a-fA-F:.]+$ ]] ||
        fail "Invalid IP input: $IP (no CIDR, brackets or port)."
    # OpenSSL validates the actual IPv4/IPv6 syntax during generation.
    SAN_ITEMS+=("IP:$IP")
done

(( ${#SAN_ITEMS[@]} > 0 )) || fail "At least one DNS name or IP is required."

CN=${DNS_NAMES[0]:-${IP_ADDRS[0]:-}}
# X.509 Common Name is limited to 64 characters. SAN keeps the full identity.
if (( ${#CN} > 64 )); then CN=$NAME; fi
SAN=$(IFS=,; printf '%s' "${SAN_ITEMS[*]}")

printf '\nCertificate name : %s\nCommon name      : %s\nSAN              : %s\nValidity         : %s days\nOutput           : %s\n' \
    "$NAME" "$CN" "$SAN" "$DAYS" "$DEST"
read -r -p 'Generate certificate? [y/N]: ' CONFIRM
[[ $CONFIRM == y || $CONFIRM == Y ]] || { echo 'Cancelled.'; exit 0; }

install -d -o root -g root -m 0755 "$BASE_DIR"
STAGE=$(mktemp -d "$BASE_DIR/.${NAME}.XXXXXX")
trap 'rm -rf -- "$STAGE"' EXIT

openssl req -x509 -newkey rsa:3072 -sha256 \
    -days "$DAYS" -noenc \
    -keyout "$STAGE/server.key" \
    -out "$STAGE/server.crt" \
    -subj "/CN=$CN" \
    -addext "subjectAltName=$SAN" \
    -addext 'basicConstraints=critical,CA:FALSE' \
    -addext 'keyUsage=critical,digitalSignature,keyEncipherment' \
    -addext 'extendedKeyUsage=serverAuth'

chmod 600 "$STAGE/server.key"
chmod 644 "$STAGE/server.crt"
chown root:root "$STAGE/server.key" "$STAGE/server.crt"

# Verify the certificate and its intended usage.
openssl verify -check_ss_sig -purpose sslserver \
    -CAfile "$STAGE/server.crt" "$STAGE/server.crt"

# Verify all requested DNS and IP identities.
for DNS in "${DNS_NAMES[@]}"; do
    openssl verify -purpose sslserver -verify_hostname "$DNS" \
        -CAfile "$STAGE/server.crt" "$STAGE/server.crt"
done
for IP in "${IP_ADDRS[@]}"; do
    openssl verify -purpose sslserver -verify_ip "$IP" \
        -CAfile "$STAGE/server.crt" "$STAGE/server.crt"
done

# Confirm that the certificate and private key form a matching pair.
CERT_PUB=$(openssl x509 -in "$STAGE/server.crt" -pubkey -noout)
KEY_PUB=$(openssl pkey -in "$STAGE/server.key" -pubout)
[[ $CERT_PUB == "$KEY_PUB" ]] || fail "Certificate/key mismatch."

# Publish only verified files; refuse to overwrite an existing directory.
chmod 755 "$STAGE"
mv -T --no-clobber -- "$STAGE" "$DEST"
[[ ! -e $STAGE ]] || fail "Destination already exists: $DEST"
trap - EXIT

printf '\nSUCCESS\nCertificate: %s/server.crt\nPrivate key: %s/server.key\n\n' "$DEST" "$DEST"
openssl x509 -in "$DEST/server.crt" -noout \
    -subject -issuer -dates -ext subjectAltName -fingerprint -sha256
BASH

sudo chown root:root /usr/local/sbin/create-self-signed-cert
sudo chmod 755 /usr/local/sbin/create-self-signed-cert
sudo bash -n /usr/local/sbin/create-self-signed-cert
```

`bash -n` က output မထွက်ဘဲ exit code `0` ပြန်ရင် shell syntax မှန်ပါတယ်။

## 4. Generate a Certificate (Every Time You Need One)

နောက်တစ်ခါ certificate ထုတ်ချင်ရင် command တစ်ကြောင်းပဲ Run ပါ။

```bash
sudo /usr/local/sbin/create-self-signed-cert
```

### Example A — Domain + IP

```text
Certificate name (e.g. api-dev): api-dev
DNS names (space-separated, Enter to skip): api.example.internal api-alt.example.internal
IP addresses (space-separated, Enter to skip): 192.0.2.10 127.0.0.1
Validity in days [365]: 365
Generate certificate? [y/N]: y
```

> `192.0.2.10` နဲ့ `example.internal` တွေက example အတွက်သာ ဖြစ်ပါတယ်။ ကိုယ်ပိုင် server / VIP / DNS name နဲ့ အစားထိုးပါ။ `127.0.0.1` ကို client က localhost IP နဲ့ TLS ခေါ်မယ်ဆိုမှ ထည့်ပါ။

Result:

```text
SUCCESS
Certificate: /etc/ssl/local-certs/api-dev/server.crt
Private key: /etc/ssl/local-certs/api-dev/server.key
```

### Example B — IP Only

```text
Certificate name (e.g. api-dev): database-uat
DNS names (space-separated, Enter to skip): [Press Enter]
IP addresses (space-separated, Enter to skip): 192.0.2.20
Validity in days [365]: [Press Enter]
Generate certificate? [y/N]: y
```

### Example C — Domain Only

```text
Certificate name (e.g. api-dev): internal-portal
DNS names (space-separated, Enter to skip): portal.example.internal
IP addresses (space-separated, Enter to skip): [Press Enter]
Validity in days [365]: [Press Enter]
Generate certificate? [y/N]: y
```

`[Press Enter]` ဆိုတဲ့စာသားကို မရိုက်ပါနဲ့။ Enter ခေါက်ဖို့ ဆိုလိုတာပါ။ DNS နဲ့ IP နှစ်ခုလုံးကို ချန်ထားလို့ မရပါ။ Multiple values တွေကို space နဲ့ ခွဲထည့်ပါ။ `https://`, `/path`, `:443`, CIDR နဲ့ wildcard DNS တွေ မထည့်ပါနဲ့။

## 5. Certificate Verification

အောက်ပါ example မှာ `api-dev` ကို သုံးထားပါတယ်။ ကိုယ်ထုတ်ထားတဲ့ Certificate Name နဲ့ ပြောင်းပါ။

```bash
CERT_NAME=api-dev
CERT_DIR="/etc/ssl/local-certs/$CERT_NAME"
CERT="$CERT_DIR/server.crt"
KEY="$CERT_DIR/server.key"
```

### 5.1 Check file permissions

```bash
sudo ls -lah "$CERT_DIR"
```

Expected permissions:

```text
-rw-r--r-- root root server.crt
-rw------- root root server.key
```

### 5.2 Check issuer, subject, validity, SAN and fingerprint

```bash
openssl x509 -in "$CERT" -noout \
    -subject -issuer -dates -ext subjectAltName -fingerprint -sha256
```

Expected: Subject / Issuer တူပြီး တကယ်ခေါ်မယ့် domain / IP တွေ SAN ထဲမှာ ပါရမယ်။ Validity date မှန်ရမယ်။

### 5.3 Verify certificate signature and TLS purpose

```bash
openssl verify -check_ss_sig -purpose sslserver -CAfile "$CERT" "$CERT"
```

Expected: `.../server.crt: OK`။ ဒါက certificate ကို explicit trust ပေးပြီး စစ်တာပါ။ OS / browser က အလိုအလျောက် trust ဖြစ်ပြီလို့ မဆိုလိုပါ။

### 5.4 Verify hostname or IP

```bash
openssl verify -purpose sslserver \
    -verify_hostname api.example.internal -CAfile "$CERT" "$CERT"

openssl verify -purpose sslserver \
    -verify_ip 192.0.2.10 -CAfile "$CERT" "$CERT"
```

Expected: `OK`။ မိမိ SAN ထဲထည့်ခဲ့တဲ့ identity ကို အသုံးပြုပါ။ DNS only ဆို DNS command ပဲ လိုပါတယ်။ IP only ဆို IP command ပဲ လိုပါတယ်။

### 5.5 Verify private key matches certificate

```bash
openssl x509 -in "$CERT" -pubkey -noout | sha256sum
sudo openssl pkey -in "$KEY" -pubout | sha256sum
```

Expected: SHA-256 hash နှစ်ခု အတူတူ ဖြစ်ရမယ်။ Private key အကြောင်းအရာကို terminal မှာ မထုတ်ပြပါ။

### 5.6 Check expiry within 30 days

```bash
openssl x509 -in "$CERT" -noout -enddate

if openssl x509 -in "$CERT" -noout -checkend 2592000; then
    echo 'OK: Valid for more than 30 days.'
else
    echo 'WARNING: Expires within 30 days or certificate check failed.'
fi
```

## 6. Use in Services (Later)

Nginx installation လုပ်တဲ့အခါ certificate ထပ်ထုတ်ဖို့ မလိုပါ။ TLS server configuration ထဲမှာ ထုတ်ထားတဲ့ path ကိုပဲ အသုံးပြုပါ။

Example Nginx directives (inside a `server` block):

```nginx
ssl_certificate     /etc/ssl/local-certs/api-dev/server.crt;
ssl_certificate_key /etc/ssl/local-certs/api-dev/server.key;
```

ဒီ guide မှာ Nginx install / configuration / reload မလုပ်ပါ။ Nginx သီးသန့် setup guide နဲ့ ဆက်လုပ်ပါ။ Nginx ကို root master process နဲ့ run တဲ့ ပုံမှန် setup မှာ root-only key ကို ဖတ်နိုင်ပါတယ်။

Docker / PostgreSQL / non-root service တွေမှာ certificate သုံးရင် service-specific owner / group / read-only mount စနစ်ကို သီးသန့်စီစဉ်ပါ။ Root-only key ကို service ဖတ်မရရင် `chmod 777` သို့မဟုတ် `chmod 644` လုပ်ပြီး ဖြေရှင်းတာမျိုး မလုပ်ပါနဲ့။

## 7. Client Trust & HTTPS Test (After Service Setup)

Self-signed certificate သည် OS / browser / application အားလုံးက အလိုအလျောက် trust မလုပ်ပါ။ Client ထံ `server.crt` ကို secure channel ဖြင့် ပေးပြီး fingerprint ကို ယုံကြည်ရတဲ့ channel ကနေ တိုက်စစ်ပါ။ `server.key` ကို client ဆီ မပေးရပါ။

Client ပေါ်မှာ specific certificate ကို trust လုပ်ပြီး HTTPS စစ်နိုင်ပါတယ်။

```bash
curl --cacert ./server.crt https://api.example.internal/
```

DNS record မပြင်ရသေးရင် local test အတွက်:

```bash
curl --cacert ./server.crt \
    --resolve api.example.internal:443:192.0.2.10 \
    https://api.example.internal/
```

IP-only certificate အတွက်:

```bash
curl --cacert ./server.crt https://192.0.2.20/
```

Expected: Certificate verification error မတက်ဘဲ service ဆီမှ HTTP response ရရမယ်။ HTTP application status က service configuration အပေါ် မူတည်ပါတယ်။

`curl -k`, `NODE_TLS_REJECT_UNAUTHORIZED=0` စတဲ့ verification bypass နည်းတွေကို permanent solution အဖြစ် မသုံးပါနဲ့။ Browser / application တချို့မှာ direct self-signed leaf ကို trust လုပ်ဖို့ နည်းလမ်းက ကွာနိုင်ပါတယ်။ Client အများကြီးရှိရင် Internal CA က ပိုစီမံရလွယ်ပါတယ်။

## 8. Renewal / Rotation

Certificate သက်တမ်းတိုးမယ်ဆိုရင် နဂို folder ကို ဖျက်ပြီး ပြန်ထုတ်တာမျိုး မလုပ်ပါနဲ့။ Script က overwrite မလုပ်အောင် ရည်ရွယ်ရေးထားပါတယ်။

1. Script ကို ပြန် run ပါ။
2. Name အသစ် (ဥပမာ `api-dev-v2`) သတ်မှတ်ပြီး လိုအပ်တဲ့ SAN အတိုင်း ထည့်ပါ။
3. Certificate အသစ်ရဲ့ validity, SAN, key match နဲ့ fingerprint စစ်ပါ။
4. Client trust ကို certificate အသစ်အတွက် အရင်ပြင်ပါ (client က လက်ခံနိုင်ရင် old/new နှစ်ခုလုံးကို transition အတွင်း trust ထားပါ)။
5. Service config မှာ certificate / key path နှစ်ခုလုံးကို အသစ်ပြောင်းပြီး config test နဲ့ reload လုပ်ပါ။
6. Client HTTPS verification အောင်မြင်မှ certificate အဟောင်းကို trust list ကနေ ဖယ်ပြီး private key အဟောင်းကို retention policy အတိုင်း လုံခြုံစွာ retire လုပ်ပါ။

> Direct self-signed certificate အသစ်ထုတ်တိုင်း client trust ကို ပြန်စီမံရနိုင်ပါတယ်။ Private key ပေါက်ကြားသွားရင် certificate သက်တမ်းမကုန်သေးလည်း key pair အသစ်ထုတ်ပြီး old certificate trust ကို ဖယ်ရှားပါ။

## 9. Troubleshooting

| Error / Symptom | What to check |
| --- | --- |
| `Already exists` | Certificate Name အသစ် သုံးပါ။ Overwrite မလုပ်ပါ။ |
| `Invalid DNS name` | Domain name ပဲထည့်ပါ။ URL, port, wildcard မပါစေရ။ |
| `bad ip address` | IPv4 / IPv6 syntax စစ်ပါ။ CIDR မပါစေရ။ |
| `self-signed certificate` | Client မှာ certificate ကို explicit trust ပေးထားမထား စစ်ပါ။ |
| `hostname mismatch` / `IP address mismatch` | Client URL နဲ့ SAN ကို တိုက်စစ်ပါ။ |
| `certificate has expired` | Validity နဲ့ system time စစ်ပြီး rotate လုပ်ပါ။ |
| `Permission denied` | Service user / key ownership စစ်ပါ။ Key ကို world-readable မလုပ်ပါနဲ့။ |
| `Connection refused` | TLS service, listening port, proxy config နဲ့ firewall စစ်ပါ။ Certificate ထုတ်ရုံနဲ့ port မဖွင့်ပါ။ |

## 10. Security Checklist

- [ ] Service အတွက် သီးခြား certificate နဲ့ private key ရှိတယ်။
- [ ] DNS / IP SAN တွေ client access နဲ့ ကိုက်ညီတယ်။
- [ ] Certificate signature, validity နဲ့ private key match စစ်ပြီးပြီ။
- [ ] Private key ကို root-only သို့မဟုတ် လိုအပ်တဲ့ service identity အတွက်သာ ဖတ်ခွင့်ပေးထားတယ်။
- [ ] Private key ကို Git, chat, email, shared folder တွေမှာ မတင်ထားဘူး။
- [ ] Client trust ကို secure channel နဲ့ စီမံထားတယ်။ TLS verification မပိတ်ထားဘူး။
- [ ] Expiry date နဲ့ renewal process သတ်မှတ်ထားတယ်။
- [ ] လိုအပ်ရင် encrypted backup / recovery procedure ရှိတယ်။

## 11. References

- [OpenSSL req (3.0)](https://docs.openssl.org/3.0/man1/openssl-req/)
- [OpenSSL X.509 certificate extensions (3.0)](https://docs.openssl.org/3.0/man5/x509v3_config/)
- [OpenSSL verify (3.0)](https://docs.openssl.org/3.0/man1/openssl-verify/)
- [OpenSSL x509 (3.0)](https://docs.openssl.org/3.0/man1/openssl-x509/)

---

**Daily-use command:** `sudo /usr/local/sbin/create-self-signed-cert`

Certificate တွေများလာရင် Internal PKI / Root CA သို့ ပြောင်းပြီး CA trust တစ်ကြိမ်စီမံထားတဲ့ ပုံစံကို အသုံးပြုဖို့ စဉ်းစားပါ။ ဒီ guide က direct self-signed server certificate ထုတ်တဲ့ reusable workflow ကိုသာ အာရုံစိုက်ထားပါတယ်။
