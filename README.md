# Katalog HP Stock Ready (GitHub Pages)

Katalog HP second ready stok. Halaman statis `index.html` kanggo
GitHub Pages repo `faaa3108/Katalog-HP-Stock-Ready`
(https://faaa3108.github.io/Katalog-HP-Stock-Ready/).

## Cara kerjane

- **Stok urip** tetep diwaca soko file data Google Drive
  `katalog-publik-data.json` (ID tetep
  `1tjq3D8MaAM1Rt1wudJkRd-speOx2W8u4`) saben halaman dibukak.
  Update stok saben NETT cukup ganti isi file Drive iku, ora perlu
  push repo iki maneh.
- **Foto tajem**: foto asli soko Drive Foto Katalog di-resize
  max 1000px WebP kualitas 82, disimpen neng `photos/<id>/<n>.webp`
  (id = id unit neng file data, n = urutan foto, 1 = cover).
  Index nganggo foto lokal iki nek ono (`LOCAL_PHOTOS` neng
  `index.html`); nek unit durung ono foto lokal-e, fallback menyang
  `photos[]`/`img` soko file data Drive, banjur sprite lawas.
- `katalog-publik-data.json` neng repo iki salinan data kanthi
  `photos[]` URL github.io, kanggo cadangan/referensi. Sing diwaca
  katalog tetep file Drive urip, dudu salinan iki.
- `photos-manifest.json`: pemetaan id unit -> folder Foto Katalog
  lan jumlah foto.

## Nambah unit/foto anyar

1. Lebokke foto resize (max 1000px, WebP q82, tanpa EXIF) menyang
   `photos/<id>/1.webp`, `2.webp`, dst.
2. Tambahke `"id": jumlah` neng `LOCAL_PHOTOS` neng `index.html`
   lan update `photos-manifest.json`.
3. Push; stok/harga tetep soko file data Drive.

Unit sing wes ora stok: foto lokal-e iso dibuang soko repo ben
ora abot, nanging ora wajib — unit sing ora ono neng data Drive
ora ditampilke.
