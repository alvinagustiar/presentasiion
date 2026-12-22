# Presentasi IDS — Intrusion Detection System

Presentasi web interaktif 12 slide untuk mata kuliah **Keamanan Data & Informasi**, tema **IDS**.
Dibangun mengikuti pedoman master spec: palet **Warm Bright Blue** (`#F4F8FB` canvas, `#1D63B8` brand,
`#38A3E8` trafik normal, `#0EA5E9` radar, `#F59E0B` anomali, `#E85D4A` kritis, `#FEF3C7` callout),
metafora **Radar & Penjaga Gedung**, kota mini 3D **Three.js**, beginner-friendly.

Live: https://alvinagustiar.github.io/presentasiion/

Visual: kota mini 3D Three.js berubah per slide mewakili pembahasan, panel terminal
simulasi log IDS hidup, dan 12 aset generate pelengkap `assets/gen-*.webp` (hero-city,
firewall-gate, cctv-corridor, sensor-ring, signature, anomaly, nids-hids, port-doors,
false-alarm, ids-ips, siem, closing). Profesional tanpa emoji, tanpa strip palette.

## Pemateri
1. Alfin Agustiar Pratama
2. Ahlul Nazar Rajab Pulloh
3. Ahmad Rasidi

## 12 Slide
1. Judul & Peta Materi · 2. Mengapa IDS Dibutuhkan? · 3. Definisi & Peran Inti (Capture→Analyze→Alert)
4. Anatomi Alur Trafik · 5. Signature-Based · 6. Anomaly-Based (slider threshold)
7. Perbandingan Dua Metode · 8. NIDS vs HIDS · 9. Live Demo (port scan & signature hit)
10. False Positive/Negative & Tuning · 11. Integrasi IDS/IPS/SIEM · 12. Kesimpulan & Q&A

## Cara pakai
- **←/→/Spasi**: pindah slide · **1–4**: mode Three.js (normal / port scan / signature hit / zoom server)
- **H**: sembunyikan HUD · **N**: catatan pemateri · **O**: daftar slide · **F**: fullscreen
- Di HP: geser kiri/kanan. WebGL mati → fallback latar terang, slide tetap jalan.

## Deploy
Static site tanpa build. GitHub Pages dari branch utama; siap juga di-import ke Vercel.
