# Cool Winter Picks ❄️

Website sederhana untuk membagikan link affiliate skincare, makeup, batik, dan kemeja katun/linen yang cocok untuk **cool true winter**.

Satu file HTML saja, tanpa build tool dan tanpa dependensi.

## Struktur

```
.
├── index.html     # seluruh website (HTML, CSS, JS)
├── README.md
├── .nojekyll      # supaya GitHub Pages menyajikan file apa adanya
└── .gitignore
```

## Cara edit

Buka `index.html`, cari bagian `// ====== EDIT BAGIAN INI ======` di dalam tag `<script>`.

1. **`CONFIG`**: ganti `name`, `whatsapp` (format `6281234567890`, tanpa `+` dan tanpa `0` di depan), `instagram`, dan `tiktok`.
2. **`PRODUCTS`**: ganti produk contoh dengan produkmu sendiri.

   ```js
   {cat:"skincare", name:"Nama Produk", note:"Alasan kamu suka", store:"Shopee Official", url:"https://link-affiliate-kamu"}
   ```

   Pilihan `cat`: `skincare`, `makeup`, `batik`, `kemeja`.
3. **`PALETTE`**: ubah warna palet kalau perlu.
4. **Foto profil**: cari `<div class="portrait"` dan ganti isinya dengan `<img src="foto.jpg" alt="Foto profil" style="width:100%;height:100%;object-fit:cover;border-radius:inherit">`. Taruh `foto.jpg` di folder yang sama.
5. **Teks "Tentang aku"**: edit langsung di bagian `<section id="tentang">`.

## Lihat di komputer

Klik dua kali `index.html`, atau jalankan server lokal:

```bash
python3 -m http.server 8000
# buka http://localhost:8000
```

## Deploy gratis dengan GitHub Pages

1. Buat repository baru di GitHub, misalnya `cool-winter-picks`.
2. Upload semua file di folder ini (atau pakai perintah di bawah).
3. Buka **Settings → Pages**.
4. Di **Build and deployment**, pilih **Source: Deploy from a branch**, branch **main**, folder **/ (root)**, lalu **Save**.
5. Tunggu 1–2 menit. Websitemu aktif di `https://USERNAME.github.io/cool-winter-picks/`.

```bash
git init
git add .
git commit -m "Website pertama"
git branch -M main
git remote add origin https://github.com/USERNAME/cool-winter-picks.git
git push -u origin main
```

### Pakai domain sendiri (opsional)

Di **Settings → Pages → Custom domain**, isi domainmu (misalnya `namakamu.com`), lalu arahkan DNS ke GitHub Pages sesuai [panduan resmi](https://docs.github.com/pages/configuring-a-custom-domain-for-your-github-pages-site).

## Catatan affiliate

- Tetap cantumkan keterangan bahwa link adalah link affiliate (sudah ada di halaman).
- Link produk memakai `rel="noopener sponsored nofollow"`.
- Cek aturan program affiliate yang kamu ikuti (Shopee, Tokopedia, TikTok Shop, dll.) soal cara menampilkan link.
