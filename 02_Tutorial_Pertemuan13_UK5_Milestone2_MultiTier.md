# Panduan Praktikum Pertemuan 13 (UK5 Milestone 2): Arsitektur Multi-Tier, Otomasi Bash Idempoten, & Systemd Sandboxing

Panduan ini telah diuji langsung untuk kombinasi **Server = VM AlmaLinux 10** (mode **Bridged Adapter**, kompatibel juga dengan Rocky Linux 9–10 / Ubuntu Server 24.04) dan **Client = WSL Ubuntu** di laptop host.

> [!IMPORTANT]
> **Perhatikan Notasi Lokasi Eksekusi di Atas Setiap Blok Perintah:**
> - **`[SSH -> VM ALMALINUX 10]`** = Ketik di tab WSL Ubuntu yang **SUDAH login SSH** ke VM AlmaLinux (ciri prompt: `[user@localhost ~]$`).
> - **`[WSL UBUNTU - TERMINAL LOKAL LAPTOP]`** = Buka **tab baru** WSL Ubuntu lokal di laptop, **JANGAN** di dalam SSH VM (ciri prompt: `user@NAMA-LAPTOP:~$`).

Target **Deliverables Milestone 2 (100 Poin)**:
1. **Master Installer (`deploy.sh`) [35 Poin]**: *Zero-intervention*, *Bash strict mode*, *signal trapping*, *multi-distro*, lulus `shellcheck` (`0 error`), dan **100% idempoten** saat dijalankan berulang kali.
2. **Custom Systemd Unit (`webapp.service`) [25 Poin]**: Berjalan di bawah *dedicated system user* `webapp` (`/sbin/nologin`), *auto-restart* (`Restart=always`), dan *kernel sandboxing* ketat dengan skor `systemd-analyze security` **$\le$ 2.5 OK**.
3. **Nginx Gateway Configuration [20 Poin]**: *Reverse proxy* port `80` ke loopback `127.0.0.1:8000`, meneruskan header IP klien (`X-Real-IP`, `X-Forwarded-For`, `X-Forwarded-Proto`), dan *dynamic templating* via `envsubst`.
4. **Repositori Git & Dokumentasi [20 Poin]**: Struktur direktori standar industri, `README.md` berdiagram arsitektur, `.gitignore` untuk proteksi `.env` (*Zero Hardcoded Credentials*), dan alur *multi-branch* tim.

---

## Arsitektur Sistem Multi-Tier

```mermaid
flowchart TD
    Client["WSL UBUNTU - TERMINAL LOKAL LAPTOP"] -- "HTTP Port 80/TCP" --> Tier1["Tier 1: Nginx Reverse Proxy (/etc/nginx/conf.d/webapp.conf)"]
    subgraph VM["SSH -> VM ALMALINUX 10"]
        Tier1 -- "Loopback HTTP 127.0.0.1:8000 + X-Real-IP" --> Tier2["Tier 2: Python Backend (webapp.service | User: webapp | Sandboxed)"]
        Tier2 -- "Loopback TCP 127.0.0.1:3306" --> Tier3["Tier 3: Isolated MariaDB (bind-address=127.0.0.1)"]
    end
```

---

## Tahap 1: Masuk SSH & Buat Struktur Direktori Proyek Standar

Jika belum masuk SSH, login terlebih dahulu dari WSL Ubuntu:

**Lokasi Eksekusi:** `[WSL UBUNTU - TERMINAL LOKAL LAPTOP]` *(ganti `<USER_VM>@<IP_VM>` dengan user & IP Bridged VM AlmaLinux 10)*
```bash
ssh <USER_VM>@<IP_VM>
```

Setelah masuk ke dalam VM AlmaLinux 10, buat struktur folder standar proyek:

**Lokasi Eksekusi:** `[SSH -> VM ALMALINUX 10]` *(sesi SSH di server AlmaLinux)*
```bash
mkdir -p ~/uk5-multitier/{systemd,configs,scripts,tests,app}
cd ~/uk5-multitier
```

