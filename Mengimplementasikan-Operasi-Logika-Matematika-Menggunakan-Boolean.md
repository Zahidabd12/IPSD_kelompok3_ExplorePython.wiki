##### Input:
``` python
#Buat array dri 0 - 1 sebanyak 11 kali

import numpy as np
A = np.linspace(0, 1, 11)
A
```
##### Output
``` txt
array([0. , 0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7, 0.8, 0.9, 1. ])
```
#### Cara Kerja Boolean dalam Operasi Aritmatika
Boolean mask adalah cara memilih elemen dalam array menggunakan kondisi logika (True/False). - Jika kondisi bernilai True, elemen tersebut akan ditampilkan/digunakan. - Jika kondisi bernilai False, elemen tersebut diabaikan. Contoh: A > 0.5 akan menghasilkan array boolean yang menunjukkan posisi mana saja di A yang lebih dari 0.5.
``` python
A > 0.5
```
##### Output
``` txt
array([False, False, False, False, False, False,  True,  True,  True,
        True,  True])
```
#### Tampilan Implementasi Operasi Aritmatikanya
``` txt
array([0.6, 0.7, 0.8, 0.9, 1. ])
```
#### Contoh Implementasi Boolean Mask
* Kita bisa mengganti elemen tertentu berdasarkan kondisi atau indeks tertentu.
* Misalnya: mengganti elemen pada indeks tertentu menjadi -1, atau mengganti semua elemen yang lebih besar dari 5 dengan -1.
##### Input
``` python
A = np.arange(10)       #Buat array 0-9
indices = [2, 4, 6]     #Buat indeks
A[indices] = -1         #Ganti indeks 2,4,6 yg ada di A jadi -1
A
```
##### Output
``` txt
array([ 0,  1, -1,  3, -1,  5, -1,  7,  8,  9])
```
##### Input
``` python
A = np.arange(10)   #Buat array 0-9
A[A > 5] = -1       #Ganti indeks A yg lebih dari 5
A
```
##### Output
``` txt
array([ 0,  1,  2,  3,  4,  5, -1, -1, -1, -1])
```
##### Input
``` python
a = np.array([10, 20, 30, 40, 50])

# cari nilai yang >20 dan <50
b = np.logical_and(a > 20, a < 50)
print(b)         
print(a[b])

```
##### Output
``` text
[False False  True  True False]
[30 40]
```
