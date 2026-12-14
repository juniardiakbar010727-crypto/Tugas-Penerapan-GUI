# Kalkulator Manajemen Gaji Bulanan (`ManajemenGajiGUI`)

Aplikasi desktop berbasis **Java Swing** untuk membantu menghitung dan membagi alokasi gaji bulanan secara otomatis berdasarkan skema pengelolaan keuangan yang dipilih.

---

## 5 Komponen Utama GUI (`Class` & `Interface`)

| No | Komponen (`Class` / `Interface`) | Jenis | Peran Utama dalam Aplikasi |
| :--- | :--- | :--- | :--- |
| 1 | `JFrame` | Class | Jendela utama aplikasi berjudul **"Kalkulator Manajemen Gaji Bulanan"** yang menampung seluruh komponen antarmuka. |
| 2 | `JPanel` | Class | Wadah pengatur tata letak (*container*) untuk mengelompokkan kontrol input di bagian atas serta area tampilan hasil di bagian bawah. |
| 3 | `JLabel` | Class | Menampilkan label keterangan statis seperti **"Gaji Bulanan (Rp):"** dan **"Pilih Skema:"**. |
| 4 | `JTextField` & `JComboBox` | Class | `JTextField` menerima input nominal gaji bulanan pengguna, sedangkan `JComboBox` menyediakan pilihan skema alokasi (seperti *Skema Prioritas Tabungan* dan *Skema Seimbang*). |
| 5 | `JButton` & `ActionListener` | Class & Interface | `JButton` menyediakan tombol **"Hitung Alokasi"** dan **"Reset"**, sedangkan `ActionListener` menangani *event* klik untuk memproses perhitungan atau mengosongkan input/hasil. |

---

### Rincian Peran Komponen pada Aplikasi

1. **`JFrame`**
   Menjadi *window* utama aplikasi beserta tombol kontrol jendela (*minimize*, *maximize*, *close*) dan judul aplikasi.
2. **`JPanel`**
   Memisahkan bar kontrol (input nominal, pilihan skema, dan tombol aksi) dengan area keluaran laporan rincian alokasi dana agar tampilan tetap rapi.
3. **`JLabel`**
   Memperjelas fungsi tiap kolom kontrol kepada pengguna sebelum memasukkan nilai atau memilih skema.
4. **`JTextField` & `JComboBox`**
   * `JTextField` menangkap angka gaji bulanan (contoh pada tampilan: `1000000`).
   * `JComboBox` memudahkan pengguna berganti skema alokasi tanpa harus mengetik ulang persentase secara manual.
5. **`JButton` & `ActionListener`**
   * Tombol **Hitung Alokasi** memicu kalkulasi pembagian pos (*Kebutuhan Pokok*, *Investasi*, *Dana Darurat*, *Kirim Orang Tua*, dan *Hiburan*) beserta saran keuangan.
   * Tombol **Reset** mengembalikan kolom input gaji menjadi kosong dan membersihkan area hasil perhitungan.

---

## Tampilan Antarmuka (`GUI Preview`)

* **Perhitungan Skema Prioritas Tabungan (`35% / 25% / 20% / 15% / 5%`)**  
  ![Skema Prioritas Tabungan](screenshots/prioritas-tabungan.png)

* **Perhitungan Skema Seimbang (`40% / 15% / 15% / 20% / 10%`)**  
  ![Skema Seimbang](screenshots/skema-seimbang.png)

* **Tampilan Setelah Tombol Reset Ditekan**  
  ![Setelah Reset](screenshots/setelah-reset.png)

---

## Cara Menjalankan Program

1. *Clone* repositori:
   ```bash
   git clone [https://github.com/juniardiakbar010727-crypto/Tugas-Penerapan-GUI.git](https://github.com/juniardiakbar010727-crypto/Tugas-Penerapan-GUI.git)