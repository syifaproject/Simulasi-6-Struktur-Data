# 🍓 Struktur Data Lab: Simulasi 6 Struktur Data

Laboratorium interaktif untuk memahami **Array, Linked List, Stack, Queue, Tree (Binary Search Tree), dan Graph**: apa itu, **kenapa diciptakan**, bagaimana cara kerjanya langkah demi langkah, dan **mana yang paling cepat** untuk operasi Add, Insert, Delete, dan Search.

🔗 **Coba langsung:** https://syifaproject.github.io/Simulasi-6-Struktur-Data/

![Tampilan Ikhtisar](preview.png)

---

## ✨ Fitur

**1. Ikhtisar**
Pengantar kenapa struktur data dibutuhkan, linimasa kemunculan keenam struktur data, dan kartu navigasi materi.

**2. Enam halaman struktur data.** Setiap halaman berisi:
- definisi dan karakteristik
- **Why**: masalah yang membuat struktur data itu diciptakan, beserta sejarah singkatnya
- contoh pemakaian di dunia nyata
- simulasi interaktif dengan penjelasan per langkah dan riwayat langkah
- tabel kompleksitas Big-O serta kelebihan dan kekurangan

| Struktur Data | Operasi pada simulasi |
|---|---|
| Array | Set, get, search, acak isi |
| Linked List | Add di depan/belakang, search, delete (HEAD, pointer, NULL) |
| Stack | Push, pop, peek, overflow/underflow (LIFO) |
| Queue | Enqueue, dequeue, peek, FRONT/REAR (FIFO) |
| Tree (BST) | Insert, search, traversal inorder/preorder/postorder |
| Graph | Penelusuran BFS (queue) dan DFS (stack/rekursi) |

**3. Komparasi**
Keenam struktur data diadu pada **data yang sama** dan **detak waktu yang sama** untuk operasi **Add, Insert, Delete, dan Search**. Jumlah data dan posisi target bisa diatur. Jumlah langkahnya dihitung dari simulasi sungguhan, lalu ditampilkan peringkat, grafik, dan penjelasannya. Dilengkapi tabel komparasi Big-O.

![Tampilan Komparasi](preview-komparasi.png)

## 🚀 Cara Menjalankan

- **Online:** buka link GitHub Pages di atas.
- **Offline:** download repository (**Code → Download ZIP**), ekstrak, lalu klik dua kali `index.html`. Bisa juga lewat VS Code: klik kanan `index.html` → **Open with Live Server**.

## 🛠️ Teknologi

HTML, CSS, dan **JavaScript murni** (tanpa library), dengan SVG untuk tree dan graph. Semuanya dalam satu file `index.html`.

## 📁 Struktur Repository

```
Simulasi-6-Struktur-Data/
├── index.html               ← aplikasi
├── README.md                ← dokumentasi
├── preview.png              ← tangkapan layar ikhtisar
└── preview-komparasi.png    ← tangkapan layar komparasi
```

## 👩‍💻 Pembuat

**Rayi Syifa Adriana Firmansyah, S.Kom.**
Magister Ilmu Komputer, Universitas Esa Unggul
Mata kuliah **MCS101 Topics in Programming**, Pertemuan 10: Struktur Data
