AI Prompt Journal
Minggu: sepanjang proyek, dari kickoff sampai PAS · Dinilai di: PTS, kriteria AI Prompt Journal (30 poin) dan PAS, kriteria AI Prompt Journal lanjutan (15 poin)
[!TIP]
Pilar CT yang dilatih: Evaluation, ditambah pilar apa pun yang sedang kamu kerjakan saat bertanya ke AI. AI boleh dipakai sebebasnya. Nilaimu datang dari menemukan dan membuktikan kesalahannya, bukan dari seberapa sering kamu bertanya.

1. Yang harus ada
Sampai PTS (rilis v-pts)
- [ ] Minimal 5 entri, termasuk minimal 3 kesalahan AI yang ditemukan dan dikoreksi dengan bukti (aturannya di bawah).
Sampai PAS (rilis v-pas)
- [ ] Minimal 3 entri baru setelah rilis v-pts, termasuk minimal 1 kesalahan AI baru yang ditemukan dan dikoreksi dengan bukti.
Setiap entri memuat tujuh bagian ini, dengan urutan ini: Tanggal · Tujuan · Prompt · Ringkasan jawaban AI · Penilaian saya · Koreksi & alasan · Pilar CT.

Satu entri dihitung sebagai "kesalahan AI dikoreksi" kalau memenuhi ketiganya:
1. Penilaian saya: salah atau kurang.
2. Koreksi & alasan menulis jawaban yang benar dan bukti pemeriksaan yang bisa diulang orang lain: output kode yang kamu jalankan, kode baris data dari 01 (misalnya T05), uji tangan, atau jawaban narasumber.
3. Koreksi itu dipakai: sebut file atau commit tempat hasil koreksinya ada.
Penilaian salah atau kurang tanpa bukti tidak dihitung sebagai kesalahan AI. Dosen boleh menanyakan entri mana pun saat tanya jawab PAS, jadi tulis hanya yang benar-benar kamu alami dan pahami.

Anjuran (tidak dinilai sebagai minimum): sebarkan entri PTS ke minimal 3 pilar CT berbeda, supaya AI dipakai di setiap tahap blueprint, bukan hanya untuk kode.
2. Cara mengerjakan
1. Tulis entri saat itu juga, bukan di akhir minggu. Prompt dan jawabannya cepat terlupa.
2. Salin prompt persis seperti yang kamu kirim. Sebut nama tool AI-nya di awal. Prompt yang sangat panjang boleh dipotong dengan [...], asal bagian pentingnya tetap ada.
3. Ringkas jawaban AI dengan kalimatmu sendiri, maksimal 5 kalimat. Kode boleh ditempel kalau pendek.
4. Periksa sebelum menilai. Jalankan kodenya, hitung ulang dari datamu, atau telusuri pseudocode-nya dengan satu contoh. Jangan menilai benar hanya karena jawabannya terdengar meyakinkan.
5. Pilih satu pilar CT yang paling dilatih di entri itu: Decomposition, Pattern Recognition, Abstraction, Algorithm Design, atau Evaluation.
6. Isi tabel rekap di bagian 5 setiap kali menambah entri.
Kesalahan AI yang sering ditemukan mahasiswa:
- Salah menghitung dari tabel yang ditempel ("7 dari 20", padahal 5).
- Mengarang jawaban narasumber atau data yang terdengar masuk akal.
- Flowchart dengan keputusan yang hanya punya satu cabang, atau cabang tanpa label.
- Memakai nama atribut yang tidak ada di model datamu.
- Kode yang lulus untuk contoh biasa tetapi gagal di kasus tepi: input kosong, data dihapus, hari libur.
- Menyebut sumber atau angka statistik yang tidak bisa dicek.
3. Contoh pengisian
[!NOTE]
Kasus netral Servis Jam Tangan Pak Darto. Data fiktif untuk keperluan pembelajaran. Contoh ini adalah satu entri fase PTS. Kesalahan AI-nya halus: kodenya berjalan tanpa error dan lulus untuk contoh biasa.

J03 · Nomor tiket otomatis untuk FW1
Tanggal: <tanggal sesi kerja>, minggu PTS−1

Tujuan: Mendapatkan cara membuat nomor tiket berikutnya untuk FW1, lalu menuliskannya di pseudocode FW1.

