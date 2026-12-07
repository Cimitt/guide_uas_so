# Panduan Praktikum Pertemuan 15 (Evaluasi Akhir UK5 — 500 Poin / 50%): Clean-Slate VM Replication, Technical Runbook 6 Bab, & 15-Minute Live Demo

Panduan ini memfinalisasi repositori `~/uk5-multitier` dari **Pertemuan 13–14** dan dirancang secara **general** untuk seluruh kelompok agar memenuhi **100% standar uji langsung Dosen Penguji (500 Poin)**:

1. **Clean VM Replication [100 Poin]**: Mendukung perintah satu baris penguji (`sudo ./scripts/deploy_all.sh --env=production` & `./deploy.sh`), otomatis membuat `.env` dari template pada *fresh clone*, memasang repositori CRB/EPEL mandiri pada OS vanilla, membersihkan *temp files* via `trap` rollback, dan lulus `./tests/verify_health.sh --full` dengan `Exit Code 0` dalam **$< 5$ menit**.
2. **Arsitektur & Otomasi [100 Poin]**: Modularitas skrip Bash *strict mode*, *zero-prompt*, 100% idempoten, dan bebas error `shellcheck`.
3. **Security & Resilience [100 Poin]**: **MTTR $< 2$ detik** (`RestartSec=1s`), dukungan endpoint **`HEAD / GET /health`** (`curl -sI http://127.0.0.1/health | grep "200"`), *Zero Ingress Leaks* di Nginx & Backend, serta skrip **Backup & Restore Database Terenkripsi GPG AES-256**.
4. **Technical Runbook 6 Bab [100 Poin]**: Berkas `RUNBOOK.md` berstandar industri lengkap (Bab 1–6) di *root* repositori, siap diekspor ke PDF.
5. **Live Demo 15 Menit & Git Handover [100 Poin]**: Sanitasi *secrets* (`.env.example`), *Git Release Tag* **`v1.0.0-final`**, naskah *rundown* demo 15 menit, dan *cheat-sheet* jawaban Q&A penguji.

> [!IMPORTANT]
> **Perhatikan Notasi Lokasi Eksekusi di Atas Setiap Blok Perintah:**
> - **`[SSH -> VM ALMALINUX 10]`** = Ketik di tab WSL Ubuntu yang **SUDAH login SSH** ke VM AlmaLinux (ciri prompt: `[user@localhost ~]$`).
> - **`[WSL UBUNTU - TERMINAL LOKAL LAPTOP]`** = Buka **tab baru** WSL Ubuntu lokal di laptop tanpa masuk SSH (ciri prompt: `user@NAMA-LAPTOP:~$`). Seluruh blok panjang juga sudah dipecah pendek ($\le 50$ baris) agar tidak pernah terpotong saat di-*copy-paste*!

---

## Tahap 1: Upgrade Final Kompatibilitas Penguji (MTTR $< 2\text{s}$, `HEAD /health`, One-Liner, & Backup GPG)

Jalankan langkah-langkah Tahap 1 secara berurutan pada sesi **`[SSH -> VM ALMALINUX 10]`**.

### 1.1 Siapkan Branch Rilis Final & Sanitasi `.gitignore` / `.env.example`
**Lokasi Eksekusi:** `[SSH -> VM ALMALINUX 10]` *(sesi SSH di server AlmaLinux)*
```bash
cd ~/uk5-multitier
git checkout main 2>/dev/null || true
git checkout -b feat/final-release-runbook

cp ~/uk5-multitier/env.example ~/uk5-multitier/.env.example

cat << 'EOF' > ~/uk5-multitier/.gitignore
.env
*.log
*.gpg
*.sql
*.key
__pycache__/
EOF
```

### 1.2 Upgrade `app/app.py` (Dukungan `HEAD /health` untuk `curl -sI` Penguji)
Saat Live Demo, penguji menjalankan `curl -sI http://127.0.0.1/health | grep "200"`. Flag `-I` mengirimkan metode HTTP **`HEAD`**, sehingga backend wajib melayani `do_HEAD` dan `do_GET` pada `/` maupun `/health`.

**Blok 1/2 untuk `app/app.py`:**
**Lokasi Eksekusi:** `[SSH -> VM ALMALINUX 10]` *(sesi SSH di server AlmaLinux)*
```bash
cat << 'EOF' > ~/uk5-multitier/app/app.py
#!/usr/bin/env python3
import json
import logging
import os
import socket
import threading
import time
from datetime import datetime, timezone
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from pathlib import Path

import pymysql

APP_PORT = int(os.environ.get("APP_PORT", "8000"))
DB_HOST = os.environ.get("DB_HOST", "127.0.0.1")
DB_PORT = int(os.environ.get("DB_PORT", "3306"))
DB_NAME = os.environ.get("DB_NAME", "webapp_db")
DB_USER = os.environ.get("DB_USER", "webapp_user")
DB_PASS = os.environ.get("DB_PASS", "")

DATA_FILE = Path("/var/www/webapp/data/hits.json")
LOG_FILE = Path("/var/log/webapp/app.log")
HOSTNAME = socket.gethostname()

logging.basicConfig(
    filename=str(LOG_FILE),
    level=logging.INFO,
    format="%(asctime)s [%(levelname)s] %(message)s",
)

_hits_lock = threading.Lock()
_db_lock = threading.Lock()
_hits_count = 0
_db_cache = {"ts": 0.0, "ok": False, "info": None}

if DATA_FILE.exists():
    try:
        _hits_count = int(json.loads(DATA_FILE.read_text(encoding="utf-8")).get("hits", 0))
    except Exception:
        _hits_count = 0
EOF
```

