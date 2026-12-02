# ASAS_PERPUSTAKAAN_RIFQIPUTRACHANDRA-XPPLG
# PustakaKita — Aplikasi Manajemen Perpustakaan Berbasis Java

Repositori ini berisi dokumentasi resmi dan kode sumber untuk **Aplikasi Manajemen Perpustakaan** berbasis konsol Java yang dirancang dengan standar arsitektur profesional dan antarmuka UI/UX modern (*Archival & Earthy Library Aesthetic*).

---

## 👤 Identitas Pembuat
* **Nama**: Rifqi Putra Chandra
* **Absen**: 30
* **Kelas**: X-PPLG (Pengembangan Perangkat Lunak dan Gim)
* **Sekolah**: SMKN 21 Jakarta Pusat

---

## 📖 Deskripsi Aplikasi
**PustakaKita** adalah aplikasi manajemen inventaris dan sirkulasi buku perpustakaan sekolah berbasis Java. Aplikasi ini mengelola array statis berkapasitas tetap (`buku[15]` dan `stok[15]`) dengan batas maksimal 15 judul koleksi. Sistem ini dirancang untuk memudahkan pustakawan dalam melacak ketersediaan buku secara *real-time*, melakukan peminjaman, pengembalian, serta penambahan koleksi baru dengan validasi keamanan array yang ketat.

---

## 🗂️ Use Case Diagram & Deskripsi
Use case diagram di bawah ini menggambarkan fungsionalitas aktor (Admin/Pustakawan) dalam berinteraksi dengan sistem perpustakaan.

```mermaid
graph TD
    A[Admin / Pustakawan] -->|1. Lihat Buku| B(Menampilkan Katalog & Stok Rak)
    A -->|2. Tambah Buku| C(Validasi Kapasitas total < 15 & Input Data)
    A -->|3. Pinjam Buku| D(Pilih Nomor, Kurangi Stok Berdasarkan Validasi)
    A -->|4. Kembalikan Buku| E(Pilih Nomor, Tambah Stok ke Rak)
    A -->|5. Keluar Sesi| F(Tutup Program & Rekapitulasi Sesi)
```

### Aktor & Interaksi:
1. **Admin / Pustakawan**: Pengguna utama yang memiliki hak akses penuh untuk menjalankan menu konsol Java.
2. **Sistem**: Menjalankan operasi array in-memory dan memberikan umpan balik validasi secara instan.

---

## 🔄 Flowchart Alur Program (Java Console Loop)
Alur kerja program menggunakan perulangan `do-while` dan percabangan `switch-case` untuk navigasi menu utama hingga pengguna memilih opsi keluar.

```mermaid
flowchart TD
    Start([Mulai Program]) --> Init[Inisialisasi Objek Perpustakaan & Array 15 Slot]
    Init --> Menu{Tampil Menu Utama}
    
    Menu -->|1. Lihat Buku| Op1[Jalankan method lihatBuku()] --> Jeda1[Jeda Enter] --> Menu
    Menu -->|2. Tambah Buku| Op2{Cek total < 15?}
    
    Op2 -->|Ya| InputAdd[Input Judul & Stok Baru] --> Inc[total++] --> Jeda2[Jeda Enter] --> Menu
    Op2 -->|Tidak| ErrFull[Cetak: Rak Penuh!] --> Jeda2
    
    Menu -->|3. Pinjam Buku| Op3[Pilih No Buku & Jumlah Pinjam] --> ChkStock{jml <= stok?}
    ChkStock -->|Ya| Borrow[stok = stok - jml] --> Jeda3[Jeda Enter] --> Menu
    ChkStock -->|Tidak| ErrStock[Cetak: Stok Kurang / Salah!] --> Jeda3
    
    Menu -->|4. Kembalikan Buku| Op4[Pilih No Buku & Jumlah Kembali] --> Return[stok = stok + jml] --> Jeda4[Jeda Enter] --> Menu
    
    Menu -->|5. Keluar| End([Program Selesai])
    
    Menu -->|Pilihan Lain| ErrMenu[Cetak: Salah Pilih Menu!] --> Jeda5[Jeda Enter] --> Menu
```

---

# 🎨 Rancangan UI / UX (Archival & Tactile Library)
Antarmuka visual dirancang dengan pendekatan *Editorial & Tactile Library* yang merefleksikan estetika arsip modern:
* **Palet Warna**: Menggunakan kombinasi warna hangat seperti *Warm Linen* (`#F7F6F2`), *Deep Forest Slate* (`#1E2923`), dan aksen *Terracotta Clay* (`#B85D3B`).
* **Tipografi**: Memadukan font serif elegan (`Newsreader`) untuk judul buku dengan font monospace (`JetBrains Mono`) untuk nomor indeks array dan indikator stok tabular.
* **Indikator Kapasitas Rak**: Menampilkan progress bar visual memori array [15] secara *real-time*.

---

# 🚀 Cara Menggunakan Setiap Fitur dalam Kodingan Java

Berikut adalah panduan penggunaan berdasarkan method yang tersedia di dalam file `Perpustakaan.java`:

