# Pengertian List
List merupakan salah satu jenis tipe data yang dimiliki oleh python. Berbeda dengan jenis tipe data lainnya, list memungkinkan variabel untuk dapat menampung lebih dari satu data di dalamnya. Selain dapat menampung lebih dari satu data, data-data yang dapat disimpan di dalam variabel list tersebut dapat terdiri dari berbagai jenis tipe data. 

Untuk mendeklarasikan atau membuat sebuah list dapat dilakukan dengan cara berikut : 
`````Python
NamaList = [data1,data2,data3]
``````
Dapat dilihat di dalam penulisan di atas untuk membuat sebuah list maka dapat dituliskan seperti penulisan variabel biasa tetapi yang membedakan adalah value pada `assigment operation` diawali dengan tanda `[` dan ditutup dengan tanda `]`. Kemudian, di antara tanda `[]` dapat dituliskan data-data yang ingin disimpan di dalam variabel list tersebut.

Berikut contoh kode program deklarasi List : 
`````Python
IniList = [1,"satu",1.5,"satu koma lima",2]
print(IniList)
``````
Output : 
``````
[1, 'satu', 1.5, 'satu koma lima', 2]
``````
Selain mendeklarasikan nilai list dengan cara biasa seperti di atas, ada beberapa metode lain yang dapat digunakan untuk melakukan pemberian data yang ditampung di dalam list. Contoh dari metode tersebut dapat dilihat di kode program di bawah ini : 
``````Python
# Menggunakan Constructor
IniList2 = list((1, 2, 3, 4, 5, 'a', 'b', 'c', 'd'))
print(IniList2)
# menggunakan looping
IniList = [i for i in range(0, 10)]
print(IniList)
IniList = [i for i in "apakabar kalian semua"]
print(IniList)
IniList = [i for i in range(0, 10)]
# ditambahkan if 
IniList = [i for i in range(0, 10) if i % 2 == 0]
print(IniList)
# i dimanipulasi terlebih dahulu
IniList = [i**2 for i in range(0, 10) if i % 2 == 0]
print(IniList)
``````
Output : 
``````
[1, 2, 3, 4, 5, 'a', 'b', 'c', 'd']
[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
['a', 'p', 'a', 'k', 'a', 'b', 'a', 'r', ' ', 'k', 'a', 'l', 'i', 'a', 'n', ' ', 's', 'e', 'm', 'u', 'a']
[0, 2, 4, 6, 8]
[0, 4, 16, 36, 64]
``````
# Mengakses Data List
List memiliki sifat seperti string yaitu setiap element atau data di dalam list tersebut memiliki identitas berupa index yang dimulai dari 0. Sehingga dengan menggunakan index kita dapat melakukan pengaksesan data list berdasarkan indexnya seperti contoh di bawah ini : 
``````Python
IniList = [1,"satu",1.5,"satu koma lima",2]
print(IniList[0])
print(IniList[1])
print(IniList[2])
print(IniList[3])
print(IniList[4])
print(IniList[5])
print(IniList[0:2]) # melakukan pengaksesan berdasarkan range (dari index 0 hingga 2 - 1 atau 1)
``````
Output : 
``````
1
satu
1.5
satu koma lima
2
[1, 'satu']
``````
Berdasarkan contoh di atas kita dapat melakukan pengaksesan berdarkan index dan cara menggunakan range yang telah dipelajari sebelumnya. Namun, untuk menghemat penulisan kode program kita dapat melakukan pengaksesan nilai seluruh list dengan menggunakan looping seperti contoh di bawah ini : 
``````Python
IniList = ['a', 'b', 'c', 'd', '1', '2', '3']
for i in IniList:
    print(i)
``````
Output : 
``````
a
b
c
d
1
2
3
``````
Selain dapat menampung data dengan tipe data di atas list juga dapat menampung list lain. Contoh dari penerapannya dapat dilihat pada kode program berikut : 
``````Python
IniList = [[1, 2], ['a', 'b'], [3, [4, 5]]]
print(IniList[0][0])
print(IniList[0][1])
print(IniList[1][0])
print(IniList[1][1])
print(IniList[2][0])
print(IniList[2][1][0])
print(IniList[2][1][1])
``````
Output : 
``````
1
2
a
b
3
4
5
``````
Dapat dilihat pada kode program di atas untuk melakukan pengaksesan data list di dalam list maka diperlukan index tambahan. Dalam hal ini list tersebut baisa disebut list 2,3,hingga n dimensi.

Dengan menggunakan index pula, kita dapat melakukan perubahan data atau melakukan replace terhadap data yang sudah ada dengan data yang baru.
``````Python
IniList = ['a', 'b', 'c', 'd', '1', '2', '3']
print(IniList)
IniList[1] = 2
print(IniList)
``````
Output : 
``````
['a', 'b', 'c', 'd', '1', '2', '3']
['a', 2, 'c', 'd', '1', '2', '3']
``````
Dengan begitu data pada index ke - 1 berubah dari 'b' menjadi 2.
# Function in List
List memiliki banyak fungsi atau method yang dapat digunakan untuk melakukan manipulasi terhadap data di dalam list. Berikut merupakan beberapa fungsi yang dimiliki oleh list
|Fungsi|Penulisan|Deskripsi|
|------|---------|---------|
|append|NamaList.append(nilai)|Menambahkan data nilai pada list|
|len|len(NamaList)|Mencari panjang atau banyak data yang dimiliki list|
|insert|NamaList.insert(index,nilai)|Menambahkan nilai di index yang dipilih|
|remove|NamaList.remove(nilai)|Menghapus nilai tertentu di dalam list|
|pop|NamaList.pop()|Mengapus data terakhir di list|
|extend|NamaList.extend(listLain)|Menambahkan sebuah list ke dalam list|
|clear|NamaList.clear()|Menghapus seluruh data di dalam list|
|index|NamaList.index(value)|Mereturnkan index list dari value|
|count|NamaList.count(value)|Menghitung jumlah munculnya value yang dicari di dalam list|
|sort|NamaList.sort()|Mengurutkan nilai list secara ascending|
|reverse|NamaList.reverse()|Membalik urutan dari list|

Selain fungsi di atas terdapat beberapa fungsi list lain yang mengkombinasikan antara list dan string seperti contoh di bawah ini : 
``````Python
IniList = ['a', 'b', 'c', 'd', '1', '2', '3']
IniList = "-".join(IniList) # menggabungkan list dan membuatnya menjadi string
print(IniList)
IniList = IniList.split('-') # memisahkan string dan menjadikannya list
print(IniList)
``````  
Output : 
``````
a-b-c-d-1-2-3
['a', 'b', 'c', 'd', '1', '2', '3']
``````

