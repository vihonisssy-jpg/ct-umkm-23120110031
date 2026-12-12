# 04 · Algorithm Design: Flowchart dan Pseudocode per Fitur Wajib

**Minggu:** PTS−1 · **Dinilai di:** PTS, kriteria *Algorithm (flowchart + pseudocode)* (15 poin)

> [!TIP]
> **Pilar CT yang dilatih: Algorithm Design.** Setiap Fitur Wajib ditulis sebagai langkah yang cukup kaku untuk diterjemahkan ke kode, dan cukup jelas untuk dibaca pemilik UMKM. Bagian kasus tepi melatih **Evaluation**: kamu mencari di mana algoritmamu bisa salah sebelum kodenya ada.

## 1. Yang harus ada

Untuk **setiap** Fitur Wajib (FW1, FW2, dan seterusnya, sama dengan README bagian 5), ada empat bagian:

- [ ] **Input dan output**: data apa yang masuk (nama atribut dari `03`) dan apa yang keluar, termasuk pesan galat.
- [ ] **1 flowchart Mermaid** dengan node `Mulai` dan `Selesai`, dan **minimal 1 keputusan** (belah ketupat) yang punya **tepat 2 cabang berlabel** (misalnya `Ya` dan `Tidak`).
- [ ] **Pseudocode** yang memakai **nama atribut yang sama persis** dengan model data di `03`.
- [ ] **Minimal 1 kasus tepi**, dengan hasil yang diharapkan.

Ditambah satu bagian untuk seluruh file:

- [ ] **1 uji tangan** untuk FW yang paling rumit: satu contoh input yang kamu jalankan sendiri baris demi baris sampai keluar output.

## 2. Cara mengerjakan

### 2.1 Aturan pseudocode

- Kata kunci: `JIKA ... MAKA ... SELAIN ITU`, `UNTUK SETIAP ... DALAM ...`, `SELAMA`, `KEMBALIKAN`. Nama proses ditulis `NAMA_PROSES(input)`.
- Satu langkah satu baris. Isi blok ditulis menjorok.
- Tidak ada kata yang tidak bisa diprogram: "secukupnya", "segera", "biasanya", "kalau perlu".
- Angka aturan ditulis jelas, dan asalnya ada di `03` (misalnya `estimasiHari` dari pola P2).

### 2.2 Aturan flowchart

- Oval untuk mulai dan selesai: `S(["Mulai"])`. Kotak untuk langkah: `A["Hitung total"]`. Belah ketupat untuk keputusan: `D{"Stok kurang dari 5?"}`.
- Setiap keputusan punya tepat 2 cabang berlabel: `D -- "Ya" --> ...` dan `D -- "Tidak" --> ...`. Cabang tanpa label adalah tempat bug bersembunyi.
- Perulangan digambar sebagai panah yang kembali ke keputusan sebelumnya.
- Label selalu diberi tanda kutip, dan jangan memakai `end` sebagai ID node.

### 2.3 Mencari kasus tepi

Bug paling sering muncul di batas, bukan di tengah. Tanyakan untuk setiap input:

- Bagaimana kalau kosong, nol, atau negatif?
- Bagaimana kalau tepat di batas aturan, dan satu langkah di luar batas?
- Bagaimana kalau datanya sangat banyak atau sangat besar?
- Bagaimana kalau ada dua pilihan sekaligus, atau data yang sama dimasukkan dua kali?
- Bagaimana kalau hasilnya jatuh di hari libur atau jam tutup?

Kasus tepi di sini menjadi bahan kasus uji di `05-testing.md`.

## 3. Contoh pengisian

> [!NOTE]
> Kasus netral **Servis Jam Tangan Pak Darto**. **Data fiktif untuk keperluan pembelajaran.** Contoh ini hanya menunjukkan **satu** fitur (FW2), dan FW2 juga dipilih untuk uji tangan karena paling rumit. File milikmu memuat empat bagian untuk **setiap** FW, ditambah satu uji tangan.

### FW2 · Janji ambil otomatis

