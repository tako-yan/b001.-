# b001. 週期性的連接符號

## 題目說明
讓使用者輸入一個正整數 $n$，接著依底下規則輸出一行字串：
- 從數字 1 到 $n$，依序出現在字串中
- 每個數字的後面會連接三種符號 (`+`, `-`, `*`) 之一
- 當數字是 3 的倍數餘 1，則連接 1 個 `+`
- 當數字是 3 的倍數餘 2，則連接 2 個 `-`
- 當數字是 3 的倍數，則連接 3 個 `*`

## 程式碼解答
```python
import sys

for line in sys.stdin:
    line = line.strip()
    if not line:
        continue
    n = int(line)
    ans = []
    for i in range(1, n + 1):
        if i % 3 == 1:
            ans.append(f"{i}+")
        elif i % 3 == 2:
            ans.append(f"{i}--")
        else:
            ans.append(f"{i}***")
    print("".join(ans))
```# b001.-