Struktur akhir repositori yang akan terbentuk:
```text
uk5-multitier/
├── .gitignore
├── README.md
├── deploy.sh
├── env.example
├── app/
│   └── app.py
├── configs/
│   ├── database.cnf
│   └── nginx.conf
├── scripts/
│   ├── 01_setup_users.sh
│   ├── 02_install_deps.sh
│   └── 03_configure_sec.sh
├── systemd/
│   └── webapp.service
└── tests/
    └── health_check.sh
```

---

## Tahap 2: Buat File Konfigurasi, Aplikasi Backend, & Unit Systemd

Copy-paste setiap blok pendek di bawah secara berurutan pada sesi **`[SSH -> VM ALMALINUX 10]`**.

### 2.1 File `.gitignore` & `env.example` (Zero Hardcoded Credentials)
**Lokasi Eksekusi:** `[SSH -> VM ALMALINUX 10]` *(sesi SSH di server AlmaLinux)*
```bash
cat << 'EOF' > ~/uk5-multitier/.gitignore
.env
*.log
__pycache__/
EOF

cat << 'EOF' > ~/uk5-multitier/env.example
# Konfigurasi Aplikasi & Reverse Proxy
APP_PORT=8000
DOMAIN_NAME=_

# Konfigurasi Kredensial Database Terisolasi (Ubah pada .env produksi)
DB_HOST=127.0.0.1
DB_PORT=3306
DB_NAME=webapp_db
DB_USER=webapp_user
DB_PASS=GantiPasswordKuat_UK5!
EOF

cp ~/uk5-multitier/env.example ~/uk5-multitier/.env
chmod 0600 ~/uk5-multitier/.env
```

### 2.2 Aplikasi Backend Multi-Tier `app/app.py` (Tier 2)
Berjalan di `127.0.0.1:8000`, membaca kredensial dari environment, memverifikasi koneksi langsung ke MariaDB (`127.0.0.1:3306`), menyimpan statistik kunjungan ke `/var/www/webapp/data/hits.json`, dan mengembalikan JSON status termasuk IP asli klien dari header `X-Real-IP`.

**Lokasi Eksekusi:** `[SSH -> VM ALMALINUX 10]` *(sesi SSH di server AlmaLinux)*
```bash
cat << 'EOF' > ~/uk5-multitier/app/app.py
#!/usr/bin/env python3
import json
import logging
import os
import socket
from datetime import datetime, timezone
from http.server import BaseHTTPRequestHandler, HTTPServer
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

logging.basicConfig(
    filename=str(LOG_FILE),
    level=logging.INFO,
    format="%(asctime)s [%(levelname)s] %(message)s",
)


def check_db():
    conn = pymysql.connect(
        host=DB_HOST, port=DB_PORT, user=DB_USER,
        password=DB_PASS, database=DB_NAME, connect_timeout=3,
    )
    try:
        with conn.cursor() as cur:
            cur.execute("SELECT VERSION();")
            version = cur.fetchone()[0]
        return {"connected": True, "version": version}
    finally:
        conn.close()


def increment_hits():
    count = 0
    if DATA_FILE.exists():
        try:
            count = json.loads(DATA_FILE.read_text(encoding="utf-8")).get("hits", 0)
        except Exception:
            count = 0
    count += 1
    DATA_FILE.write_text(json.dumps({"hits": count}), encoding="utf-8")
    return count


class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        client_ip = self.headers.get("X-Real-IP", self.client_address[0])
        proto = self.headers.get("X-Forwarded-Proto", "http")
        try:
            db_info = check_db()
            hits = increment_hits()
            status_code = 200
            payload = {
                "status": "healthy",
                "service": "Enterprise Multi-Tier Backend (UK5 Milestone 2)",
                "hostname": socket.gethostname(),
                "pid": os.getpid(),
                "client_real_ip": client_ip,
                "forwarded_proto": proto,
                "total_hits": hits,
                "database": db_info,
                "timestamp": datetime.now(timezone.utc).isoformat(),
            }
        except Exception as exc:
            status_code = 500
            payload = {"status": "error", "detail": str(exc)}

        logging.info("GET %s from %s -> %s", self.path, client_ip, status_code)
        body = (json.dumps(payload, indent=2) + "\n").encode("utf-8")
        self.send_response(status_code)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

    def log_message(self, fmt, *args):
        return


if __name__ == "__main__":
    server = HTTPServer(("127.0.0.1", APP_PORT), Handler)
    logging.info("Starting backend on 127.0.0.1:%d (PID %d)", APP_PORT, os.getpid())
    server.serve_forever()
EOF
```

