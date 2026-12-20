# Linux Security — Part 1: User Privileges & Sudo

## 1. Overview

Pada materi ini, saya mempelajari bagaimana Linux mengatur hak akses pengguna dan bagaimana mekanisme `sudo` memungkinkan pengguna biasa menjalankan perintah dengan hak istimewa.

Materi ini merupakan fondasi penting dalam Linux Privilege Escalation, khususnya dalam proses enumeration pada aktivitas Red Team.

## 2. Root vs Regular User

Linux memiliki beberapa jenis pengguna dengan tingkat hak akses berbeda.

### Root User

- Memiliki UID 0.
- Merupakan superuser dalam sistem Linux.
- Memiliki hak administratif yang sangat luas terhadap sistem.

### Regular User

- Memiliki UID selain 0.
- Memiliki hak akses sesuai permission dan konfigurasi sistem.
- Tidak secara otomatis memiliki hak administratif.

Untuk memeriksa identitas pengguna:

```bash
whoami
id
```

Contoh output:

```text
uid=1000(awal) gid=1000(awal) groups=1000(awal),27(sudo)
```

Keterangan:
- `uid=1000`: User ID milik awal.
- `gid=1000`: Primary Group ID milik awal.
- `groups`: Daftar group yang diikuti oleh user.

## 3. Understanding Sudo

`sudo` merupakan mekanisme yang memungkinkan pengguna menjalankan perintah dengan hak akses pengguna lain, biasanya root.

Contoh:

```bash
sudo whoami
```

Output:

```text
root
```

Perintah tersebut menjalankan proses `whoami` dengan identitas root.

Namun, identitas login awal tetap `awal`.

### Menjalankan Perintah sebagai User Lain

```bash
sudo -u nobody whoami
```

Output:

```text
nobody
```

Opsi `-u` digunakan untuk menentukan user yang akan menjalankan perintah.

Dengan demikian:

| Command | Identitas proses |
|---|---|
| `whoami` | awal |
| `sudo whoami` | root |
| `sudo -u nobody whoami` | nobody |

## 4. Checking Sudo Permissions

Untuk mengetahui perintah apa saja yang boleh dijalankan oleh pengguna melalui sudo:

```bash
sudo -l
```

Contoh output pada sistem:

```text
User awal may run the following commands on web:
    (ALL : ALL) ALL
```

Penjelasan:

- `(ALL : ALL)`: Perintah dapat dijalankan sebagai user dan group mana pun.
- `ALL` terakhir: Semua perintah diizinkan.

Konfigurasi tersebut menunjukkan bahwa user `awal` memiliki izin sudo yang sangat luas.

### Security Implication

Jika akun `awal` berhasil diakses oleh pihak yang tidak berwenang, pihak tersebut berpotensi memperoleh akses administratif penuh ke sistem.

Oleh karena itu, pemberian hak sudo harus mengikuti prinsip Least Privilege.

## 5. Understanding Root Shell

Ada perbedaan antara menjalankan satu perintah sebagai root dan membuka shell root.

### Single Command

```bash
sudo whoami
```

Menjalankan satu perintah dengan hak akses root.

### Root Login Shell

```bash
sudo -i
```

Membuka login shell sebagai root.

Untuk kembali ke user sebelumnya:

```bash
exit
```

Setelah keluar, identitas kembali menjadi user `awal`.

## 6. Enumeration in Red Team

Enumeration merupakan proses mengumpulkan informasi secara sistematis dari target untuk memahami konfigurasi, hak akses, dan kemungkinan kelemahan sistem.

Dalam konteks Linux Privilege Escalation, beberapa informasi yang perlu diperiksa antara lain:

| Informasi | Command | Tujuan |
|---|---|---|
| User aktif | `whoami` | Mengetahui identitas pengguna |
| UID dan GID | `id` | Memeriksa identitas dan group |
| Daftar group | `groups` | Mengetahui keanggotaan group |
| Hak sudo | `sudo -l` | Memeriksa izin sudo |
| Identitas proses root | `sudo whoami` | Memahami eksekusi dengan privilege root |
| Root shell | `sudo -i` | Membuka shell root jika diizinkan |

### Enumeration Workflow

1. Identify current user.
2. Inspect UID and GID.
3. Check group memberships.
4. Inspect sudo permissions.
5. Analyze possible privilege escalation paths.

Hasil enumeration tidak otomatis membuktikan adanya vulnerability. Setiap temuan perlu dianalisis lebih lanjut.

## 7. Practical Exercise

Pada praktik ini, saya menggunakan Ubuntu sebagai lingkungan pembelajaran.

### Task 1 — Identify User

```bash
whoami
id
groups
```

Hasil:
- Username: `awal`
- UID: `1000`
- Group: `sudo` termasuk dalam daftar keanggotaan.

### Task 2 — Inspect Sudo Permissions

```bash
sudo -l
```

Hasil:

```text
(ALL : ALL) ALL
```

Analisis:

User `awal` memiliki izin menjalankan semua perintah melalui sudo tanpa pembatasan command pada aturan yang ditampilkan.

### Task 3 — Compare Process Identity

```bash
whoami
sudo whoami
sudo -u nobody whoami
```

Hasil menunjukkan bahwa proses dapat dijalankan menggunakan identitas user yang berbeda tanpa mengubah identitas login awal.

### Task 4 — Enter Root Shell

```bash
sudo -i
whoami
exit
whoami
```

Hasil:
- Sebelum `sudo -i`: `awal`
- Setelah `sudo -i`: `root`
- Setelah `exit`: `awal`

## 8. Key Takeaways

Hal-hal yang saya pelajari:

1. Root merupakan superuser dengan UID 0.
2. Regular user memiliki hak akses berdasarkan permission dan konfigurasi sistem.
3. `sudo` memungkinkan eksekusi perintah dengan identitas pengguna lain.
4. `sudo -u` menentukan user yang digunakan untuk menjalankan suatu perintah.
5. `sudo -l` digunakan untuk memeriksa izin sudo.
6. `sudo -i` membuka login shell sebagai root.
7. Enumeration membantu mengidentifikasi informasi penting sebelum menganalisis kemungkinan privilege escalation.

## 9. Next Learning Topic

**Linux File Permissions in Security Context**

Materi selanjutnya:
- Linux permission model.
- Owner, group, dan others.
- Read, write, dan execute dalam konteks keamanan.
- SUID dan SGID.
- Dasar Linux Privilege Escalation.

---

*Learning repository: cyber-learningjourney*

*Environment: Ubuntu Linux*

*Focus: Red Team / Offensive Security*