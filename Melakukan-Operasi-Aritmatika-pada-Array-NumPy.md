Operasi aritmatika di NumPy dilakukan secara element-wise, artinya setiap elemen di array pertama dipasangkan dengan elemen pada posisi yang sama di array kedua. Contoh operasi yang umum: - Penjumlahan + - Pengurangan - - Perkalian * - Pembagian /
### Pertambahan
Input
``` python
x = np.array([[1, 2], [3, 4]])      #Pertambahan
y = np.array([[5, 6], [7, 8]])
x + y
```
Output
``` text
array([[ 6,  8],
       [10, 12]])
```
### Pengurangan
Input
``` python
y - x   #pengurangan
```
Output
``` text
array([[4, 4],
       [4, 4]])
```
### Perkalian
Input
``` python
x * y   #perkalian
```
Output
``` text
array([[ 5, 12],
       [21, 32]])
```
### Pembagian
Input
``` python
y/x     #pembagian
```
Output
``` text
array([[5.        , 3.        ],
       [2.33333333, 2.        ]])
```
###  Perkalian
Input
``` python
x*2     #perkalian
```
Output
``` text
array([[2, 4],
       [6, 8]])
```
### Perpangkatan
Input
``` python
2**x        #perpangkatan
```
Output
``` text
array([[ 2,  4],
       [ 8, 16]])
```
### Pembagian
Input
``` python
y/2     #pembagian
```
Output
``` text
array([[2.5, 3. ],
       [3.5, 4. ]])
```
### Tipe Data
Input
``` python
(y/2).dtype     #tipe data
```
Output
``` text
dtype('float64')
```
### Perkalian Array 2x2 dengan 4x4
Input
``` python
#Operasi Aritmatika tdk dapat dilakukan karena melakukan perkalian array 2x2 dgn 4x

x = np.array([1, 2, 3, 4]).reshape(2, 2)
z = np.array([1, 2, 3, 4])
x / z
```
Output
``` text
Error:
[1;31m---------------------------------------------------------------------------[0m
[1;31mValueError[0m                                Traceback (most recent call last)
Cell [1;32mIn[36], line 5[0m
[0;32m      3[0m x [38;5;241m=[39m np[38;5;241m.[39marray([[38;5;241m1[39m, [38;5;241m2[39m, [38;5;241m3[39m, [38;5;241m4[39m])[38;5;241m.[39mreshape([38;5;241m2[39m, [38;5;241m2[39m)
[0;32m      4[0m z [38;5;241m=[39m np[38;5;241m.[39marray([[38;5;241m1[39m, [38;5;241m2[39m, [38;5;241m3[39m, [38;5;241m4[39m])
[1;32m----> 5[0m [43mx[49m[43m [49m[38;5;241;43m/[39;49m[43m [49m[43mz[49m

[1;31mValueError[0m: operands could not be broadcast together with shapes (2,2) (4,) 
```
### Perkalian Array 2x2 dengan 2x2
Input
``` python
#Operasi Aritmatika dapat dilakukan karena melakukan perkalian array 2x2 dgn 2x2

x = np.array([1, 2, 3, 4]).reshape(2, 2)
z = np.array([1, 2, 3, 4]).reshape(2, 2)
x / z

```
Output
``` text
array([[1., 1.],
       [1., 1.]])
```
### Array z tipe 1x2
Input
``` python
#Memakai array Z tipe 1x2

z = np.array([[2, 4]])
z.shape
```
Output
``` text
(1, 2)
```
### Perkalian array 1x2 dengan 2x2
Input
``` python
x/z
```
Output
``` text
array([[0.5, 0.5],
       [1.5, 1. ]])
```
### Fungsi Concatenate
Input
``` python
#Sepertinya fungsi concatenate disini yakni utk meng-append array Z

zz = np.concatenate([z, z], axis=0)
zz
```
Output
``` text
array([[2, 4],
       [2, 4]])
```
### Pembagian array 1x2 dengan 2x2
Input
``` python
x/zz
```
Output
``` text
array([[0.5, 0.5],
       [1.5, 1. ]])
```
### Mengubah Array Z dengan tipe 2x1
Input
``` python
#Memakai array Z tipe 2x1

z = np.array([[2],[4]])
z.shape
```
Output
``` text
(2, 1)
```
### Perkalian array 2x1 dengan 1x2
Input
``` python
x/z
```
##### Output
``` text
array([[0.5 , 1.  ],
       [0.75, 1.  ]])
```
Input
``` python
zz = np.concatenate([z, z], axis=1)
zz
```
Output
``` text
array([[2, 2],
       [4, 4]])
```

##### x = x + y itu setara dengan x += y
##### Macam-macam Operasi Aritmatika
##### ________________________________
##### +, +=     Addition
##### -, -=     Subtraction
##### *, *=     Multiplication
##### /, /=     Division
##### //, //=   Integer division
##### **, **=   Exponentiation