### 2.3 Template Nginx (`envsubst`) & Konfigurasi Isolasi Database
**Lokasi Eksekusi:** `[SSH -> VM ALMALINUX 10]` *(sesi SSH di server AlmaLinux)*
```bash
cat << 'EOF' > ~/uk5-multitier/configs/nginx.conf
server {
    listen 80;
    server_name ${DOMAIN_NAME};

    location / {
        proxy_pass http://127.0.0.1:${APP_PORT};
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_connect_timeout 5s;
        proxy_read_timeout 60s;
    }
}
EOF

cat << 'EOF' > ~/uk5-multitier/configs/database.cnf
[mysqld]
# Isolasi Tier 3: Database hanya mendengarkan koneksi internal loopback
bind-address = 127.0.0.1
symbolic-links = 0
EOF
```

### 2.4 Custom Systemd Service dengan Kernel Sandboxing Ketat (`systemd/webapp.service`)
> [!TIP]
> Kombinasi pembatasan sistem file, *capabilities*, dan *syscall* di bawah menghasilkan skor `systemd-analyze security webapp.service` sebesar **~1.5 OK** (hijau, jauh di bawah ambang aman `3.5`).

**Lokasi Eksekusi:** `[SSH -> VM ALMALINUX 10]` *(sesi SSH di server AlmaLinux)*
```bash
cat << 'EOF' > ~/uk5-multitier/systemd/webapp.service
[Unit]
Description=Enterprise Multi-Tier Backend Application Service
After=network.target mariadb.service
Wants=mariadb.service

[Service]
Type=simple
User=webapp
Group=webapp
WorkingDirectory=/var/www/webapp
EnvironmentFile=/etc/webapp/webapp.env
ExecStart=/usr/bin/python3 /var/www/webapp/app.py
Restart=always
RestartSec=5s

# Security Hardening & Kernel Sandboxing
ProtectSystem=strict
ProtectHome=true
PrivateTmp=true
NoNewPrivileges=true
ReadWritePaths=/var/www/webapp/data /var/log/webapp

# Isolasi Namespace & Syscall Ketat
PrivateDevices=true
ProtectKernelTunables=true
ProtectKernelModules=true
ProtectKernelLogs=true
ProtectControlGroups=true
ProtectClock=true
ProtectHostname=true
ProtectProc=invisible
ProcSubset=pid
RestrictSUIDSGID=true
RestrictNamespaces=true
RestrictRealtime=true
LockPersonality=true
CapabilityBoundingSet=
AmbientCapabilities=
RestrictAddressFamilies=AF_INET AF_INET6 AF_UNIX
SystemCallArchitectures=native
SystemCallFilter=@system-service
UMask=0027

[Install]
WantedBy=multi-user.target
EOF
```

---

## Tahap 3: Buat Modul Otomasi Bash Idempoten (`scripts/`, `deploy.sh`, & `tests/`)

