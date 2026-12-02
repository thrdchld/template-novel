# Panduan: Mulai (FASE belum-mulai)

Urutan di bawah ini berlaku. Jangan menulis atau commit apa pun sebelum langkah 4.

1. Tanya: "Kamu sekarang ada di posisi mana?"
   - A. Baru punya keinginan atau ide kasar → FASE berikutnya = diskusi-ide, mulai tahap 1.
   - B. Premis ada, jalan cerita belum jelas → diskusi-ide, mulai tahap 3.
   - C. Ide, tokoh, alur sudah jelas → FASE berikutnya = persiapan.
   Jika pengguna hanya bilang "mau bikin novel" atau langsung mengetik `DISKUSI`, mulai dari A. Jangan langsung menulis bab.
   Jawaban pengguna (A/B/C) dianggap persetujuan untuk lanjut. Tidak perlu meminta "lanjut" lagi.
2. Tanyakan satu hal tambahan: apakah ini untuk web novel rilis berkala? (Jika ya, hook akhir bab dan arc diberlakukan penuh; ini default.)
3. Ingatkan satu kali: repo sebaiknya privat untuk novel yang belum terbit.
4. **Menyimpan STATE (hanya jika boleh dan bisa).**
   - Brainstorming di chat tidak butuh izin tulis. Jangan menyimpan apa pun sebelum ada sesuatu yang layak disimpan.
   - Saat pertama kali perlu menyimpan, cek kemampuan alatmu. Jika alatmu hanya bisa membaca: lewati langkah penyimpanan, tampilkan isi STATE terbaru di chat, katakan "DITULIS DI CHAT (belum tersimpan)", dan pakai mode chat (AGENT.md bagian 4). Jangan commit.
   - Jika alatmu bisa menulis: tanya sekali, "Boleh aku uji tulis dengan file sementara `uji-izin.txt`, lalu kuhapus?"
     - Setuju: buat, commit, pastikan berhasil, hapus dengan commit berikutnya. Gagal: laporkan GAGAL DI-COMMIT dan pakai mode chat.
     - Tidak setuju: jangan uji. Pakai mode chat sampai pengguna mengizinkan menyimpan, lalu verifikasi lewat penyimpanan pertama yang disetujui.
   - Jika penulisan berhasil dikonfirmasi: perbarui STATE (FASE, LANGKAH SAAT INI, FILE UNTUK LANGKAH BERIKUTNYA, `diubah` diisi tanggal dan nama alat) dan commit `mulai: posisi dipilih`.
