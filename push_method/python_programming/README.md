# Aplikasi Sederhana: Perhitungan Pajak
## Deskripsi Program

- Program untuk menghitung total pendapatan dan total pajak dari kumpulan transaksi dibuat menggunakan Python.
- Program dibuat dengan membagi proses perhitungan ke dalam dua Class yang memproses per satu transaksi dan gabungan transaksi.
- Perhitungan utama dilakukan per satu transaksi dalam Class Order. Class ini menghitung pajak untuk satu transaksi.
- Perhitungan total pendapatan dan total pajak dilakukan dalam Class OrderProcessing. Class ini menghitung total dengan memanggil objek yang menggunakan Order dan melakukan perhitungan total pendapatan dan pajak berdasarkan hasil tersebut. Class ini tidak mengakses datanya secara langsung melainkan hanya mendapatkan hasil output dari method yang dipanggil. Hal ini mendemonstrasikan konsep encapsulation.

## Pengujian Program
- Menambahkan tiga data pesanan dengan total harga Rp. 300.000
- Program menampilkan total pendapatan dan total pajak gabungan yang sesuai dengan kriteria yang ditentukan.

```
== Daftar Pesanan ==
ID: 001 | Nama: Budi | Tanggal: 2026-06-23 | Total: 100000 
ID: 002 | Nama: Siti | Tanggal: 2026-06-24 | Total: 100000 
ID: 003 | Nama: Andi | Tanggal: 2026-06-25 | Total: 100000 

== Hasil Perhitungan ==
 Total Pendapatan: 300000
 Total Pajak (10%): 30000.0
```
