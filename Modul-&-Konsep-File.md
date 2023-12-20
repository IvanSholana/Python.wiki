# Definisi Modul
**Modul** merupakan file pada python berisi variabel, fungsi, atau kelas. Modul tersebut digunakan untuk mengorganisir program menjadi unit lebih kecil dengan memisahkan logika program ke dalam file terpisah sehingga mudah dilakukan pengolahan. Dengan memisahkan logika tersebut ke dalam file terpisah maka akan meningkatkan keterbacaan dan modularitas kode. 
## Penggunaan Modul
Untuk menggunakan modul dalam python yang perlu dilakukan adalah melakukan `import` modul ke dalam file yang dituju seperti contoh berikut:
```python
import nama_modul
```

Selain dengan cara di atas kita juga dapat melakukan import terhadap fungsi spesifik yang ingin kita gunakan dengan keyword `form`. Perhatikan kode berikut:
```python
form nama_modul import nama_fungsi_atau_nilai
```
Selain itu, kita dapat menampilkan sekumpulan isi dari modul yang diiimport dengan keyword `dir`. 
```python
dir(nama_modul)
```
Terdapat banyak  jenis modul bawaan yang telah disediakan atau disebut dengan **(built-in modules)** . Adapun contoh dari modul modul tersebut antar lain:
### 1. MATH
Modul `math` adalah salah satu modul bawaan (built-in module) dalam Python yang menyediakan sejumlah fungsi matematika dasar. Modul ini membantu dalam melakukan operasi-operasi matematika yang melibatkan fungsi-fungsi seperti akar kuadrat, eksponensial, logaritma, trigonometri, dan sebagainya.
```python
import math

math.ceil(3.9)
math.floor(3.4)
math.pow(2, 4)
math.sqrt(25)
math.factorial(4)
math.fabs(-4)
```
## 2. RANDOM
Modul `random` adalah modul bawaan dalam Python yang menyediakan fungsi-fungsi untuk menghasilkan angka acak. Modul ini berguna dalam situasi-situasi di mana Anda memerlukan elemen acak, seperti pengacakan data, pengujian, atau simulasi.
```python
import random

# Menghasilkan bilangan acak antara 0.0 (inklusif) dan 1.0 (eksklusif).
result = random.random()

# Menghasilkan bilangan bulat acak di antara 1 dan 10 (inklusif).
result = random.randint(1, 10)

# Mengambil elemen acak dari list my_list.
my_list = [1, 2, 3, 4, 5] 
result = random.choice(my_list)

# Mengacak urutan elemen dalam list my_list.
my_list = [1, 2, 3, 4, 5] 
random.shuffle(my_list)

# Mengambil tiga elemen acak dari populasi my_population tanpa penggantian.
my_population = [1, 2, 3, 4, 5] 
result = random.sample(my_population, 3)

# Mengambil karakter acak dari string "Data Science".
string = "Data Science"
print(random.choice(string))
```
## 3. Modul Platform
Modul `platform` adalah modul bawaan dalam Python yang menyediakan fungsi-fungsi untuk mengakses informasi tentang platform tempat interpreter Python sedang berjalan. Informasi ini mencakup detail tentang sistem operasi, versi sistem operasi, arsitektur prosesor, dan sebagainya. Modul ini berguna untuk menyesuaikan atau mengelompokkan logika kode berdasarkan platform atau sistem operasi yang sedang digunakan.
```python
import platform

# Mendapatkan informasi tentang arsitektur prosesor dan mode bit
print('Platform architecture:', platform.architecture())

# Mendapatkan informasi tentang tipe mesin atau arsitektur prosesor
print('Machine type:', platform.machine())

# Mendapatkan nama jaringan sistem (hostname)
print('System`s network name:', platform.node())

# Mendapatkan informasi platform lengkap (sistem operasi, versi, dan arsitektur)
print('Platform information:', platform.platform())

# Mendapatkan nama sistem operasi
print('Operating system:', platform.system())

# Mendapatkan nomor build dan tanggal build Python
print('Python build no. and date:', platform.python_build())

# Mendapatkan compiler yang digunakan untuk mengkompilasi Python
print('Python compiler:', platform.python_compiler())

# Mendapatkan versi Python
print('Python version:', platform.python_version())
```
## Membuat Modul Sendiri
Selain menggunakan modul yang telah dibuat oleh orang lain, kita juga dapat membuat modul sendiri sesuai dengan kebutuhan. Adapun untuk melakukan hal tersebut dapat dilakukan dengan cara berikut:
1. Buat dua file dengan nama `main.py` dan `kalkulator.py`. Pada file kalkulator tuliskan fungsi aritmatika berikut: 
	```python
	def add(x, y):
	    return x + y

	def subtract(x, y):
	    return x - y

	def multiply(x, y):
	    return x * y

	def divide(x, y):
	    if y != 0:
	        return x / y
	    else:
	        return "Error: Division by zero"
	```
2. Pada file `main.py` tuliskan kode berikut:
	```python
	# Mengimpor fungsi-fungsi aritmatika
	from kalkulator import add, subtract, multiply, divide, modulo
	
	# Menggunakan fungsi-fungsi aritmatika
	result_add = add(5, 3)
	result_subtract = subtract(8, 4)
	result_multiply = multiply(3, 7)
	result_divide = divide(10, 2)
	result_modulo = modulo(15, 4)
	
	# Menampilkan hasil
	print("Addition Result:", result_add)
	print("Subtraction Result:", result_subtract)
	print("Multiplication Result:", result_multiply)
	print("Division Result:", result_divide)
	print("Modulo Result:", result_modulo)
	```
## Package
Python package adalah kumpulan modul yang disusun dalam struktur direktori yang terorganisasi. Dengan kata lain, package adalah cara untuk menyusun kode Python secara hierarkis, membantu membuat kode lebih rapi dan mudah dikelola. Modul dalam konteks ini adalah file Python yang berisi kode, seperti definisi fungsi, kelas, dan variabel, yang dapat digunakan dalam program lain.

Dalam struktur package, terdapat file khusus bernama `__init__.py` di setiap direktori. File ini menandakan bahwa direktori tersebut adalah bagian dari package. Meskipun file tersebut bisa kosong, namun seringkali berisi kode inisialisasi atau konfigurasi untuk package tersebut.

```
arithmetic_package/
├── __init__.py
├── addition.py
├── subtraction.py
├── multiplication.py
└── division.py
```

Bagi seorang data analyst, penggunaan Python package sangat membantu dalam pekerjaan sehari-hari. Misalnya, saat ingin melakukan analisis statistik atau visualisasi data, bisa memanfaatkan package yang sudah ada, seperti **Pandas, NumPy, atau Matplotlib**. Dengan menggunakan package ini, seorang data analyst tidak perlu menulis ulang kode dari awal, sehingga pekerjaan dapat diselesaikan lebih cepat.
## Cara Menginstall Package
Untuk mengunduh package yang sudah dibuat oleh komunitas Python, kita dapat menggunakan package installer seperti **pip**. Dengan perintah yang sederhana pada command line, kita dapat menginstal dan menggunakan package-package tersebut dalam proyek kita. Ini memperluas fungsionalitas Python dan memungkinkan pengguna untuk dengan mudah mengatasi berbagai tugas dan tantangan yang ada dalam pengembangan perangkat lunak dan analisis data. Adapun untuk menginstall package dapat dilakukan dengan cara berikut:
```
pip install numpy
pip install pandas
pip install matplotlib
```
Setelah menginstall package tersebut maka anda dapat menggunakan modul - modul pada package tersebut dengan melakukan import seperti biasanya:
```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
```