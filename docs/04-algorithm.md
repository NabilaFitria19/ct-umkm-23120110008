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

Salin blok FW di bawah ini sekali untuk setiap FW. Nomori kasus tepi berurutan di seluruh file (K1, K2, dan seterusnya). Uji tangan ditulis sekali saja, di bagian paling bawah.

### FW1 · `<isi: nama fitur>`

**Input:** `nama` (teks), `jenis` (teks: `rumah` atau `warung`), `x` (angka), `y` (angka), dan `daftarPelanggan`
**Output:** `satu PELANGGAN baru dengan `id` otomatis, atau pesan galat.`

**Flowchart**

```mermaid
flowchart TD
    S(["Mulai"]) --> A["Baca nama, jenis, x, y"]
    A --> D1{"nama kosong?"}
    D1 -- "Ya" --> E1["Tampilkan galat: Nama wajib diisi"]
    D1 -- "Tidak" --> D2{"jenis adalah rumah atau warung?"}
    D2 -- "Tidak" --> E2["Tampilkan galat: Jenis tidak dikenal"]
    D2 -- "Ya" --> D3{"x dan y keduanya angka?"}
    D3 -- "Tidak" --> E3["Tampilkan galat: Koordinat harus angka"]
    D3 -- "Ya" --> B["id dibuat dari nomor urut berikutnya, simpan PELANGGAN"]
    B --> C["Tampilkan: Pelanggan tersimpan"]
    E1 --> F(["Selesai"])
    E2 --> F
    E3 --> F
    C --> F
```

**Pseudocode**

```text
TAMBAH_PELANGGAN(nama, jenis, x, y, daftarPelanggan)
  JIKA nama kosong MAKA
    KEMBALIKAN galat "Nama wajib diisi"
  JIKA jenis bukan "rumah" dan jenis bukan "warung" MAKA
    KEMBALIKAN galat "Jenis tidak dikenal"
  JIKA x bukan angka atau y bukan angka MAKA
    KEMBALIKAN galat "Koordinat harus angka"
  id ← "P" + DUA_DIGIT(jumlah daftarPelanggan + 1)
  tambahkan PELANGGAN(id, nama, jenis, x, y) ke daftarPelanggan
  KEMBALIKAN id
```
DUA_DIGIT mengubah angka 1 menjadi teks "01", sehingga `id` berbentuk P01, P02, dan seterusnya.

**Kasus tepi**

| ID | Kasus | Hasil yang diharapkan | Sumber aturan |
|---|---|---|---|
| K1 | `nama` kosong | `Galat "Nama wajib diisi"; PELANGGAN tidak disimpan` | `FW1: setiap pelanggan dikenali dari namanya` |
| K2 |``x` berisi huruf, misalnya "dua"` | `Galat "Koordinat harus angka"; PELANGGAN tidak disimpan` | ``03`: `x` dan `y` dipakai Bonus dan pola P1 |
| K3 | `jenis` berisi "toko"` | `Galat "Jenis tidak dikenal"; PELANGGAN tidak disimpan` | ``03`: `jenis` hanya `rumah` atau `warung` (pola P2) |


### FW2 · `Jadwal Antar`

**Input:** `tanggalAntar` (tanggal), `daftarOrder` (ORDER berurutan menurut `id`, yaitu urutan masuk, dengan `jumlahGalon` dan `status`), dan `kapasitasTrip` = 6. 
**Output:** `jadwal`, yaitu daftar order berstatus `menunggu` pada tanggal itu beserta muatan tiap trip (jumlah trip = banyak muatan), atau pesan galat.

**Flowchart**

```mermaid
flowchart TD
    S(["Mulai"]) --> A["Baca tanggalAntar, daftarOrder, kapasitasTrip"]
    A --> D1{"tanggalAntar kosong?"}
    D1 -- "Ya" --> E1["Tampilkan galat: Tanggal wajib diisi"]
    D1 -- "Tidak" --> B["jadwal kosong, ambil order pertama"]
    B --> D2{"Masih ada order yang belum dicek?"}
    D2 -- "Ya" --> D3{"tanggalAntar sama dan status menunggu?"}
    D3 -- "Tidak" --> N["Ambil order berikutnya"]
    N --> D2
    D3 -- "Ya" --> C["sisa dari jumlahGalon, trip kosong"]
    C --> D4{"sisa lebih dari 0?"}
    D4 -- "Ya" --> G["muat adalah nilai terkecil antara kapasitasTrip dan sisa, tambah muat ke trip, kurangi sisa"]
    G --> D4
    D4 -- "Tidak" --> H["Tambah id order dan trip ke jadwal"]
    H --> N
    D2 -- "Tidak" --> D5{"jadwal kosong?"}
    D5 -- "Ya" --> E2["Tampilkan: Tidak ada pesanan pada tanggal itu"]
    D5 -- "Tidak" --> I["Tampilkan jadwal beserta jumlah trip"]
    E1 --> F(["Selesai"])
    E2 --> F
    I --> F
```

**Pseudocode**

```
JADWAL_ANTAR(tanggalAntar, daftarOrder, kapasitasTrip)
  JIKA tanggalAntar kosong MAKA
    KEMBALIKAN galat "Tanggal wajib diisi"
  jadwal ← daftar kosong
  UNTUK SETIAP order DALAM daftarOrder
    JIKA order.tanggalAntar sama dengan tanggalAntar dan order.status sama dengan "menunggu" MAKA
      sisa ← order.jumlahGalon
      trip ← daftar kosong
      SELAMA sisa > 0
        muat ← MIN(kapasitasTrip, sisa)
        tambahkan muat ke trip
        sisa ← sisa - muat
      tambahkan (order.id, trip) ke jadwal
  JIKA jadwal kosong MAKA
    KEMBALIKAN galat "Tidak ada pesanan pada tanggal itu"
  KEMBALIKAN jadwal
