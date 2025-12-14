# --README1
# 真值表產生器 – Q1

## 1. Overview

- 讀取 CSV 檔案中的 propositional logic statements
- 產生對應的完整真值表

---

### 2. Features
 - 可從 CSV 檔讀取**多筆** multiple propositional logic formulas
 - 自動解析邏輯變數與運算符
 - 列舉所有可能的 truth assignments 並計算結果
 - Optional CSV file output for each question  

 ---
 
## 3. Requirements

* Python 3.x  
* 無需額外套件

---

## 4. Input File Format (input1.csv)

The input file must be in CSV format with the following columns:

```
Number,statements
```

Each row represents one propositional logic formula.

### Example:
```bash
1,[(P→Q)∧(Q→R)]→(P→R)
2,[(P∨Q)∧¬P]→Q
```

### Supported logical operators

- ¬  : NOT  
- ∧  : AND  
- ∨  : OR  
- →  : IMPLIES  
- ↔  : IFF  

`()`, `[]`, `{}` are all supported.

---

## 5. 執行方式

確保 `q1.py` 和 `input1.csv` 在同一資料夾內，並執行：

```bash
python q1.py input1.csv
```
---

## 6. Output

程式會對每一組測資輸出：

- A complete truth table  

### Example:
```bash
Question 1：[(P→Q)∧(Q→R)]→(P→R)

P,Q,R,[(P→Q)∧(Q→R)]→(P→R)
F,F,F,T
F,F,T,T
F,T,F,T
F,T,T,T
T,F,F,T
T,F,T,T
T,T,F,T
T,T,T,T
```
---

## 7. 檔案內容

```
project1
├─ q1.py                  # 主程式
├─ input.csv              # 輸入資料
├─ output                 # 輸出的真值表結果(.png)
└─ README.md              # 本文件
```

---

## 8. 程式設計

1. Parse each propositional logic statement and extract all variables  
2. Enumerate all possible truth value assignments  
3. Evaluate the formula under each assignment  

---

## 9. 注意事項

- 命題中的變數需以大寫英文字母表示
- 輸入語法需符合指定的邏輯運算符號格式
