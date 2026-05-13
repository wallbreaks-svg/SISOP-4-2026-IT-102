# SISOP-4-2026-IT-102

Laporan Resmi Praktikum Sistem Operasi Modul 4 2026

Achmad Rifqy Aqila
5027251102

---

## Soal 1 - Save Asisten Kenz

### Deskripsi

Sebastian, fans nomor satu Asisten Kenz, panik karena Asisten Kenz tiba-tiba menghilang. Di Gudang Janitor TW 2, Sebastian menemukan flashdisk berisi tujuh catatan log ekspedisi Mas Amba ke Petilasan Puncak Gunung Kawi. Setiap catatan memiliki satu baris dengan prefix `KOORD:` yang merupakan fragmen koordinat lokasi ritual. Sebastian perlu menggabungkan ketujuh fragmen tersebut untuk menemukan lokasi Asisten Kenz sebelum tengah malam — tanpa mengubah isi flashdisk satu byte pun.

### Cara Kerja Program

Program `kenz_rescue.c` mengimplementasikan FUSE (Filesystem in Userspace) dengan dua argumen: `<source_directory>` dan `<mount_directory>`.

**Fitur yang diimplementasikan:**
- `getattr` — membaca metadata/atribut file
- `readdir` — menampilkan daftar isi direktori
- `open` — membuka file
- `read` — membaca isi file

**Passthrough:** Ketujuh file `1.txt` sampai `7.txt` di `amba_files/` ditampilkan di `mnt/` dengan isi yang identik byte-per-byte. File sumber tidak pernah dimodifikasi.

**File Virtual `tujuan.txt`:** File ini hanya muncul di `mnt/` tetapi tidak ada secara fisik di `amba_files/`. Isinya dibangkitkan secara *on-the-fly* saat dibaca, dengan cara menggabungkan fragmen `KOORD:` dari `1.txt` sampai `7.txt` secara berurutan.

Format output `tujuan.txt`:
```
Tujuan Mas Amba: <gabungan_fragmen>
```

### Struktur Direktori

```
soal_1/
├── kenz_rescue.c
├── amba_files/
│   ├── 1.txt
│   ├── 2.txt
│   ├── 3.txt
│   ├── 4.txt
│   ├── 5.txt
│   ├── 6.txt
│   └── 7.txt
└── mnt/
```

### Cara Menjalankan

**1. Install dependensi:**
```bash
sudo apt install libfuse-dev fuse build-essential pkgconf
```

**2. Compile:**
```bash
gcc -Wall -D_FILE_OFFSET_BITS=64 -o kenz_rescue kenz_rescue.c `pkg-config fuse --cflags --libs`
```

**3. Jalankan FUSE:**
```bash
./kenz_rescue amba_files mnt
```

**4. Test (terminal baru):**
```bash
# Tampilkan 8 file (7 passthrough + 1 virtual)
ls mnt/

# Baca file passthrough
cat mnt/1.txt

# Lihat koordinat ritual
cat mnt/tujuan.txt
```

**5. Unmount:**
```bash
fusermount -u mnt
```

### Hasil

```
$ ls mnt/
1.txt  2.txt  3.txt  4.txt  5.txt  6.txt  7.txt  tujuan.txt

$ cat mnt/tujuan.txt
Tujuan Mas Amba: -7.957 382728 443728,  112.469 8688227961,  23: 59 WIB
```

---

## Soal 2 - Poke MOO

### Deskripsi

MOO adalah mahasiswa IT yang sedang mengerjakan final project berupa mini database service. Ia ingin merancang aplikasinya agar tetap aman ketika ada yang mengintip datanya. Solusinya adalah mengimplementasikan FUSE dengan enkripsi XOR sehingga data yang tersimpan di disk selalu terenkripsi, namun dapat diakses secara transparan melalui mount point.

### Cara Kerja Program

**`fuse.c`** mengimplementasikan FUSE yang menghubungkan dua direktori:
- `encrypted_storage/` — direktori asli tempat file tersimpan dalam format terenkripsi (`.enc`)
- `fuse_mount/` — mount point yang berfungsi sebagai translator, menampilkan file dalam kondisi terdekripsi

**Algoritma Enkripsi:** XOR dengan key `0x76`

**Operasi yang diimplementasikan:**
`getattr`, `readdir`, `mkdir`, `rmdir`, `create`, `open`, `read`, `write`, `truncate`, `unlink`, `access`, `utimens`

**Alur kerja:**
- File yang **dibuat/ditulis** di `fuse_mount/` → otomatis terenkripsi dan disimpan di `encrypted_storage/` dengan ekstensi `.enc`
- File yang **dibaca** dari `fuse_mount/` → otomatis terdekripsi dari file `.enc` di `encrypted_storage/`

