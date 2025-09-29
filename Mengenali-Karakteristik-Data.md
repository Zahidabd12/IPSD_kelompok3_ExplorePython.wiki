NumPy adalah struktur data untuk mempresentasikan array multimedimensi dengan data homogen, yang mengacu pada semua elemen dalam array dengan tipe data yang sama. Struktur utama untuk array multidimensi di Numpy Adalah kelas ndarray, berikut atribut dasar dari kelas ndarray :
* `Shape` => jumlah elemen (misalnya panjang) untuk setiap dimensi (sumbu) array.
* `Size`    => total jumlah elemen dalam array.
* `Ndim`   => jumlah dimensi (sumbu) array.
* `nbytes`  => jumlah byte yang digunakan untuk menyimpan array.
* `dtype`    => tipe data dari elemen dalam array.
Contoh  input output dari atribut tersebut:
**Input**
``` python
import numpy as np
data = np.array([[1, 2],[3,4],[5, 6]])
print(data.shape)   
print(data.size)  
print(data.ndim)   
print(data.nbytes)  
print(data.dtype)
```
**Output**
``` text
(3, 2)
6
2
48
int64
```
## Tipe Data
NumPy mendukung banyak tipe data numerik yang lebih efisien seperti :
1. Integer (int) => [int8,int16,int32] menyimpan bilangan bulat bertanda yang semakin besar rentangnya juga semakin banyak memori per elemen, berikut contohnya :

**Input :**
``` python
a = np.array([1,2,3], dtype=np.int32)
print(a.dtype, a.itemsize) 
```
**Output :**
``` text
int32 4
```
2. Unsigned integer (uint) => bilangan bulat tanpa tanda dan tidak bisa menyimpan bilangan negatif, berikut ini contohnya :

**Input :**
``` python
a = np.array([0, 100, 200, 255], dtype=np.uint8)
print("Array a:", a)
print("dtype :", a.dtype)
print("itemsize (byte per elemen):", a.itemsize)
print("nbytes (total byte):", a.nbytes)
```
**Output :**
``` text
Array a: [  0 100 200 255]
dtype : uint8
itemsize (byte per elemen): 1
nbytes (total byte): 4
```
3. Boolean (bool) => mempunyai dua nilai yaitu true dan false yang biasa digunakan untuk operasi logika, berikut contohnya :

**Input :**
``` python
import numpy as np
a = np.array([True, False, True, True], dtype=bool)
print("Array a:", a)
print("dtype:", a.dtype)
b = np.array([False, True, True, False], dtype=bool)
print("AND :", a & b)  
print("OR  :", a | b)  
```
**Output :**
``` text
Array a: [ True False  True  True]
dtype: bool
AND : [False False  True False]
OR  : [ True  True  True  True]
```
4. Floating point (float) => menyimpan bilangan pecahan yang bisa berupa decimal ataupun real, berikut contohnya :

**Input :**
``` python
a = np.array([1.5, 2.75, 3.14159], dtype=np.float32)
print("Array a:", a)
print("dtype:", a.dtype)
print("Ukuran tiap elemen (byte):", a.itemsize)
```
**Output :**
``` text
Array a: [1.5     2.75    3.14159]
dtype: float32
Ukuran tiap elemen (byte): 4
```
5. Kompleks (complex) => menyimpan bilangan yang memiliki dua komponen, berikut contohnya :

**Input :**
``` python
z = np.array([2 + 3j, 4 - 5j, -1 + 2j], dtype=np.complex128)
print("Array z:", z)
print("dtype   :", z.dtype)
```
**Output :**
``` text
Array z: [ 2.+3.j  4.-5.j -1.+2.j]
dtype   : complex128
```
