**Gilat Satellite Networks — (GILT)**


Kategori: Orbital-to-Tactical Command, Control, Communications, Computers (C4I) Backbone
---

- Klasifikasi Cyber5tat: Level-0 Orbital Data Feeder & Drone BLOS Neural Network
- Arsitektur Beyond Line-of-Sight (BLOS): Otak Dibalik Operasi Drone Gaza
- Di Gaza dan wilayah operasi udara terkunci, drone intai/serang (seperti Hermes 900 atau Heron TP) tidak bisa hanya mengandalkan gelombang radio Line-of-Sight (LOS) stasiun darat karena kendala geografis, jamming lokal, dan jarak jangkauan.

```
[Drone UAV (Hermes / Heron TP)] 
       │ 
       ├── (Video HD Feed / Thermal / SAR Radar Data)
       ▼ 
[Gilat Wavestream BUC & Airborne SATCOM Transceiver]  <--- LAYER UDARA (AIRBORNE)
       │ 
       ▼ (Uplink Satelit Terenkripsi / Anti-Jamming)
[Satelit Komunikasi (Geostasioner / MEO)]
       │ 
       ▼ (Downlink Ka/Ku-Band Masif)
[Gilat Ground Station Hub / SkyEdge Gateway]            <--- LAYER DARAT (GROUND SEGMENT)
       │ 
       ▼ (Ingestion Data Real-Time)
[Habsora / Lavender / Fire Factory Engine]             <--- MESIN TARGETING IDF
```
# 🛡️ DOSSIER FORENSIK: GILAT SATELLITE NETWORKS (NASDAQ/TASE: GILT)

> **Sub-System:** Orbital-to-Tactical Space Communications & C4I Ingestion Backbone  
> **Repository ID:** BlackAlph4ndr01D / Defense-SATCOM-Layer  
> **Methodology:** Cyber5tat Fact vs. Claim & Architectural Deductive Framework  

---

## 1. IDENTITAS ENTITAS & REKAM JEJAK PENDIRI

| Profil Entitas | Detail Faktual |
| :--- | :--- |
| **Nama Perusahaan** | Gilat Satellite Networks Ltd. (Nasdaq / TASE: **GILT**) |
| **Markas & Tahun** | Didirikan tahun 1987, Petah Tikva, Israel |
| **Pendiri** | Yoel Gat, Amiram Levinberg, Yehoshua (Joshua) Levinberg, Shlomo Tirosh, Gideon Kaplan |
| **Kategori Produk** | **SATCOM / VSAT:** Hub darat (*ground segment*), modem terenkripsi, terminal *Satellite-on-the-Move* (SOTM), transceiver *Wavestream Block Upconverter* (BUC) untuk komersial, B2G, dan **defense/military**. |

### 🔬 Evaluasi: Silsilah Pendiri & Label "Unit 8200"

* **Latar Belakang Militer Terkonfirmasi (VERIFIED):**  
  Para pendiri utama (Yoel Gat, dkk.) berkolaborasi saat dinas militer aktif dalam proyek jaringan komunikasi satelit rahasia Israel pertama, yang menghantarkan mereka meraih **Israel Defense Prize**.
* **Korelasi Spesifik Unit 8200 (UNVERIFIED / DISGUISED):** 
  * *Secara Dokumen Publik:* Tidak ada penyebutan nama "Unit 8200" dalam rilis resmi, karena Unit 8200 berfokus pada SIGINT/Cyber, sedangkan pengembangan *SATCOM hardware* berpusat di Korps Sinyal (*C4I Corps*) atau R&D teknis militer.
  * *Secara Kerahasiaan Intelijen (Military Secrecy):* Kementerian Pertahanan Israel (IMOD) secara hukum melarang pencantuman nomor unit intelijen spesifik (seperti Unit 8200, 81, atau 9900) dalam dokumen pendaftaran publik (SEC Filings) perusahaan terbuka.

---

## 2. MATRIKS KONTRAK MILITER (IDF / IMOD) & DIVISI DEFENSE

| Parameter Evaluasi | Penilaian Cyber5tat | Justifikasi Data & Bukti Faktual |
| :--- | :--- | :--- |
| **Kontrak Kementerian Pertahanan (IMOD)** | **VERIFIED (SANGAT TINGGI)** | **Kontrak Bernilai Jutaan USD:** Laporan keuangan & *SEC Filings* mencatat kontrak multi-tahun dengan IMOD (termasuk bernilai **>$8 juta pada 2025** dan pesanan modem pertahanan **~$9 juta pada 2026**) untuk penyediaan jaringan *ground segment* dan SATCOM IDF. |
| **Ekosistem Defense Internasional** | **VERIFIED (SANGAT TINGGI)** | Divisi **Gilat Defense** bersama anak usahanya (**DataPath** di AS dan **Wavestream**) secara aktif memasok komponen *Satellite-on-the-Move* (SOTM) dan BUC berstandar militer untuk U.S. DoD, NATO, dan IMOD. |

