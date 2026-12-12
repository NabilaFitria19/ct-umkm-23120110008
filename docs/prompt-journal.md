# AI Prompt Journal

**Minggu:** sepanjang proyek, dari kickoff sampai PAS · **Dinilai di:** PTS, kriteria *AI Prompt Journal* (30 poin) dan PAS, kriteria *AI Prompt Journal lanjutan* (15 poin)

> [!TIP]
> **Pilar CT yang dilatih: Evaluation**, ditambah pilar apa pun yang sedang kamu kerjakan saat bertanya ke AI. AI boleh dipakai sebebasnya. Nilaimu datang dari **menemukan dan membuktikan** kesalahannya, bukan dari seberapa sering kamu bertanya.

## 1. Yang harus ada

**Sampai PTS (rilis `v-pts`)**

- [ ] **Minimal 5 entri**, termasuk **minimal 3 kesalahan AI** yang ditemukan dan dikoreksi dengan bukti (aturannya di bawah).

**Sampai PAS (rilis `v-pas`)**

- [ ] **Minimal 3 entri baru** setelah rilis `v-pts`, termasuk **minimal 1 kesalahan AI baru** yang ditemukan dan dikoreksi dengan bukti.

**Setiap entri** memuat tujuh bagian ini, dengan urutan ini: **Tanggal · Tujuan · Prompt · Ringkasan jawaban AI · Penilaian saya · Koreksi & alasan · Pilar CT.**

**Satu entri dihitung sebagai "kesalahan AI dikoreksi"** kalau memenuhi ketiganya:

1. Penilaian saya: `salah` atau `kurang`.
2. Koreksi & alasan menulis **jawaban yang benar** dan **bukti pemeriksaan** yang bisa diulang orang lain: output kode yang kamu jalankan, kode baris data dari `01` (misalnya T05), uji tangan, atau jawaban narasumber.
3. Koreksi itu **dipakai**: sebut file atau commit tempat hasil koreksinya ada.

Penilaian `salah` atau `kurang` tanpa bukti tidak dihitung sebagai kesalahan AI. Dosen boleh menanyakan entri mana pun saat tanya jawab PAS, jadi tulis hanya yang benar-benar kamu alami dan pahami.

Anjuran (tidak dinilai sebagai minimum): sebarkan entri PTS ke minimal 3 pilar CT berbeda, supaya AI dipakai di setiap tahap blueprint, bukan hanya untuk kode.

## 2. Cara mengerjakan

1. **Tulis entri saat itu juga**, bukan di akhir minggu. Prompt dan jawabannya cepat terlupa.
2. **Salin prompt persis** seperti yang kamu kirim. Sebut nama tool AI-nya di awal. Prompt yang sangat panjang boleh dipotong dengan `[...]`, asal bagian pentingnya tetap ada.
3. **Ringkas jawaban AI** dengan kalimatmu sendiri, maksimal 5 kalimat. Kode boleh ditempel kalau pendek.
4. **Periksa sebelum menilai.** Jalankan kodenya, hitung ulang dari datamu, atau telusuri pseudocode-nya dengan satu contoh. Jangan menilai `benar` hanya karena jawabannya terdengar meyakinkan.
5. **Pilih satu pilar CT** yang paling dilatih di entri itu: Decomposition, Pattern Recognition, Abstraction, Algorithm Design, atau Evaluation.
6. Isi tabel rekap di bagian 5 setiap kali menambah entri.

Kesalahan AI yang sering ditemukan mahasiswa:

- Salah menghitung dari tabel yang ditempel ("7 dari 20", padahal 5).
- Mengarang jawaban narasumber atau data yang terdengar masuk akal.
- Flowchart dengan keputusan yang hanya punya satu cabang, atau cabang tanpa label.
- Memakai nama atribut yang tidak ada di model datamu.
- Kode yang lulus untuk contoh biasa tetapi gagal di kasus tepi: input kosong, data dihapus, hari libur.
- Menyebut sumber atau angka statistik yang tidak bisa dicek.

## 3. Contoh pengisian

> [!NOTE]
> Kasus netral **Servis Jam Tangan Pak Darto**. **Data fiktif untuk keperluan pembelajaran.** Contoh ini adalah satu entri fase PTS. Kesalahan AI-nya halus: kodenya berjalan tanpa error dan lulus untuk contoh biasa.

### J03 · Nomor tiket otomatis untuk FW1

**Tanggal:** `<tanggal sesi kerja>`, minggu PTS−1

