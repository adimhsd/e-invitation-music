# e-invitation-music

Repositori aset musik latar untuk platform [e-invitation](https://e-invitation.cloud.run/).

Daftar lagu dimuat secara otomatis dari `catalog.json` melalui endpoint `/api/public/music` dan diputar langsung melalui CDN jsDelivr.

## Cara Menambahkan Lagu Baru (Tanpa Deploy Ulang Web App)

1. Siapkan file `.mp3` dengan nama **huruf kecil dan tanda hubung** (tanpa spasi, tanda kurung, atau simbol khusus), contoh: `instrumen-islami-lembut.mp3`.
   - Disarankan durasi 1–2 menit dan ukuran ringan (`< 5 MB`, maksimal batas jsDelivr `20 MB` per file).
2. Letakkan file tersebut di dalam folder `audio/`.
3. Tambahkan entri baru ke dalam array `tracks` pada `catalog.json`:

```json
{
  "id": "instrumen-islami-lembut",
  "title": "Instrumen Islami Lembut",
  "artist": "Nama Artis / Sumber",
  "mood": "Khidmat & Tenang",
  "categories": ["khitanan", "aqiqah", "pengajian", "halal_bihalal"],
  "file": "audio/instrumen-islami-lembut.mp3",
  "url": "https://cdn.jsdelivr.net/gh/adimhsd/e-invitation-music@main/audio/instrumen-islami-lembut.mp3"
}
```

4. Commit dan push ke branch `main`. Dalam ±5 menit, lagu baru akan otomatis muncul pada pilihan musik di **Buat Undangan** dan **Edit Undangan** tanpa perlu deploy ulang Cloud Run.

## Catatan Hak Cipta

Jika platform dibuka untuk publik luas, gunakan musik bebas hak cipta (*royalty-free* / Creative Commons) untuk menghindari klaim atau penghapusan konten.
