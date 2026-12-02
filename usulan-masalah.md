# Usulan Masalah (Tahap 1)

**Konteks dan pengguna:** Mahasiswa yang punya target IPK (misalnya syarat beasiswa, predikat kelulusan, atau target pribadi) dan akan mengambil mata kuliah semester berikutnya.

**Masalah sehari-hari:** Mahasiswa umumnya hanya tahu IPK saat ini, tetapi tidak tahu berapa nilai rata-rata yang harus diraih semester depan agar IPK mencapai target. Pertanyaan ini muncul setiap awal semester, dan sudah lama terjadi, tetapi belum ada alat sederhana yang menjawabnya.

**Cara saat ini:** Menghitung manual dengan kalkulator, menebak, atau bertanya ke teman. Hitungan manual rawan salah karena harus menimbang bobot SKS.

**Bukti empathize:** 30 November 2026. Saya menyurvei seorang teman (identitas dirahasiakan). Ia ingin IPK di atas 3,5 untuk kelulusan, tetapi bingung berapa nilai yang harus diraih karena tidak ada alat untuk membantu menghitung, dan ia penasaran dengan alat yang bisa menjawabnya. Dari sini saya menyimpulkan program perlu menghitung IPK sekarang dan nilai minimal yang dibutuhkan agar target tercapai.

**Solusi dan manfaat:** Program menghitung IPK sekarang, lalu menghitung nilai rata-rata minimal yang dibutuhkan pada SKS yang akan diambil agar target tercapai (atau memberi tahu bila target tidak mungkin dicapai). Ini yang membedakannya dari kalkulator IPK biasa: program menjawab "nilai minimal berapa yang harus saya capai", bukan hanya "IPK saya berapa".

**Batasan (ruang lingkup):**
- Cakupan: satu pengguna pada satu waktu, skala nilai 0-4 (skala IPK 4,0 yang umum dipakai di perguruan tinggi di Indonesia), mata kuliah dikenali lewat kode angka.
- Di luar cakupan: konversi huruf mutu (A, B, C), perhitungan per semester, mata kuliah yang diulang, dan aturan khusus kampus tertentu.
- Penyimpanan data: hanya di memori sementara (array), belum memakai file atau database, sehingga data hilang saat program ditutup.
- Platform: terminal, tanpa tampilan grafis dan tanpa internet.

**Rencana data:** 3 array paralel (`kode`, `sks`, `nilai`), kapasitas 20, 5 data contoh.
**Sorting:** bubble sort dari nilai tertinggi.
**Searching:** linear search berdasarkan kode.
