# W03 基礎與繪圖精解 (Week 03 Foundations & Visualization)

本頁面彙整程式設計第三週（W03）的完整課程重點與上機演練，包含 Python 基礎語法、NumPy 數值運算、Matplotlib 科學視覺化，以及物理流場計算的實戰範例。

---

## 1. 數值運算與字串格式化 (f-strings)

在科學計算與資料處理中，精準控制浮點數與科學記號的輸出格式是關鍵基本功。

### 核心範例
```python
# 基礎運算
a = 2
b = 3
print(a * b)   # 乘法: 6
print(a ** 6)  # 次方: 64

# 格式化輸出
c = 1 / 3
print(f'{c:3f}')      # 預設浮點數格式: 0.333333
print(f'{c:10.3f}')   # 寬度10字元，保留小數點後3位: "     0.333"
print(f'{c:3e}')      # 科學記號表示法: 3.333333e-01
```

### 重點解析
* `f"{value:width.precisionf}"`：
  * `width`：整個輸出欄位的最小字元寬度（若字串較短會以空白向右靠齊）。
  * `precision`：小數點後保留的位數（會進行四捨五入）。
* `f"{value:e}"`：以指數形式表示（如 $3.333333 \times 10^{-1}$）。

---

## 2. NumPy 陣列生成與折線圖繪製

### (1) 等距數列生成：`linspace` vs `arange`
```python
import numpy as np

# linspace(start, stop, num=50) -> 包含兩端點
x_lin = np.linspace(-4, 4, 5)   # 產生 [-4., -2., 0., 2., 4.]
x_dense = np.linspace(-4, 4, 100) # 產生 100 個均勻分佈點

# arange(start, stop, step) -> 左閉右開，不包含 stop
month = np.arange(1, 13)        # 產生 1 到 12
```

### (2) 基礎二維繪圖範例
當僅提供一組陣列給 `plt.plot()` 時，Matplotlib 會預設以整數索引 $0, 1, 2, \dots$ 作為 X 軸：

```python
import matplotlib.pyplot as plt

plt.figure()
plt.plot([1, 2, 4, 2])
plt.show()
```

| 離散點連線 (1) | 離散點連線 (2) | 預設索引連線 |
| :---: | :---: | :---: |
| ![離散點1](assets/w03_02_basic_line_1.png) | ![離散點2](assets/w03_03_basic_line_2.png) | ![預設索引](assets/w03_04_line_indices.png) |

---

## 3. 多項式方程式與實根標記

### (1) 二次曲線繪製
繪製二次多項式：
$$y = x^2 + x - 6 = (x + 3)(x - 2)$$

```python
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(-4, 4, 100)
y = x**2 + x - 6

plt.figure()
plt.plot(x, y)
plt.xlabel("x")
plt.ylabel("y")
plt.title("y = x^2 + x - 6")
plt.grid(True)
plt.show()
```

![二次拋物線](assets/w03_05_quadratic_curve.png)

### (2) 三次多項式與零點標註
考慮三次多項式：
$$y = (x + 2)(x - 1)(x - 2) = x^3 - x^2 - 4x + 4$$
其與 X 軸相交的 3 個實根分別為 $x = -2, 1, 2$。

```python
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(-3, 3, 100)
y = (x + 2) * (x - 1) * (x - 2)

plt.plot(x, y, 'r--', label='Polynomial')                     # 紅色虛線
plt.plot([-2, 1, 2], [0, 0, 0], 'bo', markersize=10, label='Roots') # 藍色圓點
plt.axhline(0, color='gray', linestyle=':')                 # 繪製 y=0 基準線

plt.xlabel('x-axis')
plt.ylabel('y-axis')
plt.title('Python Figure')
plt.legend()
plt.show()
```

![三次曲線與實根標記](assets/w03_06_polynomial_roots.png)

* **繪圖亮點**：
  * `'r--'`：紅色虛線樣式。
  * `'bo'`：藍色實心圓圈。
  * `markersize=10`：顯著放大標記點。
  * `plt.axhline(0)`：輔助確認根恰落在 X 軸。

---

## 4. 週期性氣候模型與子圖分析

地球各地的月均溫具有明顯的年度週期性，可使用餘弦函數進行數學建模：
$$T(m) = T_0 + A \cos\left(\frac{2\pi (m - \phi)}{12}\right)$$
其中 $T_0$ 為年平均溫度，$A$ 為年溫差振幅，$m$ 為月份（1~12），$\phi$ 為最暖月相位。

### (1) 氣溫與海溫年變化雙子圖 (`plt.subplot`)
```python
import numpy as np
import matplotlib.pyplot as plt

month = np.arange(1, 13)
air = 11 + 8 * np.cos(2 * np.pi * (month - 7) / 12)  # 氣溫模型
sea = 12 + 7 * np.cos(2 * np.pi * (month - 8) / 12)  # 海溫模型（相位延遲1個月）
diff = air - sea

months = ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun',
          'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec']

# 上子圖：氣溫與海溫對比
plt.subplot(2, 1, 1)
plt.plot(month, air, 'k-', label='Air')
plt.plot(month, sea, 'k--', label='Sea')
plt.ylabel('Temp (°C)')
plt.legend()

# 下子圖：氣溫與海溫差值
plt.subplot(2, 1, 2)
plt.plot(month, diff, 'k-o')
plt.xlabel('Month')
plt.ylabel('Air - Sea (°C)')
plt.xticks(month, months)
plt.axhline(0, color='gray')

plt.tight_layout()
plt.show()
```