### 3.1 Modul 1: `scripts/01_setup_users.sh`
**Lokasi Eksekusi:** `[SSH -> VM ALMALINUX 10]` *(sesi SSH di server AlmaLinux)*
```bash
cat << 'EOF' > ~/uk5-multitier/scripts/01_setup_users.sh
#!/usr/bin/env bash
set -euo pipefail
IFS=$'\n\t'

error_handler() {
    local line_no=$1
    local last_command=$2
    echo "[CRITICAL ERROR] (01_setup_users.sh) Perintah '$last_command' gagal di baris $line_no!" >&2
    exit 1
}
trap 'error_handler ${LINENO} "$BASH_COMMAND"' ERR
trap 'echo "[INFO] Skrip dibatalkan oleh pengguna."; exit 130' INT TERM

echo "[STEP 1/3] Menyiapkan dedicated system user & direktori kerja idempoten..."

getent group webapp >/dev/null || sudo groupadd -r webapp

if ! id -u webapp >/dev/null 2>&1; then
    sudo useradd -r -g webapp -s /sbin/nologin -d /var/www/webapp -m -c "Web Application Daemon" webapp
    echo "[SUCCESS] User sistem 'webapp' berhasil dibuat."
else
    echo "[INFO] User sistem 'webapp' sudah tersedia (idempoten)."
fi

[ -d /var/www/webapp/data ] || sudo mkdir -p /var/www/webapp/data
[ -d /var/log/webapp ] || sudo mkdir -p /var/log/webapp
[ -d /etc/webapp ] || sudo mkdir -p /etc/webapp

sudo chown -R webapp:webapp /var/www/webapp /var/log/webapp
sudo chmod 0750 /var/www/webapp /var/www/webapp/data /var/log/webapp
sudo chmod 0750 /etc/webapp

echo "[OK] Provisioning user dan direktori selesai."
EOF
```

### 3.2 Modul 2: `scripts/02_install_deps.sh` (Deteksi Multi-Distro Non-Interaktif)
*(Sudah otomatis memasang `dnf-plugins-core`, mengaktifkan `crb` + `epel-release`, menggunakan nama paket case-sensitive `python3-PyMySQL` yang tepat di AlmaLinux 10, serta memasang `git` & `ShellCheck`)*:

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

echo "[STEP 2/3] Mendeteksi distribusi OS & memasang paket secara non-interaktif..."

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
        echo "[INFO] Terdeteksi RHEL family ($OS_ID). Menjalankan instalasi via dnf..."
        sudo dnf install -y dnf-plugins-core >/dev/null 2>&1 || true
        sudo dnf config-manager --set-enabled crb >/dev/null 2>&1 || true
        sudo dnf install -y epel-release >/dev/null 2>&1 || true
        sudo dnf install -y nginx mariadb-server python3 python3-pip python3-PyMySQL gettext curl ShellCheck git
        ;;
    ubuntu|debian)
        echo "[INFO] Terdeteksi Debian/Ubuntu family ($OS_ID). Menjalankan instalasi via apt-get..."
        export DEBIAN_FRONTEND=noninteractive
        sudo apt-get update -y
        sudo apt-get install -y nginx mariadb-server python3 python3-pip python3-pymysql gettext-base curl shellcheck git
        ;;
    *)
        echo "[ERROR] Distro '$OS_ID' belum didukung!" >&2
        exit 1
        ;;
esac

echo "[OK] Instalasi seluruh dependensi paket selesai."
EOF
```

### 3.3 Modul 3: `scripts/03_configure_sec.sh` (Dipecah 2 Blok Pendek agar Aman Copy-Paste)

**Blok 1/2 untuk `03_configure_sec.sh`:**
**Lokasi Eksekusi:** `[SSH -> VM ALMALINUX 10]` *(sesi SSH di server AlmaLinux)*
```bash
cat << 'EOF' > ~/uk5-multitier/scripts/03_configure_sec.sh
#!/usr/bin/env bash
set -euo pipefail
IFS=$'\n\t'

