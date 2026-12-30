# VPN-lab

Hands-on VPN lab using OpenVPN: fundamentals, server setup, PKI, client configuration, monitoring, and security hardening.

---

> 📺 **Channel YouTube:** [Very Research — @veryresearch](https://www.youtube.com/@veryresearch) · 💻 **GitHub:** [veryacademy057-del](https://github.com/veryacademy057-del)

## 📖 Tentang

Seri lab VPN dengan OpenVPN di OPNsense: konsep dasar VPN, penyiapan jaringan host-only di VirtualBox, pembangunan PKI, konfigurasi OpenVPN server beserta firewall rules, lalu deploy dan uji client.

## 📚 Daftar Modul

| # | Modul | Isi | Video |
|:-:|-------|-----|:-----:|
| 1 | [VPN Fundamentals](./VPN-fundamentals/) | Konsep VPN: cara kerja, jenis, komponen PKI, relevansi di industri. | [▶️ Tonton](https://youtu.be/VFx6z_1zIgg) |
| 2 | [Infrastruktur VPN — Host-Only Adapter](./vpn-infrastructure-host-only-setup/) | Host-Only Adapter OPNsense di VirtualBox sebagai fondasi jalur VPN. | [▶️ Tonton](https://youtu.be/RGt3BEpqCAU) |
| 3 | [VPN PKI Configuration](./vpn-pki-configuration/) | Membangun PKI di OPNsense: CA, server certificate, client certificate. | [▶️ Tonton](https://youtu.be/VW8wrKlrLRk) |
| 4 | [Konfigurasi OpenVPN Server & Firewall Rules](./Konfigurasi%20OpenVPN%20Server%20%26%20Firewall%20Rules/) | Merakit OpenVPN instance, plugin Client Export, dan tiga firewall rules. | [▶️ Tonton](https://youtu.be/DxU-Dv5KI0I) |
| 5 | [Remote Access VPN — Client Deployment](./remote-access-vpn-client-deployment/) | Export .ovpn, import di OpenVPN Connect, dan uji koneksi ke semua VM lab. | [▶️ Tonton](https://youtu.be/OPsvTvSN50M) |

## 🚀 Cara Mengikuti Lab

1. Ikuti modul sesuai urutan pada tabel di atas.
2. Tiap modul punya README sendiri berisi konsep, langkah praktik, verifikasi, dan troubleshooting bila ada.
3. Video YouTube di kolom terakhir adalah penjelasan langkah demi langkah untuk modul tersebut.
4. Jalankan praktik di lingkungan yang sah: VM lab sendiri atau platform latihan seperti TryHackMe.

## 🧰 Prasyarat

- VirtualBox
- OPNsense (VM) sebagai firewall/router lab
- Klien Windows dengan OpenVPN Connect
- Host-Only Adapter untuk jalur komunikasi ke OPNsense

## 🗂️ Struktur Repo

```text
VPN-lab/
├── VPN-fundamentals/
├── vpn-infrastructure-host-only-setup/
├── vpn-pki-configuration/
├── Konfigurasi OpenVPN Server & Firewall Rules/
├── remote-access-vpn-client-deployment/
├── LICENSE
└── README.md
```

## 🔗 Tautan

- ▶️ YouTube: https://www.youtube.com/@veryresearch
- 💻 GitHub: https://github.com/veryacademy057-del

## 📝 Lisensi

MIT — lihat [LICENSE](./LICENSE).
