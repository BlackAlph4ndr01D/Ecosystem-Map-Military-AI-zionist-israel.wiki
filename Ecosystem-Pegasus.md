**NSO GROUP & PEGASUS — arsip lengkap (berdasarkan sumber terbuka)**

---

### 1. Identitas perusahaan

| Item | Detail |
|------|--------|
| **Nama** | NSO Group Technologies Ltd. |
| **Didirikan** | 2010 (Herzliya, Israel) |
| **Produk utama** | **Pegasus** — spyware mobile (iOS & Android) |
| **Klaim resmi** | Hanya dijual ke pemerintah/agen penegak hukum untuk “kejahatan serius & terorisme” |
| **Regulasi** | Diekspor di bawah pengawasan **Kementerian Pertahanan Israel** |

---

### 2. Pendiri & talent pipeline

| Nama | Peran | Latar |
|------|--------|------|
| **Shalev Hulio** | Co-founder, lama CEO | IDF; sering dikaitkan jaringan cyber Israel |
| **Omri Lavie** | Co-founder | IDF / pemerintah Israel (profil publik) |
| **Niv Karmi** | Co-founder (keluar awal) | Eks operatif **Mossad** (banyak sumber) |
| **Tim R&D** | Mayoritas | Alumni **Unit 8200** / Military Intelligence Directorate — sumber Wikipedia, OCCRP, liputan industri |

**Asal ide:** Hulio & Lavie punya CommuniTake (akses jarak jauh HP dengan izin). Intelijen Eropa tertarik → mereka kembangkan akses **tanpa izin** → lahir NSO + Pegasus.

**Bukan** “semua pendiri 8200 resmi di LinkedIn”, tapi **hampir seluruh riset Pegasus = talent intelijen militer Israel**, terutama 8200.

---

### 3. Apa itu Pegasus (teknis)

- Spyware **penuh** di endpoint: mikrofon, kamera, pesan, lokasi, file, keyboard.
- **Tidak mematahkan enkripsi** WhatsApp/Signal secara matematis — ia **mengambil data di perangkat** sebelum/sesudah enkripsi.
- Vektor klasik:
  - Zero-click (tanpa interaksi korban)
  - Exploit lewat WhatsApp (missed call / pesan cacat)
  - iMessage, browser, dll.
- Harga: lisensi pemerintah (jutaan–puluhan juta USD per tahun, tergantung skala target).

---

### 4. Sejarah kepemilikan (enabler modal)

| Tahun | Peristiwa |
|-------|-----------|
| **2010** | Didirikan Hulio, Lavie, Karmi |
| **2014** | **Francisco Partners** (PE AS) beli mayoritas (~$110–130M valuasi) |
| **2019** | Management + **Novalpina Capital** (PE Eropa) beli balik (~valuasi ~$1B) |
| **2021+** | Novalpina bermasalah; kontrol bergeser; Berkeley Research Group sempat kelola |
| **2023–** | Lavie/manajemen kembali dominan |
| **2025** | Kelompok investor AS (dipimpin **Robert Simonds**) ambil kontrol — HQ & regulasi tetap Israel |

**Enabler modal:** private equity AS & Eropa yang membiayai ekspansi, meski produk sudah kontroversial.

---

### 5. Big Tech — hubungan antagonistik (bukan mitra)

| Platform | Hubungan |
|----------|----------|
| **WhatsApp / Meta** | Gugatan 2019 → NSO kalah; **injunction permanen** (2025) larang target pengguna WhatsApp; denda (dikurangi dari ~$168M menjadi ~$4M + injunction). Meta tuduh NSO pakai server WhatsApp untuk infect ratusan–puluhan ribu perangkat. |
| **Apple** | Gugatan 2021; 2024 Apple minta cabut (khawatir disclosure intel ancaman). Apple terus patch zero-day yang dipakai Pegasus. |
| **Google** | Patch Android; laporan keamanan; tidak bermitra. |
| **Microsoft, Amazon, dll.** | Amicus / dukungan sisi platform melawan NSO di pengadilan Meta. |

**Intinya:** Big Tech = **target & lawan hukum** NSO, bukan supplier cloud untuk Pegasus. Pegasus menyerang perangkat yang mereka buat/jaga.

**US Entity List (Nov 2021):** NSO (bersama Candiru) masuk daftar hitam Commerce Dept — dilarang bisnis dengan perusahaan AS tanpa lisensi.

---

### 6. Ekosistem “mercenary spyware” Israel (bukan hanya NSO)

