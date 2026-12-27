---
date: 2026-12-24T09:00:00+07:00
title: "Pernyataan If Bersarang"
group: ""
sorts: 1
terms: "programing"
owner: Harsya Firmansyah
description: "content description"
---

## General
Anda dapat memiliki if pernyataan di dalam if pernyataan. Ini disebut pernyataan bersarang if. Setiap tingkat penestingan menciptakan 
tingkat pengambilan keputusan yang lebih dalam. Kode tersebut mengevaluasi kondisi dari yang terluar ke dalam. Anda dapat membuat 
struktur bertingkat sedalam yang dibutuhkan, tetapi perlu diingat bahwa terlalu banyak tingkatan dapat membuat kode lebih sulit dibaca.
Terkadang, pernyataan if bersarang dapat disederhanakan menggunakan operator logika seperti dan. Pilihannya tergantung pada logika Anda.

## Attribute
Contain attribute of documentation
## Example

Conain of example of code

###  code snipet 1
```
x = 41

if x > 10:
  print("Above ten,")
  if x > 20:
    print("and also above 20!")
  else:
    print("but not above 20.")
```
###  code snipet 2
```
age = 25
has_license = True

if age >= 18:
  if has_license:
    print("You can drive")
  else:
    print("You need a license")
else:
  print("You are too young to drive")
```
###  code snipet 3
```
score = 85
attendance = 90
submitted = True

if score >= 60:
  if attendance >= 80:
    if submitted:
      print("Pass with good standing")
    else:
      print("Pass but missing assignment")
  else:
    print("Pass but low attendance")
else:
  print("Fail")
```
###  code snipet 4
```
temperature = 25
is_sunny = True

if temperature > 20:
  if is_sunny:
    print("Perfect beach weather!")
```
###  code snipet 5
```
username = "Emil"
password = "python123"
is_active = True

if username:
  if password:
    if is_active:
      print("Login successful")
    else:
      print("Account is not active")
  else:
    print("Password required")
else:
  print("Username required")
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



