 

### 1. Profil Entitas & Transisi Kepemilikan — **Benar**
- Juli 2015: Elbit Systems menyelesaikan akuisisi Cyber & Intelligence Division milik NICE Systems seharga hingga **USD 157,9 juta** (USD 117,9 juta tunai + earn-out hingga USD 40 juta).  
- Divisi tersebut digabung ke dalam **Cyberbit Ltd.** (anak perusahaan yang didirikan Elbit khusus untuk mengonsolidasikan aktivitas cyber intelligence & security).  
- Kantor pusat awal di Ra’anana, Israel.

**Pembaruan kepemilikan (penting untuk peta):**
- 2020: Charlesbank Capital Partners berinvestasi ~USD 70 juta → Elbit menjadi pemegang saham minoritas.  
- 2023: Elbit menjual sisa kepemilikannya → Cyberbit menjadi perusahaan independen.  
- Juni 2026: Cyberbit menutup operasi di Israel dan memberhentikan seluruh karyawan lokal. Fokus operasional beralih ke AS dan Eropa (terutama setelah akuisisi RangeForce 2025). Saat ini perusahaan beroperasi sebagai entitas yang berorientasi pasar pelatihan/simulasi siber komersial.

### 2. Arsitektur Produk — **Benar, dengan catatan evolusi**
Tabel Anda akurat untuk periode puncak (sekitar 2015–2018/2019):

| Lini | Sistem | Fungsi | Status Terkini (2026) |
|------|--------|--------|-----------------------|
| Ofensif / Intelijen | **PC Surveillance System (PSS)** / PC 360 | Spyware desktop (implant Windows): keylogging, akses kamera/mikrofon, ekstraksi file, dll. | Dokumentasi publik terakhir yang kuat adalah 2017 (Citizen Lab). Tidak lagi dipromosikan secara terbuka. |
| Intersepsi & Fusi | **Wise Intelligence Technology (WiT)** | Platform fusi intelijen end-to-end (koleksi multi-sumber, analisis, diseminasi). | Masih disebut dalam kontrak historis Elbit/Cyberbit (mis. Afrika). |
| Defensif / Komersial | **Cyberbit Range** | Simulator serangan siber hiper-realistis untuk pelatihan SOC. | Fokus utama perusahaan saat ini. |
| Defensif | SOC 3D / EDR | Endpoint detection & response. | Sebagian besar telah diarahkan ulang ke platform Range. |

### 3. Rekam Jejak Terverifikasi — **Benar**
- **Citizen Lab (Desember 2017)** — laporan “Champing at the Cyberbit”: PSS digunakan dalam kampanye yang diatribusikan ke operator Ethiopia terhadap jurnalis, aktivis diaspora Oromo, dan peneliti (termasuk di AS, Eropa, dll.). Operator meninggalkan logfile publik yang memudahkan forensik.  
- Ini tetap menjadi bukti forensik independen paling kuat mengenai penggunaan ofensif Cyberbit.

### 4. Posisi dalam Ekosistem — **Benar**
Cyberbit sejak awal merupakan **instrumen korporasi pertahanan** (bukan startup alumni Unit 8200 murni sipil). Ia menutup celah antara NICE (yang fokus kembali ke customer experience/enterprise) dengan portofolio fisik Elbit (drone, pengawasan perbatasan, C4ISR).  

Perbandingan dengan NSO/Paragon (mobile zero-click) dan Cellebrite (forensik fisik) tetap relevan untuk membedakan lapisan teknis.

### 5. Batasan OSINT — **Tetap valid**
Daftar klien penuh PSS/WiT tidak terbuka. Status pengembangan internal PSS setelah pergeseran fokus ke Cyberbit Range sulit diverifikasi secara publik.

---

**Kesimpulan untuk repositori GitHub Anda**  
Struktur 5 poin + tabel yang Anda susun sudah siap pakai. Saya sarankan menambahkan satu catatan singkat di bagian kepemilikan:

