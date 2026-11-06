# 工程數學與物理流場計算 (Engineering Computation & Physics Simulation)

本專題深入探討程式設計課程中涉及的物理與工程數學模型，涵蓋流體力學勢流理論、阻尼震盪系統與週期性環境熱力學模型。

---

## 1. 週期性氣候模型 (Thermal Cycles & Phase Lag)

### (1) 數學模型
受地球公轉與太陽輻射角度影響，地表溫度隨月份呈現近乎完美的正弦/餘弦週期循環：
$$T(m) = T_{\text{mean}} + A \cos\left(\frac{2\pi (m - \phi)}{12}\right)$$
* $T_{\text{mean}}$：年平均溫度（攝氏度）。
* $A$：季節溫差振幅（最高溫與最低溫差距之一半）。
* $m$：月份（$1, 2, \dots, 12$）。
* $\phi$：相位參數（對應全年中氣溫最高月份）。

### (2) 熱容與相位延遲 (Air-Sea Phase Lag)
在 `W03` 演練中，大氣與海洋的模型參數如下：
* **大氣 (Air)**：$T_{\text{air}}(m) = 11 + 8 \cos\left(\frac{2\pi (m - 7)}{12}\right)$（最熱月在 7 月，振幅 8°C）
* **海洋 (Sea)**：$T_{\text{sea}}(m) = 12 + 7 \cos\left(\frac{2\pi (m - 8)}{12}\right)$（最熱月在 8 月，振幅 7°C）

![氣溫海溫年變化](assets/w03_01_air_sea_temp.png)

#### 物理機理解析
1. **水的高比熱容**：水的比熱容（約 $4184\text{ J/(kg}\cdot\text{K)}$）遠高於乾空氣（約 $1005\text{ J/(kg}\cdot\text{K)}$）。因此海水吸收或釋放相同熱量所需的溫度變化更緩慢。
2. **相位落後**：海溫極值相對於氣溫存在約 1 個月的相位延遲（Phase Lag，$\phi_{\text{sea}} = 8 > \phi_{\text{air}} = 7$）。
3. **溫差反轉**：春夏季節大氣升溫迅速，$T_{\text{air}} > T_{\text{sea}}$；秋冬季節大氣快速冷卻，而海洋緩慢散熱，$T_{\text{sea}} > T_{\text{air}}$。

### (3) 海洋性與大陸性氣候比較
程式中比較了三個不同緯度與地理特性的城市：
* **荷蘭 (Holland, 海洋性)**：振幅 $8^\circ\text{C}$，溫和濕潤。
* **紐約 (New York, 混合型)**：振幅 $12.5^\circ\text{C}$。
* **北京 (Beijing, 大陸性)**：振幅 $15.0^\circ\text{C}$，冬季寒冷乾燥、夏季炎熱。

![跨城市月均溫比較](assets/w03_07_city_temperature.png)

---

## 2. 阻尼衰減震盪波 (Damped Oscillations)

### (1) 物理背景
在機械振動系統（質量-彈簧-阻尼器）或電子電路（RLC 電路）中，系統的運動方程遵循二階常微分方程（ODE）：
$$m \frac{d^2 x}{dt^2} + c \frac{dx}{dt} + k x = 0$$
當阻尼較小（欠阻尼狀態 Underdamped, $c < 2\sqrt{mk}$）時，其位移解為：
$$x(t) = A_0 e^{-at} \cos(\omega_d t + \phi)$$
其中 $a = \frac{c}{2m}$ 為阻尼衰減係數，$\omega_d = \sqrt{\frac{k}{m} - a^2}$ 為阻尼固有頻率。

### (2) 數值模擬函數
```python
def func(x, a):
    return np.exp(-a * x) * np.cos(x)
```
* **包絡線 (Envelope)**：曲線振幅受上界 $+e^{-ax}$ 與下界 $-e^{-ax}$ 限制。
* **阻尼係數影響**：
  * 當 $a = 0.1$ 時，震盪經過多次週期仍具有顯著振幅。
  * 當 $a = 0.2$ 時，振幅迅速衰減趨近於零。

![阻尼衰減震盪](assets/w03_08_damped_oscillation.png)

---

## 3. 圓柱繞流流線函數 (Potential Flow Past a Cylinder)

### (1) 理想流體力學基本假設
* **不可壓縮 (Incompressible)**：密度 $\rho = \text{const}$，速度場滿足連續方程 $\nabla \cdot \vec{V} = 0$。
* **無旋 (Irrotational)**：流場無渦度 $\nabla \times \vec{V} = 0$。
* 滿足上述條件的流體稱為**勢流 (Potential Flow)**，存在流線函數 $\psi(x, y)$ 滿足拉普拉斯方程：
  $$\nabla^2 \psi = 0$$

### (2) 流線函數推導
考慮一速度為 $U$、方向沿 $+x$ 軸的均勻來流，繞過置於原點、半徑為 $R$ 的二維圓柱體。

在極座標 $(r, \theta)$ 下，均勻流與雙重元（Doublet）的疊加給出流線函數：
$$\psi(r, \theta) = U r \sin\theta - \frac{U R^2}{r} \sin\theta = U \left(r - \frac{R^2}{r}\right)\sin\theta$$

#### 邊界條件驗證
* **圓柱表面 ($r = R$)**：
  $$\psi(R, \theta) = U \left(R - \frac{R^2}{R}\right)\sin\theta = 0$$
  圓柱表面恰為一條數值為 $0$ 的流線，證明無流體穿透固體邊界（No-penetration condition）。
* **遠場邊界 ($r \to \infty$)**：
  $$\psi \to U r \sin\theta = U y$$
  與未受擾動的均勻來流完全吻合。

### (3) 笛卡爾座標轉換
由於 $y = r \sin\theta$ 且 $r^2 = x^2 + y^2$，可將公式轉換為直角座標形式：
$$\psi(x, y) = U y \left(1 - \frac{R^2}{x^2 + y^2}\right) \quad (\text{定義域 } x^2 + y^2 \ge R^2)$$

### (4) 停滯點 (Stagnation Points)
速度分量為流函數的偏導數：
$$u = \frac{\partial \psi}{\partial y}, \quad v = -\frac{\partial \psi}{\partial x}$$
在圓柱前緣 $(x, y) = (-R, 0)$ 與後緣 $(x, y) = (R, 0)$，流體速度降為零，此兩點稱為**停滯點 (Stagnation Points)**。

![圓柱繞流流線圖](assets/w03_09_cylinder_streamlines.png)

---

## 相關知識連結
* 程式實現代碼：[W03 基礎與繪圖精解 (二維流場計算)](W03-Foundations#6-二維流場計算圓柱繞流流線圖-streamlines)
* 網格矩陣生成：[NumPy 數值運算完全手冊](NumPy-Basics)
* 等高線視覺化：[Matplotlib 科學繪圖實戰指南](Matplotlib-Guide)
* 回到 [知識總索引](Index)
