Bundel Tutorial Lengkap Praktikum Sistem Operasi (Pertemuan 12 s.d. 15 — UK4 & UK5)
Urutan pengerjaan dari awal sampai rilis final:
`01_Tutorial_Pertemuan12_UK4_Security_Hardening.md` — Studi Kasus UK4 (Setup Jaringan VM Bridged Adapter, Firewalld, SELinux, SSH Ed25519, Fail2ban, Sudoers, Kernel Sysctl, GRUB2, & Audit Lynis >= 84).
`02_Tutorial_Pertemuan13_UK5_Milestone2_MultiTier.md` — UK5 Milestone 2 (Arsitektur Multi-Tier, Otomasi Bash Idempoten, Systemd Sandboxing <= 2.5 OK, Nginx envsubst, & Git Multi-Branch).
`03_Tutorial_Pertemuan14_UK5_Milestone3_PeerTesting.md` — UK5 Milestone 3 (Isolasi Database, CIS Level 1 Hardening, FIM SHA-256 + Cron, Logrotate, Network Namespace veth, Nmap, ApacheBench, & 3 Skenario Chaos antar-laptop via Bridged IP).
`04_Tutorial_Pertemuan15_UK5_Final_Runbook_LiveDemo.md` — Evaluasi Akhir UK5 500 Poin (Clean-Slate One-Liner Replication, Backup/Restore GPG AES-256, Technical Runbook 6 Bab, Git Release Tag v1.0.0-final, & Panduan Live Demo 15 Menit).
Pengaturan Jaringan VM (Bridged Adapter)
Di VirtualBox / VMware, buka Settings -> Network -> Adapter 1, pilih Attached to: Bridged Adapter, dan arahkan Name ke adapter Wi-Fi / LAN laptop yang sedang aktif.
Mode Bridged Adapter membuat VM langsung mendapat internet sekaligus satu segmen jaringan Wi-Fi/Hotspot dengan laptop sendiri maupun laptop teman sekelas (sangat memudahkan sesi Peer Audit / Uji Silang Pertemuan 14 tanpa perlu port-forwarding!).
Cek IP VM kapan saja dari konsol VM dengan `ip -4 -br addr` (catatan: jika pindah Wi-Fi/Hotspot, IP Bridged VM bisa berubah mengikuti DHCP router baru).
Tips Penggunaan File `.md`
Buka file `.md` menggunakan VS Code (tekan `Ctrl+Shift+V` untuk tampilan Preview rapi dengan diagram) atau langsung di GitHub / Notion / Obsidian.
Ganti placeholder `<USER_VM>` dan `<IP_VM>` sesuai username dan alamat IP Bridged VM Linux masing-masing.