**Input:** `tglMasuk` (tanggal), `kodePekerjaan` (daftar kode), tabel `JENIS_PEKERJAAN` (`kode`, `estimasiHari`).
**Output:** `janjiAmbil` (tanggal), atau pesan galat. Kios tutup hari Minggu, jadi lama pengerjaan dihitung dalam hari kerja.

**Flowchart**

```mermaid
flowchart TD
    S(["Mulai"]) --> I["Baca tglMasuk dan kodePekerjaan"]
    I --> D1{"kodePekerjaan kosong?"}
    D1 -- "Ya" --> E1["Tampilkan galat: Pilih minimal satu pekerjaan"]
    E1 --> X(["Selesai"])
    D1 -- "Tidak" --> L0["lama ← 0"]
    L0 --> D2{"Masih ada kode yang belum dicek?"}
    D2 -- "Ya" --> D3{"Kode ada di JENIS_PEKERJAAN?"}
    D3 -- "Tidak" --> E2["Tampilkan galat: Pekerjaan tidak dikenal"]
    E2 --> X
    D3 -- "Ya" --> M["lama ← MAKS(lama, estimasiHari)"]
    M --> D2
    D2 -- "Tidak" --> J0["janjiAmbil ← tglMasuk; sisa ← lama"]
    J0 --> D4{"sisa > 0?"}
    D4 -- "Ya" --> J1["janjiAmbil ← janjiAmbil + 1 hari"]
    J1 --> D5{"janjiAmbil hari Minggu?"}
    D5 -- "Ya" --> D4
    D5 -- "Tidak" --> J2["sisa ← sisa - 1"]
    J2 --> D4
    D4 -- "Tidak" --> O["Tampilkan janjiAmbil"]
    O --> X
```

**Pseudocode**

```text
HITUNG_JANJI_AMBIL(tglMasuk, kodePekerjaan, JENIS_PEKERJAAN)
  JIKA kodePekerjaan kosong MAKA
    KEMBALIKAN galat "Pilih minimal satu pekerjaan"
  lama ← 0
  UNTUK SETIAP kode DALAM kodePekerjaan
    JIKA kode tidak ada di JENIS_PEKERJAAN MAKA
      KEMBALIKAN galat "Pekerjaan tidak dikenal: " + kode
    lama ← MAKS(lama, JENIS_PEKERJAAN[kode].estimasiHari)
  janjiAmbil ← tglMasuk
  sisa ← lama
  SELAMA sisa > 0
    janjiAmbil ← janjiAmbil + 1 hari
    JIKA janjiAmbil bukan hari Minggu MAKA
      sisa ← sisa - 1
  KEMBALIKAN janjiAmbil
```

`MAKS`, bukan jumlah: jam T11 (mesin dan kaca) selesai dalam 4 hari kerja, sama dengan lama mesin saja. Cek ke data `01`: dengan aturan ini, 20 dari 20 tiket contoh selesai paling lambat pada janji ambilnya.

**Kasus tepi**

| ID | Kasus | Hasil yang diharapkan | Sumber aturan |
|---|---|---|---|
| K1 | `kodePekerjaan` kosong | Galat "Pilih minimal satu pekerjaan"; tiket tidak disimpan | FW1: setiap tiket memuat pekerjaan |
| K2 | Masuk Sabtu, pekerjaan `KCA` (1 hari) | `janjiAmbil` = Senin, Minggu dilewati | Kios tutup Minggu (`01`) |
| K3 | Pekerjaan `MSN` dan `KCA` sekaligus | `lama` = 4, bukan 5 | Pola P2 dan tiket T11 |

**Uji tangan (FW2, fitur paling rumit):** masuk Rabu, `kodePekerjaan` = `["MSN", "KCA"]`

| Langkah | `lama` | `janjiAmbil` | `sisa` |
|---|---|---|---|
| Kode `MSN`: MAKS(0, 4) | 4 | | |
| Kode `KCA`: MAKS(4, 1) | 4 | | |
| Mulai hitung hari | 4 | Rabu | 4 |
| +1 hari | 4 | Kamis | 3 |
| +1 hari | 4 | Jumat | 2 |
| +1 hari | 4 | Sabtu | 1 |
| +1 hari, Minggu dilewati | 4 | Minggu | 1 |
| +1 hari | 4 | Senin | 0 |

