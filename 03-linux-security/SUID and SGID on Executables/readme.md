# Linux Security — Part 3: SUID and SGID on Executables

## 1. Overview

SUID (Set User ID) dan SGID (Set Group ID) merupakan permission khusus pada Linux yang dapat memengaruhi identitas efektif ketika sebuah executable dijalankan.

Keduanya penting dalam Linux security karena konfigurasi yang tidak tepat dapat membuka peluang privilege escalation.

## 2. Understanding Executables

Executable adalah file yang dapat dijalankan sebagai program.

Contoh executable di Linux:

- `/usr/bin/passwd`
- `/usr/bin/date`
- `/usr/bin/ls`
- `/usr/bin/whoami`
- `/usr/bin/python3`

Untuk menemukan lokasi executable:

```bash
which passwd
which date
```

## 3. Understanding SUID

SUID merupakan singkatan dari Set User ID.

Ketika SUID diaktifkan pada sebuah executable, program tersebut akan berjalan menggunakan Effective UID (EUID) dari pemilik file executable tersebut.

Contoh:

```bash
ls -l /usr/bin/passwd
```

Output:

```text
-rwsr-xr-x 1 root root ... /usr/bin/passwd
```

Huruf `s` pada bagian permission owner menunjukkan bahwa SUID aktif.

Karena executable `passwd` dimiliki oleh root, program tersebut dapat berjalan dengan Effective UID root ketika dijalankan oleh pengguna biasa.

Hal ini diperlukan karena perubahan password melibatkan file `/etc/shadow` yang aksesnya dibatasi.

## 4. Real UID vs Effective UID

Setiap proses memiliki identitas pengguna, termasuk Real UID dan Effective UID.

| Identity | Explanation |
|---|---|
| RUID (Real UID) | Identitas pengguna yang menjalankan proses |
| EUID (Effective UID) | Identitas yang digunakan dalam pemeriksaan permission |

Contoh ketika user `awal` menjalankan program biasa:

```text
Real UID      : 1000
Effective UID : 1000
```

Ketika user `awal` menjalankan executable milik root yang memiliki SUID:

```text
Real UID      : 1000
Effective UID : 0
```

UID `0` merupakan UID milik root.

**Catatan:** SUID tidak mengubah identitas akun pengguna secara permanen. Pengaruhnya berlaku pada proses executable yang dijalankan.

## 5. SUID vs Normal Executable

Contoh perbandingan:

### Executable tanpa SUID

```bash
ls -l /usr/bin/date
```

Contoh permission:

```text
-rwxr-xr-x
```

Program berjalan menggunakan identitas efektif pengguna yang menjalankannya.

### Executable dengan SUID

```bash
ls -l /usr/bin/passwd
```

Contoh permission:

```text
-rwsr-xr-x
```

Program dapat berjalan dengan Effective UID pemilik file, yaitu root.

## 6. Why SUID Matters in Red Team

Dalam aktivitas Linux privilege escalation, konfigurasi SUID menjadi salah satu hal yang perlu diperiksa.

Beberapa hal yang perlu diperhatikan:

- Apakah terdapat executable dengan SUID aktif?
- Siapa pemilik executable tersebut?
- Apakah executable tersebut memang membutuhkan privilege khusus?
- Apakah executable memiliki konfigurasi atau perilaku yang berisiko?

SUID yang tidak tepat dapat memberikan peluang bagi pengguna biasa untuk memperoleh privilege yang seharusnya tidak dimiliki.

Namun, keberadaan SUID tidak otomatis berarti sebuah sistem rentan. Perlu dilakukan analisis terhadap executable dan perilakunya.

## 7. SGID Overview

SGID merupakan singkatan dari Set Group ID.

Pada executable, SGID membuat proses menggunakan Effective GID dari grup pemilik file.

SGID juga memiliki fungsi berbeda ketika diterapkan pada direktori.

Pada direktori, SGID membuat file atau subdirektori baru mewarisi grup dari direktori induknya.

Contoh:

```bash
sudo chmod g+s /opt/company-project
```

Permission dapat terlihat seperti:

```text
drwxrws---
```

Pembahasan SGID pada executable akan dilanjutkan setelah memahami SUID.

## 8. Practical Lab — SUID Demonstration

**Status: Belum selesai — menunggu praktikum.**

Tujuan praktikum adalah membandingkan Real UID dan Effective UID sebelum dan sesudah SUID diaktifkan.

Program demonstrasi menggunakan bahasa C:

```c
#include <stdio.h>
#include <unistd.h>

int main() {
    printf("Real UID      : %d\n", getuid());
    printf("Effective UID : %d\n", geteuid());

    return 0;
}
```

Compile program:

```bash
gcc cek-identitas.c -o cek-identitas
```

Jalankan sebelum SUID:

```bash
./cek-identitas
```

Ubah kepemilikan executable menjadi root:

```bash
sudo chown root:root cek-identitas
```

Aktifkan SUID:

```bash
sudo chmod 4755 cek-identitas
```

Periksa permission:

```bash
ls -l cek-identitas
```

Jalankan kembali:

```bash
./cek-identitas
```

Hasil yang diharapkan:

```text
Real UID      : 1000
Effective UID : 0
```

Praktikum ini hanya dilakukan pada executable buatan sendiri di lingkungan lokal.

## 9. Key Takeaways

- SUID adalah permission khusus pada executable.
- SUID membuat proses menggunakan EUID pemilik executable.
- RUID menunjukkan identitas pengguna yang menjalankan proses.
- EUID digunakan dalam pemeriksaan permission.
- SUID tidak mengubah identitas akun pengguna secara permanen.
- SGID pada executable berkaitan dengan Effective GID.
- SGID pada direktori membuat file baru mewarisi grup direktori induknya.
- SUID yang salah konfigurasi dapat menjadi peluang privilege escalation.

## 10. Learning Status

| Materi | Status |
|---|---|
| Pengertian executable | Completed |
| Memahami permission SUID | Completed |
| Perbedaan RUID dan EUID | In Progress |
| Memahami perilaku SUID melalui praktikum | Pending |
| SGID pada executable | Pending |
| SUID enumeration | Pending |

---

**Next Learning Target:** Menyelesaikan praktikum SUID, memahami perubahan RUID dan EUID secara langsung, kemudian melanjutkan SGID pada executable.