| Perusahaan | Produk / catatan | Status |
|------------|------------------|--------|
| **NSO Group** | Pegasus | Entity List AS |
| **Candiru** (Saito Tech / Integrity Labs) | Spyware Windows/browser; 2026: infeksi via **iklan zero-click** (Citizen Lab) | Entity List AS |
| **Intellexa / Cytrox** | Predator | Jaringan Eropa–Israel; juga di bawah tekanan sanksi |
| **Cellebrite** | UFED (ekstraksi forensik HP) — lebih “lawful intercept” / polisi | Berbeda model, tetap pipeline talent Israel |
| Lain | QuaDream, Paragon, Circles, dll. | Bagian pasar yang sama |

Talent sering overlap dengan **8200 / intelijen militer**. Pasar = pemerintah yang mau kemampuan setingkat intelijen negara tanpa membangun sendiri.

---

### 7. Pegasus Project (2021) — bukti penyalahgunaan

- Koordinasi **Forbidden Stories** + Amnesty Security Lab + 80+ jurnalis.
- Leak ~**50.000+** nomor yang diseleksi klien NSO.
- Minimal **~180 jurnalis** di 20+ negara dipilih sebagai target.
- Target lain: aktivis HAM, oposisi, pengacara, kepala negara, diplomat.
- Klien yang sering disebut investigasi: Arab Saudi, UAE, Meksiko, India, Hungaria, Maroko, Rwanda, Bahrain, Azerbaijan, dll.

Kasus ikonik: lingkungan **Jamal Khashoggi** (Saudi); aktivis UEA **Ahmed Mansoor** (2016 — penemuan publik pertama); jurnalis & oposisi di banyak negara.

**Kementerian Pertahanan Israel** berperan dalam izin ekspor klien — termasuk dorongan politik untuk klien tertentu (sumber investigasi).

---

### 8. Hubungan dengan Palestina

| Aspek | Status bukti |
|-------|----------------|
| Pegasus sebagai alat utama surveillance massal di Gaza/Tepi Barat oleh IDF | **Tidak** ada bukti publik bahwa IDF memakai Pegasus sebagai sistem utama di OPT (IDF punya stack sendiri: 8200, Blue Wolf, dll.) |
| Talent & doktrin | **Ya** — R&D NSO bertumpu pada skill yang dilatih di lingkungan intelijen militer Israel |
| Ekspor ke rezim yang menindas | **Ya** — model bisnis: jual kemampuan setingkat negara ke pemerintah lain |
| Jurnalis/aktivis pro-Palestina di luar negeri | Beberapa target Pegasus Project di negara ketiga; bukan “sistem OPT” |

**Formulasi akurat:**  
Pegasus = **ekspor komersial** kemampuan endpoint compromise yang lahir dari ekosistem cyber militer Israel, **bukan** = Lavender/Gospel. Berbeda lapisan: NSO = **mercenary spyware untuk klien negara**; 8200 = **SIGINT/AI targeting negara**.

---

### 9. Status hukum & reputasi (ringkas 2024–2026)

- **Entity List AS** tetap.
- **WhatsApp/Meta:** injunction permanen + putusan liability; tuduhan pelanggaran lanjutan (contempt).
- Apple mundur dari gugatan sendiri (risiko disclosure).
- Kasus sipil di negara lain (mis. Thailand) berlanjut.
- NSO tetap beroperasi di bawah regulasi Israel; klaim “hanya untuk kejahatan serius” dibantah berulang oleh forensik independen.

---

### 10. Formulasi satu blok untuk wiki

- **NSO Group (2010, Herzliya)** — pengembang **Pegasus**, spyware mobile zero-click/full access.  
- Pendiri: **Hulio, Lavie, Karmi** (Karmi eks Mossad); R&D didominasi alumni **8200**/intelijen militer.  
- Kepemilikan: Francisco Partners → Novalpina + management → investor AS (Simonds dkk.); regulasi tetap Israel (MoD).  
- **Big Tech:** lawan hukum (Meta injunction permanen; Apple patch & gugatan; Google patch); **bukan** mitra infrastruktur.  
- **Entity List AS (2021)** bersama Candiru.  
- **Pegasus Project:** ratusan jurnalis/aktivis/oposisi dipilih klien pemerintah.  
- **Ekosistem:** Candiru, Intellexa/Predator, dll. — pasar mercenary spyware Israel.  
- **Palestina:** bukan sistem targeting OPT resmi; **ya** produk dari pipeline talent & ekspor cyber ofensif Israel.  
- **Klasifikasi:** **ofensif endpoint spyware komersial** — ujung rantai “8200 skill → senjata digital dijual ke negara”.

Next, lanjut bedah **Candiru vs NSO** atau **Cellebrite** dalam tabel perbandingan terpisah?

#  [Pegasus](https://github.com/BlackAlph4ndr01D/Daftar-Militer-AI-zionis-israel/wiki/Pegasus)