Prompt:
(tool AI: <nama tool>) Saya membuat aplikasi tiket servis jam untuk kios kecil. Data tiket disimpan di localStorage sebagai array objek dengan atribut noTiket, panggilan, ciriJam. Buatkan fungsi JavaScript buatNoTiket(daftarTiket) yang menghasilkan nomor tiket berikutnya dengan format D-001, D-002, dan seterusnya. Nomor tiket tidak boleh dipakai ulang.

Ringkasan jawaban AI: AI memberi fungsi yang mengambil panjang daftar tiket, menambah 1, lalu menambahkan nol di depan. Menurut AI, nomornya "selalu bertambah sehingga tidak akan dipakai ulang".
function buatNoTiket(daftarTiket) {
  const urut = daftarTiket.length + 1;
  return "D-" + String(urut).padStart(3, "0");
}
Penilaian saya: salah

Koreksi & alasan:

Nomor hanya bertambah selama tidak ada tiket yang dihapus. Saya menyalin fungsi dari AI ke file uji-tiket.js, menambahkan tiga baris di bawah ini (satu tiket dihapus), lalu menjalankan node uji-tiket.js:
let daftar = [{ noTiket: "D-001" }, { noTiket: "D-002" }, { noTiket: "D-003" }];
daftar = daftar.filter((t) => t.noTiket !== "D-002"); // D-002 dihapus (salah input)
console.log(buatNoTiket(daftar)); // nomor baru
Output: D-003. Nomor itu sudah dipakai jam lain. Di kios, label kertas D-003 masih terikat di jam lama, jadi dua jam berlabel sama: persis masalah jam tertukar di pola P3.

Ada dua cara memperbaiki, dan masing-masing sendirian masih bolong:
- "Nomor terbesar di data + 1": kalau tiket terakhir (D-003) yang dihapus, nomor D-003 keluar lagi.
- Penghitung nomorTerakhir yang hanya naik: kalau cadangan JSON diimpor di HP lain, penghitung di HP itu masih 0, jadi nomor D-001 keluar lagi padahal sudah ada di data.
Koreksinya memakai keduanya: nomor baru = yang terbesar di antara nomorTerakhir dan nomor di data, ditambah 1. nomorTerakhir disimpan di koleksi data yang sama (misalnya koleksi pengaturan), supaya ikut terekspor. Saya menjalankan node koreksi-tiket.js:
const assert = require("node:assert");

// Versi koreksi: lanjut dari yang terbesar di antara penghitung dan nomor yang ada di data
function nomorDari(noTiket) {
  return Number(noTiket.slice(2)); // "D-017" menjadi 17
}

function buatNoTiket(daftarTiket, nomorTerakhir) {
  let terbesar = nomorTerakhir;
  for (const t of daftarTiket) {
    terbesar = Math.max(terbesar, nomorDari(t.noTiket));
  }
  const urut = terbesar + 1;
  return { noTiket: "D-" + String(urut).padStart(3, "0"), nomorTerakhir: urut };
}

const tiga = [{ noTiket: "D-001" }, { noTiket: "D-002" }, { noTiket: "D-003" }];

// 1. D-002 dihapus
let daftar = tiga.filter((t) => t.noTiket !== "D-002");
assert.strictEqual(buatNoTiket(daftar, 3).noTiket, "D-004");

// 2. Tiket terakhir (D-003) dihapus: nomor D-003 tidak boleh keluar lagi
daftar = tiga.filter((t) => t.noTiket !== "D-003");
assert.strictEqual(buatNoTiket(daftar, 3).noTiket, "D-004");

// 3. Cadangan diimpor di HP lain: penghitung di HP itu masih 0
assert.strictEqual(buatNoTiket(tiga, 0).noTiket, "D-004");

// 4. Lewat 999
assert.strictEqual(buatNoTiket([{ noTiket: "D-999" }], 999).noTiket, "D-1000");
assert.strictEqual(buatNoTiket([{ noTiket: "D-1000" }], 0).noTiket, "D-1001");

console.log("semua uji lulus");
Output: semua uji lulus. Keempat uji mewakili hapus di tengah, hapus tiket terakhir, impor di HP lain, dan nomor di atas 999. Koreksi ini dipakai di pseudocode FW1 (04-algorithm.md) dan menjadi kasus uji U01 di 05-testing.md.

