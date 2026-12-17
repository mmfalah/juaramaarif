# Siap Juara | LP Maarif NU Jawa Tengah

Platform pembinaan olimpiade sains madrasah. **Tahap piloting: MI dan MTs.** Jenjang MA dan OMI Riset tampil sebagai "Segera hadir". Terdiri dari dua berkas:

| Berkas | Dipasang di | Isi |
| --- | --- | --- |
| `code.gs` | Google Apps Script | API (doGet/doPost JSON), database Spreadsheet, konten awal, generator data dummy |
| `index.html` | GitHub (GitHub Pages) | Beranda, pendaftaran, Ruang Guru, library lomba, dasbor siswa/pembina/tutor/admin |

Database: https://docs.google.com/spreadsheets/d/1kef90WHGn-7hXeFiCKnK6TzeJAt6nxaxy_5Ci5lBTm8

## Yang baru di versi 2

1. **Piloting MI dan MTs.** Bidang memakai penamaan OMI:
   - MI/SD/sederajat: Matematika Terintegrasi, IPAS Terintegrasi
   - MTs/SMP/sederajat: Matematika Terintegrasi, IPA Terintegrasi, IPS Terintegrasi
   - MA/SMA: Segera hadir (pendaftaran madrasah MA ditolak dengan pesan yang jelas)
