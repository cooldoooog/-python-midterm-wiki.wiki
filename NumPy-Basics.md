# NumPy 數值運算完全手冊 (NumPy Basics & Vectorization)

NumPy 是 Python 科學計算與工程數值模擬的核心套件。本指南詳細整理課程中使用的核心運算工具與向量化實踐技巧。

---

## 1. 等距數列生成：`np.arange` vs `np.linspace`

在數值計算與繪圖採樣中，這兩個函式是最常用的數列生成工具：

### 比較表

| 特性 | `np.arange(start, stop, step)` | `np.linspace(start, stop, num)` |
| :--- | :--- | :--- |
| **控制方式** | 指定**間隔步長 (step)** | 指定**總取樣點數 (num)** |
| **端點包含** | **左閉右開** $[start, stop)$，不含 `stop` | **預設閉區間** $[start, stop]$，包含 `stop` |
| **浮點數精度** | 浮點步長易因二進位精度誤差遺漏端點 | 點數固定，端點嚴格精準 |
| **推薦場景** | 整數步進、離散月份（如 `np.arange(1, 13)`） | 連續函數繪圖採樣（如 `np.linspace(-4, 4, 100)`） |

### 範例代碼
```python
import numpy as np

# arange: 生成 1 到 12 的月份
months = np.arange(1, 13)
print(months)  # array([ 1,  2,  3,  4,  5,  6,  7,  8,  9, 10, 11, 12])

# linspace: 在區間 [-3, 3] 間取 100 個採樣點
x = np.linspace(-3, 3, 100)
print(x.shape)  # (100,)
print(x[0], x[-1])  # -3.0, 3.0
```

---

## 2. 向量化數學函數與常數

NumPy 提供的數學函式均為向量化通用函式（ufunc），能直接作用於整個陣列：

* **三角函數與圓周率**：
  * `np.pi`：高精度圓周率 $\pi \approx 3.141592653589793$。
  * `np.cos(x)`、`np.sin(x)`：計算弧度角之餘弦與正弦值。
* **指數運算**：
  * `np.exp(x)`：以自然底數 $e$ 為底的指數函數 $e^x$。
* **陣列四捨五入**：
  * `arr.round(decimals=1)`：保留小數點後指定位數。

```python
month = np.arange(1, 13)
air = 11 + 8 * np.cos(2 * np.pi * (month - 7) / 12)
print(air.round(1))
# 輸出: [ 3.  4.1  7.  11.  15.  17.9 19.  17.9 15.  11.   7.   4.1]
```

---

## 3. 二維網格矩陣：`np.meshgrid`

當計算空間中二維純量場（如流線函數 $\psi(x, y)$、溫度分佈 $T(x, y)$）時，需要將一維的 X 與 Y 座標擴展為二維網格：

### 原理
給定長度分別為 $N_x$ 與 $N_y$ 的一維座標向量 $x, y$：
`X, Y = np.meshgrid(x, y)`
* `X` 每一列的值均為 $x$ 向量的複製，維度為 $(N_y, N_x)$。
* `Y` 每一行的值均為 $y$ 向量的複製，維度為 $(N_y, N_x)$。

```python
x = np.linspace(-5, 5, 400)
y = np.linspace(-5, 5, 400)
X, Y = np.meshgrid(x, y)

print(X.shape)  # (400, 400)
print(Y.shape)  # (400, 400)

# 直接進行二維場運算（如計算到原點距離的平方 r^2 = x^2 + y^2）
r2 = X**2 + Y**2
```

---

## 4. 四象限反正切函數：`np.arctan2`

在極座標轉換與向量運算中，標準的 $\arctan(y/x)$ 無法分辨 $(x, y)$ 與 $(-x, -y)$，且當 $x=0$ 時會發生除以零錯誤。

NumPy 提供 `np.arctan2(y, x)`：
* 輸入：分子 `y` 與分母 `x` 獨立傳入。
* 值域：完整四個象限 $[-\pi, \pi]$。
* 符號判斷：
  * 第一象限 $(+, +) \rightarrow (0, \pi/2)$
  * 第二象限 $(-, +) \rightarrow (\pi/2, \pi)$
  * 第三象限 $(-, -) \rightarrow (-\pi, -\pi/2)$
  * 第四象限 $(+, -) \rightarrow (-\pi/2, 0)$

### 範例代碼
```python
x, y = -2, 2
theta = np.arctan2(y, x)
print("弧度:", theta)             # 2.356194490192345
print("theta / pi:", theta / np.pi) # 0.75 (第二象限 135度，即 3/4 pi)
```

---

## 5. 遮罩陣列：`np.ma (Masked Array)`

在工程問題中，物體邊界內外部通常遵循不同的控制方程式。例如圓柱繞流時，圓柱實體內部（$r < R$）沒有流體流動，若計算公式會產生奇異點（Singularity）。

### `np.ma.masked_where(condition, a)`
* 將滿足 `condition` 的元素設為無效遮罩（Masked）。
* Matplotlib 繪製等高線（`plt.contour`）或色彩圖時，會自動忽略被遮罩的無效值，留下乾淨的物理邊界。

```python
# 判斷是否在圓柱半徑外部 (outside)
outside = r2 > R**2

# 初始化並計算外部流場
psi = np.zeros_like(X)
psi[outside] = U * Y[outside] * (1 - R**2 / r2[outside])

# 遮蔽內部無效區域 (~outside 代表非外部，即圓柱內部)
psi = np.ma.masked_where(~outside, psi)
```

---

## 相關知識連結
* 應用案例：[W03 基礎與繪圖精解 (圓柱繞流章節)](W03-Foundations#6-二維流場計算圓柱繞流流線圖-streamlines)
* 繪圖搭配：[Matplotlib 科學繪圖實戰指南](Matplotlib-Guide)
* 物理推導：[工程數學與物理流場計算](Engineering-Computation)
* 回到 [知識總索引](Index)