Pilar CT: Evaluation
4. Cek sebelum commit
- [ ] Setiap entri punya ketujuh bagian, dengan prompt yang disalin persis.
- [ ] Setiap penilaian salah atau kurang punya bukti pemeriksaan yang bisa diulang dan menyebut file atau commit tempat koreksinya dipakai.
- [ ] Tabel rekap sesuai dengan isi entri.
- [ ] Menjelang PTS: minimal 5 entri, termasuk 3 kesalahan AI dikoreksi. Menjelang PAS: minimal 3 entri baru, termasuk 1 kesalahan AI baru.
5. Isianmu
Semua yang ada di bawah judul ini adalah isianmu, dan hanya bagian ini yang diperiksa dosen. Jangan menghapus judul ini dan jangan menambah bagian baru sesudahnya.
Rekap
Fase	Jumlah entri	Kesalahan AI dikoreksi (kode entri)	Pilar CT yang tercakup
PTS	5	J01, J03, J05	Pattern Recognition, Abstraction, Evaluation
PAS	0	Belum ada	Belum ada


Catatan: Lima entri berikut disusun dari percakapan proyek pada 12 Desember 2026. Prompt singkat seperti “lalu” atau “okee lanjur” ditulis sesuai pesan yang benar-benar dikirim. Periksa kembali tiap entri dan pastikan lo memahami bukti serta koreksinya sebelum mengumpulkan.
Fase PTS
J01 · Penyelarasan kode bukti antar dokumen
Tanggal: 12 Desember 2026, fase PTS

Tujuan: Menyusun pohon masalah untuk kasus Servis HP dan memastikan cabang-cabangnya didukung bukti dari 01-data-lapangan.md.

Prompt:
(tool AI: ChatGPT) lalu selanjutnya

Ringkasan jawaban AI: AI menyusun 02-decomposition.md dan merujuk bukti sebagai N1-J1 sampai N1-J5. Pola kode tersebut tidak sama dengan rujukan yang benar-benar tertulis di 01-data-lapangan.md, yaitu “N1, pertanyaan 1” sampai “N1, pertanyaan 5”.

Penilaian saya: salah

Koreksi & alasan: Saya mencocokkan kode bukti di 02, 03, dan 04 dengan bagian 5.3 pada 01. Saat dicari di 01, kode N1-J1 sampai N1-J5 tidak ditemukan; yang tersedia adalah rujukan berdasarkan nomor pertanyaan. Karena itu, rujukan pada dokumen 02, 03, dan 04 diubah menjadi N1, pertanyaan 1 sampai N1, pertanyaan 5. Pemeriksaan dapat diulang dengan Ctrl+F pada masing-masing file. Koreksi dipakai pada docs/02-decomposition.md, docs/03-pattern-abstraction.md, dan docs/04-algorithm.md.

Pilar CT: Evaluation

Catatan verifikasi J01: Entri ini hanya boleh dihitung sebagai kesalahan AI apabila versi awal 02-decomposition.md yang memuat kode N1-J1 sampai N1-J5 memang pernah dibuat dan dapat ditunjukkan (misalnya dari file unduhan lama atau riwayat perubahan). Versi dokumen yang sekarang sudah memakai rujukan N1, pertanyaan 1 sampai N1, pertanyaan 5. Jika versi awal yang salah tidak dapat dibuktikan, jangan klaim J01 sebagai kesalahan AI yang sudah terbukti.
J02 · Menyusun pola dan model data awal
Tanggal: 12 Desember 2026, fase PTS

Tujuan: Menyusun tiga pola awal dari wawancara dan membuat model data untuk tiket servis serta garansi.

Prompt:
(tool AI: ChatGPT) okee lanjur

Ringkasan jawaban AI: AI menyusun tiga pola dengan penyebut 1 dari 1, lalu membuat dua entitas, yaitu TIKET_SERVIS dan GARANSI_SERVIS. Dokumen menyebut secara jelas bahwa pola tersebut masih temuan awal dari satu narasumber dan belum tervalidasi dari tiga narasumber.

Penilaian saya: benar