**Tujuan:** Mendapatkan cara membuat nomor tiket berikutnya untuk FW1, lalu menuliskannya di pseudocode FW1.

**Prompt:**

> (tool AI: `<nama tool>`) Saya membuat aplikasi tiket servis jam untuk kios kecil. Data tiket disimpan di localStorage sebagai array objek dengan atribut noTiket, panggilan, ciriJam. Buatkan fungsi JavaScript buatNoTiket(daftarTiket) yang menghasilkan nomor tiket berikutnya dengan format D-001, D-002, dan seterusnya. Nomor tiket tidak boleh dipakai ulang.

**Ringkasan jawaban AI:** AI memberi fungsi yang mengambil panjang daftar tiket, menambah 1, lalu menambahkan nol di depan. Menurut AI, nomornya "selalu bertambah sehingga tidak akan dipakai ulang".

```js
function buatNoTiket(daftarTiket) {
  const urut = daftarTiket.length + 1;
  return "D-" + String(urut).padStart(3, "0");
}
```

**Penilaian saya:** salah

**Koreksi & alasan:**

Nomor hanya bertambah selama tidak ada tiket yang dihapus. Saya menyalin fungsi dari AI ke file `uji-tiket.js`, menambahkan tiga baris di bawah ini (satu tiket dihapus), lalu menjalankan `node uji-tiket.js`:

```js
let daftar = [{ noTiket: "D-001" }, { noTiket: "D-002" }, { noTiket: "D-003" }];
daftar = daftar.filter((t) => t.noTiket !== "D-002"); // D-002 dihapus (salah input)
console.log(buatNoTiket(daftar)); // nomor baru
```

Output: `D-003`. Nomor itu sudah dipakai jam lain. Di kios, label kertas D-003 masih terikat di jam lama, jadi dua jam berlabel sama: persis masalah jam tertukar di pola P3.

Ada dua cara memperbaiki, dan masing-masing sendirian masih bolong:

- "Nomor terbesar di data + 1": kalau tiket terakhir (D-003) yang dihapus, nomor D-003 keluar lagi.
- Penghitung `nomorTerakhir` yang hanya naik: kalau cadangan JSON diimpor di HP lain, penghitung di HP itu masih 0, jadi nomor D-001 keluar lagi padahal sudah ada di data.

Koreksinya memakai keduanya: nomor baru = yang terbesar di antara `nomorTerakhir` dan nomor di data, ditambah 1. `nomorTerakhir` disimpan di koleksi data yang sama (misalnya koleksi `pengaturan`), supaya ikut terekspor. Saya menjalankan `node koreksi-tiket.js`:

```js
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
```

Output: `semua uji lulus`. Keempat uji mewakili hapus di tengah, hapus tiket terakhir, impor di HP lain, dan nomor di atas 999. Koreksi ini dipakai di pseudocode FW1 (`04-algorithm.md`) dan menjadi kasus uji U01 di `05-testing.md`.

**Pilar CT:** Evaluation

## 4. Cek sebelum commit

- [ ] Setiap entri punya ketujuh bagian, dengan prompt yang disalin persis.
- [ ] Setiap penilaian `salah` atau `kurang` punya bukti pemeriksaan yang bisa diulang dan menyebut file atau commit tempat koreksinya dipakai.
- [ ] Tabel rekap sesuai dengan isi entri.
- [ ] Menjelang PTS: minimal 5 entri, termasuk 3 kesalahan AI dikoreksi. Menjelang PAS: minimal 3 entri baru, termasuk 1 kesalahan AI baru.

## 5. Isianmu

Semua yang ada di bawah judul ini adalah isianmu, dan hanya bagian ini yang diperiksa dosen. Jangan menghapus judul ini dan jangan menambah bagian baru sesudahnya.

### Rekap

| Fase | Jumlah entri | Kesalahan AI dikoreksi (kode entri) | Pilar CT yang tercakup |
|---|---|---|---|
| PTS | `5` | `J01, J02, J03, J04, J05` | `Evaluation, Decomposition, Pattern Recognition, Abstraction, Algorithm Design` |
| PAS | `0 (diisi setelah rilis v-pts)` | `-` | `-` |

### Fase PTS

Salin blok di bawah ini untuk setiap entri. Nomori berurutan (J01, J02, dan seterusnya) dan lanjutkan nomornya di fase PAS.

#### J01 · `Kasus No. 23 dikira milik orang lain`

**Tanggal:** `25 November 2026`, minggu `PTS−4`

**Tujuan:** `Mengisi tabel nomor kasus, jenis UMKM, masalah, dan bonus di README bagian 2.`

