# PCV Project 1 — Mini Game Simpang Jalan

Game sederhana pakai kamera. Mobil (kotak warna acak) lewat di jalan, pejalan
kaki menyeberang lewat zebra cross. Kamu mengatur pejalan kaki dengan
**warna tangan** di dua kotak deteksi.

| Kotak | Kondisi | Pejalan kaki |
|-------|---------|--------------|
| KIRI  | true  | berhenti |
| KANAN | true  | jalan |
| dua-duanya / tidak ada | — | jalan secara acak |

Kena mobil = **Tertabrak**, sampai seberang = **Selamat**.

**Menang** kalau 10 pejalan kaki selamat. **Kalah** kalau 3 kali tertabrak.
Setelah selesai: `SPASI` = main lagi, `R` = kalibrasi ulang.

## Jalankan

```bash
pip install -r requirements.txt
python main.py
```

## Alur

1. **Menu** — tekan `SPASI` untuk mulai.
2. **Kalibrasi** (3 langkah, tiap langkah tekan `SPASI` untuk merekam ±0,7 detik):
   1. kosongkan kedua kotak → direkam sebagai "tidak ada tangan"
   2. angkat tangan di kotak **KIRI** → direkam sebagai "ada tangan"
   3. angkat tangan di kotak **KANAN** → direkam sebagai "ada tangan"
3. **Game** — kotak dianggap `1` (true) kalau cukup banyak isinya mirip warna
   tangan hasil rekaman, bukan warna kotak kosong hasil rekaman (default 30%).

Saat kalibrasi, kotak yang sedang direkam ditandai kuning di jendela **Kamera**.
Tekan `R` saat bermain untuk kalibrasi ulang. `q` / `ESC` untuk keluar.

## Tes pakai OBS Virtual Camera

1. Buka OBS, tambah sumber (mis. **Media Source** berisi video tangan, atau
   **Video Capture Device**).
2. Klik **Start Virtual Camera** di panel Controls.
3. Jalankan game dengan kamera OBS:

```bash
python main.py "OBS Virtual Camera"
```

Atau set `CAMERA = "OBS Virtual Camera"` di `main.py`.

Kalau mau pakai index angka:

```bash
python -c "from pygrabber.dshow_graph import FilterGraph; print(FilterGraph().get_input_devices())"
python main.py 4
```

Nama kamera dicocokkan tanpa peduli huruf besar/kecil, jadi `"obs"` juga bisa.
Resolusi OBS (mis. 1920x1080) otomatis diperkecil ke 360x270 untuk deteksi.

## Kalau kamera tidak bisa dibuka

Pesan errornya sudah menampilkan daftar kamera beserta index-nya, contoh:

```
Kamera 0 tidak bisa dibuka.
Kamera terdeteksi:
  0  DroidCam Video
  1  DroidCam Source 3
  2  Camera (NVIDIA Broadcast)
  3  DroidCam Source 2
  4  OBS Virtual Camera
Contoh: python main.py 4   atau   python main.py "OBS Virtual Camera"
```

Pilih salah satu index / nama itu. `python main.py` tanpa argumen memakai
`CAMERA` di `main.py` (default `0`).

## Tips

- Rekam dengan latar kotak yang tidak berubah-ubah (dinding polos paling aman).
- Isi kotak dengan tangan. Angka `(%)` di jendela Kamera = porsi kotak yang
  mirip warna tangan hasil rekaman. Kalau terasa kurang sensitif, tekan `[`
  saat bermain atau turunkan `HAND_MAJORITY`.
- Kalau warna tangan mirip latar, deteksi jadi ragu-ragu; pakai sarung tangan
  atau kertas warna yang kontras.

## Pengaturan di `main.py`

- `REC_FRAMES` — jumlah frame yang direkam per langkah kalibrasi.
- `HAND_MAJORITY` — porsi minimal kotak yang harus mirip tangan (default 0,30).
  Saat bermain bisa diubah langsung: `[` turunkan, `]` naikkan (langkah 5%).
- `BOX_LEFT`, `BOX_RIGHT` — posisi & ukuran kotak di tampilan kamera.
- `CAMERA` — index angka (`0`, `1`, ...) atau nama kamera (`"OBS Virtual Camera"`).
  Bisa juga lewat terminal: `python main.py "OBS Virtual Camera"`.
- `CAR_GAP`, `CAR_SPEED`, `PED_SPEED`, `MAX_PEDS` — tingkat kesulitan.
- `WIN_SAVED` — jumlah pejalan kaki selamat untuk menang (default 10).
- `MAX_CRASH` — jumlah tertabrak sebelum kalah (default 3).

## Laporan

Laporan proyek (bahasa Indonesia) ada di:

- [`laporan/LAPORAN.docx`](laporan/LAPORAN.docx) — versi dokumen (Word/PDF)
- [`LAPORAN.md`](LAPORAN.md) — versi Markdown (tampil langsung di GitHub)
- `laporan/img/` — gambar tampilan menu, kalibrasi, kamera, permainan, dan layar akhir

## Isi folder

```
main.py            satu file, semua logika + tampilan (tanpa pipeline)
requirements.txt   opencv-python, numpy, pygrabber
README.md          petunjuk singkat
LAPORAN.md         laporan proyek (Markdown)
laporan/           LAPORAN.docx + img/
```