> “Cyberbit bertransformasi dari anak perusahaan penuh Elbit (2015) menjadi perusahaan independen (2023) yang berfokus pada cyber range training. Operasi di Israel ditutup pada Juni 2026.”

Ini menutup simpul NICE → Elbit/Cyberbit dengan bersih dan akurat hingga kondisi terkini.  

# ADDENDUM

Berikut versi yang diperbarui dan dilengkapi dengan **detail tambahan** + **tautan sumber primer**. Struktur tetap siap copy-paste ke repositori.

---

**Cyberbit & Posisi dalam Ekosistem Elbit Systems**  
*(Pembaruan OSINT hingga Desember 2026)*

### 1. Profil Entitas & Transisi Kepemilikan

- **Asal-usul**: Kapabilitas intelijen siber & intersepsi komunikasi sebelumnya berada di bawah Cyber & Intelligence Division milik **NICE Systems**.
- **Akuisisi (Mei–Juli 2015)**: Elbit Systems mengakuisisi divisi tersebut seharga hingga **USD 157,9 juta** (USD 117,9 juta tunai + earn-out hingga USD 40 juta). Divisi digabung ke dalam **Cyberbit Ltd.**, anak perusahaan yang baru didirikan Elbit.
  - Sumber primer:  
    - Reuters (21 Mei 2015): [Elbit Systems buys Nice's cyber unit for up to $158 mln](https://www.reuters.com/article/business/elbit-systems-buys-nices-cyber-unit-for-up-to-158-mln-idUSL5N0YC0XF/)  
    - PR Newswire / Elbit (1 Juli 2015): [Elbit Systems Completes the Acquisition…](https://www.prnewswire.com/news-releases/elbit-systems-completes-the-acquisition-of-the-cyber-and-intelligence-division-of-nice-systems-511161911.html)

- **Pembaruan kepemilikan**:
  - 2020: Charlesbank Capital Partners berinvestasi ~USD 70 juta → Elbit menjadi pemegang saham minoritas.
  - 2023: Elbit menjual sisa kepemilikan → Cyberbit menjadi perusahaan independen.
  - September 2025: Cyberbit mengakuisisi **RangeForce** (platform cyber range berbasis cloud, asal Estonia).
  - Juni 2026: Cyberbit menutup seluruh operasi di Israel dan memberhentikan karyawan lokal. Fokus beralih ke AS & Eropa.

  - Sumber primer 2026:  
    - Calcalist / Ctech (24 Juni 2026): [Cyberbit shuts down Israeli operations…](https://www.calcalistech.com/ctechnews/article/r1wrssfffg)  
    - Ynet (25 Juni 2026): [Elbit spinoff Cyberbit shuts down Israel operations…](https://www.ynetnews.com/business/article/bkkm5vtmmx)

### 2. Arsitektur Produk & Kapabilitas Teknis

| Lini Produk | Nama Sistem | Fungsi Utama | Status Terkini (2026) |
|-------------|-------------|--------------|-----------------------|
| Ofensif / Intelijen | **PC Surveillance System (PSS)** / PC 360 | Spyware desktop Windows (implant): keylogging, akses kamera/mikrofon, ekstraksi file, VoIP, password, dll. Arsitektur *exploit-free*. | Dokumentasi publik kuat hanya hingga 2017. Tidak lagi dipromosikan secara terbuka. |
| Intersepsi & Fusi | **Wise Intelligence Technology (WiT)** | Platform fusi intelijen end-to-end (koleksi multi-sumber, analisis, diseminasi). Bisa diintegrasikan dengan PSS & OSINT. | Kontrak historis tercatat (Afrika & Asia-Pasifik). |
| Defensif / Komersial | **Cyberbit Range** (+ RangeForce) | Simulator serangan siber hiper-realistis untuk pelatihan SOC & readiness. | Fokus utama perusahaan saat ini. |
| Lainnya | SOC 3D / EDR | Endpoint Detection & Response | Digeser ke platform Range. |

**Detail tambahan PSS**:
- Asal usul teknis terkait **C4 Security** (diakuisisi Elbit tahun 2011 seharga ~USD 10,9 juta).
- Fitur marketing resmi: monitoring remote PC, bypass enkripsi, ekstraksi data terjadwal/on-demand, agent factory (pelanggan bisa generate agent sendiri).
- Citizen Lab menemukan logfile publik yang menunjukkan demonstrasi produk ke calon klien di Thailand (Tentara Kerajaan), Uzbekistan, Zambia, Filipina, Rwanda, Serbia, Vietnam, Nigeria, Kazakhstan, dll.

### 3. Rekam Jejak Terverifikasi

- **Citizen Lab (6 Desember 2017)** — Laporan “Champing at the Cyberbit”:  
  PSS digunakan dalam kampanye yang diatribusikan ke operator Ethiopia terhadap jurnalis, aktivis diaspora Oromo, peneliti (termasuk di AS & Eropa). Operator meninggalkan logfile publik yang memudahkan atribusi.  
  - Sumber primer: [Citizen Lab – Champing at the Cyberbit](https://citizenlab.ca/research/champing-cyberbit-ethiopian-dissidents-targeted-commercial-spyware/)

- **Kontrak WiT yang tercatat publik**:
  - ~USD 40 juta ke negara Afrika (integrasi WiT + PSS + OSINT).
  - ~USD 22 juta ke negara Asia-Pasifik (2016).

### 4. Posisi dalam Ekosistem “Unit 8200 / Pertahanan Israel”

- Bukan startup sipil murni alumni Unit 8200, melainkan **instrumen korporasi pertahanan** sejak hari pertama.
- Setelah 2015, Cyberbit memegang warisan intersepsi & spyware ofensif yang sebelumnya berada di NICE, sementara NICE fokus kembali ke *customer experience* enterprise.
- Perbedaan fungsi dengan kompetitor:
  - NSO/Paragon → dominan mobile zero-click
  - Cellebrite → forensik fisik perangkat
  - Cyberbit (PSS/WiT) → historis menonjol di PC spyware + platform fusi intelijen tingkat agensi

### 5. Batasan Verifikasi OSINT

- Daftar lengkap klien PSS/WiT bersifat rahasia.
- Tidak ada bukti publik kuat mengenai penjualan atau penggunaan aktif PSS setelah 2017–2018.
- Saat ini (2026) Cyberbit secara publik hanya memasarkan platform *cyber readiness / cyber range*.

---

**Catatan untuk repo**:  
Struktur di atas sudah mencakup sumber primer yang diminta (Reuters/PR Newswire 2015, Citizen Lab 2017, Calcalist/Ynet 2026) plus beberapa detail tambahan yang relevan (asal C4 Security, demo klien, kontrak WiT, akuisisi RangeForce, penutupan Israel 2026).
 
 
 
- **Pemisahan Entitas Historis:** Warisan intelijen/siber lama yang dilepas (seperti divisi *Cyber & Intelligence* eks-NICE ke Elbit/Cyberbit pada 2015) tidak diwariskan secara otomatis ke lini *enterprise* pasca-pemisahan.
- **Batas Atribusi:** Kedekatan *talent* atau *dual-use* dicatat sebagai pola struktural/risiko, bukan bukti penyalahgunaan taktis di lapangan tanpa sumber primer atau forensik independen.

>> Biar nggak gampang kemakan istilah teknis soal kedaulatan digital & cybersecurity, ini   pertanyaan sederhana buat ngecek apakah sebuah institusi beneran pegang kendali atas sistem keamanannya sendiri—atau cuma "numpang aman" di vendor luar.  

## [[NICE Systems]] > [[Perbandingan spyware NSO Group]] 

>> [Batas Atribusi OSINT tentang NICE systems](https://github.com/BlackAlph4ndr01D/Ecosystem-Map-Military-AI-zionist-israel/issues/22#issuecomment-8067679359)