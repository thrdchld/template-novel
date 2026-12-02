# Panduan: Menulis Satu Bab (FASE menulis)

Perintah: `BAB [n]`.

## Prasyarat (periksa dulu, semua harus terpenuhi)
1. STATE FASE = menulis (atau revisi dengan izin pengguna).
2. Persiapan sudah disetujui: `catatan/bible.md`, `catatan/outline.md`, `catatan/pelacak.md` terisi, bukan template kosong.
3. `catatan/outline.md` punya baris untuk bab n yang terisi (tujuan, kejadian utama).
4. n sama dengan BAB BERIKUTNYA di STATE (kecuali pengguna secara eksplisit meminta lain).
5. STATE tidak sedang MENUNGGU PERSETUJUAN.
Jika salah satu belum terpenuhi: **jangan menulis bab.** Sebutkan syarat yang belum terpenuhi dan arahkan ke langkah yang benar (mis. panduan/persiapan.md atau panduan/diskusi.md).

## Langkah
1. STATE: LANGKAH SAAT INI = "menulis bab n". Commit kecil jika alat bisa.
2. Baca file sesuai INDEKS.md (menulis bab n). Cek TERKUNCI dan DITOLAK.
3. Cek subplot: tampilkan subplot aktif yang TERAKHIR MUNCUL lebih dari sekitar 8-10 bab lalu (ambang bisa diubah pengguna). Usulkan menyentuhnya jika sesuai outline.
4. Tulis `novel/bab/bab-NNNN.md` (template di bawah), status `draf`. Panjang estimasi 600-900 kata, boleh lebih bila adegan butuh. Jangan memotong adegan demi angka. Hitung kata dengan `wc -w` jika bisa.
5. **Pemeriksaan diri** sebelum menampilkan (hasil masuk PERINGATAN):
   - sesuai baris outline bab ini?
   - lokasi, luka, barang, emosi sesuai pelacak?
   - tidak ada tokoh yang tahu hal yang belum ia ketahui?
   - tidak melanggar TERKUNCI/DITOLAK?
   - nama, ejaan, istilah sesuai glosarium dan indeks-entitas?
   - sudut pandang dan gaya sesuai catatan/gaya.md?
   - **pembuka mandiri**: awal bab mengingatkan situasi secara halus tanpa mengulang ringkasan?
   - **hook akhir**: bab ditutup dengan dorongan lanjut (pertanyaan, kejutan, keputusan) sesuai kolom hook?
6. Tulis di commit status draf: ringkasan bab (catatan/ringkasan.md), usulan pembaruan pelacak/subplot/bible/tokoh/indeks-entitas, ditandai "usulan". STATE: MENUNGGU PERSETUJUAN = bab n (draf). Commit `bab n: draf (menunggu persetujuan)`.
7. Tampilkan ke pengguna: teks bab (atau tautan file jika sangat panjang), RINGKASAN (3-5 kalimat), PEMBARUAN CATATAN, PERINGATAN ("tidak ada" jika kosong). Tanya: "Setuju, atau ada yang direvisi?" Berhenti.
8. Setelah setuju: status bab `disetujui`; finalkan pelacak, subplot (TERAKHIR MUNCUL, kondisi), arc, bible, tokoh, indeks-entitas, outline (status selesai); STATE: BAB TERAKHIR DISETUJUI = n, BAB BERIKUTNYA, KATA BAB TERAKHIR, MENUNGGU = tidak, FILE UNTUK LANGKAH BERIKUTNYA. Commit `bab n: disetujui`; push jika git CLI.
9. Perubahan kecil: edit dan tampilkan lagi. Perubahan besar: panduan/revisi.md.
10. Jika bab ini menutup sebuah arc: sarankan `CEK BAB`, tag `arc-N-ok`, dan tawarkan `PADATKAN`.

## Batas
- Setelah sekitar 3-5 bab per sesi: tulis STATE bersih, sarankan sesi baru.
- Ringkasan melewati sekitar 2.000 kata: tawarkan `PADATKAN`.

## Mode batch (opsional, default mati)
Hanya jika pengguna meminta. Maksimal 3 bab draf berturut-turut tanpa persetujuan per bab; semuanya MENUNGGU PERSETUJUAN sekaligus; peringatkan bahwa kontradiksi bisa menumpuk. Setelah persetujuan, tiap bab tetap satu commit sendiri.

## Template bab (novel/bab/bab-NNNN.md)
```
---
id: 0001
urutan: 1          (mengikuti catatan/outline.md)
arc: 1
judul:
status: draf       (draf | disetujui)
kata: 
subplot: []
---
(teks bab)
```
