# Linux Security — Part 3: SUID and SGID

## 1. Overview

SUID (Set User ID) dan SGID (Set Group ID) merupakan special permission pada Linux yang dapat memengaruhi identitas efektif sebuah proses ketika executable dijalankan.

Keduanya penting untuk dipahami dalam Linux Security, khususnya ketika melakukan enumeration dan menganalisis potensi privilege escalation.

## 2. Executable

Executable adalah file yang dapat dijalankan sebagai program.

Contoh:

- `/usr/bin/passwd`
- `/usr/bin/date`
- `/usr/bin/ls`
- `/usr/bin/whoami`

Untuk memeriksa executable:

```bash
which passwd
ls -l /usr/bin/passwd
```

## 3. SUID (Set User ID)

SUID merupakan special permission yang menyebabkan proses executable berjalan dengan Effective UID (EUID) dari pemilik file, bukan selalu UID pengguna yang menjalankannya.

Contoh:

```text
-rwsr-xr-x 1 root root ... /usr/bin/passwd
```

Huruf `s` pada posisi owner execute menunjukkan bahwa SUID aktif.

### Cara kerja SUID

Ketika user biasa menjalankan executable milik root yang memiliki SUID:

- Real UID (RUID) tetap mengikuti pengguna yang menjalankan program.
- Effective UID (EUID) mengikuti pemilik executable.

Contoh:

| Identitas | Nilai |
|---|---:|
| RUID | 1000 (awal) |
| EUID | 0 (root) |

### Contoh penggunaan: passwd

File `/usr/bin/passwd` umumnya memiliki SUID root.

Hal ini memungkinkan pengguna biasa menjalankan mekanisme perubahan password yang membutuhkan akses ke data password sistem, tanpa harus mendapatkan akses root penuh.

SUID bukan otomatis vulnerability. Keamanan bergantung pada bagaimana program tersebut dirancang dan dijalankan.

## 4. RUID dan EUID

Setiap proses memiliki identitas user.

- **RUID (Real UID):** identitas user yang menjalankan proses.
- **EUID (Effective UID):** identitas yang digunakan dalam pemeriksaan permission oleh proses.

Contoh:

| Kondisi | RUID | EUID |
|---|---:|---:|
| Program normal dijalankan oleh awal | 1000 | 1000 |
| SUID executable milik root dijalankan awal | 1000 | 0 |
| SUID executable milik developer1 dijalankan awal | 1000 | 1002 |

SUID hanya memengaruhi proses executable tersebut. Identitas akun dan terminal pengguna tidak berubah secara keseluruhan.

## 5. Praktik SUID Menggunakan C

Membuat program untuk menampilkan identitas proses:

```c
#include <stdio.h>
#include <unistd.h>

int main() {
    printf("Real UID      : %d\n", getuid());
    printf("Effective UID : %d\n", geteuid());

    return 0;
}
```

Compile:

```bash
gcc cek-identitas.c -o cek-identitas
```

Mengaktifkan SUID:

```bash
sudo chown developer1:developer1 cek-identitas
sudo chmod 4755 cek-identitas
```

Memeriksa permission:

```bash
ls -l cek-identitas
```

Contoh hasil:

```text
-rwsr-xr-x 1 developer1 developer1 ... cek-identitas
```

Ketika dijalankan oleh `awal`:

```text
Real UID      : 1000
Effective UID : 1002
```

Hal ini membuktikan bahwa RUID tetap milik pengguna yang menjalankan program, sedangkan EUID mengikuti pemilik executable.

**Catatan:** Compile ulang menghasilkan binary baru. Special permission seperti SUID tidak otomatis dipertahankan.

## 6. SGID (Set Group ID)

SGID merupakan special permission yang memengaruhi identitas grup efektif atau pewarisan grup, bergantung pada jenis file.

### SGID pada executable

Ketika executable dengan SGID dijalankan, Effective GID (EGID) proses mengikuti grup pemilik executable.

Contoh:

```text
-rwxr-sr-x 1 awal developer1 ... cek-identitas
```

Jika `awal` menjalankan program tersebut:

| Identitas | Nilai |
|---|---:|
| Real UID | 1000 |
| Effective UID | 1000 |
| Real GID | 1000 |
| Effective GID | 1002 |

Artinya, proses menggunakan Effective GID `developer1`, sedangkan identitas user tetap `awal`.

### Praktik SGID menggunakan C

Program C:

```c
#include <stdio.h>
#include <unistd.h>

int main() {
    printf("Real UID      : %d\n", getuid());
    printf("Effective UID : %d\n", geteuid());

    printf("Real GID      : %d\n", getgid());
    printf("Effective GID : %d\n", getegid());

    return 0;
}
```

Compile:

```bash
gcc cek-identitas.c -o cek-identitas
```

Aktifkan SGID:

```bash
sudo chown :developer1 cek-identitas
sudo chmod 2755 cek-identitas
```

Periksa permission:

```bash
ls -l cek-identitas
```

Hasil praktik:

```text
-rwxr-sr-x 1 awal developer1 ... cek-identitas
```

Jalankan:

```bash
./cek-identitas
```

Output:

```text
Real UID      : 1000
Effective UID : 1000
Real GID      : 1000
Effective GID : 1002
```

Hasil tersebut membuktikan bahwa SGID mengubah Effective GID proses mengikuti grup pemilik executable.

### SGID pada direktori

SGID pada direktori memiliki fungsi berbeda.

Ketika SGID aktif pada direktori, file dan subdirektori baru yang dibuat di dalamnya akan mewarisi grup dari direktori induk.

Contoh:

```bash
sudo chmod g+s /opt/company-project
```

Permission:

```text
drwxrws--- 2 root developer ...
```

File baru di dalam direktori tersebut akan mewarisi grup `developer`.

Perbedaan penting:

- SGID pada executable: memengaruhi Effective GID proses.
- SGID pada direktori: mengatur pewarisan grup untuk file dan subdirektori baru.

## 7. Special Permission Bits

Selain permission biasa, Linux memiliki tiga special permission bits:

| Nilai | Nama | Fungsi |
|---|---|---|
| 4 | SUID | Effective UID mengikuti pemilik executable |
| 2 | SGID | Effective GID mengikuti grup pemilik executable |
| 1 | Sticky Bit | Membatasi penghapusan atau pemindahan file dalam direktori tertentu |

Contoh:

```bash
chmod 4755 file
```

- `4`: SUID aktif.
- `755`: permission biasa.

```bash
chmod 2755 file
```

- `2`: SGID aktif.
- `755`: permission biasa.

```bash
chmod 1777 directory
```

- `1`: Sticky Bit aktif.
- `777`: permission biasa.

## 8. SUID vs SGID

| Aspek | SUID | SGID |
|---|---|---|
| Identitas yang dipengaruhi | Effective UID | Effective GID |
| Mengikuti | Owner executable | Group executable |
| Tujuan | Menjalankan operasi dengan identitas user tertentu | Menjalankan operasi dengan identitas grup tertentu |

SGID dapat digunakan ketika sebuah aplikasi hanya membutuhkan akses berdasarkan grup tertentu, tanpa perlu memperoleh identitas root.

Ini berkaitan dengan prinsip **Least Privilege**, yaitu memberikan hak akses seminimal mungkin sesuai kebutuhan.

## 9. Relevansi terhadap Red Team

Dalam aktivitas Linux Privilege Escalation, SUID dan SGID perlu diperiksa ketika melakukan enumeration.

Hal yang perlu diperhatikan:

- Executable dengan SUID atau SGID aktif.
- Pemilik dan grup executable.
- Lokasi executable.
- Apakah executable merupakan program standar atau custom.
- Perilaku program dan potensi kesalahan konfigurasi.

Keberadaan SUID atau SGID tidak otomatis berarti vulnerability. Analisis terhadap program dan hak aksesnya tetap diperlukan.

## 10. Key Takeaways

1. SUID memengaruhi Effective UID proses.
2. SGID pada executable memengaruhi Effective GID proses.
3. SGID pada direktori mengatur pewarisan grup.
4. RUID dan RGID tetap menunjukkan identitas pemanggil.
5. Special permission tidak mengubah identitas seluruh akun atau terminal.
6. SUID dan SGID bukan otomatis vulnerability.
7. Least Privilege membantu membatasi hak akses sesuai kebutuhan.
8. Enumeration dan analisis diperlukan untuk menemukan potensi privilege escalation.

## 11. Lab Status

| Materi | Status |
|---|---|
| Memahami executable | Completed |
| Memahami SUID | Completed |
| Memahami RUID dan EUID | Completed |
| Praktik SUID menggunakan C | Completed |
| Memahami SGID pada executable | Completed |
| Praktik SGID menggunakan C | Completed |
| Memahami SGID pada direktori | Completed |
| Memahami special permission bits | Completed |

**Overall Status: Completed**

**Next Topic:** Linux Privilege Escalation — SUID Enumeration