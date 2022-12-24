## [回主頁](https://github.com/nakirifumiya/alg111a/wiki)
---
# 期中專案
## 題目 : 取自CPE d235. 10929 - You can say 11   [https://zerojudge.tw/ShowProblem?problemid=d235](https://zerojudge.tw/ShowProblem?problemid=d235)
### 註 : 我用 ChatGPT 產生後，看懂了，發現無須修改格式後就繳交了
---
### 我提供給chatGPT的解題範例及規則
![](https://github.com/nakirifumiya/alg111a/blob/774a2cf5d18b82406cbac6f635a8e4c1090a8f37/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202022-12-24%20215150.png)

### chatGPT提供的解題方式
![](https://github.com/nakirifumiya/alg111a/blob/774a2cf5d18b82406cbac6f635a8e4c1090a8f37/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202022-12-24%20215207.png)

```
while True:
    n = int(input())
    if n == 0:
        break
    if n % 11 == 0:
        print(f"{n} is a multiple of 11.")
    else:
        print(f"{n} is not a multiple of 11.")
```

---

```
Result:
112233
112233 is a multiple of 11.
20800
20800 is not a multiple of 11.
30800
30800 is a multiple of 11.
```