# AI 自主學習航圖（Learning Route）

一頁式、單檔、零相依的個人學習路徑儀表板。開瀏覽器就能用，手機優先。

**線上版**：`https://<你的帳號>.github.io/<repo 名>/`

---

## 它做什麼（白話）

我把「要學會獨力建構現代 AI 系統（Agent／RAG／部署）」這件事，拆成五站，
每站標明教材、費用、時數、要交出什麼。這頁把五站畫成一條路，
我勾掉一門課，進度條就往前跑，並且會算出「還剩幾週」。

每一站底下有一顆「複製 5P 日誌」按鈕——按下去，
當天的學習日誌格式（Progress／Proof／Problems／Plans／Principle）就進剪貼簿，
貼進 `學習日誌.md` 填完即可。**寫日誌的摩擦力被降到一次點擊。**

## 為什麼有用

1. **對抗「看完了＝學會了」**：每站的完成訊號是交出可運行的東西，不是看完影片。
2. **對抗「規劃漂移」**：路徑寫死在頁面上，想加東西時會先看見它會擠掉什麼。
3. **它自己是教材**：這頁的 5P 格式，就是後面站②要做的 MCP tool schema、
   站③要餵進向量庫的 RAG 語料。寫日誌不是額外工作，是課程作業的前置。

## 技術

- 單一 `index.html`，**無 build step、無外部相依、無框架**。
- 進度儲存三層降級：Cowork 儲存 → `localStorage` → 記憶體（僅本次有效）。
  頁首會直接顯示目前落在哪一層。
- 剪貼簿三層降級：`navigator.clipboard` → `execCommand('copy')` → `prompt()`。
  最後一層是為了 LINE／FB／IG 內建瀏覽器——它們常擋剪貼簿 API。
- 視覺採「值得被看見」設計系統：場景圖與符號優先，長文字收在「說明」。
  圖都是頁面內的 SVG，沒有外部圖檔；一站的課程全勾完，頁首那一格就會點亮。
- 「重設」要按兩次，避免誤觸清空進度。
- RWD 下限 375px（iPhone 13 mini）；觸控目標 ≥44px；支援 `prefers-reduced-motion` 與瀏海安全區。

## 部署

GitHub Pages，全程瀏覽器內完成，不需本機環境：

1. 建 Public repo
2. Add file → Upload files → 拖進 `index.html` 與 `README.md`
3. Settings → Pages → Source 選 `main` / `root` → Save
4. 等 1–2 分鐘，網址生效

---

*站②｜做中學交付：GitHub 專案 ✅　白話說明 ✅　證書 ⬜*
