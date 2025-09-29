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
