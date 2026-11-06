# 程式設計（期中）知識庫與複習指南

歡迎來到「**程式設計（期中）知識庫**」。本知識庫依據 [LLM-Wiki 知識演進架構](Index) 進行編排，將原始程式碼（`raw/`）、數值計算、工程數學原理與視覺化圖表深度整合，提供結構化且互相關聯的持久性筆記。

---

## 快速導覽

| 專題類別 | 頁面連結 | 說明 |
| :--- | :--- | :--- |
| **課程演練** | [W03 基礎與繪圖精解](W03-Foundations) | 涵蓋 W03 程式碼、公式推導與 9 組圖表解析 |
| **核心技術** | [NumPy 數值運算完全手冊](NumPy-Basics) | 陣列生成、網格計算、遮罩陣列與三角轉換 |
| **視覺化指南** | [Matplotlib 科學繪圖實戰](Matplotlib-Guide) | 折線、子圖、等高線流線圖與幾何圖元繪製 |
| **工程數學應用** | [工程數學與物理流場計算](Engineering-Computation) | 圓柱繞流流線函數、阻尼震盪波與週期氣候模型 |
| **知識檢索** | [知識與語法總索引 (Index)](Index) | 依函數、語法、模型與公式分類的快速查閱表 |
| **維護日誌** | [知識庫演進日誌 (Log)](Log) | 記錄知識庫的建置與素材吸收軌跡 |

---

## 架構說明

本知識庫遵循三層架構設計：

```text
[Raw Sources (原始素材)] ───► [LLM 知識編譯與維護] ───► [Wiki 知識庫 (持久化層)]
- main.py (程式腳本)                                   - 核心概念專題 (NumPy / Matplotlib)
- main.ipynb (含 9 組圖表)                             - 週次演練精解 (W03)
- progress.json (作業紀錄)                             - 結構索引 (Index) 與演進日誌 (Log)
```

1. **原始來源層（Raw Sources）**：存放於 `raw/`，作為不可變的原始真相來源（Immutable Single Source of Truth）。
2. **知識編譯層（The Wiki）**：提煉核心知識，補足數學推導與視覺化範例，建立雙向交叉參照（Cross-referencing）。
3. **維護與索引層（The Schema & Index）**：透過 `Index.md` 與 `Log.md` 維繫知識庫的健康度與擴充性。

---

## 核心圖表精選

以下為本週次重點數值實驗之視覺化成果預覽（完整解說請見 [W03 基礎與繪圖精解](W03-Foundations)）：

| 圓柱繞流流線圖 (Streamlines) | 阻尼衰減震盪波 (Damped Oscillation) | 多項式方程式與實根標記 |
| :---: | :---: | :---: |
| ![流線圖](assets/w03_09_cylinder_streamlines.png) | ![阻尼震盪](assets/w03_08_damped_oscillation.png) | ![多項式根](assets/w03_06_polynomial_roots.png) |