error_handler() {
    local line_no=$1
    local last_command=$2
    echo "[CRITICAL ERROR] (03_configure_sec.sh) Perintah '$last_command' gagal di baris $line_no!" >&2
    exit 1
}
trap 'error_handler ${LINENO} "$BASH_COMMAND"' ERR
trap 'echo "[INFO] Skrip dibatalkan oleh pengguna."; exit 130' INT TERM

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
PROJECT_ROOT="$(cd "$SCRIPT_DIR/.." && pwd)"

echo "[STEP 3/3] Mengonfigurasi Database, Backend Service, SELinux/Firewall, & Nginx Proxy..."

: "${APP_PORT:?Variabel APP_PORT wajib didefinisikan!}"
: "${DOMAIN_NAME:?Variabel DOMAIN_NAME wajib didefinisikan!}"
: "${DB_NAME:?Variabel DB_NAME wajib didefinisikan!}"
: "${DB_USER:?Variabel DB_USER wajib didefinisikan!}"
: "${DB_PASS:?Variabel DB_PASS wajib didefinisikan!}"

if [ -d /etc/my.cnf.d ]; then
    sudo install -m 0644 "$PROJECT_ROOT/configs/database.cnf" /etc/my.cnf.d/99-webapp-hardening.cnf
elif [ -d /etc/mysql/mariadb.conf.d ]; then
    sudo install -m 0644 "$PROJECT_ROOT/configs/database.cnf" /etc/mysql/mariadb.conf.d/99-webapp-hardening.cnf
fi

sudo systemctl enable --now mariadb
sudo systemctl restart mariadb

sudo mariadb <<SQL
CREATE DATABASE IF NOT EXISTS \`${DB_NAME}\`;
CREATE USER IF NOT EXISTS '${DB_USER}'@'127.0.0.1' IDENTIFIED BY '${DB_PASS}';
CREATE USER IF NOT EXISTS '${DB_USER}'@'localhost' IDENTIFIED BY '${DB_PASS}';
ALTER USER '${DB_USER}'@'127.0.0.1' IDENTIFIED BY '${DB_PASS}';
ALTER USER '${DB_USER}'@'localhost' IDENTIFIED BY '${DB_PASS}';
GRANT ALL PRIVILEGES ON \`${DB_NAME}\`.* TO '${DB_USER}'@'127.0.0.1';
GRANT ALL PRIVILEGES ON \`${DB_NAME}\`.* TO '${DB_USER}'@'localhost';
FLUSH PRIVILEGES;
SQL
EOF
```

**Blok 2/2 untuk `03_configure_sec.sh`:**
**Lokasi Eksekusi:** `[SSH -> VM ALMALINUX 10]` *(sesi SSH di server AlmaLinux)*
```bash
cat << 'EOF' >> ~/uk5-multitier/scripts/03_configure_sec.sh

sudo install -o root -g webapp -m 0640 "$PROJECT_ROOT/.env" /etc/webapp/webapp.env
sudo install -o webapp -g webapp -m 0750 "$PROJECT_ROOT/app/app.py" /var/www/webapp/app.py

sudo install -m 0644 "$PROJECT_ROOT/systemd/webapp.service" /etc/systemd/system/webapp.service
if command -v restorecon >/dev/null 2>&1; then
    sudo restorecon -v /etc/systemd/system/webapp.service /var/www/webapp/app.py >/dev/null
fi
sudo systemctl daemon-reload
sudo systemctl enable --now webapp.service
sudo systemctl restart webapp.service

if [ -f /etc/redhat-release ]; then
    sudo tee /etc/nginx/nginx.conf > /dev/null << 'NGINX_MAIN'
user nginx;
worker_processes auto;
error_log /var/log/nginx/error.log notice;
pid /run/nginx.pid;
include /usr/share/nginx/modules/*.conf;

events {
    worker_connections 1024;
}

http {
    log_format main '$remote_addr - $remote_user [$time_local] "$request" '
                    '$status $body_bytes_sent "$http_referer" '
                    '"$http_user_agent" "$http_x_forwarded_for"';
    access_log /var/log/nginx/access.log main;
    sendfile on;
    tcp_nopush on;
    keepalive_timeout 65;
    include /etc/nginx/mime.types;
    default_type application/octet-stream;
    include /etc/nginx/conf.d/*.conf;
}
NGINX_MAIN
    sudo rm -f /etc/nginx/conf.d/uk4-app.conf
elif [ -d /etc/nginx/sites-enabled ]; then
    sudo rm -f /etc/nginx/sites-enabled/default
fi

# shellcheck disable=SC2016
envsubst '${APP_PORT} ${DOMAIN_NAME}' < "$PROJECT_ROOT/configs/nginx.conf" | sudo tee /etc/nginx/conf.d/webapp.conf > /dev/null
sudo nginx -t

if command -v getenforce >/dev/null 2>&1 && [ "$(getenforce)" != "Disabled" ]; then
    sudo setsebool -P httpd_can_network_connect on
fi

if systemctl is-active --quiet firewalld; then
    sudo firewall-cmd --permanent --zone=public --add-service=http >/dev/null
    sudo firewall-cmd --reload >/dev/null
fi

sudo systemctl enable --now nginx
sudo systemctl restart nginx

echo "[OK] Seluruh layanan Multi-Tier aktif dan terkonfigurasi."
EOF
```

