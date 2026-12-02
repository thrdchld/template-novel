# Repo Web Novel (template)

Repo ini adalah "otak" proyek novelmu. AI membaca dan menulis catatan di sini, jadi tidak perlu salin-tempel.

## Lokasi penting
| Apa | Di mana |
|---|---|
| **Isi novel (bab per bab)** | `novel/bab/bab-0001.md`, `bab-0002.md`, ... |
| **Naskah gabungan final** | `novel/naskah/` |
| Status proyek (dibaca pertama oleh AI) | `STATE.md` |
| Aturan untuk AI | `AGENT.md` |
| Catatan cerita (bible, outline, pelacak, subplot, arc, dll) | `catatan/` |
| Satu file per tokoh | `tokoh/` |
| Panduan per fase (dibaca sesuai fase) | `panduan/` |
| Hasil pengecekan | `laporan/` |

## Cara pakai
1. Buat repo GitHub **privat**, unggah semua isi folder ini ke dalamnya.
2. Ke agen mana pun (Antigravity CLI, ChatGPT dengan GitHub, Gemini task), ketik:

> Repo: [LINK REPO]. Baca AGENT.md lalu STATE.md, lanjutkan.

3. Pertama kali, agen menanyakan posisimu (baru ide, sudah ada premis, atau sudah lengkap). Uji izin tulis hanya dilakukan jika kamu mengizinkan.
4. Tiap bab: agen menulis draf, kamu setujui atau minta revisi. Kamu tidak perlu mengurus file.

## Perintah
`STATUS`, `DISKUSI [topik]`, `UJI CERITA`, `KUNCI IDE`, `BAB [n]`, `REVISI BAB [n]: alasan`, `CEK BAB [a]-[b]`, `PADATKAN`, `TUTUP CERITA`, `NASKAH FINAL`, `BRANCH [nama]`, `GABUNG [nama]`.

## Catatan
- Di Antigravity CLI, cek apakah ada nama file instruksi yang dibaca otomatis. Jika ada, salin isi `AGENT.md` ke sana atau buat rujukan ke `AGENT.md`.
- Satu agen pada satu waktu. Bergantian antar alat boleh.
