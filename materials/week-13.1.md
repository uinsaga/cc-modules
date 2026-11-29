# Modul Week 13: Cloud Object Storage (Cloudflare R2) & Content Delivery Network (CDN)

## Capaian Pembelajaran (Sub-CPMK 7.1.13)

Mahasiswa mampu memahami arsitektur **Cloud Object Storage** dan **Content Delivery Network (CDN)**, membedakan karakteristik *object storage* dengan penyimpanan lokal/server, mengonfigurasi *bucket* dan kebijakan akses publik pada **Cloudflare R2**, mengunggah objek menggunakan kredensial S3 via **AWS CLI**, serta menganalisis distribusi aset dan *caching* melalui jaringan global Cloudflare.

---

## Daftar Isi

1. [Prasyarat Perangkat & Sistem](https://www.google.com/search?q=%23-prasyarat-perangkat--sistem)
2. [Landasan Teori](https://www.google.com/search?q=%23-landasan-teori)
3. [Langkah-Langkah Praktikum (Hands-On)](https://www.google.com/search?q=%23-langkah-langkah-praktikum-hands-on)
4. [Tugas & Evaluasi Mandiri](https://www.google.com/search?q=%23-tugas--evaluasi-mandiri)
5. [Panduan Troubleshooting (Solusi Kendala)](https://www.google.com/search?q=%23-panduan-troubleshooting-solusi-kendala)

---

## Prasyarat Perangkat & Sistem

Sebelum memulai praktikum:

* Memahami alur dasar aplikasi web, *web server* (LEMP), dan kontainerisasi (*Pertemuan 11–12*).
* Memiliki peramban (*browser*) modern, terminal/CLI, dan koneksi internet aktif.
* Memiliki akun gratis di **Cloudflare** (`[https://dash.cloudflare.com](https://dash.cloudflare.com)`).
* Terpasang **AWS CLI** (`aws --version`) di komputer/terminal lokal untuk berlatih perintah standar S3 (*S3-compatible CLI*) terhadap *endpoint* Cloudflare R2.
* *(Catatan teknis Cloudflare R2: pada dasbor Cloudflare, aktivasi R2 terkadang meminta metode pembayaran untuk verifikasi kuota berbayar jika melewati batas gratis, namun Free Tier R2 menyediakan kuota penyimpanan bulanan dan **tanpa biaya egress/pengiriman data keluar**—yang sangat relevan dibahas sebagai keunggulan arsitektur cloud).*

---

## Landasan Teori

### 1. Kenapa Aplikasi Web Membutuhkan Cloud Object Storage?

Pada *deployment* awal atau praktikum lokal (seperti LEMP atau Docker *volume*), berkas media (*gambar, video, dokumen, backup*) sering disimpan langsung pada *filesystem* server aplikasi. Pola ini mulai bermasalah saat aplikasi berkembang ke skala produksi:

* **Masalah skalabilitas & sinkronisasi:** Jika aplikasi berjalan pada beberapa *instance* atau *container*, berkas yang diunggah ke satu node tidak otomatis tersedia di node lain tanpa *shared storage* tambahan.
* **Beban *bandwidth* & *storage* server utama:** Melayani berkas besar secara langsung dari *web server* aplikasi menyedot memori, CPU, dan kuota *bandwidth* yang seharusnya difokuskan untuk logika aplikasi.

**Object Storage** menyimpan data sebagai *objek* (isi berkas + metadata + *unique key*) di dalam *bucket* dengan struktur datar (*flat*) dan diakses via HTTP/HTTPS.

### 2. Perbandingan Self-Hosted (MinIO), S3 Tradisional, dan Cloudflare R2

| Aspek | Self-Hosted (MinIO) | Object Storage Tradisional (AWS S3) | Cloudflare R2 |
| --- | --- | --- | --- |
| **Pengelolaan Infrastruktur** | Dikelola penuh oleh tim/admin sendiri. | Dikelola penuh oleh penyedia *cloud*. | Dikelola penuh oleh Cloudflare. |
| **Kompatibilitas API** | Kompatibel S3 API. | Standar asli AWS S3. | **Kompatibel S3 API** (*endpoint* S3). |
| **Biaya *Egress* (Keluar Data)** | Tergantung paket *bandwidth* VPS/ISP. | Umumnya dikenakan biaya per GB keluar. | **Rp0 / $0 *Egress Fee*** ke internet. |
| **Integrasi Edge / CDN** | Perlu konfigurasi *reverse proxy* & *cache* sendiri. | Biasanya dipasangkan dengan layanan CDN terpisah (misal CloudFront). | Terintegrasi erat dengan jaringan global Cloudflare. |

### 3. Bagaimana CDN Bekerja di Balik Object Storage?

**Content Delivery Network (CDN)** adalah jaringan *edge server* yang tersebar di berbagai kota/negara untuk mempercepat pengiriman konten statis ke pengguna:

1. Pengguna meminta berkas (misalnya gambar produk atau aset web).
2. Permintaan diarahkan ke *edge location* terdekat dari lokasi pengguna.
3. Jika salinan berkas belum ada di *cache* (*`MISS`* atau *`BYPASS`*), sistem mengambilnya dari *origin/bucket*, menyimpannya sementara di *edge*, lalu mengirimkannya ke pengguna.
4. Permintaan berikutnya untuk berkas yang sama dapat dilayani langsung dari *edge* (*`HIT`*) dengan latensi yang jauh lebih rendah.

### 4. Konsep Kunci pada Object Storage

* **Bucket:** Wadah logis tingkat atas untuk mengelompokkan objek (contoh: `kampus-assets`, `user-media`).
* **Object & Object Key:** Berkas yang disimpan beserta *path/key*-nya (contoh: `images/logo-kampus.png`).
* **Akses Publik vs. Privat:** Secara *default*, *bucket* bersifat privat demi keamanan. Untuk aset publik (seperti gambar web), akses publik perlu diaktifkan secara sadar melalui *Public Access / R2.dev subdomain* atau *Custom Domain*.
* **R2 API Tokens (Access Key & Secret Key):** Kredensial S3 yang dipakai aplikasi backend, *script*, atau CLI (seperti **AWS CLI**) untuk mengunggah/mengelola objek secara terprogram.

---

## Langkah-Langkah Praktikum (Hands-On)

### Bagian 1: Mengaktifkan Cloudflare R2 & Membuat Bucket

1. Masuk ke dasbor Cloudflare (`[https://dash.cloudflare.com](https://dash.cloudflare.com)`) dan login ke akun kamu.
2. Pada menu navigasi sisi kiri, pilih **R2 Object Storage** (atau **Storage & databases** -> **R2 object storage**).
3. Jika baru pertama kali menggunakan R2, ikuti alur aktivasi awal layanan R2 hingga masuk ke halaman **Overview**.
4. Klik tombol **Create bucket**.
5. Isi parameter *bucket*:
* **Bucket name:** `cloud-lab-assets-[nim]` (gunakan huruf kecil, angka, dan tanda hubung `-`, misalnya `cloud-lab-assets-230101`).
* **Location:** Biarkan otomatis (*Automatic*) atau pilih sesuai opsi yang tersedia.


6. Klik **Create bucket**.

---

### Bagian 2: Mengunggah Objek via Dasbor & Mengaktifkan Akses Publik

1. Buka *bucket* yang baru dibuat, lalu klik **Upload** (atau seret berkas langsung ke area unggah).
2. Unggah satu berkas gambar berukuran ringan (misalnya `poster-lab.png` atau `foto-profil.jpg`).
3. Setelah berkas muncul di daftar objek, klik nama berkas tersebut untuk melihat detail (*Object details*), termasuk **Object key**, ukuran, dan tipe konten (*Content-Type*).
4. **Mengaktifkan akses publik melalui R2.dev (untuk pengujian cepat):**
* Kembali ke halaman pengaturan *bucket* -> tab **Settings**.
* Cari bagian **Public access** -> **R2.dev subdomain**.
* Klik **Allow Access** / **Enable** (ketik konfirmasi jika diminta, misalnya `allow`).
* Salin URL publik **`*.r2.dev`** yang muncul.


5. **Uji akses di *browser*:**
* Buka tab baru di *browser* dan akses URL lengkap berkas, misalnya:
`https://<id-bucket>.r2.dev/poster-lab.png`
* Pastikan gambar tampil dengan baik.



*(Catatan: Untuk kebutuhan produksi yang lebih rapi dan profesional, domain sendiri/custom domain dapat dihubungkan ke bucket R2 melalui pengaturan **Custom Domains** di Cloudflare).*

---

### Bagian 3: Membuat R2 API Token (Kredensial S3)

1. Kembali ke halaman utama **R2 Object Storage** (bukan di dalam satu *bucket* tertentu).
2. Klik **Manage API Tokens** (atau tab **API** / **API Tokens**).
3. Klik **Create API token** (atau **Create Account API token**).
4. Beri nama token (contoh: `lab-awscli-token`), pilih izin yang sesuai (misalnya **Object Read & Write** untuk *bucket* tertentu atau seluruh *bucket*), lalu buat token.
5. Catat informasi yang ditampilkan:
* **Access Key ID**
* **Secret Access Key**
* **Endpoint URL** (format S3 Cloudflare R2, berbasis `Account ID` kamu: `https://<ACCOUNT_ID>.r2.cloudflarestorage.com`)


6. **Penting:** Simpan *Secret Access Key* di tempat aman karena biasanya hanya ditampilkan sekali saat pembuatan. Jangan pernah mengunggah *key* ini ke repositori GitHub publik.

---

### Bagian 4: Mengunggah Berkas Menggunakan AWS CLI (`aws s3`)

Karena Cloudflare R2 kompatibel dengan protokol S3, mahasiswa dapat berlatih menggunakan perintah **AWS CLI** untuk mengunggah dan memeriksa isi *bucket* langsung dari terminal.

1. Konfigurasikan profil khusus bernama `r2-lab` pada **AWS CLI**:
```bash
aws configure --profile r2-lab

```


Masukkan nilai sesuai token dari Bagian 3:
* **AWS Access Key ID:** `[Masukkan Access Key ID]`
* **AWS Secret Access Key:** `[Masukkan Secret Access Key]`
* **Default region name:** `auto`
* **Default output format:** `json`


2. Buat berkas uji coba lokal (misalnya `catatan-lab.txt`) lalu unggah ke *bucket* R2 menggunakan parameter `--endpoint-url`:
```bash
aws s3 cp catatan-lab.txt s3://cloud-lab-assets-[nim]/catatan-lab.txt \
  --endpoint-url https://<ACCOUNT_ID>.r2.cloudflarestorage.com \
  --profile r2-lab

```


3. Verifikasi daftar berkas di dalam *bucket* melalui perintah `aws s3 ls`:
```bash
aws s3 ls s3://cloud-lab-assets-[nim]/ \
  --endpoint-url https://<ACCOUNT_ID>.r2.cloudflarestorage.com \
  --profile r2-lab

```


4. Jika akses publik *R2.dev* sudah aktif pada *bucket* tersebut, berkas juga dapat diakses lewat *browser* di `https://<id-bucket>.r2.dev/catatan-lab.txt` atau diunduh kembali via CLI dengan `aws s3 cp s3://... ./hasil-unduh.txt --endpoint-url ... --profile r2-lab`.

---

### Bagian 5: Inspeksi Respons HTTP & Perilaku Cache/Edge

1. Saat berkas/gambar terbuka di *browser*, tekan **`F12`** untuk membuka **Developer Tools**, lalu pindah ke tab **Network**.
2. Muat ulang halaman (`Ctrl + R` atau `F5`).
3. Klik permintaan berkas pada daftar *Network*, lalu periksa bagian **Response Headers**.
4. Catat informasi penting dari *header* respons:
* **`content-type`**: memastikan tipe MIME berkas terbaca benar (misalnya `image/png` atau `text/plain`).
* **`etag` / `last-modified**`: penanda versi/perubahan objek untuk validasi *cache*.
* **Header Cloudflare / *caching*** (seperti `cf-ray`, `cache-control`, atau `cf-cache-status` jika melalui *custom domain*/zona Cloudflare): menunjukkan permintaan melewati infrastruktur jaringan Cloudflare.


5. Bandingkan waktu *load* (*Timing* / *Transferred* / *Size*) pada pemuatan pertama dan pemuatan ulang berikutnya.

---

## Tugas & Evaluasi Mandiri

1. **Skenario Praktikum Mandiri:**
* Buat *bucket* kedua di Cloudflare R2 dengan nama **`tugas-media-[nim]`**.
* Unggah minimal **2 berkas**:
* 1 berkas gambar (`.jpg`/`.png`) melalui dasbor R2, dan
* 1 berkas teks/dokumen (`.txt`/`.md`) menggunakan perintah **AWS CLI** (`aws s3 cp ... --endpoint-url ...`).


* Aktifkan akses publik *R2.dev* pada *bucket* tersebut dan uji akses URL publiknya melalui jendela *Incognito / Private* di *browser*.
* Verifikasi isi *bucket* menggunakan perintah `aws s3 ls`.


2. **Laporan Praktikum:**
* Susun laporan singkat yang memuat:
1. **Tautan URL publik** dari berkas yang sudah diunggah dan terverifikasi dapat dibuka.
2. ***Screenshot* terminal AWS CLI** yang menunjukkan proses `aws s3 cp` dan hasil `aws s3 ls` pada *bucket* R2.
3. ***Screenshot* tab Network -> Response Headers** saat mengakses berkas di *browser*, disertai penjelasan singkat (3–5 kalimat) mengenai fungsi *object storage*, standar S3 CLI, dan CDN berdasarkan hasil pengamatanmu.


* Simpan berkas laporan dengan format: **`Week13_[NIM]_[NamaMahasiswa].pdf`**.

---

## Panduan Troubleshooting (Solusi Kendala)

| Masalah / Pesan Error | Kemungkinan Penyebab | Solusi Pengatasan |
| --- | --- | --- |
| **`InvalidAccessKeyId` atau `SignatureDoesNotMatch` saat `aws s3**` | *Access Key*, *Secret Key*, atau *Endpoint URL* (`https://<ACCOUNT_ID>.r2.cloudflarestorage.com`) salah ketik / terpotong. | Jalankan ulang `aws configure --profile r2-lab` dan pastikan *Endpoint URL* memakai `Account ID` Cloudflare yang tepat. |
| **`AccessDenied` saat `aws s3 cp` atau `aws s3 ls**` | *API token* dibuat dengan izin *Read-only* saja atau tidak mencakup *bucket* tujuan. | Buat *API token* baru dengan hak akses **Object Read & Write** pada *bucket* tersebut. |
| **Gambar/berkas tidak muncul lewat URL `r2.dev**` | Akses publik *R2.dev subdomain* belum diaktifkan pada *bucket* tersebut. | Masuk ke *bucket* -> **Settings** -> **Public access** (**R2.dev subdomain**) dan aktifkan akses publiknya. |
| **Gagal membuat *bucket* karena nama sudah dipakai** | Nama *bucket* R2 bersifat unik dalam lingkup akun/sistem atau tidak memenuhi aturan penamaan. | Gunakan nama unik dengan akhiran NIM/kode kelas, huruf kecil, angka, dan tanda hubung (`-`), tanpa spasi atau garis bawah berlebih. |
| **Lupa menyalin *Secret Access Key* setelah token dibuat** | Demi keamanan, *secret key* tidak ditampilkan ulang setelah halaman ditutup. | Cabut token lama pada menu **Manage API Tokens**, lalu buat token baru dan simpan kredensialnya segera. |

---
