# CIF Charge 3D Visualizer

A serverless, 100% client-side interactive 3D visualizer for crystal structures (CIF files) and partial atomic charge distributions. 

這是一個**完全獨立、免伺服器**的網頁端晶體結構（CIF 格式）與局部電荷分布 3D 交互式視覺化與分析工具。

---

## 🚀 Live Demo / 線上展示
You can deploy this repository instantly via **GitHub Pages** (simply enable GitHub Pages in your repository settings pointing to `index.html` at the root).

本專案支援一鍵部署於 **GitHub Pages**。啟用後，任何瀏覽器都可直接在線載入 CIF 檔案並進行 3D 可視化分析，完全無須下載安裝。

---

## 🌟 Key Features / 核心特色

* **Standard CIF Parsing & Auto Charge Detection (自動偵測電荷)**: Parses any standard CIF structure and automatically scans for partial charge properties (`_atom_site_charge`).
* **CPK & Charge Coloring (兩種著色模式)**: 
  * If charges are found: Colors atoms dynamically using a Red-White-Blue gradient (Blue: positive, Red: negative) and renders customizable **electron clouds** (VDW, SAS, or SES surface maps) with adjustable opacity.
  * If no charges: Automatically renders structures using standard Jmol CPK element colors.
* **Dual Synchronized Comparison Mode (雙視窗連動對比)**: Displays side-by-side viewports comparing the original structure against the predicted/calculated charge density structure, with fully synchronized camera rotations and scales.
* **Single Mode (單結構模式)**: Provides a focused full-width panel titled `"可視化結構圖"` for detailed structural analysis of a single crystal.
* **Camera Reset (重置視角)**: Restores rotation, translation, and zoom levels back to the default center-fit orientation at the click of a button.
* **Interactive Stats & Charting (統計與分佈圖表)**: Dynamically calculates net charge, electrophilic/nucleophilic sites, and plots a live charge distribution histogram using Chart.js.

---

## 📁 File Structure / 檔案結構

* `index.html` - The standalone HTML application containing all frontend code and bundled preloaded test crystal structures (e.g. Cu-BTC, UiO-66, IRMOF-1).
* `run.bat` - A Windows shortcut script to instantly open `index.html` in your default browser.
* `README.md` - Documentation.
* `test/` - A directory containing sample CIF files for testing.

---

## 🧪 Test Files / 測試檔案
We have provided sample CIF files in the `test/` directory for testing the import functionality:
* `Cu-BTC_111.cif`, `IRMOF-1.cif`, `UiO-66_111.cif`: Original structures without charge density.
* `Cu-BTC_111_pacman.cif`, `IRMOF-1_pacman.cif`, `UiO-66_111_pacman.cif`: Structures containing PACMAN predicted atomic charges.
* `bto-e+N12+N112+E212+E6.cif`: A neutral structure containing no atomic charge data (used to test the auto-disabled electron cloud feature).

我們在 `test/` 目錄中提供了一些範例 CIF 檔案，方便您測試網頁的匯入功能：
* `Cu-BTC_111.cif`、`IRMOF-1.cif`、`UiO-66_111.cif`：未含電荷資料的原始結構檔案。
* `Cu-BTC_111_pacman.cif`、`IRMOF-1_pacman.cif`、`UiO-66_111_pacman.cif`：含有 PACMAN 預測局部電荷的結構檔案。
* `bto-e+N12+N112+E212+E6.cif`：完全不含電荷資料的結構檔案（可用於測試自動關閉電子雲與圖例的功能）。

---

## 💻 Quick Start / 快速啟動

### Windows:
Double-click **`run.bat`** to open the visualizer directly in your default web browser (Chrome, Edge, Firefox, etc.).

在 Windows 環境下，直接**按兩下執行 `run.bat`**，系統會自動在您預設的網頁瀏覽器中開啟 `index.html`。

### Other OS:
Open **`index.html`** directly using any web browser.

在其他作業系統（macOS, Linux）下，直接在瀏覽器中開啟 **`index.html`** 即可運行。

---

## 💡 Acknowledgment / 誌謝與參考

This tool is heavily tested with partial atomic charge predictions from **PACMAN** (Partial Atomic Charge Predictor for Nanoporous Materials based on Crystal Graph Convolution Networks), published by the Chung Research Group under the **MIT License**.

本工具特別針對 **PACMAN** 模型所預測的局部電荷 CIF 檔案進行了完整測試與優化。特此致謝 Chung 團隊的開源模型與資料。
