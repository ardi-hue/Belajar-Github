# Belajar-Github
1. Pentingnya Penggunaan Command Line (CLI)
Command Line adalah antarmuka berbasis teks yang memungkinkan kamu berinteraksi langsung dengan sistem operasi atau aplikasi (seperti Git).

Kecepatan dan Efisiensi: Setelah hafal perintahnya, kamu bisa mengeksekusi tugas jauh lebih cepat daripada harus klik sana-sini di menu GUI.

Akses Fitur Penuh: Beberapa fitur canggih Git terkadang tidak tersedia atau sulit ditemukan di aplikasi GUI, namun selalu ada di CLI.

Otomatisasi (Scripting): Kamu bisa menggabungkan berbagai perintah ke dalam satu script untuk melakukan tugas repetitif secara otomatis.

Universal: Perintah CLI sama di hampir semua sistem operasi (Windows, macOS, Linux), sehingga kamu tidak perlu belajar ulang antarmuka baru.

2. Langkah-Langkah Push Repository
Fungsi: Mengirimkan rekaman perubahan (commit) dari database lokal di komputer kamu ke server jarak jauh (remote repository) seperti GitHub atau GitLab agar tersimpan secara permanen di awan.

Langkah-langkah:

Status Check: Pastikan file siap dikirim dengan git status.

Staging: Tambahkan file ke area persiapan dengan:
git add .

Commit: Beri label pada perubahan tersebut:
git commit -m "Menambah fitur login"

Push: Kirimkan ke server:
git push origin main

3. Langkah-Langkah Clone Repository
Fungsi: Mengunduh salinan utuh sebuah proyek dari server (GitHub/GitLab) ke komputer lokal kamu. Berbeda dengan download ZIP, clone akan membawa seluruh riwayat perubahan proyek tersebut.

Langkah-langkah:

Cari URL: Salin alamat HTTPS atau SSH dari repository di GitHub.

Eksekusi: Di terminal, ketik perintah:
git clone https://github.com/username/nama-repo.git

Masuk ke Folder: Pindah ke direktori hasil clone:
cd nama-repo

4. Langkah-Langkah Pull dan Push Repository
Fungsi: Proses ini disebut sinkronisasi. Digunakan saat kamu bekerja dalam tim. Kamu perlu menarik (pull) pekerjaan temanmu agar kodemu tidak bentrok, lalu mengirimkan (push) hasil kerjamu.

Alur Kerja (Workflow):

Pull (Ambil Update): Selalu lakukan ini sebelum mulai bekerja.
git pull origin main

Coding: Lakukan perubahan pada file proyek.

Add & Commit: Simpan perubahan di lokal.
git add .
git commit -m "Memperbaiki bug pada header"

Push (Kirim Update): Kirim kembali ke server.
git push origin main