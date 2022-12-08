## [回主頁](https://github.com/nakirifumiya/alg111a/wiki)
---
![](https://github.com/nakirifumiya/alg111a/blob/main/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202022-12-08%20180543.png)

---
```
a = 0
b = 0
c = 0
d = 0
e = 0
max = 0
for f in range(0,70):
  for g in range(0,70):
    for h in range(0,70):
      for i in range(0,70):
        for j in range(0,70):
          if (5*f+7*g+9*h+2*i+1*j<=250 and 4*f+7*g+3*h+8*i+5*j<=211 and 18*f+4*g-9*h+10*i+12*j<=285 and 5*f+13*g+16*h+3*i-7*j<=315):
            max_new=7*f+8*g+2*h+9*i+6*j
            if max<max_new:
              max = max_new
              a = f
              b = g
              c = h
              d = i
              e = j
              print(a,b,c,d,e)
              print(max)
          
```
## Result
```
8 20 1 2 4
260
```