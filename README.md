# Presentasi IDS — Intrusion Detection System

Presentasi web interaktif untuk mata kuliah **Keamanan Data & Informasi**, tema **IDS (Intrusion Detection System)**.
Dibuat beginner-friendly: analogi sederhana, simulasi paket data, studi kasus port scanning, dan kuis penutup.
Latar 3D jaringan dibuat dengan **Three.js**.

## Pemateri
1. Alfin Agustiar Pratama
2. Ahlul Nazar Rajab Pulloh
3. Ahmad Rasidi

## Cara pakai saat presentasi
- **→ / Spasi / klik Berikutnya**: slide selanjutnya
- **←**: slide sebelumnya
- **N**: tampilkan/sembunyikan catatan pemateri (speaker notes) tiap slide
- Di HP: geser kiri/kanan
- Slide 5: tombol simulasi paket normal vs paket serangan
- Slide 11: tombol skenario port scanning
- Slide 12: kuis cepat untuk audiens

## Usulan pembagian materi
- **Alfin**: pembuka, analogi, definisi, kenapa perlu, cara kerja + simulasi (slide 1–5)
- **Ahlul**: jenis IDS, metode deteksi, IDS vs IPS vs Firewall (slide 6–8)
- **Ahmad**: contoh tools, kelebihan/keterbatasan, studi kasus, kuis, kesimpulan (slide 9–13)

## Menjalankan lokal
Buka `index.html` di browser, atau:
```bash
npx serve .
```

## Deploy ke Vercel
Repo ini siap deploy sebagai static site (tanpa build command, output = root).
Import repo ini di https://vercel.com/new lalu klik Deploy.