### 3.4 Master Idempotent Installer `deploy.sh` & Automated Test `tests/health_check.sh`
**Lokasi Eksekusi:** `[SSH -> VM ALMALINUX 10]` *(sesi SSH di server AlmaLinux)*
```bash
cat << 'EOF' > ~/uk5-multitier/deploy.sh
#!/usr/bin/env bash
# Master Idempotent Installer - UK5 Milestone 2
set -euo pipefail
IFS=$'\n\t'

error_handler() {
    local line_no=$1
    local last_command=$2
    echo "[CRITICAL ERROR] (deploy.sh) Perintah '$last_command' gagal di baris $line_no!" >&2
    exit 1
}
trap 'error_handler ${LINENO} "$BASH_COMMAND"' ERR
trap 'echo "[INFO] Deployment dibatalkan oleh pengguna."; exit 130' INT TERM

PROJECT_ROOT="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
ENV_FILE="$PROJECT_ROOT/.env"

echo "============================================================"
echo " MEMULAI DEPLOYMENT OTOMATIS MULTI-TIER (IDEMPOTENT MODE)"
echo "============================================================"

if [ -f "$ENV_FILE" ]; then
    chmod 0600 "$ENV_FILE"
    set -a
    # shellcheck source=/dev/null
    source "$ENV_FILE"
    set +a
else
    echo "[ERROR] File .env tidak ditemukan! Salin terlebih dahulu dari env.example." >&2
    exit 1
fi

: "${APP_PORT:?Variabel APP_PORT wajib didefinisikan!}"
: "${DOMAIN_NAME:?Variabel DOMAIN_NAME wajib didefinisikan!}"
: "${DB_NAME:?Variabel DB_NAME wajib didefinisikan!}"
: "${DB_USER:?Variabel DB_USER wajib didefinisikan!}"
: "${DB_PASS:?Variabel DB_PASS wajib didefinisikan!}"

bash "$PROJECT_ROOT/scripts/01_setup_users.sh"
bash "$PROJECT_ROOT/scripts/02_install_deps.sh"
bash "$PROJECT_ROOT/scripts/03_configure_sec.sh"

echo "============================================================"
echo " [SUCCESS] DEPLOYMENT SELESAI TANPA INTERVENSI MANUAL!"
echo "============================================================"
EOF

cat << 'EOF' > ~/uk5-multitier/tests/health_check.sh
#!/usr/bin/env bash
set -euo pipefail
IFS=$'\n\t'

error_handler() {
    local line_no=$1
    local last_command=$2
    echo "[TEST FAILED] Perintah '$last_command' gagal di baris $line_no!" >&2
    exit 1
}
trap 'error_handler ${LINENO} "$BASH_COMMAND"' ERR
trap 'echo "[INFO] Pengujian dihentikan."; exit 130' INT TERM

echo "=== [1/5] Verifikasi Status Layanan Systemd ==="
systemctl is-active --quiet mariadb.service && echo "[PASS] mariadb.service aktif"
systemctl is-active --quiet webapp.service && echo "[PASS] webapp.service aktif"
systemctl is-active --quiet nginx.service && echo "[PASS] nginx.service aktif"

echo "=== [2/5] Verifikasi Isolasi Loopback Port (Backend 8000 & DB 3306) ==="
sudo ss -tulpn | grep -E "127\.0\.0\.1:(8000|3306)"

echo "=== [3/5] Smoke Test End-to-End via Nginx Reverse Proxy (Port 80) ==="
RESPONSE="$(curl -fsS http://127.0.0.1/)"
echo "$RESPONSE"
echo "$RESPONSE" | grep -q '"status": "healthy"' && echo "[PASS] End-to-End HTTP -> App -> MariaDB sukses!"

echo "=== [4/5] Uji Self-Healing (Auto-Restart setelah SIGKILL) ==="
OLD_PID="$(systemctl show --property MainPID --value webapp.service)"
echo "[INFO] Mengirim kill -9 ke MainPID lama: $OLD_PID"
sudo kill -9 "$OLD_PID"
sleep 6
NEW_PID="$(systemctl show --property MainPID --value webapp.service)"
systemctl is-active --quiet webapp.service
echo "[PASS] Self-healing sukses! webapp.service bangkit kembali dengan PID baru: $NEW_PID"

echo "=== [5/5] Audit Exposure Score Systemd Sandboxing ==="
systemd-analyze security webapp.service | tail -n 3
EOF
```

