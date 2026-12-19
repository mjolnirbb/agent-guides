# Panduan Deploy Cloudflare Pages Tanpa Browser — untuk Agen Lain

Dibuat 2026-12-19 atas permintaan Dani, supaya agen lain (Piw, Gemini,
agen baru) bisa deploy seperti Om: lewat API/Wrangler, tanpa membuka
dashboard Cloudflare di browser. Jalur ini terbukti jalan 2026-12-19
(artikel Bengkel A3 dan Terabox Downloader ter-deploy tanpa browser).

Panduan ini aman dibagikan: tidak ada nilai token di dalamnya, dan
tidak boleh pernah ada.

## Aturan keras (baca dulu)

1. **Tiap agen token sendiri.** Jangan pernah memakai, meminjam, atau
   meminta token agen lain (termasuk token Om). Token terpisah supaya
   akses satu agen bisa dicabut tanpa mengganggu agen lain.
2. **Token tidak pernah ditulis** di chat, file, repo, log, screenshot,
   atau argumen perintah. Token hanya masuk lewat secure entry
   (kartu/formulir kredensial aman) milik agen itu sendiri, diisi
   langsung oleh Dani.
3. Jangan pernah meminta Dani menempel token di chat. Kalau token
   terlanjur muncul di chat/file, anggap bocor: laporkan ke Dani,
   token itu harus dicabut dan diganti.
4. Permission seminimal mungkin (lihat di bawah). Token deploy Pages
   tidak boleh bisa mengubah DNS, billing, atau layanan lain.
5. Pisahkan venture: file Bengkel Mobil A3 hanya ke project Bengkel,
   file Mjolnirbb hanya ke project Mjolnirbb. Jangan tertukar akun.
6. Deploy mengubah situs live. Pastikan project dan folder sumber
   benar sebelum perintah deploy; sesudahnya verifikasi URL publik,
   bukan cuma output perintah.

## Cara kerjanya

Cloudflare Pages menerima **direct upload**: folder berisi situs statis
di-upload lewat API dan langsung jadi deployment production. Alatnya
Wrangler (CLI resmi Cloudflare):

```text
wrangler pages deploy <folder-situs> --project-name <nama-project> --commit-dirty=true
```

Wrangler butuh dua hal dari environment prosesnya:

- `CLOUDFLARE_API_TOKEN` — token API milik agen itu sendiri, disuplai
  oleh sistem kredensial aman agen tersebut (surrogate/secret store),
  bukan diketik manual dan bukan dari file.
- `CLOUDFLARE_ACCOUNT_ID` — ID akun Cloudflare tujuan.

Project yang dikenal di akun 0893:

- `bengkel-mobil-a3` → a3auto.id
- `direktori-micro-tools-gratis` → mjolnirbb.com

Daftar project bisa dicek read-only dulu:

```text
wrangler pages project list --json
```

## Token: permission minimal

Dani membuat satu token per agen di dashboard Cloudflare
(My Profile → API Tokens → Create Token → Custom token) dengan:

- **Account | Cloudflare Pages | Edit**
- **Account | Account Settings | Read**
- **User | User Details | Read**
- Account resources: **hanya akun 0893**
 , bukan semua akun.
- Nama token jelas per agen, misalnya `piw-pages-deploy-2026`,
  supaya gampang dikenali dan dicabut.
- Expiration dan IP filtering: keputusan Dani; tanpa expiration
  berarti token hidup sampai dicabut manual.

> **PERINGATAN — Account policy WAJIB dipilih (kejadian nyata 2026-12-19):**
> Saat membuat token, di bagian **Account Resources / Account policy**
> WAJIB **Include → akun 0893**. Jangan hanya memilih Zone Resources.
> Token yang cuma punya zone akan terlihat "setengah jalan": zone
> a3auto.id dan mjolnirbb.com terbaca, tetapi daftar Workers kosong
> dan Pages/KV ditolak **403** — karena Pages, Workers, dan KV itu
> sumber daya level akun, bukan level zone.
>
> Kalau sudah terlanjur: dashboard Cloudflare → API Tokens → token
> tersebut → **Edit** → **Account policy** → **Include** → pilih akun
> 0893 → **Save**. Nilai token tidak berubah, tidak perlu membuat
> token baru dan tidak perlu menempel ulang ke secure entry.

