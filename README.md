# Parlezo Hotel — Info & Asisten Tamu

Aplikasi web informasi & asisten tamu untuk **Parlezo Hotel** (Kagum Hotels), Labuan Bajo.

**Live demo:** [https://darwin9415.github.io/Aplikasi-informasi-hotel-parlezo/](https://darwin9415.github.io/Aplikasi-informasi-hotel-parlezo/)

---

## Fitur

- **Asisten tamu (chat)** — jawaban cepat seputar check-in/out, Wi-Fi, kamar, fasilitas, lokasi
- **Informasi hotel** — jam operasional, larangan, fasilitas kamar
- **Tipe kamar** — Signature, Horison Twin, Komodo Suite, dll.
- **Fasilitas** — restoran, laundry, antar-jemput bandara, concierge
- **Permintaan ke resepsionis** — form terstruktur, dikirim via WhatsApp
- **Kontak & lokasi** — alamat, bandara, pelabuhan, destinasi sekitar
- **Multi-bahasa** — Indonesia, English, 中文, Português, Français, العربية
- **Dark mode** — mengikuti preferensi sistem
- **Mobile-first** — nyaman di ponsel, mendukung safe-area (notch)

---

## Struktur proyek

```
Aplikasi-informasi-hotel-parlezo/
├── index.html          # Aplikasi utama (GitHub Pages)
├── assets/             # (opsional) gambar, icon, favicon
├── README.md
└── LICENSE
```

Deploy otomatis via **GitHub Pages** dari branch `main` / folder root.

---

## Cara menjalankan lokal

Buka `index.html` langsung di browser, atau:

```bash
# Python
python -m http.server 8080

# Node
npx serve .
```

Lalu buka `http://localhost:8080`.

---

## Kustomisasi data hotel

Data hotel tersimpan di objek JavaScript `H` di dalam `index.html`:

- `info` — check-in/out, Wi-Fi, parkir, pembayaran
- `kamar` — tipe & fasilitas kamar
- `fasilitas` — restoran, laundry, dll.
- `kontak` — telepon/WhatsApp, alamat, jarak ke destinasi
- `larangan` — aturan hotel

Terjemahan multi-bahasa ada di objek `D`.

**Saran keamanan:** jangan hardcode password Wi-Fi atau nomor internal jika aplikasi dibuka untuk publik luas. Arahkan tamu ke resepsionis untuk data sensitif.

---

## Teknologi

- HTML5 + CSS3 (custom properties, dark mode)
- Vanilla JavaScript (tanpa framework)
- Google Fonts: Cormorant Garamond
- Responsive, max-width mobile-first (~560px)

---

## Roadmap peningkatan

- [ ] Pisahkan gambar base64 ke file terpisah (kurangi ukuran)
- [ ] PWA (manifest + service worker) — “Add to Home Screen”
- [ ] Open Graph / meta share yang lebih lengkap
- [ ] Ikon SVG menggantikan emoji
- [ ] Mode offline dasar
- [ ] Analytics ringan (opsional)

---

## Kredit

Dikembangkan untuk **Parlezo by Kagum Hotels · Labuan Bajo**.

Situs resmi: [kagum-hotel.com](https://kagum-hotel.com)

---

## Lisensi

Lihat file [LICENSE](LICENSE). Untuk penggunaan internal hotel, sesuaikan sesuai kebijakan Kagum Hotels.