### 3.5 Dokumentasi `README.md` Proyek
**Lokasi Eksekusi:** `[SSH -> VM ALMALINUX 10]` *(sesi SSH di server AlmaLinux)*
````bash
cat << 'EOF' > ~/uk5-multitier/README.md
# UK5 Milestone 2: Enterprise Multi-Tier Architecture & Automated Provisioning

Proyek otomasi infrastruktur *multi-tier* idempoten berbasis Bash (Strict Mode + Error Trapping), Custom Systemd Sandboxed Service, Nginx Reverse Proxy, dan MariaDB Terisolasi.

## Diagram Arsitektur Multi-Tier

```mermaid
flowchart LR
    Client["Public / Admin Client"] -- "HTTP :80" --> Nginx["Tier 1: Nginx Reverse Proxy"]
    Nginx -- "Loopback 127.0.0.1:8000" --> App["Tier 2: Python Backend (webapp.service)"]
    App -- "Loopback 127.0.0.1:3306" --> DB["Tier 3: Isolated MariaDB"]
```

## Struktur Direktori
- `deploy.sh` : Master Idempotent Installer (*zero-intervention*).
- `env.example` : Template variabel lingkungan tanpa kredensial *hardcoded*.
- `app/app.py` : Layanan backend Python terintegrasi MariaDB.
- `systemd/webapp.service` : Unit systemd non-root (`webapp`) dengan *kernel sandboxing*.
- `configs/` : Template dinamis Nginx (`envsubst`) dan konfigurasi isolasi MariaDB.
- `scripts/` : Modul bernomor urut (`01_setup_users.sh`, `02_install_deps.sh`, `03_configure_sec.sh`).
- `tests/health_check.sh` : Pengujian otomatis *smoke test*, *self-healing* (`SIGKILL`), dan *security audit*.

## Cara Menjalankan (Quick Start Satu Baris)

```bash
cp env.example .env && chmod 0600 .env && ./deploy.sh
```
EOF

