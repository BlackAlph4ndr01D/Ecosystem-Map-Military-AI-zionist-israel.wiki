Ringkasan berdasarkan pengetahuan internal yang saya (@GeminiAI)  punya soal infrastruktur *cloud* **NICE (CXone)**, tanpa pencarian web baru. Perlu dicatat dari awal bahwa daftar *region* dan *subprocessor* bisa berubah sewaktu-waktu, jadi tetap jadikan ini *baseline* awal untuk diverifikasi ulang di `Trust Center` resmi mereka nanti.

### 1. *Hosting Partner* Utama

* **AWS (Amazon Web Services):** Fondasi *cloud* publik utama untuk **NICE CXone** secara global.
* **Azure / GCP (terbatas):** Muncul di beberapa modul, integrasi khusus, atau opsi penyimpanan klien (*BYOS* / *backup*), tapi tulang punggung *platform* utamanya dikenal berbasis AWS.

### 2. Sebaran *Region* / Klaster Utama (Bukan PDN Lokal)

NICE CXone memakai *region* regional AWS untuk memenuhi aturan *data residency*, bukan menumpang di PDN masing-masing negara:

* **Amerika Utara:** Amerika Serikat (meliputi *US-East* & *US-West*, termasuk lingkungan khusus **FedRAMP** untuk instansi pemerintah AS) dan Kanada.
* **Eropa:** Jerman (Frankfurt) dan Inggris (London) — umumnya jadi *anchor* untuk kepatuhan GDPR.
* **Asia-Pasifik:** Australia (Sydney), Jepang (Tokyo), dan Singapura (sering dipakai untuk melayani klien Asia Tenggara bila tidak mewajibkan *hosting* lokal ketat di dalam negeri).

### 3. Posisi *On-Premise* / *Private Cloud*

* Untuk klien perbankan, telekomunikasi, atau pemerintahan di negara yang melarang data panggilan keluar yurisdiksi (termasuk skenario regulasi lokal yang ketat), biasanya mereka mengambil arsitektur **hybrid** atau **on-premise** (rekaman dan *storage* disimpan di *data center* lokal milik klien sendiri atau *cloud* privat yang disewa klien), bukan di klaster SaaS publik CXone.

### 4. Bagaimana dengan Cyberbit?

* **Cyberbit Range** berbeda model: sering digelar sebagai **platform *cloud* terkelola** (juga memanfaatkan infrastruktur *hyperscaler* seperti AWS di *region* besar untuk simulasi jarak jauh), **hybrid**, atau **on-premise penuh (*air-gapped*)** di fasilitas militer, instansi pemerintah, dan bank besar karena sifat skenario latihannya yang sensitif.
 
---

## Infrastruktur Cloud, Region & Model Deployment

Secara umum, layanan SaaS global seperti **NICE** dan **Cyberbit** tidak menumpang di Pusat Data Nasional (PDN) lokal, melainkan berjalan di atas *hyperscaler* publik (utamanya AWS) atau skema *on-premise* klien.

| Entitas / Platform | Hosting Partner Utama | Sebaran Region / Klaster Umum | Model Deployment Alternatif |
| :--- | :--- | :--- | :--- |
| **NICE CXone** (*Enterprise / CX*) | **AWS** (tulang punggung utama); Azure/GCP terbatas pada integrasi/opsi *storage* | **AS** (*US-East/West*, termasuk *FedRAMP*), **Kanada**, **Eropa** (Frankfurt, London), **APAC** (Sydney, Tokyo, Singapura) | **Hybrid / On-Premise** & **BYOS** (*Bring Your Own Storage*) di *data center* klien untuk regulasi residensi data ketat |
| **Cyberbit Range** (*Simulasi / SOC*) | **AWS** (untuk simulasi *cloud* terkelola) | Mengikuti *region* besar yang diizinkan kontrak/mitra | **Hybrid** atau **On-Premise penuh (*air-gapped*)** untuk fasilitas militer, instansi pemerintah, dan bank besar |

> **Catatan Verifikasi:** Daftar *region* dan *subprocessor* dapat berubah. Gunakan halaman `Trust Center` / *Subprocessor List* resmi vendor untuk memverifikasi lokasi pemrosesan data per kontrak—jangan berasumsi data disimpan secara terpusat atau di PDN lokal tanpa dokumen primer.

## [[Nice Systems]]