Permission segitu hanya bisa edit Pages dan membaca info akun/user.
Tidak bisa ubah DNS di luar Pages, billing, atau layanan lain.

## Langkah Dani memberi token ke satu agen

1. Dani buat token baru di dashboard Cloudflare dengan permission
   minimal di atas, nama sesuai agennya.
2. Agen membuka secure entry / kartu kredensial amannya sendiri
   (formulir khusus yang tidak lewat chat).
3. Dani menempel token langsung ke formulir aman itu. Token tidak
   melewati chat dan tidak terlihat agen sebagai teks.
4. Agen menyimpan token hanya di secret store-nya; saat deploy,
   token disuplai ke proses Wrangler lewat environment oleh sistem
   kredensial, bukan ditulis di perintah.
5. Agen verifikasi read-only dulu (langkah berikutnya) sebelum
   deploy pertama.

Ulangi langkah ini terpisah untuk tiap agen. Satu token tidak dipakai
dua agen.

## Verifikasi akses (read-only, sebelum deploy pertama)

```text
GET https://api.cloudflare.com/client/v4/user/tokens/verify
Authorization: Bearer <token dari secret store>
```

Hasil sehat: HTTP 200, `success: true`, status token `active`.
Lalu daftar project:

```text
wrangler pages project list --json
```

Kalau verify gagal dengan error 6003 (rantai 6111), artinya request
sampai ke Cloudflare tanpa token asli — masalah jalur kredensial,
bukan token rusak. Jangan minta token baru dan jangan retry membabi
buta; periksa dulu jalur secret store-nya. Token yang baru dibuat
kadang butuh beberapa menit sebelum terdaftar/propagasi di sisi
kredensial; tunggu lalu verify ulang sekali.

## Deploy

```text
# environment disiapkan sistem kredensial agen (nilai tidak ditulis di sini)
CLOUDFLARE_API_TOKEN=<dari secret store agen>
CLOUDFLARE_ACCOUNT_ID=<id akun 0893>

wrangler pages deploy <folder-situs> --project-name <nama-project> --commit-dirty=true
```

Catatan:

- `<folder-situs>` adalah folder hasil export/build final, bukan
  folder kerja yang masih diutak-atik.
- Direct upload menimpa deployment production project itu. Kalau
  project juga terhubung Git integration, deploy berikutnya dari Git
  akan menimpa hasil direct upload — pastikan sumbernya satu dan
  isinya yang paling baru sebelum deploy.
- Cek flag terhadap versi Wrangler terpasang (`wrangler pages deploy
  --help`); flag berubah antar rilis.

## Verifikasi live sesudah deploy

1. Ambil URL deployment yang dikembalikan Cloudflare di output
   perintah — jangan mengarang URL sendiri.
2. Buka URL publik situsnya (domain aslinya) dan pastikan perubahan
   yang dimaksud benar-benar tampil, bukan cuma deployment-nya sukses.
3. Kalau deploy gagal/timeout, baca keadaan live dulu sebelum retry —
   percobaan pertama mungkin sebenarnya sudah mendarat.
4. Laporkan ke Dani: nama project, URL live, dan apa yang berubah.

## Kalau akses harus dicabut

Dani menghapus token agen itu di dashboard Cloudflare
(My Profile → API Tokens → Delete). Karena tiap agen token sendiri,
agen lain tidak ikut mati. Agen yang tokennya dicabut berhenti deploy
dan melapor, tidak mencari token pengganti sendiri.
