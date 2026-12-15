# 🎯 CEH Engage — Open Book

> Kisi-kisi & referensi *open-book* untuk lab **CEH Engage (EC-Council iLabs)** — Part I sampai IV, total **60 challenge**. Berisi soal, jawaban, command/tahapan, dan penunjuk **di mana jawabannya dibaca** pada output. Dibungkus jadi satu halaman HTML dengan pencarian cepat.

![Status](https://img.shields.io/badge/challenge-60-blue)
![Parts](https://img.shields.io/badge/parts-I–IV-6d28d9)
![Build](https://img.shields.io/badge/stack-single%20HTML%20file-success)
![Offline](https://img.shields.io/badge/offline-ready-16a34a)
![Author](https://img.shields.io/badge/author-azkakz-black)
![License](https://img.shields.io/badge/license-MIT-informational)

---

## ⚠️ Disclaimer

Repo ini **khusus untuk latihan di lingkungan lab resmi CEH Engage / iLabs milik EC-Council** yang memang disediakan untuk belajar, dan untuk keperluan **mengajar / menyiapkan materi**. Semua target (IP, host, file) adalah mesin sandbox di dalam lab tersebut.

- **Jangan** gunakan teknik atau command di sini terhadap sistem, jaringan, atau perangkat yang bukan milik Anda atau tanpa izin tertulis.
- Konten ini bersifat edukatif. Penyalahgunaan di luar lab adalah tanggung jawab penggunanya sendiri.

---

## ✨ Fitur

- 📑 **Dua mode: Open Book + Cheatsheet** — tab *Open Book* berisi 60 challenge; tab *Cheatsheet* berisi referensi command CEH v13 praktik (scanning, brute force, hash cracking, remote access, stego, kripto, malware, Wireshark, wireless, web) — lihat juga versi markdown di [`CHEATSHEET.md`](CHEATSHEET.md).
- 🔍 **Pencarian pintar** — cari pakai topik, tool, IP, format jawaban, atau **tempel langsung kalimat soal aslinya**; hasil diurutkan berdasarkan relevansi. Di tab Cheatsheet, kotak yang sama memfilter bagian materi.
- 🌐 **Soal asli (EN) + terjemahan** — setiap challenge menyimpan teks soal versi lab, jadi mudah dicocokkan.
- 🎯 **"Cari di output"** — penunjuk tepat ke baris/kolom/field tempat jawaban berada, supaya tidak perlu mengubek output panjang.
- 🏷️ **Status jawaban** — label *pasti / verifikasi / scan live* di tiap challenge.
- 📋 **Tombol Copy** di tiap blok command.
- ☀️🌙 **Light & Dark mode** (default terang, bisa di-switch, tersimpan otomatis).
- ⚡ **Offline** — satu file `index.html`, tanpa dependency eksternal. Aman dibuka saat lab.

---

## 📚 Cakupan

| Part | Modul utama | Challenge | Tools khas |
|------|-------------|:---------:|------------|
| **I** | Footprinting, Scanning, Enumeration, Vulnerability Analysis | 15 | `nmap`, `nslookup`, OpenVAS |
| **II** | System Hacking, Malware, Sniffing, Social Engineering, DoS | 15 | `hydra`, `impacket`, `hashcat`, Wireshark, `steghide`, `searchsploit` |
| **III** | Session Hijacking, Evading IDS/Firewall/Honeypot, Hacking Web Server/App, SQL Injection | 15 | Wireshark, `sqlmap`, `smbclient`, `curl`, `whatweb` |
| **IV** | Wireless, Mobile, IoT/OT, Cloud, Cryptography | 15 | `adb`/PhoneSploit, Wireshark (MQTT), VeraCrypt, CrypTool, `md5sum` |

**Rekap status jawaban:** ✅ 24 pasti · 🟡 5 verifikasi · ⚪ 31 scan live

---

## 🚀 Cara pakai

Tidak perlu install apa pun.

```bash
git clone https://github.com/<username>/<repo>.git
cd <repo>
# lalu buka index.html di browser (double-click, atau):
xdg-open index.html     # Linux
open index.html         # macOS
start index.html        # Windows
```

Atau host statis via GitHub Pages: **Settings → Pages → Branch: main → /(root)**.

---

## 🔍 Contoh pencarian

| Ketik ini… | …langsung ketemu |
|------------|------------------|
| `OpenSSH` | Part I #7 (versi 8.9p1) |
| `AS-REP` | Part II #7 (c3ll0@123) |
| `WASC` | Part III #15 (19) |
| `MQTT humidity` | Part IV #6 |
| `Identify the IP address of a Linux-based machine with port 22` | Part I #3 (tempel soal langsung) |
| `192.168.0.222` | semua challenge yang menyinggung Domain Controller |

---

## 🏷️ Arti status

| Label | Arti |
|-------|------|
| 🟢 **pasti** | Jawaban sudah fix (dari pengerjaan/kunci lab). |
| 🟡 **verifikasi** | Kemungkinan besar benar dari pola/standar — tetap cek saat dijalankan. |
| ⚪ **scan live** | Nilai/IP/path dibaca saat command dijalankan di lab (command & lokasi bacanya sudah tersedia). |

---

## 🗂️ Struktur

```
.
├── index.html             # aplikasi web: tab Open Book (60 challenge) + tab Cheatsheet
├── CHEATSHEET.md          # cheatsheet command CEH v13 praktik (versi markdown)
├── CEH_Engage_OpenBook.md # sumber data challenge
├── README.md
└── LICENSE
```

Semua data challenge (soal, jawaban, command, penunjuk output) tersimpan sebagai JSON di dalam `index.html` — mudah diedit langsung di blok `<script type="application/json" id="data">`.

---

## 📝 Catatan

- Command sudah lengkap untuk challenge berbasis terminal; challenge berbasis GUI (Wireshark, VeraCrypt, CrypTool, Process Monitor, OpenVAS, PhoneSploit) diberi langkah step-by-step.
- Placeholder seperti `<IP>`, path wordlist (`~/rockyou.txt` / `/home/attacker/…`), parameter `sqlmap`, dan field form `hydra http-post-form` disesuaikan dengan kondisi lab saat pengerjaan.
- Jawaban *scan live* bisa diisi belakangan dengan mengedit field `ans` dan mengganti `"st":"live"` → `"st":"pasti"` pada entri terkait.

---

## 📄 Lisensi

Dirilis di bawah **MIT License** — lihat berkas [`LICENSE`](LICENSE).

**© 2026 azkakz.** Karya ini dibuat oleh **azkakz**.

## 🙋 Author

Dibuat oleh **azkakz** sebagai bahan ajar & referensi latihan CEH. Kontribusi/koreksi jawaban dipersilakan lewat *issue* atau *pull request*.
