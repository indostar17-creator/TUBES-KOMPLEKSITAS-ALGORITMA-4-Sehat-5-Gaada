# TUBES KOMPLEKSITAS ALGORITMA 4 Sehat 5 Gaada
Tugas Besar Kompleksitas Algoritma Kelompok 4 Sehat 5 Gaada
Algoritma: Sequential Search

Nathania Okna Pariyanto       108082500010
Muhammad Zidane 				      108082500027
Zefanya Pijar Manullang		    108082530005
Tirmidzy Arthesis Sulaeman 		108082500014

1. Sistem Pencarian Data Mahasiswa Berdasarkan NIM
Algoritma: Sequential Search

Bentuk program: Aplikasi sederhana berbasis terminal/console.
Bahasa: Java
Gambaran program:
Pengguna memasukkan NIM yang ingin dicari. Program akan memeriksa daftar data mahasiswa satu per satu, kemudian menampilkan identitas mahasiswa apabila NIM ditemukan atau memberikan informasi apabila data tidak ditemukan.

Kenapa memilih studi kasus ini?
1. Sangat relevan dengan kehidupan mahasiswa dan lingkungan akademik.
2. Tidak memerlukan data yang kompleks. Cukup menggunakan array/list berisi data mahasiswa.
3. Sequential Search dapat diterapkan secara langsung tanpa harus mengurutkan data terlebih dahulu.
4. Mudah membandingkan implementasi iteratif dan rekursif karena keduanya melakukan proses pencarian yang sama.
5. Mudah menguji berbagai ukuran input, misalnya 100, 500, 1.000, hingga 10.000 data mahasiswa.

2. Deskripsi Studi Kasus
Studi kasus yang diangkat adalah sistem pencarian data mahasiswa berdasarkan Nomor Induk Mahasiswa (NIM). Program ini memungkinkan pengguna memasukkan NIM yang ingin dicari, kemudian sistem akan melakukan pencarian pada kumpulan data mahasiswa yang tersimpan dalam sebuah array. Proses pencarian dilakukan dengan memeriksa setiap elemen secara berurutan hingga data ditemukan atau seluruh elemen selesai diperiksa.

Program ini akan mengimplementasikan dua pendekatan Sequential Search, yaitu iteratif menggunakan perulangan dan rekursif menggunakan pemanggilan fungsi secara berulang. Kedua pendekatan akan dibandingkan berdasarkan kompleksitas waktu secara teoretis dan hasil pengukuran running time.

4. Deskripsi Dua Algoritma
   
4.1 Sequential Search Iteratif
Sequential Search iteratif merupakan metode pencarian data dengan memeriksa setiap elemen pada array secara berurutan menggunakan perulangan, dimulai dari elemen pertama hingga elemen yang dicari ditemukan atau seluruh elemen telah diperiksa.

Pada implementasinya, program akan membandingkan NIM mahasiswa pada setiap elemen dengan NIM yang dimasukkan oleh pengguna. Apabila ditemukan kecocokan, program akan mengembalikan posisi data tersebut. Apabila seluruh elemen telah diperiksa dan tidak ditemukan kecocokan, program akan mengembalikan nilai penanda bahwa data tidak ditemukan.

4.2 Sequential Search Rekursif
Sequential Search rekursif merupakan metode pencarian data yang menggunakan fungsi untuk memanggil dirinya sendiri dalam memeriksa elemen array secara berurutan.
Proses pencarian dimulai dari indeks pertama. Fungsi akan membandingkan NIM pada indeks saat ini dengan NIM yang dicari. Apabila ditemukan kecocokan, fungsi mengembalikan posisi data tersebut. Namun, apabila belum ditemukan, fungsi akan memanggil dirinya kembali dengan indeks berikutnya hingga data ditemukan atau mencapai akhir array sebagai kondisi penghentian (base case).