**`client.c`** adalah TCP client yang terhubung ke server database di port 9000. Client dapat mengirim perintah dan menerima respons dari server.

**`Dockerfile`** menggunakan base image `ubuntu:latest`, workdir `/app`, dan expose port 9000.

### Struktur Direktori

```
soal_2/
├── Dockerfile
├── client.c
├── encrypted_storage/
│   └── tests/
│       └── notes.csv.enc
├── fuse.c
├── fuse_mount/
└── server
```

### Cara Menjalankan

**1. Install dependensi:**
```bash
sudo apt install libfuse-dev fuse build-essential pkgconf
```

**2. Aktifkan `user_allow_other`:**
```bash
sudo nano /etc/fuse.conf
# Uncomment baris: user_allow_other
```

**3. Compile fuse.c dan client.c:**
```bash
gcc -Wall -D_FILE_OFFSET_BITS=64 -o fuse fuse.c `pkg-config fuse --cflags --libs`
gcc -Wall -o client client.c
```

**4. Build Docker image:**
```bash
docker build -t soal-2-modul-4-sisop .
```

**5. Jalankan Docker container:**
```bash
docker run -d --name db_app \
  --privileged \
  -p 9000:9000 \
  -v /path/to/soal_2/fuse_mount:/app/db \
  soal-2-modul-4-sisop
```

**6. Mount FUSE (terminal baru):**
```bash
./fuse encrypted_storage fuse_mount -o allow_other,nonempty
```

**7. Test enkripsi:**
```bash
# File .enc di encrypted_storage terbaca sebagai plaintext di fuse_mount
ls fuse_mount/tests/       # muncul: notes.csv
cat fuse_mount/tests/notes.csv
```

**8. Jalankan client:**
```bash
./client
```

**9. Perintah yang tersedia di server:**
```
HELP
CREATE DATABASE <db>
CREATE TABLE <db> <table> <col1> <col2> ...
INSERT <db> <table> <value1> <value2> ...
SELECT <db> <table>
DELETE <db> <table> <key>
UPDATE <db> <table> <old> <new>
LIST DATABASE
LIST TABLE <db>
DROP DATABASE <db>
```

### Hasil

```
$ cat fuse_mount/tests/notes.csv
author,notes
admin,TEST_SUCCESS

$ ./client
Terhubung ke server 127.0.0.1:9000
Ketik perintah (ketik 'exit' untuk keluar):
> HELP
AVAILABLE COMMANDS:
HELP
CREATE DATABASE <db>
...
```

---

## Penjelasan Kode

### Soal 1 - kenz_rescue.c

#### 1. Definisi Konstanta dan Variabel Global

```c
static char dir_sumber[PATH_MAX];
#define NAMA_VIRTUAL "tujuan.txt"
#define JUMLAH_FILE  7
```

`dir_sumber` menyimpan path absolut ke folder `amba_files`. `NAMA_VIRTUAL` adalah nama file virtual yang hanya muncul di mount point. `JUMLAH_FILE` adalah jumlah file log yang ada (1.txt sampai 7.txt).

#### 2. Fungsi `rangkai_path`

```c
static void rangkai_path(char *hasil, size_t ukuran, const char *rel)
{
    snprintf(hasil, ukuran, "%s%s", dir_sumber, rel);
}
```

Fungsi bantu untuk menggabungkan path direktori sumber dengan path relatif dari FUSE, menghasilkan path lengkap ke file di `amba_files`.

#### 3. Fungsi `buat_isi_tujuan`

```c
static char *buat_isi_tujuan(size_t *panjang)
```

Fungsi ini membaca setiap file `1.txt` sampai `7.txt`, mencari baris yang diawali `KOORD:`, mengambil fragmen koordinatnya, lalu menggabungkan semua fragmen menjadi satu string. Hasilnya diformat menjadi `Tujuan Mas Amba: <gabungan>` dan dikembalikan sebagai string dinamis. Fungsi ini dipanggil setiap kali `tujuan.txt` diakses sehingga kontennya selalu dibuat ulang (on-the-fly).

#### 4. Callback `cb_getattr`

```c
static int cb_getattr(const char *path, struct stat *info)
```

Dipanggil saat sistem membutuhkan informasi metadata (ukuran, permission, tipe) sebuah file atau direktori. Ada tiga kasus:
- Path `/` → kembalikan info direktori
- Path `/tujuan.txt` → hitung ukuran dari konten yang di-generate, kembalikan sebagai file read-only
- Path lain → teruskan `lstat` ke `amba_files`

#### 5. Callback `cb_readdir`

```c
static int cb_readdir(const char *path, void *buf, fuse_fill_dir_t isi_buf, ...)
```

