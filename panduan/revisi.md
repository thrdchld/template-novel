# Panduan: Revisi (FASE revisi)

Perintah: `REVISI BAB [n]: [alasan]`.

1. STATE: FASE = revisi, LANGKAH SAAT INI = "revisi bab n".
2. Baca sesuai INDEKS.md (revisi bab n). Tulis ulang sesuai alasan. Commit terpisah: `revisi bab n: alasan`.
3. **Periksa dampak:** lewat catatan/ringkasan.md, catatan/pelacak.md, catatan/subplot.md, catatan/indeks-entitas.md, dan pencarian kata kunci di `novel/bab/`. Daftar bab setelah n yang mungkin terpengaruh (nama, kejadian, status tokoh, benang merah, subplot). Simpan di `laporan/dampak-revisi-bab-n.md`. Jangan langsung menulis ulang semuanya.
4. Tanya pengguna: bab terdampak mana yang ditulis ulang, mana yang cukup ditambal.
5. Setelah setuju, perbarui ringkasan, pelacak, subplot, arc, bible, outline, keputusan, STATE. Kembalikan FASE = menulis.

## Perubahan besar (akhir cerita, sifat tokoh, aturan dunia, arah subplot)
Jelaskan dulu bab yang terdampak, sarankan mengerjakan di branch, tunggu persetujuan.

## Menyisipkan, memecah, atau menggabung bab
- Jangan ganti nama file bab yang sudah ada. ID file permanen.
- Bab sisipan memakai ID baru (mis. `bab-0051.md`), urutannya diatur di `catatan/outline.md` (kolom urutan) dan front matter `urutan`.
- Penomoran ulang tampilan hanya dengan persetujuan, di commit tersendiri.
