# Materi Python

- Nama: Harsya Firmansyah
- NIM: 1251170075
- Kelas: 3B
- Sumber: https://www.w3schools.com/python/python_conditions.asp
---
## Penjelasan Materi
### Materi 1: Python If...Else
1. Python If
  Python mendukung kondisi logika umum dari matematika:
- Sama dengan: a == b
- Tidak Sama Dengan: a != b
- Kurang dari: a < b
- Kurang dari atau sama dengan: a <= b
- Lebih besar dari: a > b
- Lebih besar dari atau sama dengan: a >= b
  Kondisi-kondisi ini dapat digunakan dengan beberapa cara, yang paling umum dalam "pernyataan if" dan perulangan. Pernyataan "if" ditulis dengan menggunakan kata kunci if, contoh:
```
a = 33
b = 200
if b > a:
  print("b is greater than a")
```
  Dalam contoh ini, kita menggunakan dua variabel, a dan b , yang digunakan sebagai bagian dari pernyataan if untuk menguji apakah b lebih besar dari a . Karena a adalah 33 , dan b adalah 200 , kita tahu bahwa 200 lebih besar dari 33, dan karenanya kita mencetak ke layar bahwa "b lebih besar dari a".
  Pernyataan if mengevaluasi suatu kondisi (ekspresi yang menghasilkan True atau False ). Jika kondisinya benar, blok kode di dalam pernyataan if akan dieksekusi. Jika kondisinya salah, blok kode akan dilewati, contoh:
```
number = 15
if number > 0:
  print("The number is positive")
```
  Python mengandalkan indentasi (spasi di awal baris) untuk menentukan cakupan dalam kode. Bahasa pemrograman lain sering menggunakan kurung kurawal untuk tujuan ini, tugas:
```
a = 33
b = 200
if b > a:
print("b is greater than a") # you will get an error
```
  Anda dapat memiliki beberapa pernyataan di dalam blok if. Semua pernyataan harus diberi indentasi pada level yang sama.
```
age = 20
if age >= 18:
  print("You are an adult")
  print("You can vote")
  print("You have full legal rights")
```
  Variabel Boolean dapat digunakan langsung dalam pernyataan if tanpa operator perbandingan, contoh:
```
is_logged_in = True
if is_logged_in:
  print("Welcome back!")
```
  Python dapat mengevaluasi berbagai jenis nilai sebagai Benar atau Salah dalam pernyataan if. Nol ( 0 ), string kosong ( "" ), None , dan koleksi kosong diperlakukan sebagai False . Semua yang lain diperlakukan sebagai True. Ini termasuk angka positif ( 5 ), angka negatif ( -3 ), dan string apa pun yang tidak kosong (bahkan "False" diperlakukan sebagai True karena merupakan string yang tidak kosong).
  
2. Python Elif
  Kata kunci elif adalah cara Python untuk mengatakan "jika kondisi sebelumnya tidak benar, maka coba kondisi ini". Kata kunci elif memungkinkan Anda untuk memeriksa beberapa ekspresi untuk nilai True dan mengeksekusi blok kode segera setelah salah satu kondisi bernilai True, contoh:
```
a = 33
b = 33
if b > a:
  print("b is greater than a")
elif a == b:
  print("a and b are equal")
```
  Dalam contoh ini, a sama dengan b , jadi kondisi pertama tidak benar, tetapi kondisi elif benar, sehingga kita mencetak ke layar bahwa "a dan b sama".
  Anda dapat menggunakan pernyataan elif sebanyak yang Anda butuhkan. Python akan memeriksa setiap kondisi secara berurutan dan mengeksekusi kondisi pertama yang bernilai benar, contoh:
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
  Dalam contoh ini, program memeriksa setiap kondisi secara berurutan. Karena skornya adalah 75, program akan mencetak "Nilai: C" (kondisi pertama yang bernilai benar).
  Saat Anda menggunakan *elif* , Python mengevaluasi kondisi dari atas ke bawah. Begitu menemukan kondisi yang benar, blok tersebut akan dieksekusi dan semua kondisi yang tersisa akan dilewati. Sebagai catatan penting, Hanya kondisi pertama yang benar yang akan dieksekusi. Bahkan jika beberapa kondisi benar, Python akan berhenti setelah mengeksekusi blok yang cocok pertama. Contoh:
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
  Gunakan *elif* ketika Anda memiliki beberapa kondisi yang saling eksklusif untuk diperiksa. Ini lebih efisien daripada menggunakan beberapa pernyataan *if* terpisah karena Python berhenti memeriksa setelah menemukan kondisi yang benar. Contoh:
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

3. Python Else
  Kata kunci *else* menangkap apa pun yang tidak tercakup oleh kondisi sebelumnya. Pernyataan *else* dieksekusi ketika kondisi *if* (dan kondisi *elif* lainnya ) bernilai False. Contoh:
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
  Dalam contoh ini, a lebih besar dari b , jadi kondisi pertama tidak benar, begitu pula kondisi elif tidak benar, jadi kita beralih ke kondisi else dan mencetak ke layar bahwa "a lebih besar dari b".
  Anda juga bisa memiliki elsetanpa tanda elif, contoh:
```
a = 200
b = 33
if b > a:
  print("b is greater than a")
else:
  print("b is not greater than a")
```
Ini menciptakan pilihan dua arah yang sederhana: jika kondisinya benar, jalankan satu blok; jika tidak, jalankan blok else.
  Pernyataan *else* menyediakan tindakan default ketika tidak ada kondisi sebelumnya yang benar. Anggap saja sebagai "penangkap semua" untuk skenario apa pun yang tidak tercakup oleh pernyataan *if* dan *elif* Anda. Sebagai catatan, pernyataan else harus berada di akhir. Anda tidak dapat menggunakan elif setelah else. Contoh:
```
number = 7

if number % 2 == 0:
  print("The number is even")
else:
  print("The number is odd")
```
  Anda dapat menggabungkan if , elif , dan else untuk menciptakan struktur pengambilan keputusan yang komprehensif. Contoh:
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
  Pernyataan *else* berfungsi sebagai cadangan yang akan dieksekusi ketika tidak ada satu pun kondisi sebelumnya yang benar. Hal ini membuatnya berguna untuk penanganan kesalahan, validasi, dan penyediaan nilai default. Contoh:
```
username = "Emil"

if len(username) > 0:
  print(f"Welcome, {username}!")
else:
  print("Error: Username cannot be empty")
```

4. Shorthand If
5. Logical Operators
6. Nested If
7. Pass Statement
8. Code Challenge

### Materi 2: Match
1. Match
2. Code Challenge

### Materi 3: While Loops
1. While Loops
2. Code Challenge

### Materi 4: For Loops
1. For Loops
2. Code Challenge
