# vryakn-pve-arm64

> **Proxmox VE (PVE) 8.x / 9.x ARM64 (AArch64) Custom Port & Repository**  
> Maintained by [@manciniputra28](https://github.com/manciniputra28) (vryakn)

---

## 📌 Overview

`vryakn-pve-arm64` adalah proyek pembuatan dan pendistribusian **APT Repository Proxmox VE (PVE) untuk arsitektur AArch64 / ARM64**. Proyek ini bertujuan untuk membawa ekosistem Proxmox VE ke perangkat berbasis ARM64 modern (Single Board Computers, ARM Cloud Servers, dan perangkat ARM64 teruji lainnya).

---

## 🚀 Features

- **Proxmox VE 8.x / 9.x Packages**: Porting komponen inti PVE (`pve-cluster`, `pve-manager`, `proxmox-ve`, `pve-qemu-kvm`, dll.) ke `arm64`.
- **Self-Hosted APT Repository**: Kemudahan instalasi paket via `apt update && apt install proxmox-ve`.
- **Native & Chroot Build Support**: Dukungan skrip kompilasi paket di lingkungan Debian ARM64 murni (termasuk Android/Termux root chroot).
- **Automated CI/CD**: Pembangunan dan kompilasi otomatis berbasis GitHub Actions ARM64 runners.

---

## 🛠️ Installation & Setup (APT Repository)

### 1. Import GPG Key
```bash
curl -fsSL https://manciniputra28.github.io/vryakn-pve-arm64/key.gpg | sudo gpg --dearmor -o /etc/apt/trusted.gpg.d/vryakn-pve-arm64.gpg
```

### 2. Tambahkan Source List
```bash
echo "deb [signed-by=/etc/apt/trusted.gpg.d/vryakn-pve-arm64.gpg] https://manciniputra28.github.io/vryakn-pve-arm64 bookworm pve-no-subscription" | sudo tee /etc/apt/sources.list.d/vryakn-pve-arm64.list
```

### 3. Update & Install Proxmox VE
```bash
sudo apt update
sudo apt install proxmox-ve
```

---

## 💻 Native Chroot Environment (Development / Build Node)

Untuk menggunakan HP Samsung A14 5G / Linux ARM64 sebagai Lingkungan Build:

```bash
# Masuk ke Debian 13 (Trixie) ARM64 Native Chroot:
su
export DEBIAN_PATH=/data/data/com.termux/files/usr/var/lib/proot-distro/containers/debian/rootfs
chroot $DEBIAN_PATH /lib/ld-linux-aarch64.so.1 /bin/bash
export PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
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
