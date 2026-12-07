# Panduan Praktikum Pertemuan 12 (UK4 Case Method): Enterprise Linux Security Hardening & Compliance Audit

Panduan ini telah diuji langsung dan dikonfigurasi khusus untuk kombinasi:
- **Server Target**: **VM AlmaLinux 10** (kompatibel juga dengan Rocky Linux / RHEL 9–10) di VirtualBox / VMware dengan mode **Bridged Adapter**.
- **Client Pengendali**: **WSL Ubuntu** di laptop host.

Seluruh perintah bebas dari karakter sambungan baris (`\`) yang rawan error saat di-*copy-paste*, serta mampu menembus **Lynis Hardening Index $\ge$ 84 dengan `0` Warning** tanpa perlu mengunduh `dnf upgrade` berukuran besar.

---

## Topologi Lab & Legenda Notasi Terminal

```mermaid
flowchart LR
    subgraph Host["Laptop Mahasiswa (Windows)"]
        CLIENT["WSL UBUNTU - TERMINAL LOKAL LAPTOP"]
        subgraph Hypervisor["VirtualBox / VMware (Bridged Adapter)"]
            VM["SSH -> VM ALMALINUX 10 (Nginx /srv/app + MariaDB 3306 + SELinux + Firewalld + Fail2ban)"]
        end
    end
    CLIENT -- "SSH Ed25519 Key-Only (:22)" --> VM
    CLIENT -- "HTTP Request (:80)" --> VM
    CLIENT -- "Whitelisted DB Traffic (:3306)" --> VM
```

> [!IMPORTANT]
> **Cara Membedakan Terminal agar Tidak Salah Ketik Perintah:**
> 1. **`[KONSOL LANGSUNG VM ALMALINUX 10 - VIRTUALBOX/VMWARE]`** = Ketik langsung di jendela VirtualBox/VMware (hanya di Tahap `0.1` sebelum SSH dibuat).
> 2. **`[SSH -> VM ALMALINUX 10]`** = Ketik di tab WSL Ubuntu yang **SUDAH login SSH** ke VM AlmaLinux (ciri prompt: `[user@localhost ~]$`).
> 3. **`[WSL UBUNTU - TERMINAL LOKAL LAPTOP]`** = Buka **tab baru** WSL Ubuntu lokal di laptop, **JANGAN** masuk SSH ke VM (ciri prompt: `user@NAMA-LAPTOP:~$`).

---

## Tahap 0: Persiapan Jaringan, Variabel IP, & SSH Key

### 0.1 Pengaturan Network Adapter VM di VirtualBox / VMware (Mode Bridged Adapter)
Agar VM AlmaLinux 10 langsung mendapatkan **koneksi internet** sekaligus **bisa diakses SSH/HTTP dari WSL Ubuntu** cukup dengan 1 adapter:
1. Buka **Settings $\rightarrow$ Network $\rightarrow$ Adapter 1** pada VM di VirtualBox / VMware.
2. Ubah **Attached to** menjadi **Bridged Adapter**, lalu pada bagian **Name** pilih adapter Wi-Fi / LAN laptop yang sedang aktif terhubung ke internet.
3. *(Opsi cadangan: Jika memakai Wi-Fi publik/kampus yang mengaktifkan AP Isolation sehingga ping ke IP Bridged diblokir router, gunakan Adapter 1 = NAT dan aktifkan Adapter 2 = Host-Only Adapter).*
4. Nyalakan VM AlmaLinux 10, login langsung di jendela konsol VM, lalu cek username dan alamat IP Bridged VM kamu.

**Lokasi Eksekusi:** `[KONSOL LANGSUNG VM ALMALINUX 10 - VIRTUALBOX/VMWARE]` *(layar VM sebelum SSH)*
```bash
whoami
ip -4 -br addr
groups
```
- Catat **username VM** kamu (contoh: `server`, `alma`, atau `mahasiswa`) dan **IP Bridged VM** yang muncul pada interface aktif seperti `enp0s3` (contoh: `192.168.1.xxx` atau `192.168.19.xxx`).
- Pastikan user kamu sudah masuk grup `wheel`. Jika belum ada kata `wheel` pada output `groups`, jalankan: `su -c "usermod -aG wheel $(whoami)"` lalu logout dan login ulang.

### 0.2 Pasang Tools Client, Buat SSH Key Ed25519, & Masuk SSH dari WSL Ubuntu
Buka aplikasi **WSL Ubuntu** di laptop kamu, pastikan `nc` (`netcat-openbsd`), `curl`, dan `ssh` tersedia, buat SSH key Ed25519, lalu masuk ke VM AlmaLinux 10.

**Lokasi Eksekusi:** `[WSL UBUNTU - TERMINAL LOKAL LAPTOP]` *(terminal lokal WSL Ubuntu, sebelum SSH — ubah `VM_USER` & `VM_IP`!)*
```bash
# Pastikan tools pengujian client (nc, curl, ssh, scp) terpasang di WSL Ubuntu
sudo apt-get update -y
sudo apt-get install -y openssh-client netcat-openbsd curl

# Sesuaikan 2 baris ini dengan username dan IP Bridged VM AlmaLinux 10 kamu:
VM_USER="GANTI_USER_VM"
VM_IP="GANTI_IP_VM"

# 1. Tes koneksi jaringan dari WSL Ubuntu ke IP Bridged VM
ping -c 3 "$VM_IP"

# 2. Buat pasangan kunci kriptografi Ed25519 (tekan Enter terus sampai selesai)
ssh-keygen -t ed25519 -C "uk4-hardening"

# 3. Kirim public key ke VM AlmaLinux 10 (ketik yes lalu masukkan password user VM)
ssh-copy-id "${VM_USER}@${VM_IP}"

# 4. Masuk ke sesi SSH VM AlmaLinux 10
ssh "${VM_USER}@${VM_IP}"
```

### 0.3 Cek IP Client yang Terbaca oleh Server & Pasang Paket Keamanan di AlmaLinux 10
> [!NOTE]
> Karena WSL2 menggunakan NAT Windows saat menuju jaringan Bridged, IP pengirim yang dilihat oleh VM AlmaLinux adalah IP Wi-Fi/LAN Windows laptop kamu (bukan IP internal `172.x.x.x` di dalam WSL). Perintah `$SSH_CONNECTION` di bawah otomatis mendeteksi IP yang **tepat** terbaca oleh VM AlmaLinux 10.

**Lokasi Eksekusi:** `[SSH -> VM ALMALINUX 10]` *(ketik di tab yang sudah login SSH ke VM AlmaLinux)*
```bash
# 1. Deteksi otomatis IP Client (WSL/Laptop) yang terbaca langsung oleh VM AlmaLinux
CLIENT_IP="$(echo "$SSH_CONNECTION" | awk '{print $1}')"
echo "IP Client kamu yang terbaca VM adalah: $CLIENT_IP"

# 2. Aktifkan repo CRB & EPEL (wajib di AlmaLinux 10 untuk paket fail2ban dan lynis)
sudo dnf install -y dnf-plugins-core
sudo dnf config-manager --set-enabled crb
sudo dnf install -y epel-release

# 3. Pasang seluruh paket praktikum UK4 di AlmaLinux 10
sudo dnf install -y firewalld nftables policycoreutils-python-utils setroubleshoot-server nginx mariadb-server fail2ban fail2ban-firewalld lynis audit rsyslog aide chrony
```

---

## Tugas UK4 #1: Firewalld & Granular Rich Rules (25 Poin)

**Target:** Port Database (`3306/tcp`) **HANYA** boleh diakses oleh `CLIENT_IP` (simulasi IP Web Server), layanan publik standar (`ssh`, `http`, `https`) diizinkan, dan IP penyerang (`203.0.113.45`) diblokir beserta pencatatan log.

### 1.1 Konfigurasi Firewalld di Server AlmaLinux 10
**Lokasi Eksekusi:** `[SSH -> VM ALMALINUX 10]` *(sesi SSH di server AlmaLinux)*
```bash
CLIENT_IP="$(echo "$SSH_CONNECTION" | awk '{print $1}')"
echo "Menerapkan whitelist port 3306 khusus untuk IP: $CLIENT_IP"

sudo systemctl enable --now firewalld mariadb

sudo firewall-cmd --permanent --zone=public --add-service=ssh
sudo firewall-cmd --permanent --zone=public --add-service=http
sudo firewall-cmd --permanent --zone=public --add-service=https
sudo firewall-cmd --permanent --zone=public --remove-service=mysql 2>/dev/null || true

sudo firewall-cmd --permanent --zone=public --add-rich-rule="rule family=\"ipv4\" source address=\"${CLIENT_IP}\" port port=\"3306\" protocol=\"tcp\" accept"
sudo firewall-cmd --permanent --zone=public --add-rich-rule='rule family="ipv4" source address="203.0.113.45" log prefix="BLOCKED_ATTACKER: " level="warning" drop'

sudo firewall-cmd --reload
sudo ss -tulpn | grep 3306
sudo firewall-cmd --zone=public --list-all
```

### 1.2 Uji Koneksi Whitelist Port 3306 dari WSL Ubuntu
**Lokasi Eksekusi:** `[WSL UBUNTU - TERMINAL LOKAL LAPTOP]` *(buka **tab baru** WSL Ubuntu tanpa SSH — ganti `<IP_VM>` dengan IP Bridged VM!)*
```bash
nc -zv <IP_VM> 3306
```
> **Screenshot UK4 #1:** Simpan tampilan `sudo firewall-cmd --zone=public --list-all` di tab **`[SSH -> VM ALMALINUX 10]`** dan hasil `Connection to <IP_VM> 3306 port [tcp/mysql] succeeded!` di tab **`[WSL UBUNTU]`**!

---

## Tugas UK4 #2: Mandatory Access Control — SELinux Enforcing & `/srv/app` (25 Poin)

**Target:** Menegakkan `SELinux Enforcing`, mendiagnosis penolakan akses kernel (*AVC Denial* `403 Forbidden`) dengan `audit2why`, lalu memperbaikinya secara permanen menggunakan `semanage fcontext`, `restorecon`, dan SELinux Boolean.

### 2.1 Simulasi Pelanggaran SELinux pada `/srv/app` (Bukti Analisis C4)
**Lokasi Eksekusi:** `[SSH -> VM ALMALINUX 10]` *(sesi SSH di server AlmaLinux)*
```bash
sudo setenforce 1
sudo sed -i 's/^SELINUX=.*/SELINUX=enforcing/' /etc/selinux/config

sudo mkdir -p /srv/app
echo "<h1>UK4 Secure Server - Enterprise Linux SELinux Active</h1>" | sudo tee /srv/app/index.html

sudo cp -n /etc/nginx/nginx.conf /etc/nginx/nginx.conf.bak
sudo sed -i 's|/usr/share/nginx/html|/srv/app|g' /etc/nginx/nginx.conf
sudo systemctl enable --now nginx
sudo systemctl restart nginx

# Cek label awal (masih var_t) -> curl akan ditolak 403 Forbidden oleh kernel SELinux!
ls -lZ /srv/app/index.html
curl -i http://localhost
sudo ausearch -m avc -ts recent | audit2why
```
> **Screenshot UK4 #2A:** Simpan output `HTTP/1.1 403 Forbidden` dan hasil `ausearch -m avc -ts recent | audit2why`!

### 2.2 Perbaikan Permanen Konteks SELinux & Booleans
**Lokasi Eksekusi:** `[SSH -> VM ALMALINUX 10]` *(sesi SSH di server AlmaLinux)*
```bash
sudo semanage fcontext -a -t httpd_sys_content_t "/srv/app(/.*)?"
sudo restorecon -Rv /srv/app
sudo setsebool -P httpd_can_network_connect_db on

sestatus | head -n 6
ls -lZ /srv/app/index.html
getsebool httpd_can_network_connect_db
curl -i http://localhost
```

**Lokasi Eksekusi:** `[WSL UBUNTU - TERMINAL LOKAL LAPTOP]` *(tab lokal WSL Ubuntu tanpa SSH — ganti `<IP_VM>`)*
```bash
curl -i http://<IP_VM>
```
> **Screenshot UK4 #2B:** Simpan bukti perubahan label ke `httpd_sys_content_t`, mode `enforcing`, dan respons `HTTP/1.1 200 OK`!

---

## Tugas UK4 #3: SSH Hardening, Fail2ban, & Least-Privilege Sudoers (25 Poin)

> [!WARNING]
> **JANGAN TUTUP** tab **`[SSH -> VM ALMALINUX 10]`** utama kamu saat me-restart `sshd`! Uji login terlebih dahulu dari **tab baru WSL Ubuntu** untuk memastikan kunci SSH berfungsi normal.

### 3.1 Hardening OpenSSH Daemon & Legal Banner
**Lokasi Eksekusi:** `[SSH -> VM ALMALINUX 10]` *(sesi SSH di server AlmaLinux)*
```bash
chmod 700 ~/.ssh && chmod 600 ~/.ssh/authorized_keys
restorecon -Rv ~/.ssh

sudo groupadd -f sysadmin
sudo usermod -aG sysadmin "$USER"
sudo rm -f /etc/ssh/sshd_config.d/01-permitrootlogin.conf

echo "AUTHORIZED ACCESS ONLY. All activities are monitored and logged." | sudo tee /etc/issue /etc/issue.net

sudo tee /etc/ssh/sshd_config.d/50-hardening.conf > /dev/null << 'EOF'
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
MaxAuthTries 3
MaxSessions 2
ClientAliveInterval 300
ClientAliveCountMax 2
AllowGroups sysadmin wheel
LogLevel VERBOSE
X11Forwarding no
AllowTcpForwarding no
AllowAgentForwarding no
TCPKeepAlive no
Banner /etc/issue.net
EOF

sudo sshd -t && sudo systemctl restart sshd
sudo sshd -T | grep -E "^(permitrootlogin|passwordauthentication|pubkeyauthentication|maxauthtries|allowgroups)"
```

### 3.2 Verifikasi Penolakan Password & Keberhasilan SSH Key dari WSL Ubuntu
**Lokasi Eksekusi:** `[WSL UBUNTU - TERMINAL LOKAL LAPTOP]` *(buka **tab baru** WSL Ubuntu tanpa SSH — ganti `<USER_VM>@<IP_VM>`)*
```bash
# 1. Paksa login tanpa SSH key -> HARUS DITOLAK: Permission denied (publickey)
ssh -o PubkeyAuthentication=no <USER_VM>@<IP_VM>

# 2. Login normal dengan SSH key -> HARUS BERHASIL tampil banner & masuk ke VM
ssh <USER_VM>@<IP_VM>
```
*(Setelah tes nomor 2 berhasil masuk, kamu bisa ketik `exit` di tab tes tersebut agar kembali menjadi tab lokal WSL Ubuntu).*
> **Screenshot UK4 #3A:** Simpan bukti `Permission denied (publickey)` saat tanpa key dan keberhasilan login memakai SSH Key!

### 3.3 Konfigurasi Fail2ban & Sudoers Terbatas (`operator`)
**Lokasi Eksekusi:** `[SSH -> VM ALMALINUX 10]` *(sesi SSH di server AlmaLinux)*
```bash
sudo tee /etc/fail2ban/jail.local > /dev/null << 'EOF'
[DEFAULT]
bantime = 1h
findtime = 10m
maxretry = 5
banaction = firewallcmd-rich-rules

[sshd]
enabled = true
port = ssh
filter = sshd
backend = systemd
EOF

sudo systemctl enable --now rsyslog fail2ban
sleep 2
sudo fail2ban-client status sshd

sudo useradd -m operator 2>/dev/null || true
sudo tee /etc/sudoers.d/web-admin > /dev/null << 'EOF'
Cmnd_Alias WEB_SERVICES = /usr/bin/systemctl restart nginx, /usr/bin/systemctl reload nginx, /usr/bin/systemctl status nginx
operator ALL=(ALL) WEB_SERVICES
EOF

sudo chmod 0440 /etc/sudoers.d/web-admin
sudo visudo -cf /etc/sudoers.d/web-admin
sudo -l -U operator
```
> **Screenshot UK4 #3B:** Simpan status aktif `fail2ban-client status sshd` dan output `sudo -l -U operator`!

---

## Tugas UK4 #4: Kernel/OS Hardening, GRUB2 Password, & Audit Lynis $\ge$ 80 (25 Poin)

### 4.1 Hardening Parameter Kernel (`sysctl`), Blacklist Modul, Kebijakan Sandi, AIDE, & Immutable Audit Log

**Blok 1/2 — Kernel Sysctl & Blacklist Modul:**
**Lokasi Eksekusi:** `[SSH -> VM ALMALINUX 10]` *(sesi SSH di server AlmaLinux)*
```bash
sudo update-crypto-policies --set DEFAULT >/dev/null 2>&1 || true

sudo tee /etc/sysctl.d/99-enterprise-hardening.conf > /dev/null << 'EOF'
kernel.kptr_restrict = 2
kernel.dmesg_restrict = 1
kernel.yama.ptrace_scope = 1
kernel.sysrq = 0
kernel.core_uses_pid = 1
kernel.perf_event_paranoid = 3
kernel.unprivileged_bpf_disabled = 1
net.core.bpf_jit_harden = 2
dev.tty.ldisc_autoload = 0
fs.suid_dumpable = 0
fs.protected_fifos = 2
fs.protected_regular = 2
fs.protected_hardlinks = 1
fs.protected_symlinks = 1
net.ipv4.ip_forward = 0
net.ipv4.conf.all.rp_filter = 1
net.ipv4.conf.default.rp_filter = 1
net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.default.accept_redirects = 0
net.ipv4.conf.all.secure_redirects = 0
net.ipv4.conf.default.secure_redirects = 0
net.ipv4.conf.all.send_redirects = 0
net.ipv4.conf.default.send_redirects = 0
net.ipv4.conf.all.accept_source_route = 0
net.ipv4.conf.default.accept_source_route = 0
net.ipv4.conf.all.log_martians = 1
net.ipv4.conf.default.log_martians = 1
net.ipv4.icmp_echo_ignore_broadcasts = 1
net.ipv4.icmp_ignore_bogus_error_responses = 1
net.ipv4.tcp_syncookies = 1
net.ipv6.conf.all.accept_redirects = 0
net.ipv6.conf.default.accept_redirects = 0
net.ipv6.conf.all.accept_source_route = 0
net.ipv6.conf.default.accept_source_route = 0
EOF
sudo sysctl --system | tail -n 10

sudo tee /etc/modprobe.d/hardening-blacklist.conf > /dev/null << 'EOF'
install cramfs /bin/true
install freevxfs /bin/true
install jffs2 /bin/true
install hfs /bin/true
install hfsplus /bin/true
install udf /bin/true
install usb-storage /bin/true
install firewire-core /bin/true
install dccp /bin/true
install sctp /bin/true
install rds /bin/true
install tipc /bin/true
EOF
```

**Blok 2/2 — Login Policy, Izin Cron, AIDE Database, & Append-Only Audit Log (`chattr +a`):**
**Lokasi Eksekusi:** `[SSH -> VM ALMALINUX 10]` *(sesi SSH di server AlmaLinux)*
```bash
sudo sed -i 's/^UMASK.*/UMASK           027/' /etc/login.defs
sudo sed -i 's/^PASS_MAX_DAYS.*/PASS_MAX_DAYS   90/' /etc/login.defs
sudo sed -i 's/^PASS_MIN_DAYS.*/PASS_MIN_DAYS   1/' /etc/login.defs
grep -q "SHA_CRYPT_MIN_ROUNDS" /etc/login.defs || printf "SHA_CRYPT_MIN_ROUNDS 5000\nSHA_CRYPT_MAX_ROUNDS 10000\n" | sudo tee -a /etc/login.defs
grep -q "hard core 0" /etc/security/limits.conf || printf "* soft core 0\n* hard core 0\n" | sudo tee -a /etc/security/limits.conf

sudo chmod 600 /etc/crontab /etc/ssh/sshd_config
sudo chmod 700 /etc/cron.d /etc/cron.daily /etc/cron.hourly /etc/cron.monthly /etc/cron.weekly /root
sudo chmod 0440 /etc/sudoers

sudo systemctl enable --now auditd chronyd
[ -f /var/lib/aide/aide.db.gz ] || (sudo aide --init && sudo mv /var/lib/aide/aide.db.new.gz /var/lib/aide/aide.db.gz)

sudo chattr +a /var/log/audit/audit.log
sudo lsattr /var/log/audit/audit.log
```

### 4.2 Kunci Bootloader GRUB2 & Eksekusi Audit Lynis
**Lokasi Eksekusi:** `[SSH -> VM ALMALINUX 10]` *(sesi SSH di server AlmaLinux)*
```bash
# 1. Pasang password proteksi GRUB2 (catat password yang kamu ketik!)
sudo grub2-setpassword

# 2. Jalankan audit keamanan menyeluruh Lynis
sudo lynis audit system --quick

# 3. Tampilkan skor Hardening Index (>= 80) & siapkan file bukti laporan
sudo grep "hardening_index" /var/log/lynis-report.dat
sudo grep "warning\[\]" /var/log/lynis-report.dat || echo "0 Warnings!"
sudo grep "suggestion\[\]" /var/log/lynis-report.dat | head -n 10
sudo cp /var/log/lynis-report.dat ~/lynis-report.dat && sudo chown "$USER:$USER" ~/lynis-report.dat
```
> **Screenshot UK4 #4:** Simpan output `hardening_index=84` (atau $\ge 80$) beserta `0 Warnings!`!

### 4.3 Tarik Bukti `lynis-report.dat` ke WSL Ubuntu
**Lokasi Eksekusi:** `[WSL UBUNTU - TERMINAL LOKAL LAPTOP]` *(tab lokal WSL Ubuntu tanpa SSH — ganti `<USER_VM>@<IP_VM>`)*
```bash
scp <USER_VM>@<IP_VM>:~/lynis-report.dat ./lynis-report.dat
ls -lh ./lynis-report.dat
```
