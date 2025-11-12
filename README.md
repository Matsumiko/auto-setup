# 🚀 VPS Auto Setup & Automation Script

![Version](https://img.shields.io/badge/version-1.1-blue)
![Bash](https://img.shields.io/badge/shell-bash-green)
![License](https://img.shields.io/badge/license-MIT-orange)
![Status](https://img.shields.io/badge/build-passing-success)

---

## 🧩 Description

**VPS Auto Setup** adalah script otomatisasi lengkap untuk server Linux/VPS.  
Script ini akan melakukan instalasi, konfigurasi keamanan, optimasi sistem, dan setup otomatis seperti:

- ✅ Auto Reboot dengan notifikasi Telegram  
- ✅ Auto Start service setelah reboot  
- ✅ Fail2Ban untuk keamanan SSH & Nginx  
- ✅ System Optimizations (ulimit, sysctl, TCP BBR)  
- ✅ Crontab otomatis (reboot, backup, monitoring, logrotate)  
- ✅ Telegram bot notification (before & after reboot)  
- ✅ Custom `rc.local` untuk menjalankan task startup  

---

## 🧠 Features Summary

| Fitur                        | Keterangan                                                                 |
|------------------------------|---------------------------------------------------------------------------|
| 🔄 **Auto Reboot**           | Reboot otomatis setiap hari pukul **04:30 (server time)** dengan notifikasi |
| 🤖 **Telegram Integration**  | Kirim pesan sebelum & sesudah reboot ke channel/ID Telegram               |
| 🛡️ **Fail2Ban**              | Proteksi brute-force SSH & Nginx                                         |
| ⚙️ **System Optimization**   | Meningkatkan performa jaringan & batasan sistem                          |
| 🕐 **Cron Jobs**              | Jadwal otomatis (reboot, backup, logrotate, monitoring)                  |
| 🚨 **Post-Reboot Actions**    | Restart service penting setelah reboot                                   |
| 📦 **Log System**            | Log setup dan event tersimpan di `/var/log/`                             |

---

## 💽 Supported OS

| Distro | Versi |
|--------|--------|
| Ubuntu | 20.04 / 22.04 / 24.04 |
| Debian | 10 / 11 / 12 |
| AlmaLinux / Rocky | 8+ *(belum sepenuhnya diuji)* |

---

## ⚙️ Installation

Jalankan perintah di bawah ini sebagai **root**:

```bash
git clone https://github.com/Matsumiko/autosetup.git && cd autosetup && chmod +x * && bash setup.sh
````

Script akan otomatis:

* Menampilkan banner keren ✨
* Mengecek koneksi & izin root
* Menginstal Fail2Ban
* Mengatur Telegram Bot Token dan Chat ID
* Membuat file auto-reboot
* Menambahkan cron job otomatis
* Mengoptimalkan konfigurasi sistem
* Mengaktifkan `rc.local` agar auto-start berjalan

---

## 💬 Telegram Integration

Script akan meminta kamu untuk mengisi:

1. **Bot Token** – contoh: `123456789:ABCDEFghijklMNOpqrstUVWXyz`
2. **Chat ID** – untuk menerima log setup
3. **Chat ID (Reboot Notif)** – channel atau grup yang menerima notifikasi reboot

### Contoh Notifikasi:

**Sebelum reboot:**

```
⚠️ SCHEDULED SYSTEM REBOOT (04:30) ⚠️
Rebooting in 30 seconds...
```

**Setelah reboot:**

```
🎯 SYSTEM REBOOT COMPLETED 🎯
✅ All systems operational
🤖 Automated by: @fadzdigital
```

---

## ⏰ Cron Job Schedule

| Waktu (Server)    | Task                     | Deskripsi                                   |
| ----------------- | ------------------------ | ------------------------------------------- |
| **04:30**         | `/root/autoreboot.sh`    | Reboot otomatis & kirim notifikasi Telegram |
| **Tiap 2 jam**    | `/usr/local/sbin/backup` | Backup otomatis (jika tersedia)             |
| **Tiap 30 menit** | System health check      | Cek apakah sistem berjalan normal           |
| **02:00**         | Log rotation             | Bersihkan dan rotasi log harian             |

---

## 🧱 Directory Structure

```
/root/
├── setup.sh                  # Main installer
├── autoreboot.sh             # Auto reboot script
├── /etc/telegram_bot/
│   ├── bot_token
│   ├── chat_id
│   └── chat_id_notifreboot
├── /var/log/
│   ├── vps_setup.log         # Setup logs
│   ├── autoreboot.log        # Reboot logs
│   └── startup.log           # rc.local logs
```

---

## 🛠️ Post-Install Commands

Cek crontab:

```bash
crontab -l
```

Cek status Fail2Ban:

```bash
systemctl status fail2ban
```

Cek log setup:

```bash
cat /var/log/vps_setup.log
```

---

## 🧰 Uninstall / Remove

Jika ingin menghapus cron job autoreboot:

```bash
crontab -l | grep -v autoreboot.sh | crontab -
```

Untuk hapus script dan konfigurasi Telegram:

```bash
rm -rf /etc/telegram_bot /root/autoreboot.sh
```

---

## ⚡ Notes

* Pastikan **Bot Token** dan **Chat ID** benar agar notifikasi Telegram berfungsi.
* Jadwal reboot mengikuti **zona waktu server** (`timedatectl` untuk cek timezone).
* Gunakan VPS dengan RAM minimal **512MB** dan disk minimal **1GB**.

---

## ❤️ Credits

* 🧑‍💻 **Author:** [MikkuChan / @fadzdigital](https://github.com/Matsumiko)
* 📅 **Version:** 1.1
* ⚙️ **Maintained by:** Matsumiko Team
* 📬 Telegram Support: [@fadzdigital](https://t.me/fadzdigital)

---

## 📜 License

Released under the [MIT License](LICENSE).
Feel free to fork, modify, and improve — just keep the credits 🫶
