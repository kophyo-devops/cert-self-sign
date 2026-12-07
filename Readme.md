# Self-Signed SSL/TLS Certificate — Manual Configuration Guide

> Ubuntu / Debian · OpenSSL · Reusable for any service

## ရည်ရွယ်ချက်

Self-Signed SSL/TLS Certificate ထုတ်ခြင်းကို Nginx Installation နှင့် သီးခြားလုပ်ဆောင်ရန် ဖြစ်ပါသည်။ Nginx ကို Remove သို့မဟုတ် Reinstall လုပ်သည့်အခါ Certificate Directory ကို မဖျက်ထားပါက ရှိပြီးသား Certificate နှင့် Private Key ကို ပြန်လည်အသုံးပြုနိုင်ပါသည်။

မည်သည့် Application၊ API Server သို့မဟုတ် Internal Service အတွက်မဆို Certificate Name၊ Domain Name နှင့် IP Address ကို ပြောင်းလဲသတ်မှတ်၍ ဤ Guide ကို ပြန်သုံးနိုင်ပါသည်။

Script တစ်ခု Install လုပ်ရန် မလိုပါ။ အောက်ပါ Command များကို အစဉ်လိုက် Terminal တစ်ခုတည်းတွင် Run ပါ။

## 1. Certificate Directory Structure

Certificate များကို `/etc/nginx/ssl/` အောက်တွင် မထားဘဲ `/etc/ssl/local-certs/` အောက်တွင် Service တစ်ခုချင်းစီအတွက် Directory ခွဲထားပါမည်။

```text
/etc/ssl/
└── local-certs/
    ├── <certificate-name>/
    │   ├── server.crt
    │   └── server.key
    └── <another-certificate-name>/
        ├── server.crt
        └── server.key
```

| File | Description |
|---|---|
| `server.crt` | SSL/TLS Certificate — Client များထံ Trust အတွက် ဖြန့်ဝေနိုင်သည်။ |
| `server.key` | Private Key — လျှို့ဝှက်ထားရန် လိုအပ်သည်။ |

## 2. OpenSSL Installation

```bash
sudo apt update
sudo apt install openssl -y
```

Version စစ်ပါ။

```bash
openssl version
```

Certificate သိမ်းမည့် Parent Directory ဆောက်ပါ။

```bash
sudo install -d -o root -g root -m 755 /etc/ssl/local-certs
```

## 3. Certificate Name, Domain Name နှင့် Server IP သတ်မှတ်ခြင်း

Server IP Address ကို အရင်စစ်ပါ။

```bash
ip -br -4 addr
```

Certificate ထုတ်မည့် Service အတွက် အောက်ပါ Information များ ထည့်ပါ။

```bash
read -rp "Certificate Name: " CERT_NAME
read -rp "Domain Name: " CERT_DNS
read -rp "Server IP: " CERT_IP
```

ဥပမာ —

| Input | Example |
|---|---|
| Certificate Name | `api-dev` |
| Domain Name | `api.example.internal` |
| Server IP | `192.0.2.10` |

Certificate Name တွင် စာလုံး၊ ဂဏန်း၊ hyphen (`-`) နှင့် underscore (`_`) သာ အသုံးပြုပါ။ Space၊ `/` နှင့် `..` မထည့်ပါနှင့်။ Domain Name တွင် `https://`၊ Port သို့မဟုတ် URL Path မထည့်ပါနှင့်။ Server IP သည် Client က အသုံးပြုမည့် တကယ့် IP ဖြစ်ရပါမည်။ ဥပမာ IP နှင့် Domain ကို တိုက်ရိုက်မသုံးဘဲ မိမိတန်ဖိုးများ ထည့်ပါ။

Certificate Directory ကို သတ်မှတ်ပါ။

```bash
CERT_DIR="/etc/ssl/local-certs/${CERT_NAME}"
```

သတ်မှတ်ထားသော Information များ မှန်ကန်ကြောင်း ပြန်စစ်ပါ။

```bash
echo "Certificate Name: ${CERT_NAME}"
echo "Domain Name: ${CERT_DNS}"
echo "Server IP: ${CERT_IP}"
echo "Certificate Directory: ${CERT_DIR}"
```

Certificate Directory ဆောက်ပါ။

```bash
sudo install -d -o root -g root -m 700 "${CERT_DIR}"
```

