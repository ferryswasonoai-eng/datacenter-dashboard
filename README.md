# datacenter-dashboard

Dashboard operasional data center (**simulasi, semua data ilustrasi**). Satu file, tanpa dependensi: buka `index.html` di browser.

| Modul | Isi |
|---|---|
| Ringkasan | Gauge PUE/beban/UPS/pendingin/inlet/risiko, donut daya, tren 24 jam |
| 1. Power | Feed, trafo, genset, UPS 2N, PDU, grid rack |
| 2. Cooling | Heatmap suhu palet gaya CFD (model interpolasi sederhana, **bukan CFD**), simulasi kegagalan CRAH |
| 3. BMS | Titik monitoring dan kontrol |
| 4. IT Load | Penempatan beban, proyeksi kapasitas |
| 5. Alarm | Daftar alarm, termasuk alarm prediktif |
| 6. PUE | Model (dikalibrasi ke 1,65, ilustrasi), kalkulator kWh, pembanding |
| 7. Prediksi Risiko | Indeks risiko heuristik per aset, probabilitas gangguan 30 hari (ilustrasi), tindakan |
| 8. Aset | Register aset ilustrasi, filter, detail, ekspor CSV |
| 9. Kapasitas | Kapasitas vs utilisasi, uji N+1, sumber daya pembatas |
| 10. Jaringan | Ping loop **dummy** antar perangkat (tidak ada paket nyata) |
| 11. MCP | Adapter opsional read-only (JSON-RPC via HTTP); contoh respons berupa stub |

## Status sumber (diverifikasi 27 Des 2026)

| Klaim | Status | Sumber |
|---|---|---|
| PUE rata-rata industri 1,52 (2026) | Terverifikasi | Uptime Institute, Global Data Center Survey 2026 (Jul 2026) |
| PUE rata-rata tertimbang 1,54 (2025) | Terverifikasi | Uptime Institute, Annual Survey 2025 |
| Batas PUE 1,2–1,4 | Rancangan Perpres, bukan aturan berlaku; dibaca lewat salinan tersimpan | Bisnis.com, 18/11/2026 |
| ASHRAE rekomendasi 18–27 °C (A1–A4) | Terverifikasi | Errata ASHRAE pub. 90577, Tabel 2.1 |
| ISO/IEC 30134-2:2026 | Belum terverifikasi (halaman tidak dapat dibuka) | iso.org |

PUE 1,65 pada dashboard adalah nilai simulasi (ilustrasi), bukan klaim fakta.

## Integrasi MCP

Klien JSON-RPC 2.0 via HTTP (initialize, tools/list, tools/call; respons JSON atau SSE). Endpoint dan token diisi pengguna di halaman, tidak disimpan, tidak ada di repo. Server harus mengizinkan CORS. Tidak ada stdio, OAuth, atau kontrol tulis. Format hasil tool: `{"racks":[{"id":"A1","kw":6.1,"inlet":25.3}]}`.
