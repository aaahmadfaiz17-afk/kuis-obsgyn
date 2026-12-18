# Latihan CBT Obsgyn

Situs kuis statis satu file (index.html). Tidak perlu build, server, atau database.

## Deploy pertama kali (GitHub → Vercel)

1. Buat akun di https://github.com dan https://vercel.com (di Vercel pilih "Continue with GitHub").
2. Di GitHub klik **New repository**, beri nama `kuis-obsgyn`, pilih **Public** atau **Private**, lalu **Create repository**.
3. Di halaman repo baru klik **uploading an existing file**. Seret `index.html`, `vercel.json`, dan `README.md` dari folder ini (file-nya, bukan foldernya). Klik **Commit changes**.
4. Buka https://vercel.com/new, pilih repo `kuis-obsgyn`, klik **Import**.
5. Framework Preset: **Other**. Build Command dan Output Directory biarkan kosong. Klik **Deploy**.
6. Setelah selesai, Vercel memberi alamat seperti `kuis-obsgyn.vercel.app`. Alamat ini bisa dibuka di HP atau laptop mana pun.

## Memperbarui soal

1. Buka `index.html` di GitHub, klik ikon pensil (**Edit this file**).
2. Soal disimpan dalam lima kelompok: `const B0 = [` (soal 1–10), `const B1 = [` (11–30), `const B2 = [` (31–60), `const B3 = [` (61–84), dan `const B4 = [` (91–110). Tekan Ctrl+F (Cmd+F di Mac) untuk mencarinya.
3. Mengubah soal yang ada: cari `n:` diikuti nomornya (misalnya `n:27,`), lalu ubah teks di dalam tanda kutip.
4. Menambah soal: salin satu blok `{ n:..., topic:..., ... }` utuh, tempel sebelum tanda `];` di akhir kelompok `B4` (beri koma setelah blok sebelumnya), lalu ubah isinya dan beri nomor baru yang belum dipakai.
5. Isian penting di setiap blok:
   - `key`: huruf kunci final, misalnya `"b"`. Tulis `null` (tanpa tanda kutip) bila kunci tidak bisa dipastikan; soal itu tetap tampil tetapi tidak dihitung dalam skor.
   - `src`: huruf kunci di file sumber.
   - `status`: `"ok"`, `"dikoreksi"`, `"verifikasi"`, atau `"tidak"`.
   - `refs`: daftar rujukan. Bentuk paling sederhana: `{k:"Judul sumber", t:"bab dan halaman", u:"https://alamat-sumber"}`. Isian `u` boleh dihapus bila tidak ada tautan.
6. Klik **Commit changes**. Vercel otomatis memperbarui situs dalam 1–2 menit.

Catatan: jangan mengubah nomor (`n`) soal yang sudah ada, karena progres jawaban di browser disimpan per nomor soal. Bila situs tampil kosong setelah diedit, kemungkinan ada koma atau tanda kutip yang terlewat; kembalikan ke versi sebelumnya lewat tab **History** di GitHub.