Output: `janjiAmbil` = **Senin**.

## 4. Cek sebelum commit

- [ ] Setiap FW di README punya bagian di file ini.
- [ ] Setiap flowchart punya Mulai, Selesai, dan keputusan dengan dua cabang berlabel, serta tampil sebagai gambar di github.com.
- [ ] Nama atribut di pseudocode sama persis dengan model data di `03`.
- [ ] Setiap FW punya minimal 1 kasus tepi, dan ada 1 uji tangan untuk FW paling rumit yang sudah kujalankan sendiri.
- [ ] Langkah dan keputusan di flowchart sama dengan pseudocode-nya (cek diri, supaya kode nanti tidak bingung mengikuti yang mana).

## 5. Isianmu

Semua yang ada di bawah judul ini adalah isianmu, dan hanya bagian ini yang diperiksa dosen. Jangan menghapus judul ini dan jangan menambah bagian baru sesudahnya.

### FW1 · Tiket servis

**Input:** `namaPelanggan` (teks), `noTelepon` (teks), `keluhan` (teks), `tanggalMasuk` (tanggal), `estimasiSelesai` (tanggal).
**Output:** data `TIKET_SERVIS` tersimpan dengan `noTiket` unik; atau pesan galat jika data wajib kosong atau nomor tiket gagal dibuat.

**Flowchart**

```mermaid
flowchart TD
    S(["Mulai"]) --> I["Masukkan namaPelanggan, noTelepon, keluhan, tanggalMasuk, estimasiSelesai"]
    I --> D{"Semua data wajib terisi dan valid?"}
    D -- "Ya" --> A["Buat noTiket unik dan set statusPengerjaan = Menunggu"]
    A --> B["Simpan data TIKET_SERVIS"]
    B --> O["Tampilkan nomor tiket kepada petugas"]
    D -- "Tidak" --> E["Tampilkan galat: Lengkapi data servis dengan benar"]
    O --> X(["Selesai"])
    E --> X
```

**Pseudocode**

```text
BUAT_TIKET_SERVIS(namaPelanggan, noTelepon, keluhan, tanggalMasuk, estimasiSelesai)
  JIKA namaPelanggan kosong ATAU noTelepon kosong ATAU keluhan kosong
     ATAU tanggalMasuk kosong ATAU estimasiSelesai kosong
     ATAU noTelepon bukan format nomor telepon
     ATAU estimasiSelesai lebih awal dari tanggalMasuk MAKA
    KEMBALIKAN galat "Lengkapi data servis dengan benar"
  noTiket ← BUAT_NOMOR_TIKET_UNIK()
  statusPengerjaan ← "Menunggu"
  SIMPAN TIKET_SERVIS(noTiket, namaPelanggan, noTelepon, keluhan,
                      tanggalMasuk, statusPengerjaan, estimasiSelesai)
  KEMBALIKAN noTiket
```

**Kasus tepi**

| ID | Kasus | Hasil yang diharapkan | Sumber aturan |
|---|---|---|---|
| K1 | `noTelepon` atau `keluhan` kosong | Sistem menolak penyimpanan dan menampilkan pesan galat; tiket tidak dibuat. | FW1; data pelanggan dan kerusakan ditanyakan N1, pertanyaan 1. |
| K2 | `estimasiSelesai` lebih awal dari `tanggalMasuk` | Sistem menolak data dan meminta tanggal estimasi diperbaiki. | Aturan validasi rancangan agar estimasi tidak mendahului tanggal masuk. |
| K3 | Nomor tiket yang akan dibuat sudah pernah digunakan | Sistem membuat nomor lain sampai unik; data lama tidak ditimpa. | FW1 dan kebutuhan nomor tiket untuk Bonus. |

### FW2 · Status pengerjaan

**Input:** `noTiket` (teks), `statusPengerjaan` (teks; nilai rancangan: `Menunggu`, `Dikerjakan`, `Selesai`, `Diambil`).
**Output:** status pada tiket diperbarui dan dapat ditampilkan pada halaman pelacakan; atau pesan galat jika tiket tidak ditemukan atau status tidak valid.

**Flowchart**

