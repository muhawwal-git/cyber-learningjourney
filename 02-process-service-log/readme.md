# Linux Administration – Part 2
## Process, Service, and Log Management

Bagian ini mempelajari cara mengelola proses yang berjalan di Linux, mengontrol service menggunakan systemd, serta membaca log untuk memahami aktivitas sistem.

Materi ini merupakan salah satu fondasi penting dalam system administration dan cybersecurity.

---

## 1. Process Management

### 1.1 Pengertian Process

Process adalah program yang sedang dieksekusi oleh sistem operasi.

Setiap process memiliki identitas berupa **Process ID (PID)** yang digunakan untuk mengidentifikasi dan mengelolanya.

Contoh:
- Firefox yang sedang dibuka merupakan process.
- Apache yang sedang berjalan memiliki process.
- Perintah `sleep 300` menghasilkan process selama 300 detik.

### 1.2 Melihat Process

Beberapa perintah yang digunakan:

| Perintah | Fungsi |
|---|---|
| `ps` | Menampilkan process yang berkaitan dengan terminal saat ini. |
| `ps aux` | Menampilkan process dari seluruh user. |
| `top` | Memantau process secara real-time. |
| `pgrep -a nama` | Mencari PID berdasarkan nama process beserta perintahnya. |

Contoh:

```bash
ps aux
```

Mencari process Firefox:

```bash
pgrep -a firefox
```

### 1.3 Menjalankan Process di Background

Simbol `&` digunakan untuk menjalankan perintah di background sehingga terminal dapat digunakan kembali tanpa menunggu process selesai.

Contoh:

```bash
sleep 300 &
```

Perintah tersebut menjalankan process `sleep` selama 300 detik di background.

Untuk mencari PID:

```bash
pgrep -a sleep
```

### 1.4 Menghentikan Process

Perintah `kill` digunakan untuk mengirimkan signal kepada process berdasarkan PID.

Dua signal yang penting:

| Perintah | Signal | Fungsi |
|---|---|---|
| `kill PID` | SIGTERM (15) | Meminta process berhenti secara normal. |
| `kill -15 PID` | SIGTERM (15) | Sama dengan perintah kill biasa. |
| `kill -9 PID` | SIGKILL (9) | Menghentikan process secara paksa. |

**Perbedaan SIGTERM dan SIGKILL:**

- SIGTERM memberikan kesempatan kepada process untuk menyelesaikan pekerjaan dan melakukan cleanup sebelum berhenti.
- SIGKILL menghentikan process secara paksa tanpa memberikan kesempatan untuk melakukan cleanup.

Prinsip penggunaan: gunakan SIGTERM terlebih dahulu. Gunakan SIGKILL jika process tidak merespons.

### 1.5 Praktik

Menjalankan process:

```bash
sleep 300 &
```

Melihat process:

```bash
pgrep -a sleep
```

Menghentikan process:

```bash
kill PID
```

Ganti `PID` dengan nomor process yang ditemukan.

---

## 2. Service Management

### 2.1 Pengertian Service

Service adalah fungsi atau program yang berjalan di sistem dan umumnya dikelola oleh system manager seperti **systemd**.

Contoh service:
- Apache2: Web server.
- MariaDB: Database server.
- SSH: Remote access.
- Cron: Penjadwalan tugas.

Tidak semua process merupakan service, tetapi sebuah service dapat menjalankan satu atau beberapa process.

### 2.2 Mengelola Service dengan systemctl

`systemctl` merupakan perintah untuk mengelola service yang dikendalikan oleh systemd.

| Perintah | Fungsi |
|---|---|
| `systemctl status nama-service` | Melihat status service. |
| `systemctl is-active nama-service` | Memeriksa apakah service sedang aktif. |
| `systemctl is-enabled nama-service` | Memeriksa konfigurasi otomatis saat boot. |
| `systemctl start nama-service` | Menjalankan service. |
| `systemctl stop nama-service` | Menghentikan service. |
| `systemctl restart nama-service` | Memulai ulang service. |
| `systemctl reload nama-service` | Meminta service memuat ulang konfigurasi jika didukung. |
| `systemctl enable nama-service` | Mengaktifkan konfigurasi otomatis saat boot. |
| `systemctl disable nama-service` | Menonaktifkan konfigurasi otomatis saat boot. |

### 2.3 Memeriksa Service

Melihat seluruh service yang sedang berjalan:

```bash
systemctl list-units --type=service --state=running
```

Melihat service yang mengalami kegagalan:

```bash
systemctl --failed
```

Melihat status Apache:

```bash
systemctl status apache2
```

### 2.4 Memahami Active dan Enabled

Keduanya memiliki fungsi yang berbeda.

| Status | Arti |
|---|---|
| Active | Service sedang berjalan saat ini. |
| Inactive | Service sedang tidak berjalan. |
| Enabled | Service dikonfigurasi agar otomatis berjalan saat boot. |
| Disabled | Service tidak dikonfigurasi untuk otomatis berjalan saat boot. |

Contoh:

Sebuah service bisa berstatus `active` tetapi `disabled`. Artinya service sedang berjalan, tetapi tidak dikonfigurasi untuk otomatis berjalan ketika komputer dinyalakan.

### 2.5 Perbedaan Stop dan Disable

