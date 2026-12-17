# ArthaSecuritas Pro v3 (Modular HTML + CSS Terpisah)

Versi upgrade dengan struktur file terpisah agar mudah dikelola dan di-deploy.

## Struktur File
- `index.html` — Struktur aplikasi & logika interaktif (terhubung ke `styles.css`).
- `styles.css` — Design system lengkap (CSS Variables, Glassmorphism, Pro Broker Cockpit Grid, Depth Order Book bars, Heatmap, Toast, Responsive).
- `README.md` — Panduan singkat.

## Fitur Baru di v3
- **CSS & HTML Terpisah** (`<link rel="stylesheet" href="styles.css" />`).
- **Pro Broker Cockpit (Rumit)** dengan 6 panel dock terintegrasi: Market Watch, TradingView Pro Chart, Depth Bid/Offer dengan bar visual, Fast Order Ticket DMA, Live Running Trade (Tape), Broker Summary, serta Bandarmology & Foreign Flow Power Ratio.
- **Market Heatmap IDX**: Peta panas saham interaktif.
- **Toast Notification System** untuk feedback order & postingan Stream.

## Perbaikan di v3
- Memperbaiki SyntaxError pada fungsi `renderStream()` (escaping tanda kutip pada `onclick="openSym(\'$1\')"`) yang sebelumnya menghentikan eksekusi seluruh JavaScript navigasi halaman.
