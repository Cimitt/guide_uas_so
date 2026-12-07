# 📘 Bundel Tutorial Lengkap Praktikum Sistem Operasi

**Pertemuan 12 s.d. 15 — UK4 & UK5 (AlmaLinux 10 + WSL Ubuntu)**

Kumpulan tutorial langkah demi langkah untuk menyelesaikan UK4 dan UK5 Praktikum Sistem Operasi, mulai dari *hardening* server Linux sampai rilis final dan live demo.

---

## 📑 Daftar Isi

1. [Isi Bundel & Urutan Pengerjaan](#-isi-bundel--urutan-pengerjaan)
2. [Alur Besar Pengerjaan](#-alur-besar-pengerjaan)
3. [Notasi Lokasi Eksekusi Perintah (SSH vs WSL Ubuntu)](#-notasi-lokasi-eksekusi-perintah-ssh-vs-wsl-ubuntu)
4. [Pengaturan Jaringan VM (Bridged + Host-Only Adapter)](#-pengaturan-jaringan-vm-bridged--host-only-adapter)
5. [Placeholder yang Harus Diganti](#-placeholder-yang-harus-diganti)

---

## 📦 Isi Bundel & Urutan Pengerjaan

Kerjakan **berurutan** dari file 01 sampai 04, karena setiap tahap membangun di atas hasil tahap sebelumnya.

| No | File | Pertemuan | Cakupan |
|----|------|-----------|---------|
| 1 | [`01_Tutorial_Pertemuan12_UK4_Security_Hardening.md`](https://github.com/Cimitt/guide_uas_so/blob/main/01_Tutorial_Pertemuan12_UK4_Security_Hardening.md) | 12 — UK4 | Studi kasus UK4: setup jaringan VM **Bridged + Host-Only**, Firewalld, SELinux, SSH Ed25519, Fail2ban, Sudoers, Kernel Sysctl, GRUB2, dan audit Lynis dengan target skor **≥ 84** |
| 2 | [`02_Tutorial_Pertemuan13_UK5_Milestone2_MultiTier.md`](https://github.com/Cimitt/guide_uas_so/blob/main/02_Tutorial_Pertemuan13_UK5_Milestone2_MultiTier.md) | 13 — UK5 Milestone 2 | Arsitektur multi-tier, otomasi Bash idempoten, Systemd sandboxing (target **≤ 2.5 OK**), Nginx `envsubst`, dan Git multi-branch |
| 3 | [`03_Tutorial_Pertemuan14_UK5_Milestone3_PeerTesting.md`](https://github.com/Cimitt/guide_uas_so/blob/main/03_Tutorial_Pertemuan14_UK5_Milestone3_PeerTesting.md) | 14 — UK5 Milestone 3 | Isolasi database, CIS Level 1 hardening, FIM SHA-256 + Cron, Logrotate, Network Namespace `veth`, Nmap, ApacheBench, dan 3 skenario *chaos* (uji lokal via IP Host-Only & antar-laptop via IP Bridged) |
| 4 | [`04_Tutorial_Pertemuan15_UK5_Final_Runbook_LiveDemo.md`](https://github.com/Cimitt/guide_uas_so/blob/main/04_Tutorial_Pertemuan15_UK5_Final_Runbook_LiveDemo.md) | 15 — UK5 Final | Evaluasi akhir **500 poin**: *clean-slate one-liner replication*, backup/restore GPG AES-256, Technical Runbook 6 bab, Git release tag `v1.0.0-final`, dan panduan live demo 15 menit |

---

## 🧭 Alur Besar Pengerjaan

```mermaid
flowchart LR
    A["01 · Pertemuan 12<br/>UK4 Security Hardening"] --> B["02 · Pertemuan 13<br/>UK5 Milestone 2<br/>Multi-Tier"]
    B --> C["03 · Pertemuan 14<br/>UK5 Milestone 3<br/>Peer Testing"]
    C --> D["04 · Pertemuan 15<br/>UK5 Final<br/>Runbook & Live Demo"]
    click A "https://github.com/Cimitt/guide_uas_so/blob/main/01_Tutorial_Pertemuan12_UK4_Security_Hardening.md" _blank
    click B "https://github.com/Cimitt/guide_uas_so/blob/main/02_Tutorial_Pertemuan13_UK5_Milestone2_MultiTier.md" _blank
    click C "https://github.com/Cimitt/guide_uas_so/blob/main/03_Tutorial_Pertemuan14_UK5_Milestone3_PeerTesting.md" _blank
    click D "https://github.com/Cimitt/guide_uas_so/blob/main/04_Tutorial_Pertemuan15_UK5_Final_Runbook_LiveDemo.md" _blank
```

---

## 💻 Notasi Lokasi Eksekusi Perintah (SSH vs WSL Ubuntu)

Di atas **setiap blok perintah** pada seluruh tutorial terdapat label lokasi eksekusi agar tidak salah mengetik perintah:

| Label di Atas Blok Kode | Tempat Menjalankan | Ciri Prompt Terminal |
|-------------------------|--------------------|----------------------|
| `[KONSOL LANGSUNG VM ALMALINUX 10 - VIRTUALBOX/VMWARE]` | Ketik langsung di jendela VirtualBox/VMware (hanya 1x di awal sebelum SSH aktif) | `[user@localhost ~]$` di layar VM |
| `[SSH -> VM ALMALINUX 10]` | Tab WSL Ubuntu yang **SUDAH masuk sesi SSH** ke server AlmaLinux | `[user@localhost ~]$` |
| `[WSL UBUNTU - TERMINAL LOKAL LAPTOP]` | **Tab baru** WSL Ubuntu lokal di laptop (**JANGAN** masuk SSH ke VM!) | `user@NAMA-LAPTOP:~$` |

---

## 🌐 Pengaturan Jaringan VM (Bridged + Host-Only Adapter)

Semua tutorial menggunakan kombinasi **2 Network Adapter (`Bridged` + `Host-Only`)** agar mendapatkan koneksi internet, kemudahan *Peer Audit* antar-laptop, sekaligus **alamat IP SSH yang selalu tetap (fix)** meski berganti-ganti Wi-Fi.

**Langkah pengaturan (VirtualBox / VMware):**

1. Matikan VM terlebih dahulu (*Power Off*).
2. Buka **Settings → Network → Adapter 1**:
   - Centang **Enable Network Adapter**.
   - Pada **Attached to**, pilih **Bridged Adapter**.
   - Pada **Name**, arahkan ke adapter **Wi-Fi / LAN** laptop yang sedang aktif.
3. Buka tab sebelahnya yaitu **Settings → Network → Adapter 2**:
   - Centang **Enable Network Adapter**.
   - Pada **Attached to**, pilih **Host-Only Adapter** (*VirtualBox Host-Only Ethernet Adapter*).
4. Nyalakan VM.

**Mengapa Kombinasi Bridged + Host-Only?**

- **Adapter 2 (`Host-Only` — misal `192.168.56.101`) bersifat FIX / TETAP**: Tidak akan berubah walaupun kamu berpindah dari Wi-Fi rumah ke Wi-Fi kampus, Hotspot HP, atau bahkan saat *offline*. Gunakan IP ini dari **WSL Ubuntu di laptopmu sendiri** untuk `ssh`, `scp`, `curl`, `nmap`, dan `ab` sehari-hari!
- **Adapter 1 (`Bridged` — misal `192.168.1.xxx`) untuk Internet & Peer Audit**: Memberi akses internet langsung ke VM sekaligus berada satu segmen Wi-Fi/Hotspot dengan laptop teman sekelas, sehingga temanmu bisa langsung menembak IP Bridged ini saat **Peer Audit (Pertemuan 14)** tanpa *port-forwarding*.
- **Tips Wi-Fi Kampus Ketat**: Jika router Wi-Fi kampus memblokir *Bridged Adapter* sehingga VM tidak mendapat internet, cukup ubah **Adapter 1** menjadi **`NAT`** — koneksi SSH kamu lewat **Adapter 2 (`192.168.56.xxx`)** tetap jalan normal tanpa mengubah IP sama sekali!

**Cek kedua IP VM kapan saja** dari konsol VM atau SSH:

```bash
ip -4 -br addr
```
*(Jika interface kedua seperti `enp0s8` belum mendapatkan IP `192.168.56.xxx`, aktifkan sekali dengan: `sudo nmcli device connect enp0s8`).*

---

## 🔁 Placeholder yang Harus Diganti

Di dalam tutorial terdapat placeholder yang harus disesuaikan dengan VM masing-masing:

| Placeholder | Ganti dengan | Cara mengetahui |
|-------------|--------------|-----------------|
| `<USER_VM>` | Username Linux di VM kamu | `whoami` |
| `<IP_VM>` | **IP Host-Only VM** (`192.168.56.xxx`) saat akses dari WSL laptop sendiri | `ip -4 -br addr` |
| `<IP_SERVER_TARGET>` | **IP Host-Only** sendiri saat pra-uji, atau **IP Bridged** milik kelompok lawan saat *Peer Audit* antar-laptop di Pertemuan 14 | `ip -4 -br addr` |

---