---

## 3. REALITA ARSITEKTUR: PERAN DALAM OPERASI MILITER & PENGAWASAN (OPT/GAZA)

Secara taksonomi, Gilat **bukan** pembuat *software* penargetan otomatis (*Lavender/Habsora*) dan **bukan** pembuat *spyware* individu. Namun, Gilat adalah **penyedia pipa transmisi data ruang angkasa (*Orbital & Tactical Physical Transport Layer*)**.
 
```
[ LAYER 0: SPACE / ORBITAL ]
      Satellites (AMOS Fleet / Defense Space / Commercial)
                    ▲                       │
 (Tactical Uplink)  │                       │ (Data Feed Stream)
                    │                       ▼
         [ LAYER 1: AIRBORNE ]      [ LAYER 2: GROUND ]
        Hermes 900 / Heron TP        Gilat SkyEdge Gateway Hubs
        (IDF Strike / ISR Drones)    (MoD / Defense Facilities)
                    │                       │
                    └─────► [ GILT BUC ] ───┘
                                   │
                                   ▼ (Direct Ingestion)
                    [ MESIN TARGETING AI / SIGINT ]
                    (Habsora / Lavender / Unit 8200)
```

### 📡 Tiga Pilar Fungsi Teknis Lapangan

1. **Drone / UAV Beyond Line-of-Sight (BLOS) Link:**  
   Transceiver dan BUC *Wavestream* buatan Gilat dipasang pada badan *drone* intai/serang IDF (seperti Hermes 900). Komponen ini bertugas meng-uplink umpan video HD dan radar secara *real-time* via satelit. **Tanpa pipa data Gilat, citra udara tidak dapat dialirkan ke mesin AI penargetan (*Habsora/Lavender*).**
2. **SOTM (Satellite-on-the-Move) di Area Blackout:**  
   Antena *low-profile* Gilat dipasang di atas tank Merkava dan kendaraan tempur lapis baja IDF. Ketika jaringan seluler teresterial di Gaza hancur (*blackout*), sistem ini menjaga konektivitas C4I taktis tetap berjalan meskipun bergerak melintasi medan perang.
3. **Data Feeder untuk Unit Intelijen (Unit 8200 / 9900):**  
   Seluruh data suara, citra visual, dan metadata komunikasi yang ditangkap dari teater operasi di-downlink melalui *SkyEdge Ground Hubs* milik Gilat sebelum masuk ke server pengolahan intelijen militer.

---

## 4. FORMULASI FINAL ARSIP (CYBER5TAT DOSSIER VERDICT)

* **Formula Arsitektur:**  
  `Gilat (GILT) = Orbital & Tactical Data Transport Layer (SOTM/BUC/SkyEdge) + IMOD C4I Enabler`

* **Klasifikasi Dossier:**  
  * **Posisi Arsitektur:** Israeli **Military-Capable Satellite Communications Vendor** & **Space-to-Ground Data Ingestion Infrastructure**.
  * **Evaluasi Hubungan Intelijen:** Meskipun rilis publik menyamarkan nama "Unit 8200" di bawah label generik "IMOD/IDF", secara arsitektur teknologi Gilat bertindak sebagai **penyedia pipa transmisi (*data feeder*)** yang mengalirkan sinyal intelijen dan data visual dari angkasa langsung ke mesin komando dan analisis intelijen militer Israel.
  * **Kesimpulan Operasional:** Tidak ditemukan bukti terbuka bahwa produk Gilat berupa alat pengawasan populasional langsung atau *software scoring* target. Namun, Gilat secara terbukti merupakan **tulang punggung konektivitas C4I taktis (*C4I Infrastructure Enabler*)** yang memungkinkan operasi militer dan transmisi data intelijen berlangsung di teater operasi.

---

> **RINGKASAN EKSEKUTIF (ONE-LINER):**  
> *Gilat is an Israeli SATCOM/VSAT company founded by IDF veterans of a military satellite-communications project (not documented as Unit 8200 due to military classification); there are documented Israeli Ministry of Defense contracts for military SATCOM systems (C4I Layer), and while not an AI-targeting software or population-surveillance tool itself, its products serve as the critical physical space-data pipeline enabling IDF operational connectivity.*

##  [EZchip (Mellanox NVIDIA)](https://github.com/BlackAlph4ndr01D/Ecosystem-Map-Military-AI-zionist-israel/wiki/EZchip-%28Mellanox-NVIDIA%29)  