```mermaid
flowchart TD
    S(["Mulai"]) --> I["Masukkan noTiket dan statusPengerjaan baru"]
    I --> D{"Tiket ditemukan dan status termasuk pilihan yang diizinkan?"}
    D -- "Ya" --> A["Perbarui statusPengerjaan pada TIKET_SERVIS"]
    A --> B["Simpan perubahan status"]
    B --> O["Tampilkan status terbaru"]
    D -- "Tidak" --> E["Tampilkan galat: Tiket tidak ditemukan atau status tidak valid"]
    O --> X(["Selesai"])
    E --> X
```

**Pseudocode**

```text
PERBARUI_STATUS(noTiket, statusPengerjaan)
  daftarStatus ← ["Menunggu", "Dikerjakan", "Selesai", "Diambil"]
  JIKA TIKET_SERVIS dengan noTiket tidak ditemukan
     ATAU statusPengerjaan tidak ada dalam daftarStatus MAKA
    KEMBALIKAN galat "Tiket tidak ditemukan atau status tidak valid"
  TIKET_SERVIS[noTiket].statusPengerjaan ← statusPengerjaan
  SIMPAN perubahan TIKET_SERVIS[noTiket]
  KEMBALIKAN statusPengerjaan
```

**Kasus tepi**

| ID | Kasus | Hasil yang diharapkan | Sumber aturan |
|---|---|---|---|
| K4 | `noTiket` tidak terdaftar | Sistem tidak mengubah data dan menampilkan pesan tiket tidak ditemukan. | FW2 dan Bonus menggunakan nomor tiket sebagai pencarian. |
| K5 | Status diisi selain `Menunggu`, `Dikerjakan`, `Selesai`, atau `Diambil` | Sistem menolak perubahan dan meminta status yang valid. | Pilihan status merupakan aturan rancangan aplikasi. |

**Catatan:** Nama dan urutan status di atas adalah rancangan awal aplikasi, bukan kutipan atau ketentuan yang sudah dikonfirmasi oleh narasumber.

### FW3 · Masa garansi

**Input:** `noTiket` (teks), `tanggalPickup` (tanggal).
**Output:** data `GARANSI_SERVIS` tersimpan dengan `tanggalMulai`, `tanggalAkhir`, dan `durasiHari`; atau pesan galat jika tiket tidak ditemukan atau tanggal pengambilan tidak valid.

**Flowchart**

```mermaid
flowchart TD
    S(["Mulai"]) --> I["Masukkan noTiket dan tanggalPickup"]
    I --> D{"Tiket ditemukan dan tanggalPickup valid?"}
    D -- "Ya" --> A["Set tanggalMulai = tanggalPickup dan durasiHari = 7"]
    A --> B["Hitung tanggalAkhir = tanggalMulai + 7 hari"]
    B --> C["Buat noGaransi unik dan simpan GARANSI_SERVIS"]
    C --> O["Tampilkan informasi masa garansi"]
    D -- "Tidak" --> E["Tampilkan galat: Tiket atau tanggal pengambilan tidak valid"]
    O --> X(["Selesai"])
    E --> X
```

**Pseudocode**

```text
BUAT_GARANSI(noTiket, tanggalPickup)
  JIKA TIKET_SERVIS dengan noTiket tidak ditemukan
     ATAU tanggalPickup kosong
     ATAU tanggalPickup lebih awal dari TIKET_SERVIS[noTiket].tanggalMasuk MAKA
    KEMBALIKAN galat "Tiket atau tanggal pengambilan tidak valid"
  tanggalMulai ← tanggalPickup
  durasiHari ← 7
  tanggalAkhir ← tanggalMulai + durasiHari hari
  noGaransi ← BUAT_NOMOR_GARANSI_UNIK()
  SIMPAN GARANSI_SERVIS(noGaransi, noTiket, tanggalMulai,
                        tanggalAkhir, durasiHari)
  TIKET_SERVIS[noTiket].tanggalPickup ← tanggalPickup
  TIKET_SERVIS[noTiket].statusPengerjaan ← "Diambil"
  KEMBALIKAN (noGaransi, tanggalMulai, tanggalAkhir, durasiHari)
```

**Kasus tepi**