![氣溫海溫年變化與差值](assets/w03_01_air_sea_temp.png)

* **物理洞察**：
  * 海水的比熱容大於空氣，因此海水升溫與降溫皆落後於大氣（相位差約 1 個月）。
  * 下方子圖呈現溫差的正負交替，並以 `plt.axhline(0)` 標示零溫差轉折點。

### (2) 跨城市月均溫比較
```python
import numpy as np
import matplotlib.pyplot as plt

month = np.arange(1, 13)

holland = 11 + 8 * np.cos(2 * np.pi * (month - 7) / 12)
newyork = 12.5 + 12.5 * np.cos(2 * np.pi * (month - 7) / 12)
beijing = 12 + 15 * np.cos(2 * np.pi * (month - 7) / 12)

plt.plot(month, holland, 'k-', label='Holland')
plt.plot(month, newyork, 'k--', label='New York')
plt.plot(month, beijing, 'k:', label='Beijing')

plt.xlabel('Month')
plt.ylabel('Temperature (°C)')
plt.title('Monthly Temperature')
plt.xticks(np.arange(1, 13))
plt.legend()
plt.show()
```

![多城市月均溫比較](assets/w03_07_city_temperature.png)

---

## 5. 函數封裝與阻尼衰減震盪波

物理學與控制工程中，系統在阻尼作用下的暫態響應通常滿足：
$$f(x, a) = e^{-ax} \cos(x)$$
* 當 $a > 0$ 時，振幅隨 $x$ 遞增呈現指數衰減 $e^{-ax}$。
* $a$ 越大，衰減速度越快。

```python
import numpy as np
import matplotlib.pyplot as plt

def func(x, a):
    return np.exp(-a * x) * np.cos(x)

x = np.linspace(0, 10 * np.pi, 1000)

for a in [0.1, 0.2]:
    plt.plot(x, func(x, a), label=f"a = {a}")

plt.xlabel("x")
plt.ylabel("exp(-ax) cos(x)")
plt.title("Damped Oscillations")
plt.legend()
plt.grid(True)
plt.show()
```

![阻尼衰減震盪曲線](assets/w03_08_damped_oscillation.png)

---

## 6. 二維流場計算：圓柱繞流流線圖 (Streamlines)

### (1) 流體力學勢流理論背景
在理想無旋不可壓縮流體中，均勻流速度為 $U$，半徑為 $R$ 的二維圓柱繞流，其流線函數（Stream Function）在極座標下為：
$$\psi(r, \theta) = U r \left(1 - \frac{R^2}{r^2}\right) \sin\theta$$
轉換至笛卡爾座標系（Cartesian coordinates）：
由於 $y = r\sin\theta$ 且 $r^2 = x^2 + y^2$，可得：
$$\psi(x, y) = U y \left(1 - \frac{R^2}{x^2 + y^2}\right) \quad (\text{當 } x^2 + y^2 \ge R^2)$$

### (2) 完整程式碼與視覺化
```python
import numpy as np
import matplotlib.pyplot as plt

# 物理參數
U = 2    # 來流速度
R = 1.5  # 圓柱半徑

# 建立 2D 空間網格
x = np.linspace(-5, 5, 400)
y = np.linspace(-5, 5, 400)
X, Y = np.meshgrid(x, y)

r2 = X**2 + Y**2

# 初始化流函數純量場
psi = np.zeros_like(X)
outside = r2 > R**2

# 僅在圓柱外部計算流線函數
psi[outside] = U * Y[outside] * (1 - R**2 / r2[outside])
# 遮蔽圓柱內部數據
psi = np.ma.masked_where(~outside, psi)

plt.figure(figsize=(9, 7))

# 繪製等高線 (等流線代表流體軌跡)
levels = np.arange(-10, 11, 1)
contours = plt.contour(X, Y, psi, levels=levels, cmap="coolwarm")
plt.clabel(contours, inline=True, fontsize=8)

# 圓柱實體以灰色補丁 (Circle Patch) 繪出
circle = plt.Circle((0, 0), R, color="gray")
plt.gca().add_patch(circle)

plt.xlabel("x")
plt.ylabel("y")
plt.title("Streamlines in Cartesian Coordinates")
plt.axis("equal")  # 保持 X/Y 軸比例一致
plt.grid(True)
plt.colorbar(contours, label="Stream Function")
plt.show()
```

![圓柱繞流流線圖](assets/w03_09_cylinder_streamlines.png)

### (3) 技術重點
1. **`np.meshgrid`**：將向量轉為二維平面網格，支援廣播向量運算。
2. **`np.ma.masked_where`**：將固體邊界內部的計算結果遮蔽，避免無效邊界影響等高線。
3. **`plt.contour` 與 `plt.clabel`**：等值線數值標示，呈現流函數等值線即流線（Streamlines）。
4. **`plt.Circle` 與 `gca().add_patch`**：直接在座標系疊加物理實體圖形。
5. **`plt.axis('equal')`**：確保圓形不會因螢幕長寬比失真變為橢圓。

---

## 相關知識連結
* [NumPy 數值運算完全手冊](NumPy-Basics)
* [Matplotlib 科學繪圖實戰指南](Matplotlib-Guide)
* [工程數學與物理流場計算原理](Engineering-Computation)
* 回到 [知識總索引](Index)
