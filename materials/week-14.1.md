# Modul Week 14: Production Cloud Deployment Stack (GitHub, Cloudflare Pages & R2)

## Capaian Pembelajaran (Sub-CPMK 7.1.14)

Mahasiswa mampu merancang alur *deployment* aplikasi web modern berbasis *cloud* secara mandiri menggunakan *free tier*, menghubungkan repositori kode (**GitHub**) dengan layanan *edge hosting* (**Cloudflare Pages**), mengintegrasikan aset statis/media dari **Cloudflare R2** (*Pertemuan 13*), serta memverifikasi aplikasi *live* di internet lengkap dengan sertifikat HTTPS otomatis dan *continuous deployment* berbasis *commit*.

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

* Telah menyelesaikan praktikum **Cloud Object Storage (Cloudflare R2) & CDN** (*Pertemuan 13*) dan memiliki berkas/aset publik yang dapat diakses melalui URL `*.r2.dev` (atau *custom domain*).
* Memahami alur dasar aplikasi web, *web server* (LEMP), dan kontainerisasi (*Pertemuan 11–12*).
* Memiliki akun **GitHub** (`[https://github.com](https://github.com)`) yang aktif.
* Memiliki akun **Cloudflare** (`[https://dash.cloudflare.com](https://dash.cloudflare.com)`) yang sama dengan akun R2 pada Pertemuan 13.
* Memiliki peramban (*browser*) modern dan koneksi internet aktif (opsional: terpasang **Git** di komputer lokal jika ingin melakukan *push* dari terminal selain edit langsung via GitHub).

---

## Landasan Teori

### 1. Dari Lab Lokal / Server Tunggal ke Cloud Deployment Stack

Pada pertemuan sebelumnya, praktikum banyak berpusat pada *environment* lokal atau satu mesin/server (seperti LEMP atau *container* di VirtualBox/Docker). Pada arsitektur *cloud deployment* modern yang umum dipakai industri untuk aplikasi web/frontend, komponen dipisahkan sesuai perannya:

| Komponen Stack | Peran di Arsitektur Cloud | Keuntungan Utama |
| --- | --- | --- |
| **GitHub** | Penyimpanan kode sumber (*Source Code / Git Repository*) & riwayat versi. | Melacak perubahan kode dan memicu *deployment* otomatis saat ada *commit/push*. |
| **Cloudflare Pages** | *Edge / Static & Frontend Hosting* berbasis jaringan global Cloudflare. | *Deploy* cepat, **HTTPS otomatis**, *bandwidth* gratis yang lapang, dan terintegrasi ke *edge network*. |
| **Cloudflare R2** | *Cloud Object Storage* untuk gambar, berkas unduhan, atau aset media terpisah. | Memisahkan aset berat dari kode aplikasi dan menekan biaya transfer data keluar (*zero egress*). |

### 2. Git-Connected Deployment (Alur Otomatis Tanpa Pipeline Rumit)

Dalam skenario kelas yang fokus ke *deployment* praktis (tanpa harus merakit *pipeline* CI/CD kompleks dari nol), platform seperti **Cloudflare Pages** (serupa dengan **Vercel** di ekosistem *frontend hosting*) menyediakan alur terhubung langsung ke GitHub:

1. Mahasiswa menyimpan kode aplikasi di repositori GitHub.
2. Cloudflare Pages terhubung ke repositori tersebut.
3. Setiap kali ada perubahan kode pada *branch* utama (misalnya `main`), Cloudflare Pages otomatis memproses *build* dan memperbarui situs *live* tanpa *downtime*.

### 3. Keamanan Konfigurasi: Environment Variables

Jika aplikasi web nantinya membutuhkan kunci API atau konfigurasi eksternal, kredensial tersebut tidak boleh ditulis langsung (*hardcoded*) ke dalam kode sumber publik di GitHub. Platform *deployment* menyediakan fitur **Environment Variables** untuk menyimpan nilai konfigurasi secara terpisah dari kode.

---

## Langkah-Langkah Praktikum (Hands-On)

### Bagian 1: Menyiapkan Repositori Aplikasi Web di GitHub