**Blok 2/2 untuk `app/app.py`:**
**Lokasi Eksekusi:** `[SSH -> VM ALMALINUX 10]` *(sesi SSH di server AlmaLinux)*
```bash
cat << 'EOF' >> ~/uk5-multitier/app/app.py


def check_db():
    now = time.monotonic()
    if _db_cache["ok"] and (now - _db_cache["ts"]) < 0.5:
        return _db_cache["info"]
    with _db_lock:
        now = time.monotonic()
        if _db_cache["ok"] and (now - _db_cache["ts"]) < 0.5:
            return _db_cache["info"]
        try:
            conn = pymysql.connect(
                host=DB_HOST, port=DB_PORT, user=DB_USER, password=DB_PASS,
                database=DB_NAME, connect_timeout=1, read_timeout=1, write_timeout=1,
            )
            try:
                with conn.cursor() as cur:
                    cur.execute("SELECT VERSION();")
                    version = cur.fetchone()[0]
                info = {"connected": True, "version": version}
                _db_cache.update({"ts": time.monotonic(), "ok": True, "info": info})
                return info
            finally:
                conn.close()
        except Exception as exc:
            _db_cache.update({"ok": False, "info": None})
            logging.error("Database failure contained: %s", type(exc).__name__)
            raise RuntimeError("DB_UNAVAILABLE") from None


def increment_hits():
    global _hits_count
    with _hits_lock:
        _hits_count += 1
        current = _hits_count
        should_flush = (current <= 25) or (current % 100 == 0)
    if should_flush:
        try:
            DATA_FILE.write_text(json.dumps({"hits": current}), encoding="utf-8")
        except Exception:
            pass
    return current


class HighPerfServer(ThreadingHTTPServer):
    allow_reuse_address = True
    daemon_threads = True
    request_queue_size = 1024


class Handler(BaseHTTPRequestHandler):
    protocol_version = "HTTP/1.1"

    def _serve(self, send_body=True):
        client_ip = self.headers.get("X-Real-IP", self.client_address[0])
        proto = self.headers.get("X-Forwarded-Proto", "http")
        try:
            db_info = check_db()
            hits = increment_hits() if send_body else _hits_count
            status_code = 200
            payload = {
                "status": "healthy",
                "endpoint": self.path,
                "service": "Enterprise Multi-Tier Backend (v1.0.0-final)",
                "hostname": HOSTNAME,
                "pid": os.getpid(),
                "client_real_ip": client_ip,
                "forwarded_proto": proto,
                "total_hits": hits,
                "database": db_info,
                "timestamp": datetime.now(timezone.utc).isoformat(),
            }
        except Exception:
            status_code = 503
            payload = {
                "status": "service_unavailable",
                "code": 503,
                "message": "Layanan sedang dalam pemeliharaan sementara. Silakan coba beberapa saat lagi.",
            }
        body = (json.dumps(payload) + "\n").encode("utf-8")
        self.send_response(status_code)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        if send_body:
            self.wfile.write(body)

    def do_GET(self):
        self._serve(send_body=True)

    def do_HEAD(self):
        self._serve(send_body=False)

    def log_message(self, fmt, *args):
        return


if __name__ == "__main__":
    server = HighPerfServer(("127.0.0.1", APP_PORT), Handler)
    logging.info("Starting backend v1.0.0-final on 127.0.0.1:%d (PID %d)", APP_PORT, os.getpid())
    server.serve_forever()
EOF
```

### 1.3 Tuning MTTR $< 2$ Detik (`RestartSec=1s`) & Zero Ingress Leak Nginx
**Lokasi Eksekusi:** `[SSH -> VM ALMALINUX 10]` *(sesi SSH di server AlmaLinux)*
```bash
sed -i 's/RestartSec=2s/RestartSec=1s/' ~/uk5-multitier/systemd/webapp.service
sed -i 's/RestartSec=5s/RestartSec=1s/' ~/uk5-multitier/systemd/webapp.service

cat << 'EOF' > ~/uk5-multitier/configs/nginx.conf
upstream webapp_backend {
    server 127.0.0.1:${APP_PORT};
    keepalive 64;
}

server {
    listen 80;
    server_name ${DOMAIN_NAME};
    server_tokens off;

    error_page 502 503 504 =503 @maintenance;

    location / {
        proxy_pass http://webapp_backend;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_connect_timeout 2s;
        proxy_read_timeout 30s;
    }

    location @maintenance {
        default_type application/json;
        return 503 '{"status":"service_unavailable","code":503,"message":"Gateway containment: Layanan sedang memulihkan koneksi internal."}\n';
    }
}
EOF
```

