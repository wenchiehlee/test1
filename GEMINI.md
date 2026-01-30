# Project Context: 我的個人部落格 (test1)

## 專案概述
這是一個使用 **MkDocs** 搭配 **Material for MkDocs** 主題建立的靜態部落格網站。

## 主要技術
*   **MkDocs**: 靜態網站產生器。
*   **Material for MkDocs**: 現代化的 UI 主題，並啟用了部落格 (Blog) 外掛。
*   **GitHub Actions**: 用於自動化部署至 GitHub Pages。

## 常用指令
*   **本地預覽**: `mkdocs serve` (在瀏覽器開啟 http://127.0.0.1:8000)
*   **手動構建**: `mkdocs build`
*   **手動部署**: `mkdocs gh-deploy`

## 專案結構
*   `mkdocs.yml`: 網站設定檔。
*   `docs/`: 存放 Markdown 內容。
    *   `index.md`: 網站首頁。
    *   `blog/posts/`: 存放所有部落格文章。
*   `.github/workflows/deploy.yml`: 自動化部署流程。

## 撰寫建議
*   新文章請存放在 `docs/blog/posts/` 資料夾下。
*   檔名建議使用 `YYYY-MM-DD-title.md` 格式。
*   文章開頭需包含 YAML 前言 (Front Matter)，例如：
    ```yaml
    ---
    date: 2026-01-30
    ---
    ```