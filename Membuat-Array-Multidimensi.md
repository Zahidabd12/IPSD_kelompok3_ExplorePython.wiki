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
``` text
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
``` text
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
``` text
Array 3 Dimensi:
[[[ 1  2  3]
  [ 4  5  6]
  [ 7  8  9]]

 [[10 11 12]
  [13 14 15]
  [16 17 18]]]
Bentuk array 3D: (2, 3, 3)
```