Dipanggil saat `ls` dijalankan pada mount point. Menambahkan `.` dan `..`, lalu menambahkan `tujuan.txt` (file virtual), lalu membaca isi `amba_files` dan menambahkan semua file yang ada.

#### 6. Callback `cb_open`

```c
static int cb_open(const char *path, struct fuse_file_info *fi)
```

Dipanggil saat file dibuka. Untuk `tujuan.txt`, hanya mengizinkan mode read-only. Untuk file lain, membuka file asli di `amba_files` dan menyimpan file descriptor-nya di `fi->fh`.

#### 7. Callback `cb_read`

```c
static int cb_read(const char *path, char *buf, size_t ukuran, off_t offset, ...)
```

Dipanggil saat isi file dibaca. Untuk `tujuan.txt`, memanggil `buat_isi_tujuan` lalu menyalin bagian yang diminta ke buffer. Untuk file lain, menggunakan `pread` langsung ke file descriptor sumber.

#### 8. Fungsi `main`

```c
int main(int argc, char *argv[])
```

Menyimpan path `amba_files` ke `dir_sumber`, lalu memanggil `fuse_main` dengan mount directory sebagai argumen. `fuse_main` akan menjalankan event loop FUSE dan memanggil callback yang sesuai untuk setiap operasi filesystem.

---

### Soal 2 - fuse.c

#### 1. Definisi Konstanta dan Variabel Global

```c
static char gudang[PATH_MAX];
#define KUNCI_XOR    0x76
#define EKSTENSI_ENC ".enc"
#define PANJANG_ENC  4
```

`gudang` menyimpan path absolut ke `encrypted_storage`. `KUNCI_XOR` adalah kunci enkripsi XOR. `EKSTENSI_ENC` adalah ekstensi yang ditambahkan ke nama file terenkripsi di disk.

#### 2. Fungsi `ada_ekstensi_enc`

```c
static int ada_ekstensi_enc(const char *nama)
```

Mengecek apakah nama file sudah berakhiran `.enc`. Digunakan untuk menentukan apakah perlu menambahkan ekstensi atau tidak.

#### 3. Fungsi `path_ke_gudang`

```c
static void path_ke_gudang(char *hasil, size_t ukuran, const char *fuse_p)
```

Mengkonversi path di `fuse_mount` menjadi path di `encrypted_storage`. Jika path adalah direktori, tidak ditambahkan `.enc`. Jika file, ditambahkan `.enc` di akhir nama file.

#### 4. Fungsi `hapus_ekstensi`

```c
static void hapus_ekstensi(char *tujuan, size_t ukuran, const char *nama_enc)
```

Kebalikan dari `path_ke_gudang` — menghapus ekstensi `.enc` dari nama file sehingga pengguna melihat nama file tanpa `.enc` di `fuse_mount`.

#### 5. Fungsi `terapkan_xor`

```c
static void terapkan_xor(char *buf, size_t pjg)
```

Menerapkan XOR dengan key `0x76` ke setiap byte buffer. Karena XOR bersifat simetris, fungsi yang sama digunakan untuk enkripsi maupun dekripsi.

#### 6. Callback `moo_read`

```c
static int moo_read(const char *path, char *buf, size_t ukuran, off_t offset, ...)
```

Membaca data dari file `.enc` di `encrypted_storage` menggunakan `pread`, lalu menerapkan XOR untuk mendekripsi hasilnya sebelum dikembalikan ke pengguna. Pengguna melihat data plaintext.

#### 7. Callback `moo_write`

```c
static int moo_write(const char *path, const char *buf, size_t ukuran, off_t offset, ...)
```

Menerima data plaintext dari pengguna, membuat salinannya, menerapkan XOR untuk mengenkripsi, lalu menyimpan ke file `.enc` di `encrypted_storage` menggunakan `pwrite`. Data di disk selalu terenkripsi.

#### 8. Callback `moo_readdir`

```c
static int moo_readdir(const char *path, void *buf, fuse_fill_dir_t tambah, ...)
```

Membaca isi direktori dari `encrypted_storage`, lalu untuk setiap entry menghapus ekstensi `.enc` sebelum ditampilkan. Pengguna melihat `notes.csv` bukan `notes.csv.enc`.

---

### Soal 2 - client.c

```c
int soket = socket(AF_INET, SOCK_STREAM, 0);
```

Membuat socket TCP (SOCK_STREAM = koneksi reliable, berurutan).

```c
connect(soket, (struct sockaddr *)&info_server, sizeof(info_server));
```

Menghubungkan socket ke server di `127.0.0.1:9000`.

Program kemudian masuk ke loop: baca input dari pengguna → kirim ke server via `send` → terima balasan via `recv` → tampilkan ke layar. Loop berhenti jika pengguna mengetik `exit` atau koneksi terputus.