# 1. Lihat Buku (`lihatBuku()`)
* **Fungsi**: Menampilkan seluruh daftar buku yang tersimpan di dalam array beserta jumlah stok fisiknya.
* **Cara Kerja di Kode**: Program melakukan perulangan `for` dari indeks `0` hingga `total - 1`, lalu mencetak nomor urut `(i + 1)`, judul buku, dan sisa stok.

# 2. Tambah Buku (`case 2`)
* **Fungsi**: Menambahkan judul buku baru ke dalam rak perpustakaan.
* **Cara Kerja di Kode**: 
  1. Sistem mengecek kondisi `if (app.total < 15)`.
  2. Jika terpenuhi, program meminta input string untuk judul baru (`buku[app.total]`) dan integer untuk stok (`stok[app.total]`).
  3. Variabel `app.total` bertambah `1`. Jika kapasitas sudah mencapai 15, sistem menolak input dengan pesan *"Rak penuh!"*.

# 3. Pinjam Buku (`pinjamBuku()`)
* **Fungsi**: Mengurangi jumlah stok buku saat dipinjam oleh peminjam.
* **Cara Kerja di Kode**:
  1. Menampilkan daftar buku terlebih dahulu via `lihatBuku()`.
  2. Pengguna memasukkan nomor buku (`no`) dan jumlah yang ingin dipinjam (`jml`).
  3. Sistem memvalidasi apakah nomor buku valid (`1 <= no <= total`) dan apakah jumlah pinjam tidak melebihi stok (`jml <= stok[no - 1]`).
  4. Jika valid, stok dikurangi: `stok[no - 1] = stok[no - 1] - jml`.

# 4. Kembalikan Buku (`kembaliBuku()`)
* **Fungsi**: Menambahkan kembali stok buku yang telah selesai dipinjam.
* **Cara Kerja di Kode**:
  1. Pengguna memilih nomor buku yang dikembalikan dan memasukkan jumlah pengembalian.
  2. Sistem memvalidasi nomor buku dan memastikan jumlah lebih dari 0.
  3. Stok dipulihkan: `stok[no - 1] = stok[no - 1] + jml`.

# 5. Keluar Sesi (`case 5`)
* **Fungsi**: Mengakhiri perulangan program Java.
* **Cara Kerja di Kode**: Mengubah nilai kondisi `pilih != 5` menjadi `false`, sehingga perulangan `do-while` berhenti dan mencetak *"Program selesai."*.

# Foto Mockup
* Menu Utama
<img width="1513" height="1078" alt="image" src="https://github.com/user-attachments/assets/f7d6842c-661d-4e06-b1a7-b0d8c937443f" />

* Daftar Buku
<img width="1074" height="760" alt="image" src="https://github.com/user-attachments/assets/516dbca4-e7d8-4983-bcb6-bdc63d0363c1" />

* Tambah Buku
<img width="1071" height="765" alt="image" src="https://github.com/user-attachments/assets/02aef060-7af1-4f9f-95b7-1e25437ed0b4" />

* Pinjam Buku
<img width="1069" height="767" alt="image" src="https://github.com/user-attachments/assets/5f593c4a-5ce3-4a33-8612-e611bc68069b" />

* Kembalikan Buku
<img width="1069" height="760" alt="image" src="https://github.com/user-attachments/assets/d7195992-bd6a-4406-80f5-64cf3508119c" />

* Keluar
<img width="1063" height="762" alt="image" src="https://github.com/user-attachments/assets/b267553b-4af3-436a-b205-95fa094c8657" />


# Flowchart
<img width="1408" height="768" alt="image" src="https://github.com/user-attachments/assets/74d84631-370e-4afb-aa39-7889e1d77259" />


# Use Case
<img width="1408" height="768" alt="image" src="https://github.com/user-attachments/assets/ab8b8f5a-a60c-445a-9890-6a24c3b964b3" />


# Output Program
* Menu Utama
<img width="1068" height="275" alt="image" src="https://github.com/user-attachments/assets/2e9c009a-81fd-43a4-a9eb-c09e6f01cc5a" />

* Daftar Buku
<img width="1079" height="433" alt="image" src="https://github.com/user-attachments/assets/d1f16db2-cc05-4a64-9235-6dbe0c7d090f" />

* Tambahkan Buku
<img width="1079" height="305" alt="image" src="https://github.com/user-attachments/assets/bf1a76e0-ae59-4d74-b007-3ff969f4e9c0" />

* Pinjam Buku
<img width="1041" height="325" alt="image" src="https://github.com/user-attachments/assets/b9b57e7c-fc34-468b-8ed7-3494594e39f8" />

* Kembalikan Buku
<img width="1075" height="319" alt="image" src="https://github.com/user-attachments/assets/621d1c82-33c5-4360-aa98-85b9096a2fb2" />

* Keluar
<img width="481" height="199" alt="image" src="https://github.com/user-attachments/assets/317e4768-3e8e-4855-8360-728d8631eb5d" />


---
*Dokumentasi ini disusun untuk memenuhi tugas Pemrograman Berorientasi Objek / PPLG SMKN 21 Jakarta Pusat.*
