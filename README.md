# 📘 Bundel Tutorial Lengkap Praktikum Sistem Operasi

**Pertemuan 12 s.d. 15 — UK4 & UK5**

Kumpulan tutorial langkah demi langkah untuk menyelesaikan UK4 dan UK5 Praktikum Sistem Operasi, mulai dari *hardening* server Linux sampai rilis final dan live demo.

---

## 📑 Daftar Isi

1. [Isi Bundel & Urutan Pengerjaan](#-isi-bundel--urutan-pengerjaan)
2. [Alur Besar Pengerjaan](#-alur-besar-pengerjaan)
3. [Pengaturan Jaringan VM (Bridged Adapter)](#-pengaturan-jaringan-vm-bridged-adapter)
4. [Placeholder yang Harus Diganti](#-placeholder-yang-harus-diganti)

---

## 📦 Isi Bundel & Urutan Pengerjaan

Kerjakan **berurutan** dari file 01 sampai 04, karena setiap tahap membangun di atas hasil tahap sebelumnya.

| No | File | Pertemuan | Cakupan |
|----|------|-----------|---------|
| 1 | [`01_Tutorial_Pertemuan12_UK4_Security_Hardening.md`](https://github.com/Cimitt/guide_uas_so/blob/main/01_Tutorial_Pertemuan12_UK4_Security_Hardening.md) | 12 — UK4 | Studi kasus UK4: setup jaringan VM Bridged Adapter, Firewalld, SELinux, SSH Ed25519, Fail2ban, Sudoers, Kernel Sysctl, GRUB2, dan audit Lynis dengan target skor **≥ 84** |
| 2 | [`02_Tutorial_Pertemuan13_UK5_Milestone2_MultiTier.md`](https://github.com/Cimitt/guide_uas_so/blob/main/02_Tutorial_Pertemuan13_UK5_Milestone2_MultiTier.md) | 13 — UK5 Milestone 2 | Arsitektur multi-tier, otomasi Bash idempoten, Systemd sandboxing (target **≤ 2.5 OK**), Nginx `envsubst`, dan Git multi-branch |
| 3 | [`03_Tutorial_Pertemuan14_UK5_Milestone3_PeerTesting.md`](https://github.com/Cimitt/guide_uas_so/blob/main/03_Tutorial_Pertemuan14_UK5_Milestone3_PeerTesting.md) | 14 — UK5 Milestone 3 | Isolasi database, CIS Level 1 hardening, FIM SHA-256 + Cron, Logrotate, Network Namespace `veth`, Nmap, ApacheBench, dan 3 skenario *chaos* antar-laptop via Bridged IP |
| 4 | [`04_Tutorial_Pertemuan15_UK5_Final_Runbook_LiveDemo.md`](https://github.com/Cimitt/guide_uas_so/blob/main/04_Tutorial_Pertemuan15_UK5_Final_Runbook_LiveDemo.md) | 15 — UK5 Final | Evaluasi akhir **500 poin**: *clean-slate one-liner replication*, backup/restore GPG AES-256, Technical Runbook 6 bab, Git release tag `v1.0.0-final`, dan panduan live demo 15 menit |

---

## 🧭 Alur Besar Pengerjaan

```mermaid
flowchart LR
    A[01 · Pertemuan 12<br/>UK4 Security Hardening] --> B[02 · Pertemuan 13<br/>UK5 Milestone 2<br/>Multi-Tier]
    B --> C[03 · Pertemuan 14<br/>UK5 Milestone 3<br/>Peer Testing]
    C --> D[04 · Pertemuan 15<br/>UK5 Final<br/>Runbook & Live Demo]
    click A "https://github.com/Cimitt/guide_uas_so/blob/main/01_Tutorial_Pertemuan12_UK4_Security_Hardening.md" _blank
    click B "https://github.com/Cimitt/guide_uas_so/blob/main/02_Tutorial_Pertemuan13_UK5_Milestone2_MultiTier.md" _blank
    click C "https://github.com/Cimitt/guide_uas_so/blob/main/03_Tutorial_Pertemuan14_UK5_Milestone3_PeerTesting.md" _blank
    click D "https://github.com/Cimitt/guide_uas_so/blob/main/04_Tutorial_Pertemuan15_UK5_Final_Runbook_LiveDemo.md" _blank
```

---

## 🌐 Pengaturan Jaringan VM (Bridged Adapter)

Semua tutorial mengasumsikan VM Linux memakai mode **Bridged Adapter**.

**Langkah pengaturan (VirtualBox / VMware):**

1. Matikan VM terlebih dahulu.
2. Buka **Settings → Network → Adapter 1**.
3. Pada **Attached to**, pilih **Bridged Adapter**.
4. Pada **Name**, arahkan ke adapter **Wi-Fi / LAN** laptop yang sedang aktif.
5. Nyalakan VM.

**Mengapa Bridged Adapter?**

- VM langsung mendapat akses internet.
- VM berada dalam **satu segmen jaringan** Wi-Fi/Hotspot yang sama dengan laptop sendiri maupun laptop teman sekelas.
- Sangat memudahkan sesi **Peer Audit / Uji Silang (Pertemuan 14)** tanpa perlu *port-forwarding*.

**Cek IP VM kapan saja** dari konsol VM:

```bash
ip -4 -br addr
```

> ⚠️ **Catatan:** Jika berpindah Wi-Fi/Hotspot, IP Bridged VM bisa berubah mengikuti DHCP router yang baru. Cek ulang IP sebelum sesi peer testing atau live demo, lalu perbarui `<IP_VM>` di perintah-perintah yang kamu pakai.

---

## 🔁 Placeholder yang Harus Diganti

Di dalam tutorial terdapat placeholder yang harus disesuaikan dengan VM masing-masing:

| Placeholder | Ganti dengan | Cara mengetahui |
|-------------|--------------|-----------------|
| `<USER_VM>` | Username Linux di VM kamu | `whoami` |
| `<IP_VM>` | Alamat IP Bridged VM kamu | `ip -4 -br addr` |

---
