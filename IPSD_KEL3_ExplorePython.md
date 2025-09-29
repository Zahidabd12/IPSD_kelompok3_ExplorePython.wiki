# Memanipulasi Matriks dan Operasi – Operasi Matriks
## Manipulasi matriks artinya melakukan perubahan bentuk/struktur matriks tanpa mengubah konsep matematisnya. Dalam NumPy yaitu mengubah bentuk, posisi, atau struktur data.

#### a) Transpose = Menukar baris jadi kolom, kolom jadi baris.
##### Input : 
```python
import numpy as np
A = np.array([[1, 2, 3],
              [4, 5, 6]])

print("Matriks A:\n", A)
print("\nTranspose A:\n", A.T)
```
##### Output
```txt
Matriks A:
[[1 2 3]
 [4 5 6]]

Transpose A:
[[1 4]
 [2 5]
 [3 6]]
```
#### b)	Reshape = Mengubah ukuran/dimensi matriks tanpa mengubah isinya.
##### Input :
```python
A = np.array([[1, 2, 3],
              [4, 5, 6]])

print("Reshape A (3x2):\n", A.reshape(3, 2))
```
##### Output :
```txt
[[1 2]
 [3 4]
 [5 6]]
```
#### c)	Slicing / Indexing = Mengambil elemen tertentu dari matriks
##### Input :
```python
A = np.array([[1, 2, 3],
              [4, 5, 6],
              [7, 8, 9]])

print("Baris ke-2:", A[1])
print("Elemen baris ke-2 kolom ke-3:", A[1, 2])
print("Submatriks (baris 1-2, kolom 0-1):\n", A[0:2, 0:2])
```
##### Output
```txt
Baris ke-2: [4 5 6]
Elemen baris ke-2 kolom ke-3: 6
Submatriks:
[[1 2]
 [4 5]]
```
#### d)	Concatenate = Menggabungkan matriks secara vertikal atau horizontal
##### Input :
``` python
A = np.array([[1, 2],
              [3, 4]])
B = np.array([[5, 6]])

print("Gabung Vertikal:\n", np.vstack((A, B)))
print("Gabung Horizontal:\n", np.hstack((A, [[7], [8]])))
```
##### Output
```txt
Gabung Vertikal:
[[1 2]
 [3 4]
 [5 6]]
Gabung Horizontal:
[[1 2 7]
 [3 4 8]]
```
#### e)	Flatten = Mengubah matriks 2D jadi array 1D
Input :
``` python
A = np.array([[1, 2],
              [3, 4]])
print("Flatten A:", A.flatten())
```
##### Output
```txt
[1 2 3 4]
```
## Operasi Matriks artinya melakukan perhitungan matematika pada array 2D tersebut, sesuai aturan aljabar linear.
#### f)	[np.dot()] = Perkalian matriks (dot product) antara dua array.
##### Input :
``` python
import numpy as np

A = np.array([[1, 2],
              [3, 4]])
B = np.array([[5, 6],
              [7, 8]])

C = np.dot(A, B)
print("np.dot(A,B) =\n", C)
```
##### Output
``` txt
np.dot(A,B) =
 [[19 22]
 [43 50]]
```
#### g)	[np.inner()] = Perkalian skalar (inner product) antara dua vektor.
##### Input :
``` python
x = np.array([1, 2, 3])
y = np.array([4, 5, 6])

result = np.inner(x, y)
print("np.inner(x,y) =", result)
```
##### Output
``` txt
np.inner(x,y) = 32
```
#### h)	[np.cross()] = Perkalian silang (cross product) antara dua vektor 3 dimensi.
##### Input :
``` python
u = np.array([1, 2, 3])
v = np.array([4, 5, 6])

result = np.cross(u, v)
print("np.cross(u,v) =", result)
```
##### Output
```txt
np.cross(u,v) = [-3  6 -3]
```
#### i)	[np.tensordot()] = Dot product dengan kontrol sumbu yang ingin dijumlahkan.
##### Input :
``` python
A = np.array([[1, 2],
              [3, 4]])
B = np.array([[5, 6],
              [7, 8]])

result = np.tensordot(A, B, axes=1)
print("np.tensordot(A,B,axes=1) =\n", result)
```
##### Output
``` txt
np.tensordot(A,B,axes=1) =
 [[19 22]
 [43 50]]
```
#### j)	[np.outer()] = Outer product (hasil kali tensor dari dua vektor).
##### Input :
``` python
x = np.array([1, 2, 3])
y = np.array([4, 5, 6])

result = np.outer(x, y)
print("np.outer(x,y) =\n", result)
```
##### Output
```txt
np.outer(x,y) =
 [[ 4  5  6]
 [ 8 10 12]
 [12 15 18]]
```
#### k)	[np.kron()] = Kronecker product (perkalian tensor matriks).
##### Input :
``` python
A = np.array([[1, 2],
              [3, 4]])
B = np.array([[0, 5],
              [6, 7]])

result = np.kron(A, B)
print("np.kron(A,B) =\n", result)
```
##### Output
``` txt
np.kron(A,B) =
 [[ 0  5  0 10]
 [ 6  7 12 14]
 [ 0 15  0 20]
 [18 21 24 28]]
```
#### l)	[np.einsum()] = Menggunakan Einstein Summation Notation untuk operasi array multidimensi.
##### Input :
``` python
A = np.array([[1, 2],
              [3, 4]])
B = np.array([[5, 6],
              [7, 8]])

# Perkalian matriks dengan einsum
result = np.einsum('ij,jk->ik', A, B)
print("np.einsum('ij,jk->ik', A,B) =\n", result)

# Dot product vektor
x = np.array([1, 2, 3])
y = np.array([4, 5, 6])
result2 = np.einsum('i,i->', x, y)
print("np.einsum('i,i->', x,y) =", result2)
```
##### Output
``` txt
np.einsum('ij,jk->ik', A,B) =
 [[19 22]
 [43 50]]
np.einsum('i,i->', x,y) = 32
```
# Membuat Array Multidimensi
## Array Multidimensi adalah struktur data yang menyimpan angka dalam bentuk lebih dari satu dimensi (bisa berupa tabel, kubus, bahkan lebih kompleks), sehingga memudahkan kita melakukan operasi matematika dan pengolahan data dengan cepat.
* Array 1 dimensi (1D) : Seperti deretan angka dalam satu baris (contohnya: daftar nilai ujian).
* Array 2 dimensi (2D) : Seperti tabel atau matriks (baris dan kolom).
* Array 3 dimensi (3D) : Seperti tumpukan beberapa tabel (bisa dibayangkan seperti "kubus data").
* Semakin tinggi dimensi, semakin kompleks bentuk penyusunan datanya.
## Contoh penerapan kehidupan sehari-hari :
* 1D : Daftar nomor telepon teman (hanya satu deretan).
* 2D : jadwal pelajaran di sekolah (baris = hari, kolom = jam pelajaran).
* 3D : kumpulan beberapa jadwal untuk kelas yang berbeda (setiap kelas punya tabel jadwal masing-masing).
#### a)	Array 1 dimensi 
##### Input :
``` python 
import numpy as np
arr1 = np.array([10, 20, 30, 40, 50])

print("Array 1 Dimensi:")
print(arr1)
print("Shape:", arr1.shape)
```
##### Output
``` txt
Array 1 Dimensi:
[10 20 30 40 50]
Shape: (5,)
```
#### b)	Array 2 dimensi (matriks 3x3)
##### Input :
``` python
array_2d = np.array([[1, 2, 3],
                     [4, 5, 6],
                     [7, 8, 9]])

print("Array 2 Dimensi:")
print(array_2d)
print("\nBentuk array 2D:", array_2d.shape)
```
##### Output
``` txt
Array 2 Dimensi:
[[1 2 3]
 [4 5 6]
 [7 8 9]]

Bentuk array 2D: (3, 3)
```
#### c)	Array 3 dimensi (matriks 2x3x3)
##### Input : 
``` python
array_3d = np.array([[[1, 2, 3],
                      [4, 5, 6],
                      [7, 8, 9]],
                     
                     [[10, 11, 12],
                      [13, 14, 15],
                      [16, 17, 18]]])

print("\nArray 3 Dimensi:")
print(array_3d)
print("Bentuk array 3D:", array_3d.shape)
```
##### Output
``` txt
Array 3 Dimensi:
[[[ 1  2  3]
  [ 4  5  6]
  [ 7  8  9]]

 [[10 11 12]
  [13 14 15]
  [16 17 18]]]
Bentuk array 3D: (2, 3, 3)
```
# Mengetahui Index Elemen pada Array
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
``` txt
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
``` txt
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
``` txt
Array 3D:
 [[[ 1  2  3]
  [ 4  5  6]]

 [[ 7  8  9]
  [10 11 12]]]
Elemen [0, 0, 0]: 1
Elemen [0, 1, 2]: 6
Elemen [1, 1, 1]: 11
```