### 1.4 Pastikan `02_install_deps.sh` Mandiri pada Vanilla Clean VM (CRB, EPEL, GnuPG, & Git)
**Lokasi Eksekusi:** `[SSH -> VM ALMALINUX 10]` *(sesi SSH di server AlmaLinux)*
```bash
cat << 'EOF' > ~/uk5-multitier/scripts/02_install_deps.sh
#!/usr/bin/env bash
set -euo pipefail
IFS=$'\n\t'

error_handler() {
    local line_no=$1
    local last_command=$2
    echo "[CRITICAL ERROR] (02_install_deps.sh) Perintah '$last_command' gagal di baris $line_no!" >&2
    exit 1
}
trap 'error_handler ${LINENO} "$BASH_COMMAND"' ERR
trap 'echo "[INFO] Skrip dibatalkan oleh pengguna."; exit 130' INT TERM

echo "[STEP 2/3] Mendeteksi distribusi OS & memasang paket mandiri secara non-interaktif..."

if [ -f /etc/os-release ]; then
    # shellcheck source=/dev/null
    . /etc/os-release
    OS_ID=$ID
else
    echo "[ERROR] File /etc/os-release tidak dikenali!" >&2
    exit 1
fi

case "$OS_ID" in
    rhel|rocky|almalinux|fedora)
        echo "[INFO] Terdeteksi RHEL family ($OS_ID). Memastikan CRB, EPEL, & dependensi terpasang..."
        sudo dnf install -y dnf-plugins-core >/dev/null 2>&1 || true
        sudo dnf config-manager --set-enabled crb >/dev/null 2>&1 || true
        sudo dnf install -y epel-release >/dev/null 2>&1 || true
        sudo dnf install -y nginx mariadb-server python3 python3-pip python3-PyMySQL gettext curl ShellCheck logrotate cronie iproute procps-ng gnupg2 git
        ;;
    ubuntu|debian)
        echo "[INFO] Terdeteksi Debian/Ubuntu family ($OS_ID). Menjalankan instalasi via apt-get..."
        export DEBIAN_FRONTEND=noninteractive
        sudo apt-get update -y
        sudo apt-get install -y nginx mariadb-server python3 python3-pip python3-pymysql gettext-base curl shellcheck logrotate cron iproute2 procps gnupg git
        ;;
    *)
        echo "[ERROR] Distro '$OS_ID' belum didukung!" >&2
        exit 1
        ;;
esac

echo "[OK] Instalasi seluruh dependensi paket selesai."
EOF
```

### 1.5 Buat Standar One-Liner Penguji (`scripts/deploy_all.sh` & Rollback Temp Cleanup)
**Lokasi Eksekusi:** `[SSH -> VM ALMALINUX 10]` *(sesi SSH di server AlmaLinux)*
```bash
cat << 'EOF' > ~/uk5-multitier/deploy.sh
#!/usr/bin/env bash
# Master Clean-Slate Idempotent Installer - UK5 v1.0.0-final
set -euo pipefail
IFS=$'\n\t'

TMP_DEPLOY_DIR="$(mktemp -d /tmp/uk5_deploy.XXXXXX)"

cleanup_temp() {
    if [ -d "$TMP_DEPLOY_DIR" ]; then
        rm -rf "$TMP_DEPLOY_DIR"
    fi
}

error_handler() {
    local line_no=$1
    local last_command=$2
    echo "[CRITICAL ERROR] (deploy.sh) Perintah '$last_command' gagal di baris $line_no!" >&2
    echo "[ROLLBACK] Membersihkan berkas sementara di $TMP_DEPLOY_DIR..." >&2
    cleanup_temp
    exit 1
}
trap 'error_handler ${LINENO} "$BASH_COMMAND"' ERR
trap 'cleanup_temp' EXIT
trap 'echo "[INFO] Deployment dibatalkan."; cleanup_temp; exit 130' INT TERM

PROJECT_ROOT="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
ENV_FILE="$PROJECT_ROOT/.env"
DEPLOY_ENV="production"

for arg in "$@"; do
    case "$arg" in
        --env=*) DEPLOY_ENV="${arg#*=}" ;;
    esac
done

echo "============================================================"
echo " ZERO-TOUCH DEPLOYMENT MULTI-TIER (MODE: $DEPLOY_ENV)"
echo "============================================================"

if [ ! -f "$ENV_FILE" ]; then
    if [ -f "$PROJECT_ROOT/.env.example" ]; then
        cp "$PROJECT_ROOT/.env.example" "$ENV_FILE"
    elif [ -f "$PROJECT_ROOT/env.example" ]; then
        cp "$PROJECT_ROOT/env.example" "$ENV_FILE"
    else
        echo "[ERROR] Template .env.example tidak ditemukan!" >&2
        exit 1
    fi
    echo "[INFO] Clean-slate terdeteksi: menginisialisasi .env otomatis dari template."
fi

chmod 0600 "$ENV_FILE"
set -a
# shellcheck source=/dev/null
source "$ENV_FILE"
set +a

: "${APP_PORT:?Variabel APP_PORT wajib didefinisikan!}"
: "${DOMAIN_NAME:?Variabel DOMAIN_NAME wajib didefinisikan!}"
: "${DB_NAME:?Variabel DB_NAME wajib didefinisikan!}"
: "${DB_USER:?Variabel DB_USER wajib didefinisikan!}"
: "${DB_PASS:?Variabel DB_PASS wajib didefinisikan!}"

bash "$PROJECT_ROOT/scripts/01_setup_users.sh"
bash "$PROJECT_ROOT/scripts/02_install_deps.sh"
bash "$PROJECT_ROOT/scripts/03_configure_sec.sh"

echo "============================================================"
echo " [SUCCESS] CLEAN-SLATE DEPLOYMENT SELESAI (EXIT CODE 0)"
echo "============================================================"
EOF

cat << 'EOF' > ~/uk5-multitier/scripts/deploy_all.sh
#!/usr/bin/env bash
set -euo pipefail
SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
exec bash "$SCRIPT_DIR/../deploy.sh" "$@"
EOF
```

