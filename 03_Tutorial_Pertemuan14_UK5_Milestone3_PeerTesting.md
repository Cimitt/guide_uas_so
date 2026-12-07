# Panduan Praktikum Pertemuan 14 (UK5 Milestone 3): Network Isolation, CIS Hardening, FIM, Chaos Engineering, & Peer Testing

Panduan ini melanjutkan langsung repositori `~/uk5-multitier` dari **Pertemuan 13 (Milestone 2)** dan disusun secara **general** untuk seluruh tim/mahasiswa agar mencapai **100 Poin Rubrik Milestone 3**:

1. **Pertahanan Tim — Network Hardening [25 Poin]**: Isolasi penuh MariaDB (`bind-address = 127.0.0.1`, `skip-name-resolve = 1`), *multi-zone firewalld lockdown* (hanya port `22/tcp` SSH & `80/tcp` HTTP yang terbuka ke luar; port `3306`, `8000`, dan `9090` tertutup rapat), SSH *key-only*, serta simulasi **Linux Network Namespace (`ip netns` & `veth`)**.
2. **Pertahanan Tim — Ketahanan Chaos, CIS Hardening, & FIM [25 Poin]**: Otomasi *CIS Level 1 Security Lockdown* di `03_configure_sec.sh`, **File Integrity Monitoring (FIM)** berbasis SHA-256 (`/var/log/sys_baseline.sha256` + cron `/usr/local/bin/check_integrity.sh`), manajemen rotasi log `/etc/logrotate.d/stack`, *self-healing systemd* **$< 5$ detik**, dan **Custom HTTP 503** bersih tanpa kebocoran *stack trace* saat database mati.
3. **Tim Penguji (Auditor) — Pengujian Black-Box & Chaos [25 Poin]**: Audit replikasi `time ./deploy.sh`, pemindaian penuh 65.535 port dengan **Nmap (`nmap -p- -sV -T4`)**, uji beban tinggi **ApacheBench (`ab -n 5000 -c 100` $\rightarrow$ $> 500$ RPS, 0 gagal, $< 50\text{ms}$)**, dan **3 Skenario Chaos Fault Injection**.
4. **Tim Penguji (Auditor) — Kualitas Peer Review Report [25 Poin]**: Template laporan audit silang 6 bagian lengkap siap pakai.

---

## Topologi Pertahanan & Pengujian Silang

```mermaid
flowchart TD
    Auditor["WSL UBUNTU - TERMINAL LOKAL LAPTOP | Nmap + ApacheBench + Curl"] -- "TCP :22 (SSH Key) & :80 (HTTP)" --> FW["Firewalld Public Zone (Drop :3306, :8000, :9090)"]
    subgraph AlmaVM["SSH -> VM ALMALINUX 10"]
        FW --> Nginx["Tier 1: Nginx Gateway (Keepalive + No Server Tokens)"]
        Nginx -- "Loopback 127.0.0.1:8000" --> App["Tier 2: Multi-Threaded Python Backend (RestartSec=2s | Custom 503)"]
        App -- "Loopback 127.0.0.1:3306" --> DB["Tier 3: Isolated MariaDB (skip-name-resolve=1)"]
        FIM["FIM SHA-256 + Cron + Logrotate"] -. "Monitors" .-> Nginx
        FIM -. "Monitors" .-> App
        NetNS["Linux NetNS: db-isolated (veth 10.200.1.2/24)"]
    end
```

> [!IMPORTANT]
> **Perhatikan Notasi Lokasi Eksekusi di Atas Setiap Blok Perintah:**
> - **`[SSH -> VM ALMALINUX 10]`** = Ketik di tab WSL Ubuntu yang **SUDAH login SSH** ke VM AlmaLinux (ciri prompt: `[user@localhost ~]$`).
> - **`[WSL UBUNTU - TERMINAL LOKAL LAPTOP]`** = Buka **tab baru** WSL Ubuntu lokal di laptop untuk menjalankan `nmap` & `ab`, **JANGAN** di dalam SSH VM (ciri prompt: `user@NAMA-LAPTOP:~$`)! Seluruh blok panjang juga sudah dipecah pendek ($\le 55$ baris) agar aman di-*copy-paste*.

---

## Bagian 1: Upgrade Repositori `~/uk5-multitier` untuk Pertahanan Milestone 3 (50 Poin)

