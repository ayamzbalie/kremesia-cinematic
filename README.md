# Kremesia

Situs scroll story sinematik untuk kedai ayam kremes fiktif. Menggulir halaman memutar cerita sepiring ayam kremes: piring utuh, lapisannya terurai satu per satu dengan label, menyatu lagi disiram sambal, lalu mendarat di menu. Menggulir balik memutar semuanya mundur.

## Menjalankan

Buka `index.html` di browser, atau sajikan folder ini:

```bash
python3 -m http.server 8000
```

Lalu buka http://localhost:8000

## Catatan

- Satu berkas `index.html`: HTML, CSS, dan JavaScript inline, tanpa framework. Ilustrasi digambar dengan SVG dan dibangkitkan sebagian oleh JavaScript (kremesan, butir nasi, flek sambal).
- Satu nilai posisi scroll yang dihaluskan menggerakkan seluruh adegan, keterangan, dan label, sehingga arah balik otomatis terbalik.
- Menghormati `prefers-reduced-motion`, responsif untuk ponsel, dan teks tetap terbaca di setiap adegan.
- Nama kedai, menu, dan harga adalah contoh untuk keperluan tampilan. Tombol pesan memakai alamat email contoh; ganti dengan alamat asli sebelum dipakai berjualan.
- Parameter `?at=0.45` melompat ke posisi cerita tertentu, berguna untuk memeriksa adegan.