```bash
sudo ls -lah "${CERT_DIR}"
```

> **သတိပြုရန်:** `server.crt` သို့မဟုတ် `server.key` ရှိပြီးသားဆိုရင် နောက်အဆင့်ကို မလုပ်သေးပါနှင့်။ Certificate အသစ်ထုတ်ရန် နာမည်အသစ်သတ်မှတ်ပါ၊ သို့မဟုတ် ရှိပြီးသား Certificate နှင့် Key ကို လုံခြုံစွာ Backup လုပ်ပြီး Rotation အဖြစ် ဆောင်ရွက်ပါ။ Shell အသစ်ဖွင့်လျှင် အထက်ပါ Variable များကို ပြန်သတ်မှတ်ရန် လိုပါသည်။

## 4. Self-Signed Certificate ထုတ်ခြင်း

Domain Name နှင့် IP Address နှစ်မျိုးလုံးဖြင့် အသုံးပြုနိုင်ရန် `subjectAltName` (SAN) ထည့်ပြီး Certificate ထုတ်ပါ။

```bash
sudo openssl req -x509 \
    -newkey rsa:3072 \
    -sha256 \
    -days 365 \
    -noenc \
    -keyout "${CERT_DIR}/server.key" \
    -out "${CERT_DIR}/server.crt" \
    -subj "/CN=${CERT_DNS}" \
    -addext "subjectAltName=DNS:${CERT_DNS},DNS:localhost,IP:${CERT_IP},IP:127.0.0.1" \
    -addext "basicConstraints=critical,CA:FALSE" \
    -addext "keyUsage=critical,digitalSignature,keyEncipherment" \
    -addext "extendedKeyUsage=serverAuth"
```

| Configuration | Value |
|---|---|
| Algorithm | RSA |
| Key Size | 3072 bits |
| Signature | SHA-256 |
| Validity | 365 days |
| Certificate Type | Self-Signed X.509 |
| Purpose | TLS Server Authentication |
| Basic Constraints | CA:FALSE |
| SAN | Domain Name, IP Address, localhost, 127.0.0.1 |

Certificate သက်တမ်း ပြောင်းချင်ပါက `-days 365` နေရာတွင် လိုအပ်သည့် ရက်အရေအတွက် ထည့်နိုင်ပါသည်။

`subjectAltName (SAN)` သည် Client က HTTPS ဖြင့် ခေါ်သည့် Domain Name သို့မဟုတ် IP Address နှင့် Certificate Identity ကိုက်ညီကြောင်း စစ်ဆေးရန် အသုံးပြုပါသည်။

`-noenc` သည် Private Key ကို Passphrase မပါဘဲ ထုတ်ပေးခြင်း ဖြစ်သည်။ Service က unattended restart လုပ်နိုင်သော်လည်း Private Key File ကို Permission နှင့် Backup Security ဖြင့် ကာကွယ်ရန် လိုအပ်သည်။

> OpenSSL 1.1.1 တွင် `-noenc` အစား `-nodes` ကို သုံးပါ။ အထက်ပါ Command ကို OpenSSL 3.x အတွက် ရေးထားပါသည်။

### SAN ကို လိုအပ်သလို ပြောင်းသုံးခြင်း (Optional)

အထက်ပါ Command တွင် `-subj` နှင့် `-addext "subjectAltName=..."` အပိုင်းကိုသာ လိုအပ်သလို ပြင်နိုင်ပါသည်။ မသုံးမည့် DNS/IP တန်ဖိုးများကို မထည့်ပါနှင့်။

**Domain Name only**

```bash
-subj "/CN=${CERT_DNS}" \
-addext "subjectAltName=DNS:${CERT_DNS}"
```

**IP Address only**

```bash
-subj "/CN=${CERT_IP}" \
-addext "subjectAltName=IP:${CERT_IP}"
```

**Multiple Domain Names / IP Addresses**

```bash
-subj "/CN=api.example.internal" \
-addext "subjectAltName=DNS:api.example.internal,DNS:api-uat.example.internal,IP:192.0.2.10,IP:192.0.2.11"
```

ဤ Code Blocks များသည် Command အပြည့်အစုံ မဟုတ်ပါ။ အထက်ပါ `openssl req` Command ၏ သက်ဆိုင်ရာ Options နှစ်ခုကို အစားထိုးသုံးရန် ဥပမာများ ဖြစ်ပါသည်။ တခြား Options များကို မပြောင်းဘဲ ထားနိုင်ပါသည်။

