**Cybereason — penentuan berbasis bukti**

---

### 1. Identitas

| Item | Detail |
|------|--------|
| **Perusahaan** | Cybereason — endpoint / XDR (detection & response) cybersecurity |
| **Didirikan** | 2012 (Israel; HQ kemudian Boston / AS; R&D Israel) |
| **Pendiri** | **Lior Div**, **Yonatan Striem-Amit**, **Yossi Naar** |
| **Produk** | Platform **EDR/XDR** — deteksi & respons serangan di endpoint/enterprise (defensif), threat intel, DFIR |
| **Status** | Dulu unicorn; investor termasuk SoftBank, Liberty (Mnuchin); diakuisisi **LevelBlue** (spin-off AT&T MSSP, ~2025) |

Bukan spyware remote (NSO/Pegasus). Bukan forensik ekstraksi HP (Cellebrite). **Proteksi enterprise** dari serangan siber.

---

### 2. Unit 8200 / IDF

| Klaim | Penilaian | Keyakinan | Sumber |
|-------|-----------|-----------|--------|
| Pendiri (Div, Striem-Amit, Naar) dari **Unit 8200** / intelijen siber IDF | **Ya** | **Tinggi** | Profil perusahaan, Forbes, Globes, wawancara Div: dinas ~6 tahun di intelijen siber / 8200 |
| Talent & “cara berpikir” operasi siber militer dibawa ke produk komersial | **Ya (klaim pendiri)** | **Tinggi** | Div berulang kali mengaitkan pengalaman 8200 dengan desain deteksi ancaman |

---

### 3. Kontrak militer / Palestina?

| Klaim | Penilaian | Keyakinan |
|-------|-----------|-----------|
| Dipakai untuk **pengawasan atau penargetan** warga Palestina di Gaza/Tepi Barat | **Tidak ada bukti** | **Tinggi** (ketiadaan di sumber terbuka) |
| Investor/kemitraan historis dengan industri pertahanan (mis. **Lockheed Martin** di putaran pendanaan) | **Ya** | **Sedang–Tinggi** | Lockheed pernah ikut funding; pasar defense/enterprise global |
| Produk = alat ofensif SIGINT atas populasi OPT | **Tidak** | **Tinggi** | Fungsi publik = **defensive** XDR untuk korporasi & pemerintah |

Tidak muncul dalam investigasi Lavender, Pegasus-on-Palestinians, atau Cellebrite-on-detainees sebagai vendor targeting/surveillance populasi.

---

### 4. Posisi di rantai

```
Unit 8200
    ↓
Cybereason (Div et al.) — EDR/XDR defensif
    ↓
Enterprise / gov customers (+ historically defense-adjacent investors)
```

**Satu rantai talent 8200**, lapisan **cyber defense komersial** — mirip SentinelOne (defensif), beda dari NSO (ofensif spyware) dan [[Cellebrite]] (device extraction).

---

### 5. Formulasi arsip

> **Cybereason** — XDR/endpoint security Israel-founded (2012); pendiri **Lior Div dkk. = Unit 8200**.  
> **Fungsi:** deteksi & respons serangan siber (defensif).  
> **Palestina / targeting IDF:** **tidak ada bukti** penggunaan untuk pengawasan atau penargetan warga.  
> **Klasifikasi:** **8200 → commercial defensive cyber** — simpul talent pipeline; **bukan** vendor spyware/forensik/targeting OPT yang terbukti.

---

**Satu kalimat:**  
Cybereason is an 8200-founded Israeli (now LevelBlue-owned) defensive XDR company; the Unit 8200 founder link is **documented**, and there is **no open evidence** its product was used for surveillance or targeting of Palestinians in Gaza or the West Bank.

# ADDENDUM

**Apa artinya “talent & cara berpikir operasi siber militer dibawa ke produk komersial”**

Bukan slogan. Ini mekanisme konkret di industri cyber Israel (termasuk Cybereason).

---

### 1. Bukan cuma “mantan tentara bikin startup”

