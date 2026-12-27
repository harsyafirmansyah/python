---
date: 2026-12-26
title: "Materi Python Match"
group: ""
sorts: 1
terms: "programing"
owner: Harsya Firmansyah
description: "content description"
---

## General
Pernyataan *match* digunakan untuk melakukan tindakan berbeda berdasarkan kondisi yang berbeda. Daripada menulis banyak if..else 
pernyataan, Anda bisa menggunakan match pernyataan berikut. Pernyataan tersebut match memilih salah satu dari banyak blok kode yang 
akan dieksekusi. Cara kerja match sebagai berikut:
- Ekspresi tersebut matchdievaluasi sekali.
- Nilai ekspresi tersebut dibandingkan dengan nilai masing-masing case.
- Jika ditemukan kecocokan, blok kode yang terkait akan dieksekusi.

Gunakan karakter garis bawah _ sebagai nilai kasus terakhir jika Anda ingin blok kode dieksekusi ketika tidak ada kecocokan lain.
Gunakan karakter pipa | sebagai operator "atau" dalam evaluasi kasus untuk memeriksa kecocokan lebih dari satu nilai dalam satu kasus.
Anda dapat menambahkan pernyataan *if* dalam evaluasi kasus sebagai pengecekan kondisi tambahan.
## Attribute
Nilai _ akan selalu cocok, jadi penting untuk menempatkannya sebagai kasus terakhir agar berfungsi sebagai kasus default.
## Example

Conain of example of code

###  code snipet 1
```
day = 4
match day:
  case 1:
    print("Monday")
  case 2:
    print("Tuesday")
  case 3:
    print("Wednesday")
  case 4:
    print("Thursday")
  case 5:
    print("Friday")
  case 6:
    print("Saturday")
  case 7:
    print("Sunday")
  ```
###  code snipet 2
```
day = 4
match day:
  case 6:
    print("Today is Saturday")
  case 7:
    print("Today is Sunday")
  case _:
    print("Looking forward to the Weekend")
```
###  code snipet 3
```
day = 4
match day:
  case 1 | 2 | 3 | 4 | 5:
    print("Today is a weekday")
  case 6 | 7:
    print("I love weekends!")
```
###  code snipet 4
```
month = 5
day = 4
match day:
  case 1 | 2 | 3 | 4 | 5 if month == 4:
    print("A weekday in April")
  case 1 | 2 | 3 | 4 | 5 if month == 5:
    print("A weekday in May")
  case _:
    print("No match")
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



