Berikut **perbandingan faktual** antara spyware **NSO Group** (utama: Pegasus) dan **Cyberbit** (utama: PSS / PC 360), disusun dalam konteks pemetaan ekosistem spyware Israel. Data merujuk pada laporan publik Citizen Lab, Amnesty, putusan pengadilan, dan pemberitaan hingga akhir 2026.

### Tabel Perbandingan Utama

| Aspek | **NSO Group (Pegasus)** | **Cyberbit (PSS / PC 360)** |
|-------|--------------------------|-----------------------------|
| **Perusahaan Induk / Asal** | NSO Group Technologies (Israel). Didirikan 2010 oleh Shalev Hulio, Omri Lavie, Niv Karmi. Banyak staf mantan Unit 8200. | Cyberbit Ltd. (anak perusahaan Elbit Systems 2015–2023). Berasal dari akuisisi divisi Cyber & Intelligence NICE Systems + aset C4 Security. |
| **Kepemilikan Mutakhir (2026)** | Oktober 2025: Diakuisisi kelompok investor AS dipimpin produser film Robert Simonds (dengan David Friedman sebagai executive chairman). HQ & regulasi ekspor tetap di Israel. | 2023: Elbit jual sisa saham → independen. 2025: Akuisisi RangeForce. Juni 2026: Tutup operasi Israel, fokus AS/Eropa. |
| **Produk Utama** | **Pegasus** (juga pernah disebut Q Suite / Phantom) | **PC Surveillance System (PSS)** / PC 360 |
| **Platform Target** | **Smartphone** (iOS & Android) | **Komputer desktop/laptop** (Windows) |
| **Metode Infeksi** | Sangat canggih: **Zero-click** (iMessage, WhatsApp, dll. tanpa interaksi pengguna), 1-click, network injection. Terus diperbarui dengan zero-day. | Lebih tradisional: Phishing / dokumen bait (PDF, Flash update palsu), social engineering. Arsitektur *exploit-free* (tidak mengandalkan zero-day kernel). |
| **Kapabilitas Utama** | Akses penuh perangkat: pesan terenkripsi (Signal/WhatsApp setelah dekripsi di perangkat), kamera, mikrofon, GPS, kontak, file, keylogging, dll. | Keylogging, akses kamera/mikrofon, ekstraksi file, VoIP, password, browser history, registry, geolocation via WiFi. |
| **Skala & Reputasi** | Spyware mobile paling terkenal dan banyak didokumentasikan di dunia. Digunakan puluhan pemerintah. | Spyware PC yang lebih “boutique”. Dokumentasi publik kuat terutama kasus Ethiopia 2016–2017. |
| **Kasus Terverifikasi Utama** | Pegasus Project (2021), Thailand, Serbia (2025–2026), Meksiko, Arab Saudi, India, Polandia, dll. Banyak menarget jurnalis, aktivis, politisi. | Citizen Lab 2017: Ethiopia targetkan jurnalis & aktivis diaspora Oromo di AS/Eropa. Ada indikasi demo ke calon klien di beberapa negara Afrika & Asia. |
| **Status Regulasi / Sanksi** | Masuk Entity List AS sejak Nov 2021. Putusan pengadilan AS (WhatsApp/Meta) 2024–2025: perintah larangan + ganti rugi (dikurangi jadi ~USD 4 juta). Masih beroperasi. | Tidak ada sanksi internasional setara. Fokus perusahaan beralih ke cyber range training. |
| **Posisi di Ekosistem** | Pemain murni *offensive cyber* / mercenary spyware. | Awalnya bagian portofolio pertahanan Elbit (C4ISR + cyber). Kini bertransformasi jadi perusahaan pelatihan defensif. |

### Ringkasan Perbedaan Kunci

1. **Fokus Teknis**  
   - NSO = spesialis **mobile zero-click** (paling berbahaya untuk target individu yang selalu membawa ponsel).  
   - Cyberbit = spesialis **PC/desktop** (lebih relevan untuk kantor, aktivis yang bekerja di komputer, atau target yang tidak selalu membawa ponsel).

2. **Tingkat Kecanggihan & Deteksi**  
   - Pegasus jauh lebih sulit dideteksi karena zero-click dan kemampuan persistensi/anti-forensik yang tinggi.  
   - PSS lebih “klasik” dan lebih mudah terdeteksi lewat logfile atau analisis forensik tradisional (seperti yang terjadi di kasus Ethiopia).

3. **Status Operasional 2026**  
   - NSO masih aktif menjual Pegasus (meski dengan tekanan hukum & sanksi AS).  
   - Cyberbit secara publik sudah meninggalkan lini spyware ofensif dan fokus ke **Cyberbit Range** (simulasi serangan untuk pelatihan SOC).

4. **Hubungan dengan Klien yang Sama**  
   Ada indikasi historis bahwa beberapa klien (contoh: kasus Panama) membeli keduanya secara bersamaan — Pegasus untuk mobile, PSS untuk PC — sebagai paket pelengkap.

---

**Catatan untuk pemetaan OSINT**  
NSO dan Cyberbit mewakili dua lapisan berbeda dalam ekosistem spyware Israel:
- **NSO** → ujung tombak *mobile offensive* yang paling kontroversial.
- **Cyberbit** → perpanjangan tangan korporasi pertahanan besar (Elbit) yang lebih fokus PC dan kemudian bertransformasi.
 
## [[Unit 8200 Alumni Weaponized Global Big Tech, Cybersecurity, and Cloud Infrastructure]]