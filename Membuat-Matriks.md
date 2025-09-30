Matriks atau array dua dimensi dengan menggunakan beberap fungsi sebagai berikut :
1. `np.identity(n)` => membuat matrik identitas n×n (1 untuk diagonal utama dan 0 untuk tempat lainnya), berikut contohnya :

**Input :**
``` python
I = np.identity(4)
print("identity(4):\n", I)
```
**Output :**
``` text
identity(4):
 [[1. 0. 0. 0.]
 [0. 1. 0. 0.]
 [0. 0. 1. 0.]
 [0. 0. 0. 1.]]
```

2. `np.eye(N, M=mode, k=0)` => membuat matriks dengan diagonal 1 (k>0 diagonal berada di atas diagonal utama, k<0 diagonal berada di bawah diagonal utama), berikut contohnya ;

**Input:**
``` python
E1 = np.eye(3)         
E2 = np.eye(3, k=1)    
E3 = np.eye(3, k=-1)   
print("\neye(3):\n", E1)
print("\neye(3,k=1):\n", E2)
print("\neye(3,k=-1):\n", E3)
```
**Output:**
``` text
eye(3):
 [[1. 0. 0.]
 [0. 1. 0.]
 [0. 0. 1.]]

eye(3,k=1):
 [[0. 1. 0.]
 [0. 0. 1.]
 [0. 0. 0.]]

eye(3,k=-1):
 [[0. 0. 0.]
 [1. 0. 0.]
 [0. 1. 0.]]
 ```
3. `np.diag(v, k=0)` => membuat diagonal matriks sesuai fungsinya dengan bergantung pada input (jika input 1D (vektor) atau jika input 2D (matriks)), berikut contohnya :

**Input:**
``` python
# diag: dari vektor ke matriks diagonal
v = np.arange(0, 20, 5)   
D = np.diag(v)            
print("\nvector v:", v)
print("diag(v):\n", D)

# diag: ekstrak diagonal dari matriks
A = np.array([[1,2,3],[4,5,6],[7,8,9]])
diagA = np.diag(A)        
print("\nA:\n", A)
print("diag(A):",diagA)
```
**Output:**
``` text
vector v: [ 0  5 10 15]
diag(v):
 [[ 0  0  0  0]
 [ 0  5  0  0]
 [ 0  0 10  0]
 [ 0  0  0 15]]

A:
 [[1 2 3]
 [4 5 6]
 [7 8 9]]
diag(A): [1 5 9]
```