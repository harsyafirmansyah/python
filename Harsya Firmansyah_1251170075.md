# MATERI PYTHON

- Nama: Harsya Firmansyah
- NIM: 1251170075
- Kelas: 3B
- Sumber: https://www.w3schools.com/python/python_conditions.asp
---
## Penjelasan Materi
### Materi 1: Python If...Else
**1. Python If**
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
  
**2. Python Elif**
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

**3. Python Else**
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

**4. Shorthand If**
  Jika Anda hanya memiliki satu pernyataan untuk dieksekusi, Anda dapat meletakkannya pada baris yang sama dengan if pernyataan tersebut. Contoh:
```
a = 5
b = 2
if a > b: print("a is greater than b")
```
Sebagai Catatan: Anda masih memerlukan tanda titik dua (:) setelah kondisi tersebut. Jika Anda memiliki satu pernyataan untuk *if* dan satu untuk *else*, Anda dapat menempatkannya pada baris yang sama menggunakan ekspresi kondisional, contoh:
```
a = 2
b = 330
print("A") if a > b else print("B")
```
   Ini disebut ekspresi kondisional (kadang-kadang dikenal sebagai "operator ternary"). Anda juga dapat menggunakan garis tunggal if/ else untuk memilih nilai dan menetapkannya ke variabel, contoh:
```
a = 10
b = 20
bigger = a if a > b else b
print("Bigger is", bigger)
```
Sintaksnya mengikuti pola ini: ```variable = value_if_true if condition else value_if_false```
  Anda dapat menggabungkan ekspresi kondisional, tetapi usahakan tetap singkat agar mudah dibaca, contoh:
```
a = 330
b = 330
print("A") if a > b else print("=") if a == b else print("B")
```
  Operator ternary sangat berguna untuk penugasan sederhana dan pernyataan pengembalian.
```
x = 15
y = 20
max_value = x if x > y else y
print("Maximum value:", max_value)
```
  Pernyataan if singkat dan operator ternary harus digunakan ketika:
- Syarat dan tindakannya sederhana.
- Hal ini meningkatkan keterbacaan kode.
- Anda ingin membuat tugas singkat berdasarkan suatu kondisi.

  Sebagai catatan penting, meskipun pernyataan if yang disingkat dapat membuat kode lebih ringkas, hindari penggunaan berlebihan untuk kondisi yang kompleks. Untuk keterbacaan, gunakan pernyataan if-else biasa saat berurusan dengan banyak baris kode atau logika yang kompleks.
  
**5. Logical Operators**
Operator logika digunakan untuk menggabungkan pernyataan kondisional. Python memiliki tiga operator logika:
- *and* Mengembalikan True jika kedua pernyataan tersebut benar
- *or* Mengembalikan True jika salah satu pernyataan benar
- *not* Membalikkan hasilnya, mengembalikan False jika hasilnya benar
  
  Kata kunci and adalah operator logika, dan digunakan untuk menggabungkan pernyataan kondisional. Kedua kondisi harus benar agar seluruh ekspresi menjadi benar. Contoh:
```
a = 200
b = 33
c = 500
if a > b and c > a:
  print("Both conditions are True")
```
  Kata kunci or adalah operator logika, dan digunakan untuk menggabungkan pernyataan kondisional. Setidaknya satu kondisi harus benar agar seluruh ekspresi menjadi benar. Contoh:
```
a = 200
b = 33
c = 500
if a > b or a > c:
  print("At least one of the conditions is True")
```
  Kata kunci not adalah operator logika, dan digunakan untuk membalikkan hasil dari pernyataan kondisional. Contoh:
```
a = 33
b = 200
if not a > b:
  print("a is NOT greater than b")
```
  Anda dapat menggabungkan beberapa operator logika dalam satu ekspresi. Python mengevaluasi *not* terlebih dahulu, kemudian *and*, lalu *or*.
```
age = 25
is_student = False
has_discount_code = True

if (age < 18 or age > 65) and not is_student or has_discount_code:
  print("Discount applies!")
```

Memahami cara kerja operator logika dengan nilai yang berbeda:
1. *and* Operator Truth Table

| Kondisi 1 | Kondisi 2 | Hasil |
| :--- | :---: | :---: |
| True | True | **True** |
| True | False | **False** |
| False | True | **False** |
| False | False | **False** |

2. *or* Operator Truth Table
| Kondisi 1 | Kondisi 2 | Hasil |
| :--- | :---: | :---: |
| True | True | **True** |
| True | False | **True** |
| False | True | **True** |
| False | False | **False** |

  Saat menggabungkan beberapa operator logika, gunakan tanda kurung untuk memperjelas maksud Anda dan mengontrol urutan evaluasi. Contoh:
```
temperature = 25
is_raining = False
is_weekend = True

if (temperature > 20 and not is_raining) or is_weekend:
  print("Great day for outdoor activities!")
```

**6. Nested If**
  Anda dapat memiliki ifpernyataan di dalam pernyataan *if*. Ini disebut pernyataan *bersarang if*. Contoh:
```
x = 41

if x > 10:
  print("Above ten,")
  if x > 20:
    print("and also above 20!")
  else:
    print("but not above 20.")
```
  Dalam contoh ini, pernyataan if bagian dalam hanya akan dijalankan jika kondisi luar ( x > 10 ) benar. Setiap tingkat penestingan menciptakan tingkat pengambilan keputusan yang lebih dalam. Kode tersebut mengevaluasi kondisi dari yang terluar ke dalam. Contoh:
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
  Anda dapat membuat struktur bertingkat sedalam yang dibutuhkan, tetapi perlu diingat bahwa terlalu banyak tingkatan dapat membuat kode lebih sulit dibaca. Contoh:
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
  Terkadang, pernyataan if bersarang dapat disederhanakan menggunakan operator logika seperti dan. Pilihannya tergantung pada logika Anda. Contoh:
```
temperature = 25
is_sunny = True

if temperature > 20:
  if is_sunny:
    print("Perfect beach weather!")
```
  Bisa juga ditulis dengan *and* :
```
temperature = 25
is_sunny = True

if temperature > 20 and is_sunny:
  print("Perfect beach weather!")
```

**7. Pass Statement**
  Pernyataan *if* tidak boleh kosong, tetapi jika karena suatu alasan Anda memiliki pernyataan *if* tanpa isi, masukkan isi *pass* pernyataan tersebut untuk menghindari kesalahan. Contoh:
```
a = 33
b = 200

if b > a:
  pass
```
  Pernyataan *pass* adalah operasi null - tidak ada yang terjadi saat dieksekusi. Pernyataan ini berfungsi sebagai tempat penampung. Pernyataan "pass" berguna dalam beberapa situasi:
- Saat Anda membuat struktur kode tetapi belum mengimplementasikan logikanya.
- Ketika sebuah pernyataan diperlukan secara sintaksis tetapi tidak ada tindakan yang dibutuhkan.
- Sebagai tempat penampung untuk kode di masa mendatang selama pengembangan.
- Dalam fungsi atau kelas kosong yang rencananya akan Anda implementasikan nanti.

  Selama pengembangan, Anda mungkin ingin membuat sketsa struktur program Anda sebelum mengimplementasikan detailnya. Pernyataan `pass` memungkinkan Anda melakukan ini tanpa kesalahan sintaks. Contoh:
```
age = 20

if age < 18:
  pass # TODO: Add underage logic later
else:
  print("Access granted")
```
  Komentar diabaikan oleh Python, tetapi *pass* adalah pernyataan sebenarnya yang dieksekusi (meskipun tidak melakukan apa pun). Anda membutuhkan *pass* di tempat Python mengharapkan pernyataan, bukan hanya komentar. Contoh:
```
score = 85

if score > 90:
  # This is excellent
# This will raise an IndentationError
```
  Anda dapat menggunakan *pass* di cabang mana pun dari pernyataan *if-elif-else*. Contoh:
```
value = 50

if value < 0:
  print("Negative value")
elif value == 0:
  pass # Zero case - no action needed
else:
  print("Positive value")
```
  Meskipun di sini kita fokus pada penggunaan pernyataan if, *pass* juga umum digunakan dengan perulangan, fungsi, dan kelas. Contoh:
```
def calculate_discount(price):
  pass # TODO: Implement discount logic

# Function exists but doesn't do anything yet
```

**8. Code Challenge**

### Materi 2: Match
**1. Match**
  Pernyataan *match* digunakan untuk melakukan tindakan berbeda berdasarkan kondisi yang berbeda. Daripada menulis banyak if..else pernyataan, Anda bisa menggunakan pernyataan match. Pernyataan tersebut matchmemilih salah satu dari banyak blok kode yang akan dieksekusi.
```
match expression:
  case x:
    code block
  case y:
    code block
  case z:
    code block
  ```
  Beginilah cara kerjanya:
- Ekspresi tersebut matchdievaluasi sekali.
- Nilai ekspresi tersebut dibandingkan dengan nilai masing-masing case.
- Jika ditemukan kecocokan, blok kode yang terkait akan dieksekusi.

