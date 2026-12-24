# Linux Security — Part 4: SUID Enumeration

## 1. Overview

SUID Enumeration adalah proses mengidentifikasi executable yang memiliki permission **SUID (Set User ID)** pada sistem Linux.

Dalam konteks Red Team, enumeration dilakukan ketika kita sudah mendapatkan akses awal sebagai user biasa dan ingin memahami apakah terdapat konfigurasi atau executable yang berpotensi membuka jalan menuju privilege escalation.

**Penting:** Tidak semua executable dengan SUID merupakan vulnerability. Kita perlu memeriksa fungsi, ownership, permission, konfigurasi, dan perilaku program.

## 2. Finding SUID Files

Perintah yang digunakan:

```bash
find / -type f -perm -4000 -printf '%M %u %g %p\n' 2>/dev/null
```

Penjelasan:

| Parameter | Fungsi |
|---|---|
| `find /` | Mencari dari root directory |
| `-type f` | Hanya mencari regular file |
| `-perm -4000` | Mencari file dengan SUID aktif |
| `%M` | Menampilkan permission simbolik |
| `%u` | Menampilkan nama owner |
| `%g` | Menampilkan nama group |
| `%p` | Menampilkan full path |
| `\n` | Membuat baris baru |
| `2>/dev/null` | Menyembunyikan pesan error |

Contoh hasil:

```text
-rwsr-xr-x root root /usr/bin/passwd
-rwsr-xr-x root root /usr/bin/sudo
-rwsr-xr-x root root /usr/bin/su
```

### Memahami Permission SUID

Contoh:

```text
-rwsr-xr-x
```

Huruf `s` pada bagian permission owner menunjukkan bahwa SUID aktif.

Nilai numeriknya:

- `4` = SUID
- `2` = SGID
- `1` = Sticky Bit

Contoh:

```bash
chmod 4755 program
```

Angka `4` mengaktifkan SUID, sedangkan `755` merupakan permission biasa.

## 3. Identifying Interesting Binaries

Hasil enumeration tidak boleh langsung dianggap sebagai daftar vulnerability.

Contoh executable yang ditemukan pada sistem:

| Binary | Fungsi |
|---|---|
| `passwd` | Mengelola password user |
| `su` | Berpindah user |
| `sudo` | Menjalankan perintah dengan privilege tertentu |
| `mount` | Menghubungkan filesystem |
| `newgrp` | Mengubah group pada shell |
| `pkexec` | Menjalankan perintah melalui mekanisme PolicyKit |
| `pppd` | Mengelola koneksi Point-to-Point Protocol |

Executable standar seperti `passwd` memang dapat memiliki SUID karena membutuhkan privilege tertentu untuk menjalankan fungsinya.

Namun, executable custom yang tidak dikenal juga perlu diperiksa karena perilakunya belum diketahui.

**Prinsip investigasi:**

1. Identifikasi executable.
2. Periksa owner dan group.
3. Periksa permission.
4. Identifikasi fungsi program.
5. Periksa versi dan sumber paket.
6. Analisis perilaku dan konfigurasi.
7. Tentukan apakah ada kelemahan yang dapat divalidasi.

## 4. Binary Investigation

Beberapa perintah untuk menginvestigasi executable:

### A. stat

```bash
stat /usr/bin/passwd
```

Digunakan untuk melihat metadata file, seperti:

- Size: ukuran file.
- Access: waktu terakhir file diakses.
- Modify: waktu terakhir isi file berubah.
- Change: waktu terakhir metadata inode berubah.
- Uid: user pemilik.
- Gid: group pemilik.

### B. file

```bash
file /usr/bin/passwd
```

Digunakan untuk mengidentifikasi jenis file.

Contoh hasil:

```text
setuid ELF 64-bit LSB pie executable
```

Artinya executable tersebut merupakan program ELF 64-bit dengan SUID aktif.

Istilah penting:

- ELF: format executable Linux.
- 64-bit: arsitektur program.
- PIE: Position Independent Executable.
- Dynamically linked: menggunakan shared library.
- Stripped: informasi simbol tertentu telah dihapus.

Stripped bukan berarti program tersebut vulnerable.

### C. dpkg -S

```bash
dpkg -S /usr/bin/passwd
```

Digunakan untuk mengetahui paket yang memiliki file tersebut.

### D. dpkg -l

```bash
dpkg -l passwd
```

Digunakan untuk melihat informasi paket dan versinya.

Informasi versi dapat digunakan untuk memeriksa apakah suatu program terdampak vulnerability tertentu.

## 5. Understanding External Programs

Dalam investigasi executable, kita juga perlu memahami bagaimana sebuah program dapat menjalankan executable lain.

Contoh kode C:

```c
#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>

int main() {
    printf("=== BACKUP PROGRAM ===\n");
    printf("Parent RUID : %d\n", getuid());
    printf("Parent EUID : %d\n", geteuid());

    pid_t pid = fork();

    if (pid == 0) {
        printf("=== CHILD PROCESS ===\n");
        execl("/usr/bin/id", "id", "-u", NULL);
        perror("execl");
    } else {
        wait(NULL);
    }

    return 0;
}
```

### A. fork()

```c
pid_t pid = fork();
```

`fork()` membuat proses baru yang disebut child process.

Child mewarisi sejumlah atribut proses parent, termasuk credential seperti UID dan GID.

### B. exec()

Keluarga fungsi `exec()` digunakan untuk mengganti program yang sedang dijalankan oleh suatu proses dengan program lain.

`exec()` tidak membuat proses baru.

Jika berhasil, program lama digantikan oleh program baru.

### C. wait()

