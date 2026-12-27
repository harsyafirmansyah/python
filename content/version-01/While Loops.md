---
date: 2026-12-24T09:00:00+07:00
title: "title"
group: ""
sorts: 1
terms: "programing"
owner: your name
description: "content description"
---

## General
Dengan perulangan while, kita dapat mengeksekusi serangkaian pernyataan selama suatu kondisi bernilai benar. Perulangan while 
membutuhkan variabel-variabel yang relevan agar siap digunakan. Dengan pernyataan *break*, kita dapat menghentikan perulangan 
meskipun kondisi while bernilai benar.

Dengan pernyataan *continue*, kita dapat menghentikan iterasi saat ini, dan melanjutkan ke iterasi berikutnya. Dengan pernyataan 
*else*, kita dapat menjalankan blok kode sekali saja ketika kondisi tersebut tidak lagi benar.

## Attribute
Python memiliki dua perintah perulangan dasar:
- perulangan while
- perulangan for

Catatan: ingat untuk menambah nilai i, jika tidak, perulangan akan terus berlanjut tanpa henti.
Catatan: Blok *else* TIDAK akan dieksekusi jika perulangan dihentikan oleh sebuah pernyataan *break*.
## Example

Conain of example of code

###  code snipet 1
```
i = 1
while i < 6:
  print(i)
  i += 1
```
###  code snipet 2
```
i = 1
while i < 6:
  print(i)
  if i == 3:
    break
  i += 1
```
###  code snipet 3
```
i = 0
while i < 6:
  i += 1
  if i == 3:
    continue
  print(i)
```
###  code snipet 4
```
i = 1
while i < 6:
  print(i)
  i += 1
else:
  print("i is no longer less than 6")
```
###  code snipet 5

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



