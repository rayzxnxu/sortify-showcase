
# Sortify — Edukasi Pilah Sampah (AI & Blockchain)

**Sortify** adalah aplikasi web edukasi pemilahan sampah yang menggabungkan klasifikasi citra berbasis AI (MobileNetV2 CNN & SVM), penjelasan edukatif (Gemini LLM dengan *fallback* katalog lokal), serta koleksi kartu edukasi *semi-fungible* berstandar **ERC-1155** di jaringan **Ethereum Sepolia Testnet** dengan metadata terdesentralisasi di **Pinata IPFS**.

### Ringkasan Fitur & Teknologi
* **Klasifikasi AI & Edukasi:** FastAPI, PyTorch (MobileNetV2), scikit-learn (SVM), dan Google Gemini dengan *grounded prompting*.
* **Human-in-the-Loop:** Rekomendasi AI bersifat *off-chain*; kurator dapat meninjau atau mengoreksi kategori final sebelum menandatangani pencetakan kartu.
* **Web3 & Koleksi Kartu:** React, Vite, Tailwind CSS, Ethers.js v6, MetaMask, Solidity ERC-1155 (`SortifyCards`), dan Pinata IPFS.

> *Catatan: Seluruh tangkapan layar di bawah menggunakan data demo.*

---

## 🖼️ Screenshot Antarmuka

### 1. Halaman Awal — Belum Connect Wallet
*Halaman utama Sortify yang menampilkan status kontrak Sepolia, tombol Connect Wallet, dan area unggah foto sampah untuk klasifikasi AI.*

![Halaman Awal](01_halaman_awal.png)

### 2. Hasil Klasifikasi AI & Form Minting
*Tampilan rekomendasi kategori AI beserta skor keyakinan, penjelasan edukatif, dan panel tinjauan kurator sebelum mencetak kartu ERC-1155.*

![Hasil Klasifikasi AI dan Form Minting](02_hasil_klasifikasi.png)

### 3. Galeri Kartu ERC-1155
*Koleksi tiga kartu edukasi sampah (#1 Organik, #2 Anorganik, #3 Kertas) yang memuat aset IPFS beserta informasi kuota.*

![Galeri Kartu ERC-1155](03_galeri_kartu.png)
