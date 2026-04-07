# 🧩 Maze Solver Animation (Python)

Proyek ini adalah simulasi pencarian jalan keluar di dalam labirin (maze) menggunakan algoritma **DFS (Depth-First Search)** dengan struktur data **Stack**. Program ini menampilkan proses pencarian secara visual di terminal menggunakan warna-warna ANSI.

## 🚀 Fitur Utama
* **Visualisasi Real-time:** Anda bisa melihat langkah demi langkah saat program mencoba menemukan jalan keluar.
* **Warna ANSI:** Menggunakan blok warna di terminal agar labirin mudah dibaca:
  * 🟦 **Biru:** Tembok/Dinding (`#`)
  * ⬜ **Putih:** Jalan kosong (` `)
  * 🟩 **Hijau:** Titik Mulai (`S`)
  * 🟧 **Oranye:** Titik Keluar (`E`)
  * 🟥 **Merah:** Jalur yang sudah dilewati (`*`)

## 🛠️ Cara Kerja Algoritma
Program ini menggunakan pendekatan **Stack (LIFO - Last In First Out)** untuk mengeksplorasi labirin:
1. **Mencari Titik Start:** Program memindai peta untuk menemukan karakter `.`.
2. **Eksplorasi:** Dari posisi saat ini, program mengecek 4 arah (atas, bawah, kiri, kanan).
3. **Tracking:** Setiap langkah yang diambil disimpan ke dalam *Stack*. Jika menemui jalan buntu, program akan kembali (*backtrack*) dan mencoba jalur lain.
4. **Delay:** Menggunakan `time.sleep(0.05)` agar mata manusia bisa mengikuti gerakan pencariannya.



## 📋 Prasyarat
* **Python 3.x** terinstal di komputer Anda.
* Terminal/Command Prompt yang mendukung warna ANSI (Windows 10+, macOS, atau Linux).

## 🏃 Cara Menjalankan
1. Clone repositori ini atau download filenya.
2. Buka terminal di folder tersebut.
3. Jalankan perintah:
   ```bash
   python animasimazesholver.py