Keduanya juga memiliki fungsi berbeda:

- `stop`: menghentikan service saat ini.
- `disable`: menonaktifkan konfigurasi otomatis saat boot.

Contoh:

```bash
sudo systemctl stop apache2
```

Menghentikan Apache sekarang.

```bash
sudo systemctl disable apache2
```

Menonaktifkan Apache agar tidak otomatis berjalan saat boot berikutnya.

Jika ingin menghentikan Apache sekarang sekaligus menonaktifkan otomatisasi saat boot, gunakan keduanya.

### 2.6 Praktik

Memeriksa status Apache:

```bash
systemctl status apache2
```

Menghentikan Apache:

```bash
sudo systemctl stop apache2
```

Memeriksa apakah Apache sudah berhenti:

```bash
systemctl is-active apache2
```

Menjalankan Apache kembali:

```bash
sudo systemctl start apache2
```

Memastikan Apache aktif:

```bash
systemctl is-active apache2
```

### 2.7 daemon-reload

Perintah:

```bash
sudo systemctl daemon-reload
```

Digunakan untuk meminta systemd memuat ulang definisi unit service setelah file konfigurasi unit berubah.

Perintah ini berbeda dengan:

```bash
sudo systemctl restart apache2
```

`daemon-reload` memuat ulang definisi unit systemd, sedangkan `restart` memulai ulang service.

---

## 3. Log Management

### 3.1 Pengertian Log

Log adalah catatan aktivitas yang dihasilkan oleh sistem operasi maupun aplikasi.

Log dapat digunakan untuk:
- Mengetahui aktivitas sistem.
- Mencari penyebab kesalahan.
- Memantau kondisi service.
- Menelusuri aktivitas yang mencurigakan.
- Membantu proses troubleshooting dan investigasi keamanan.

Dalam cybersecurity, log menjadi salah satu sumber informasi penting untuk memahami aktivitas sistem.

### 3.2 Mengenal journalctl

`journalctl` merupakan perintah untuk membaca log yang dikelola oleh systemd-journald.

Beberapa perintah penting:

| Perintah | Fungsi |
|---|---|
| `journalctl` | Melihat log sistem. |
| `journalctl -b` | Melihat log sejak boot saat ini. |
| `journalctl -u nama-service` | Melihat log service tertentu. |
| `journalctl -n 20` | Melihat 20 log terakhir. |
| `journalctl --no-pager` | Menampilkan log tanpa menggunakan pager. |

### 3.3 Membaca Log Apache

Melihat seluruh log Apache yang tersedia di journal:

```bash
sudo journalctl -u apache2
```

Melihat 20 log terakhir:

```bash
sudo journalctl -u apache2 -n 20
```

Melihat 20 log terakhir tanpa pager:

```bash
sudo journalctl -u apache2 -n 20 --no-pager
```

Melihat log sejak komputer dinyalakan:

```bash
sudo journalctl -b
```

### 3.4 Memahami Output Log

Contoh:

```text
systemd[1]: Starting apache2.service
systemd[1]: Started apache2.service
```

Penjelasan:

- `Starting`: systemd sedang memulai service Apache.
- `Started`: systemd melaporkan bahwa service Apache berhasil dijalankan.

Pesan `Started` merupakan indikasi bahwa service berhasil dimulai. Namun, hal tersebut belum menjamin seluruh fungsi aplikasi web berjalan dengan sempurna.

Dalam membaca log, penting untuk memahami konteks pesan, bukan hanya mencari kata `error` atau `failed`.

---

## 4. Relevansi terhadap Cybersecurity

Kemampuan mengelola process, service, dan log merupakan fondasi penting dalam cybersecurity.

Contohnya:

**Process Management**
- Mengidentifikasi process yang berjalan.
- Mengenali process yang tidak biasa.
- Memahami process yang menggunakan sumber daya sistem.

**Service Management**
- Mengidentifikasi service yang aktif.
- Mengetahui service yang berjalan otomatis saat boot.
- Memahami layanan yang tersedia pada sebuah sistem.

**Log Management**
- Menelusuri aktivitas sistem.
- Mengidentifikasi kesalahan dan aktivitas mencurigakan.
- Membantu investigasi ketika terjadi insiden keamanan.

Ketiga kemampuan tersebut membantu administrator memahami kondisi sistem sebelum melakukan analisis keamanan lebih lanjut.

---

## 5. Kesimpulan

Pada bagian ini, saya mempelajari tiga materi utama:

1. **Process Management:** Mengelola process menggunakan `ps`, `top`, `pgrep`, dan `kill`.
2. **Service Management:** Mengelola service menggunakan `systemctl`.
3. **Log Management:** Membaca dan menganalisis log menggunakan `journalctl`.

Materi ini menjadi dasar untuk mempelajari Linux Security dan sistem monitoring pada tahap berikutnya.

## Daily Learning Journal

### Materi
Process, Service, and Log Management

### Hal yang Saya Pahami
- saya memahami penjelasan dan mmapu membaca process, service dan log management
- saya mampu menjalankan dan menghnetikan process dan service
- 
### Hal yang Masih Membingungkan
- Perbedaan usermod -aG dan -G.
- Kapan harus menggunakan SIGKILL.

### Kesimpulan
Hari ini saya belajar mengelola process,
service, dan membaca log Linux.