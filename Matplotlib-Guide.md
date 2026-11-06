# Matplotlib 科學繪圖實戰指南 (Matplotlib Visualization Guide)

Matplotlib 是 Python 生態系中最標準且功能強大的視覺化庫。本手冊整理課程中所涵蓋的完整繪圖技巧，從一維折線圖、多子圖配置到二維純量場等高線圖。

---

## 1. 多子圖配置：`plt.subplot`

當需要同時比較多個相依物理量時，子圖配置（Subplots）能將多張圖表整齊排列在同一個畫布（Figure）中：

### 語法說明
`plt.subplot(nrows, ncols, index)`
* `nrows`：總列數（垂直分割數）。
* `ncols`：總行數（水平分割數）。
* `index`：當前子圖編號（從 1 起算，由左至右、由上至下）。

### 範例：垂直雙子圖 ($2 \times 1$)
```python
import matplotlib.pyplot as plt

plt.figure(figsize=(8, 6))

# 第一子圖 (上方)
plt.subplot(2, 1, 1)
plt.plot(month, air, 'k-', label='Air')
plt.plot(month, sea, 'k--', label='Sea')
plt.ylabel('Temp (°C)')
plt.legend()

# 第二子圖 (下方)
plt.subplot(2, 1, 2)
plt.plot(month, diff, 'k-o')
plt.xlabel('Month')
plt.ylabel('Air - Sea (°C)')
plt.xticks(month, months)
plt.axhline(0, color='gray')

# 自動優化邊距，防止標籤文字重疊
plt.tight_layout()
plt.show()
```

![子圖配置範例](assets/w03_01_air_sea_temp.png)

---

## 2. 曲線樣式與標記設定

`plt.plot()` 支援以簡潔的格式化字串（Format String）設定顏色、線型與數據點標記：

### 常用代碼對照

| 顏色代碼 (Color) | 線型代碼 (Line Style) | 標記代碼 (Marker) |
| :--- | :--- | :--- |
| `'k'`：黑色 (Black) | `'-'`：實線 (Solid) | `'o'`：實心圓 (Circle) |
| `'r'`：紅色 (Red) | `'--'`：虛線 (Dashed) | `'s'`：正方形 (Square) |
| `'b'`：藍色 (Blue) | `':'`：點線 (Dotted) | `'^'`：三角形 (Triangle) |
| `'g'`：綠色 (Green) | `'-.'`：點劃線 (Dash-dot) | `'x'`：十字叉 (X-mark) |

### 組合範例
* `'k-'`：黑色實線。
* `'k--'`：黑色虛線。
* `'k:'`：黑色點線。
* `'k-o'`：黑色實線並於每個數據點標註圓形標記。
* `'r--'`：紅色虛線。
* `'bo'`：僅繪製藍色圓形標記點（無連線）。

```python
# 標記實根範例：使用藍色大圓點
plt.plot([-2, 1, 2], [0, 0, 0], 'bo', markersize=10, label='Roots')
```

---

## 3. 座標軸與參考線輔助

為了使科學圖表具備高度可讀性，各類輔助標記不可或缺：

* **軸標籤與標題**：
  * `plt.xlabel("X 軸名稱")`、`plt.ylabel("Y 軸名稱")`
  * `plt.title("圖表標題")`
* **圖例 (Legend)**：
  * `plt.legend(loc='best')`：自動尋找不遮擋數據的最佳位置放置圖例。
* **刻度自訂 (`plt.xticks`)**：
  * `plt.xticks(positions, labels)`：將數字刻度轉換為自訂文字標籤（如將 `1~12` 改為 `['Jan', ..., 'Dec']`）。
* **水平/垂直參考線**：
  * `plt.axhline(0, color='gray', linestyle='--')`：繪製 $y=0$ 水平基準線。
  * `plt.axvline(x, ...)`：繪製垂直參考基準線。
* **網格線**：
  * `plt.grid(True)`：開啟格線輔助判讀。
* **等比例顯示**：
  * `plt.axis('equal')`：確保 X 軸與 Y 軸每單位長度在螢幕上呈現相同的像素，防止幾何形狀（如圓形）變形。

---

## 4. 等高線與純量場視覺化

在物理模擬中，二維場的純量分佈（如流函數、溫度場、壓力場）常用等高線表示：

```python
# levels: 指定繪製等高線的數值階層
levels = np.arange(-10, 11, 1)

# contour: 繪製等高線
contours = plt.contour(X, Y, psi, levels=levels, cmap="coolwarm")

# clabel: 在等高線上直接加入數值字串標籤
plt.clabel(contours, inline=True, fontsize=8)

# colorbar: 加入色彩梯度標尺
plt.colorbar(contours, label="Stream Function")
```

![等高線流線圖](assets/w03_09_cylinder_streamlines.png)

---

## 5. 幾何形狀補丁 (Patches)

當需要將物理實體（如障礙物、邊界形狀）繪入座標系時，可使用 Matplotlib 的 Patch 物件：

```python
import matplotlib.pyplot as plt

# 建立半徑為 R、中心在 (0, 0) 的灰色實心圓形
circle = plt.Circle((0, 0), R, color="gray")

# 取得當前座標軸 (Get Current Axes) 並加入圖元補丁
plt.gca().add_patch(circle)
```

---

## 相關知識連結
* 程式演練全覽：[W03 基礎與繪圖精解](W03-Foundations)
* 數值矩陣生成：[NumPy 數值運算完全手冊](NumPy-Basics)
* 物理模型理論：[工程數學與物理流場計算](Engineering-Computation)
* 回到 [知識總索引](Index)