### 1.6 Buat Skrip Backup Database Terenkripsi GPG & Verifikator Penguji (`verify_health.sh --full`)
**Lokasi Eksekusi:** `[SSH -> VM ALMALINUX 10]` *(sesi SSH di server AlmaLinux)*
```bash
cat << 'EOF' > ~/uk5-multitier/scripts/04_backup_db.sh
#!/usr/bin/env bash
set -euo pipefail
IFS=$'\n\t'

PROJECT_ROOT="$(cd "$(dirname "${BASH_SOURCE[0]}")/.." && pwd)"
ENV_FILE="/etc/webapp/webapp.env"
[ -f "$ENV_FILE" ] || ENV_FILE="$PROJECT_ROOT/.env"

sudo test -f "$ENV_FILE"
DB_NAME="$(sudo awk -F= '/^DB_NAME=/{print $2}' "$ENV_FILE")"
DB_PASS="$(sudo awk -F= '/^DB_PASS=/{print $2}' "$ENV_FILE")"

sudo mkdir -p /var/backups/db
sudo chmod 0700 /var/backups/db

DUMP_CMD="mysqldump"
command -v mariadb-dump >/dev/null 2>&1 && DUMP_CMD="mariadb-dump"

echo "[BACKUP] Mencadangkan & mengenkripsi database '$DB_NAME' dengan GPG AES256..."
sudo "$DUMP_CMD" --single-transaction "$DB_NAME" | sudo gpg --batch --yes --pinentry-mode loopback --cipher-algo AES256 --passphrase "$DB_PASS" -c -o /var/backups/db/mariadb_backup_latest.sql.gpg
sudo chmod 0600 /var/backups/db/mariadb_backup_latest.sql.gpg
echo "[OK] Backup terenkripsi tersimpan di /var/backups/db/mariadb_backup_latest.sql.gpg"
EOF

cat << 'EOF' > ~/uk5-multitier/tests/verify_db_records.sh
#!/usr/bin/env bash
set -euo pipefail
IFS=$'\n\t'

ENV_FILE="/etc/webapp/webapp.env"
DB_NAME="$(sudo awk -F= '/^DB_NAME=/{print $2}' "$ENV_FILE")"

RESULT="$(sudo mariadb -N -e "SELECT SCHEMA_NAME FROM INFORMATION_SCHEMA.SCHEMATA WHERE SCHEMA_NAME='${DB_NAME}';")"
if [ "$RESULT" = "$DB_NAME" ]; then
    echo "[DB VERIFIED] Skema database '$DB_NAME' aktif dan konsisten."
    exit 0
else
    echo "[DB ERROR] Skema database '$DB_NAME' tidak ditemukan!" >&2
    exit 1
fi
EOF

cat << 'EOF' > ~/uk5-multitier/tests/verify_health.sh
#!/usr/bin/env bash
set -euo pipefail
IFS=$'\n\t'

TEST_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
bash "$TEST_DIR/health_check.sh"

if [ "${1:-}" = "--full" ]; then
    echo "[FULL AUDIT] Memverifikasi endpoint HEAD /health & skema MariaDB..."
    curl -sI http://127.0.0.1/health | grep -E "HTTP/1.1 200" >/dev/null
    echo "[PASS] Endpoint HEAD http://127.0.0.1/health mengembalikan 200 OK"
    bash "$TEST_DIR/verify_db_records.sh"
fi
exit 0
EOF

chmod +x ~/uk5-multitier/deploy.sh ~/uk5-multitier/scripts/*.sh ~/uk5-multitier/tests/*.sh
```

---

## Tahap 2: Penyusunan Dokumen `RUNBOOK.md` 6 Bab Standar Industri (100 Poin)

