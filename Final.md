## [回主頁](https://github.com/nakirifumiya/alg111a/wiki)
---
# 期末專案
## 題目 : 取自CPE f709. 12019 - Doom's Day Algorithm   [https://zerojudge.tw/ShowProblem?problemid=f709](https://zerojudge.tw/ShowProblem?problemid=f709)
### 註 : 我用 ChatGPT 產生後，看懂了，發現無須修改格式後就繳交了
---
### 我提供給chatGPT的解題範例及規則
![](https://github.com/nakirifumiya/alg111a/blob/629a2211f1c95c76fb8a8080f559b531c6feb6e6/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202022-12-24%20220617.png)

### chatGPT提供的解題方式
![](https://github.com/nakirifumiya/alg111a/blob/629a2211f1c95c76fb8a8080f559b531c6feb6e6/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202022-12-24%20220630.png)

```
import datetime

# 創建表示日期的物件
date = datetime.datetime(2022, 9, 24)

# 使用 %A 格式化字元顯示星期幾
day_of_week = date.strftime('%A')
print(day_of_week)

# 使用 %a 格式化字元顯示縮寫的星期幾
day_of_week = date.strftime('%a')
print(day_of_week)

```

---

```
Result:
Wednesday
```