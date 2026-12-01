# 🍓 Dunia Struktur Data: Simulasi 6 Struktur Data

Animasi interaktif untuk memahami cara kerja **Array, Linked List, Stack, Queue, Tree (Binary Search Tree), dan Graph (BFS & DFS)** secara visual, langkah demi langkah, dengan tema pink stroberi yang lucu. 🐣

🔗 **Coba langsung:** https://syifaproject.github.io/Simulasi-6-Struktur-Data/

![Tampilan Dunia Struktur Data](assets/preview.png)

---

## ✨ Fitur

| Struktur Data | Analogi | Operasi yang bisa dicoba |
|---|---|---|
| 🗄️ **Array** | Loker bernomor | Isi `a[i]`, ambil `a[i]`, cari nilai (sequential search), acak isi |
| 🚂 **Linked List** | Kereta dan gerbong | Tambah di depan/belakang, cari, hapus node (HEAD, pointer `next`, NULL) |
| 🥞 **Stack** | Tumpukan pancake | Push, pop, peek, stack overflow/underflow (LIFO) |
| 🐧 **Queue** | Antrean di toko kue | Enqueue, dequeue, peek, FRONT/REAR (FIFO) |
| 🌳 **Tree (BST)** | Pohon bercabang | Insert, cari, traversal inorder/preorder/postorder |
| 🗺️ **Graph** | Peta rumah | Penelusuran BFS (pakai queue) dan DFS (pakai stack/rekursi) |

Setiap operasi dilengkapi:
- 🐣 penjelasan langkah demi langkah dari maskot Pipo
- ⏱️ kompleksitas waktu (notasi Big-O)
- 🧠 analogi sehari-hari dan contoh pemakaian di dunia nyata
- 🐢🐇 pengatur kecepatan animasi (pelan/normal/cepat)

## 🚀 Cara Menjalankan

**Online:** buka link GitHub Pages di atas.

**Offline:**
1. Download repository ini (**Code → Download ZIP**), lalu ekstrak.
2. Klik dua kali `index.html` untuk membukanya di browser.

Atau di VS Code: klik kanan `index.html` → **Open with Live Server**.

## 🛠️ Teknologi

- **HTML** untuk struktur halaman
- **CSS** untuk tampilan dan animasi (`@keyframes`)
- **JavaScript** (vanilla, tanpa library) untuk logika dan animasi langkah demi langkah (`async`/`await`)
- **SVG** untuk menggambar tree dan graph

Semua dalam satu file `index.html`, tanpa instalasi apa pun.

## 📁 Struktur Repository

```
Simulasi-6-Struktur-Data/
├── index.html      ← aplikasi animasi
├── README.md       ← dokumentasi ini
└── assets/
    └── preview.png ← gambar tampilan
```

## 👩‍💻 Pembuat

**Rayi Syifa Adriana Firmansyah, S.Kom.**
Magister Ilmu Komputer, Universitas Esa Unggul
Mata kuliah **MCS101 Topics in Programming**, Pertemuan 10: Struktur Data