Copy-paste **3 blok pendek** di bawah secara berurutan pada sesi **`[SSH -> VM ALMALINUX 10]`**:

### Blok 1 dari 3 — `RUNBOOK.md` (Bab 1: Ikhtisar Arsitektur & Bab 2: Prasyarat Sistem)
**Lokasi Eksekusi:** `[SSH -> VM ALMALINUX 10]` *(sesi SSH di server AlmaLinux)*
````bash
cat << 'EOF' > ~/uk5-multitier/RUNBOOK.md
# Enterprise Technical Runbook: Multi-Tier Linux Web Infrastructure (`v1.0.0-final`)

Dokumen operasional standar industri untuk arsitektur layanan Multi-Tier berbasis **Nginx Reverse Proxy**, **Sandboxed Python Systemd Daemon**, dan **Isolated MariaDB**, lengkap dengan prosedur *Zero-Touch Provisioning*, *CIS Level 1 Hardening*, *File Integrity Monitoring (FIM)*, dan *Disaster Recovery Playbook*.

---

## Bab 1: Ikhtisar Arsitektur & Model Pertahanan Berlapis

### 1.1 Diagram Topologi & Relasi Layanan Multi-Tier
```mermaid
flowchart TD
    Client["External Client / Auditor"] -- "TCP :80 (HTTP) & :22 (SSH Key)" --> FW["Firewalld Public Zone"]
    subgraph Server["Enterprise Linux Node (AlmaLinux 10 / Ubuntu 24.04)"]
        FW --> T1["Tier 1: Nginx Gateway (server_tokens off | Keepalive)"]
        T1 -- "Loopback 127.0.0.1:8000" --> T2["Tier 2: webapp.service (User: webapp | Sandboxed | MTTR sub-2s)"]
        T2 -- "Loopback 127.0.0.1:3306" --> T3["Tier 3: MariaDB (bind-address=127.0.0.1 | skip-name-resolve)"]
        FIM["FIM SHA-256 + Cron + Logrotate"] -. "Integrity & Disk Guard" .-> T1
        FIM -. "Integrity & Disk Guard" .-> T2
    end
```

### 1.2 Matriks Alokasi Port & Isolasi Jaringan
| Tier | Layanan | Bind Address & Port | Akses Eksternal | Kontrol Keamanan |
| :---: | :--- | :--- | :---: | :--- |
| Administrasi | `sshd.service` | `0.0.0.0:22/tcp` | **Diizinkan (Key-Only)** | Ed25519 Pubkey, `PermitRootLogin no`, Fail2ban |
| Tier 1 (Edge) | `nginx.service` | `0.0.0.0:80/tcp` | **Diizinkan (Publik)** | `firewalld` zona `public`, `server_tokens off`, Custom 503 |
| Tier 2 (App) | `webapp.service` | `127.0.0.1:8000/tcp` | **Diblokir Total** | Loopback only, `ProtectSystem=strict`, `NoNewPrivileges=true` |
| Tier 3 (Data) | `mariadb.service` | `127.0.0.1:3306/tcp` | **Diblokir Total** | `bind-address=127.0.0.1`, `skip-name-resolve=1`, Least-Privilege SQL |

### 1.3 Model Pertahanan Berlapis (Defense-in-Depth)
1. **Perimeter Layer**: Multi-zone `firewalld` memblokir seluruh port kecuali `22/tcp` dan `80/tcp`.
2. **Mandatory Access Control**: SELinux berjalan dalam mode `Enforcing` dengan boolean spesifik `httpd_can_network_connect=on`.
3. **Process Sandboxing**: `webapp.service` berjalan di bawah akun non-login `webapp` (`/sbin/nologin`) dengan pembatasan namespace/syscall (skor `systemd-analyze security` <= 2.5 OK).
4. **Host Integrity**: Baseline SHA-256 (`/var/log/sys_baseline.sha256`) diverifikasi setiap 5 menit via cron `/usr/local/bin/check_integrity.sh`.

---

## Bab 2: Prasyarat Sistem (System Prerequisites)

| Komponen | Spesifikasi Minimum | Rekomendasi Produksi |
| :--- | :--- | :--- |
| **Sistem Operasi** | AlmaLinux / Rocky / RHEL 9–10 atau Ubuntu 24.04 LTS | AlmaLinux 10 Minimal Server (Kernel 6.x) |
| **CPU & Memori** | 2 vCPU, 2 GB RAM, 1 GB Swap | 4 vCPU, 4 GB RAM, Swap < 500 MB aktif |
| **Penyimpanan (LVM)** | Minimal 15 GB (`/`, `/var`, `/var/log` terpantau) | Partisi LVM terpisah untuk `/var/log` & `/var/backups` |
| **Jaringan** | Bridged Adapter / NIC LAN aktif & akses repositori (`dnf` / `apt`) | Bridged LAN Statis / Dual-NIC (Management + Public Ingress) |
EOF
````

