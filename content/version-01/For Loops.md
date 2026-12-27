---
date: 2026-12-26
title: "Materi For Loops"
group: ""
sorts: 1
terms: "programing"
owner: Harsya Firmansyah
description: "content description"
---

## General
Perulangan for digunakan untuk mengulang suatu urutan (baik berupa daftar, tuple, kamus, himpunan, atau string). Ini kurang mirip dengan 
kata kunci *for* dalam bahasa pemrograman lain, dan lebih berfungsi seperti metode iterator seperti yang ditemukan dalam bahasa pemrograman 
berorientasi objek lainnya. Dengan perulangan for, kita dapat mengeksekusi serangkaian pernyataan, satu kali untuk setiap item dalam daftar, 
tuple, set, dan lain sebagainya.

String juga merupakan objek yang dapat diiterasi karena berisi urutan karakter. Dengan pernyataan *break* , kita dapat menghentikan 
perulangan sebelum selesai memproses semua item. Pernyataan `*continue* memungkinkan kita dapat menghentikan iterasi loop saat ini dan 
melanjutkan ke iterasi berikutnya. Untuk menjalankan serangkaian kode dalam jumlah yang ditentukan, kita dapat menggunakan range(). 
Fungsi range() mengembalikan serangkaian angka, dimulai dari 0 secara default, dan bertambah 1 (secara default), dan berakhir pada 
angka yang ditentukan.

Fungsi ini range()secara default menggunakan nilai awal 0, namun dimungkinkan untuk menentukan nilai awal dengan menambahkan 
parameter: range(2, 6), yang berarti nilai dari 2 hingga 6 (tetapi tidak termasuk 6). Fungsi ini range()secara default akan menambah 
nilai urutan sebanyak 1, namun dimungkinkan untuk menentukan nilai penambahan dengan menambahkan parameter ketiga: :range(2, 30, 3).
Perulangan bersarang adalah perulangan di dalam perulangan. "Loop dalam" akan dieksekusi satu kali untuk setiap iterasi dari "loop luar".
Kata kunci *else* `in` dalam sebuah *for* perulangan menentukan blok kode yang akan dieksekusi ketika perulangan selesai.

## Attribute
Perulangan for tidak memerlukan variabel pengindeksan yang ditetapkan sebelumnya.
Catatan: Blok *else* TIDAK akan dieksekusi jika perulangan dihentikan oleh sebuah *break* pernyataan.
*for Loop* tidak boleh kosong, tetapi jika karena suatu alasan Anda memiliki for loop tanpa isi, tambahkan pernyataan pass untuk 
menghindari kesalahan.

## Example

Conain of example of code

###  code snipet 1
```
fruits = ["apple", "banana", "cherry"]
for x in fruits:
  print(x)
```
###  code snipet 2
```
fruits = ["apple", "banana", "cherry"]
for x in fruits:
  print(x)
  if x == "banana":
    break
```
###  code snipet 3
```
fruits = ["apple", "banana", "cherry"]
for x in fruits:
  if x == "banana":
    continue
  print(x)
```
###  code snipet 4
```
for x in range(6):
  print(x)
else:
  print("Finally finished!")
```
###  code snipet 5
```
adj = ["red", "big", "tasty"]
fruits = ["apple", "banana", "cherry"]

for x in adj:
  for y in fruits:
    print(x, y)
```
## Security and Privacy

Contain of information about security and privacy

## Technical Summary
Contain of information about tecnical things


## Spesifications

Contain of information about technology spesification

## Compability

Contain of compability of subject to another technology, using table for this kind of informtion.

## Reference

list of reference for documentation compilation, Use APA Style of citation
- ref 1
- ref 2