**Prompt:**

> (tool AI: `Claude`) `Nomor kasus 23 | UMKM Depot air isi ulang | Antar galon ke pelanggan langganan tidak efisien | Pemilik, karyawan antar, dan pelanggan depot rugi waktu dan kepastian setiap hari saat pesanan galon masuk lewat chat dan diantar langsung tanpa diatur, sehingga bisa terlewat dan melebihi muatan motor | Urutkan rute antar (algoritma nearest neighbor sederhana)`

**Ringkasan jawaban AI:** `AI mengisi tabel dengan data No. 23 dari spreadsheet. AI juga menyatakan bahwa No. 23 sudah terisi atas nama orang lain di kolom Regular, sehingga saya disarankan memilih kasus lain atau bertanya ke dosen.`

**Penilaian saya:** `salah`

**Koreksi & alasan:** `Saya membuka spreadsheet dan melihat baris No. 23. NIM di kolom Regular Class pada baris itu adalah 23120110008, sama dengan NIM saya dan nama repo `ct-umkm-23120110008`. Jadi baris itu adalah pendaftaran saya sendiri. Jawaban yang benar: No. 23 tetap kasus saya, tidak perlu pindah kasus. Koreksi ini dipakai di `README.md` bagian 2 (Nomor kasus: 23).`

**Pilar CT:** `Evaluation`

#### J02 · Akar pohon masalah memuat "bensin"

**Tanggal:** `27 November 2026`, minggu `PTS−4?`

**Tujuan:** Mendapat kerangka pohon masalah untuk `02-decomposition.md`.

**Prompt:**

> (tool AI: Claude) tugas yang perlu saya kumpulkan adalah seperti di gambar yang saya berikan. coba kamu bantu saya agar bisa segera saya kerjakan supaya sesuai dengan perintah

**Ringkasan jawaban AI:** AI menyusun urutan pengerjaan file `docs/` dan contoh pohon masalah. Akar pohonnya berbunyi bahwa pemilik depot dan kurir rugi waktu dan bensin saat antar galon.

**Penilaian saya:** salah

**Koreksi & alasan:**
Saya mencari kata "bensin" di jawaban N1, N2, dan N3 pada `01-data-lapangan.md` dengan Ctrl+F. Hasilnya 0 dari 3 narasumber, jadi kata itu karangan AI yang terdengar masuk akal. Jawaban yang benar: akar pohon hanya memuat hal yang terbukti di data, yaitu rugi waktu dan kepastian karena pesanan masuk lewat chat dan diantar tanpa diatur. Koreksi dipakai di `02-decomposition.md` (akar pohon) dan `README.md` bagian 2 (baris "kalimatku").

**Pilar CT:** `Decomposition`

#### J03 · N3-P3 salah dipakai sebagai bukti temuan

**Tanggal:** `28 November 2026`, minggu `PTS−4`

**Tujuan:** Menulis tiga temuan awal beserta kode bukti di `01-data-lapangan.md`.

**Prompt:**

> (tool AI: Claude) 5.4 Temuan awal | Kode | Temuan | Bukti | |---|---|---| | TA1 | `Motor hanya muat sekitar 6 galon, sedangkan pesanan warung sekitar 15 galon, sehingga satu pesanan warung diantar bolak-balik 3 kali (6, 6, dan 3 galon).` | `N1-P1, N2-P2` | | TA2 | `Pesanan masuk lewat chat WhatsApp pemilik lalu diteruskan manual ke karyawan, sehingga bisa terlewat dan pelanggan menunggu tanpa kepastian.` | `N1-P2, N1-P3, N2-P5, N3-P1, N3-P2` | | TA3 | `Pesanan diantar sesuai urutan masuk tanpa dikumpulkan per area, sehingga karyawan beberapa kali kembali ke area yang sama.` | `N1-P5, N2-P2, N3-P4` |

**Ringkasan jawaban AI:** AI menulis tiga temuan: motor hanya muat sekitar 6 galon, pesanan lewat chat bisa terlewat saat diteruskan, dan pesanan diantar menurut urutan masuk. Untuk temuan kedua, AI memasukkan N3-P3 sebagai salah satu bukti.

**Penilaian saya:** salah