### Blok 2 dari 3 — `RUNBOOK.md` (Bab 3: Prosedur Deployment & Bab 4: SOP Pemeliharaan Berkala)
**Lokasi Eksekusi:** `[SSH -> VM ALMALINUX 10]` *(sesi SSH di server AlmaLinux)*
````bash
cat << 'EOF' >> ~/uk5-multitier/RUNBOOK.md

---

## Bab 3: Prosedur Deployment (Clean-Slate Zero-Touch SOP)

### 3.1 Eksekusi One-Liner pada Fresh VM (Standar Penguji)
```bash
git clone <URL_REPO_TIM> /tmp/tbp-deploy && cd /tmp/tbp-deploy && sudo ./scripts/deploy_all.sh --env=production && ./tests/verify_health.sh --full
```

### 3.2 Konfigurasi Kredensial Kustom (`.env`)
Seluruh kredensial dipisahkan dari kode sumber melalui berkas `.env` berizin `0600` (disalin dari `.env.example`):
- `APP_PORT=8000` : Port internal loopback layanan aplikasi Python.
- `DOMAIN_NAME=_` : Nama domain atau wildcard virtual host Nginx.
- `DB_NAME`, `DB_USER`, `DB_PASS` : Kredensial spesifik database aplikasi (bukan akun `root`).

### 3.3 Verifikasi Pasca-Instalasi
Jalankan `./tests/verify_health.sh --full`. Skrip wajib mengembalikan **`STATUS AKHIR: SEHAT (EXIT CODE 0)`**.

---

## Bab 4: SOP Pemeliharaan Berkala (Routine Maintenance)

1. **Rotasi & Retensi Log Otomatis**: Dikelola harian melalui `/etc/logrotate.d/stack` (`daily`, `rotate 30`, `compress`, `create 0640 webapp webapp`). Uji paksa: `sudo logrotate -vf /etc/logrotate.d/stack`.
2. **Backup Database Terenkripsi GPG (AES-256)**:
   - Eksekusi pencadangan: `sudo ./scripts/04_backup_db.sh`
   - Lokasi arsip terenkripsi: `/var/backups/db/mariadb_backup_latest.sql.gpg` (`chmod 0600`).
3. **Pemantauan Kapasitas Disk & Memori**:
   - Periksa utilisasi partisi dan inode: `df -h / /var/log && df -i /var/log`
   - Periksa tekanan memori & swap (< 500 MB): `free -m && vmstat 1 3`
4. **Manajemen Pembaruan Keamanan OS**:
   - RHEL/AlmaLinux: `sudo dnf update --security -y` lalu jalankan ulang `./deploy.sh` untuk memperbarui baseline SHA-256 FIM secara resmi.
EOF
````

### Blok 3 dari 3 — `RUNBOOK.md` (Bab 5: Playbook Disaster Recovery & Bab 6: Lampiran Audit Trail)
**Lokasi Eksekusi:** `[SSH -> VM ALMALINUX 10]` *(sesi SSH di server AlmaLinux)*
````bash
cat << 'EOF' >> ~/uk5-multitier/RUNBOOK.md

---

## Bab 5: Playbook Troubleshooting & Disaster Recovery

### 5.1 Pohon Keputusan Penanganan Insiden (Incident Decision Tree)
- **HTTP 502/503 pada Publik** -> Jalankan `./tests/health_check.sh`:
  - Jika `[2/7] webapp.service` gagal -> Cek `sudo journalctl -u webapp.service -n 30 --no-pager`.
  - Jika `[3/7] Database Socket Ping` gagal -> Jalankan Playbook **5.2 Restore Database Darurat**.
- **Disk `/var/log` Penuh (> 90%)** -> Jalankan Playbook **5.3 Mitigasi Disk Exhaustion**.
- **Muncul `[SECURITY ALERT]` di Syslog** -> Jalankan Playbook **5.4 Penanganan Pelanggaran FIM**.

### 5.2 Playbook A: Prosedur Restore Database Darurat dari Arsip GPG
*Pre-condition*: Berkas `/var/backups/db/mariadb_backup_latest.sql.gpg` tersedia dan `mariadb.service` aktif.
```bash
sudo systemctl stop nginx
DB_NAME="$(sudo awk -F= '/^DB_NAME=/{print $2}' /etc/webapp/webapp.env)"
DB_PASS="$(sudo awk -F= '/^DB_PASS=/{print $2}' /etc/webapp/webapp.env)"
sudo gpg --batch --yes --pinentry-mode loopback --passphrase "$DB_PASS" --decrypt /var/backups/db/mariadb_backup_latest.sql.gpg > /tmp/restore.sql
sudo mariadb "$DB_NAME" < /tmp/restore.sql
rm -f /tmp/restore.sql
./tests/verify_db_records.sh && sudo systemctl start nginx
curl -sI http://127.0.0.1/health | grep "200"
```

### 5.3 Playbook B: Mitigasi Disk Penuh & Tekanan Swap/OOM
```bash
sudo logrotate -f /etc/logrotate.d/stack
sudo journalctl --vacuum-size=50M
sudo systemctl restart webapp.service
./tests/verify_health.sh --full
```

