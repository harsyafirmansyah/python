---
date: 2026-12-26
title: "Materi Python Elif"
group: ""
sorts: 1
terms: "programing"
owner: Harsya Firmansyah
description: ""
---

## General
*Elif* adalah kata kunci pada python sebagai opsi kondisi lain jika kondisi sebelumnya salah. Elif memungkinkan untuk memeriksa 
kondisi yang bernilai True lalu segera mengeksekusinya. Beberapa pernyataan elif dapat digunakan berapa kali pun sesuai kebutuhan.
Python akan memeriksa setiap kondisi secara berurutan dan mengeksekusi kondisi pertama yang bernilai benar. 

Saat Anda menggunakan *elif*, Python mengevaluasi kondisi dari atas ke bawah. Begitu menemukan kondisi yang benar, blok tersebut 
akan dieksekusi dan semua kondisi yang tersisa akan dilewati.

Elif digunakan ketika memiliki beberapa kondisi yang saling eksklusif untuk diperiksa. Ini lebih efisien daripada menggunakan 
beberapa pernyataan *if* terpisah karena Python berhenti memeriksa setelah menemukan kondisi yang benar.
## Attribute
Penting: Hanya kondisi pertama yang benar yang akan dieksekusi. Bahkan jika beberapa kondisi benar, Python akan berhenti setelah 
mengeksekusi blok yang cocok pertama.
## Example

Conain of example of code

###  code snipet 1
```
a = 33
b = 33
if b > a:
  print("b is greater than a")
elif a == b:
  print("a and b are equal")
```
###  code snipet 2
```
score = 75

if score >= 90:
  print("Grade: A")
elif score >= 80:
  print("Grade: B")
elif score >= 70:
  print("Grade: C")
elif score >= 60:
  print("Grade: D")
```
###  code snipet 3
```
age = 25

if age < 13:
  print("You are a child")
elif age < 20:
  print("You are a teenager")
elif age < 65:
  print("You are an adult")
elif age >= 65:
  print("You are a senior")
```
###  code snipet 4
```
day = 3

if day == 1:
  print("Monday")
elif day == 2:
  print("Tuesday")
elif day == 3:
  print("Wednesday")
elif day == 4:
  print("Thursday")
elif day == 5:
  print("Friday")
elif day == 6:
  print("Saturday")
elif day == 7:
  print("Sunday")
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
- W3school. *[Pernyataan Elif Python]*. https://www.w3schools.com/python/python_if_elif.asp
- ref 2



