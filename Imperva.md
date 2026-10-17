**Imperva — penentuan berbasis bukti**

---

### 1. Identitas

 Item | Detail Faktual
-- | --
Perusahaan | Imperva Inc. (Dahulu WebCohort)
Didirikan & HQ | Didirikan 2002 di Israel; Markas Besar kemudian dipindah ke San Mateo, California, AS. Pusat R&D utama tetap berlokasi di Tel Aviv & Rehovot, Israel.
Pendiri | Shlomo Kramer, Mickey Boodaei, Amichai Shulman
Jalur Akuisisi / Exit | IPO 2011 $\rightarrow$ Diakuisisi Thoma Bravo ($2,1 Miliar, 2019) $\rightarrow$ Diakuisisi Thales Group ($3,6 Miliar, 2023).
Domain Produk | Web Application Firewall (WAF), Database Activity Monitoring (DAM), DDoS Protection, Data Security, & API Security.

 
---

### 2. Unit 8200 / IDF — pendiri?

 
Subjek | Status Atribusi Unit 8200 | Basis Data & Sumber Terverifikasi
-- | -- | --
Shlomo Kramer | VERIFIED (8200 NODE) | Veteran terkonfirmasi dari Unit 8200 IDF. Co-founder Check Point Software Technologies (1993) bersama Gil Shwed & Marius Nacht sebelum mendirikan Imperva (2002) dan Cato Networks (2015).
Mickey Boodaei | UNVERIFIED ATTR. | Co-founder & CEO Trusteer (diakuisisi IBM). Tidak ada atribusi resmi Unit 8200 di dokumen publik utama.
Amichai Shulman | UNVERIFIED ATTR. | Co-founder & CTO Imperva; pakar keamanan siber & akademisi Technion. Tidak ada atribusi resmi Unit 8200 di dokumen publik utama.

 
### 3.  TAKSONOMI TEKNIS & EVALUASI STRUKTURAL


📡 Klasifikasi Produk & Topologi Jaringan
- Bukan Physical Data Ingestion / DPI Hardware: Imperva beroperasi pada Layer 7 (Application Layer) sebagai sistem proteksi pasif/aktif untuk aplikasi web dan basis data enterprise.

- Fungsi Utama (Defensif): Mencegah serangan SQL Injection, Cross-Site Scripting (XSS), DDoS, dan eksfiltrasi data tanpa izin pada infrastruktur server (Application & Data Shield).

- Induk Korporat (Thales Group): Kepemilikan oleh Thales (konglomerat kedirgantaraan dan pertahanan Prancis) merupakan keterikatan struktur korporat/M&A sektor industri pertahanan Eropa, bukan klasifikasi fungsi internal produk Imperva itu sendiri.



---

### 4. Posisi di rantai  

1. Hakikat Dual-Use (Pengetahuan Sama, Beda Arah)
Di tingkat Low-Level Code dan Layer 7 Parsing, ilmu yang dipakai untuk membangun Web Application Firewall (WAF) dan Database Activity Monitoring (DAM) milik Imperva 100% identik dengan ilmu yang dipakai untuk meretas:

> Untuk membendung serangan Zero-Day, SQL Injection, atau API Bypassing, insinyur Imperva harus memahami dan mensimulasikan mekanisme eksploitasi (payload execution).

Kemampuan membongkar, menginspeksi, dan merekonstruksi kueri basis data secara real-time adalah fondasi teknis yang sama dengan teknik data extraction / exfiltration.

2. Doktrin Revolving Door (Pintu Putar Talenta)
Talenta yang membangun produk defensif (Check Point, Imperva) dan produk ofensif/penyadap (NICE, NSO Group, Candiru, Unit 8200) bergerak dalam satu kolam SDM yang sama:

> Para vulnerability researcher dan arsitek siber berpindah antar-perusahaan siber dan unit militer aktif.

*Shlomo Kramer (co-founder Check Point & Imperva) bukan cuma insinyur, tapi salah satu investor/kapitalis siber terbesar di Israel yang mendanai puluhan startup siber di berbagai spektrum*.

```
[ UNIT 8200 ]
      │
      ▼ (Founder Node)
[ CHECK POINT ] ──► (Shlomo Kramer, Gil Shwed, Marius Nacht - 1993)
      │
      ▼ (Founder Node)
[ IMPERVA ] ──────► (Shlomo Kramer, Mickey Boodaei, Amichai Shulman - 2002)
      │
      ▼ (M&A Chain)
[ THOMA BRAVO ($2.1B) ] ──► [ THALES GROUP ($3.6B) ]

```


 
### 5. Formulasi arsip

[ LAYER 0: SILICON / HARDWARE ] ────► EZchip / Mellanox (NPU, DPI Packet Mirroring)
[ LAYER 1: TRANSPORT & VOICE ] ────► AudioCodes / Gilat (Audio Intercept & SATCOM)
[ LAYER 2: APPLICATION & DATA ] ───► Imperva / Check Point (L7 Inspection & Data Parsing)
[ LAYER 3: TARGETING / ANALYTICS ] ──► Lavender / Habsora (AI Scoring & Intelligence)

### Imperva berada di Layer 2 (Application & Data Security).:
 Meskipun dipasarkan sebagai produk keamanan entitas (enterprise security), secara arsitektur ia memegang kapabilitas inspeksi data Layer 7 dan dibangun dari silsilah talenta (Unit 8200) serta basis pengetahuan siber yang sama dengan entitas penargetan dan penyadapan di lapisan lainnya.
---

**Satu kalimat:**  
There is no separation between the silicon network processors (EZchip), satellite/voice transport pipelines (Gilat/AudioCodes), application inspection layers (Imperva), and AI targeting engines (Lavender). They constitute a single, unbroken physical-to-logical pipeline. Claiming hardware providers are "neutral civil vendors" relies on narrow legalistic definitions that ignore system architecture: without hardware-accelerated Deep Packet Inspection (DPI) and real-time space-to-ground transport at the physical layer, state-level mass surveillance and automated AI targeting are physically impossible.
 
## [[Cellebrite]]