---
date: 2026-12-26
title: "Materi Pass Statement"
group: ""
sorts: 1
terms: "programing"
owner: Harsya Firmansyah
description: "content description"
---

## General
Pernyataan if tidak boleh kosong, tetapi jika karena suatu alasan anda memiliki if pernyataan tanpa isi, masukkan isi pernyataan pass 
tersebut untuk menghindari kesalahan. Pernyataan *pass* adalah operasi null - tidak ada yang terjadi saat dieksekusi. Pernyataan ini 
berfungsi sebagai tempat penampung.

Selama pengembangan, Anda mungkin ingin membuat sketsa struktur program Anda sebelum mengimplementasikan detailnya. Pernyataan *pass*
memungkinkan Anda melakukan ini tanpa kesalahan sintaks. Komentar diabaikan oleh Python, tetapi *pass* adalah pernyataan sebenarnya 
yang dieksekusi (meskipun tidak melakukan apa pun). Anda membutuhkan *pass* di tempat Python mengharapkan pernyataan, bukan hanya komentar.
Anda dapat menggunakan *pass* di cabang mana pun dari pernyataan *if-elif-else*. Meskipun di sini kita fokus pada penggunaan pernyataan if, 
*pass* juga umum digunakan dengan perulangan, fungsi, dan kelas.

## Attribute
Pernyataan "pass" berguna dalam beberapa situasi:
- Saat Anda membuat struktur kode tetapi belum mengimplementasikan logikanya.
- Ketika sebuah pernyataan diperlukan secara sintaksis tetapi tidak ada tindakan yang dibutuhkan.
- Sebagai tempat penampung untuk kode di masa mendatang selama pengembangan.
- Dalam fungsi atau kelas kosong yang rencananya akan Anda implementasikan nanti.
## Example

Conain of example of code

###  code snipet 1
```
a = 33
b = 200

if b > a:
  pass
```
###  code snipet 2
```
age = 20

if age < 18:
  pass # TODO: Add underage logic later
else:
  print("Access granted")
```
###  code snipet 3
```
score = 85

if score > 90:
  pass # This is excellent
print("Score processed")
```
###  code snipet 4
```
value = 50

if value < 0:
  print("Negative value")
elif value == 0:
  pass # Zero case - no action needed
else:
  print("Positive value")
```
###  code snipet 5
```
def calculate_discount(price):
  pass # TODO: Implement discount logic

# Function exists but doesn't do anything yet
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



