# Setup ShellGPT (sgpt) dengan GPT-6 Luna

Panduan memasang `sgpt` di terminal dan menghubungkannya ke API GPT-6 Luna dari penjual pihak ketiga, untuk latihan CTF.

- **Sistem:** Kali, Debian, atau Ubuntu (di Windows, jalankan lewat WSL)
- **Versi sgpt:** 1.5.1
- **Status tes:** instalasi dan konfigurasi sudah dites dengan server tiruan, belum dengan API penjual

## Yang perlu disiapkan

Minta tiga data ini dari penjual:

| Data | Contoh |
|---|---|
| API key | `sk-...` |
| Base URL | `https://alamat-penjual/v1` |
| Nama model | `gpt-6-luna` |

## 1. Install

```bash
sudo apt update && sudo apt install -y pipx
pipx install shell-gpt
pipx inject shell-gpt click
pipx ensurepath
```

Tutup terminal, lalu buka lagi.

Paket `click` wajib dipasang. Tanpa paket itu, sgpt berhenti dengan error `No module named 'click'`.

## 2. Masukkan API key dan pilih model

**Buka file konfigurasi:**

```bash
mkdir -p ~/.config/shell_gpt
nano ~/.config/shell_gpt/.sgptrc
```

**Isi empat baris ini.** Kalau file sudah ada isinya, cukup ubah baris yang sama:

```
OPENAI_API_KEY=sk-xxxxxxxx
API_BASE_URL=https://alamat-penjual/v1
DEFAULT_MODEL=gpt-6-luna
OPENAI_USE_FUNCTIONS=false
```

- Ganti `sk-xxxxxxxx` dengan API key Anda.
- Ganti `https://alamat-penjual/v1` dengan base URL dari penjual.
- Samakan `DEFAULT_MODEL` dengan nama model dari penjual. Ada yang memakai nama lain, misalnya `openai/gpt-6-luna`.
- Jangan pakai tanda kutip atau spasi di sekitar `=`.
- Untuk menempel di terminal, pakai `Ctrl+Shift+V` atau klik kanan lalu Paste.

**Simpan** dengan `Ctrl+O`, `Enter`, `Ctrl+X`, lalu batasi akses ke file itu:

```bash
chmod 600 ~/.config/shell_gpt/.sgptrc
```

**Periksa setelan** tanpa menampilkan API key:

```bash
grep -E "DEFAULT_MODEL|API_BASE_URL|USE_FUNCTIONS" ~/.config/shell_gpt/.sgptrc
```

Setelah sgpt dijalankan pertama kali, file ini akan terisi otomatis dengan setelan lain. Itu normal.

### Kalau sgpt meminta API key

Pesan `Please enter your OpenAI API key` berarti file konfigurasi belum ada. Tekan `Ctrl+C`, lalu buat filenya dengan langkah di atas. Kalau hanya key yang diisi, sgpt akan mengirimnya ke OpenAI, bukan ke penjual.

## 3. Sesuaikan kode sgpt

sgpt selalu mengirim parameter `temperature` dan `top_p`, sedangkan GPT-6 Luna menolaknya pada setelan bawaan. **Langkah ini wajib untuk GPT-6 Luna.** Perintah berikut menghapus kedua parameter tersebut, dan aman dijalankan berulang kali:

```bash
F=$(find ~/.local -path "*sgpt/handlers/handler.py" | head -1)
sed -i '/response = completion(/,/stream=True/{/temperature=temperature,/d;/top_p=top_p,/d}' "$F"
```

Periksa hasilnya:

```bash
grep -A5 "response = completion(" "$F"
```

Hasil yang benar tidak memuat `temperature` maupun `top_p`:

```
        response = completion(
            model=model,
            messages=messages,
            stream=True,
            **additional_kwargs,
        )
```

Ulangi langkah ini setiap kali sgpt di-update.

## 4. Tes

```bash
sgpt "halo, jawab satu kalimat"
```

Kalau dijawab, setup selesai.

## 5. Cara pakai

| Kebutuhan | Perintah |
|---|---|
| Tanya sekali | `sgpt "apa itu SUID?"` |
| Percakapan berlanjut | `sgpt --chat web01 "jelaskan SQL injection union"` |
| Analisis output | `grep open hasil_nmap.txt \| sgpt "service mana yang dicek dulu?"` |
| Minta kode saja | `sgpt --code "script python decode base64 berulang"` |
| Minta perintah shell | `sgpt --shell "cari file SUID"` |
| Lihat daftar percakapan | `sgpt --list-chats` |
| Pakai model lain sekali | `sgpt --model nama-model "pertanyaan"` |

Pada `--shell`, baca dulu perintahnya sebelum memilih Execute.

Riwayat percakapan disimpan di `/tmp/chat_cache` dan bisa hilang saat komputer restart. Salin catatan penting ke file sendiri.

## Menghemat token

- Pakai nama chat baru untuk tiap challenge, misalnya `web01` atau `crypto02`. Mode `--chat` mengirim ulang riwayatnya di setiap pertanyaan.
- Mulai chat baru kalau percakapan sudah lebih dari sekitar 10 giliran.
- Saring output dengan `grep`, `head`, atau `tail` sebelum dikirim.

## Mengatasi error

| Pesan | Solusi |
|---|---|
| `sgpt: command not found` | Buka terminal baru, atau jalankan lagi `pipx ensurepath` |
| `No module named 'click'` | Jalankan `pipx inject shell-gpt click` |
| `401` | Key salah, ada spasi yang ikut tersalin, `API_BASE_URL` belum diisi, atau ada key lama (lihat di bawah) |
| `404` | Periksa base URL, biasanya harus berakhiran `/v1` |
| `model not found` | Samakan `DEFAULT_MODEL` dengan nama dari penjual |
| `temperature` atau `top_p` not supported | Ulangi langkah 3 |
| `Function tools ... not supported` | Pastikan `OPENAI_USE_FUNCTIONS=false` |
| `429` | Kuota habis atau terlalu banyak permintaan, tunggu lalu cek sisa kuota |

### Tetap `401` padahal key sudah benar

Key di environment variable mengalahkan isi `.sgptrc`. Periksa dengan:

```bash
[ -n "$OPENAI_API_KEY" ] && echo "ada key lama" || echo "aman"
```

Kalau muncul "ada key lama", jalankan `unset OPENAI_API_KEY`, lalu coba lagi. Kalau muncul lagi di terminal baru, hapus baris `OPENAI_API_KEY` dari `~/.bashrc` atau `~/.zshrc`.

## Keamanan

- Jangan unggah `.sgptrc` atau API key ke GitHub, dan sensor key di screenshot.
- Penjual API bisa membaca semua prompt. Jangan kirim data kantor, kredensial asli, atau data pribadi.
- Gunakan hanya pada lab atau target CTF yang memang mengizinkan pengujian.
- Cek aturan lomba atau ujian, karena sebagian melarang bantuan AI.

## Mengembalikan atau menghapus

Kembalikan kode asli sgpt:

```bash
pipx install --force shell-gpt
pipx inject shell-gpt click
```

Hapus sgpt beserta konfigurasi dan API key-nya:

```bash
pipx uninstall shell-gpt
rm -r ~/.config/shell_gpt
```
