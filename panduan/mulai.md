# Panduan: Mulai (FASE belum-mulai)

1. Tanya: "Kamu sekarang ada di posisi mana?"
   - A. Baru punya keinginan atau ide kasar → FASE = diskusi-ide, mulai tahap 1.
   - B. Premis ada, jalan cerita belum jelas → diskusi-ide, mulai tahap 3.
   - C. Ide, tokoh, alur sudah jelas → FASE = persiapan.
   Jika pengguna hanya bilang "mau bikin novel" atau langsung mengetik `DISKUSI`, mulai dari A. Jangan langsung menulis bab.
2. Tanyakan satu hal tambahan: apakah ini untuk web novel rilis berkala? (Jika ya, hook akhir bab dan arc diberlakukan penuh; ini default.)
3. **Izin tulis (tanpa tindakan otomatis).** Jangan membuat commit uji sendiri. Brainstorming di chat tidak butuh izin tulis.
   - Saat pertama kali ada hal yang perlu disimpan, tanya sekali: "Boleh aku uji tulis dengan file sementara `uji-izin.txt`, lalu kuhapus?"
   - Jika pengguna setuju: buat, commit, pastikan berhasil, hapus dengan commit berikutnya.
   - Jika pengguna tidak setuju atau alatmu hanya bisa membaca: pakai mode chat (lihat AGENT.md bagian 4) dan katakan terus terang bahwa belum ada yang tersimpan.
   - Jika penulisan gagal: laporkan GAGAL DI-COMMIT, jangan melanjutkan seolah-olah tersimpan.
4. Ingatkan satu kali: repo sebaiknya privat untuk novel yang belum terbit.
5. Perbarui STATE (FASE, LANGKAH SAAT INI, FILE UNTUK LANGKAH BERIKUTNYA, `diubah` diisi tanggal dan nama alat). Commit `mulai: posisi dipilih`.
