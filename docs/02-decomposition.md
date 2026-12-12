# 02 · Decomposition: Pohon Masalah

**Minggu:** PTS−3 · **Dinilai di:** PTS, kriteria *Decomposition* (15 poin)

> [!TIP]
> **Pilar CT yang dilatih: Decomposition.** Masalah besar ("jam tertukar dan janji meleset") tidak bisa langsung diprogram. Kamu memecahnya sampai setiap bagian cukup kecil untuk dikerjakan dalam satu langkah, lalu menandai bagian mana yang dikerjakan aplikasi.

## 1. Yang harus ada

Satu pohon masalah dalam Mermaid (`flowchart TD`) yang memenuhi semua aturan ini:

- [ ] **Akar (tingkat 0): tepat 1 node**, berisi masalah utama kasusmu dengan kalimatmu sendiri yang **menyebut siapa yang rugi dan kapan** (sama dengan README bagian 2, baris "kalimatku").
- [ ] **Tingkat 1: minimal 3 node.**
- [ ] **Setiap node tingkat 1 punya minimal 2 anak** di tingkat 2.
- [ ] **Setiap cabang tingkat 1 turun sampai tingkat 3** di minimal satu jalurnya.
- [ ] **Setiap Fitur Wajib muncul di minimal 1 node**, ditandai `(FW1)`, `(FW2)`, dan seterusnya.
- [ ] Tabel bukti: **setiap cabang tingkat 1 menyebut minimal 1 kode bukti** dari `01-data-lapangan.md`.
- [ ] Diagram tampil sebagai gambar di github.com (bukan pesan error atau teks mentah).

Anjuran (tidak dinilai sebagai minimum, tetapi memudahkan dibaca): node diberi nomor bertingkat (`1`, `1.1`, `1.1.1`), dan node tingkat 2 dan 3 diawali kata kerja (catat, hitung, tampilkan, cocokkan).

Tidak semua node harus menjadi fitur aplikasi. Sebagian masalah diselesaikan orang, misalnya "sampaikan janji ke pelanggan".

## 2. Cara mengerjakan

1. **Tulis akar.** Satu kalimat masalah yang teramati, bukan solusi, yang menyebut **siapa yang rugi** dan **kapan**. "Pelanggan pulang dengan jam yang salah saat mengambil jam" adalah masalah. "Belum ada aplikasi" bukan masalah, itu solusi yang menyamar.
2. **Pecah akar menjadi 3 sampai 5 bagian.** Cara yang mudah: ikuti urutan kejadian (sebelum, saat, sesudah) atau ikuti siapa yang terlibat.
3. **Turunkan setiap bagian** dengan bertanya "bagian ini terdiri dari langkah apa saja?" Berhenti kalau node sudah bisa dikerjakan dalam satu langkah atau dijawab ya/tidak.
4. **Tandai Fitur Wajib** pada node yang dikerjakan aplikasi.
5. **Cek bukti.** Setiap cabang tingkat 1 harus bisa ditunjukkan di data lapanganmu. Cabang tanpa bukti biasanya karangan.

Menulis Mermaid:

- Selalu beri tanda kutip pada label: `A["1. Penerimaan jam"]`. Titik, titik dua, dan kurung di luar tanda kutip membuat diagram gagal tampil.
- Jangan memakai kata `end` sebagai ID node.
- Lihat hasilnya di [mermaid.live](https://mermaid.live), atau di VS Code dengan ekstensi **Markdown Preview Mermaid Support**, atau langsung di github.com setelah Sync.

## 3. Contoh pengisian

> [!NOTE]
> Kasus netral **Servis Jam Tangan Pak Darto**, tidak ada di bank kasus. **Data fiktif untuk keperluan pembelajaran.** Seandainya kasus ini ada di bank kasus, kolom Fitur Wajib-nya berbunyi "Tiket servis bernomor, janji ambil otomatis, daftar jam menginap". Tiga butir itu menjadi **FW1** tiket servis bernomor, **FW2** janji ambil otomatis, **FW3** daftar jam menginap.

### Contoh buruk

```mermaid
flowchart TD
    R["Servis jam kurang efisien"] --> A["Aplikasi"]
    R --> B["Database"]
    R --> C["Kurang teknologi"]
```

Masalahnya: akar tidak teramati ("kurang efisien" bisa berarti apa saja), node tingkat 1 berisi solusi dan teknologi, bukan masalah, dan pohonnya berhenti di tingkat 1.

### Contoh baik

```mermaid
flowchart TD
    R["Pelanggan yang menitipkan jam menerima jam yang salah, atau jamnya belum jadi, saat datang di hari janji ambil"]
    R --> A["1. Penerimaan jam"]
    R --> B["2. Janji ambil"]
    R --> C["3. Pengambilan jam"]
    A --> A1["1.1 Kenali pemilik setiap jam"]
    A --> A2["1.2 Catat pekerjaan yang diminta"]
    A1 --> A11["1.1.1 Beri nomor tiket unik untuk jam yang menginap (FW1)"]
    B --> B1["2.1 Tentukan lama pengerjaan tiap jenis pekerjaan"]
    B --> B2["2.2 Sampaikan janji ke pelanggan"]
    B1 --> B11["2.1.1 Hitung janji ambil dalam hari kerja (FW2)"]
    C --> C1["3.1 Ketahui jam mana yang sudah siap"]
    C --> C2["3.2 Cocokkan nomor tiket saat jam diambil"]
    C1 --> C11["3.1.1 Tampilkan jam menginap urut janji ambil (FW3)"]
    classDef fw fill:#e6f4ea,stroke:#1e7d32,color:#000
    class A11,B11,C11 fw
```

Cek aturan: 1 akar yang menyebut siapa yang rugi (pelanggan yang menitipkan jam) dan kapan (saat datang di hari janji ambil); 3 node tingkat 1; masing-masing punya 2 anak; ketiga cabang turun sampai tingkat 3; FW1, FW2, dan FW3 masing-masing muncul di satu node.

| Cabang tingkat 1 | Bukti dari `01` |
|---|---|
| 1. Penerimaan jam | T06 tertukar dengan T02; T15 hampir tertukar dengan T16 |
| 2. Janji ambil | 5 janji meleset: T02, T06, T11, T15, T19 |
| 3. Pengambilan jam | T02 (pelanggan datang, belum jadi); T11 (pelanggan tanya lewat WA 2 kali) |

## 4. Cek sebelum commit

- [ ] Akar berisi masalah yang teramati (siapa yang rugi dan kapan), bukan solusi atau nama teknologi.
- [ ] Ada minimal 3 node tingkat 1, masing-masing dengan minimal 2 anak dan satu jalur sampai tingkat 3.
- [ ] Setiap Fitur Wajib muncul di satu node dengan tanda `(FW...)`.
- [ ] Setiap cabang tingkat 1 punya bukti dari `01-data-lapangan.md`.
- [ ] Diagram tampil sebagai gambar di github.com.

## 5. Isianmu

Semua yang ada di bawah judul ini adalah isianmu, dan hanya bagian ini yang diperiksa dosen. Jangan menghapus judul ini dan jangan menambah bagian baru sesudahnya.

### 5.1 Fitur Wajib kasusku

| Kode | Fitur Wajib (sama dengan README bagian 5) |
|---|---|
| FW1 | Tiket servis |
| FW2 | Status pengerjaan |
| FW3 | Masa garansi |

### 5.2 Pohon masalah

Pohon berikut disusun berdasarkan satu wawancara awal dengan pemilik sekaligus teknisi Servis HP. Karena data lapangan baru berasal dari satu narasumber, cabang dan pemecahan masalah ini masih bersifat awal dan belum tervalidasi oleh tiga narasumber.

```mermaid
flowchart TD
    R["Pelanggan dirugikan ketika ingin mengetahui perkembangan perbaikan HP yang dititipkan, terutama sebelum waktu estimasi pengambilan"]
    R --> A["1. Penerimaan HP untuk diservis"]
    R --> B["2. Pemantauan pengerjaan HP"]
    R --> C["3. Penyelesaian servis dan garansi"]
    A --> A1["1.1 Mengidentifikasi pelanggan"]
    A --> A2["1.2 Mencatat keluhan dan penerimaan HP"]
    A1 --> A11["1.1.1 Membuat tiket servis berisi nomor tiket dan data pelanggan (FW1)"]
    B --> B1["2.1 Mengetahui posisi pengerjaan HP"]
    B --> B2["2.2 Menyampaikan perkembangan servis"]
    B1 --> B11["2.1.1 Memperbarui status pengerjaan agar dapat dilacak dengan nomor tiket (FW2 dan Bonus)"]
    C --> C1["3.1 Menyerahkan HP yang selesai diperbaiki"]
    C --> C2["3.2 Menentukan masa garansi servis"]
    C2 --> C21["3.2.1 Mencatat tanggal pengambilan sebagai awal garansi satu minggu (FW3)"]
```

### 5.3 Bukti setiap cabang tingkat 1

| Cabang tingkat 1 | Bukti dari `01` |
|---|---|
| 1. Penerimaan HP untuk diservis | N1, pertanyaan 1: pemilik menanyakan nama, nomor telepon, dan kerusakan HP. N1, pertanyaan 2: pemilik tidak memberikan nota atau tanda terima. |
| 2. Pemantauan pengerjaan HP | N1, pertanyaan 3: HP yang sudah selesai diletakkan terpisah dari HP yang belum atau sedang diperbaiki. N1, pertanyaan 4: pemilik menyampaikan estimasi hari pengambilan, tetapi tidak rutin memberikan pembaruan status. |
| 3. Penyelesaian servis dan garansi | N1, pertanyaan 5: pemilik memberikan garansi satu minggu yang dihitung sejak pelanggan mengambil HP. |

**Catatan keterbatasan bukti:** N1 adalah satu-satunya narasumber yang telah diwawancarai. Kode bukti di atas menunjukkan bahwa cabang pohon memiliki dasar dari jawaban N1, tetapi belum dapat dianggap sebagai pola yang tervalidasi dari beberapa narasumber.