1. Masuk ke akun **GitHub** (`[https://github.com](https://github.com)`) dan klik tombol **New** (atau **+ -> New repository**).
2. Isi pengaturan repositori:
* **Repository name:** `cloud-deployment-week14`
* **Public / Private:** Pilih **Public** (agar mudah diperiksa saat penilaian) atau **Private** (pastikan izin akses *GitHub App* Cloudflare mencakup repositori ini).
* Centang **Add a README file**, lalu klik **Create repository**.


3. Di halaman utama repositori, klik **Add file -> Create new file** dan beri nama **`index.html`**.
4. Isi berkas `index.html` dengan halaman web sederhana yang menampilkan identitas mahasiswa serta memuat gambar/aset dari **Cloudflare R2 (Pertemuan 13)**:
```html
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Cloud Deployment Stack - Week 14</title>
  <style>
    body {
      font-family: system-ui, -apple-system, sans-serif;
      max-width: 760px;
      margin: 40px auto;
      padding: 0 20px;
      line-height: 1.6;
      color: #0f172a;
      background: #f8fafc;
    }
    .card {
      background: #ffffff;
      border: 1px solid #e2e8f0;
      border-radius: 12px;
      padding: 24px;
      box-shadow: 0 2px 10px rgba(15, 23, 42, 0.05);
    }
    .badge {
      display: inline-block;
      background: #ecfdf5;
      color: #047857;
      padding: 4px 12px;
      border-radius: 999px;
      font-size: 0.85rem;
      font-weight: 600;
    }
    img {
      max-width: 100%;
      height: auto;
      border-radius: 8px;
      margin-top: 12px;
      border: 1px solid #e2e8f0;
    }
    code {
      background: #f1f5f9;
      padding: 2px 6px;
      border-radius: 4px;
    }
  </style>
</head>
<body>
  <div class="card">
    <span class="badge">Live on Cloudflare Pages</span>
    <h1>Proyek Deployment Cloud Computing</h1>
    <p><strong>Nama:</strong> [Isi Nama Mahasiswa]</p>
    <p><strong>NIM:</strong> [Isi NIM Mahasiswa]</p>
    <p>
      Halaman ini di-<em>deploy</em> melalui <strong>Cloudflare Pages</strong> dari repositori <strong>GitHub</strong>,
      sedangkan aset visual di bawah diambil dari <strong>Cloudflare R2</strong>.
    </p>
    <!-- Ganti URL di bawah dengan URL publik file dari bucket R2 (Pertemuan 13) -->
    <img src="https://URL_PUBLIK_R2_KAMU/poster-lab.png" alt="Aset dari Cloudflare R2" />
  </div>
</body>
</html>

```


5. Klik **Commit changes...** untuk menyimpan berkas ke *branch* `main`.

---

### Bagian 2: Deployment Aplikasi ke Cloudflare Pages

1. Buka dasbor Cloudflare (`[https://dash.cloudflare.com](https://dash.cloudflare.com)`) dan login.
2. Pada menu navigasi kiri, pilih **Compute & AI -> Workers & Pages** (atau **Workers & Pages**), lalu klik **Create** / **Create application**.
3. Pilih tab **Pages** (atau opsi **Connect to Git**).
4. Hubungkan akun **GitHub** jika belum terhubung, lalu pilih repositori **`cloud-deployment-week14`** dan klik **Begin setup**.
5. Pada halaman konfigurasi *build & deployment*:
* **Project name:** `cloud-deploy-[nim]` (contoh: `cloud-deploy-230101`).
* **Production branch:** `main`.
* **Framework preset:** Pilih **None** (karena menggunakan HTML/CSS/JS statis; jika memakai framework JS/Vite/React, sesuaikan *build command* dan *output directory*-nya).
* **Build command:** Kosongkan (untuk HTML statis).
* **Build output directory:** Kosongkan atau isi `/` / `.` sesuai tampilan form.


6. Klik **Save and Deploy** dan tunggu hingga proses *deployment* selesai (status **Success** / **Active**).
7. Klik URL publik **`https://cloud-deploy-[nim].pages.dev`** yang diberikan untuk membuka aplikasi secara langsung di *browser* dan pastikan sertifikat HTTPS aktif.

---

### Bagian 3: Menguji Pembaruan Otomatis (Git Commit -> Live Update)

1. Kembali ke repositori `cloud-deployment-week14` di **GitHub**, buka berkas `index.html`, lalu klik ikon pensil (**Edit this file**).
2. Tambahkan paragraf pembaruan (misalnya catatan versi `v1.1 - Diperbarui otomatis via GitHub commit`), lalu klik **Commit changes**.
3. Buka kembali proyek kamu di **Cloudflare Pages** pada daftar *Deployments*:
* Amati bahwa *deployment* baru berjalan otomatis setelah *commit* masuk ke *branch* `main`.