**Lokasi Eksekusi:** `[SSH -> VM ALMALINUX 10]` *(sesi SSH di server AlmaLinux)*
```bash
cd ~/uk5-multitier
git checkout main 2>/dev/null || true
git checkout -b feat/milestone3-hardening-fim
```

### 1.1 Perketat Konfigurasi MariaDB, Nginx High-Concurrency, & Logrotate (`configs/`)
**Lokasi Eksekusi:** `[SSH -> VM ALMALINUX 10]` *(sesi SSH di server AlmaLinux)*
```bash
cat << 'EOF' > ~/uk5-multitier/configs/database.cnf
[mysqld]
bind-address = 127.0.0.1
skip-name-resolve = 1
symbolic-links = 0
max_connections = 300
EOF

cat << 'EOF' > ~/uk5-multitier/configs/nginx.conf
upstream webapp_backend {
    server 127.0.0.1:${APP_PORT};
    keepalive 64;
}

server {
    listen 80;
    server_name ${DOMAIN_NAME};
    server_tokens off;

    location / {
        proxy_pass http://webapp_backend;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_connect_timeout 3s;
        proxy_read_timeout 30s;
    }
}
EOF

cat << 'EOF' > ~/uk5-multitier/configs/logrotate-stack.conf
/var/log/webapp/*.log {
    daily
    missingok
    rotate 30
    compress
    delaycompress
    notifempty
    create 0640 webapp webapp
}

/var/log/nginx/*.log {
    daily
    missingok
    rotate 30
    compress
    delaycompress
    notifempty
    sharedscripts
    create 0640 nginx root
    postrotate
        systemctl reload nginx >/dev/null 2>&1 || true
    endscript
}
EOF
```

