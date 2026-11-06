# 知識庫演進日誌 (Log)

本文件依據 [LLM-Wiki 方法論](Index) 採用時間倒序（最新在上）之純文字紀錄，記載知識庫所有素材吸收（Ingest）、重構、查詢（Query）與健康檢查（Lint）歷程。

---

## [2026-11-06] ingest | W03 基礎與繪圖原始素材導入與結構化編譯

* **素材來源**：
  * `raw/W03/main.py`（原始 Python 演練腳本）
  * `raw/W03/main.ipynb`（Jupyter Notebook，含執行結果與 9 張視覺化輸出）
  * `raw/W03/progress.json`（離線作業簽章紀錄）
* **執行作業**：
  1. **圖片無損萃取**：從 `main.ipynb` 中萃取 9 組 Matplotlib Base64 PNG 圖片，匯出至 `wiki/assets/` 目錄並賦予具語意之檔名（`w03_01` 至 `w03_09`）。
  2. **架構建立**：
     * 建立首頁 `Home.md` 作為知識庫導讀入口。
     * 建立 GitHub Wiki 專用側邊欄 `_Sidebar.md`，支援全站快速導航。
     * 建立內容導向索引表 `Index.md`，彙整函數、模型與圖表之雙向交叉鏈結。
     * 建立維護歷程日誌 `Log.md`。
  3. **週次專題編譯**：
     * 建立 `W03-Foundations.md`：詳盡解構數值格式化、陣列生成、三次多項式繪圖、城市氣溫比較、衰減波形與二維流體繞流流線圖。
  4. **核心概念專題編譯**：
     * 建立 `NumPy-Basics.md`：深入解析 `arange`、`linspace`、`meshgrid`、`arctan2` 與 `masked_where`。
     * 建立 `Matplotlib-Guide.md`：彙整二維曲線、子圖配置、等高線純量場與幾何圖元繪製技術。
     * 建立 `Engineering-Computation.md`：詳解圓柱繞流流線函數、理想流體無旋條件與阻尼震盪物理模型。
* **驗證檢查**：
  * 確認所有 Markdown 內部連結與 `assets/*.png` 相對圖片路徑無效鏈結（Broken links）為零。
  * `raw/` 內所有檔案維持唯讀原狀，無修改與刪除。
