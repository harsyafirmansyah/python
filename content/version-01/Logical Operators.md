---
date: 2026-12-24T09:00:00+07:00
title: "Materi Logika Operator"
group: ""
sorts: 1
terms: "programing"
owner: Harsya Firmansyah
description: "content description"
---

## General
Kata kunci and adalah operator logika, dan digunakan untuk menggabungkan pernyataan kondisional. Kedua kondisi harus benar 
agar seluruh ekspresi menjadi benar. Kata kunci or adalah operator logika, dan digunakan untuk menggabungkan pernyataan kondisional. 
Setidaknya satu kondisi harus benar agar seluruh ekspresi menjadi benar. Kata kunci not adalah operator logika, dan digunakan 
untuk membalikkan hasil dari pernyataan kondisional. 

Anda dapat menggabungkan beberapa operator logika dalam satu ekspresi. Python mengevaluasi "not" terlebih dahulu, kemudian 
"and", lalu "or". Saat menggabungkan beberapa operator logika, gunakan tanda kurung untuk memperjelas maksud Anda dan mengontrol
urutan evaluasi.

## Attribute
Operator logika digunakan untuk menggabungkan pernyataan kondisional. Python memiliki tiga operator logika:
- and- Mengembalikan True jika kedua pernyataan tersebut benar
- or- Mengembalikan True jika salah satu pernyataan benar
- not- Membalikkan hasilnya, mengembalikan False jika hasilnya benar

Memahami cara kerja operator logika dengan nilai yang berbeda:
*and* Tabel Kebenaran Operator
| Kondisi 1 | Kondisi 2 | Hasil |
| :--- | :---: | :---: |
| True | True | True |
| True | False | False |
| False | True | False |
| False | False | False |

*or* Tabel Kebenaran Operator
| Kondisi 1 | Kondisi 2 | Hasil |
| :--- | :---: | :---: |
| True | True | True |
| True | False | True |
| False | True | True |
| False | False | False |

## Example

Conain of example of code

###  code snipet 1
```
a = 200
b = 33
c = 500
if a > b and c > a:
  print("Both conditions are True")
```
###  code snipet 2
```
a = 200
b = 33
c = 500
if a > b or a > c:
  print("At least one of the conditions is True")
```
###  code snipet 3
```
a = 33
b = 200
if not a > b:
  print("a is NOT greater than b")
```
###  code snipet 4
```
age = 25
is_student = False
has_discount_code = True

if (age < 18 or age > 65) and not is_student or has_discount_code:
  print("Discount applies!")
```
###  code snipet 5
```
temperature = 25
is_raining = False
is_weekend = True

if (temperature > 20 and not is_raining) or is_weekend:
  print("Great day for outdoor activities!")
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