```c
wait(NULL);
```

Digunakan agar parent menunggu child process selesai.

## 6. execl() vs execlp()

Keduanya merupakan bagian dari keluarga fungsi `exec()`.

### execl()

```c
execl("/usr/bin/id", "id", "-u", NULL);
```

Karakteristik:

- Menggunakan path yang diberikan secara langsung.
- Tidak melakukan pencarian executable melalui PATH.
- Cocok ketika lokasi executable sudah ditentukan.

### execlp()

```c
execlp("id", "id", "-u", NULL);
```

Karakteristik:

- Menggunakan variabel lingkungan `PATH` untuk mencari executable.
- Jika nama file tidak mengandung `/`, direktori dalam PATH diperiksa berdasarkan urutannya.
- Jika nama file mengandung `/`, pencarian PATH tidak dilakukan.

### Perbandingan

| Aspek | execl() | execlp() |
|---|---|---|
| Menggunakan PATH | Tidak | Ya, jika nama file tanpa `/` |
| Lokasi executable | Ditentukan langsung | Dicari melalui PATH |
| Risiko PATH hijacking | Lebih rendah | Dapat lebih tinggi |

## 7. PATH Hijacking

PATH merupakan variabel lingkungan yang berisi daftar direktori tempat sistem mencari executable.

Contoh:

```bash
echo "$PATH"
```

Hasil:

```text
/home/awal/bin:/usr/local/bin:/usr/bin:/bin
```

Ketika program menggunakan `execlp()` dengan nama executable tanpa path lengkap, pencarian dilakukan melalui direktori PATH.

Dalam kondisi tertentu, jika penyerang dapat mengendalikan direktori yang diperiksa lebih dahulu, program berpotensi menjalankan executable yang tidak semestinya.

Kondisi tersebut dikenal sebagai **PATH Hijacking**.

Karena itu, penggunaan path absolut seperti:

```c
execl("/usr/bin/id", "id", "-u", NULL);
```

umumnya lebih aman terhadap manipulasi PATH dibandingkan:

```c
execlp("id", "id", "-u", NULL);
```

Namun, path absolut bukan jaminan keamanan mutlak. Ownership, permission, direktori induk, dan perilaku executable yang dipanggil tetap harus diperiksa.

## 8. Practical Lab: Custom SUID Executable

### Membuat program

File: `backup.c`

```c
#include <stdio.h>
#include <unistd.h>

int main() {
    printf("=== CUSTOM BACKUP PROGRAM ===\n");
    printf("Real UID      : %d\n", getuid());
    printf("Effective UID : %d\n", geteuid());

    return 0;
}
```

Compile:

```bash
gcc backup.c -o backup
```

Mengatur owner dan permission:

```bash
sudo chown developer1:developer backup
sudo chmod 4755 backup
```

Menjalankan program:

```bash
./backup
```

Hasil:

```text
=== CUSTOM BACKUP PROGRAM ===
Real UID      : 1000
Effective UID : 1002
```

### Analisis

- RUID `1000` menunjukkan user yang menjalankan program adalah `awal`.
- EUID `1002` menunjukkan program berjalan dengan effective UID milik `developer1`.
- SUID hanya memengaruhi credential proses executable tersebut.
- SUID tidak mengubah identitas user secara permanen.

### Praktik fork dan execl

Program kemudian dikembangkan untuk menjalankan perintah eksternal:

```c
pid_t pid = fork();

if (pid == 0) {
    execl("/usr/bin/id", "id", "-u", NULL);
    perror("execl");
} else {
    wait(NULL);
}
```

Hasil:

```text
=== BACKUP PROGRAM ===
Parent RUID : 1000
Parent EUID : 1002
=== CHILD PROCESS ===
1002
```

Analisis:

1. Parent berjalan dengan RUID `1000` dan EUID `1002`.
2. `fork()` membuat child process.
3. Child mewarisi credential dari parent.
4. `execl()` mengganti program child dengan `/usr/bin/id`.
5. Perintah `id -u` menampilkan effective UID, yaitu `1002`.

Hal ini menunjukkan bahwa executable yang dipanggil dapat berjalan dengan credential yang diwarisi oleh child process, selama tidak ada mekanisme yang mengubah atau menurunkan credential tersebut.

## 9. Red Team Takeaways

Hal-hal penting yang dipelajari:

- SUID Enumeration merupakan bagian dari Linux Privilege Escalation Enumeration.
- Tidak semua SUID executable merupakan vulnerability.
- Custom executable perlu diperiksa karena perilakunya belum diketahui.
- `stat` dan `file` membantu mengidentifikasi karakteristik binary.
- `fork()` membuat child process.
- `exec()` mengganti program yang sedang berjalan.
- `execl()` menggunakan path secara langsung.
- `execlp()` dapat melakukan pencarian melalui PATH.
- Pemanggilan executable yang tidak aman dapat membuka peluang PATH Hijacking.

## 10. Learning Status

| Materi | Status |
|---|---|
| SUID Enumeration menggunakan find | Completed |
| Membaca permission dan ownership | Completed |
| Investigasi binary menggunakan stat | Completed |
| Identifikasi binary menggunakan file | Completed |
| Identifikasi paket menggunakan dpkg | Completed |
| Memahami fork() | Completed |
| Memahami exec() | Completed |
| Perbedaan execl() dan execlp() | Completed |
| Konsep PATH Hijacking | Completed |
| Analisis custom SUID executable | Completed |

---

**Next Learning Target:** Memahami lebih dalam bagaimana executable SUID dapat menjadi jalur privilege escalation melalui implementasi program yang tidak aman.