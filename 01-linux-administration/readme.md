# Linux Administration

Dokumentasi pembelajaran Linux Administration sebagai bagian dari perjalanan mempelajari Cybersecurity.

## Learning Environment

- Operating System: Ubuntu Linux
- Terminal: Ubuntu Terminal
- Learning Approach: Theory, Hands-on Practice, and Self-Assessment

## 1. User and Group Management

### Concepts Learned

- User merupakan akun yang digunakan untuk mengakses sistem Linux.
- Group digunakan untuk mengelompokkan beberapa user agar pengelolaan permission lebih mudah.
- UID (User ID) merupakan identitas numerik user.
- GID (Group ID) merupakan identitas numerik group.
- `/etc/passwd` menyimpan informasi akun user.
- `/etc/shadow` menyimpan informasi password dalam bentuk hash dan kebijakan password.

### Commands Practiced

| Command | Function |
|---|---|
| `id` | Menampilkan identitas dan grup user |
| `groups` | Menampilkan grup yang diikuti user |
| `groupadd` | Membuat group baru |
| `adduser` | Membuat user baru |
| `usermod -aG` | Menambahkan user ke supplementary group |
| `getent group` | Melihat informasi group |

## 2. File Ownership

### Concepts Learned

Setiap file atau direktori memiliki owner dan group.

### Commands Practiced

| Command | Function |
|---|---|
| `chown user file` | Mengubah owner |
| `chown :group file` | Mengubah group |
| `chown user:group file` | Mengubah owner dan group |

## 3. File Permissions

Linux menggunakan tiga kategori permission:

- Owner
- Group
- Others

Jenis permission:

| Permission | Value | Function |
|---|---:|---|
| Read (r) | 4 | Membaca |
| Write (w) | 2 | Menulis atau mengubah |
| Execute (x) | 1 | Menjalankan file atau mengakses direktori |

### Commands Practiced

```bash
chmod 770 /opt/company-project
```

Permission 770 memberikan akses penuh kepada owner dan group, tetapi tidak memberikan akses kepada others.

## 4. Access Control

Praktik dilakukan dengan membuat direktori proyek bersama.

```bash
sudo groupadd developer
sudo adduser developer1
sudo adduser developer2

sudo usermod -aG developer developer1
sudo usermod -aG developer developer2

sudo mkdir /opt/company-project
sudo chown :developer /opt/company-project
sudo chmod 770 /opt/company-project
```

### Access Testing

```bash
sudo -u developer1 touch /opt/company-project/test.txt
sudo -u nobody touch /opt/company-project/unauthorized.txt
```

Hasil:
- User `developer1` berhasil membuat file.
- User yang tidak memiliki izin mendapatkan `Permission denied`.

## 5. SetGID

SetGID digunakan pada direktori agar file dan subdirektori baru mewarisi group dari direktori induknya.

### Command Practiced

```bash
sudo chmod g+s /opt/company-project
```

Setelah SetGID aktif, permission direktori menampilkan huruf `s` pada bagian group.

Contoh:

```text
drwxrws---
```

## Learning Reflection

Melalui praktik ini, saya memahami bagaimana Linux mengelola user, group, ownership, permission, dan access control.

Saya juga mempelajari pentingnya prinsip Least Privilege, yaitu memberikan hak akses secukupnya sesuai kebutuhan pengguna.