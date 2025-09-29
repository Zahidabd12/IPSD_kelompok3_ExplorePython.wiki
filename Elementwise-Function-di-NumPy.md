Elementwise function artinya fungsi yang diterapkan ke setiap elemen array secara independen.<br>
NumPy menyediakan banyak fungsi matematis yang bekerja secara elementwise, misalnya:
* `np.cos`, `np.sin`, `np.tan` –> trigonometric functions
* `np.arccos`, `np.arcsin`, `np.arctan` –> inverse trigonometric functions
* `np.cosh`, `np.sinh`, `np.tanh` –> hyperbolic trigonometric functions
* `np.arccosh`, `np.arcsinh`, `np.arctanh` –> inverse hyperbolic trigonometric functions
* `np.sqrt` –> square root
* `np.exp` –> exponential
* `np.log`, `np.log2`, `np.log10` –> logarithms of base e, 2, and 10

### Contoh Penggunaan
``` python
import numpy as np

x = np.array([1, 4, 9, 16])

print("sqrt:", np.sqrt(x))   # [1. 2. 3. 4.]
print("exp:", np.exp(x))     # [2.71828183e+00 5.45981500e+01 8.10308393e+03 8.88611052e+06]
print("log:", np.log(x))     # [0.         1.38629436 2.19722458 2.77258872]
print("sin:", np.sin(x))     # sinus tiap elemen
print("cos:", np.cos(x))     # cosinus tiap elemen
```
Input
```python
x = np.linspace(-1, 1, 11)      #Buat array dri -1 sampai 1 sebanyak 11 kali
x
```
Output
``` text
array([-1. , -0.8, -0.6, -0.4, -0.2,  0. ,  0.2,  0.4,  0.6,  0.8,  1. ])
```
Input
``` python
y = np.sin(np.pi * x)  #rumus matek random
np.round(y, decimals=4) #tampilkan hasilnya dgn 4 total decimal atau 0.9444 jika decimal 3 = 0.944
```
Output
``` text
array([-0.    , -0.5878, -0.9511, -0.9511, -0.5878,  0.    ,  0.5878,
        0.9511,  0.9511,  0.5878,  0.    ])
```
## Elementwise Arithmetic & Related Functions in NumPy
Beberapa fungsi aritmatika dan terkait dalam NumPy yang bekerja **elementwise** pada array:
* `np.add`, `np.subtract`, `np.multiply`, `np.divide` –> addition, subtraction, multiplication, and division of two arrays
* `np.power` –> raises first input argument to the power of the second (applied elementwise)
* `np.remainder` –> remainder (sisa) dari hasil pembagian
* `np.reciprocal` –> reciprocal (kebalikan/invers) dari setiap elemen
* `np.real`, `np.imag`, `np.conj` –> real part, imaginary part, and complex conjugate of array elements
* `np.sign`, `np.abs` –> sign (tanda) dan absolute value (nilai mutlak)
* `np.floor`, `np.ceil`, `np.rint` –> konversi ke bilangan bulat: floor (bawah), ceil (atas), dan rint (pembulatan ke bilangan terdekat)
* `np.round` –> membulatkan ke jumlah desimal tertentu
Input
``` python
np.add(np.sin(x) ** 2, np.cos(x) ** 2) #contoh operasi pertambahan
```
Output
``` text
array([1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1.])
```
Input
``` python
def heaviside(x):       #test fungsi def
    return 1 if x > 0 else 0
heaviside(-1)
```
Output
``` text
0
```
Input
``` python
heaviside(1.5)
```
Output
``` text
1
```
Input
``` python
x = np.linspace(-5, 5, 11)      #buat array -5 sampai 5 sebanyak 11 kali
heaviside(x)
```
Output
``` text
[31m---------------------------------------------------------------------------[39m
[31mValueError[39m                                Traceback (most recent call last)
[36mCell[39m[36m [39m[32mIn[63][39m[32m, line 2[39m
[32m      1[39m x = np.linspace(-[32m5[39m, [32m5[39m, [32m11[39m)
[32m----> [39m[32m2[39m [43mheaviside[49m[43m([49m[43mx[49m[43m)[49m

[36mCell[39m[36m [39m[32mIn[59][39m[32m, line 2[39m, in [36mheaviside[39m[34m(x)[39m
[32m      1[39m [38;5;28;01mdef[39;00m[38;5;250m [39m[34mheaviside[39m(x):
[32m----> [39m[32m2[39m     [38;5;28;01mreturn[39;00m [32m1[39m [38;5;28;01mif[39;00m [43mx[49m[43m [49m[43m>[49m[43m [49m[32;43m0[39;49m [38;5;28;01melse[39;00m [32m0[39m

[31mValueError[39m: The truth value of an array with more than one element is ambiguous. Use a.any() or a.all()
```
Input
``` python
heaviside = np.vectorize(heaviside)     #ubah jdi fungsi vector
heaviside(x)
```
Output
``` text
array([0, 0, 0, 0, 0, 0, 1, 1, 1, 1, 1])
```