### 1.2 Upgrade Aplikasi Backend `app/app.py` (Multi-Threaded $> 500$ RPS + Custom HTTP 503 Tanpa Stack Trace)
Dipecah menjadi **2 blok pendek**:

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
            logging.error("Database connection failure contained: %s", type(exc).__name__)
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

    def do_GET(self):
        client_ip = self.headers.get("X-Real-IP", self.client_address[0])
        proto = self.headers.get("X-Forwarded-Proto", "http")
        try:
            db_info = check_db()
            hits = increment_hits()
            status_code = 200
            payload = {
                "status": "healthy",
                "service": "Enterprise Multi-Tier Backend (UK5 Milestone 3)",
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
            logging.warning("GET %s from %s -> 503 (Clean maintenance response)", self.path, client_ip)

        body = (json.dumps(payload) + "\n").encode("utf-8")
        self.send_response(status_code)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

    def log_message(self, fmt, *args):
        return


if __name__ == "__main__":
    server = HighPerfServer(("127.0.0.1", APP_PORT), Handler)
    logging.info("Starting threaded backend on 127.0.0.1:%d (PID %d)", APP_PORT, os.getpid())
    server.serve_forever()
EOF
```

### 1.3 Percepat Self-Healing Systemd $< 5$ Detik (`systemd/webapp.service`) & Buat Skrip FIM (`scripts/check_integrity.sh`)
**Lokasi Eksekusi:** `[SSH -> VM ALMALINUX 10]` *(sesi SSH di server AlmaLinux)*
```bash
cat << 'EOF' > ~/uk5-multitier/systemd/webapp.service
[Unit]
Description=Enterprise Multi-Tier Backend Application Service
After=network.target mariadb.service
Wants=mariadb.service
StartLimitIntervalSec=0

[Service]
Type=simple
User=webapp
Group=webapp
WorkingDirectory=/var/www/webapp
EnvironmentFile=/etc/webapp/webapp.env
ExecStart=/usr/bin/python3 /var/www/webapp/app.py
Restart=always
RestartSec=2s
LimitNOFILE=65535

ProtectSystem=strict
ProtectHome=true
PrivateTmp=true
NoNewPrivileges=true
ReadWritePaths=/var/www/webapp/data /var/log/webapp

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

cat << 'EOF' > ~/uk5-multitier/scripts/check_integrity.sh
#!/usr/bin/env bash
set -euo pipefail
IFS=$'\n\t'

if [ "$(id -u)" -ne 0 ]; then
    exec sudo "$0" "$@"
fi

BASELINE="/var/log/sys_baseline.sha256"

if [ ! -f "$BASELINE" ]; then
    logger -p auth.alert "[SECURITY ALERT] Baseline FIM ($BASELINE) hilang atau belum diinisialisasi!"
    echo "[SECURITY ALERT] Baseline FIM ($BASELINE) hilang!" >&2
    exit 1
fi

if ! sha256sum -c "$BASELINE" --status 2>/dev/null; then
    logger -p auth.alert "[SECURITY ALERT] Perubahan file konfigurasi ilegal terdeteksi!"
    echo "[SECURITY ALERT] Perubahan file konfigurasi ilegal terdeteksi!" >&2
    sha256sum -c "$BASELINE" || true
    exit 1
fi

echo "[FIM OK] Seluruh hash SHA-256 file konfigurasi kritis valid."
exit 0
EOF
```

### 1.4 Update `02_install_deps.sh` & `03_configure_sec.sh` (Dipecah 4 Blok Pendek)

**Blok 1/4 — `02_install_deps.sh`:**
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
        sudo dnf install -y nginx mariadb-server python3 python3-pip python3-PyMySQL gettext curl ShellCheck logrotate cronie iproute procps-ng git
        ;;
    ubuntu|debian)
        echo "[INFO] Terdeteksi Debian/Ubuntu family ($OS_ID). Menjalankan instalasi via apt-get..."
        export DEBIAN_FRONTEND=noninteractive
        sudo apt-get update -y
        sudo apt-get install -y nginx mariadb-server python3 python3-pip python3-pymysql gettext-base curl shellcheck logrotate cron iproute2 procps git
        ;;
    *)
        echo "[ERROR] Distro '$OS_ID' belum didukung!" >&2
        exit 1
        ;;
esac

echo "[OK] Instalasi seluruh dependensi paket selesai."
EOF
```

**Blok 2/4 — Bagian Awal `03_configure_sec.sh` (CIS Level 1 Hardening & MariaDB):**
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

echo "[STEP 3/3] Mengonfigurasi CIS Hardening, Isolasi DB, Firewalld, Nginx, Logrotate, & FIM..."

: "${APP_PORT:?Variabel APP_PORT wajib didefinisikan!}"
: "${DOMAIN_NAME:?Variabel DOMAIN_NAME wajib didefinisikan!}"
: "${DB_NAME:?Variabel DB_NAME wajib didefinisikan!}"
: "${DB_USER:?Variabel DB_USER wajib didefinisikan!}"
: "${DB_PASS:?Variabel DB_PASS wajib didefinisikan!}"

echo "[SEC] Menerapkan CIS Level 1 OS Hardening..."
LEGACY_UNITS=(telnet.socket rsh.socket rexec.socket tftp.socket avahi-daemon.service avahi-daemon.socket cockpit.socket cockpit.service)
for unit in "${LEGACY_UNITS[@]}"; do
    if systemctl list-unit-files "$unit" >/dev/null 2>&1; then
        sudo systemctl disable --now "$unit" >/dev/null 2>&1 || true
    fi
done

sudo chmod 0600 /etc/shadow /etc/gshadow
sudo chmod 0644 /etc/passwd /etc/group
sudo chmod 0440 /etc/sudoers

SYS_ACCOUNTS=(bin daemon adm lp sync shutdown halt mail operator games ftp)
for acct in "${SYS_ACCOUNTS[@]}"; do
    if id "$acct" >/dev/null 2>&1; then
        sudo usermod -L "$acct" >/dev/null 2>&1 || true
        if [ "$acct" != "sync" ] && [ "$acct" != "shutdown" ] && [ "$acct" != "halt" ]; then
            sudo usermod -s /sbin/nologin "$acct" >/dev/null 2>&1 || true
        fi
    fi
done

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

**Blok 3/4 — Bagian Tengah `03_configure_sec.sh` (Backend, Systemd, & Nginx):**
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
    worker_connections 2048;
}