## 5. File Permission သတ်မှတ်ခြင်း

Certificate နှင့် Private Key ကို root ပိုင်ဆိုင်မှုဖြင့် သိမ်းဆည်းပါ။

```bash
sudo chown root:root "${CERT_DIR}/server.key"
sudo chown root:root "${CERT_DIR}/server.crt"

sudo chmod 600 "${CERT_DIR}/server.key"
sudo chmod 644 "${CERT_DIR}/server.crt"
sudo chmod 700 "${CERT_DIR}"
```

Permission စစ်ပါ။

```bash
sudo ls -lah "${CERT_DIR}/"
```

Expected Permission (အရေးကြီးသော အပိုင်း) —

```text
-rw-r--r-- root root server.crt
-rw------- root root server.key
```

Directory Permission —

```bash
sudo ls -ld "${CERT_DIR}"
```

```text
drwx------ root root ... <certificate-name>
```

ဤ Permission များသည် root ဖြင့် Certificate ဖတ်နိုင်သော Host-based Nginx ကဲ့သို့ Service အတွက် ဖြစ်ပါသည်။ Non-root Service သို့မဟုတ် Container သို့ တိုက်ရိုက်အသုံးပြုမည်ဆိုလျှင် သက်ဆိုင်ရာ Service Account အတွက်သာ လိုအပ်သည့် Read/Traverse Permission သီးခြားသတ်မှတ်ပါ။ Private Key ကို `644` သို့မဟုတ် `777` မပေးပါနှင့်။

## 6. Certificate Information စစ်ဆေးခြင်း

### 6.1. Certificate Details

```bash
sudo openssl x509 \
    -in "${CERT_DIR}/server.crt" \
    -noout \
    -subject \
    -issuer \
    -dates \
    -ext subjectAltName
```

စစ်ဆေးရန် —

- Subject နှင့် Issuer — Self-Signed ဖြစ်သောကြောင့် တူညီရမည်။
- `notBefore` နှင့် `notAfter` — Certificate သက်တမ်း။
- `X509v3 Subject Alternative Name` — လိုအပ်သော DNS နှင့် IP Address များ ပါရမည်။

### 6.2. Certificate Verification

```bash
sudo openssl verify \
    -check_ss_sig \
    -purpose sslserver \
    -CAfile "${CERT_DIR}/server.crt" \
    "${CERT_DIR}/server.crt"
```

Expected Output —

```text
/etc/ssl/local-certs/<certificate-name>/server.crt: OK
```

### 6.3. Domain Name Verification

```bash
sudo openssl verify \
    -purpose sslserver \
    -verify_hostname "${CERT_DNS}" \
    -CAfile "${CERT_DIR}/server.crt" \
    "${CERT_DIR}/server.crt"
```

### 6.4. IP Address Verification

```bash
sudo openssl verify \
    -purpose sslserver \
    -verify_ip "${CERT_IP}" \
    -CAfile "${CERT_DIR}/server.crt" \
    "${CERT_DIR}/server.crt"
```

Domain/IP Verification တွင် သက်ဆိုင်ရာ SAN ပါဝင်ပါက `OK` ပြရပါမည်။ Domain-only သို့မဟုတ် IP-only Certificate ဖြစ်လျှင် သက်ဆိုင်သည့် Verification ကိုသာ Run ပါ။

### 6.5. Certificate Expiry Check

```bash
sudo openssl x509 \
    -in "${CERT_DIR}/server.crt" \
    -noout -enddate
```

နောက်ရက် 30 အတွင်း Expire ဖြစ်မဖြစ် စစ်ရန် —

```bash
sudo openssl x509 \
    -in "${CERT_DIR}/server.crt" \
    -noout -checkend 2592000
```

## 7. နောက်ပိုင်း Nginx မှာ အသုံးပြုမည့် Path

Nginx Configuration တွင် အောက်ပါအတိုင်း Certificate File နှင့် Private Key File ကို ရည်ညွှန်းနိုင်ပါသည်။

```nginx
ssl_certificate     /etc/ssl/local-certs/<certificate-name>/server.crt;
ssl_certificate_key /etc/ssl/local-certs/<certificate-name>/server.key;
```

