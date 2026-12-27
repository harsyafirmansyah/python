---
date: 2026-12-26
title: "Materi Python Shorthand If"
group: ""
sorts: 1
terms: "programing"
owner: Harsya Firmansyah
description: "content description"
---

## General
Jika Anda hanya memiliki satu pernyataan untuk dieksekusi, Anda dapat meletakkannya pada baris yang sama dengan if pernyataan tersebut.
Jika Anda memiliki satu pernyataan untuk ifdan satu untuk else, Anda dapat menempatkannya pada baris yang sama menggunakan ekspresi 
kondisional, ini disebut ekspresi kondisional (kadang-kadang dikenal sebagai "operator ternary").

Anda juga dapat menggunakan garis tunggal if/ elseuntuk memilih nilai dan menetapkannya ke variabel. Anda dapat menggabungkan ekspresi 
kondisional, tetapi usahakan tetap singkat agar mudah dibaca.

## Attribute
Catatan: Anda masih memerlukan tanda titik dua :setelah kondisi tersebut.
Pernyataan if singkat dan operator ternary harus digunakan ketika:
- Syarat dan tindakannya sederhana.
- Hal ini meningkatkan keterbacaan kode.
- Anda ingin membuat tugas singkat berdasarkan suatu kondisi.
## Example

Conain of example of code

###  code snipet 1
```
a = 5
b = 2
if a > b: print("a is greater than b")
```
###  code snipet 2
```
a = 2
b = 330
print("A") if a > b else print("B")
```
###  code snipet 3
```
a = 10
b = 20
bigger = a if a > b else b
print("Bigger is", bigger)
```
###  code snipet 4
```
a = 330
b = 330
print("A") if a > b else print("=") if a == b else print("B")
```
###  code snipet 5
```
x = 15
y = 20
max_value = x if x > y else y
print("Maximum value:", max_value)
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



