# vryakn-pve-arm64

> **Proxmox VE (PVE) 8.x / 9.x AArch64 (ARM64) Universal Port & Repository**  
> Maintained by [@manciniputra28](https://github.com/manciniputra28) (vryakn)  
> Hosted on **GitHub Pages** with Custom Domain

---

## 📌 Overview

`vryakn-pve-arm64` adalah proyek pembuatan dan pendistribusian **APT Repository Proxmox VE (PVE)** secara universal untuk seluruh perangkat bersertifikasi **AArch64 / ARM64** (Single Board Computers seperti Raspberry Pi / Orange Pi, Server ARM64 Cloud/Baremetal, Ampere Altra, Apple Silicon VMs, dan sistem berbasis ARM64 64-bit umum lainnya).

Repository ini di-host langsung menggunakan **GitHub Pages** dan di-forward via Nginx / Cloudflare DNS ke custom domain `proxmox.repo.nyxcdn.biz.id`.

---

## 🚀 Features

- **GitHub Pages Hosted**: Infrastruktur High-Availability (HA), gratis, fast CDN global via GitHub Pages.
- **Universal AArch64 Support**: Kompatibel dengan semua sistem operasi berbasis Debian 12 (Bookworm) / Debian 13 (Trixie) pada arsitektur ARM64 / AArch64.
- **Proxmox VE Core Packages**: Porting komponen inti PVE (`pve-cluster`, `pve-manager`, `proxmox-ve`, `pve-qemu-kvm`, dll.) ke `arm64`.
- **Automated CI/CD**: Pembangunan dan kompilasi otomatis berbasis GitHub Actions ARM64 runners.

---

## 🛠️ Installation & Setup (APT Repository)

### 1. Import GPG Key
```bash
curl -fsSL https://proxmox.repo.nyxcdn.biz.id/key.gpg | sudo gpg --dearmor -o /etc/apt/trusted.gpg.d/vryakn-pve-arm64.gpg
```

### 2. Tambahkan Source List
```bash
echo "deb [signed-by=/etc/apt/trusted.gpg.d/vryakn-pve-arm64.gpg] https://proxmox.repo.nyxcdn.biz.id/ bookworm pve-no-subscription" | sudo tee /etc/apt/sources.list.d/vryakn-pve-arm64.list
```

### 3. Update & Install Proxmox VE
```bash
sudo apt update
sudo apt install proxmox-ve
```

---

## ⚙️ How GitHub Pages Hosting Works

Struktur APT Repository diletakkan di branch `gh-pages` (atau direktori `docs/` pada branch `main`):
```text
gh-pages/
├── CNAME                  # CNAME file: proxmox.repo.nyxcdn.biz.id
├── key.gpg                # Public GPG key untuk apt verification
├── dists/
│   └── bookworm/
│       ├── Release
│       ├── Release.gpg
│       ├── InRelease
│       └── pve-no-subscription/
│           └── binary-arm64/
│               ├── Packages
│               └── Packages.gz
└── pool/
    └── pve-no-subscription/
        └── *.deb          # File paket .deb Proxmox VE ARM64
```

---

## 📁 Repository Structure

```text
.
├── scripts/       # Skrip kompilasi & pembangun paket Debian (.deb)
├── conf/          # Konfigurasi reprepro APT Repository
├── docs/          # Dokumentasi teknis & panduan instalasi
└── README.md      # Dokumentasi utama proyek
```

---

## 📄 License

Proyek ini berlisensi **AGPL-3.0 / GPL-3.0** mengikuti lisensi asli komponen upstream Proxmox VE.
