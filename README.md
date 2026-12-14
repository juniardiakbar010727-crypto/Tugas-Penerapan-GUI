# Tugas Penerapan GUI

Repositori ini berisi implementasi aplikasi berbasis antarmuka grafis (**Graphical User Interface / GUI**) untuk memenuhi tugas mata kuliah pemrograman.

## 5 Komponen Utama GUI (Class & Interface)

| No | Komponen (`Class` / `Interface`) | Jenis | Peran Utama dalam Aplikasi |
| :--- | :--- | :--- | :--- |
| 1 | `JFrame` | Class | Jendela utama (*main window*) aplikasi yang menampung seluruh elemen GUI, judul *window*, ukuran layar, dan tombol kontrol jendela. |
| 2 | `JPanel` | Class | Wadah (*container*) untuk mengelompokkan komponen secara terstruktur (misalnya panel input, panel tombol, atau panel hasil) dengan *layout manager* tertentu. |
| 3 | `JLabel` | Class | Menampilkan teks informasi statis, judul bagian, atau label kolom input bagi pengguna. |
| 4 | `JTextField` | Class | Kolom input teks satu baris untuk menerima data atau angka yang dimasukkan oleh pengguna. |
| 5 | `JButton` & `ActionListener` | Class & Interface | `JButton` menyediakan tombol aksi yang dapat diklik, sedangkan `ActionListener` menangani *event* saat tombol ditekan untuk memproses logika aplikasi. |

---

### Rincian Peran Tiap Komponen

1. **`JFrame` (Window Utama)**
   Digunakan sebagai *frame* utama aplikasi. Mengatur ukuran jendela, posisi tampilan di layar, perilaku saat ditutup, serta menjadi tempat menempelnya *panel* utama.

2. **`JPanel` (Pengatur Tata Letak / Container)**
   Membantu membagi tampilan antarmuka menjadi beberapa bagian agar rapi dan mudah diatur menggunakan *layout* (seperti `BorderLayout`, `GridLayout`, atau `FlowLayout`).

3. **`JLabel` (Label Informasi)**
   Menampilkan keterangan pada setiap kolom isian, judul aplikasi, maupun status/pesan keluaran singkat di layar.

4. **`JTextField` (Input Data Pengguna)**
   Menangkap masukan pengguna (seperti nama, jumlah/nominal, atau parameter input) sebelum divalidasi dan diproses oleh program.

5. **`JButton` & `ActionListener` (Pemicu Aksi & Event Handling)**
   Menghubungkan interaksi klik pengguna pada tombol (seperti *Hitung*, *Simpan*, *Reset*, atau *Hapus*) dengan metode pemrosesan data dan pembaruan tampilan GUI.

---

## Cara Menjalankan Program

1. *Clone* repositori ini:
   ```bash
   git clone [https://github.com/juniardiakbar010727-crypto/Tugas-Penerapan-GUI.git](https://github.com/juniardiakbar010727-crypto/Tugas-Penerapan-GUI.git)