4. Muat ulang (*refresh*) halaman `https://cloud-deploy-[nim].pages.dev` di *browser* dan pastikan teks pembaruan sudah muncul.

---

### Bagian 4: Catatan Ekosistem Platform Lain (Vercel & Supabase)

Dalam praktik industri, selain **Cloudflare Pages + R2**, tim pengembang juga sering memakai **Vercel** untuk *hosting* aplikasi *frontend/full-stack* dan layanan *cloud* lain (seperti **Supabase** atau **AWS S3**) untuk *database*/storage/API. Prinsip dasarnya tetap sama: **kode dikelola di Git, konfigurasi rahasia disimpan di *environment variables*, dan aplikasi disajikan lewat jaringan *edge/HTTPS* publik**.

---

## Tugas & Evaluasi Mandiri

1. **Skenario Deployment Mandiri:**
* Buat halaman web pada repositori GitHub kamu (boleh HTML/CSS/JS statis maupun *framework* web) yang menampilkan:
* Identitas lengkap mahasiswa (**Nama**, **NIM**, **Kelas**).
* Ringkasan singkat alur *deployment* yang digunakan (**GitHub -> Cloudflare Pages -> Cloudflare R2**).
* Minimal **1 berkas/aset** (gambar atau tautan berkas) yang bersumber dari *bucket* **Cloudflare R2** pada Pertemuan 13.


* Pastikan aplikasi sudah berstatus *live* di internet melalui URL **`[https://...pages.dev](https://...pages.dev)`** dan tampil tanpa *error*.
* Lakukan minimal **2 kali *commit*** perubahan pada repositori GitHub agar terlihat riwayat *deployment* otomatis.


2. **Laporan Praktikum:**
* Susun laporan singkat yang memuat:
1. **Tautan Live URL (`[https://...pages.dev](https://...pages.dev)`)** aplikasi yang sudah aktif dan dapat dibuka publik.
2. **Tautan Repositori GitHub** proyek tersebut.
3. ***Screenshot* dasbor Cloudflare Pages** yang menampilkan riwayat *deployment* (`Success` / `Active`) serta *screenshot* tampilan halaman web *live* di *browser* beserta aset dari R2.
4. Penjelasan singkat (4–6 kalimat) mengenai perbedaan *deployment* lokal/server tunggal (LEMP/Docker) dengan *cloud deployment* berbasis Git + Edge Hosting + Object Storage.


* Simpan berkas laporan dengan format: **`Week14_[NIM]_[NamaMahasiswa].pdf`**.



---

## Panduan Troubleshooting (Solusi Kendala)

| Masalah / Pesan Error | Kemungkinan Penyebab | Solusi Pengatasan |
| --- | --- | --- |
| **Halaman tampil `404 Not Found` setelah *deploy* di Cloudflare Pages** | Tidak ada berkas `index.html` di *root* repositori, atau *output directory* mengarah ke folder yang tidak ada. | Pastikan berkas `index.html` berada di direktori utama repositori GitHub, lalu jalankan ulang *deployment* (*Retry deployment*). |
| **Gambar dari Cloudflare R2 tidak tampil (`broken image`)** | URL gambar salah salin, atau *R2.dev subdomain* pada *bucket* R2 belum diaktifkan. | Periksa akses publik *bucket* di menu **R2 Object Storage -> Settings -> Public access** dan pastikan URL gambar dapat dibuka langsung di tab baru. |
| **Repositori GitHub tidak muncul saat menghubungkan ke Cloudflare Pages** | Izin aplikasi GitHub Cloudflare belum mencakup repositori baru tersebut. | Klik opsi pengaturan izin akses repositori GitHub (*Configure GitHub access*) dan pilih repositori terkait atau seluruh repositori. |
| **Perubahan di GitHub tidak otomatis memicu *deploy* baru** | *Commit* dilakukan pada *branch* lain yang bukan *production branch* (misalnya `dev` padahal *production branch* diset ke `main`). | Pastikan melakukan *commit* ke *branch* yang sama dengan *production branch* pada pengaturan proyek Cloudflare Pages. |

---
