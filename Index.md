# 知識與概念總索引 (Index)

本頁面為知識庫的全域索引，分類整理所有核心函數、語法技巧、數學模型與圖表，便於快速檢索。

---

## 1. 核心函數與語法索引

### NumPy 數值函式庫
* **[`np.arange`](NumPy-Basics#1-等距數列生成-nparange-vs-nplinspace)**：生成固定步長的等差數列，常用於整數離散步進（如月份 1~12）。
* **[`np.linspace`](NumPy-Basics#1-等距數列生成-nparange-vs-nplinspace)**：指定端點與點數生成連續均勻數列，繪製平滑曲線必備工具。
* **[`np.meshgrid`](NumPy-Basics#3-二維網格矩陣-npmeshgrid)**：將一維座標向量擴展為二維網格座標矩陣，用於計算空間場（如流線函數 $\psi(X, Y)$）。
* **[`np.arctan2`](NumPy-Basics#4-四象限反正切函數-nparctan2)**：計算四象限相位角 $\theta \in [-\pi, \pi]$，避免正負號與除以零之分母歧義。
* **[`np.ma.masked_where`](NumPy-Basics#5-遮罩陣列-npma)**：根據布林條件遮蔽陣列特定區域（如圓柱固體內部），防止繪製不符合物理條件的數據。
* **[`np.zeros_like`](NumPy-Basics#3-二維網格矩陣-npmeshgrid)**：生成與目標形狀相同的零矩陣，初始化純量場。
* **`np.cos`, `np.exp`, `np.pi`**：超越函數與數學常數。

### Matplotlib 繪圖函式庫
* **[`plt.plot`](Matplotlib-Guide#2-曲線樣式與標記設定)**：繪製二維折線圖、設定線型（`'k-'`、`'r--'`）、標記（`'bo'`）與大小（`markersize`）。
* **[`plt.subplot`](Matplotlib-Guide#1-多子圖配置-pltsubplot)**：將畫布分割為多個子圖（如 $2 \times 1$ 排列），展示多個相關變量。
* **[`plt.contour`](Matplotlib-Guide#4-等高線與純量場視覺化)**：二維等值線/等高線繪製，支援自訂階層 (`levels`) 與色彩映射 (`cmap`)。
* **[`plt.clabel`](Matplotlib-Guide#4-等高線與純量場視覺化)**：在等高線上加入數值標籤（如流函數值）。
* **[`plt.colorbar`](Matplotlib-Guide#4-等高線與純量場視覺化)**：顯示色彩映射標尺。
* **[`plt.Circle` & `add_patch`](Matplotlib-Guide#5-幾何形狀補丁-patches)**：在座標軸上新增幾何圖元（如代表實體圓柱截面的灰色圓形）。
* **[`plt.axhline`](Matplotlib-Guide#3-座標軸與參考線輔助)**：繪製水平參考基準線（如 $y=0$ 基準線）。
* **[`plt.xticks`](Matplotlib-Guide#3-座標軸與參考線輔助)**：自訂 X 軸刻度位置與文字標籤（如將 1~12 替換為 Jan~Dec）。
* **`plt.axis('equal')`**：設定 X 與 Y 軸縮放比例一致，確保圓形幾何不失真。
* **`plt.tight_layout`**：自動調整子圖邊距，避免座標文字重疊。

### Python 基礎語法
* **字串格式化 (f-strings)**：
  * 固定寬度與浮點位數：`f"{val:10.3f}"`（寬度 10、保留小數點後 3 位）。
  * 科學記號表示法：`f"{val:3e}"`。
  * 迴圈多值列印：`f"x={x:.2f} , y={y:.2f}"`。
* **自訂函數 (Function)**：搭配條件判斷（Piecewise conditional logic）。

---

## 2. 數學模型與物理應用索引

| 模型名稱 | 數學表達式 | 核心應用場景 | 參見章節 |
| :--- | :--- | :--- | :--- |
| **年週期氣溫餘弦模型** | $T(m) = T_0 + A \cos\left(\frac{2\pi(m - \phi)}{12}\right)$ | 氣溫、水溫季節循環與溫差分析 | [氣候模型解析](Engineering-Computation#1-週期性氣候模型) |
| **三次多項式方程與根** | $y = (x + 2)(x - 1)(x - 2)$ | 多項式極值、零點求解與圖形標記 | [多項式幾何](W03-Foundations#3-多項式方程式與實根標記) |
| **阻尼衰減震盪波** | $f(x, a) = e^{-ax}\cos(x)$ | 機械阻尼震盪、電路 RLC 暫態響應 | [阻尼震盪模型](Engineering-Computation#2-阻尼衰減震盪波) |
| **理想流體圓柱繞流** | $\psi(r, \theta) = U r \left(1 - \frac{R^2}{r^2}\right)\sin\theta$ | 二維無旋不可壓縮流場、流線圖 | [圓柱繞流流線函數](Engineering-Computation#3-圓柱繞流流線函數-potential-flow) |

---

## 3. 圖表目錄 (Assets)

* [`w03_01_air_sea_temp.png`](assets/w03_01_air_sea_temp.png) — 氣溫與海溫年週期及溫差雙子圖。
* [`w03_02_basic_line_1.png`](assets/w03_02_basic_line_1.png) — 離散點折線圖範例 1。
* [`w03_03_basic_line_2.png`](assets/w03_03_basic_line_2.png) — 離散點折線圖範例 2。
* [`w03_04_line_indices.png`](assets/w03_04_line_indices.png) — 預設 X 軸索引的折線圖。
* [`w03_05_quadratic_curve.png`](assets/w03_05_quadratic_curve.png) — 二次曲線拋物線圖。
* [`w03_06_polynomial_roots.png`](assets/w03_06_polynomial_roots.png) — 三次曲線與 3 個實根標記圖。
* [`w03_07_city_temperature.png`](assets/w03_07_city_temperature.png) — 跨城市（荷蘭、紐約、北京）氣溫比較圖。
* [`w03_08_damped_oscillation.png`](assets/w03_08_damped_oscillation.png) — 不同阻尼係數下的震盪波形。
* [`w03_09_cylinder_streamlines.png`](assets/w03_09_cylinder_streamlines.png) — 笛卡爾座標系圓柱繞流等高線流線圖。
