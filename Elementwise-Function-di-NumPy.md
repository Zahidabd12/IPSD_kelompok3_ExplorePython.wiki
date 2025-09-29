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
