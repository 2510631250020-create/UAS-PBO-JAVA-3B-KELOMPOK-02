# UAS-PBO-JAVA-3B-KELOMPOK-02
# KosKu — Sistem Reservasi & Pengelolaan Manajemen Kos-Kosan

Repositori proyek Ujian Akhir Semester (UAS) Mata Kuliah **Pemrograman Berorientasi Objek (SYS61516)** — Kelas 3B, Program Studi S1 Sistem Informasi, Fakultas Ilmu Komputer, Universitas Singaperbangsa Karawang (Semester Gasal 2026/2027).

## Identitas Kelompok (Kelompok 02)
- **Sheva Ardian Zein** — `2510631250047`
- **Shafira Ramadhani** — `2510631250020`
- **Dosen Pengampu:** Taufik Ridwan

## Deskripsi Singkat Aplikasi
**KosKu** adalah aplikasi desktop berbasis **Java Swing** dan **JDBC MySQL** (`db_kosku`) untuk mengelola operasional kos-kosan secara terintegrasi, meliputi:
- **Penerapan 4 Pilar PBO:** `Abstraction` pada kelas abstrak `Kamar`, `Inheritance` pada `KamarNonAC`, `KamarAC`, `KamarEnsuite`, `LoginGUI`, dan `KosGUI`, `Polymorphism` melalui *method overriding* dan koleksi `LinkedHashMap<String, Kamar>`, serta `Encapsulation` lewat atribut `protected` dan method pengubah *state*.
- **Manajemen Unit & Reservasi:** Pendataan unit kamar, reservasi penghuni baru (paket bulanan maupun harian), pembayaran awal, pelunasan/cicilan tunggakan, perpanjangan masa sewa, dan *check-out* penghuni.
- **Dashboard, Kwitansi & Laporan Keuangan:** Pemantauan statistik kamar & tunggakan, pencarian/filter data, cetak bukti kwitansi transaksi, rekap pemasukan & piutang, serta ekspor laporan keuangan ke format `.xls`.

## Kebutuhan Sistem
- **Java Development Kit (JDK):** JDK 17 atau JDK 21
- **Database Management System:** MySQL / MariaDB (misalnya melalui XAMPP)
- **Library Pendukung:** MySQL Connector/J (`.jar`)

## Struktur Repositori
- `README.md` — Halaman utama dokumentasi proyek
- `/src` — Kode sumber Java (`manajemenkos.main`, `manajemenkos.model`, `manajemenkos.view`, dan `KoneksiDB.java`)
- `/database` — Skrip basis data (`.sql`) berisi struktur tabel dan data awal (`db_kosku`)
- `/docs` — Laporan akhir UAS (`.pdf`) dan gambar resolusi tinggi Class Diagram
- `/release` — Berkas aplikasi siap jalan (`Runnable .jar`) beserta *library* pendukungnya

## Langkah-Langkah Menjalankan Program
1. Aktifkan layanan **MySQL** (dan Apache jika menggunakan phpMyAdmin/XAMPP).
2. Buat basis data `db_kosku` lalu impor berkas skrip `.sql` dari folder `/database`.
3. Periksa pengaturan koneksi basis data pada `KoneksiDB.java` (`jdbc:mysql://localhost:3306/db_kosku`, *user* `root`, *password* kosong) agar sesuai dengan konfigurasi MySQL lokal.
4. Jalankan aplikasi melalui IDE/kompilator Java atau lewat terminal menggunakan perintah:
   ```bash
   java -jar KosKu.jar
