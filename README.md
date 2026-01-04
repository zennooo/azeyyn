# ZEN Store (Vercel Backend)

Link-store sederhana ala *lynk* (versi ZEN):
- **Publik**: list produk (thumbnail + judul + tombol Download)
- **Admin**: tambah/hapus produk pakai **kode rahasia**
- **Thumbnail**: upload dari galeri → disimpan di **Vercel Blob**
- **Data produk**: disimpan di **Vercel KV**

> Upload via server di Vercel punya limit **4.5MB** per request, jadi thumbnail sebaiknya dikompres (atau pakai client uploads kalau butuh file besar).

## Jalankan di lokal

1) Install deps

```bash
npm install
```

2) Copy env

```bash
cp .env.example .env.local
```

3) Isi env (lihat bagian **Environment Variables**)

4) Run

```bash
npm run dev
```

Buka:
- Publik: `http://localhost:3000`
- Admin: `http://localhost:3000/admin`

## Deploy ke Vercel

1) Push folder ini ke GitHub
2) Import project di Vercel
3) Di Vercel **Storage**:
   - Buat **KV** dan connect ke project
   - Buat **Blob** dan connect ke project

Vercel akan otomatis nambah env yang dibutuhkan untuk KV/Blob.

## Environment Variables

Wajib:
- `ADMIN_CODE` = kode rahasia admin (contoh: `ZEN12345`)

Otomatis dari Vercel (kalau kamu connect Storage):
- KV:
  - `KV_REST_API_URL`
  - `KV_REST_API_TOKEN`
  - (opsional) `KV_URL`, `KV_REST_API_READ_ONLY_TOKEN`
- Blob:
  - `BLOB_READ_WRITE_TOKEN`

> Untuk pakai env KV/Blob di lokal, cara paling gampang: pakai Vercel CLI lalu `vercel env pull .env.local`.

## Backup / Restore

Di `/admin` ada:
- **Export** → download `zen-products.json`
- **Import JSON** → paste isi export → **replace** semua produk

---

© ZEN
