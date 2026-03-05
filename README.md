# 545618-Assignment03
### Alitha Rachma Choirunnisa - 24/545618/TK/60711

Assignment 03: Arrays & Algorithm Analysis

Course: TKU211231 Data Structures and Algorithms

Department: Electrical and Information Engineering, Universitas Gadjah Mada

## 1. Description of Solutions
 - Problem 1 (Algorithm Analysis): Analisis mengenai jumlah operasi eksak T(n) dan klasifikasi Big-O untuk tiga cuplikan kode (Snippet A, B, dan C) menggunakan model biaya standar
 - Problem 2 (DynArray): Implementasi array yang dapat berubah ukurannya (resizable array) menggunakan struct dan fungsi bebas. Fitur utama mencakup manajemen memori manual (alokasi heap) dan strategi penggandaan kapasitas otomatis saat penuh.
 - Problem 3 (Search Algorithms): Implementasi dan perbandingan performa antara Linear Search dan Binary Search iteratif pada array terurut dengan berbagai ukuran n.
 - Problem 4 (Amortized Analysis): Analisis biaya teramortisasi dari operasi pushBack. Membandingkan efisiensi antara strategi pertumbuhan kapasitas doubling (penggandaan) vs fixed-increment (penambahan tetap).

## 2. Compilation Commands
 - Problem 2 (DynArray):
   Bash
   g++ -std=c++17 -Wall -Wextra problem2.cpp -o problem2
 - Problem 3 (Search Algorithms):
   Bash
   g++ -std=c++17 -Wall -Wextra problem3.cpp -o problem3

## 3. Known Issues or Limitations
 - Fungsi insertAt dan removeAt mengasumsikan indeks yang diberikan berada dalam rentang valid (0 <= index < size) sesuai soal.
 - binarySearch hanya akan memberikan hasil yang akurat jika array dalam kondisi terurut.
 - Program menggunakan memori dinamis, sehingga pemanggilan freeArray sangat krusial untuk mencegah kebocoran memori.

## 4. Time Spent on the Assignment
 +- 3 hari
 