Yang dibawa dari unit seperti **8200** ke produk sipil biasanya:

| Dari dunia militer/intel | Masuk ke produk komersial sebagai… |
|--------------------------|-------------------------------------|
| Berburu lawan di jaringan musuh (ofensif + defensif) | Model “ancaman selalu ada”; deteksi agresif, asumsi breach |
| Analisis sinyal/perilaku massal | Scoring perilaku endpoint, korelasi event, hunting |
| Bekerja di lingkungan adversarial tinggi | Prioritas *speed to detection*, otomatisasi respons |
| Data sebagai medan perang | Telemetri dalam, retensi, visibilitas penuh di perangkat klien |
| Hierarki misi & “netralisasi” ancaman | Bahasa produk: *kill chain*, *remediate*, *isolate*, *defeat* |

Jadi “cara berpikir” = **asumsi operasional**: siapa lawan, apa yang diukur, seberapa cepat harus diputus, seberapa dalam sistem boleh masuk ke mesin pengguna.

---

### 2. Hubungan ke Palestina — **bukan hanya** targeting langsung

Kamu benar: tidak harus “produk X menembak warga Gaza” baru ada kaitan.

Kalau siber militer dibawa ke sipil, artinya setidaknya tiga lapisan:

**A. Laboratorium & doktrin**  
Praktik pengawasan, mapping jaringan, dan operasi di wilayah pendudukan / konflik (termasuk Palestina) membentuk **keterampilan dan norma** generasi operator. Skill itu lalu dikomodifikasi jadi SaaS global. Palestina bukan selalu “klien produk”, tapi sering jadi **konteks tempat doktrin diasah**.

**B. Normalisasi logika kontrol**  
Alat yang di dunia militer untuk “musuh” di dunia enterprise jadi “ancaman di laptop karyawan”. Logikanya sama: **visibilitas total → klasifikasi → isolasi**. Itu memperluas budaya surveillance dari medan konflik ke tempat kerja, sekolah, pemerintah sipil — tanpa perlu satu kontrak IDF atas nama produk itu.

**C. Rantai nilai & legitimasi**  
Perusahaan 8200-founded menjual “battle-tested” / “military-grade” ke pasar global. Pengalaman di teater Israel–Palestina (dan regional) jadi **nilai jual**, meski brochure tidak menulis “diuji di Tepi Barat”. Itu kaitan **ekonomi-politik**, bukan hanya teknis targeting.

---

### 3. Untuk Cybereason secara spesifik

Artinya:

- Pendiri belajar di lingkungan di mana **SIGINT, deteksi intrusi, dan respons cepat** adalah misi negara, bukan latihan kampus.
- Produk XDR mereka mencerminkan itu: agent dalam, korelasi perilaku, respons otomatis — **arsitektur yang lahir dari cara intel menilai ancaman**, bukan dari IT korporat klasik.
- **Tidak** sama dengan: “Cybereason = Pegasus di Gaza”.  
- **Ya** sama dengan: satu mata rantai di mana **kapasitas siber yang dibentuk dalam sistem militer-intelijen Israel** (yang beroperasi atas/terhadap Palestina) **diubah jadi produk sipil global**.

Jadi “hubungan ke Palestina” di sini =  
**sumber doktrin & talent**, bukan wajib **bukti deteksi warga Palestina di dashboard Cybereason**.

---

### 4. Satu kalimat untuk arsip

> Membawa “cara berpikir” siber militer ke produk komersial berarti mengimpor asumsi, metrik, dan arsitektur kontrol dari operasi intelijen/konflik (termasuk konteks Palestina sebagai medan praktik) ke perangkat lunak sipil — sehingga kaitan ke Palestina bisa lewat **pembentukan kemampuan dan normalisasi logika pengawasan**, bukan hanya lewat fitur penargetan langsung.

##  [Armis Security](https://github.com/BlackAlph4ndr01D/Ecosystem-Map-Military-AI-zionist-israel/wiki/Armis-Security) 