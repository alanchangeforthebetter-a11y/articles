# 每日吸取新知

簡單易讀的文青風 GitHub Pages 網站（Jekyll）。首頁會自動列出 `articles/` 裡所有文章，依日期由新到舊排序，並支援主題篩選與搜尋，不必手動更新目錄。

## 上線（只需做一次）

1. 在 GitHub 建立一個新的 repository（例如 `daily-knowledge`，公開）。
2. 把本資料夾的全部內容上傳到該 repository 的根目錄。
3. 到 repository 的 **Settings → Pages**，Source 選 **Deploy from a branch**，Branch 選 `main` / `(root)`，按 Save。
4. 等一兩分鐘，網址會是 `https://<你的帳號>.github.io/daily-knowledge/`。

## 新增文章（自動更新）

只要把新的 Markdown 檔放進 `articles/` 資料夾並 push（或在 GitHub 網頁上 Add file → Upload files 拖進去），GitHub Pages 就會自動重新建置，首頁列表與文章頁都會自動出現，不需要改任何目錄檔。

檔名格式：`YYYY-MM-DD-english-slug.md`，開頭需有 front matter，至少包含：

```yaml
---
title: "文章標題"
date: 2026-12-24
topic: "自我提升"
description: "一句話摘要，會顯示在首頁列表。"
tags: [自我提升, TED]
source_title: "演講標題"
source_speaker: "講者"
source_url: "https://..."
---
```

## 關於「放雲端硬碟自動更新」

GitHub Pages 只會讀 repository 裡的檔案，不會直接讀 Google Drive／Dropbox 等雲端硬碟。最接近、也最穩定的做法是把 GitHub repository 本身當成文章的雲端資料夾：新文章一進 `articles/`，網站就自動更新。

若一定要以雲端硬碟為來源，需要再加一層同步（例如 GitHub Actions 排程從雲端硬碟抓檔，或連接 GitHub 後由毛毛每天把新文章直接 push 進 repo），可再討論設定。
