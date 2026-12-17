# 韓文發音練習工具

單頁網頁，點字即用瀏覽器 ko-KR 語音朗讀。部署目標：GitHub Pages（hadolh.github.io）。

## 檔案
- `index.html`：合併成品（部署用）。分頁：母音／子音／發音規則／自由練習／📚 單字練習。
- `src/phonics-chart.html`：字母與規則（淺色主題）。
- `src/vocab-tool.html`：單字練習（深色主題），章節資料在 `chapters` 陣列。
- `reference/`：A4 發音總表（JPG／PDF）。

## 合併方式
`index.html` 以 `src/phonics-chart.html` 為底，新增「單字練習」分頁；單字工具放進 Shadow DOM 隔離樣式，
其 script 包在 IIFE 內，`document` 以代理物件指向 shadowRoot；`voiceschanged` 改用 addEventListener 以免覆蓋母工具。
修改單字請改 `src/vocab-tool.html` 後重新合併，不要直接改 `index.html` 內的單字資料。

## 待辦
- 單字目前涵蓋 Ch4～Ch10（P.139 為止）與追星筆記（이특 4 句）。之後學到的內容繼續補。
- 偶像發文句子（희철 等）尚未加入。
- 部署到 GitHub Pages，Notion 以 /embed 嵌入（Notion 無法直接內嵌本機 HTML）。

## 部署（GitHub Pages）
1. 建立 repo（例如 `korean-practice`），推送本資料夾。
2. Settings → Pages → Branch: main / root。
3. 網址：https://hadolh.github.io/korean-practice/
4. iPad：Safari 開啟 → 分享 → 加入主畫面。

## 注意
- 需 Chrome／Safari 且裝置有 ko-KR 語音。
- 單字筆記以使用者原文為準；有疑似抄錯的字（큰씨、감짝、욕、숙）已略過，待確認。
