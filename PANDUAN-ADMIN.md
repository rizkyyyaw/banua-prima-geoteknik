# Panduan Admin Website

Halaman admin: **https://rizkyyyaw.github.io/banua-prima-geoteknik/admin/**

Lewat admin Anda bisa mengganti logo, favicon, foto hero & proyek, mengelola portofolio proyek (beserta foto-fotonya), semua teks (Indonesia & Inggris), nomor WhatsApp, telepon, alamat, dan lokasi Google Maps. Setiap klik **Simpan perubahan** membuat satu commit di repo ini, lalu website ter-update otomatis dalam ±1–2 menit.

## 1. Buat token GitHub (sekali saja)

1. Login ke GitHub dengan akun yang punya akses tulis ke repo `rizkyyyaw/banua-prima-geoteknik`.
2. Buka **https://github.com/settings/personal-access-tokens/new** (Fine-grained token).
3. Isi:
   - **Token name**: `Admin website BPG`
   - **Expiration**: pilih sesuai kebutuhan (mis. 90 hari / 1 tahun).
   - **Repository access**: *Only select repositories* → pilih `banua-prima-geoteknik`.
   - **Permissions → Repository permissions → Contents**: **Read and write**.
4. Klik **Generate token**, lalu salin token (diawali `github_pat_...`). Token hanya tampil sekali.

## 2. Login ke admin

1. Buka halaman admin di atas.
2. Tempel token, klik **Masuk**. Owner & repo terisi otomatis.
3. Centang **Ingat saya di perangkat ini** hanya di komputer pribadi.

## 3. Mengedit

- **Gambar**: klik *Ganti gambar*, pilih file JPG/PNG/WebP. Foto otomatis diperkecil (maks. 1920 px) agar website tetap cepat.
- **Portofolio**: klik *+ Tambah proyek*, isi nama proyek (ID & EN), jenis pekerjaan, lokasi, tahun, klien (opsional), dan deskripsi. Klik *+ Tambah foto* (bisa pilih beberapa foto sekaligus). Foto pertama jadi sampul; urutan foto diatur dengan tombol ‹ ›, urutan proyek dengan *Naikkan/Turunkan*. Proyek tanpa foto tampil di daftar "Proyek lain yang telah ditangani".
- **Teks (ID / EN)**: pilih tab bahasa, ubah teks. Pada judul hero, kata di antara `<em>` dan `</em>` tampil berwarna merah.
- **Kontak**: nomor WhatsApp ditulis format internasional tanpa `+`, mis. `6282350248531`.
- Klik **Simpan perubahan**. Tunggu 1–2 menit lalu refresh website.

Semua perubahan tercatat di riwayat commit repo, jadi bisa dikembalikan kapan saja.

## Keamanan

- Jangan bagikan token ke siapa pun. Token disimpan hanya di browser Anda (tidak dikirim ke server lain selain GitHub).
- Jika token bocor atau perangkat hilang: hapus token di https://github.com/settings/personal-access-tokens lalu buat yang baru.
- Untuk menambah admin lain: undang akunnya sebagai *collaborator* di **Settings → Collaborators**, lalu ia membuat token sendiri.
