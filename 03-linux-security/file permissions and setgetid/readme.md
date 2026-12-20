# Linux Security — Part 2: File Permissions & SetGID

## 1. Overview

Pada bagian ini, saya mempelajari Linux File Permissions dalam perspektif keamanan sistem, khususnya bagaimana ownership dan permission menentukan akses pengguna terhadap file dan direktori.

Saya juga mempelajari SetGID pada direktori, yaitu mekanisme yang memungkinkan file dan subdirektori baru mewarisi group dari direktori induknya.

Materi ini merupakan salah satu fondasi penting dalam Linux Enumeration dan Linux Privilege Escalation.

---

## 2. Linux File Permissions

Linux menggunakan tiga kategori untuk menentukan hak akses:

| Kategori | Keterangan |
|---|---|
| Owner | Pemilik file atau direktori |
| Group | Pengguna yang termasuk dalam group pemilik |
| Others | Pengguna lain di luar owner dan group |

### Jenis Permission

| Permission | Nilai | Pada File | Pada Direktori |
|---|---:|---|---|
| Read (`r`) | 4 | Membaca isi file | Melihat daftar isi direktori |
| Write (`w`) | 2 | Mengubah isi file | Membuat, menghapus, atau mengganti nama entri |
| Execute (`x`) | 1 | Menjalankan file | Menelusuri atau memasuki direktori |

### Permission Numerik

Nilai permission merupakan kombinasi dari:

- `r` = 4
- `w` = 2
- `x` = 1

Contoh:

| Nilai | Permission |
|---:|---|
| 7 | `rwx` |
| 6 | `rw-` |
| 5 | `r-x` |
| 4 | `r--` |
| 0 | `---` |

Contoh penggunaan:

```bash
chmod 770 directory
```

Artinya:
- Owner: `rwx`
- Group: `rwx`
- Others: `---`

---

## 3. Memahami Ownership

Setiap file dan direktori memiliki owner serta group.

Untuk melihat ownership dan permission:

```bash
ls -l
ls -ld /opt/company-project
```

Contoh output:

```text
drwxrws--- 2 root developer 4096 Dec 19 20:11 /opt/company-project
```

Interpretasi:

- Owner: `root`
- Group: `developer`
- Owner permission: `rwx`
- Group permission: `rws`
- Others permission: `---`

Perintah `ls -ld` menampilkan informasi direktori itu sendiri, sedangkan `ls -l` menampilkan isi direktori.

---

## 4. SetGID pada Direktori

### Apa itu SetGID?

SetGID (Set Group ID) merupakan special permission pada Linux.

Ketika diterapkan pada direktori, SetGID membuat file dan subdirektori baru mewarisi group ownership dari direktori induknya.

### Masalah Tanpa SetGID

Misalnya terdapat direktori bersama:

```text
/opt/company-project
```

Dua pengguna membuat file di dalamnya:

```text
project.txt   developer1:developer1
database.txt  developer2:developer2
```

Group ownership berbeda karena masing-masing pengguna menggunakan primary group miliknya.

Hal ini dapat menyulitkan pengelolaan akses pada direktori bersama.

### Mengaktifkan SetGID

```bash
sudo chmod g+s /opt/company-project
```

Permission direktori berubah dari:

```text
drwxrwx---
```

Menjadi:

```text
drwxrws---
```

Huruf `s` muncul pada posisi group execute.

### Hasil Setelah SetGID Aktif

Jika `developer1` membuat file:

```bash
touch /opt/company-project/project.txt
```

File tersebut akan memiliki group:

```text
developer1:developer
```

Jika `developer2` membuat file:

```text
developer2:developer
```

Dengan demikian, owner tetap mengikuti pembuat file, sedangkan group mengikuti group direktori induk.

### Hal Penting

SetGID pada direktori:

1. Tidak mengubah owner file baru menjadi root.
2. Tidak otomatis memberikan akses kepada pengguna lain.
3. Tidak mengubah group ownership file yang sudah ada.
4. Hanya memengaruhi pewarisan group pada objek baru.

Jika ingin mengubah group file yang sudah ada, gunakan:

```bash
sudo chgrp developer file.txt
```

Untuk seluruh isi direktori secara rekursif:

```bash
sudo chgrp -R developer /opt/company-project
```

Gunakan opsi `-R` dengan hati-hati karena perubahan berlaku pada seluruh isi direktori.

---

## 5. Praktik Lab

### Kondisi Direktori

```text
drwxrws--- 2 root developer 4096 /opt/company-project
```

Direktori tersebut memiliki:
- Owner: root
- Group: developer
- Permission: 770
- SetGID: aktif

### Memeriksa Keanggotaan Group

```bash
id
id awal
getent group developer
```

Perbedaan penting:

- `id awal`: menampilkan informasi group akun dari database sistem.
- `id`: menampilkan identitas dan group yang aktif pada proses saat ini.

Setelah menambahkan pengguna ke group, sesi yang sudah berjalan belum tentu langsung memperbarui group aktif.

Untuk membuka shell baru dengan group tertentu:

```bash
newgrp developer
```

Kemudian periksa:

```bash
id
```

### Menguji Akses Direktori

```bash
ls -ld /opt/company-project
ls -l /opt/company-project
touch /opt/company-project/test-awal.txt
ls -l /opt/company-project
```

Hasil praktik:

```text
-rw-rw-r-- 1 awal developer 0 test-awal.txt
```

Analisis:

- Owner file: `awal`
- Group file: `developer`

Hasil tersebut membuktikan bahwa SetGID bekerja karena file baru mewarisi group dari direktori induknya.

---

## 6. Relevansi terhadap Red Team

Dalam Linux Enumeration, seorang Red Teamer perlu memahami:

- Siapa pemilik file dan direktori.
- Group apa yang memiliki akses.
- Apakah permission terlalu terbuka.
- Siapa saja anggota group tertentu.
- Apakah terdapat konfigurasi permission yang berpotensi menimbulkan risiko keamanan.

Contoh pemeriksaan:

```bash
id
groups
ls -l
ls -ld /opt/company-project
getent group developer
```

Informasi tersebut dapat membantu mengidentifikasi kemungkinan akses yang tidak semestinya atau konfigurasi yang perlu diperiksa lebih lanjut.

---

## 7. Key Takeaways

1. Linux menggunakan Owner, Group, dan Others untuk mengatur akses.
2. Permission dasar terdiri dari Read (4), Write (2), dan Execute (1).
3. Permission pada file dan direktori memiliki implikasi berbeda.
4. SetGID pada direktori membuat objek baru mewarisi group direktori induknya.
5. SetGID tidak mengubah kepemilikan file lama.
6. SetGID tidak otomatis memberikan hak akses tambahan.
7. Ownership dan permission merupakan informasi penting dalam Linux Security Enumeration.

---

## 8. Learning Status

| Materi | Status |
|---|---|
| Owner, Group, Others | Completed |
| Read, Write, Execute | Completed |
| Numeric Permissions | Completed |
| File vs Directory Permissions | Completed |
| SetGID pada Direktori | Completed |
| Group Inheritance | Completed |
| Linux Security Enumeration | Basic understanding |

## 9. Next Learning Topic

**SUID (Set User ID)**

Mempelajari bagaimana SUID bekerja pada executable file, bagaimana membedakannya dari SetGID, dan mengapa konfigurasi SUID yang tidak aman dapat menjadi salah satu jalur Linux Privilege Escalation.