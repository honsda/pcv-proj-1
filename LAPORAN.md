# LAPORAN PROYEK 1 — PENGOLAHAN CITRA VIDEO

**Mini Game Simpang Jalan Berbasis Warna Tangan**

Kendalikan pejalan kaki di zebra cross hanya dengan menggerakkan tangan di depan webcam.

![Tampilan permainan](laporan/img/fig_game.png)

Disusun oleh: **Honsda** · Repositori: <https://github.com/honsda/pcv-proj-1> · 2026

---

## Daftar Isi

- [1. Pendahuluan](#1-pendahuluan)
  - [1.1 Latar Belakang](#11-latar-belakang)
  - [1.2 Rumusan Masalah](#12-rumusan-masalah)
  - [1.3 Tujuan](#13-tujuan)
  - [1.4 Batasan Masalah](#14-batasan-masalah)
- [2. Dasar Teori](#2-dasar-teori)
  - [2.1 Akuisisi Video dan Representasi Warna BGR](#21-akuisisi-video-dan-representasi-warna-bgr)
  - [2.2 Region of Interest (ROI)](#22-region-of-interest-roi)
  - [2.3 Rata-rata Warna Kotak](#23-rata-rata-warna-kotak)
  - [2.4 Klasifikasi Jarak Terdekat](#24-klasifikasi-jarak-terdekat)
  - [2.5 Kalibrasi Warna Tangan](#25-kalibrasi-warna-tangan)
  - [2.6 Majority Vote dan Ambang Keputusan](#26-majority-vote-dan-ambang-keputusan)
  - [2.7 Game Loop dan Delta Time](#27-game-loop-dan-delta-time)
  - [2.8 Deteksi Tabrakan (AABB)](#28-deteksi-tabrakan-aabb)
  - [2.9 State Machine](#29-state-machine)
- [3. Perancangan](#3-perancangan)
  - [3.1 Gambaran Umum](#31-gambaran-umum)
  - [3.2 Arsitektur Program](#32-arsitektur-program)
  - [3.3 Alur Program dan State Machine](#33-alur-program-dan-state-machine)
  - [3.4 Perancangan Kalibrasi](#34-perancangan-kalibrasi)
  - [3.5 Aturan Kontrol Pejalan Kaki](#35-aturan-kontrol-pejalan-kaki)
  - [3.6 Aturan Permainan](#36-aturan-permainan)
  - [3.7 Kondisi Menang dan Kalah](#37-kondisi-menang-dan-kalah)
  - [3.8 Tampilan dan Kontrol](#38-tampilan-dan-kontrol)
  - [3.9 Parameter Permainan](#39-parameter-permainan)
- [4. Implementasi](#4-implementasi)
  - [4.1 Lingkungan Pengembangan](#41-lingkungan-pengembangan)
  - [4.2 Struktur Kode](#42-struktur-kode)
  - [4.3 Pemilihan dan Pembukaan Kamera](#43-pemilihan-dan-pembukaan-kamera)
  - [4.4 Deteksi Warna Tangan](#44-deteksi-warna-tangan)
  - [4.5 Perekaman Kalibrasi](#45-perekaman-kalibrasi)
  - [4.6 Aturan Kontrol dan Pembaruan Game](#46-aturan-kontrol-dan-pembaruan-game)
  - [4.7 Tabrakan, Skor, dan Kondisi Selesai](#47-tabrakan-skor-dan-kondisi-selesai)
  - [4.8 Loop Utama dan Kontrol Papan Ketik](#48-loop-utama-dan-kontrol-papan-ketik)
- [5. Pengujian dan Hasil](#5-pengujian-dan-hasil)
  - [5.1 Lingkungan dan Metode Pengujian](#51-lingkungan-dan-metode-pengujian)
  - [5.2 Hasil Pengujian Fungsional](#52-hasil-pengujian-fungsional)
  - [5.3 Pengujian Deteksi Warna Tangan](#53-pengujian-deteksi-warna-tangan)
  - [5.4 Penyetelan Keseimbangan Permainan](#54-penyetelan-keseimbangan-permainan)
  - [5.5 Tampilan Hasil](#55-tampilan-hasil)
  - [5.6 Pembahasan](#56-pembahasan)
- [6. Kesimpulan dan Saran](#6-kesimpulan-dan-saran)
  - [6.1 Kesimpulan](#61-kesimpulan)
  - [6.2 Saran](#62-saran)
- [Referensi](#referensi)
- [Lampiran A. Cara Menjalankan](#lampiran-a-cara-menjalankan)

---

## 1. Pendahuluan

### 1.1 Latar Belakang

Pengolahan citra video mempelajari bagaimana komputer mengambil, merepresentasikan, dan mengolah rangkaian frame sehingga dapat mengambil keputusan berdasarkan apa yang terlihat. Webcam merupakan sumber video yang paling mudah diakses, sehingga cocok dipakai sebagai sensor masukan untuk permainan interaktif. Proyek 1 meminta sebuah mini game sederhana yang memanfaatkan kamera sebagai pengendali.

Game yang dibangun dalam proyek ini berjudul **Mini Game Simpang Jalan**. Di layar terdapat sebuah jalan dua lajur dengan zebra cross. Mobil-mobil berbentuk persegi panjang berwarna acak melintas dari kanan ke kiri, sementara pejalan kaki menyeberang jalan melalui zebra cross. Pemain tidak menggerakkan pejalan kaki dengan papan ketik, melainkan dengan **mengangkat tangan di salah satu dari dua kotak deteksi** (KIRI atau KANAN) yang terlihat pada jendela **Kamera**.

Sistem menentukan kotak mana yang aktif dengan membandingkan warna di dalam kotak terhadap dua acuan yang direkam saat kalibrasi, yaitu warna kotak kosong (latar) dan warna tangan. Perbandingan dilakukan per piksel menggunakan jarak warna terdekat di ruang BGR, kemudian dihitung proporsi piksel mirip tangan terhadap luas kotak (rasio). Jika proporsi tersebut melewati ambang, kotak dianggap aktif (*true*). Pendekatan ini dipilih karena sederhana, cepat, tidak memerlukan pelatihan model, dan mudah dijelaskan. Agar tahan terhadap perbedaan pencahayaan dan warna kulit, acuan warna tidak ditulis tetap di dalam kode, melainkan direkam langsung dari kamera pada awal permainan melalui kalibrasi tiga langkah.

Aturan kontrol permainan ditetapkan sebagai berikut: jika hanya kotak KIRI yang aktif, pejalan kaki berhenti; jika hanya kotak KANAN yang aktif, pejalan kaki berjalan; jika kedua kotak bernilai sama (dua-duanya aktif atau dua-duanya tidak aktif), pejalan kaki berjalan secara acak. Permainan berakhir ketika pemain berhasil menyelamatkan 10 pejalan kaki (menang) atau ketika 3 pejalan kaki tertabrak (kalah).

### 1.2 Rumusan Masalah

1. Bagaimana menentukan status "ada tangan" atau "tidak ada tangan" pada dua kotak ROI di citra kamera tanpa model pembelajaran mesin yang rumit?
2. Bagaimana merancang aturan kontrol yang memetakan dua status biner tersebut menjadi perilaku pejalan kaki yang jelas dan dapat dimainkan?
3. Bagaimana membuat permainan memiliki awal, akhir, dan tingkat kesulitan yang seimbang?
4. Bagaimana memastikan program dapat memilih kamera yang benar, termasuk kamera virtual OBS, serta memberi pesan yang jelas apabila kamera gagal dibuka?

### 1.3 Tujuan

1. Membangun mini game simpang jalan *real-time* menggunakan Python dan OpenCV dalam satu berkas sederhana tanpa pipeline.
2. Menerapkan ROI, kalibrasi warna, klasifikasi jarak warna terdekat, dan *majority vote* untuk mendeteksi keberadaan tangan.
3. Menerapkan aturan kontrol kiri/kanan/acak, kondisi menang dan kalah, serta tampilan informasi skor (HUD).
4. Menguji alur menu → kalibrasi → permainan, akurasi deteksi, pemilihan kamera, dan keseimbangan permainan.

### 1.4 Batasan Masalah

- Program ditulis dalam satu berkas `main.py`; logika dan tampilan dibuat langsung tanpa pipeline berat. Pustaka yang dipakai hanya `opencv-python`, `numpy`, dan `pygrabber`.
- Deteksi hanya membedakan "ada tangan" dan "tidak ada tangan" berdasarkan warna. Program tidak mengenali jumlah jari, arah gerak, atau identitas pemain.
- Warna latar dan tangan diwakili oleh rata-rata BGR pada kotak ROI. Warna kulit dan latar yang sangat mirip dapat menurunkan akurasi.
- Objek permainan (mobil, pejalan kaki, jalan) digambar dengan primitif OpenCV sehingga tampilannya sengaja dibuat sederhana.
- Pengujian kamera nyata dilakukan di Windows dengan OBS Virtual Camera, sedangkan pengujian logika permainan dilakukan dengan kamera tiruan yang membangkitkan frame simulasi.

---

## 2. Dasar Teori

### 2.1 Akuisisi Video dan Representasi Warna BGR

Video digital merupakan rangkaian frame yang ditampilkan dengan kecepatan tertentu (frame per detik). Webcam diakses melalui `cv2.VideoCapture`; di Windows tersedia beberapa backend, antara lain DirectShow (`cv2.CAP_DSHOW`) dan Media Foundation (`cv2.CAP_MSMF`). Setiap frame hasil `cap.read()` berupa array NumPy berukuran tinggi × lebar × 3 bertipe `uint8` dengan urutan kanal **B, G, R** (bukan RGB). Program meminta resolusi 640×480 dari kamera, lalu mengecilkan frame ke 360×270 (`CAM_W`, `CAM_H`) agar komputasi ringan dan membaliknya secara horizontal dengan `cv2.flip(frame, 1)`. Pembalikan ini membuat citra bersifat cermin sehingga tangan kiri pengguna muncul di sisi kiri citra, sesuai label KIRI dan KANAN di layar.

Nama perangkat kamera pada Windows dapat diambil melalui enumerasi DirectShow menggunakan pustaka `pygrabber` (`FilterGraph().get_input_devices()`). Daftar nama ini penting karena indeks kamera (0, 1, 2, ...) belum tentu menunjuk kamera yang diinginkan, terutama bila ada kamera virtual seperti OBS Virtual Camera.

### 2.2 Region of Interest (ROI)

Region of Interest (ROI) adalah bagian citra yang menjadi perhatian pengolahan. Pada program, ROI didefinisikan sebagai empat bilangan `(x1, y1, x2, y2)` dan diambil dari array citra dengan irisan NumPy `img[y1:y2, x1:x2]`. Terdapat dua ROI berukuran 110 × 110 piksel: `BOX_LEFT = (25, 95, 135, 205)` dan `BOX_RIGHT = (225, 95, 335, 205)`. Masing-masing memuat 12.100 piksel; jumlah piksel inilah yang menjadi penyebut rasio. Kedua kotak diletakkan simetris terhadap lebar citra kamera (360 piksel) dan cukup besar untuk menampung telapak tangan.

### 2.3 Rata-rata Warna Kotak

Warna dominan di dalam sebuah kotak diringkas dengan rata-rata per kanal:

> m = (1 / N) · Σ pᵢ, untuk kanal B, G, dan R

dengan N banyaknya piksel ROI dan pᵢ warna piksel ke-i. Implementasinya adalah `img[y1:y2, x1:x2].mean(axis=(0, 1))`. Rata-rata ini dipakai saat kalibrasi untuk menyimpan warna latar (`bg`) dan warna tangan (`hand`). Kelemahan rata-rata adalah sifatnya yang mencampur: bila kotak hanya terisi sebagian oleh tangan, nilai rata-rata merupakan campuran warna kulit dan latar.

### 2.4 Klasifikasi Jarak Terdekat

Selama permainan, setiap piksel **p** di dalam ROI dibandingkan terhadap dua acuan: `bg` (rata-rata kotak kosong untuk ROI tersebut) dan `hand` (rata-rata kotak saat tangan direkam untuk ROI tersebut). Kemiripan diukur dengan jarak kuadrat Euclidean di ruang warna BGR:

> d²(p, bg) = (pB − bgB)² + (pG − bgG)² + (pR − bgR)²
>
> d²(p, hand) = (pB − handB)² + (pG − handG)² + (pR − handR)²

Piksel dianggap **mirip tangan** jika `d²(p, hand) < d²(p, bg)`. Aturan ini merupakan pengklasifikasi *nearest-mean* dua kelas di ruang RGB: batas keputusannya adalah bidang datar yang tegak lurus garis penghubung `bg` dan `hand` dan membagi dua jarak keduanya. Tidak diperlukan ambang jarak absolut karena yang menentukan hanyalah sisi mana yang lebih dekat. Selanjutnya dihitung proporsi piksel mirip tangan terhadap seluruh piksel kotak:

> r = (1 / N) · Σ 1[ d²(p, hand) < d²(p, bg) ]

Nilai r berada pada rentang 0 (tidak ada piksel mirip tangan) sampai 1 (seluruh piksel mirip tangan). Karena keputusan memakai perbandingan dua jarak, perubahan kecerahan global yang kecil tidak langsung mengubah hasil.

### 2.5 Kalibrasi Warna Tangan

Pencahayaan ruangan, *white balance* kamera, dan warna kulit membuat rentang warna tangan tidak tetap. Oleh sebab itu program merekam acuan warna langsung dari kamera dalam tiga langkah. Setiap langkah merekam `REC_FRAMES = 20` frame berurutan: langkah pertama merekam kedua kotak kosong sebagai `bg[0]` dan `bg[1]`; langkah kedua merekam kotak KIRI saat tangan diangkat di sana sebagai `hand[0]`; langkah ketiga merekam kotak KANAN sebagai `hand[1]`. Nilai acuan adalah rata-rata dari 20 frame tersebut sehingga noise sensor dan goyangan tangan teredam. Apabila saat perekaman tangan mengisi sebagian besar kotak, rata-rata `hand` mendekati warna kulit sebenarnya. Sebaliknya, bila kotak hanya terisi sebagian, `hand` merupakan campuran kulit dan latar sehingga posisi bidang keputusan bergeser. Karena itu instruksi kalibrasi meminta pengguna "penuhi kotak dengan tangan".

### 2.6 Majority Vote dan Ambang Keputusan

Keputusan per piksel kemudian digabung dengan *majority vote* sederhana: kotak dinyatakan aktif (*true*) bila proporsi piksel mirip tangan melewati ambang T, yaitu r > T. Nilai T adalah `HAND_MAJORITY = 0,30` dan dapat diubah saat bermain dengan tombol `[` (turun 0,05) dan `]` (naik 0,05) pada rentang 0,05 sampai 0,95. Ambang 0,30 dipilih agar tangan yang secara visual tampak memenuhi sebagian besar kotak tetap terdeteksi walaupun hasil kalibrasi sedikit tercampur latar. Pengaruh ambang ini diuji pada Subbab 5.3 dan dibahas pada Subbab 5.6.

### 2.7 Game Loop dan Delta Time

Game loop membaca satu frame kamera, memperbarui keadaan permainan, menggambar tampilan, menampilkan dua jendela (`Game` berukuran 900 × 520 dan `Kamera` berukuran 360 × 270), lalu memeriksa tombol dengan `cv2.waitKey(1)`. Waktu antarfram diukur memakai `time.perf_counter()`. Delta time yang dipakai untuk menggerakkan objek adalah:

> Δt = min(0,05; t_sekarang − t_sebelumnya)

Pembatasan 0,05 detik (setara 20 fps) mencegah objek melompat jauh apabila terjadi jeda panjang, misalnya jendela terseret atau frame kamera terlambat. Posisi diperbarui dengan x ← x + v · Δt untuk pejalan kaki dan x ← x − v · Δt untuk mobil, sehingga kecepatan dalam piksel per detik tetap konsisten walaupun jumlah frame per detik berubah.

### 2.8 Deteksi Tabrakan (AABB)

Mobil dan pejalan kaki dimodelkan sebagai persegi panjang sejajar sumbu koordinat (*axis-aligned bounding box*). Dua objek a dan b dinyatakan bertabrakan bila:

> a.x < b.x + b.w dan a.x + a.w > b.x dan a.y < b.y + b.h dan a.y + a.h > b.y

Fungsi `overlap(a, b)` mengembalikan nilai benar bila keempat syarat terpenuhi dan dipakai untuk memeriksa setiap pasangan pejalan kaki dengan mobil.

### 2.9 State Machine

Program memiliki satu variabel `state` dengan lima nilai: `menu`, `cal_wait` (menunggu tombol SPASI pada suatu langkah kalibrasi), `cal_rec` (sedang merekam 20 frame), `game`, dan `over` (layar akhir). Perpindahan state dipicu oleh tombol SPASI, tombol R, selesainya perekaman, serta tercapainya kondisi menang atau kalah. Dengan cara ini alur menu → kalibrasi → permainan → akhir → ulangi atau kalibrasi ulang berjalan terkendali tanpa logika yang tumpang tindih.
## 3. Perancangan

### 3.1 Gambaran Umum

Program menampilkan dua jendela OpenCV yang berdampingan. Jendela **Game** (900 × 520 piksel, di kiri) merupakan layar utama yang berganti isi sesuai state: menu, panduan kalibrasi, permainan, atau layar akhir. Jendela **Kamera** (360 × 270 piksel, di kanan) menampilkan citra webcam yang sudah diperkecil dan dibalik horizontal, lengkap dengan dua kotak ROI, label KIRI/KANAN, nilai rasio, dan baris petunjuk tombol. Kedua jendela diperbarui sekali per iterasi game loop sehingga tampilan selalu sinkron dengan state permainan.

Interaksi pemain seluruhnya memakai papan ketik untuk tombol kendali (SPASI, R, `[`, `]`, q/ESC) dan gerakan tangan di depan kamera untuk mengendalikan pejalan kaki. Tidak ada berkas data, basis data, atau model yang perlu dimuat; seluruh program berjalan dari satu berkas `main.py`.

### 3.2 Arsitektur Program

Kode disusun berurutan dalam satu berkas tanpa pipeline (tidak ada tahap pelatihan atau pemrosesan batch). Fungsi-fungsi dikelompokkan menurut tugasnya:

- **Utilitas tampilan dan geometri**: `text`, `text_right`, `text_center` (menulis teks dengan perataan kiri, kanan, tengah) dan `overlap` (uji tabrakan dua persegi panjang).
- **Deteksi warna**: `box_mean` (rata-rata BGR pada ROI) dan `hand_ratio` (proporsi piksel yang lebih dekat ke warna tangan daripada ke warna latar).
- **Model permainan**: kelas `Game` yang menyimpan daftar mobil dan pejalan kaki, penghitung `saved` dan `crashed`, serta waktu kilat `flash`; metodenya `update`, `spawn_car`, `spawn_ped`, dan `draw`.
- **Layar**: `screen_menu`, `screen_cal`, dan `screen_over` menghasilkan citra layar Game untuk state menu, kalibrasi, dan akhir; `draw_camera` menggambar kotak ROI dan label pada citra kamera.
- **Kamera**: `camera_names`, `device_list`, dan `open_camera` menangani pemilihan perangkat serta pesan kesalahan.
- **Kendali utama**: `main` menjalankan game loop, menyimpan acuan warna hasil kalibrasi, dan mengatur perpindahan state.

### 3.3 Alur Program dan State Machine

Alur utama yang diminta adalah **menu → kalibrasi → permainan**. Setelah permainan selesai, pemain dapat langsung bermain lagi tanpa kalibrasi ulang atau kembali ke menu untuk kalibrasi ulang. Perpindahan state dirangkum pada Tabel 3.1.

**Tabel 3.1** Keadaan (state) program dan perpindahannya

| State | Pemicu / aksi | State berikutnya |
|:------|:--------------|:-----------------|
| `menu` | SPASI | `cal_wait` (langkah 0) |
| `cal_wait` | SPASI | `cal_rec` |
| `cal_rec` | 20 frame terekam, langkah 0 atau 1 | `cal_wait` (langkah +1) |
| `cal_rec` | 20 frame terekam, langkah 2 | `game` |
| `game` | `saved ≥ 10` atau `crashed ≥ 3` | `over` |
| `game` | R | `menu` |
| `over` | SPASI | `game` (objek `Game` baru; kalibrasi tetap) |
| `over` | R | `menu` |
| semua | q atau ESC | program berhenti |

Pada state `menu`, kedua kotak ROI ditampilkan putih. Pada state kalibrasi, kotak yang sedang direkam disorot kuning: kedua kotak pada langkah pertama, kotak KIRI pada langkah kedua, dan kotak KANAN pada langkah ketiga. Pada state `game` dan `over`, citra kamera tetap diproses sehingga rasio dan label pada jendela Kamera selalu diperbarui secara langsung.

### 3.4 Perancangan Kalibrasi

Kalibrasi terdiri atas tiga langkah yang masing-masing merekam 20 frame (sekitar 0,7 detik pada 30 fps). Tabel langkahnya ditunjukkan pada Tabel 3.2.

**Tabel 3.2** Langkah kalibrasi dan acuan warna yang dihasilkan

| Langkah | Yang direkam | Acuan yang dihasilkan |
|:--------|:-------------|:----------------------|
| 1 | kedua kotak kosong (tanpa tangan) | `bg[0]` untuk kotak KIRI, `bg[1]` untuk kotak KANAN |
| 2 | tangan di kotak KIRI | `hand[0]` untuk kotak KIRI |
| 3 | tangan di kotak KANAN | `hand[1]` untuk kotak KANAN |

Setiap langkah dimulai pada state `cal_wait`: layar Game menampilkan judul langkah dan tulisan "tekan SPASI untuk merekam". Setelah SPASI ditekan, state menjadi `cal_rec`; setiap frame, rata-rata BGR kedua kotak ditambahkan ke akumulator dan layar menampilkan persentase kemajuan beserta bilah kemajuan. Setelah 20 frame, akumulator dibagi jumlah frame dan disimpan ke variabel acuan yang sesuai, lalu langkah bertambah. Setelah langkah ketiga selesai, program langsung masuk ke state `game` dan menyetel ulang penghitung waktu permainan.

### 3.5 Aturan Kontrol Pejalan Kaki

Dua kotak ROI menghasilkan dua nilai boolean: `left_on` untuk kotak KIRI dan `right_on` untuk kotak KANAN. Nilai tersebut dipetakan ke perilaku pejalan kaki menurut Tabel 3.3.

**Tabel 3.3** Aturan kontrol pejalan kaki berdasarkan status kedua kotak

| `left_on` (KIRI) | `right_on` (KANAN) | `go` | Perilaku pejalan kaki | Label di layar Game |
|:---:|:---:|:---:|:----------------------|:--------------------|
| true | false | False | berhenti | PEJALAN KAKI: BERHENTI (merah) |
| false | true | True | berjalan | PEJALAN KAKI: JALAN (hijau) |
| true | true | acak | berhenti/berjalan bergantian secara acak | PEJALAN KAKI: ACAK (kuning) |
| false | false | acak | berhenti/berjalan bergantian secara acak | PEJALAN KAKI: ACAK (kuning) |

Pada mode acak, setiap pejalan kaki memiliki pewaktu sendiri antara 0,3 sampai 0,9 detik. Setiap kali pewaktu habis, status `go` diundi ulang dengan peluang 50% benar. Dengan demikian, ketika kedua kotak bernilai sama, pejalan kaki tidak langsung berhenti atau berjalan serentak, melainkan bergantian secara acak.

### 3.6 Aturan Permainan

**Mobil.** Mobil pertama muncul 0,4 detik setelah permainan dimulai, selanjutnya setiap 3,5 sampai 5,5 detik. Setiap mobil memiliki lebar acak 70–130 piksel, tinggi acak 44–54 piksel, dan warna acak pada tiap kanal B, G, R dengan nilai 70–240 sehingga warnanya selalu bervariasi. Mobil ditempatkan pada salah satu dari dua lajur (`LANES = (240, 330)`), masuk dari sisi kanan pada x = 920, dan bergerak ke kiri dengan kecepatan 120–200 piksel/detik. Mobil dihapus setelah melewati tepi kiri layar (x + w < −20). Secara visual mobil digambar sebagai persegi panjang berbingkai gelap dengan bidang gelap di tengah sebagai kaca.

**Pejalan kaki.** Pejalan kaki pertama muncul 0,6 detik setelah mulai, selanjutnya setiap 1,4 sampai 2,6 detik, dengan jumlah maksimum 5 di layar. Setiap pejalan kaki berukuran lebar 12–16 piksel dan tinggi 24–30 piksel, berwarna kuning, dan muncul di dalam batas zebra cross (x antara 606 dan 684 − w). Arahnya dipilih acak: menyeberang dari bawah ke atas (lahir di y = `ROAD_BOTTOM + 12` = 382) atau dari atas ke bawah (lahir di y = `ROAD_TOP − 12 − h`). Kecepatannya acak 105–135 piksel/detik. Pejalan kaki hanya bergerak ketika `go` bernilai benar.

**Tabrakan dan selamat.** Setiap frame, setiap pejalan kaki diperiksa terhadap semua mobil memakai `overlap`. Jika bertabrakan, `crashed` bertambah satu, `flash` disetel 1,0 detik sehingga teks "TERTABRAK!" berwarna merah tampil di bagian atas layar, dan pejalan kaki tersebut dihapus sehingga tidak dihitung dua kali. Pejalan kaki yang berhasil mencapai seberang jalan (y + h < 170 untuk arah naik, atau y > 400 untuk arah turun) menambah `saved` satu dan dihapus dari daftar.

**HUD.** Di kiri atas layar Game terdapat kotak gelap berisi `KIRI : nilai (persen)` dan `KANAN : nilai (persen)` dengan warna hijau bila aktif dan merah bila tidak. Di kanan atas tampil label mode pejalan kaki, di kiri bawah tampil `Selamat: x/10  Tertabrak: y/3`, dan di kanan bawah tampil petunjuk singkat "tangan di KIRI = stop, tangan di KANAN = jalan".

### 3.7 Kondisi Menang dan Kalah

Permainan tanpa akhir tidak memiliki titik selesai yang jelas untuk didemokan, sedangkan permainan berbasis waktu membuat hasil lebih ditentukan oleh jam daripada oleh keputusan pemain. Oleh karena itu dipilih aturan **tujuan dan nyawa**:

- **Menang** bila `saved ≥ WIN_SAVED` (10 pejalan kaki selamat). Layar akhir menampilkan "KAMU MENANG!" berwarna hijau.
- **Kalah** bila `crashed ≥ MAX_CRASH` (3 pejalan kaki tertabrak). Layar akhir menampilkan "GAME OVER" berwarna merah.

Pemeriksaan kondisi ini dilakukan setiap frame setelah `game.update`. Begitu salah satu terpenuhi, state berubah menjadi `over` dan permainan berhenti memperbarui objek, tetapi jendela Kamera tetap menampilkan deteksi secara langsung. Layar akhir menampilkan ringkasan skor serta dua pilihan: SPASI untuk bermain lagi dengan objek baru tanpa kalibrasi ulang, atau R untuk kembali ke menu dan melakukan kalibrasi ulang. Kedua angka batas merupakan konstanta di bagian atas berkas sehingga durasi dan tingkat kesulitan dapat diubah tanpa menyentuh logika. Dengan penyetelan yang dipakai (Subbab 5.4), pemain yang cukup terampil menyelesaikan permainan dalam sekitar 30 sampai 60 detik.

### 3.8 Tampilan dan Kontrol

Ringkasan tombol yang dikenali program ditunjukkan pada Tabel 3.4.

**Tabel 3.4** Tombol dan fungsinya

| Tombol | Fungsi |
|:-------|:-------|
| SPASI | mulai dari menu; mulai merekam saat `cal_wait`; main lagi dari layar akhir (tanpa kalibrasi ulang) |
| R | kembali ke menu untuk kalibrasi ulang (dari `game` atau `over`) |
| `[` | turunkan ambang rasio sebesar 5% (batas bawah 5%) |
| `]` | naikkan ambang rasio sebesar 5% (batas atas 95%) |
| q atau ESC | keluar dari program |

### 3.9 Parameter Permainan

Seluruh nilai yang mengatur perilaku program dikumpulkan sebagai konstanta di bagian atas `main.py` (Tabel 3.5). Selain konstanta, kamera dapat dipilih lewat argumen baris perintah, misalnya `python main.py "OBS Virtual Camera"` atau `python main.py 4`.

**Tabel 3.5** Konstanta dan parameter utama program

| Konstanta | Nilai | Keterangan |
|:----------|:------|:-----------|
| `CAMERA` | 0 | indeks atau nama kamera bawaan; dapat diganti lewat argumen baris perintah |
| `CAM_W`, `CAM_H` | 360, 270 | ukuran citra kamera setelah diperkecil |
| `REC_FRAMES` | 20 | jumlah frame yang direkam pada tiap langkah kalibrasi |
| `BOX_LEFT` | (25, 95, 135, 205) | ROI kiri berukuran 110 × 110 piksel |
| `BOX_RIGHT` | (225, 95, 335, 205) | ROI kanan berukuran 110 × 110 piksel |
| `HAND_MAJORITY` | 0,30 | ambang rasio default; dapat diubah dengan `[` dan `]` |
| `GAME_W`, `GAME_H` | 900, 520 | ukuran jendela Game |
| `ROAD_TOP`, `ROAD_BOTTOM` | 200, 370 | batas atas dan bawah jalan |
| `LANES` | (240, 330) | posisi y kedua lajur mobil |
| `CROSS_X1`, `CROSS_X2` | 600, 690 | batas kiri dan kanan zebra cross |
| `CAR_GAP` | 3,5–5,5 detik | jeda antarmobil |
| `PED_GAP` | 1,4–2,6 detik | jeda antarpejalan kaki |
| `CAR_SPEED` | 120–200 piksel/detik | kecepatan mobil |
| `PED_SPEED` | 105–135 piksel/detik | kecepatan pejalan kaki |
| `MAX_PEDS` | 5 | jumlah maksimum pejalan kaki di layar |
| `WIN_SAVED` | 10 | jumlah pejalan kaki selamat untuk menang |
| `MAX_CRASH` | 3 | jumlah pejalan kaki tertabrak untuk kalah |
## 4. Implementasi

### 4.1 Lingkungan Pengembangan

Program dikembangkan dan diuji pada lingkungan yang dirangkum pada Tabel 4.1.

**Tabel 4.1** Lingkungan pengembangan dan pengujian

| Komponen | Keterangan |
|:---------|:-----------|
| Sistem operasi | Windows |
| Bahasa pemrograman | Python 3.13.0 |
| Pustaka | opencv-python 5.1.0, numpy 2.1.3, pygrabber |
| Kamera uji | OBS Virtual Camera (OBS Studio 30.2.3) |
| Berkas proyek | `main.py` (± 410 baris), `requirements.txt`, `README.md` |

Kebutuhan pustaka ditulis di `requirements.txt` (`opencv-python`, `numpy`, `pygrabber`) sehingga pemasangan cukup dengan `pip install -r requirements.txt`. Pustaka `pygrabber` hanya dipakai untuk membaca daftar nama kamera pada Windows; bila tidak terpasang, program tetap berjalan dengan indeks kamera numerik dan menampilkan pesan bahwa daftar kamera tidak tersedia.

### 4.2 Struktur Kode

Seluruh kode berada di `main.py`. Tabel 4.2 merangkum fungsi dan kelas utama beserta perannya.

**Tabel 4.2** Fungsi dan kelas utama pada `main.py`

| Fungsi / kelas | Peran |
|:---------------|:------|
| `text`, `text_right`, `text_center` | menulis teks OpenCV dengan perataan kiri, kanan, dan tengah |
| `overlap` | menguji tabrakan dua persegi panjang (AABB) |
| `box_mean` | menghitung rata-rata BGR pada sebuah ROI |
| `hand_ratio` | menghitung proporsi piksel ROI yang lebih dekat ke warna tangan daripada ke warna latar |
| `Game.__init__`, `spawn_car`, `spawn_ped` | inisialisasi status permainan serta membuat mobil dan pejalan kaki secara acak |
| `Game.update` | memunculkan objek, menggerakkan mobil, menerapkan aturan kontrol, memeriksa tabrakan dan skor |
| `Game.draw` | menggambar jalan, zebra cross, mobil, pejalan kaki, HUD, dan teks "TERTABRAK!" |
| `screen_menu`, `screen_cal`, `screen_over` | membuat citra layar menu, kalibrasi, dan layar akhir |
| `draw_camera` | menggambar dua kotak ROI, label, dan baris petunjuk pada citra kamera |
| `camera_names`, `device_list` | membaca daftar nama kamera dan memformat daftar perangkat untuk pesan kesalahan |
| `open_camera` | membuka kamera berdasarkan indeks atau nama, dengan cadangan backend DirectShow lalu Media Foundation |
| `main` | menjalankan game loop, menyimpan acuan kalibrasi, dan mengatur state |

### 4.3 Pemilihan dan Pembukaan Kamera

Sumber kamera diambil dari argumen pertama baris perintah; bila tidak ada, dipakai konstanta `CAMERA`. Bila sumber berupa teks yang bukan angka, program mencocokkannya tanpa membedakan huruf besar-kecil dengan daftar nama kamera hasil `camera_names()`. Bila sumber berupa angka, nilai itu langsung dipakai sebagai indeks. Pembukaan kamera mencoba backend `CAP_DSHOW` terlebih dahulu, lalu `CAP_MSMF` bila gagal. Apabila semua gagal, program berhenti dengan pesan berbahasa Indonesia yang menyertakan daftar kamera terdeteksi beserta indeksnya dan contoh perintah yang dapat dipakai.

```python
def open_camera(src):
    names = camera_names()
    if isinstance(src, str) and not src.isdigit():
        idx = next((i for i, n in enumerate(names)
                    if src.lower() in n.lower()), None)
        if idx is None:
            raise SystemExit('Kamera "%s" tidak ada.\n%s' % (src, device_list(names)))
    else:
        idx = int(src)

    for backend in (cv2.CAP_DSHOW, cv2.CAP_MSMF):
        cap = cv2.VideoCapture(idx, backend)
        if cap.isOpened():
            return cap
    raise SystemExit("Kamera %s tidak bisa dibuka.\n%s" % (src, device_list(names)))
```

Mekanisme ini penting pada komputer uji. Di sana indeks 0 menunjuk ke DroidCam Video yang sedang tidak aktif, sehingga DirectShow gagal membuka indeks 0, sedangkan OBS Virtual Camera berada pada indeks 4. Dengan pencocokan nama, `python main.py "OBS Virtual Camera"` maupun `python main.py obs` langsung memilih kamera yang benar. Setelah kamera terbuka, `main` meminta resolusi 640 × 480, lalu setiap frame diperkecil ke 360 × 270 dan dibalik horizontal:

```python
cam = cv2.flip(cv2.resize(frame, (CAM_W, CAM_H)), 1)
```

### 4.4 Deteksi Warna Tangan

Rata-rata kotak dihitung oleh `box_mean`, sedangkan proporsi piksel mirip tangan dihitung oleh `hand_ratio`:

```python
def box_mean(img, box):
    x1, y1, x2, y2 = box
    return img[y1:y2, x1:x2].mean(axis=(0, 1))


def hand_ratio(img, box, bg, hand):
    x1, y1, x2, y2 = box
    roi = img[y1:y2, x1:x2].astype(np.float32)
    d_bg = ((roi - bg) ** 2).sum(axis=2)
    d_hand = ((roi - hand) ** 2).sum(axis=2)
    return float((d_hand < d_bg).mean())
```

ROI dikonversi ke `float32` sebelum dikurangi agar tidak terjadi *overflow* pada aritmetika `uint8`. Selisih kuadrat dijumlahkan pada sumbu kanal sehingga menghasilkan satu nilai jarak untuk setiap piksel; perbandingan `d_hand < d_bg` menghasilkan array boolean, dan `.mean()` menghitung proporsi piksel yang dianggap tangan. Acuan `bg` dan `hand` disimpan sebagai array `float32` hasil kalibrasi.

### 4.5 Perekaman Kalibrasi

Perekaman kalibrasi memanfaatkan dua akumulator tiga kanal (`acc[0]` dan `acc[1]`) yang ditambah rata-rata kotak setiap frame selama state `cal_rec`. Setelah 20 frame, akumulator dibagi jumlah frame dan disimpan sebagai acuan sesuai langkah.

```python
            if state == "cal_rec":
                acc[0] += box_mean(cam, BOX_LEFT)
                acc[1] += box_mean(cam, BOX_RIGHT)
                rec += 1

            screen = screen_cal(step, rec if state == "cal_rec" else 0)
            draw_camera(cam, "KIRI", "KANAN", WHITE, WHITE,
                        (0, 1) if step == 0 else (step - 1,))

            if state == "cal_rec" and rec >= REC_FRAMES:
                m0 = (acc[0] / rec).astype(np.float32)
                m1 = (acc[1] / rec).astype(np.float32)
                if step == 0:
                    bg = [m0, m1]
                elif step == 1:
                    hand[0] = m0
                else:
                    hand[1] = m1
                acc[0][:] = 0
                acc[1][:] = 0
                rec = 0
                step += 1
                state = "game" if step == 3 else "cal_wait"
                last = time.perf_counter()
```

Argumen `active` pada `draw_camera` menentukan kotak mana yang disorot kuning. Pada langkah 0 kedua kotak aktif, pada langkah 1 hanya kotak kiri, dan pada langkah 2 hanya kotak kanan. Setelah langkah ketiga selesai, `state` berubah menjadi `game` dan penghitung waktu `last` disetel ulang agar selisih waktu kalibrasi tidak terbawa ke frame pertama permainan.

### 4.6 Aturan Kontrol dan Pembaruan Game

Bagian inti `Game.update` yang menerapkan aturan kontrol kiri/kanan/acak ditunjukkan pada potongan berikut. Nilai `go` ditentukan sekali per frame dari `left_on` dan `right_on`; bila keduanya sama, `go` bernilai `None` dan setiap pejalan kaki mengundi ulang statusnya sendiri setiap 0,3 sampai 0,9 detik.

```python
        if left_on and not right_on:
            go = False
        elif right_on and not left_on:
            go = True
        else:
            go = None

        for ped in self.peds:
            if go is None:
                ped["timer"] -= dt
                if ped["timer"] <= 0:
                    ped["go"] = random.random() < 0.5
                    ped["timer"] = random.uniform(0.3, 0.9)
            else:
                ped["go"] = go
                ped["timer"] = random.uniform(0.3, 0.9)

            if ped["go"]:
                ped["y"] += ped["dir"] * ped["speed"] * dt
```

Sebelum bagian tersebut, `update` mengurangi `flash` dengan `dt`, memunculkan mobil baru bila `car_timer` habis, menggeser setiap mobil ke kiri sebesar `speed * dt` dan membuang mobil yang sudah keluar layar, lalu memunculkan pejalan kaki baru bila `ped_timer` habis dan jumlah pejalan kaki belum mencapai `MAX_PEDS`.

### 4.7 Tabrakan, Skor, dan Kondisi Selesai

Setelah pejalan kaki bergerak, setiap pejalan kaki diperiksa terhadap seluruh mobil. Pejalan kaki yang bertabrakan atau sudah mencapai seberang dihitung lalu dikeluarkan dari daftar; sisanya dipertahankan di `alive`.

```python
        alive = []
        for ped in self.peds:
            if any(overlap(ped, car) for car in self.cars):
                self.crashed += 1
                self.flash = 1.0
            elif ped["dir"] < 0 and ped["y"] + ped["h"] < ROAD_TOP - 30:
                self.saved += 1
            elif ped["dir"] > 0 and ped["y"] > ROAD_BOTTOM + 30:
                self.saved += 1
            else:
                alive.append(ped)
        self.peds = alive
```

Pemeriksaan menang atau kalah dilakukan di `main` setiap kali state `game` selesai diperbarui:

```python
            if state == "game":
                now = time.perf_counter()
                game.update(min(0.05, now - last), left_on, right_on)
                last = now
                if game.saved >= WIN_SAVED or game.crashed >= MAX_CRASH:
                    state = "over"

            screen = (screen_over(game) if state == "over"
                      else game.draw(left_on, right_on, rl, rr))
```

Perhatikan bahwa pada state `over` citra kamera tetap dihitung rasio dan status kotaknya, tetapi `game.update` tidak dipanggil lagi sehingga posisi objek dan skor membeku. Layar yang ditampilkan adalah `screen_over(game)`.

### 4.8 Loop Utama dan Kontrol Papan Ketik

Game loop di `main` menangani tombol setelah kedua jendela ditampilkan. SPASI berfungsi berbeda menurut state: memulai kalibrasi dari menu, memulai perekaman saat `cal_wait`, dan mengulang permainan dari layar akhir. Tombol R mengembalikan state ke menu untuk kalibrasi ulang, sedangkan `[` dan `]` mengubah ambang `thr` dengan langkah 0,05 dan dibatasi pada rentang 0,05 sampai 0,95.

```python
        if key == 32:
            if state == "menu":
                state, step, rec = "cal_wait", 0, 0
            elif state == "cal_wait":
                acc[0][:] = 0
                acc[1][:] = 0
                rec = 0
                state = "cal_rec"
            elif state == "over":
                game = Game()
                state = "game"
        elif key == ord("r") and state in ("game", "over"):
            state, step, rec = "menu", 0, 0
            game = Game()
        elif key in (ord("["), ord("]")):
            thr = min(0.95, max(0.05, thr + (0.05 if key == ord("]") else -0.05)))
```

Tombol q atau ESC langsung keluar dari loop. Setelah loop selesai, `cap.release()` dan `cv2.destroyAllWindows()` dipanggil untuk melepaskan kamera dan menutup jendela. Teks petunjuk di jendela Kamera saat bermain menampilkan ambang yang sedang berlaku, misalnya `q/ESC keluar | R kalibrasi | [ ] ambang 30%`, sehingga perubahan ambang langsung terlihat.
## 5. Pengujian dan Hasil

### 5.1 Lingkungan dan Metode Pengujian

Pengujian dilakukan dalam tiga kelompok. Pertama, pengujian logika, alur, dan tampilan menggunakan **kamera tiruan** (*FakeCap*) yang mengembalikan frame 360 × 270 berwarna latar seragam dengan kotak atau elips berwarna kulit pada posisi kotak ROI. Fungsi tampilan dan pembacaan tombol OpenCV (`imshow`, `namedWindow`, `moveWindow`, `destroyAllWindows`, `waitKey`) diganti tiruan agar tombol SPASI dapat ditekan otomatis ketika diperlukan, sementara jumlah frame pada tiap state dan nilai rasio dicatat. Kedua, pengujian dengan **kamera nyata** OBS Virtual Camera untuk memastikan pembukaan kamera, pembacaan frame, dan game loop berjalan. Ketiga, **simulasi numerik** untuk menguji pengaruh ambang deteksi dan keseimbangan permainan: `Game.update` dipanggil dengan Δt = 1/30 detik memakai kebijakan pemain "cukup terampil", yaitu menekan KIRI (berhenti) bila ada mobil di zebra cross atau akan memasukinya dalam 2,2 detik dan menekan KANAN (jalan) pada keadaan lain.

Perlu dicatat bahwa gambar-gambar tampilan pada Subbab 5.5 dihasilkan dengan memanggil fungsi render asli program menggunakan citra kamera dan state sintetis, bukan tangkapan layar webcam, agar hasilnya dapat diulang.

### 5.2 Hasil Pengujian Fungsional

Hasil pengujian fungsional dirangkum pada Tabel 5.1. Seluruh skenario memberikan hasil yang sesuai dengan rancangan.

**Tabel 5.1** Hasil pengujian fungsional

| No | Skenario | Hasil yang diharapkan | Hasil pengamatan | Status |
|:--:|:---------|:----------------------|:-----------------|:------:|
| 1 | Alur menu → kalibrasi 3 langkah → permainan (kamera tiruan) | state berpindah berurutan; tiap langkah merekam 20 frame | `menu` 1 frame, kalibrasi 63 frame, `game` 337 frame | Sesuai |
| 2 | Kotak terisi penuh warna tangan | rasio ≈ 1,0; kotak kiri aktif dan kanan tidak | rasio 1,00 dan 0,00; KIRI 1, KANAN 0; mode BERHENTI | Sesuai |
| 3 | Kotak kosong (warna latar) | rasio ≈ 0; kotak tidak aktif | rasio 0,00 | Sesuai |
| 4 | Tangan tiruan menutupi 70% kotak | rasio ≈ 0,70 sehingga melewati ambang 0,30 | rasio 0,708; kotak aktif | Sesuai |
| 5 | Kalibrasi dengan bentuk elips (kotak tidak terisi penuh) | rasio cukup tinggi untuk mengaktifkan kotak | rasio 0,633; kotak aktif | Sesuai |
| 6 | Tombol `[` dan `]` saat bermain | ambang berubah 5% per tekanan dan tampil di petunjuk | 30% → 25% setelah `[`; petunjuk berubah; dibatasi 5%–95% | Sesuai |
| 7 | Hanya kotak KIRI aktif | semua pejalan kaki berhenti | `go` bernilai False untuk semua pejalan kaki | Sesuai |
| 8 | Hanya kotak KANAN aktif | semua pejalan kaki berjalan | `go` bernilai True untuk semua pejalan kaki | Sesuai |
| 9 | Kedua kotak bernilai sama | `go` diundi ulang acak setiap 0,3–0,9 detik | dalam 900 frame `go` bernilai True dan False | Sesuai |
| 10 | Mobil menabrak pejalan kaki | `crashed` +1; teks "TERTABRAK!" tampil 1 detik; pejalan kaki hilang | `crashed` 1/3; teks tampil (Gambar 5.5) | Sesuai |
| 11 | Pejalan kaki mencapai seberang | `saved` +1; pejalan kaki hilang | `saved` bertambah sampai 10 pada simulasi | Sesuai |
| 12 | Kondisi kalah lalu mengulang | layar akhir tampil sekali; SPASI memulai permainan baru tanpa kalibrasi | hitungan state `menu` 1, kalibrasi 63, `game` 436, `over` 1; setelah SPASI `game` berjalan lagi tanpa kalibrasi | Sesuai |
| 13 | Tampilan menang dan kalah | "KAMU MENANG!" hijau saat `saved` = 10; "GAME OVER" merah saat `crashed` = 3 | menang: 4.747 piksel hijau dan 0 merah; kalah: 3.544 piksel merah dan 0 hijau | Sesuai |
| 14 | Memilih kamera OBS Virtual Camera lewat nama | kamera terbuka dan game loop berjalan | `main()` dengan argumen `"OBS Virtual Camera"` berjalan 9 frame tanpa galat; `"obs"` dan indeks `4` juga terbuka melalui DirectShow dengan frame 640 × 480 | Sesuai |
| 15 | Indeks atau nama kamera tidak valid | pesan kesalahan menyertakan daftar kamera | indeks 9: pesan "Kamera 9 tidak bisa dibuka" berisi daftar 5 perangkat dan contoh perintah; nama "kamera ngawur" memberi pesan serupa | Sesuai |
| 16 | Indeks 0 gagal dibuka dengan DirectShow | beralih ke backend Media Foundation | indeks 0 terbuka melalui MSMF; frame 640 × 480 terbaca (citra placeholder DroidCam) | Sesuai |

### 5.3 Pengujian Deteksi Warna Tangan

Pengujian ini memakai frame sintetis berukuran 110 × 110 piksel berisi dua warna (latar dan tangan) ditambah noise Gaussian dengan simpangan baku 15 per kanal. Kalibrasi meniru tangan yang mengisi 90% kotak sehingga rata-rata `hand` merupakan campuran 90% warna tangan dan 10% latar. Tabel 5.2 menunjukkan rasio yang diukur untuk berbagai tingkat kontras dan cakupan tangan sebenarnya.

**Tabel 5.2** Rasio terukur terhadap cakupan tangan sebenarnya pada beberapa tingkat kontras

| Kontras (BGR latar → BGR tangan) | 30% | 40% | 50% | 60% | 80% |
|:---------------------------------|:---:|:---:|:---:|:---:|:---:|
| Tinggi: (100, 100, 100) → (60, 130, 220) | 0,30 | 0,39 | 0,49 | 0,60 | 0,79 |
| Sedang: (140, 140, 140) → (110, 150, 200) | 0,31 | 0,40 | 0,50 | 0,60 | 0,79 |
| Rendah: (150, 150, 150) → (125, 145, 180) | 0,36 | 0,44 | 0,52 | 0,60 | 0,76 |
| Sangat rendah: (150, 150, 150) → (140, 152, 168) | 0,42 | 0,47 | 0,52 | 0,57 | 0,68 |

Pada kontras tinggi dan sedang, rasio mengikuti cakupan tangan dengan selisih paling banyak 0,01 (cakupan 40% terbaca 0,39–0,40 dan cakupan 60% terbaca 0,60). Hal ini sesuai teori: apabila warna piksel hanya merupakan campuran dua warna acuan, bidang keputusan yang membagi dua jarak kedua rata-rata selalu berada di tengah, sehingga proporsi piksel yang diklasifikasikan sebagai tangan sama dengan cakupan sebenarnya. Pada kontras rendah, noise membuat rasio cenderung lebih tinggi daripada cakupan ketika tangan sedikit (cakupan 30% terbaca 0,36–0,42) dan lebih rendah ketika tangan banyak (cakupan 80% terbaca 0,68–0,76). Meskipun demikian, dengan ambang default 0,30, tangan yang menutupi 30% kotak tetap terdeteksi pada semua tingkat kontras yang diuji.

Uji tambahan menunjukkan bahwa mengubah cakupan tangan saat kalibrasi dari 50% sampai 80% tidak mengubah rasio yang diukur, yaitu tetap 0,30; 0,40; 0,49; 0,60; dan 0,79 untuk cakupan 30% sampai 80%. Dengan demikian, penurunan keandalan lebih disebabkan oleh noise dan kontras rendah antara warna kulit dan latar daripada seberapa penuh kotak saat kalibrasi. Instruksi untuk memenuhi kotak dengan tangan tetap dianjurkan agar rata-rata `hand` mendekati warna kulit murni.

### 5.4 Penyetelan Keseimbangan Permainan

Sebelum angka akhir ditetapkan, dilakukan penyetelan terhadap tiga parameter kesulitan: `CAR_GAP`, `CAR_SPEED`, dan `PED_SPEED`. Setiap kombinasi disimulasikan dengan 4 benih acak, masing-masing 120 detik (total 480 detik), memakai kebijakan pemain "cukup terampil" yang dijelaskan pada Subbab 5.1. Hasilnya berupa jumlah pejalan kaki yang selamat dan tertabrak seperti pada Tabel 5.3.

**Tabel 5.3** Hasil simulasi penyetelan keseimbangan permainan (4 benih × 120 detik)

| `CAR_GAP` (detik) | `CAR_SPEED` (px/s) | `PED_SPEED` (px/s) | Selamat | Tertabrak | Catatan |
|:---:|:---:|:---:|:---:|:---:|:-------|
| 2,4–4,0 | 95–165 | 85–115 | 15 | 108 | terlalu sulit |
| 2,4–4,0 | 95–165 | 105–135 | 29 | 126 | terlalu sulit |
| 2,4–4,0 | 120–200 | 85–115 | 63 | 143 | terlalu sulit |
| 2,4–4,0 | 120–200 | 105–135 | 70 | 131 | terlalu sulit |
| 3,5–5,5 | 95–165 | 85–115 | 137 | 79 | terlalu sulit |
| 3,5–5,5 | 95–165 | 105–135 | 145 | 82 | terlalu sulit |
| 3,5–5,5 | 120–200 | 85–115 | 152 | 79 | terlalu sulit |
| **3,5–5,5** | **120–200** | **105–135** | **178** | **51** | **dipilih** |
| 4,5–6,5 | 95–165 | 85–115 | 183 | 48 | cukup mudah |
| 4,5–6,5 | 95–165 | 105–135 | 186 | 41 | cukup mudah |
| 4,5–6,5 | 120–200 | 85–115 | 191 | 40 | cukup mudah |
| 4,5–6,5 | 120–200 | 105–135 | 204 | 32 | terlalu mudah |

Kombinasi yang dipilih adalah `CAR_GAP` 3,5–5,5 detik, `CAR_SPEED` 120–200 piksel/detik, dan `PED_SPEED` 105–135 piksel/detik. Pada kombinasi ini, dari 480 detik simulasi tercatat 178 pejalan kaki selamat (0,37 per detik, setara 10 pejalan kaki dalam sekitar 27 detik) dan 51 tertabrak (satu tabrakan setiap 9,4 detik, setara tiga tabrakan dalam sekitar 28 detik). Artinya kemenangan dan kekalahan sama-sama mungkin terjadi sehingga permainan terasa menegangkan. Pemain manusia yang waktu reaksinya lebih lambat daripada kebijakan simulasi cenderung menyelesaikan permainan dalam 30 sampai 60 detik.

Sebagai pembanding, kombinasi dengan jarak antarmobil rapat 2,4–4,0 detik serta kecepatan tinggi (120–200 dan 105–135) hanya menghasilkan 70 selamat dan 131 tertabrakan; tiga tabrakan terjadi dalam sekitar 11 detik sehingga permainan terasa terlalu sulit. Sebaliknya kombinasi 4,5–6,5 detik, 120–200, dan 105–135 menghasilkan 204 selamat dan 32 tertabrakan; satu tabrakan baru terjadi setiap 15 detik sehingga permainan terasa terlalu mudah.

### 5.5 Tampilan Hasil

Gambar 5.1 sampai Gambar 5.6 memperlihatkan tampilan program yang dihasilkan oleh fungsi render asli.

![Gambar 5.1 Layar menu: judul permainan, ringkasan tiga langkah kalibrasi, dan ajakan menekan SPASI.](laporan/img/fig_menu.png)

![Gambar 5.2 Empat keadaan layar kalibrasi: langkah 1 menunggu SPASI, langkah 2 menunggu SPASI, langkah 2 sedang merekam (60%), dan langkah 3 menunggu SPASI.](laporan/img/fig_kalibrasi.png)

![Gambar 5.3 Jendela Kamera: kiri saat kalibrasi langkah 2 (kotak KIRI disorot kuning sebagai kotak aktif), kanan saat permainan (KIRI 1 dengan 58% dan KANAN 0 dengan 22%).](laporan/img/fig_kamera.png)

![Gambar 5.4 Tampilan permainan saat berjalan: HUD di kiri atas, mode JALAN di kanan atas, dua pejalan kaki di zebra cross, mobil mendekat, serta skor Selamat 3/10 dan Tertabrak 0/3.](laporan/img/fig_game.png)

![Gambar 5.5 Umpan balik ketika pejalan kaki tertabrak: teks "TERTABRAK!" tampil di bagian atas dan penghitung Tertabrak bertambah menjadi 1/3.](laporan/img/fig_tabrakan.png)

![Gambar 5.6 Layar akhir: menang (kiri) dan kalah (kanan), lengkap dengan ringkasan skor dan pilihan tombol.](laporan/img/fig_over.png)

### 5.6 Pembahasan

**Ambang deteksi 0,30.** Pada versi awal, ambang ditetapkan 0,50. Pengujian pemakaian menunjukkan bahwa tangan yang secara visual tampak memenuhi sebagian besar kotak kadang terukur di bawah 50% sehingga kotak tidak aktif. Penyebabnya antara lain: (1) rata-rata tangan hasil kalibrasi dapat tercampur warna latar bila saat kalibrasi tangan tidak menutup seluruh kotak atau bergerak; (2) bayangan dan tepi tangan membuat sebagian piksel kulit lebih dekat ke warna latar; dan (3) kontras rendah antara kulit dan latar menurunkan rasio pada cakupan tinggi, sebagaimana terlihat pada Tabel 5.2 (cakupan 80% terbaca 0,68–0,76). Dengan menurunkan nilai default menjadi 0,30, tangan yang menutupi sekitar sepertiga kotak sudah cukup untuk mengaktifkan kontrol, dan tombol `[` serta `]` memungkinkan penyesuaian pada kondisi ruangan yang berbeda. Risikonya adalah positif palsu bila terdapat benda berwarna mirip kulit di dalam kotak. Risiko ini ditekan oleh kalibrasi latar dan dapat diatasi pemain dengan menaikkan ambang memakai tombol `]`.

**Kamera dan OBS Virtual Camera.** Pada komputer uji, indeks 0 menunjuk ke DroidCam Video yang tidak aktif, sehingga DirectShow tidak dapat membuka indeks 0. Program menanggapinya dengan mencoba backend Media Foundation yang berhasil membuka perangkat tersebut, meskipun hanya menampilkan citra placeholder DroidCam. OBS Virtual Camera sendiri berada pada indeks 4. Pencocokan nama melalui `pygrabber` membuat perintah `python main.py "OBS Virtual Camera"` atau `python main.py obs` langsung memilih kamera yang benar, sedangkan pesan kesalahan yang menyertakan daftar lima perangkat dan contoh perintah memudahkan pengguna memilih indeks yang tepat. Satu hal yang perlu diperhatikan saat memakai OBS: adegan OBS harus berisi sumber gambar, misalnya Media Source berisi video tangan atau ponsel sebagai kamera, sebelum kalibrasi. Bila OBS mengeluarkan frame hitam, kalibrasi latar dan kalibrasi tangan akan merekam warna yang sama sehingga rasio tidak bermakna. Petunjuk ini sudah ditulis di `README.md`.

**Keseimbangan permainan.** Penyetelan pada Subbab 5.4 menunjukkan bahwa parameter tengah (jarak antarmobil 3,5–5,5 detik, mobil 120–200 piksel/detik, pejalan kaki 105–135 piksel/detik) memberikan peluang menang dan kalah yang sebanding. Aturan menang 10 pejalan kaki selamat dan kalah 3 kali tertabrak membuat setiap tabrakan terasa berarti dan setiap pejalan kaki yang selamat memberi kemajuan yang terlihat pada HUD. Kedua angka tersebut berupa konstanta sehingga dapat dipercepat untuk keperluan demonstrasi, misalnya `WIN_SAVED = 5` dan `MAX_CRASH = 2`.

**Keterbatasan.** Deteksi hanya membandingkan warna terhadap acuan hasil kalibrasi; bila pencahayaan berubah setelah kalibrasi, rasio dapat bergeser dan pengguna perlu menekan R untuk kalibrasi ulang atau menyesuaikan ambang. Latar yang berwarna mirip kulit, misalnya kayu berwarna hangat, berpotensi menimbulkan positif palsu. Karena keputusan diambil per frame tanpa penghalusan temporal, noise kamera dapat membuat status kotak berkedip sesaat. Permainan juga baru diuji dengan kamera tiruan dan kamera virtual, belum dengan sekelompok pengguna nyata.

---

## 6. Kesimpulan dan Saran

### 6.1 Kesimpulan

1. Mini game simpang jalan berhasil dibangun dalam satu berkas `main.py` (± 410 baris) tanpa pipeline, hanya memakai OpenCV, NumPy, dan pygrabber. Alur menu → kalibrasi tiga langkah → permainan → layar akhir → ulangi atau kalibrasi ulang berjalan sesuai rancangan.
2. Deteksi warna tangan dengan kalibrasi tiga langkah, klasifikasi jarak terdekat per piksel, dan majority vote mampu membedakan kotak kosong, kotak terisi penuh, dan kotak terisi sebagian (rasio 0,708 untuk cakupan 70%; 0,633 untuk kalibrasi elips). Ambang default 0,30 dengan pengubah langsung `[` dan `]` membuat deteksi responsif. Rasio mengikuti cakupan tangan dengan baik pada kontras tinggi dan sedang, serta cenderung melebih-lebihkan pada cakupan kecil ketika kontras rendah.
3. Aturan kontrol kiri = berhenti, kanan = jalan, dan keduanya sama = acak bekerja sesuai rancangan dan terverifikasi melalui pengujian. Kondisi menang (10 pejalan kaki selamat) dan kalah (3 tertabrak), layar akhir, serta mekanisme mengulang tanpa kalibrasi ulang berjalan dengan benar.
4. Penyetelan melalui simulasi menghasilkan kombinasi `CAR_GAP` 3,5–5,5 detik, `CAR_SPEED` 120–200 piksel/detik, dan `PED_SPEED` 105–135 piksel/detik yang seimbang. Pemilihan kamera berbasis indeks atau nama dengan cadangan backend DirectShow ke Media Foundation serta pesan daftar kamera terbukti memudahkan penggunaan OBS Virtual Camera.

### 6.2 Saran

1. Menambahkan penghalusan temporal, misalnya rata-rata bergerak rasio selama beberapa frame, atau segmentasi warna yang lebih tahan perubahan cahaya (rentang HSV adaptif) untuk mengurangi kedipan deteksi.
2. Menambah ragam kontrol, misalnya dua tangan sekaligus, lambaian, atau zona tambahan, agar permainan lebih kaya.
3. Menambahkan efek suara, animasi, atau gambar sprite agar tampilan lebih menarik, serta menyimpan skor tertinggi.
4. Menguji dengan sejumlah pengguna nyata pada berbagai kondisi pencahayaan untuk mengukur keandalan dan kenyamanan bermain secara subjektif.
5. Menambahkan pengujian otomatis (unit test) untuk `hand_ratio`, `overlap`, dan aturan `Game.update` agar perubahan parameter di kemudian hari tidak merusak perilaku yang sudah benar.

---

## Referensi

1. Bradski, G. (2000). The OpenCV Library. Dr. Dobb's Journal of Software Tools, 25(11), 120–125.
2. OpenCV. OpenCV Documentation — Video I/O: cv::VideoCapture. https://docs.opencv.org/4.x/d8/dfe/classcv_1_1VideoCapture.html
3. NumPy Developers. NumPy Documentation. https://numpy.org/doc/
4. pygrabber. pygrabber — Python package for DirectShow device enumeration. https://pypi.org/project/pygrabber/
5. OBS Project. OBS Studio — Virtual Camera. https://obsproject.com/
6. Gonzalez, R. C., & Woods, R. E. (2018). Digital Image Processing (4th ed.). Pearson.
7. Duda, R. O., Hart, P. E., & Stork, D. G. (2001). Pattern Classification (2nd ed.). Wiley.
8. Microsoft. DirectShow dan Media Foundation (dokumentasi Windows). https://learn.microsoft.com/windows/win32/directshow/directshow

---

## Lampiran A. Cara Menjalankan

Kode sumber dan laporan tersedia di repositori https://github.com/honsda/pcv-proj-1.

```bash
pip install -r requirements.txt
python main.py
python main.py "OBS Virtual Camera"
python main.py 4
```

1. Pasang pustaka dengan `pip install -r requirements.txt`.
2. Jalankan `python main.py` (memakai kamera default `CAMERA = 0`), atau sebutkan indeks/nama kamera lewat argumen, misalnya `python main.py "OBS Virtual Camera"`.
3. Pada layar menu, tekan SPASI untuk mulai.
4. Ikuti tiga langkah kalibrasi; tekan SPASI pada tiap langkah untuk merekam 20 frame: kosongkan kedua kotak, angkat tangan di kotak KIRI, lalu angkat tangan di kotak KANAN.
5. Saat bermain, letakkan tangan di kotak KIRI untuk menghentikan pejalan kaki, di kotak KANAN untuk menjalankan, atau kosongkan keduanya untuk mode acak. Gunakan `[` dan `]` bila perlu menurunkan atau menaikkan ambang.
6. Setelah menang atau kalah, tekan SPASI untuk bermain lagi atau R untuk kalibrasi ulang. Tekan q atau ESC untuk keluar.

Isi repositori: `main.py` (seluruh logika dan tampilan), `requirements.txt` (daftar pustaka), `README.md` (petunjuk singkat), serta folder `laporan/` yang berisi laporan ini (`LAPORAN.docx`, `LAPORAN.md`) dan gambar-gambar (`img/`).