```

**Kasus tepi**

| ID | Kasus | Hasil yang diharapkan | Sumber aturan |
|---|---|---|---|
| K4 | `tanggalAntar` kosong | Galat "Tanggal wajib diisi"; jadwal tidak dibuat | FW2: jadwal dibuat per tanggal |
| K5 | `jumlahGalon` tepat 6, lalu 7 (satu di atas batas) | 6 galon menjadi 1 trip [6]; 7 galon menjadi 2 trip [6, 1] | Pola P2: `kapasitasTrip` = 6 (N1-P1) |
| K6 | Tidak ada order `menunggu` pada tanggal itu (semua `selesai` atau beda tanggal) | Galat "Tidak ada pesanan pada tanggal itu" | FW2 dan pola P3: semua pesanan tercatat per tanggal |


### FW3 · `Catat Order Galon`

**Input:** `pelangganId` (teks), `tanggalAntar` (tanggal), `jumlahGalon` (angka bulat), `daftarPelanggan`, dan `daftarOrder`.
**Output:** satu ORDER baru dengan `id` otomatis dan `status` "menunggu", atau pesan galat.

**Flowchart**

```mermaid
flowchart TD
    S(["Mulai"]) --> A["Baca pelangganId, tanggalAntar, jumlahGalon"]
    A --> D1{"pelangganId ada di daftarPelanggan?"}
    D1 -- "Tidak" --> E1["Tampilkan galat: Pelanggan tidak ditemukan"]
    D1 -- "Ya" --> D2{"tanggalAntar kosong?"}
    D2 -- "Ya" --> E2["Tampilkan galat: Tanggal wajib diisi"]
    D2 -- "Tidak" --> D3{"jumlahGalon bilangan bulat lebih dari 0?"}
    D3 -- "Tidak" --> E3["Tampilkan galat: Jumlah galon harus bilangan bulat lebih dari 0"]
    D3 -- "Ya" --> B["id dibuat dari nomor urut berikutnya, simpan ORDER dengan status menunggu"]
    B --> C["Tampilkan: Order tersimpan"]
    E1 --> F(["Selesai"])
    E2 --> F
    E3 --> F
    C --> F
```

**Pseudocode**

```
CATAT_ORDER(pelangganId, tanggalAntar, jumlahGalon, daftarPelanggan, daftarOrder)
  JIKA pelangganId tidak ada di daftarPelanggan MAKA
    KEMBALIKAN galat "Pelanggan tidak ditemukan"
  JIKA tanggalAntar kosong MAKA
    KEMBALIKAN galat "Tanggal wajib diisi"
  JIKA jumlahGalon bukan bilangan bulat atau jumlahGalon <= 0 MAKA
    KEMBALIKAN galat "Jumlah galon harus bilangan bulat lebih dari 0"
  id ← "O" + DUA_DIGIT(jumlah daftarOrder + 1)
  tambahkan ORDER(id, pelangganId, tanggalAntar, jumlahGalon, "menunggu") ke daftarOrder
  KEMBALIKAN id
```

**Kasus tepi**

| ID | Kasus | Hasil yang diharapkan | Sumber aturan |
|---|---|---|---|
| K7 | `jumlahGalon` = 0, atau 2,5 | Galat "Jumlah galon harus bilangan bulat lebih dari 0"; ORDER tidak disimpan | FW3: galon dihitung utuh (N1-P1) |
| K8 | `pelangganId` = "P99" yang tidak ada | Galat "Pelanggan tidak ditemukan"; ORDER tidak disimpan | `03`: satu PELANGGAN memiliki banyak ORDER |
| K9 | `jumlahGalon` = 15 (lebih besar dari `kapasitasTrip`) | ORDER disimpan utuh 15 galon; pemecahan menjadi trip dilakukan FW2 | Pola P2 (N1-P1, N2-P2) |


### Uji tangan: FW `FW2`

Input yang dicoba: `tanggalAntar` = 2026-12-05, `kapasitasTrip` = 6, dan `daftarOrder` (data fiktif): O01 (2026-12-05, 15 galon, menunggu), O02 (2026-12-05, 7 galon, menunggu), O03 (2026-12-05, 3 galon, menunggu), O04 (2026-12-05, 4 galon, selesai), O05 (2026-12-06, 8 galon, menunggu).

| Langkah | `Sisa` | `Muat` | `Trip` |
|---|---|---|
| O01: `sisa` ← 15 | 15 | - | [] |
| Putaran 1: `muat` ← MIN(6, 15) | 9 | 6 | [6] |
| Putaran 2: `muat` ← MIN(6, 9) | 3 | 6 | [6, 6] |
| Putaran 3: `muat` ← MIN(6, 3) | 0 | 3 | [6, 6, 3] |
| O02: `sisa` ← 7 | 7 | - | [] |
| Putaran 1: `muat` ← MIN(6, 7) | 1 | 6 | [6] |
| Putaran 2: `muat` ← MIN(6, 1) | 0 | 1 | [6, 1] |
| O03: `sisa` ← 3 | 3 | - | [] |
| Putaran 1: `muat` ← MIN(6, 3) | 0 | 3 | [3] |
| O04: `status` selesai, dilewati | - | - | - |
| O05: tanggal 2026-12-06, dilewati | - | - | - |


Output: `jadwal` = O01 [6, 6, 3] (3 trip), O02 [6, 1] (2 trip), O03 [3] (1 trip); total 6 trip.