Contoh di bawah ini menggunakan nomor hari dalam seminggu untuk mencetak nama hari dalam seminggu:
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
  Gunakan karakter garis bawah "_" sebagai nilai kasus terakhir jika Anda ingin blok kode dieksekusi ketika tidak ada kecocokan lain:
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
  Nilai "_" akan selalu cocok, jadi penting untuk menempatkannya sebagai kasus terakhir agar berfungsi sebagai kasus default.

  Gunakan karakter pipa | sebagai operator "atau" dalam evaluasi kasus untuk memeriksa kecocokan lebih dari satu nilai dalam satu kasus:
```
day = 4
match day:
  case 1 | 2 | 3 | 4 | 5:
    print("Today is a weekday")
  case 6 | 7:
    print("I love weekends!")
```
  Anda dapat menambahkan if pernyataan dalam evaluasi kasus sebagai pengecekan kondisi tambahan:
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

**2. Code Challenge**

### Materi 3: While Loops
**1. While Loops**
Python memiliki dua perintah perulangan dasar:
- <while> loops
- <for> loops

  Dengan while loops, kita dapat mengeksekusi serangkaian pernyataan selama suatu kondisi bernilai benar. Contoh:
```
i = 1
while i < 6:
  print(i)
  i += 1
```
Catatan: ingat untuk menambah nilai i, jika tidak, perulangan akan terus berlanjut tanpa henti.
  Perulangan while membutuhkan variabel-variabel yang relevan agar siap digunakan. Dalam contoh ini, kita perlu mendefinisikan variabel pengindeksan, i , yang kita tetapkan nilainya menjadi 1.

  Dengan pernyataan break, kita dapat menghentikan perulangan meskipun kondisi while bernilai benar. Contoh:
```
i = 1
while i < 6:
  print(i)
  if i == 3:
    break
  i += 1
```
  Dengan pernyataan continue, kita dapat menghentikan iterasi saat ini, dan melanjutkan ke iterasi berikutnya. Contoh:
```
i = 0
while i < 6:
  i += 1
  if i == 3:
    continue
  print(i)
```
  Dengan pernyataan else, kita dapat menjalankan blok kode sekali saja ketika kondisi tersebut tidak lagi benar. Contoh:
```
i = 1
while i < 6:
  print(i)
  i += 1
else:
  print("i is no longer less than 6")
```
  Catatan: Blok ini else TIDAK akan dieksekusi jika perulangan dihentikan oleh sebuah break pernyataan.
  
**2. Code Challenge**

### Materi 4: For Loops
**1. For Loops**
  <for> loop digunakan untuk mengulang suatu urutan (baik berupa daftar, tuple, kamus, himpunan, atau string). Ini kurang mirip dengan kata kunci `for` dalam bahasa pemrograman lain, dan lebih berfungsi seperti metode iterator seperti yang ditemukan dalam bahasa pemrograman berorientasi objek lainnya. Dengan for loop, kita dapat mengeksekusi serangkaian pernyataan, satu kali untuk setiap item dalam daftar, tuple, set, dan lain sebagainya. Contoh:
```
fruits = ["apple", "banana", "cherry"]
for x in fruits:
  print(x)
```
for loop tidak memerlukan variabel pengindeksan yang ditetapkan sebelumnya.

  Bahkan string pun merupakan objek yang dapat diiterasi, karena berisi urutan karakter. Contoh:
```
for x in "banana":
  print(x)
```
  Dengan pernyataan `break` , kita dapat menghentikan perulangan sebelum selesai memproses semua item. Contoh:
```
fruits = ["apple", "banana", "cherry"]
for x in fruits:
  print(x)
  if x == "banana":
    break
```
  Dengan pernyataan `continue` , kita dapat menghentikan iterasi loop saat ini dan melanjutkan ke iterasi berikutnya. Contoh:
```
fruits = ["apple", "banana", "cherry"]
for x in fruits:
  if x == "banana":
    continue
  print(x)
```
  Untuk menjalankan serangkaian kode dalam jumlah yang ditentukan, kita dapat menggunakan range () fungsi tersebut. Fungsi range () mengembalikan serangkaian angka, dimulai dari 0 secara default, dan bertambah 1 (secara default), dan berakhir pada angka yang ditentukan. Contoh:
```
for x in range(6):
  print(x)
```
  Perhatikan bahwa range (6) ini bukan nilai 0 hingga 6, tetapi nilai 0 hingga 5. Fungsi ini range()secara default menggunakan nilai awal 0, namun dimungkinkan untuk menentukan nilai awal dengan menambahkan parameter: range(2, 6), yang berarti nilai dari 2 hingga 6 (tetapi tidak termasuk 6). Contoh:
```
for x in range(2, 6):
  print(x)
```

**2. Code Challenge**