| ID | Kasus | Hasil yang diharapkan | Sumber aturan |
|---|---|---|---|
| K6 | `tanggalPickup` kosong | Sistem tidak membuat data garansi dan menampilkan pesan galat. | FW3; N1, pertanyaan 5 menyebut garansi dihitung sejak pelanggan mengambil HP. |
| K7 | `tanggalPickup` lebih awal dari `tanggalMasuk` | Sistem menolak tanggal pengambilan yang tidak masuk akal. | Aturan validasi rancangan. |
| K8 | Pengambilan terjadi pada akhir bulan atau akhir tahun | Perhitungan tujuh hari kalender tetap menghasilkan tanggal yang benar pada bulan/tahun berikutnya. | Aturan durasi tujuh hari pada rancangan berdasarkan N1, pertanyaan 5. |

**Catatan aturan garansi:** N1 menyebut garansi satu minggu sejak HP diambil. Untuk algoritma awal ini, satu minggu ditafsirkan sebagai tujuh hari kalender dan `tanggalAkhir` dihitung dengan menambahkan tujuh hari pada `tanggalMulai`. Cara menghitung batas hari terakhir perlu dikonfirmasi kepada pemilik sebelum aplikasi digunakan sungguhan.

### Tantangan Bonus · Halaman lacak status pakai nomor tiket

**Input:** `noTiket` (teks).
**Output:** informasi `noTiket`, `statusPengerjaan`, dan `estimasiSelesai` yang boleh dilihat pelanggan; atau pesan bahwa tiket tidak ditemukan.

**Flowchart**

```mermaid
flowchart TD
    S(["Mulai"]) --> I["Pelanggan memasukkan noTiket"]
    I --> D{"Tiket ditemukan?"}
    D -- "Ya" --> A["Ambil statusPengerjaan dan estimasiSelesai"]
    A --> O["Tampilkan informasi status servis"]
    D -- "Tidak" --> E["Tampilkan pesan: Nomor tiket tidak ditemukan"]
    O --> X(["Selesai"])
    E --> X
```

**Pseudocode**

```text
LACAK_TIKET(noTiket)
  JIKA noTiket kosong MAKA
    KEMBALIKAN galat "Masukkan nomor tiket"
  JIKA TIKET_SERVIS dengan noTiket tidak ditemukan MAKA
    KEMBALIKAN galat "Nomor tiket tidak ditemukan"
  KEMBALIKAN (noTiket, TIKET_SERVIS[noTiket].statusPengerjaan,
              TIKET_SERVIS[noTiket].estimasiSelesai)
```

**Kasus tepi**

| ID | Kasus | Hasil yang diharapkan | Sumber aturan |
|---|---|---|---|
| K9 | Pelanggan memasukkan nomor tiket kosong atau salah | Sistem menampilkan pesan yang sesuai dan tidak menampilkan data tiket lain. | Bonus: pelacakan memakai nomor tiket. |

### Uji tangan: FW2 · Status pengerjaan

FW2 dipilih untuk uji tangan karena perubahan status menjadi informasi utama yang akan dibaca pelanggan melalui fitur Bonus.

Input yang dicoba:
- `noTiket` = `SRV-0001`
- Data tiket sudah ada dan memiliki `statusPengerjaan` = `Menunggu`
- Status baru = `Dikerjakan`

| Langkah | Pemeriksaan/proses | Hasil |
|---|---|---|
| 1 | Terima `noTiket` dan status baru | `SRV-0001`, `Dikerjakan` |
| 2 | Cari `SRV-0001` pada `TIKET_SERVIS` | Tiket ditemukan |
| 3 | Periksa apakah `Dikerjakan` ada dalam `daftarStatus` | Ya |
| 4 | Ubah `statusPengerjaan` pada tiket | `Dikerjakan` |
| 5 | Simpan perubahan | Data tiket tersimpan |
| 6 | Kembalikan hasil | `Dikerjakan` |

Output: status tiket `SRV-0001` berhasil diperbarui dari `Menunggu` menjadi `Dikerjakan`.

**Catatan uji tangan:** Contoh nomor tiket dan status di atas adalah data simulasi untuk menguji langkah algoritma, bukan transaksi nyata dari narasumber.
