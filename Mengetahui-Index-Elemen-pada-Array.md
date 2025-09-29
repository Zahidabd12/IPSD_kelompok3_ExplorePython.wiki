## Index adalah cara untuk menunjuk posisi tertentu dari sebuah elemen di dalam array.
Sama seperti nomor urut pada daftar, index digunakan agar kita bisa mengetahui elemen mana yang ingin diakses.
Dalam Python (dan juga NumPy), penomoran elemen selalu dimulai dari nol (0), bukan dari satu (1). Artinya, elemen pertama memiliki index 0, elemen kedua memiliki index 1, dan seterusnya.
- **Array 1 Dimensi**  
  Pada array satu dimensi, index ditulis dengan satu angka saja.  
  Misalnya: `arr[2]` berarti mengambil elemen ketiga, karena perhitungan dimulai dari 0.  

- **Array 2 Dimensi**  
  Pada array dua dimensi (mirip tabel atau matriks), index ditulis dengan dua angka:  
  - Angka pertama menunjukkan baris.  
  - Angka kedua menunjukkan kolom.  
    Misalnya: `arr[1, 2]` artinya mengambil elemen di baris ke-2 dan kolom ke-3.  

- **Array 3 Dimensi**  
  Pada array tiga dimensi, index ditulis dengan tiga angka:  
  - Angka pertama menunjukkan lapisan (depth).  
  - Angka kedua menunjukkan baris.  
  - Angka ketiga menunjukkan kolom.  
    Misalnya: `arr[0, 1, 2]` artinya elemen di lapisan pertama, baris kedua, kolom ketiga.  

#### a)	Indexing pada Array 1 Dimensi
##### Input :
``` python
import numpy as np
arr1 = np.array([10, 20, 30, 40, 50])

print("Array 1D:", arr1)

print("Elemen pertama   :", arr1[0])   # 10
print("Elemen kedua     :", arr1[1])   # 20
print("Elemen terakhir  :", arr1[-1])  # 50
```
#### Output
``` text
Array 1D: [10 20 30 40 50]
Elemen pertama   : 10
Elemen kedua     : 20
Elemen terakhir  : 50
```
#### b)	Indexing pada Array 2 Dimensi
##### Input :
``` python
arr2 = np.array([[1, 2, 3],
                 [4, 5, 6],
                 [7, 8, 9]])

print("\nArray 2D:\n", arr2)


print("Elemen baris 0 kolom 0:", arr2[0, 0])  # 1
print("Elemen baris 1 kolom 2:", arr2[1, 2])  # 6
print("Elemen baris terakhir kolom terakhir:", arr2[-1, -1])  # 9
```
##### Output
``` text
Array 2D:
 [[1 2 3]
 [4 5 6]
 [7 8 9]]
Elemen baris 0 kolom 0: 1
Elemen baris 1 kolom 2: 6
Elemen baris terakhir kolom terakhir: 9
```
#### c)	Indexing pada Array 3 Dimensi
##### Input :
``` python
arr3 = np.array([[[1, 2, 3],
                  [4, 5, 6]],
                 
                 [[7, 8, 9],
                  [10, 11, 12]]])

print("\nArray 3D:\n", arr3)

print("Elemen [0, 0, 0]:", arr3[0, 0, 0])  # 1
print("Elemen [0, 1, 2]:", arr3[0, 1, 2])  # 6
print("Elemen [1, 1, 1]:", arr3[1, 1, 1])  # 11
```
##### Ouput
``` text
Array 3D:
 [[[ 1  2  3]
  [ 4  5  6]]

 [[ 7  8  9]
  [10 11 12]]]
Elemen [0, 0, 0]: 1
Elemen [0, 1, 2]: 6
Elemen [1, 1, 1]: 11
```