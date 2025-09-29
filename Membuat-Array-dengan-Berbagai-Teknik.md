1. Array yang dibuat dari daftar atau objek mirip array lainnya:
np.`array` => membuat array dari list,tuple, ataupun objek lainnya, berikut contohnya:

**Input :**
``` python
import numpy as np
a = np.array([1, 2, 3, 4])      # array 1D
b = np.array([[1, 2], [3, 4]])  # array 2D
print(data.ndim,a.ndim,b.ndim)
print(data.shape,a.shape,b.shape)
```
**Output :**
``` text
2 1 2
(3, 2) (4,) (2, 2)
```
2. Array yang di isi dengan nilai konstan :
* np.`zeros` => pembuatan array dengan isi yang bernilai nol semua biasa digunakan pada inisialisasi matriks, berikut contohnya :

**Input :**
``` python
z = np.zeros((2, 3))
print(z)
```
**Output:**
``` text
[[0. 0. 0.]
 [0. 0. 0.]]
```
* 'np.ones' =>  pembuatan array dengan  isi yang bernilai 1 semua, berikut contohnya :

**Input :**
``` python
o = np.ones((3, 2), dtype=int)
print(o)
```
**Output :**
``` text
[[1 1]
 [1 1]
 [1 1]]
```
* `np.empety` + `.fill` => membuat array kosong dengan ukuran tertentu, tetapi isinya belum diinisialisasi (acak), kemudian array diisi dengan seluruh elemen dengan nilai tertentu, berikut ini contohnya :

**Input :**
``` python
import numpy as np
x = np.empty(5)
x.fill(3.0)
print(x)
```
Output:
``` text
[3. 3. 3. 3. 3.]
```
* np.full => membuat array dengan semua elemen yang memiliki nilai konstan tertentu, berikut ini contohnya:

**Input :**
``` python
d = np.full((2, 4), 7)
print(d)
```
**Output :**
``` text
[[7 7 7 7]
 [7 7 7 7]]
[[7 7 7 7]
 [7 7 7 7]]
``` 
3. Array yang diisi dengan urutan incremental :
* `np.arange` => membuat array dengan nilai yang berurutan tetapi memiliki hasil dengan format np.arange(start, stop, step), berikut ini contohnya ;

**Input :**
``` python
r = np.arange(0, 10, 2)
print(r)
```
**Output :**
``` text
[0 2 4 6 8]
```
* np.linscape => membuat array dengan jumlah elemen tertentu yang tersebar secara merata antara start hingga and, berikut ini contohnya ;

**Input ;**
``` python
l = np.linspace(0, 1, 5)
print(l)
```
**Output :**
``` text
[0.   0.25 0.5  0.75 1.  ]
```
4. Array yang diisi dengan urutan logaritma :
`np.logspace` => membuat array dengan nilai yang tersebar secara logaritma antara n*start dan n*stop, berikut ini contohnya :
**Input :**
``` python
log = np.logspace(0, 2, 5)
print(log)
```
**Output:**
``` text
[  1.           3.16227766  10.          31.6227766  100.        ]
```
5. Array meshgrid :
`np.meshgrid` => membuat grid koordinat dari dua vector yang biasa di gunakan untuk plotting dari fungsi 2 variable, berikut contohnya :
**Input ;**
``` python
x = np.array([-1, 0, 1])
y = np.array([-2, 0, 2])
X, Y = np.meshgrid(x, y)
print("X:\n", X)
print("Y:\n", Y)

Z = (X + Y)**2
print("Z:\n", Z)
```
**Output :**
``` text
X:
 [[-1  0  1]
 [-1  0  1]
 [-1  0  1]]
Y:
 [[-2 -2 -2]
 [ 0  0  0]
 [ 2  2  2]]
Z:
 [[9 4 1]
 [1 0 1]
 [1 4 9]]
```
6. Tipe array lainnya :
* `np.fromfunction` => membuat array dengan mengisi nilai berdasarkan fungsi yang telah diberikan dengan fungsi yang memanggil indeks koordinat array, berikut contohnya :
**Input :**
``` python
f = np.fromfunction(lambda i, j: i + j, (3, 3), dtype=int)
print(f)
```
**Output :**
``` text
[[0 1 2]
 [1 2 3]
 [2 3 4]]
```
* `np.fromfile` => membuat array dengan data langsung dari file biner ataupun teks yang dapat menyediakan beberapa fungsi seperti menyimpan ke disk.
* `np.genfromtxt`, `np.loadtxt` => membuat array dari data berkas teks juga mendukung dengan data yang memiliki nilai hilang.
* `np.random.rand` => menghasilkan array dengan angka acak yang terdistribusi seragam antara 0 dan 1.

