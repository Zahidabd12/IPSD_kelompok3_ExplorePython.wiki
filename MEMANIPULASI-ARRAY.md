Memanipulasi array mencakup mengubah bentuk (reshape), mengubah ukuran (resize), dan menggabungkan (stack) array yang sudah ada. Ini penting untuk memastikan array memiliki dimensi yang benar untuk operasi tertentu. 
Fungsi-fungsi utama yang relevan:
* `np.reshape()`: Mengubah bentuk array tanpa mengubah data aslinya (mengembalikan view atau copy). 
* `np.ravel()`: Mengubah array menjadi 1D (flatten), mengembalikan view jika memungkinkan. 
* `np.expand_dims()` atau `np.newaxis`: Menambahkan sumbu baru. 
* `np.vstack()`: Menggabungkan array secara vertikal (sepanjang baris). 
* `np.hstack()`: Menggabungkan array secara horizontal (sepanjang kolom). 
### Kode Python
``` python
import numpy as np
# Membuat array 1D
data_1d = np.arange(12) 

# Membuat array 2D
data_2d = np.arange(6).reshape(2, 3)

# Mengubah array 1D (12 elemen) menjadi matriks 3x4
data_3x4 = data_1d.reshape(3, 4)

# Mengubah array 2D menjadi array 1D (Ravel)
data_flat = data_2d.ravel()

# Mengubah array 1D menjadi matriks kolom (12x1)
data_column = data_1d[:, np.newaxis] # atau np.expand_dims(data_1d, axis=1)

# Menggabungkan Array (Stacking)
a = np.array([1, 2])
b = np.array([3, 4])

# Menggabungkan secara horizontal (menjadi [1, 2, 3, 4])
h_stack = np.hstack((a, b))

# Untuk gabungan vertikal, array harus punya dimensi yang kompatibel (mis. 1xN atau Nx1)
a_col = a[:, np.newaxis]
b_col = b[:, np.newaxis]
v_stack = np.vstack((a_col.T, b_col.T)) # Menggabungkan matriks baris (1x2) menjadi 2x2

print(f"Array 1D:\n{data_1d}")
print(f"Array 3x4 hasil reshape:\n{data_3x4}")
print(f"Array 2D menjadi 1D (ravel): {data_flat}")
print(f"Array 1D menjadi matriks kolom (12x1):\n{data_column}")
print(f"Horizontal stack (a, b): {h_stack}")
print(f"Vertical stack (a_col, b_col):\n{v_stack}")
```