ဥပမာ Certificate Name ကို `api-dev` သတ်မှတ်ခဲ့ပါက —

```nginx
ssl_certificate     /etc/ssl/local-certs/api-dev/server.crt;
ssl_certificate_key /etc/ssl/local-certs/api-dev/server.key;
```

`<certificate-name>` နေရာကို တကယ်သတ်မှတ်ထားသည့် Directory Name ဖြင့် အစားထိုးရပါမည်။ Bash Variable ကို Nginx Configuration ထဲသို့ တိုက်ရိုက် Copy မထည့်ပါနှင့်။

အခုအဆင့်တွင် Nginx Installation နှင့် Configuration လုပ်ရန် မလိုသေးပါ။ Certificate နှင့် Key ထုတ်၍ စစ်ဆေးပြီး သီးခြားသိမ်းထားရုံသာ ဖြစ်ပါသည်။

## 8. Client Trust

Self-Signed Certificate သည် Public CA မှ Sign လုပ်ထားခြင်း မဟုတ်သဖြင့် Browser သို့မဟုတ် Application က အလိုအလျောက် Trust လုပ်မည် မဟုတ်ပါ။

Client ကို Certificate File (`server.crt`) သာ လုံခြုံသော Channel ဖြင့် ဖြန့်ဝေပြီး Client က ထောက်ပံ့သော Trust Configuration ကို အသုံးပြုပါ။ Private Key (`server.key`) ကို Client များထံ မပေးပါနှင့်။

HTTPS Service တည်ဆောက်ပြီးနောက် Client က Certificate File ကို ရရှိထားပါက `curl` ဖြင့် အောက်ပါအတိုင်း စစ်နိုင်ပါသည်။

```bash
curl --cacert ./server.crt https://api.example.internal/
```

Domain ကို မိမိသတ်မှတ်ထားသော Domain Name ဖြင့် အစားထိုးပါ။ Domain က သက်ဆိုင်ရာ Server သို့ Resolve ဖြစ်ရန်နှင့် HTTPS Service Running ဖြစ်ရန် လိုပါသည်။

`curl -k` ကို ယာယီ Troubleshooting အတွက်သာ သုံးသင့်ပါသည်။ Production Application တွင် Certificate Verification ကို Disable မလုပ်ပါနှင့်။ Client အချို့သည် Self-Signed Leaf Certificate ကို Trust Anchor အဖြစ် လက်မခံနိုင်သောကြောင့် Internal CA သုံးရန် လိုအပ်နိုင်ပါသည်။

## 9. ရေရှည်အတွက် အကြံပြုချက်

Service များစွာအတွက် Certificate ထုတ်နေရပါက Internal Root CA (လိုအပ်ပါက Intermediate CA ပါဝင်သော PKI) တည်ဆောက်ထားခြင်းက ပိုသင့်တော်ပါသည်။

| Direct Self-Signed | Internal Root CA |
|---|---|
| Service တစ်ခုချင်း Self-Signed Certificate ထုတ်ရသည်။ | CA ဖြင့် Service Certificate များ Sign လုပ်နိုင်သည်။ |
| Certificate တစ်ခုချင်း Trust သတ်မှတ်ရသည်။ | Root CA ကို ယုံကြည်အောင် သတ်မှတ်ထားနိုင်သည်။ |
| Certificate အသစ်ပြောင်းလျှင် Client Trust ပြန်ပြင်ရန် လိုနိုင်သည်။ | တူညီသော Trusted CA ဖြင့် Sign ထားလျှင် Client Trust ပြန်ပြင်ရန် ပုံမှန်အားဖြင့် မလိုပါ။ |
| Lab, Testing, Service အနည်းငယ်အတွက် သင့်တော်သည်။ | Enterprise Internal Infrastructure အတွက် ပိုသင့်တော်သည်။ |

Certificate ထုတ်ထားခြင်းသာ ဖြစ်ပြီး HTTPS Service၊ Client Trust နှင့် Domain Resolution တို့ကို လိုအပ်သလို နောက်ပိုင်း သီးခြား Configure လုပ်ရပါမည်။

---

**နောက်ထပ် Service တစ်ခုအတွက် Certificate ထုတ်လိုပါက Step 3 မှ ပြန်စပါ။** OpenSSL ကို အကြိမ်တိုင်း Install လုပ်ရန် မလိုပါ။
