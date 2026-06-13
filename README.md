# GSI Spec Picker — Office Add-in untuk Word

Panel modern di samping Word untuk memilih spesifikasi alat (checkbox + pencarian + grouping otomatis) dan membuat dokumen baru berisi hanya alat yang dipilih. Tanpa makro/VBA — file master tetap `.docx` biasa.

## Isi paket

| File | Fungsi |
|---|---|
| `taskpane.html` | Aplikasi add-in (UI + logika), satu file |
| `manifest.xml` | "KTP" add-in yang didaftarkan ke Word |
| `icon-32.png`, `icon-80.png` | Ikon add-in |

## Cara kerja

1. Buka file master spesifikasi di Word, buka panel **GSI Spec Picker**.
2. Panel membaca semua judul ber-style **Heading 1** dari dokumen → tampil sebagai checklist, dikelompokkan otomatis dari nama (mis. "Georadar – GSSI…" masuk grup GEORADAR). Tambah alat baru ke master = otomatis muncul, tanpa ubah kode.
3. Cari/centang alat → klik **Buat Dokumen** → Word membuka dokumen **baru** berisi salinan master yang sudah dipangkas (halaman judul + alat terpilih saja, gambar dan format utuh). Master tidak pernah berubah.
4. Save / export PDF dokumen baru tersebut.

## Setup 1 — Hosting (sekali saja)

Add-in Office wajib di-host di **HTTPS**. Dua pilihan:

### Pilihan A: NAS Synology (sejalan dengan rencana n8n Anda)
Prasyarat: DDNS `gsi-nas.synology.me` + sertifikat Let's Encrypt sudah aktif (sama dengan yang disiapkan untuk Azure OAuth n8n).

1. Aktifkan **Web Station** di Package Center (kalau belum).
2. Buat folder `web/specpicker/` dan salin 4 file paket ini ke sana.
3. Pastikan portal Web Station bisa diakses via HTTPS di domain DDNS Anda.
4. Tes di browser: `https://gsi-nas.synology.me/specpicker/taskpane.html` harus tampil.

### Pilihan B: GitHub Pages (gratis, 5 menit, tanpa NAS)
1. Buat repo (boleh private? — untuk Pages gratis harus public; file ini hanya kode UI, tidak berisi data alat/perusahaan, data tetap di file Word lokal Anda).
2. Upload 4 file, aktifkan **Settings > Pages**.
3. URL jadi `https://USERNAME.github.io/REPO/taskpane.html`.

> Jika URL Anda berbeda dari `https://gsi-nas.synology.me/specpicker/`, **edit `manifest.xml`** dan ganti semua URL (SourceLocation, IconUrl, HighResolutionIconUrl, AppDomain) sesuai lokasi hosting.

## Setup 2 — Daftarkan add-in ke Word (sekali saja, metode Shared Folder)

1. Buat folder di PC, mis. `C:\OfficeAddins`, dan taruh `manifest.xml` di sana.
2. Klik kanan folder → **Properties > Sharing > Share…** → tambahkan diri sendiri → Share. Catat path jaringannya, mis. `\\NAMA-PC\OfficeAddins`.
3. Word → **File > Options > Trust Center > Trust Center Settings > Trusted Add-in Catalogs**:
   - Catalog Url: isi path jaringan tadi → **Add catalog**
   - Centang **Show in Menu** → OK, lalu restart Word.
4. Word → tab **Insert (Sisipkan) > My Add-ins (Add-in Saya)** → tab **SHARED FOLDER** → pilih **GSI Spec Picker**.

## Pemakaian harian

1. Buka file master spesifikasi (`.docx` biasa, tanpa peringatan macro).
2. Insert > My Add-ins > GSI Spec Picker (Word mengingat panel terakhir, biasanya cukup sekali buka).
3. Cari → centang → **Buat Dokumen** → simpan/PDF-kan dokumen baru.

## Catatan teknis

- Butuh Word 2016+ / Microsoft 365 (WordApi 1.3). Juga jalan di Word Online (sideload via Insert > Add-ins > Upload My Add-in).
- Panel membaca dokumen yang **sedang aktif** — pastikan file master yang terbuka saat memakai panel.
- Dua entri "GNSS RTK - Emlid REACH RS 2" akan tampil dua kali (memang ada 2 unit); boleh di-rename di master jadi "Unit 1"/"Unit 2" agar jelas.
- Jika daftar kosong: cek judul alat memakai style Heading 1, lalu klik "Muat ulang".
