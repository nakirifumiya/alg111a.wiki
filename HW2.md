## [回主頁](https://github.com/nakirifumiya/alg111a/wiki)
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