**Koreksi & alasan:**
Saya membaca ulang jawaban asli N3-P3: pelanggan pernah kehabisan air terutama "kalau pas lupa nge-chat dari awal dan ngiranya bakal cepat sampai kayak biasanya". Isinya tentang pelanggan yang lupa memesan, bukan pesanan yang terlewat saat diteruskan pemilik, jadi tidak membuktikan temuan kedua. Jawaban yang benar: bukti TA2 adalah N1-P2, N1-P3, N2-P5, N3-P1, dan N3-P2 (N3-P3 dikeluarkan). Koreksi dipakai di `01-data-lapangan.md` (tabel temuan awal) dan `03-pattern-abstraction.md` (pola P3).

**Pilar CT:** `Pattern Recognition`

#### J04 · Atribut jarakKm tidak cukup untuk nearest neighbor

**Tanggal:** `28 November 2026`, minggu `PTS−4`

**Tujuan:** Menentukan atribut Pelanggan untuk Tantangan Bonus (urutkan rute antar dengan nearest neighbor).

**Prompt:**

> (tool AI: Claude) saya sudah bertanya kepada pemilik Az-Zam Water. berikut adalah jawaban dari pertanyaan yang kemarin kamu buat: 1. sistem antar galon yang cukup boros waktu, 2. Kurir sering salah alamat 3. Pesanan sering tertukar, 4. Banyak memakan waktu dan kurang efisien, 5. biasanya urutan antar pesanan adalah siapa yang duluan memesan. jadi sistem pengantarannya adalah pesan langsung antar

**Ringkasan jawaban AI:** AI mencatat jawaban pemilik dengan kode N1-P1 sampai N1-P5 dan menyimpulkan kapasitas motor sebagai temuan penting. AI menyarankan atribut `jarakKm` pada Pelanggan untuk Bonus nearest neighbor.

**Penilaian saya:** salah

**Koreksi & alasan:**
Nearest neighbor perlu jarak antarpelanggan, bukan hanya jarak ke depot. Contohnya depot (0, 0), pelanggan A (2, 0), dan pelanggan B (−2, 0). Keduanya berjarak 2 dari depot, tetapi A ke B berjarak 4. Saya menjalankan `node uji-jarak.js`:

```js
const jarak = (a, b) => Math.hypot(a.x - b.x, a.y - b.y);
console.log(jarak({ x: 2, y: 0 }, { x: -2, y: 0 }));
```

Output: `4`. Jawaban yang benar: simpan koordinat `x` dan `y` per pelanggan, lalu hitung jarak dari keduanya. Koreksi dipakai di `03-pattern-abstraction.md` (atribut `x` dan `y` di PELANGGAN) dan `04-algorithm.md`.

**Pilar CT:** `Abstraction`

#### J05 · Perulangan pecah trip tidak berhenti jika kapasitas 0

**Tanggal:** `29 November 2026`, minggu `PTS−4`

**Tujuan:** Menulis flowchart dan pseudocode FW1 sampai FW3 di `04-algorithm.md`.

**Prompt:**

> (tool AI: Claude) buatkan Algorithm Design: Flowchart dan Pseudocode per Fitur Wajib

**Ringkasan jawaban AI:** AI menulis flowchart Mermaid, pseudocode, dan kasus tepi FW1 sampai FW3, ditambah uji tangan FW2. FW2 memecah pesanan menjadi trip dengan `kapasitasTrip` = 6, misalnya 15 galon menjadi [6, 6, 3]. Untuk contoh biasa hasilnya benar.

**Penilaian saya:** kurang

**Koreksi & alasan:**
Pseudocode FW2 tidak menolak `kapasitasTrip` ≤ 0. Kalau nilainya 0, `muat` selalu 0, `sisa` tidak berkurang, dan SELAMA tidak pernah berhenti. Saya menjalankan `node uji-trip.js` (dengan batas 100 putaran supaya tidak menggantung):

```js
function pecahTrip(jumlahGalon, kapasitasTrip) {
  const trip = [];
  let sisa = jumlahGalon, putaran = 0;
  while (sisa > 0 && putaran < 100) {
    const muat = Math.min(kapasitasTrip, sisa);
    trip.push(muat);
    sisa -= muat;
    putaran++;
  }
  return { putaran, jumlahTrip: trip.length };
}
console.log(pecahTrip(15, 0));
```

Output: `{ putaran: 100, jumlahTrip: 100 }`. Tanpa batas 100 perulangannya tak berujung. Jawaban yang benar: tolak `kapasitasTrip` ≤ 0 dengan galat di awal. Koreksi dipakai di `04-algorithm.md`: keputusan baru di flowchart FW2, dua baris di pseudocode, dan kasus tepi K7.

**Pilar CT:** `Algorithm Design`



### Fase PAS

Entri setelah rilis `v-pts` ditulis di sini, dengan format yang sama.
