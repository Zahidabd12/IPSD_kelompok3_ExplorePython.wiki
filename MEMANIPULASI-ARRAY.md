Memanipulasi array mencakup mengubah bentuk (reshape), mengubah ukuran (resize), dan menggabungkan (stack) array yang sudah ada. Ini penting untuk memastikan array memiliki dimensi yang benar untuk operasi tertentu. 
Fungsi-fungsi utama yang relevan:
* `np.reshape()`: Mengubah bentuk array tanpa mengubah data aslinya (mengembalikan view atau copy). 
* `np.ravel()`: Mengubah array menjadi 1D (flatten), mengembalikan view jika memungkinkan. 
* `np.expand_dims()` atau `np.newaxis`: Menambahkan sumbu baru. 
* `np.vstack()`: Menggabungkan array secara vertikal (sepanjang baris). 
* `np.hstack()`: Menggabungkan array secara horizontal (sepanjang kolom). 