2. **OMI Riset: Segera hadir.**
3. **Ruang Guru (akses terbuka, tanpa token).** Guru mana pun bisa mendaftar di menu *Daftar Ruang Guru*, lalu berlatih soal bergaya TKA SD/MI dan SMP/MTs (Matematika dan Bahasa Indonesia, PG dan PG kompleks). Setiap soal punya tiga bagian: **Pembahasan**, **Cara mengajarkan ke siswa**, dan **Kesalahan umum siswa**. Guru pembina, tutor, dan admin juga bisa membuka Ruang Guru.
4. **Library lomba.** Admin mengisi lomba (OMI, LP Ma'arif NU, Kemenag, Kemendikdasmen, lainnya) beserta URL resmi, batas pendaftaran, dan tanggal pelaksanaan. Tampil di halaman publik `#/lomba`, di beranda, dan di Ruang Guru.
5. **Data dummy bisa ditambah dan dihapus dari dasbor admin** (tab *Data dummy*). Data dummy dibuat di atas bank soal yang tersedia. Data asli tidak ikut terhapus.
6. Tambahan pendukung: admin bisa membuat akun **tutor/koordinator** (tab *Akun staf*), semua pengguna bisa **ganti kata sandi** (menu *Akun*), dan admin bisa mengelola **bank soal TKA** (tab *Bank soal TKA*).

## 1. Pasang backend (code.gs)

1. Buka https://script.google.com, buat proyek baru (misalnya "Siap Juara API"), hapus isi `Code.gs`, tempel seluruh isi `code.gs`.
2. Pilih fungsi `setupDatabase` lalu klik **Run**. Izinkan akses (Spreadsheet, Drive, Gmail). Fungsi ini membuat:
   - semua sheet dan header;
   - pengaturan awal;
   - 30 topik MI/MTs;
   - 36 soal olimpiade orisinal (setiap topik minimal satu soal);
   - 16 soal TKA untuk Ruang Guru;
   - akun admin pertama: `admin` / `admin123`. **Segera ganti kata sandinya** lewat menu *Akun* setelah masuk.
3. **Deploy → New deployment → Web app**
   - Execute as: **Me**
   - Who has access: **Anyone**
4. Salin URL yang berakhiran `/exec`.

Setiap kali `code.gs` diubah: **Deploy → Manage deployments → Edit (ikon pensil) → Version: New version → Deploy**. Dengan cara ini URL tidak berubah.

**Jika sebelumnya sudah memakai versi 1:** data lama memakai nama bidang lama dan tidak bertanda dummy. Jalankan `resetDatabase()` sekali. Fungsi ini mengosongkan semua sheet kecuali Settings, lalu menjalankan `setupDatabase()` lagi.

## 2. Pasang frontend (index.html)

1. Buka `index.html`, cari baris `const API_URL = 'PASTE_URL_WEB_APP_GAS_DI_SINI';` lalu ganti dengan URL `/exec` tadi.
2. Unggah `index.html` ke repositori GitHub, lalu aktifkan **Settings → Pages → Deploy from branch (main, root)**.

## 3. Data dummy

Admin membuka **Dasbor admin → Data dummy**:

- **Tambah data dummy** membuat:
  - 26 madrasah MI/MTs dengan pembayaran dan token (status campuran);
  - sekitar 250 siswa dan 23 guru pembina;
  - 5 tutor dan 1 koordinator;
  - 24 guru Ruang Guru;
  - sekitar 5.800 jawaban latihan selama 12 pekan;
  - sekitar 200 jawaban TKA, forum, Zoom klinik, dan 6 contoh lomba.

  Topik yang soalnya kurang dari 4 dilengkapi soal latihan pelengkap bertanda `[Soal dummy]`.
- **Hapus semua data dummy** menghapus setiap baris bertanda dummy (kolom `dummy` = 1), termasuk semua akun berawalan `demo.`. Admin harus mengetik `HAPUS` sebagai konfirmasi.
- Tombol tambah hanya aktif bila belum ada data dummy, dan tombol hapus hanya aktif bila ada. Koordinator hanya bisa melihat.
- Dari editor, `seedDummyData()` melakukan hal yang sama dengan tombol tambah.

| Peran | Username demo | Kata sandi |
| --- | --- | --- |
| Koordinator (lihat saja) | `demo.koordinator` | `demo123` |
| Tutor | `demo.tutor.mi.mat`, `demo.tutor.mi.ipas`, `demo.tutor.mts.mat`, `demo.tutor.mts.ipa`, `demo.tutor.mts.ips` | `demo123` |
| Guru pembina | `demo.pembina01` … `demo.pembina23` | `demo123` |
| Siswa | `demo.siswa001` … | `demo123` |
| Guru Ruang Guru | `demo.guru01` … `demo.guru24` | `demo123` |

Username berawalan `demo.` dicadangkan untuk akun contoh dan tidak bisa dipakai saat mendaftar.

## 4. Alur iuran dan token (madrasah)

1. Operator mendaftarkan madrasah MI atau MTs di **Daftarkan madrasah**, lalu mendapat nomor pendaftaran `MD-XXXXXX` dan tagihan.
2. Setelah transfer, operator membuka **Cek status** dan mengunggah bukti bayar. Bukti tersimpan di folder Drive "Siap Juara - Bukti Pembayaran".
3. Admin membuka **Dasbor admin → Pembayaran → Setujui**. Token `SJ-XXXX-XXXX` dirilis dan dikirim ke email madrasah.
4. Guru pembina membuka **Aktivasi token**, membuat akun, dan mendapat kode akses siswa (`MTS-XXXXXX` / `MI-XXXXXX`).
5. Siswa mendaftar dengan kode akses. Pendaftaran tertutup otomatis bila kuota penuh.

Guru Ruang Guru **tidak** melalui alur ini. Mereka mendaftar langsung dan gratis.

## 5. Mengelola konten

| Konten | Tempat | Siapa |
| --- | --- | --- |
| Library lomba (nama, penyelenggara, kategori, jenjang, tanggal, **URL**) | Dasbor admin → Library lomba | Admin |
| Soal TKA (stimulus, pertanyaan, pilihan, kunci, pembahasan, cara mengajar, kesalahan umum) | Dasbor admin → Bank soal TKA | Admin |
| Video dan ringkasan topik, Zoom klinik, jawaban forum | Dasbor tutor | Tutor bidang |
| Akun tutor dan koordinator | Dasbor admin → Akun staf | Admin |
| Iuran, rekening, PC, jadwal di beranda | Sheet Settings | Admin (di Spreadsheet) |

Soal TKA bawaan adalah soal latihan **orisinal bergaya TKA**, bukan soal resmi Pusmendik. Contoh lomba dari data dummy memakai tautan `example.org`. Ganti dengan tautan resmi, atau hapus bersama data dummy.

## 6. Pengaturan (sheet Settings)

| key | Fungsi |
| --- | --- |
| `biaya_per_siswa` | Iuran per siswa. Nilai 25000 hanya **contoh**; isi sesuai keputusan PW. |
| `rekening` | Teks rekening penampung yang tampil di tagihan. Masih **contoh**; ganti. |
| `tahun_pembinaan`, `berlaku_sampai` | Tahun pembinaan dan masa berlaku default token. |
| `daftar_pc` | Daftar PC untuk formulir pendaftaran (pisahkan dengan koma). |
| `jadwal_lomba` | JSON hitung mundur di beranda. Tanggal 2027 masih perkiraan. |

## 7. Catatan keamanan dan batasan

- **Matikan berbagi tautan Spreadsheet** ("Anyone with the link"), karena sheet Users berisi hash kata sandi. Web app tetap berjalan karena dieksekusi sebagai akun Anda.
- Ganti kata sandi `admin123` segera setelah `setupDatabase`.
- Hapus data dummy sebelum program dibuka untuk umum.
- Pendaftaran Ruang Guru terbuka untuk siapa saja. Bila muncul akun yang tidak semestinya, admin dapat menonaktifkannya. Saat ini tombolnya baru tersedia untuk akun staf; untuk akun guru, ubah kolom `status` di sheet Users menjadi `Nonaktif`.
- Satu spreadsheet dibatasi 10 juta sel, dan satu eksekusi Apps Script dibatasi 6 menit. Versi GAS ini adalah prototipe untuk gambaran program; skala besar memerlukan migrasi (lihat slide paparan).
- Email token memakai kuota MailApp akun Google (sekitar 100 email per hari untuk akun gratis).
- Sesi login berlaku 6 jam (CacheService).
