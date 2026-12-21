# Panduan peningkatan profesional — Parlezo Hotel App

Ikuti langkah di bawah ini secara berurutan. Setiap langkah bisa dilakukan terpisah.

---

## 1. Struktur folder yang lebih rapi

```
Aplikasi-informasi-hotel-parlezo/
├── index.html
├── assets/
│   ├── hero.jpg          # ganti base64 hero
│   ├── icon-192.png
│   ├── icon-512.png
│   └── favicon.png
├── css/                  # opsional jika dipisah
│   └── app.css
├── js/                   # opsional
│   └── app.js
├── manifest.webmanifest
├── README.md
└── LICENSE
```

---

## 2. Meta tags profesional (tambahkan di `<head>`)

```html
<meta name="description" content="Asisten digital tamu Parlezo Hotel Labuan Bajo. Info kamar, fasilitas, Wi-Fi, check-in/out, dan hubungi resepsionis.">
<meta name="author" content="Parlezo by Kagum Hotels">
<meta name="robots" content="index,follow">
<link rel="canonical" href="https://darwin9415.github.io/Aplikasi-informasi-hotel-parlezo/">

<!-- Open Graph -->
<meta property="og:type" content="website">
<meta property="og:title" content="Parlezo Hotel — Info & Asisten Tamu">
<meta property="og:description" content="Informasi hotel dan asisten tamu Parlezo by Kagum Hotels, Labuan Bajo.">
<meta property="og:url" content="https://darwin9415.github.io/Aplikasi-informasi-hotel-parlezo/">
<meta property="og:image" content="https://darwin9415.github.io/Aplikasi-informasi-hotel-parlezo/assets/og-cover.jpg">
<meta property="og:locale" content="id_ID">

<!-- Twitter -->
<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:title" content="Parlezo Hotel — Info & Asisten Tamu">
<meta name="twitter:description" content="Informasi hotel dan asisten tamu Parlezo by Kagum Hotels, Labuan Bajo.">

<!-- PWA -->
<link rel="manifest" href="manifest.webmanifest">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="Parlezo Info">
```

---

## 3. CSS polish (tambahan kecil, dampak besar)

Tambahkan di akhir `<style>`:

```css
/* Transisi halus antar section */
.pane {
  animation: fadeIn .28s ease;
}
@keyframes fadeIn {
  from { opacity: 0; transform: translateY(6px); }
  to   { opacity: 1; transform: none; }
}

/* Tile hover lebih premium */
.tile {
  transition: transform .2s ease, box-shadow .2s ease, border-color .2s ease;
}
.tile:hover {
  transform: translateY(-2px);
  box-shadow: 0 12px 28px -16px rgba(20,35,31,.4);
}
.tile:active {
  transform: translateY(0);
}

/* Tombol kirim */
#send, #fkirim {
  transition: background .15s ease, transform .1s ease;
}
#send:active, #fkirim:active {
  transform: scale(.97);
}

/* Chat bubble */
#chatlog .bot,
#chatlog .user {
  animation: msgIn .25s ease;
}
@keyframes msgIn {
  from { opacity: 0; transform: translateY(8px); }
  to   { opacity: 1; transform: none; }
}

/* Status online indicator */
#assistantStatus::before {
  content: "";
  display: inline-block;
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: #3dba7a;
  margin-right: 6px;
  box-shadow: 0 0 0 3px rgba(61,186,122,.25);
}
```

---

## 4. Keamanan & konten

- Password Wi-Fi (`parelzo2023`) sebaiknya **tidak** ditampilkan di aplikasi publik, atau ganti teks menjadi:  
  *“Tanyakan password Wi-Fi ke resepsionis / di lobi.”*
- Nomor WhatsApp sudah benar (`+62 812-2020-1866`) — pastikan nomor aktif 24 jam.
- Tambahkan disclaimer singkat di footer:  
  *“Informasi dapat berubah. Untuk konfirmasi, hubungi resepsionis.”*

---

## 5. Ikon SVG (contoh pengganti emoji)

Ganti emoji di tile dengan SVG kecil agar tampilan lebih hotel-grade:

```html
<!-- Contoh icon chat -->
<svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" aria-hidden="true">
  <path d="M21 15a4 4 0 0 1-4 4H7l-4 3V7a4 4 0 0 1 4-4h10a4 4 0 0 1 4 4z"/>
</svg>
```

Simpan set ikon di `assets/icons/` atau inline di HTML.

---

## 6. GitHub Pages checklist

1. Settings → Pages → Source: **Deploy from a branch** → `main` / root
2. Pastikan `index.html` ada di root
3. Setelah push, tunggu 1–2 menit lalu hard-refresh
4. Uji di ponsel nyata + mode gelap

---

## 7. Checklist kualitas sebelum “go live”

- [ ] Semua 6 bahasa terbaca benar (terutama Arab RTL)
- [ ] Form WhatsApp membuka chat dengan template yang jelas
- [ ] Tidak ada password/data sensitif yang tidak perlu
- [ ] Favicon & theme-color sesuai brand
- [ ] Lighthouse: Performance > 80, Accessibility > 90
- [ ] Screenshot untuk README (desktop + mobile)

---

Setelah menerapkan poin di atas, aplikasi akan terasa lebih “produk hotel resmi” daripada proyek pribadi.
