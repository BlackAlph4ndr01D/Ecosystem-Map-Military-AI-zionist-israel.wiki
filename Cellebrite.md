 CELLEBRITE (NASDAQ: CLBT)
---
### 1. IDENTITAS ENTITAS & REKAM JEJAK PENDIRI

Item | Detail Faktual
-- | --
Perusahaan | Cellebrite DI Ltd. (Nasdaq: CLBT)
Markas & Tahun | Didirikan tahun 1999, Petah Tikva, Israel.
Pendiri Utama | Avi Yablonka, Yaron Baratz, Yuval Aflalo. (Era Pivot Forensik & Ekspansi Eksploitasi dipimpin oleh Yossi Carmil & Ron Serber).
Kepemilikan Struktural | Sempat dikuasai mayoritas oleh Sun Corporation (Jepang) sebelum go public via SPAC/Nasdaq.
Produk Utama | UFED (Universal Forensic Extraction Device), Physical Analyzer, Inseyets (Platform Digital Intelligence).


---
### 2. ATRIBUSI UNIT 8200, KELOMPOK TALENTA, & REGULASI

 Parameter Evaluasi | Penilaian Cyber5tat | Justifikasi Data & Bukti Terverifikasi
-- | -- | --
Pendiri Asli | NO 8200 ATTR. (FOUNDERS) | Pendiri awal (1999) murni membangun teknologi transfer data seluler komersial (phone-to-phone data transfer) sebelum melakukan pivot total ke forensik digital pada 2007.
Eksekutif & Manajemen | VERIFIED IDF/MoD | CEO lama (Yossi Carmil) adalah veteran Pasukan Khusus IDF (Paratroopers) dan mantan pejabat di Kementerian Pertahanan Israel (IMOD).
Divisi Riset & Exploitation | VERIFIED (8200 TALENT PIPELINE) | Divisi R&D dan reverse engineering Cellebrite secara terdokumentasi mempekerjakan veteran eks-Unit 8200 & Unit 81 untuk menemukan zero-day vulnerabilities guna melakukan bootloader bypass dan encryption cracking.
Status Regulasi | DUAL-USE DEFENSE EXPORT | Penjualan dan lisensi ekspor Cellebrite secara hukum dikontrol dan diawasi langsung oleh Defense Export Controls Agency (DECA) Kementerian Pertahanan Israel.

  
### 3. REALITA ARSITEKTUR: PERAN DALAM RANTAI EKSTRAKSI DATA (DEVICE SEIZURE PIPELINE)
Meskipun humas Cellebrite sering memisahkan diri dari spyware jarak jauh (seperti NSO Group / Pegasus) dengan klaim "hanya butuh akses fisik", secara arsitektur sistem Cellebrite adalah mesin penyerapan data tingkat fisik (Physical Data Ingestion Engine).

```
[ PENGATURAN CHECKPOINT / PENAHANAN / PENYITAAN FISIK ]
                           │
                           ▼ (Penyitaan Perangkat / HP Tahanan)
┌──────────────────────────────────────────────────────────────────┐
│      CELLEBRITE UFED / INSEYETS (PHYSICAL EXPLOITATION)          │
│   • Bypass Lock Screen, PIN, Passcode, & Hardware Encryption     │
│   • Extraction: Memory Dump, Deleted Files, Passwords, SQLite    │
└──────────────────────────┬───────────────────────────────────────┘
                           │
                           ▼ (Ingestion Raw Data Feeder)
┌──────────────────────────────────────────────────────────────────┐
│            DATABASE RECONSTRUCTION & NETWORK MAPPING             │
│   • Ekstraksi Chat Log, Foto, Kontak, GPS History, WiFi Logs     │
│   • Pemetaan Graf Hubungan & Rekonstruksi Jaringan Intelijen     │
└──────────────────────────────────────────────────────────────────┘
``` 
  
