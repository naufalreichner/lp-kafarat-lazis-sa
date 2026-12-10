# LP Kafarat LAZIS Sultan Agung

Landing page resmi untuk penghitungan dan penunaian **Kafarat Sumpah/Nadzar** serta **Kafarat Jima' di Siang Hari Ramadhan** oleh **LAZIS Sultan Agung** (SK Kemenag RI No. 614/2026).

## Informasi Live
- **URL Live:** https://kreatf.id/lazis-sultanagung-kafarat
- **Scalev Page ID:** `415705` (HTML Mode, Display ID `4461627`)
- **Terminal Pembayaran:** https://kreatf.id/pembayaran-resmi-lazis-sultan-agung (Scalev Page ID `390176`)
- **Repository Pembayaran:** https://github.com/naufalreichner/pembayaran-resmi-lazis-sa
- **WhatsApp Konsultasi Resmi:** `+62 851-1136-8053` (`6285111368053`)

## Ketentuan Syariat & Nominal Campaign
- **Takaran 1 Mud:** `Rp20.000`
- **Kafarat Sumpah / Nadzar:** Memberi makan 10 orang miskin (`10 × Rp20.000 = Rp200.000`)
- **Kafarat Jima' Ramadhan (Tartib):** Memberi makan 60 orang miskin jika tidak mampu berpuasa 2 bulan berturut-turut (`60 × Rp20.000 = Rp1.200.000`)

## Parameter URL & Message Match (Andromeda)
- `?angle=sumpah` — Mengarahkan headline & kalkulator default ke **Kafarat Sumpah / Nadzar**
- `?angle=jima` — Mengarahkan headline & kalkulator default ke **Kafarat Jima' Ramadhan**
- `?angle=mud` — Menekankan takaran transparan **1 Mud = Rp20.000**

## Tracking & Atribusi
- **Google Tag Manager:** `GTM-K8LZLQZ4`
- **Meta Pixel:** `1348134807336234` (dikelola melalui Scalev Pixel Engine `fb_pixel_ids: [61428]`)
- **Event yang Dikirim:**
  - `PageView` (otomatis Scalev)
  - `ViewContent` / `view_item` (saat kalkulator terlihat atau perpindahan tab Sumpah vs Jima')
  - `InitiateCheckout` / `begin_checkout` (klik tombol checkout menuju terminal pembayaran)
  - `Contact` / `wa_kafarat_click` (klik konsultasi WhatsApp)
- **Cross-Page Attribution:** Parameter `gclid`, `wbraid`, `gbraid`, `fbclid`, dan `utm_*` disimpan di `sessionStorage` dan diteruskan otomatis ke URL terminal pembayaran.

## Struktur File
- `index.html` — Source lengkap HTML/CSS/JS landing page (Scalev HTML Mode).
- `README.md` — Dokumentasi campaign, syariat, URL parameter, dan tracking.
