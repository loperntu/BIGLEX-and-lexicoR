lexicoR
=======

這個套件是用來方便擷取與分析 BIGLEX 資料庫。

## Demo：中文聯想詞遊戲（Semantris 簡化版）

已新增一個純前端、可直接開啟的中文聯想詞小遊戲：

- 遊戲檔案：`demo/semantris_zh.html`
- Web 入口頁：`index.html`（可內嵌遊戲）
- 玩法重點：
  - 手機版採「下落詞塊」節奏（欄位較少、速度較慢）
  - 玩家分數會寫入 `localStorage` 排行榜
  - 優先讀取 BIGLEX 資料 (`data/BL_Emotion.csv`) 自動產生關聯詞

### 本機玩（Web）

在專案根目錄執行：

```bash
python3 -m http.server 8000
```

然後開啟：`http://localhost:8000`

> 建議使用本機伺服器啟動（不要直接用 `file://`），這樣瀏覽器才能正確讀取 `data/BL_Emotion.csv`。

### 線上玩（GitHub Pages）

已加入 GitHub Pages workflow：`.github/workflows/deploy-pages.yml`。

推送到預設分支後，啟用 Pages 即可用瀏覽器直接遊玩。
