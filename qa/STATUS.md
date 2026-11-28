# v0.1.0-alpha.3｜遠端安全規則更新

新增 REMOTE_DESKTOP_RULES.md，將原始六條終端操作限制逐條同步到 README、AI_RULES、SKILL；區分從零建模／大幅重建與普通修改。僅文件、版本標記更新，不修改模型、渲染、測試腳本或操作介面。歷史渲染驗收狀態不變；MCP 尚未部署。

# v0.1.0-alpha.2｜環境安裝與預檢文件更新

本次新增 README 安裝清單、AI 自動檢測與安裝協助規則、Playwright 既有套件搜尋與 Chrome/Edge 啟動備援。新增 5 項搜尋測試（全數通過），原有 13 項核心回歸通過。先前遠端實測已找到 npm `_npx` 快取中的 Playwright 1.64.0-alpha，成功啟動 Chrome、WebGL2 綠色像素讀取與 PNG 截圖；不需重裝。此次更新的完整預檢腳本尚未在遠端重跑。未修改模型幾何或介面（僅版本標記）。MCP 未部署、未註冊；以下保留原預覽版歷史驗收紀錄。

## v0.1.0-alpha.1 歷史紀錄

- 原始 `PassengerCarModel.zip`：保留 Three.js r152 和原版介面基礎，未改動原檔。
- Node.js 真實 Three.js 幾何、Raycaster、參數與 GLB/GLTF 匯出：13 項通過；另用 trimesh 重新載入 GLB，5 個網格，實際尺寸 X=1.4m、Y=1.1m、Z=0.6m。
- Chromium / Playwright 邏輯檢查：24 項通過（僅 UI、真實 Three.js 數學、狀態及幾何；renderer 替身，**非 WebGL 渲染驗收**）。
- ChatGPT 內部 Chromium 開啟 file:// 及本地 HTTP 網址均回報 ERR_BLOCKED_BY_ADMINISTRATOR，about:blank WebGL2 探針未建立 context。未改動系統限制。
- Remote Desktop Commander：裝置在線、Node v24.21.0、npm 11.19.0、既有 Chrome / Edge 可用；npx --no-install playwright 顯示目前環境缺少套件。遠端獨立 Chrome Headless WebGL probe 回傳 webgl:true / renderer:WebKit WebGL。未測試完整工具包（目前未完成向遠端傳輸），未安裝套件、未改系統政策。
- 尚待：完整工具包 WebGL screenshot、與實拍照片同視角比較、Windows 實際操作及正式 GitHub Pages 部署。無照片來源的範例桌子與電風扇不可視為照片還原。
- 設計取捨：保留原有 r152 classic script；官方 TransformControls/GLTFExporter 未取得匹配版依賴，故本預覽以 Raycaster、投影軸控制及自製靜態 glTF 匯出器實作；非等比縮放固定局部軸；自訂模型需編寫模組。正式版仍須通過真實渲染驗收。
