# 公開歌單網頁（GitHub Pages）

這個資料夾是一個**零建置、零依賴的純靜態公開歌單網頁**，專門給觀眾 24 小時瀏覽你的歌單、依語言搜尋篩選，並點擊任一首歌**一鍵複製歌名**貼到聊天室。

- `index.html`：獨立網頁（內含響應式深色介面，手機與電腦皆適用）。
- `songs.json`：純文字歌單資料（由主控制台按「同步歌單」自動產出，**不含任何音檔或本機路徑**）。

---

## 如何免費部署到 GitHub Pages

1. 在 GitHub 建立一個公開 Repository（例如 `my-songlist`）。
2. 將本專案（或只將 `public-songlist/` 內的 `index.html` 與 `songs.json`）推送到該 Repository。
   - **注意**：本專案根目錄的 `.gitignore` 已排除 `data/`，音檔與 AI 模型不會被推上去。
3. 進入 GitHub Repository 的 **Settings → Pages**：
   - Source 選擇 **Deploy from a branch**。
   - Branch 選 `main`，資料夾選 `/ (root)`（若推整個專案則打開 `https://<你的帳號>.github.io/<repo名稱>/public-songlist/`；若只放 `public-songlist/` 內容在根目錄則直接是 `https://<你的帳號>.github.io/<repo名稱>/`）。
4. 之後每次在主控制台增減歌曲，按頂部 **「同步歌單」** 即可自動更新 `songs.json`（並於已設好 Git Remote 時自動推送）。

---

## 自訂標題與配色

直接編輯 `index.html` 最上方即可：
- 網頁標題：修改 `<title>` 與 `<h1>🎤 歌回歌單</h1>`。
- 主色調：修改 `:root` 裡的 `--accent: #8b5cf6;` 成你的代表色。
