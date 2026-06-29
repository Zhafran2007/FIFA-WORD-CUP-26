# ⚽ FIFA World Cup 2026 Predictor

Aplikasi prediksi tebak skor Babak 16 Besar & Juara Dunia FIFA World Cup 2026.
Dibbangun dengan HTML, CSS, dan JavaScript murni — siap deploy ke GitHub Pages.

## ✨ Fitur

| Fitur | Deskripsi |
|-------|-----------|
| 🏟 Dashboard | Statistik peserta, pertandingan hari ini, top predictor |
| 📅 Jadwal Resmi | Seluruh jadwal 16 pertandingan Babak 16 Besar |
| 🏆 Bracket | Isi bagan bracket fase gugur dari 16 Besar hingga Final |
| 🎯 Tebak Skor | Input nama + pilih pertandingan + tulis skor prediksi |
| 👑 Juara Dunia | Pilih negara juara dengan autocomplete + tally berapa yang pilih tiap tim |
| 📊 Leaderboard | Peringkat otomatis berbasis sistem poin |

## 🎯 Sistem Poin

- **+3 poin** — Tebak pemenang benar (menang/seri/kalah)
- **+5 poin** — Tebak skor TEPAT (exact score)
- **+10 poin** — Tebak juara dunia benar
- Data tersimpan di **localStorage** browser (tidak perlu server/database)

## 🚀 Cara Deploy ke GitHub Pages

### Langkah 1 — Buat Repository
```
1. Buka github.com → New repository
2. Nama repo: wc2026-predictor (atau bebas)
3. Visibility: Public
4. Klik "Create repository"
```

### Langkah 2 — Upload File
```
1. Klik "uploading an existing file"
2. Upload file index.html ini
3. Commit changes
```

### Langkah 3 — Aktifkan GitHub Pages
```
1. Masuk ke Settings repo
2. Pilih menu "Pages" di sidebar
3. Source: Deploy from a branch
4. Branch: main → / (root)
5. Klik Save
6. Tunggu ~1-2 menit → URL aktif!
```

URL akan menjadi:
```
https://[username].github.io/[nama-repo]/
```

### Alternatif Deploy Cepat (Netlify Drop)
1. Buka **app.netlify.com/drop**
2. Drag & drop file `index.html`
3. Langsung online dalam 30 detik!

## 📁 Struktur File
```
wc2026-predictor/
└── index.html    ← semua kode (HTML + CSS + JS dalam satu file)
```

## 🛠 Tech Stack
- HTML5 + CSS3 + Vanilla JavaScript
- Google Fonts (Bebas Neue + Inter)
- LocalStorage untuk persistensi data
- Tidak butuh backend / Node.js / database

## 📝 Catatan untuk Dosen
Aplikasi ini dibangun menggunakan **Vibe Coding dengan AI** (Claude Sonnet),
sesuai ketentuan tantangan mata kuliah. Semua kode dalam satu file `index.html`
agar mudah diinspeksi dan di-deploy.
