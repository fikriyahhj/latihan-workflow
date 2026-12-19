\# Contributing Guide



Dokumen ini berisi pedoman kontribusi dan standar penggunaan Git dalam pengembangan proyek. Setiap anggota tim wajib mengikuti aturan berikut agar proses pengembangan berjalan konsisten, terstruktur, dan mudah dipelihara.



\## 1. Branch Convention



Format penamaan branch:



`<type>/<short-description>`



| Type | Kegunaan | Contoh |

|---|---|---|

| `feature/` | Menambahkan fitur baru | `feature/123-user-login` |

| `fix/` | Memperbaiki bug | `fix/cart-total` |

| `hotfix/` | Perbaikan darurat | `hotfix/payment-down` |

| `refactor/` | Merapikan kode | `refactor/order-service` |

| `docs/` | Memperbarui dokumentasi | `docs/api-reference` |

| `test/` | Menambahkan pengujian | `test/checkout-flow` |

| `chore/` | Pemeliharaan proyek | `chore/update-deps` |



\*\*Aturan penamaan branch:\*\*

\- Menggunakan huruf kecil.

\- Menggunakan tanda hubung (-), bukan spasi atau underscore.

\- Menyertakan nomor tiket jika tersedia.

\- Panjang nama maksimal 50 karakter.

\- Branch dibuat dari branch utama (`main`) terbaru.



\## 2. Commit Convention



Setiap commit wajib mengikuti format Conventional Commits:



`<type>(<scope>): <subject>`



\*\*Jenis commit yang digunakan:\*\*



`feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, dan `revert`.



\*\*Contoh commit yang benar:\*\*



```text

feat(auth): add JWT refresh token

fix(cart): correct total when discount applied

docs(readme): update installation steps

```



\*\*Contoh commit yang salah:\*\*



```text

update file

fix bug

wip

```



\*\*Aturan penulisan commit:\*\*

\- Subject menggunakan huruf kecil.

\- Menggunakan kalimat perintah (imperative mood).

\- Tidak menggunakan tanda titik di akhir subject.

\- Panjang subject maksimal 50 karakter.

\- Body commit dipisahkan dari subject dengan satu baris kosong.

\- Gunakan referensi issue jika tersedia, misalnya `Closes #123`.



\## 3. Pull Request



Setiap perubahan kode harus diajukan melalui Pull Request (PR) sebelum digabungkan ke branch `main`.



Ketentuan Pull Request:

\- Judul PR mengikuti format Conventional Commits.

\- Ukuran perubahan diusahakan kurang dari 400 baris.

\- Wajib mendapatkan persetujuan minimal satu reviewer.

\- Semua pemeriksaan CI harus berhasil.

\- Penggabungan menggunakan metode Squash and Merge.

\- Deskripsi PR harus menjelaskan tujuan dan perubahan yang dilakukan.



\## 4. Code Review



Setiap anggota tim harus melakukan pemeriksaan kode sebelum menyetujui Pull Request.



Label komentar yang digunakan:



\- `blocking:` Menunjukkan masalah yang wajib diperbaiki sebelum merge.

\- `nit:` Memberikan saran kecil yang bersifat opsional.

\- `question:` Meminta klarifikasi terhadap bagian kode.

\- `praise:` Memberikan apresiasi terhadap perubahan yang baik.



Reviewer harus memastikan kode mudah dipahami, tidak menimbulkan konflik, dan sesuai standar proyek.



\## 5. Workflow Pengembangan



Urutan kerja yang harus diikuti:



1\. Berpindah ke branch utama dan mengambil perubahan terbaru.

2\. Membuat branch baru sesuai jenis pekerjaan.

3\. Mengembangkan fitur atau memperbaiki kode.

4\. Melakukan commit dengan format Conventional Commits.

5\. Mengirim branch ke repository GitHub.

6\. Membuat Pull Request.

7\. Menunggu proses review dan pemeriksaan CI.

8\. Menggabungkan perubahan menggunakan Squash and Merge.

9\. Menghapus branch yang sudah tidak digunakan.



Contoh perintah:



```bash

git checkout main

git pull origin main

git checkout -b feature/123-user-login

git add .

git commit -m "feat(auth): add user login"

git push -u origin feature/123-user-login

```



\## 6. Teknologi Proyek



Repository latihan ini menggunakan HTML untuk membangun halaman web sederhana. Pengembangan dilakukan dengan Git sebagai version control system dan GitHub sebagai tempat penyimpanan repository serta pengelolaan Pull Request.



Setiap kontribusi harus memperhatikan struktur file, keterbacaan kode, dan konsistensi perubahan.



\## 7. Hal yang Dilarang



Anggota tim dilarang melakukan hal berikut:



\- Melakukan push langsung ke branch `main`.

\- Menggunakan commit message yang tidak jelas seperti `wip`, `test`, atau `asdf`.

\- Mengunggah file `.env`, `node\_modules/`, password, token, atau informasi rahasia.

\- Mengubah riwayat branch yang sudah di-push dan sedang digunakan anggota lain melalui rebase tanpa koordinasi.

\- Menggabungkan Pull Request tanpa pemeriksaan yang diperlukan.



\## Penutup



Pedoman ini dibuat sebagai standar bersama dalam pengembangan proyek agar seluruh anggota tim dapat bekerja secara konsisten, menjaga kualitas kode, serta mempermudah proses kolaborasi menggunakan Git dan GitHub.