http {
    server_tokens off;
    log_format main '$remote_addr - $remote_user [$time_local] "$request" '
                    '$status $body_bytes_sent "$http_referer" '
                    '"$http_user_agent" "$http_x_forwarded_for"';
    access_log /var/log/nginx/access.log main;
    sendfile on;
    tcp_nopush on;
    tcp_nodelay on;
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
EOF
```

**Blok 4/4 — Bagian Akhir `03_configure_sec.sh` (Firewalld Lockdown, Logrotate, & FIM):**
**Lokasi Eksekusi:** `[SSH -> VM ALMALINUX 10]` *(sesi SSH di server AlmaLinux)*
```bash
cat << 'EOF' >> ~/uk5-multitier/scripts/03_configure_sec.sh

if command -v getenforce >/dev/null 2>&1 && [ "$(getenforce)" != "Disabled" ]; then
    sudo setsebool -P httpd_can_network_connect on
fi

if systemctl is-active --quiet firewalld; then
    echo "[SEC] Mengunci Firewalld zona public: hanya mengizinkan layanan ssh (22) & http (80)..."
    sudo firewall-cmd --permanent --zone=public --add-service=ssh >/dev/null
    sudo firewall-cmd --permanent --zone=public --add-service=http >/dev/null

    while IFS= read -r svc; do
        [ -z "$svc" ] && continue
        if [ "$svc" != "ssh" ] && [ "$svc" != "http" ]; then
            sudo firewall-cmd --permanent --zone=public --remove-service="$svc" >/dev/null || true
        fi
    done < <(sudo firewall-cmd --permanent --zone=public --list-services | tr ' ' '\n')

    while IFS= read -r prt; do
        [ -z "$prt" ] && continue
        sudo firewall-cmd --permanent --zone=public --remove-port="$prt" >/dev/null || true
    done < <(sudo firewall-cmd --permanent --zone=public --list-ports | tr ' ' '\n')

    while IFS= read -r rule; do
        [ -z "$rule" ] && continue
        sudo firewall-cmd --permanent --zone=public --remove-rich-rule="$rule" >/dev/null || true
    done < <(sudo firewall-cmd --permanent --zone=public --list-rich-rules)

    sudo firewall-cmd --reload >/dev/null
fi

sudo systemctl enable --now nginx
sudo systemctl restart nginx

sudo install -m 0644 "$PROJECT_ROOT/configs/logrotate-stack.conf" /etc/logrotate.d/stack

echo "[SEC] Membangun baseline SHA-256 FIM & menjadwalkan cron check_integrity.sh..."
sudo install -o root -g root -m 0750 "$PROJECT_ROOT/scripts/check_integrity.sh" /usr/local/bin/check_integrity.sh
if command -v restorecon >/dev/null 2>&1; then
    sudo restorecon -v /usr/local/bin/check_integrity.sh >/dev/null
fi

sudo sha256sum /etc/passwd /etc/shadow /etc/ssh/sshd_config /etc/nginx/nginx.conf /etc/nginx/conf.d/webapp.conf /etc/systemd/system/webapp.service | sudo tee /var/log/sys_baseline.sha256 >/dev/null
sudo chmod 0600 /var/log/sys_baseline.sha256

sudo tee /etc/cron.d/fim-check > /dev/null << 'CRON_FIM'
SHELL=/bin/bash
PATH=/sbin:/bin:/usr/sbin:/usr/bin:/usr/local/bin
*/5 * * * * root /usr/local/bin/check_integrity.sh >/dev/null 2>&1
CRON_FIM
sudo chmod 0644 /etc/cron.d/fim-check

if systemctl list-unit-files crond.service >/dev/null 2>&1; then
    sudo systemctl enable --now crond.service >/dev/null 2>&1 || true
elif systemctl list-unit-files cron.service >/dev/null 2>&1; then
    sudo systemctl enable --now cron.service >/dev/null 2>&1 || true
fi

echo "[OK] Seluruh layanan Multi-Tier, CIS Hardening, Logrotate, & FIM aktif!"
EOF
```

### 1.5 Upgrade Skrip Verifikasi Terpadu `tests/health_check.sh`
**Lokasi Eksekusi:** `[SSH -> VM ALMALINUX 10]` *(sesi SSH di server AlmaLinux)*
```bash
cat << 'EOF' > ~/uk5-multitier/tests/health_check.sh
#!/usr/bin/env bash
set -euo pipefail
IFS=$'\n\t'

FAILURES=0

echo "============================================================"
echo " INTEGRATED SYSTEM HEALTH & SECURITY VERIFICATION (UK5 M3)"
echo "============================================================"

HTTP_CODE="$(curl -s -o /dev/null -w "%{http_code}" http://127.0.0.1/ || echo "000")"
if [ "$HTTP_CODE" = "200" ]; then
    echo "[PASS] [1/7] HTTP Response Nginx: $HTTP_CODE OK"
else
    echo "[FAIL] [1/7] HTTP Response Nginx gagal (kode: $HTTP_CODE)" >&2
    FAILURES=$((FAILURES + 1))
fi

if systemctl is-active --quiet webapp.service; then
    echo "[PASS] [2/7] Backend Service (webapp.service): active (running)"
else
    echo "[FAIL] [2/7] Backend Service (webapp.service) TIDAK aktif!" >&2
    FAILURES=$((FAILURES + 1))
fi

DB_PING_OK=0
if command -v mariadb-admin >/dev/null 2>&1; then
    sudo mariadb-admin ping --silent && DB_PING_OK=1
elif command -v mysqladmin >/dev/null 2>&1; then
    sudo mysqladmin ping --silent && DB_PING_OK=1
fi
if [ "$DB_PING_OK" -eq 1 ]; then
    echo "[PASS] [3/7] Database Socket Ping: mysqld/mariadbd is alive"
else
    echo "[FAIL] [3/7] Database Socket Ping GAGAL!" >&2
    FAILURES=$((FAILURES + 1))
fi

SWAP_USED_MB="$(free -m | awk '/^Swap:/ {print $3}')"
SWAP_USED_MB="${SWAP_USED_MB:-0}"
if [ "$SWAP_USED_MB" -lt 500 ]; then
    echo "[PASS] [4/7] Memory Swap Usage: ${SWAP_USED_MB} MB (< 500 MB)"
else
    echo "[FAIL] [4/7] Memory Swap Usage tinggi: ${SWAP_USED_MB} MB (>= 500 MB)" >&2
    FAILURES=$((FAILURES + 1))
fi

if sudo ss -tulpn | grep -q "127.0.0.1:8000" && sudo ss -tulpn | grep -q "127.0.0.1:3306"; then
    echo "[PASS] [5/7] Network Isolation: Backend (8000) & MariaDB (3306) terikat eksklusif di 127.0.0.1"
else
    echo "[FAIL] [5/7] Network Isolation: Port 8000/3306 tidak terikat eksklusif pada 127.0.0.1!" >&2
    FAILURES=$((FAILURES + 1))
fi

if sudo /usr/local/bin/check_integrity.sh; then
    echo "[PASS] [6/7] File Integrity Monitoring (FIM): Baseline SHA-256 utuh"
else
    echo "[FAIL] [6/7] File Integrity Monitoring (FIM) mendeteksi anomali!" >&2
    FAILURES=$((FAILURES + 1))
fi

SCORE_LINE="$(systemd-analyze security webapp.service | tail -n 1)"
echo "[INFO] [7/7] Systemd Security -> $SCORE_LINE"

echo "============================================================"
if [ "$FAILURES" -eq 0 ]; then
    echo " STATUS AKHIR: SEHAT (EXIT CODE 0)"
    echo "============================================================"
    exit 0
else
    echo " STATUS AKHIR: GAGAL ($FAILURES pemeriksaan gagal - EXIT CODE 1)" >&2
    echo "============================================================"
    exit 1
fi
EOF

chmod +x ~/uk5-multitier/deploy.sh ~/uk5-multitier/scripts/*.sh ~/uk5-multitier/tests/*.sh
```

### 1.6 Eksekusi `shellcheck`, Deploy Idempoten, Network Namespace (`veth`), & Merge Git
**Lokasi Eksekusi:** `[SSH -> VM ALMALINUX 10]` *(sesi SSH di server AlmaLinux)*
```bash
cd ~/uk5-multitier
shellcheck deploy.sh scripts/*.sh tests/*.sh && echo "[PASS] 0 ShellCheck Warnings/Errors!"
time ./deploy.sh
./deploy.sh
./tests/health_check.sh
sudo firewall-cmd --zone=public --list-all
```

Jalankan simulasi **Linux Network Namespace (`db-isolated` & `veth` tunnel)**:

**Lokasi Eksekusi:** `[SSH -> VM ALMALINUX 10]` *(sesi SSH di server AlmaLinux)*
```bash
sudo ip netns del db-isolated 2>/dev/null || true
sudo ip link del veth-host 2>/dev/null || true

sudo ip netns add db-isolated
sudo ip link add veth-host type veth peer name veth-db
sudo ip link set veth-db netns db-isolated

sudo ip addr add 10.200.1.1/24 dev veth-host
sudo ip link set veth-host up

sudo ip netns exec db-isolated ip link set lo up
sudo ip netns exec db-isolated ip addr add 10.200.1.2/24 dev veth-db
sudo ip netns exec db-isolated ip link set veth-db up

sudo ip netns list
sudo ip netns exec db-isolated ip addr show
sudo ip netns exec db-isolated ping -c 2 10.200.1.1
```

Commit & Merge ke `main`:

**Lokasi Eksekusi:** `[SSH -> VM ALMALINUX 10]` *(sesi SSH di server AlmaLinux)*
```bash
cd ~/uk5-multitier
git add .
git commit -m "feat(security): add CIS L1 lockdown, FIM SHA-256, logrotate, and threaded 503 containment"
git checkout main
git merge --no-ff feat/milestone3-hardening-fim -m "Merge branch 'feat/milestone3-hardening-fim' into main"
git log --oneline --graph --all
```

---

## Bagian 2: Black-Box Peer Audit & Stress Testing dari WSL Ubuntu (25 Poin)

> [!NOTE]
> Karena VM AlmaLinux 10 menggunakan **Bridged Adapter**, selama laptop kamu dan laptop kelompok mitra terhubung ke Wi-Fi / Hotspot yang sama, kelompok penguji dapat langsung mengarahkan `TARGET_IP` ke **IP Bridged VM** kamu dari WSL Ubuntu mereka (begitu pula sebaliknya saat kamu mengaudit VM mereka).

**Lokasi Eksekusi:** `[WSL UBUNTU - TERMINAL LOKAL LAPTOP]` *(buka **tab lokal WSL Ubuntu** tanpa SSH — ganti `<IP_SERVER_TARGET>` dengan IP Bridged VM sendiri saat pra-uji, atau IP Bridged VM kelompok mitra saat audit silang!)*
```bash
sudo apt-get update -y
sudo apt-get install -y nmap apache2-utils curl

TARGET_IP="<IP_SERVER_TARGET>"

# 1. Full TCP Port Scan 1-65535 (HANYA 22/tcp & 80/tcp yang boleh open!)
nmap -p- -sV -T4 "$TARGET_IP"

# 2. Pastikan port internal 8000, 3306, dan 9090 tertutup dari luar
curl -v --connect-timeout 3 "http://${TARGET_IP}:8000" || echo "[PASS] Port 8000 tertutup rapat dari luar!"
nmap -p 3306,8000,9090 "$TARGET_IP"

# 3. High-Concurrency Stress Testing (5.000 request, 100 klien simultan)
ab -n 5000 -c 100 "http://${TARGET_IP}/"
```

---

## Bagian 3: Eksekusi 3 Skenario Chaos Fault Injection & Uji FIM

### 3.1 Skenario Chaos 1: Kill MariaDB (`pkill -9 mariadbd`) & Verifikasi Custom HTTP 503
**Lokasi Eksekusi:** `[SSH -> VM ALMALINUX 10]` *(sesi SSH di server AlmaLinux)*
```bash
sudo pkill -9 mariadbd && sleep 0.6 && curl -i http://127.0.0.1/
sleep 5
systemctl is-active mariadb.service
curl -i http://127.0.0.1/
```

### 3.2 Skenario Chaos 2: Simulasi Lonjakan Disk `/var/log` & Mitigasi Logrotate
**Lokasi Eksekusi:** `[SSH -> VM ALMALINUX 10]` *(sesi SSH di server AlmaLinux)*
```bash
df -h /var/log
sudo fallocate -l 512M /var/log/dummy_full.img
df -h /var/log
sudo logrotate -vf /etc/logrotate.d/stack | tail -n 15
sudo journalctl --vacuum-size=50M
sudo rm -f /var/log/dummy_full.img
curl -s http://127.0.0.1/ | head -n 5
```

### 3.3 Skenario Chaos 3: Kill Backend (`kill -9`) Recovery $< 5$ Detik & Uji FIM SHA-256
**Lokasi Eksekusi:** `[SSH -> VM ALMALINUX 10]` *(sesi SSH di server AlmaLinux)*
```bash
OLD_PID="$(systemctl show -p MainPID --value webapp.service)"
echo "PID Sebelum Kill: $OLD_PID"
if [ "$OLD_PID" -gt 1 ]; then
    sudo kill -9 "$OLD_PID"
    sleep 3
    NEW_PID="$(systemctl show -p MainPID --value webapp.service)"
    echo "PID Sesudah 3 Detik: $NEW_PID"
    systemctl status webapp.service --no-pager | head -n 12
    sudo journalctl -u webapp.service -n 8 --no-pager
fi

# Uji Deteksi Manipulasi File Ilegal (FIM SHA-256) lalu pulihkan dengan deploy.sh
echo "# unauthorized_tamper_test" | sudo tee -a /etc/nginx/nginx.conf >/dev/null
sudo /usr/local/bin/check_integrity.sh || true
sudo journalctl -n 10 --no-pager | grep "SECURITY ALERT"
cd ~/uk5-multitier && ./deploy.sh
sudo /usr/local/bin/check_integrity.sh
```

---

## Bagian 4: Template Laporan Audit Silang (Peer Review Report — 25 Poin)

Simpan template berikut sebagai dokumen laporan audit tim:

````markdown
# Laporan Audit Silang Infrastruktur (Peer Review Report — UK5 Milestone 3)

## 1. Identitas Tim
- **Tim yang Diaudit (Auditee)**: Kelompok [...] — Repo: `[URL GitHub Auditee]`
- **Tim Penguji (Auditor)**: Kelompok [...]
- **Environment Pengujian**: Target Server Linux (`<IP_TARGET>`) diuji secara *Black-Box* dari Workstation Auditor

## 2. Hasil Uji Replikasi Otomatis (`deploy.sh`)
- **Perintah**: `cp env.example .env && chmod 0600 .env && time ./deploy.sh`
- **Durasi Eksekusi**: `[Isi nilai real, misal: 0m18.50s]` (`0 prompt` interaktif)
- **Idempotensi (Run ke-2) & Linting (`shellcheck`)**: **LULUS** (`Exit Code 0`, `0 warnings/errors`)

## 3. Matriks Pemindaian Port Eksternal (`nmap -p- -sV -T4`)
| Port / Protokol | Status Nmap | Layanan | Evaluasi Keamanan |
| :--- | :---: | :--- | :--- |
| `22/tcp` | `open` | OpenSSH (Key-Only) | **SESUAI** |
| `80/tcp` | `open` | Nginx Reverse Proxy (`server_tokens off`) | **SESUAI** |
| `8000/tcp` | `filtered / closed` | Backend Python (`127.0.0.1`) | **SESUAI (Terisolasi)** |
| `3306/tcp` | `filtered / closed` | MariaDB (`127.0.0.1`) | **SESUAI (Terisolasi)** |
| `9090/tcp` | `filtered / closed` | Cockpit Disabled | **SESUAI** |

## 4. Hasil Uji Beban ApacheBench (`ab -n 5000 -c 100`)
- **Failed Requests**: `0` (Target: `0`)
- **Requests per Second (RPS)**: `[Isi angka RPS #/sec]` (Target: `> 500 req/sec`)
- **Mean Time per Request**: `[Isi angka ms]` (Target: `< 50 ms`)
- **Latency Persentil `p99` (`99%`)**: `[Isi nilai 99% ms]`

## 5. Hasil Chaos Testing & Matriks Temuan Kerentanan
- **Chaos DB Kill (`pkill -9 mariadbd`)**: Terkontainisasi dengan JSON `503` bersih tanpa *stack trace* & pulih otomatis.
- **Chaos Disk Full (`fallocate`)**: Termitigasi via `logrotate` dan `journalctl --vacuum-size=50M`.
- **Chaos App Kill (`kill -9`)**: Systemd memulihkan PID baru dalam `< 3 detik`.
- **Temuan Peningkatan (MEDIUM/LOW)**: Penambahan sertifikat HTTPS/TLS (`443/tcp`) serta header `X-Content-Type-Options: nosniff` pada Nginx.

## 6. Rekomendasi Remidiasi
1. Mengaktifkan TLS/HTTPS pada Nginx Gateway beserta *HTTP-to-HTTPS redirect*.
2. Menambahkan HTTP security headers (`X-Frame-Options`, `Content-Security-Policy`).
3. Meneruskan log `[SECURITY ALERT]` FIM ke *remote syslog server* terpusat.
````