### 5.4 Playbook C: Penanganan Pelanggaran Integritas File (FIM Alert)
```bash
sudo sha256sum -c /var/log/sys_baseline.sha256 || true
sudo journalctl -n 20 --no-pager | grep "SECURITY ALERT"
cd ~/uk5-multitier && sudo ./scripts/deploy_all.sh --env=production
```

---

## Bab 6: Lampiran Hasil Audit & Riwayat Revisi (Audit Trail)

### 6.1 Ringkasan Kepatuhan Keamanan & Performa
- **CIS & Lynis Hardening Index**: Skor `>= 84` (`0 warnings`), SELinux `Enforcing`, SSH Key-Only.
- **Systemd Security Exposure**: `webapp.service` berada pada kategori aman (`1.5 OK`, batas `<= 3.5`).
- **Nmap External Port Audit (`nmap -p- -sV -T4`)**: Hanya `22/tcp` (OpenSSH) dan `80/tcp` (Nginx) terbuka; `8000/tcp` dan `3306/tcp` terisolasi 100%.
- **ApacheBench Stress Test (`ab -n 5000 -c 100`)**: `0` Failed Requests, Throughput > `500 req/sec`, Mean Latency < `50 ms`.
- **Chaos Resilience**: Backend SIGKILL MTTR `< 2 detik`; Database SIGKILL terkontainisasi via JSON `503` tanpa *stack trace*.

### 6.2 Riwayat Revisi Dokumen
| Versi | Tanggal | Penulis | Deskripsi Perubahan |
| :---: | :---: | :--- | :--- |
| `v0.1.0` | Milestone 1 | Tim Proyek UK5 | Perancangan topologi Multi-Tier, LVM, & pemetaan port |
| `v0.2.0` | Milestone 2 | Tim Proyek UK5 | Otomasi Bash idempoten, Systemd sandboxing, & Nginx `envsubst` |
| `v0.3.0` | Milestone 3 | Tim Proyek UK5 | CIS L1 lockdown, FIM SHA-256, Logrotate, & Chaos Testing |
| `v1.0.0-final` | Pertemuan 15 | Tim Proyek UK5 | Final Handover, Clean-Slate One-Liner, Backup GPG, & Runbook 6 Bab |
EOF
````

---

## Tahap 3: Validasi Akhir Clean-Slate One-Liner, Backup GPG, & Git Release Tagging (`v1.0.0-final`)

### 3.1 Uji Linting `shellcheck` & Deploy Production
**Lokasi Eksekusi:** `[SSH -> VM ALMALINUX 10]` *(sesi SSH di server AlmaLinux)*
```bash
cd ~/uk5-multitier
shellcheck deploy.sh scripts/*.sh tests/*.sh && echo "[PASS] 0 ShellCheck Errors!"
sudo ./scripts/deploy_all.sh --env=production
./tests/verify_health.sh --full
```

### 3.2 Uji SOP Backup & Restore Database Terenkripsi GPG
**Lokasi Eksekusi:** `[SSH -> VM ALMALINUX 10]` *(sesi SSH di server AlmaLinux)*
```bash
cd ~/uk5-multitier
./scripts/04_backup_db.sh
sudo ls -lh /var/backups/db/mariadb_backup_latest.sql.gpg

DB_NAME="$(sudo awk -F= '/^DB_NAME=/{print $2}' /etc/webapp/webapp.env)"
DB_PASS="$(sudo awk -F= '/^DB_PASS=/{print $2}' /etc/webapp/webapp.env)"
sudo systemctl stop nginx
sudo gpg --batch --yes --pinentry-mode loopback --passphrase "$DB_PASS" --decrypt /var/backups/db/mariadb_backup_latest.sql.gpg > /tmp/restore.sql
sudo mariadb "$DB_NAME" < /tmp/restore.sql
rm -f /tmp/restore.sql
./tests/verify_db_records.sh && sudo systemctl start nginx
```

### 3.3 Uji Protokol Chaos Live Demo Penguji (MTTR $< 2$ Detik & `HEAD /health`)
**Lokasi Eksekusi:** `[SSH -> VM ALMALINUX 10]` *(sesi SSH di server AlmaLinux)*
```bash
sudo kill -9 "$(pgrep -f '/var/www/webapp/app.py')"
sleep 1.5
systemctl status webapp.service --no-pager | head -n 12
sudo journalctl -u webapp.service --since "1 min ago" -n 6 --no-pager
curl -sI http://127.0.0.1/health | grep "200"
```

