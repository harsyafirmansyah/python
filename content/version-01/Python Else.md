---
date: 2026-12-26
title: "Python Else Statement"
group: ""
sorts: 1
terms: "programing"
owner: Harsya Firmansyah
description: "content description"
---

## General
Kata kunci else menangkap apa pun yang tidak tercakup oleh kondisi sebelumnya. Pernyataan else dieksekusi ketika kondisi if 
(dan kondisi elif lainnya ) bernilai False. Anda juga bisa memiliki elsetanpa tanda titik dua elif(:). Pernyataan *else* menyediakan 
tindakan default ketika tidak ada kondisi sebelumnya yang benar. Anggap saja sebagai "penangkap semua" untuk skenario apa pun yang 
tidak tercakup oleh pernyataan *if* dan *elif* Anda.

Anda dapat menggabungkan if, elif, dan else untuk menciptakan struktur pengambilan keputusan yang komprehensif. Pernyataan *else* 
berfungsi sebagai cadangan yang akan dieksekusi ketika tidak ada satu pun kondisi sebelumnya yang benar. Hal ini membuatnya berguna 
untuk penanganan kesalahan, validasi, dan penyediaan nilai default.

## Attribute
Catatan: Pernyataan else harus berada di akhir. Anda tidak dapat menggunakan elif setelah else.
## Example

Conain of example of code

###  code snipet 1
```
a = 200
b = 33
if b > a:
  print("b is greater than a")
elif a == b:
  print("a and b are equal")
else:
  print("a is greater than b")
```
###  code snipet 2
```
a = 200
b = 33
if b > a:
  print("b is greater than a")
else:
  print("b is not greater than a")
```
###  code snipet 3
```
number = 7

if number % 2 == 0:
  print("The number is even")
else:
  print("The number is odd")
```
###  code snipet 4
```
temperature = 22

if temperature > 30:
  print("It's hot outside!")
elif temperature > 20:
  print("It's warm outside")
elif temperature > 10:
  print("It's cool outside")
else:
  print("It's cold outside!")
```
###  code snipet 5
```
username = "Emil"

if len(username) > 0:
  print(f"Welcome, {username}!")
else:
  print("Error: Username cannot be empty")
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



