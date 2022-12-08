## [回主頁](https://github.com/nakirifumiya/alg111a/wiki)
---
# C(n,k)
---
![](https://github.com/nakirifumiya/alg111a/blob/main/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202022-12-08%20190610.png)

---

```
def C(N,K,RN):
    if len(N) == K:
        print(N,RN)
        return 1
    if K == 0:
        print(RN)
        return 1
    T1 = RN.copy()
    T2 = RN.copy()
    T2.append(N[-1])
    return C(N[:len(N)-1],K,T1) + C(N[:len(N)-1],K-1,T2)

RN = []
print(C([1,2,3,4,5],2,RN))
          
```
## Result
```
[1, 2] []
[1] [3]
[3, 2]
[1] [4]
[4, 2]
[4, 3]
[1] [5]
[5, 2]
[5, 3]
[5, 4]
10
```
---
# C(n,k)random

---
![](https://github.com/nakirifumiya/alg111a/blob/main/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202022-12-08%20191802.png)

---
```
import random
import numpy as np
def Cnk(A, k):
    chooses = []
    Cnkfuction(A, A[-1], k, chooses,k) 
def Cnkfuction(A, n, k, chooses, k2): #
    if len(chooses)==k2:
        print(chooses)
        return
    if n <= 0: return
    Cnkfuction(A,n-1,k,chooses,k2)

    chooses.append(A[n-1])
    Cnkfuction(A,n-1,k-1,chooses,k2)
    chooses.pop()

randomnum=random.randint(1,20)  
arr = np.arange(1,randomnum+1,1)
choose=random.randint(1,arr[-1])

print("C",randomnum,"choose",choose)

Cnk(arr,choose)
```
---
## Reference (C(n,k)random):
[https://github.com/owen4096/alg111a/blob/main/08a-enumerate/04-combination/allCombination.py](https://github.com/owen4096/alg111a/blob/main/08a-enumerate/04-combination/allCombination.py)

## Result()
```
C 5 choose 3
[3, 2, 1]
[4, 2, 1]
[4, 3, 1]
[4, 3, 2]
[5, 2, 1]
[5, 3, 1]
[5, 3, 2]
[5, 4, 1]
[5, 4, 2]
[5, 4, 3]
```
```
C 18 choose 2
[2, 1]
[3, 1]
[3, 2]
[4, 1]
[4, 2]
[4, 3]
[5, 1]
[5, 2]
[5, 3]
[5, 4]
[6, 1]
[6, 2]
[6, 3]
[6, 4]
[6, 5]
[7, 1]
[7, 2]
[7, 3]
[7, 4]
[7, 5]
[7, 6]
[8, 1]
[8, 2]
[8, 3]
[8, 4]
[8, 5]
[8, 6]
[8, 7]
[9, 1]
[9, 2]
[9, 3]
[9, 4]
[9, 5]
[9, 6]
[9, 7]
[9, 8]
[10, 1]
[10, 2]
[10, 3]
[10, 4]
[10, 5]
[10, 6]
[10, 7]
[10, 8]
[10, 9]
[11, 1]
[11, 2]
[11, 3]
[11, 4]
[11, 5]
[11, 6]
[11, 7]
[11, 8]
[11, 9]
[11, 10]
[12, 1]
[12, 2]
[12, 3]
[12, 4]
[12, 5]
[12, 6]
[12, 7]
[12, 8]
[12, 9]
[12, 10]
[12, 11]
[13, 1]
[13, 2]
[13, 3]
[13, 4]
[13, 5]
[13, 6]
[13, 7]
[13, 8]
[13, 9]
[13, 10]
[13, 11]
[13, 12]
[14, 1]
[14, 2]
[14, 3]
[14, 4]
[14, 5]
[14, 6]
[14, 7]
[14, 8]
[14, 9]
[14, 10]
[14, 11]
[14, 12]
[14, 13]
[15, 1]
[15, 2]
[15, 3]
[15, 4]
[15, 5]
[15, 6]
[15, 7]
[15, 8]
[15, 9]
[15, 10]
[15, 11]
[15, 12]
[15, 13]
[15, 14]
[16, 1]
[16, 2]
[16, 3]
[16, 4]
[16, 5]
[16, 6]
[16, 7]
[16, 8]
[16, 9]
[16, 10]
[16, 11]
[16, 12]
[16, 13]
[16, 14]
[16, 15]
[17, 1]
[17, 2]
[17, 3]
[17, 4]
[17, 5]
[17, 6]
[17, 7]
[17, 8]
[17, 9]
[17, 10]
[17, 11]
[17, 12]
[17, 13]
[17, 14]
[17, 15]
[17, 16]
[18, 1]
[18, 2]
[18, 3]
[18, 4]
[18, 5]
[18, 6]
[18, 7]
[18, 8]
[18, 9]
[18, 10]
[18, 11]
[18, 12]
[18, 13]
[18, 14]
[18, 15]
[18, 16]
[18, 17]
```