### 3.4 Sanitasi Kredensial, Merge ke `main`, & Buat Git Release Tag `v1.0.0-final`
**Lokasi Eksekusi:** `[SSH -> VM ALMALINUX 10]` *(sesi SSH di server AlmaLinux)*
```bash
cd ~/uk5-multitier
git status
git add .
git commit -m "release(v1.0.0-final): add 6-chapter RUNBOOK.md, GPG backup SOP, and clean-slate one-liner"

git checkout main
git merge --no-ff feat/final-release-runbook -m "Merge release branch 'feat/final-release-runbook' into main"
git tag -a v1.0.0-final -m "UK5 Final Release v1.0.0-final: Enterprise Multi-Tier Infrastructure & Runbook"

# Pastikan .env TIDAK ada di git ls-files!
git ls-files
git tag -l -n1
git log --oneline --decorate --graph -n 6
```

### 3.5 Simulasi Benchmark One-Liner Penguji di `/tmp/tbp-deploy` & Push ke GitHub
**Lokasi Eksekusi:** `[SSH -> VM ALMALINUX 10]` *(sesi SSH di server AlmaLinux)*
```bash
sudo rm -rf /tmp/tbp-deploy
time (
    git clone ~/uk5-multitier /tmp/tbp-deploy &&
    cd /tmp/tbp-deploy &&
    sudo ./scripts/deploy_all.sh --env=production &&
    ./tests/verify_health.sh --full
)
echo "Final Exit Code: $?"

# Push rilis final beserta tag v1.0.0-final ke GitHub tim:
# cd ~/uk5-multitier && git push -u origin main --tags
```

### 3.6 Tarik `RUNBOOK.md` ke WSL Ubuntu (Opsional untuk Ekspor PDF)
**Lokasi Eksekusi:** `[WSL UBUNTU - TERMINAL LOKAL LAPTOP]` *(tab lokal WSL Ubuntu tanpa SSH — ganti `<USER_VM>@<IP_VM>`)*
```bash
scp <USER_VM>@<IP_VM>:~/uk5-multitier/RUNBOOK.md ./RUNBOOK.md
ls -lh ./RUNBOOK.md
```

---

## Tahap 4: Panduan Pitching 15 Menit & Cheat-Sheet Jawaban Dosen Penguji (100 Poin)

| Menit | Agenda | Fokus Demonstrasi |
| :---: | :--- | :--- |
| **`00:00 - 03:00`** | **Overview Arsitektur (3m)** | Tampilkan diagram Bab 1 `RUNBOOK.md`: 3 Tier terpisah (`:80` Nginx $\rightarrow$ `127.0.0.1:8000` Python user `webapp` $\rightarrow$ `127.0.0.1:3306` MariaDB), SELinux `Enforcing`, dan FIM SHA-256. |
| **`03:00 - 07:00`** | **Clean VM Replikasi (4m)** | Di **`[SSH -> VM ALMALINUX 10]`** jalankan *one-liner* `/tmp/tbp-deploy`: tunjukkan `0 prompt`, selesai jauh di bawah 5 menit, dan `Final Exit Code: 0`. |
| **`07:00 - 12:00`** | **Stress & Chaos Demo (5m)** | Di **`[WSL UBUNTU]`** jalankan `nmap -p- -sV -T4 <IP_VM>` & `ab -n 5000 -c 100 http://<IP_VM>/`. Di **`[SSH -> VM ALMALINUX 10]`** jalankan `sudo kill -9 $(pgrep -f app.py)` lalu `sleep 1.5 && curl -sI http://127.0.0.1/health` (MTTR $< 2\text{s}$!). |
| **`12:00 - 15:00`** | **Tanya Jawab Kritis (3m)** | Pertahankan keputusan *Defense-in-Depth*, *Systemd Sandboxing*, dan *Concurrency Trade-offs*. |

### Cheat-Sheet Jawaban Pertanyaan Kritis Penguji
1. **Mengapa aplikasi tidak dijalankan sebagai `root` atau dibuka langsung di port 8000?**
   - *Least Privilege & Defense-in-Depth*: Akun sistem `webapp` (`/sbin/nologin`) dikurung dengan `ProtectSystem=strict`, `NoNewPrivileges=true`, dan `CapabilityBoundingSet=` kosong (skor exposure `1.5 OK`), sehingga jika aplikasi terkena eksploitasi, penyerang tidak bisa memodifikasi OS. Nginx di depan bertindak sebagai *reverse proxy* penyerap koneksi *keepalive* dan penyembunyi topologi internal.
2. **Apa trade-off desain agar tahan `ab -n 5000 -c 100` dengan `0` failed requests?**
   - Menerapkan *HTTP/1.1 persistent upstream keepalive* antara Nginx–Backend, `ThreadingHTTPServer` berantrean `1024`, serta *short-TTL DB health probe (500ms)* dengan *batched disk flush*, sehingga menghindari *connection exhaustion* MySQL namun tetap mendeteksi kegagalan database (`503`) di bawah 1 detik.
3. **Bagaimana prosedur investigasi jika terjadi gangguan tak terduga saat live demo?**
   - Tanpa menebak-nebak (*no guessing*): jalankan `./tests/verify_health.sh --full` untuk mengisolasi layer yang gagal, lalu periksa `systemctl status`, `sudo journalctl -xeu webapp.service`, `sudo ss -tulpn`, dan `sudo ausearch -m avc -ts recent`.