<html><head></head><body><response-element class="no-md md-has-block-component" ng-version="0.0.0-PLACEHOLDER" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><code-block _nghost-ng-c2555737016="" class="ng-tns-c2555737016-243 enable-luminous-code-block ng-star-inserted" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><div _ngcontent-ng-c2555737016="" class="code-block ng-tns-c2555737016-243 ng-animate-disabled ng-trigger ng-trigger-codeBlockRevealAnimation" jslog="223238;track:impression,attention;BardVeMetadataKey:W1sicl9jOTUwMTE4YzhmYjMzZTRjIiwiY181NTQ2NmZlNDg3OGZiOTQ1IixudWxsLCJyY18xNzJjY2ViYjgzOWNmOWU0IixudWxsLG51bGwsImlkIixudWxsLDEsbnVsbCxudWxsLDEsMF1d" data-hveid="0" decode-data-ved="1" data-ved="0CAAQhtANahgKEwiV9qP1wcCXAxUAAAAAHQAAAAAQzgg" style="display: block; font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><div _ngcontent-ng-c2555737016="" class="formatted-code-block-internal-container ng-tns-c2555737016-243" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><div _ngcontent-ng-c2555737016="" class="animated-opacity ng-tns-c2555737016-243" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><pre _ngcontent-ng-c2555737016="" class="ng-tns-c2555737016-243" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><code _ngcontent-ng-c2555737016="" role="text" data-test-id="code-content" class="code-container formatted ng-tns-c2555737016-243 no-decoration-radius" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">
</code></pre><!----></div></div></div><!----><!----><!----></code-block><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----></response-element><h3 data-path-to-node="14" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">📡 Tiga Pilar Peran Teknis Lapangan:</h3><ol start="1" data-path-to-node="15" style="padding-inline-start: 32px; font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><li style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><p data-path-to-node="15,0,0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><b data-path-to-node="15,0,0" data-index-in-node="0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">Physical Lock &amp; Encryption Bypass:</b></p><p data-path-to-node="15,0,1" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">UFED memanfaatkan celah keamanan tingkat <i data-path-to-node="15,0,1" data-index-in-node="41" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">hardware/firmware</i> untuk mematikan proteksi enkripsi pada perangkat (iOS/Android), mengekstraksi kunci enkripsi dari memori, dan mengunduh memori fisik (<i data-path-to-node="15,0,1" data-index-in-node="193" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">bit-stream physical dump</i>).</p></li><li style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><p data-path-to-node="15,1,0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><b data-path-to-node="15,1,0" data-index-in-node="0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">Rekonstruksi Data Terhapus &amp; Terenkripsi:</b></p><p data-path-to-node="15,1,1" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">Melakukan ekstraksi mendalam (<i data-path-to-node="15,1,1" data-index-in-node="30" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">physical/file system extraction</i>) terhadap aplikasi pesan terenkripsi, riwayat lokasi spasial, dan berkas yang telah dihapus pengguna.</p></li><li style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><p data-path-to-node="15,2,0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><b data-path-to-node="15,2,0" data-index-in-node="0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">Penyedia Pakan Data (<i data-path-to-node="15,2,0" data-index-in-node="21" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">Data Feeder</i> untuk Profiling):</b></p><p data-path-to-node="15,2,1" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">Data mentah yang ditarik dari perangkat yang disita langsung dimasukkan ke dalam basis data intelijen untuk melakukan pemetaan hubungan, pemindaian kontak, serta pembentukan profil jaringan sasaran.</p></li></ol><h2 data-path-to-node="17" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">4. DOKUMENTASI PENGGUNAAN LAPANGAN (FAKTA FORENSIK TERVERIFIKASI)</h2>
  
</body></html>

 
Ranah Penggunaan | Status & Bukti Forensik | Detail Bukti
-- | -- | --
Penyitaan & Penahanan Palestina | TERDOKUMENTASI LAPANGAN | Dipakai secara terstruktur oleh Polisi Israel, IDF, dan Shin Bet sebagai alat standar di pos pemeriksaan (checkpoints) dan fasilitas penahanan untuk mengekstraksi seluruh isi ponsel warga yang ditahan.
Penyalahgunaan Regional (Yordania) | VERIFIED FORENSIC PROOF (Citizen Lab) | Laporan forensik Citizen Lab mengonfirmasi keberadaan Indicator of Compromise (IoC) dan penggunaan perangkat Cellebrite oleh otoritas keamanan Yordania untuk mengekstraksi data ponsel milik aktivis hak asasi manusia dan aktivis pro-Gaza.
 
---
> Cellebrite DI Ltd. (NASDAQ: CLBT)

- Atribusi Lineage: Bukan startup yang didirikan oleh Unit 8200, tetapi R&D teknisnya digerakkan oleh veteran Unit 8200/81 dan operasinya diawasi langsung di bawah regulasi ekspor militer IMOD/DECA.
 

- Evaluasi  : Narasi bahwa Cellebrite adalah "alat forensik sipil biasa" membiaskan fakta bahwa dalam topologi pengawasan terstruktur, UFED bertindak sebagai pintu masuk penyerapan data fisik (physical data ingestion gateway). Perangkat ini mengubah akses fisik atas barang sitaan menjadi pakan data mentah (raw intelligence feed) yang mengekstraksi riwayat spasial, jaringan kontak, dan data terenkripsi untuk kepentingan sistem kontrol dan pemetaan populasi.

## KESIMPULAN : 
*Cellebrite (CLBT) is an Israeli physical digital-forensics vendor regulated under Israeli Ministry of Defense export controls; while not founded by Unit 8200, its exploitation R&D relies on Unit 8200/81 talent to bypass device encryption, functioning as the primary physical-layer data ingestion node in device-seizure and population-profiling pipelines.*

## [[NSO Group]]