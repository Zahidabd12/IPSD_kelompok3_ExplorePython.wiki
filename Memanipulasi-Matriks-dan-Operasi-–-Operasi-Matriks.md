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
```text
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
```text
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
```text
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
```text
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
```text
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
``` text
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
``` text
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
```text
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
``` text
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
```text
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
``` text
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
``` text
np.einsum('ij,jk->ik', A,B) =
 [[19 22]
 [43 50]]
np.einsum('i,i->', x,y) = 32
```