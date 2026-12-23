# 🛡️ AI-Powered SOAR: Automated Threat Intel & Incident Response

![SOAR Architecture Banner](https://img.shields.io/badge/Architecture-SOAR-blue) ![AI Integration](https://img.shields.io/badge/AI-Gemini_2.5_Flash-orange) ![Status](https://img.shields.io/badge/Status-Ready_to_Deploy-brightgreen)

## 📌 Deskripsi Proyek
Proyek ini adalah implementasi **Security Orchestration, Automation, and Response (SOAR)** *end-to-end* yang dirancang untuk mengatasi *Alert Fatigue* di Security Operations Center (SOC). Sistem ini secara otomatis menangkap log keamanan dari SIEM, memperkaya data dengan *Threat Intelligence* global, menganalisis ancaman menggunakan penalaran AI, dan mengeksekusi respons otomatis.

Waktu respons terhadap sebuah insiden (MTTR) berhasil ditekan dari **~15 menit (manual)** menjadi **< 10 detik (otomatis)**.

## 🛠️ Tech Stack
| Komponen | Teknologi | Fungsi |
| :--- | :--- | :--- |
| **SIEM** | Wazuh | Deteksi anomali (*File Integrity Monitoring* / FIM) & kirim alert |
| **Orchestrator** | n8n | Mesin orkestrasi alur kerja, *enrichment*, dan otomasi respons |
| **Threat Intel #1** | VirusTotal API v3 | Pengecekan reputasi hash SHA-256 & statistik deteksi AV |
| **Threat Intel #2** | AlienVault OTX | Pengecekan jumlah *pulse* indikator file |
| **Cognitive AI** | Google Gemini 2.5 Flash | Penalaran SOC Tier 3, skor risiko, & pemetaan MITRE ATT&CK |
| **Incident Mgmt** | TheHive 5 | Pembuatan *Case*, *Comment*, *Task*, dan *Observable (IOC)* |
| **Notification** | Telegram Bot API | Notifikasi eskalasi insiden & notifikasi senyap (*auto-closed*) |

---

## ⚙️ Alur Kerja (Workflow)
Sistem beroperasi dalam 5 fase otomatis:
1. **Ingestion:** Wazuh mengirim payload FIM via HTTP `POST` ke Webhook n8n (`/webhook/wazuh-malware`) yang diamankan dengan **Header Auth**.
2. **Enrichment:** Hash SHA-256 (`sha256_after` / `sha256`) diekstrak di node `Edit Fields`, lalu dikirim paralel ke **VirusTotal** dan **AlienVault OTX**. Status `404`/`429` tetap dilanjutkan (`continueRegularOutput`) agar workflow tidak macet.
3. **Normalization & AI Reasoning:** Node `Clean the Alert` merapikan metadata Wazuh + hasil VT/OTX (termasuk `vt_status`/`otx_status`). Data tersebut dibungkus dalam tag `<untrusted_data>` (mitigasi *prompt injection*) dan dianalisis oleh **Gemini 2.5 Flash** (`Information Extractor`).
4. **Logic Routing:** Node `If` mengevaluasi `output.automation_recommendation.should_create_case`:
   * **False (Benign):** Mengirim notifikasi Telegram senyap (`disable_notification: true`) berstatus *AUTO-CLOSED*.
5. **Action & Response (True):**
   * Membuat *Case* di TheHive 5 (severity `1`–`4` berdasarkan `risk_score`, detail teknis, & pemetaan MITRE ATT&CK).
   * Secara paralel menambahkan *Comment* (ringkasan keputusan AI & flag otomasi), *Observable* hash SHA-256 (`ioc: true`), dan *Task* investigasi/respons.
   * Mengirim notifikasi eskalasi lengkap (HTML-escaped) ke grup Telegram SOC.

---

## 📋 Prasyarat
Sebelum memulai, siapkan:
* **Server / VPS** dengan **Docker & Docker Compose** (minimal 2 vCPU, 4 GB RAM).
* **Wazuh Manager** yang aktif dan bisa mengakses endpoint n8n (HTTPS disarankan).
* **TheHive 5** yang sudah berjalan (bisa di server yang sama atau terpisah).
* **Akun API aktif:**
  * VirusTotal API Key
  * AlienVault OTX API Key
  * Google Gemini API Key (Google AI Studio)
  * Telegram Bot Token & Group/User Chat ID

---

## 🚀 Panduan Instalasi & Pemasangan API per Stack

### 1. Instalasi n8n & Import Workflow
Clone repository ini dan jalankan n8n (contoh menggunakan Docker):

```bash
git clone https://github.com/reza3ACT/AI-Powered-SOAR-Automated-Threat-Intel-Incident-Response.git
cd AI-Powered-SOAR-Automated-Threat-Intel-Incident-Response

# Contoh menjalankan n8n dengan volume persisten
docker run -d --name n8n --restart unless-stopped \
  -p 5678:5678 \
  -e WEBHOOK_URL="https://<DOMAIN_N8N_ANDA>/" \
  -e GENERIC_TIMEZONE="Asia/Jakarta" \
  -v n8n_data:/home/node/.n8n \
  docker.n8n.io/n8nio/n8n:latest
```

**Import Workflow:**
1. Buka dashboard n8n (`http://<IP_SERVER>:5678` atau domain HTTPS Anda).
2. Klik menu **Workflows** → **Add workflow** → klik ikon titik tiga (**⋮**) → **Import from File**.
3. Pilih file `Working_Automations_Redacted.json`.
4. Semua kredensial bertanda `<use your own>` wajib diisi sesuai panduan per stack di bawah.

---

### 2. Webhook Auth (Keamanan Endpoint n8n)
Node **`Webhook`** sudah mengaktifkan **Header Auth** (`POST /webhook/wazuh-malware`).

1. Buka node **`Webhook`** → bagian **Credential for Header Auth** → **Create new credential**.
2. Isi:
   * **Name:** `X-Webhook-Secret`
   * **Value:** buat string acak kuat (misal hasil `openssl rand -hex 24`)
3. Simpan kredensial tersebut. URL produksi yang akan dipanggil Wazuh adalah:
   ```text
   https://<DOMAIN_N8N_ANDA>/webhook/wazuh-malware
   ```

---

### 3. Wazuh SIEM (Integrasi FIM → Webhook n8n)
Konfigurasikan Wazuh Manager agar meneruskan alert *File Integrity Monitoring* (`syscheck`) ke webhook n8n beserta header autentikasi.

1. **Buat custom integration script** di server Wazuh Manager:
   ```bash
   sudo nano /var/ossec/integrations/custom-n8n-soar.py
   ```
   Isi dengan:
   ```python
   #!/usr/bin/env python3
   import json
   import sys
   import urllib.request

   alert_file = sys.argv[1]
   hook_url = sys.argv[3]

   WEBHOOK_SECRET = "<ISI_SAMA_DENGAN_X_WEBHOOK_SECRET_DI_N8N>"

   with open(alert_file, "r", encoding="utf-8") as f:
       alert = json.load(f)

   req = urllib.request.Request(
       hook_url,
       data=json.dumps(alert).encode("utf-8"),
       headers={
           "Content-Type": "application/json",
           "X-Webhook-Secret": WEBHOOK_SECRET,
       },
       method="POST",
   )
   with urllib.request.urlopen(req, timeout=15) as resp:
       resp.read()
   ```
   Atur permission:
   ```bash
   sudo chown root:wazuh /var/ossec/integrations/custom-n8n-soar.py
   sudo chmod 750 /var/ossec/integrations/custom-n8n-soar.py
   ```

2. **Tambahkan blok `<integration>`** di `/var/ossec/etc/ossec.conf` (di dalam tag `<ossec_config>`):
   ```xml
   <integration>
     <name>custom-n8n-soar.py</name>
     <hook_url>https://<DOMAIN_N8N_ANDA>/webhook/wazuh-malware</hook_url>
     <group>syscheck</group>
     <level>5</level>
     <alert_format>json</alert_format>
   </integration>
   ```
   > **Tips:** Sesuaikan `<level>` (misal `7` atau `10`) sesuai kebijakan noise di lingkungan Anda.

3. **Restart Wazuh Manager:**
   ```bash
   sudo systemctl restart wazuh-manager
   ```

---

### 4. VirusTotal API v3
1. Login ke [VirusTotal](https://www.virustotal.com/) → klik foto profil → **API Key** → salin kunci Anda.
2. Di n8n, buka node **`Virustotal`** → **Credential for Multiple Headers Auth** → **Create new credential**.
3. Tambahkan header:
   * **Name:** `x-apikey`
   * **Value:** `<VIRUSTOTAL_API_KEY>`
4. Simpan.

> **Catatan Kuota Free Tier:** VirusTotal gratis membatasi **4 request/menit** dan **500 request/hari**. Jika terkena `429` atau file baru (`404`), workflow tetap berjalan karena node menggunakan `continueRegularOutput`.

---

### 5. AlienVault OTX
1. Login ke [AlienVault OTX](https://otx.alienvault.com/) → buka **Settings** → salin **OTX Key**.
2. Di n8n, buka node **`Alienvault`** → **Credential for Multiple Headers Auth** → **Create new credential**.
   *(Pastikan membuat kredensial baru, jangan memakai kredensial VirusTotal.)*
3. Tambahkan header:
   * **Name:** `X-OTX-API-KEY`
   * **Value:** `<OTX_API_KEY>`
4. Simpan.

---

### 6. Google Gemini AI (LangChain Node)
1. Buka [Google AI Studio](https://aistudio.google.com/app/apikey) → klik **Create API Key** → salin kunci Anda.
2. Di n8n, buka node **`Google Gemini Chat Model`** → **Credential for Google Gemini(PaLM) Api** → **Create new credential**.
3. Tempel **API Key** Anda lalu simpan.
4. Model pada workflow sudah di-pin ke **`models/gemini-2.5-flash`**.

---

### 7. TheHive 5
1. Login ke dashboard **TheHive 5** sebagai administrator.
2. Buat akun khusus otomasi (misal `n8n_soar@thehive.local`) dengan role yang memiliki izin membuat *Case*, *Comment*, *Task*, dan *Observable*.
3. Masuk ke halaman profil user tersebut → klik **Create API Key** → salin tokennya.
4. Di n8n, buat kredensial **`TheHive 5 API`**:
   * **URL:** `https://<HOST_THEHIVE_ANDA>` (atau `http://<IP>:9000`)
   * **API Key:** `<THEHIVE_API_KEY>`
   * Aktifkan **Ignore SSL Issues** hanya jika memakai *self-signed certificate* di lab internal.
5. Pastikan kredensial yang sama dipilih di keempat node TheHive:
   * `Create a case`
   * `Create a comment in a case or alert`
   * `Create a task`
   * `Create an observable`

---

### 8. Telegram Bot API
1. **Buat Bot:** Buka Telegram → chat **`@BotFather`** → kirim `/newbot` → ikuti petunjuk → simpan **Bot Token**.
2. **Dapatkan `chatId`:**
   * Tambahkan bot Anda ke grup SOC (dan kirim 1 pesan tes di grup).
   * Buka di browser: `https://api.telegram.org/bot<BOT_TOKEN>/getUpdates`
   * Cari nilai `"chat":{"id":-100xxxxxxxxxx}` (grup/supergroup diawali tanda minus `-`).
3. **Konfigurasi di n8n:**
   * Buat kredensial **`Telegram API`** dengan **Access Token** = `<BOT_TOKEN>`.
   * Pilih kredensial tersebut dan ganti nilai **`Chat ID`** (`<use your own>`) pada kedua node:
     * `Send a text message` (notifikasi eskalasi insiden)
     * `Send a text message1` (notifikasi senyap *AUTO-CLOSED*)

---

## 🧪 Pengujian End-to-End (Simulasi Payload Wazuh)
Setelah semua kredensial terpasang dan workflow diaktifkan (**Active: ON**), uji alur menggunakan `curl` (hash contoh di bawah adalah file uji standar EICAR):

```bash
curl -X POST "https://<DOMAIN_N8N_ANDA>/webhook/wazuh-malware" \
  -H "Content-Type: application/json" \
  -H "X-Webhook-Secret: <ISI_SAMA_DENGAN_X_WEBHOOK_SECRET_DI_N8N>" \
  -d '{
    "timestamp": "2026-01-01T10:00:00.000+0700",
    "agent": {
      "name": "win-endpoint-01"
    },
    "rule": {
      "description": "File added to the system."
    },
    "syscheck": {
      "path": "C:\\Users\\Public\\eicar.com",
      "sha256_after": "275a021bbfb6489e54d471899f7db9d1663fc695ec2fe2a2c4538aabf651fd0f"
    }
  }'
```

**Hasil yang diharapkan:**
* Node `Virustotal` mendeteksi EICAR sebagai *malicious*.
* Gemini menganalisis & mengembalikan `should_create_case: true`.
* Case baru + Comment + Task + Observable SHA-256 muncul di **TheHive 5**.
* Pesan eskalasi masuk ke grup **Telegram SOC**.

---

## 🛠️ Troubleshooting Singkat
| Masalah | Kemungkinan Penyebab & Solusi |
| :--- | :--- |
| Webhook balas `403` / `401` | Header `X-Webhook-Secret` tidak cocok atau belum diisi di Wazuh script / `curl`. |
| VirusTotal status `error` / `not_found` | API key salah, terkena rate limit `429` (Free Tier), atau hash baru belum ada di VT (`404`). Workflow tetap jalan ke analisis AI. |
| Telegram balas `400 Bad Request` | `chatId` salah (cek tanda `-` untuk grup) atau bot belum ditambahkan ke grup. |
| TheHive gagal koneksi / timeout | Pastikan n8n dapat menjangkau port `9000` (atau reverse proxy HTTPS) dan *Ignore SSL Issues* disesuaikan untuk cert *self-signed*. |
| Gemini gagal merespons | Pastikan API key valid dan kuota Google AI Studio aktif untuk model `gemini-2.5-flash`. |

---

## ✅ Checklist Sebelum Produksi
- [ ] Semua placeholder `<use your own>` sudah diganti dengan kredensial asli di n8n.
- [ ] Endpoint webhook berada di belakang HTTPS reverse proxy (Nginx/Caddy/Cloudflare) dengan **Header Auth** aktif.
- [ ] Tidak ada API key atau bot token yang di-commit ke Git.
- [ ] Uji payload EICAR berhasil sampai TheHive & Telegram.
- [ ] Alert `rule` / `level` di Wazuh sudah di-tuning untuk menghindari spam kuota VT/Gemini.

---

## 🚀 Nilai Bisnis (Business Value)
* **Efisiensi:** Mengotomatisasi 90% proses analisis awal (Tier 1/Tier 2).
* **Akurasi:** Mengurangi insiden *False Positive* yang masuk ke *dashboard* utama.
* **Standardisasi:** Memastikan setiap tiket insiden memiliki format laporan dan taktik mitigasi yang seragam.

---
*Didesain dan dikembangkan oleh Reza Aditya - Open for Freelance SOC/Pentest Opportunities.*
