NumPy menyediakan fungsi-fungsi untuk melakukan operasi himpunan pada array 1D yang bertindak sebagai koleksi nilai unik. Anda dapat menganggap array NumPy sebagai representasi dari himpunan (set). 
Fungsi-fungsi utama yang relevan:
* `np.unique()`: Mencari elemen unik dalam suatu array. 
* `np.union1d()`: Mencari gabungan (union) dari dua array. 
* `np.intersect1d()`: Mencari irisan (intersection) dari dua array. 
* `np.setdiff1d()`: Mencari selisih (set difference) dari dua array. 
* `np.in1d()`: Menguji keberadaan elemen-elemen suatu array di array lain, menghasilkan array Boolean. 
### Kode Pyhton:
``` python
import numpy as np
array_A = np.array([10, 20, 30, 40])
array_B = np.array([30, 40, 50, 60])
# Irisan: elemen yang sama-sama ada di A dan B
irisan = np.intersect1d(array_A, array_B)

# Gabungan: semua elemen unik
gabungan = np.union1d(array_A, array_B)

# Selisih: elemen di A yang TIDAK ada di B
selisih = np.setdiff1d(array_A, array_B)

print(f"Irisan: {irisan}") # Output: [30 40]
print(f"Gabungan: {gabungan}") # Output: [10 20 30 40 50 60]
print(f"Selisih (A - B): {selisih}") # Output: [10 20]
```
