# muse-slides-skill

把「Muse 個人 AI Agent：你的專屬數位分身」31 頁紅焰教學 HTML 簡報網站的完整規格與素材，打包成一個可重複使用的 Skill。把這份 Skill 交給 AI，就能重建出目前上線的簡報網站。

正式網址：https://moodlela914.github.io/muse-ai-agent-slides/

## 裡面有什麼

- `SKILL.md`：Skill 指令（專案定位、31 頁架構、設計與字級標準、互動規格、素材規則、發布流程）
- `references/complete-prompt.md`：完整提示詞原樣，執行的主要依據
- `references/presenter.md`：講者資料（第 2 頁講者自我介紹用）
- `assets/speaker-hongyan.png`：講者照片
- `assets/01-*.png` 至 `assets/13-*.png`：13 張真實介面截圖
- `assets/1.mp3`：第 19 頁精華語音（約 42 秒）
- `assets/*.pdf`：第 20–22 頁三份成果檔（植物構造備課包、校外教學行前檢查清單、分數加減分層練習）
- `template/index.html`：目前上線版本的參考範本（約 5.9 MB），對照用

## 怎麼安裝

1. 解壓縮 ZIP 檔，得到 `muse-slides-skill/` 資料夾
2. 把整個資料夾放到你的 skills 目錄（例如 `~/workspace/custom-skills/`）
3. 使用時請 AI 讀取 `SKILL.md`，並先讀完 `references/complete-prompt.md` 再開始製作

## 注意

- 重建時必須先有自訂 Skill「redflame-teaching-html-slides」與「impeccable」才能依規格製作與優化
- 發布到 GitHub 前，必須先跟使用者確認 repo 名稱與可見性；發布後只給正式網頁網址
- 完整規格、驗收清單與禁止事項以 `references/complete-prompt.md` 為準
