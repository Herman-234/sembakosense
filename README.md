# SembakoSense — SLAY HACKS 2026

**AI harga pasar harian — tahu kapan beli, kapan tunggu.**
*On-device AI that reads daily market prices and tells you when to buy and when to wait.*

- Hackathon: [SLAY HACKS 2026](https://slayy-hacks.devpost.com/) — Global AI Hackathon, 7 Nov–7 Des 2026
- Deadline submit: **Selasa 8 Des 2026, 05:00 WIB** (7 Des 17:00 EST)
- Hadiah: **$4.500 cash** (Grand $2.000 / Runner-up $1.200 / 3rd $800 / Best Beginner $500) + sertifikat
- Pemenang diumumkan: 16 Des 2026

## Masalah

Harga sembako di pasar Indonesia naik-turun tajam (cabai bisa 2x dalam seminggu).
Keluarga berpendapatan kecil tidak punya cara untuk tahu apakah harga hari ini
mahal, murah, atau wajar — jadi mereka beli di harga puncak dan uang belanja
cepat habis.

## Solusi

SembakoSense: web app yang mencatat harga harian 6 barang pokok (beras, telur,
minyak, cabai, bawang, gula) lalu memberi **keputusan BELI / TUNGGU / WAJAR**
berdasarkan mesin perkiraan di perangkat:

- **Rata-rata bergerak 7 hari** — harga "normal" barang itu.
- **Perkiraan mean-reversion** — harga cenderung kembali ke rata-rata; perkiraan 3 hari ke depan.
- **Keputusan dari selisih vs rata-rata 7 hari** — harga >8% di atas rata-rata 7 hari = "TUNGGU" (MAHAL), <3% di bawah = "BELI" (MURAH), sisanya "WAJAR".
- Grafik riwayat + perkiraan (canvas, tanpa library).
- **100% on-device**: tanpa server, tanpa akun, tanpa API key — data harga
  tersimpan di HP pengguna (localStorage). Privasi penuh, jalan offline.

## AI yang dipakai (jujur, sesuai aturan)

Mesin statistik di perangkat (moving average + mean-reversion forecast +
anomaly detection, JavaScript murni). Bukan LLM dan bukan klaim palsu —
deskripsi di submission akan menyebut persis metode ini. Pendekatan
mean-reversion yang sama sudah terbukti di kerja forecast kami (mengalahkan
baseline house +12% di kompetisi forecast make.fun).

## Teknologi

HTML + CSS + JavaScript murni. Tanpa framework, tanpa build step, tanpa
server. Deploy: GitHub Pages (link demo live).

## Struktur repo

```
index.html   — app shell (daftar barang, detail, form catat harga)
app.js       — mesin perkiraan + UI + localStorage (kode fresh, bukan salinan)
styles.css   — mobile-first
README.md    — file ini
```

## Rencana build harian (30 Nov–7 Des 2026)

| Hari | Tanggal | Kerja |
|------|---------|-------|
| 1 | Sen 30 Nov | Repo GitHub publik + Pages live + kerangka (file ini) |
| 2 | Sel 1 Des | Mesin perkiraan lengkap + 6 barang + grafik |
| 3 | Rab 2 Des | Tambah barang bebas + riwayat 60 hari + edit/hapus harga |
| 4 | Kam 3 Des | Poles UX: Bahasa Indonesia + Inggris, mode hemat, share hasil |
| 5 | Jum 4 Des | Live test 1 di HP + perbaiki bug |
| 6 | Sab 5 Des | README + docs + screenshots + teks submit (Inggris) |
| 7 | Min 6 Des | Freeze fitur + user rekam demo (video 2–4 mnt) |
| 8 | Sen 7 Des | Submit Devpost **malam 7 Des WIB** (sebelum 05:00 WIB 8 Des) |

Kill switch: bila mesin perkiraan belum jalan 2 Des, potong fitur tambah-barang
dan grafik — submit versi minimal (6 barang + keputusan BELI/TUNGGU).

## Checklist submit (Devpost)

- [ ] Project name + overview (Inggris)
- [ ] Problem and Solution
- [ ] AI Implementation (metode di atas, jujur)
- [ ] Working demo — link GitHub Pages live
- [ ] Screenshots (min. 2: daftar + detail)
- [ ] Source code — link repo GitHub publik + setup instructions
- [ ] Demo video 2–4 mnt (YouTube, direkam user 6 Des)

## Pre-mortem (jujur)

- **Organizer belum terverifikasi sebagai pembayar.** SLAY HACKS diadakan
  "SLAY HACKS Student Community and Organization" — komunitas mahasiswa,
  tanpa riwayat pembayaran hadiah yang bisa diverifikasi. Hadiah $4.500
  **bisa tidak dibayar**. Cara bayar tidak dirinci di halaman resmi.
- **Best Beginner $500 TIDAK bisa dikejar** — syaratnya "built entirely by
  first-time hackathon participants"; peserta sudah pernah submit Codegeist
  dan Kiroween. Target realistis: Grand $2.000 / Runner-up $1.200 / 3rd $800.
- **Kompetisi juri** — tidak ada jaminan menang; ~400+ peserta terdaftar.
- **Kriteria juri ganda**: halaman utama menulis Innovation 25% / Teknis 25% /
  Impact 20% / AI 15% / UX 15%, sedangkan bagian kriteria juri menulis
  30/30/20/20. Keduanya dipakai sebagai panduan; submission menonjolkan
  inovasi + teknis + dampak.
- **Kill switch proyek**: bila Toggle Wars molor melewati 29 Nov, build SLAY
  dipadatkan ke 1–7 Des (potong hari 3–4).

## Lisensi

MIT.
