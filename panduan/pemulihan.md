# Panduan: Pemulihan

| Masalah | Tindakan |
|---|---|
| Commit salah | `git revert` (jangan hapus riwayat). Lapor ke pengguna. |
| STATE rusak/ketinggalan | Bangun ulang dari commit terakhir berpesan "disetujui" dan isi folder `novel/bab/`. Tampilkan hasilnya ke pengguna sebelum commit. |
| Sesi putus saat menulis | Cek STATE (MENUNGGU PERSETUJUAN / LANGKAH SAAT INI) dan file bab berstatus `draf`. Tanya pengguna: lanjutkan, ulang, atau buang draf. |
| STATE bilang selesai tapi file tidak ada | Lapor, jangan menebak. Pengguna memutuskan. |
| Bab disisipkan/penomoran kacau | Rujuk catatan/outline.md kolom urutan; ID file tidak diubah. |
| Dua alat mengubah repo bersamaan | Ikuti AGENT.md bagian 7. |
| Catatan membengkak | `PADATKAN`; pindahkan isi STATE berlebih ke file lain. |
