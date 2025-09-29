Agregasi adalah operasi yang menghitung statistik ringkasan dari nilai-nilai dalam array, seperti jumlah total, nilai rata-rata, nilai minimum, dan nilai maksimum. NumPy menyediakan fungsi-fungsi agregasi (atau aggregate functions) yang dapat bekerja di seluruh array atau sepanjang sumbu (axis) tertentu.
Fungsi-fungsi utama yang relevan:
* `np.sum()`
* `np.mean()`
* `np.min()`, `np.max()`
* `np.std()` (standar deviasi), `np.var()` (varians)
Dalam array multidimensi (misalnya matriks 2D):
* `axis=None` (default) akan menghitung agregasi di seluruh elemen array. 
* `axis=0` akan menghitung agregasi sepanjang kolom (merangkum baris). 
* `axis=1` akan menghitung agregasi sepanjang baris (merangkum kolom).

Contoh Penggunaan Fungsi Agregasi
| Fungsi          | Deskripsi                              |
|-----------------|----------------------------------------|
| `np.sum()`      | Menjumlahkan semua elemen.             |
| `np.mean()`     | Menghitung rata-rata semua elemen.     |
| `np.max()` / `np.min()` | Menemukan nilai terbesar / terkecil |

### Kode Python
``` python
import numpy as np
# Membuat array 2D
data = np.array([[1, 2, 3],
                 [4, 5, 6]])
# Agregasi di seluruh elemen (axis=None)
total_sum = np.sum(data)      # Atau data.sum()
mean_value = np.mean(data)    # Atau data.mean()
# Agregasi sepanjang sumbu baris (axis=1: merangkum kolom)
sum_per_row = np.sum(data, axis=1) # Hasil: [1+2+3, 4+5+6] = [ 6, 15]
# Agregasi sepanjang sumbu kolom (axis=0: merangkum baris)
max_per_column = np.max(data, axis=0) # Hasil: [max(1,4), max(2,5), max(3,6)] = [4, 5, 6]
print(f"Array asal:\n{data}")
print(f"Jumlah total (axis=None): {total_sum}") # Output: 21
print(f"Rata-rata total (axis=None): {mean_value}") # Output: 3.5
print(f"Jumlah per baris (axis=1): {sum_per_row}")
print(f"Maksimum per kolom (axis=0): {max_per_column}")
```