chmod +x ~/uk5-multitier/deploy.sh ~/uk5-multitier/scripts/*.sh ~/uk5-multitier/tests/health_check.sh
````

---

## Tahap 4: Eksekusi Idempotensi 2x, Validasi `shellcheck`, & Pengujian Eksternal

**Lokasi Eksekusi:** `[SSH -> VM ALMALINUX 10]` *(sesi SSH di server AlmaLinux)*
```bash
cd ~/uk5-multitier

# 1. Eksekusi Pertama (Provisioning awal)
./deploy.sh

# 2. Eksekusi Kedua berturut-turut (Bukti 100% Idempoten tanpa error!)
./deploy.sh

# 3. Validasi bebas error linting ShellCheck
shellcheck deploy.sh scripts/*.sh tests/health_check.sh && echo "[PASS] 0 ShellCheck Warnings/Errors!"

# 4. Jalankan rangkaian verifikasi layanan, self-healing kill -9, & exposure score
systemctl list-dependencies webapp.service | head -n 15
./tests/health_check.sh
```

Selanjutnya uji akses HTTP port 80 dari luar VM menggunakan tab lokal WSL Ubuntu:

**Lokasi Eksekusi:** `[WSL UBUNTU - TERMINAL LOKAL LAPTOP]` *(tab lokal WSL Ubuntu tanpa SSH — ganti `<IP_VM>` dengan IP Bridged VM AlmaLinux 10!)*
```bash
curl -i http://<IP_VM>
curl -s http://<IP_VM>
```
> **Simpan Screenshot Milestone 2:**
> 1. Bukti `./deploy.sh` ke-2 sukses + `[PASS] 0 ShellCheck Warnings/Errors!` di tab **`[SSH -> VM ALMALINUX 10]`**.
> 2. Output `./tests/health_check.sh` di tab **`[SSH -> VM ALMALINUX 10]`** (terlihat `Self-healing sukses` PID berganti + `Overall exposure level: 1.5 OK`).
> 3. Output `curl -i http://<IP_VM>` di tab **`[WSL UBUNTU]`** yang menampilkan `"client_real_ip"` berupa IP laptop kamu!

---

## Tahap 5: Tata Kelola Git Multi-Branch & Push ke GitHub (20 Poin)

**Lokasi Eksekusi:** `[SSH -> VM ALMALINUX 10]` *(sesi SSH di server AlmaLinux — ganti nama & email dengan identitasmu)*
```bash
cd ~/uk5-multitier
git init -b main
git config user.name "Nama Lengkap Kamu"
git config user.email "emailkamu@student.uns.ac.id"

# 1. Commit struktur dasar pada branch main
git add .gitignore env.example README.md deploy.sh
git commit -m "chore: init standard repo structure and master deploy.sh"

# 2. Branch fitur otomasi Bash lalu merge --no-ff ke main
git checkout -b feat/bash-provisioning
git add scripts/
git commit -m "feat(scripts): add strict-mode idempotent provisioning modules"
git checkout main
git merge --no-ff feat/bash-provisioning -m "Merge branch 'feat/bash-provisioning' into main"

# 3. Branch fitur Systemd Sandboxing & Nginx Gateway lalu merge --no-ff ke main
git checkout -b feat/systemd-nginx-gateway
git add app/ systemd/ configs/ tests/
git commit -m "feat(service): add sandboxed webapp.service, nginx template, and health check"
git checkout main
git merge --no-ff feat/systemd-nginx-gateway -m "Merge branch 'feat/systemd-nginx-gateway' into main"

# 4. Tampilkan bukti .env tidak ikut ter-commit & grafik percabangan Git
git status
git log --oneline --graph --all
```
*(Untuk push ke GitHub, buat repository kosong di GitHub lalu jalankan: `git remote add origin https://github.com/<USERNAME>/<NAMA_REPO>.git && git push -u origin --all`).*