Koreksi & alasan: Saya mencocokkan setiap pola dengan jawaban N1 pada 01-data-lapangan.md. Penyebut 1 dari 1 dipakai karena baru satu orang yang diwawancarai, bukan karena data tiga narasumber sudah tersedia. Pola tetap diberi batasan sebagai temuan awal. Model data awal digunakan pada docs/03-pattern-abstraction.md; atribut yang ada di dalamnya menjadi acuan nama atribut pada algoritma.

Pilar CT: Pattern Recognition
J03 · Memisahkan refleksi pribadi dari ringkasan AI
Tanggal: 12 Desember 2026, fase PTS

Tujuan: Menyiapkan bagian refleksi proyek untuk dilengkapi setelah implementasi dan pengujian.

Prompt:
(tool AI: ChatGPT) lalu

Ringkasan jawaban AI: AI membuat draf 06-refleksi.md dengan kalimat refleksi dan rencana pribadi berdasarkan pembahasan sebelumnya. Sebagian kalimat itu bukan pengalaman atau jawaban yang saya nyatakan sendiri.

Penilaian saya: kurang

Koreksi & alasan: Saya menilai isi refleksi tersebut belum bisa dianggap sebagai jawaban pribadi saya. Bukti pemeriksaannya adalah tanggapan saya setelah membaca draf: “ini tuh bukan jawaban gua ya,? hanya mengulang ya dari yg sebelumnya?” Saya menjelaskan bahwa isi tersebut hanya mengulang pembahasan sebelumnya, bukan refleksi pribadi saya. Karena itu dokumen docs/06-refleksi.md dipertahankan sebagai draf/lembar kerja dan tidak dianggap sebagai refleksi final. Refleksi pribadi akan saya lengkapi setelah mengalami implementasi dan pengujian, berdasarkan kejadian yang benar-benar saya alami.

Pilar CT: Evaluation
J04 · Menyusun rencana uji tanpa mengarang hasil
Tanggal: 12 Desember 2026, fase PTS

Tujuan: Menyiapkan kasus uji untuk FW1, FW2, FW3, dan fitur bonus yang akan dijalankan setelah aplikasi tersedia.

Prompt:
(tool AI: ChatGPT) lalu

Ringkasan jawaban AI: AI menyusun delapan skenario uji yang mencakup alur normal dan kasus tepi. Hasil aktual dan status setiap skenario ditulis Belum diuji, karena aplikasi belum dijalankan.

Penilaian saya: benar

Koreksi & alasan: Saya memeriksa tabel pada docs/05-testing.md dan memastikan AI tidak mengklaim hasil aktual, kelulusan, atau pengujian live yang belum dilakukan. Semua hasil aktual tetap Belum diuji sampai saya menjalankan aplikasi. File tersebut dipakai sebagai rencana pengujian untuk tahap PAS, bukan sebagai bukti bahwa aplikasi sudah lulus.

Pilar CT: Evaluation
J05 · Memastikan identitas proyek pada README
Tanggal: 12 Desember 2026, fase PTS

Tujuan: Memastikan README memakai kasus yang benar setelah proyek dipindahkan ke kasus 26 Servis HP.

Prompt:
(tool AI: ChatGPT) pastikan di readmi sudah bukan kopi lagi ya, melaninkan servis hp

Ringkasan jawaban AI: Versi README sebelumnya masih membawa informasi dari contoh/kasus Kedai Kopi dan fitur menu digital. AI sempat membuat revisi yang belum membersihkan seluruh sisa fitur contoh, sehingga saya meminta pemeriksaan ulang.

Penilaian saya: salah

Koreksi & alasan: Saya mencocokkan kembali README dengan bank kasus yang dipilih, yaitu kasus nomor 26, jenis UMKM Servis HP, masalah pelanggan tidak mengetahui status perbaikan HP, tiga fitur wajib Tiket servis, Status pengerjaan, Masa garansi, serta Bonus halaman lacak status dengan nomor tiket. Versi koreksi README_Servis_HP.md diperiksa dengan pencarian kata Kopi, Kedai, dan nama fitur contoh lama; tidak ditemukan lagi. Koreksi dipakai pada README.md di repository.

Pilar CT: Abstraction
Fase PAS
Belum ada entri PAS. Tambahkan minimal tiga entri baru setelah rilis v-pts, termasuk minimal satu kesalahan AI baru yang ditemukan dan dikoreksi dengan bukti.