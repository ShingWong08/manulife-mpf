# manulife-mpf

[English](README.md) · **繁體中文**

每日自動收集「宏利環球精選(強積金)計劃」全部 29 隻成份基金的價格數據。資料來自宏利的公開基金網頁，存成繁體中文檔名的 CSV。

GitHub Actions 每半小時執行一次 `fetch_funds.py`（香港時間每小時 :17 和 :47）。數據有變動就 commit 新檔案，再發佈或更新當日的 Release（`vYYYY.MM.DD`）。

## 有甚麼檔案

每日的 Release 有 32 個檔案：

| 檔案 | 內容 |
| --- | --- |
| `宏利強積金全部檔案.zip` | 下面 31 個 CSV 的壓縮檔 |
| `宏利強積金基金當日總覽.csv` | 29 隻基金的當日總覽：代號、名稱、幣別、資產類別、單位資產淨值、截至日期、每日變動、風險級別、各期回報 |
| `宏利強積金基金投資檔案.csv` | 基金投資檔案：發行日期、發行價、投資目標、管理費 |
| 29 個 `宏利強積金<基金>.csv` | 每隻基金的完整淨值歷史（日期、基金代號、名稱、淨值、狀態） |

同一批檔案亦放在 repo 內：兩個總表在 `data/`，歷史價格在 `data/history/`，原始的基金詳情 JSON 在 `data/details_json/`。

下載請到[最新 Release](https://github.com/ShingWong08/manulife-mpf/releases/latest)。

## 自己執行

需要 Python 3.11 或以上，以及 Google Chrome（或 Chromium）。程式用無介面（headless）模式的 Chrome 讀取每個數據網址，不用另外裝瀏覽器驅動程式。

```
pip install -r requirements.txt
python fetch_funds.py
```

輸出會放在 `data/`。`config.json` 決定抓取甚麼：

| 設定 | 意思 |
| --- | --- |
| `fetch_summary` | 輸出當日總覽 CSV |
| `fetch_history` / `fetch_all_funds_history` | 輸出淨值歷史 CSV |
| `fetch_details` | 儲存基金詳情並輸出投資檔案 CSV |
| `target_funds` | 要抓取的基金代號（`DHK121`、`SHK122` … `SHK150`） |
| `request_delay` | 每次請求之間等待的秒數 |
| `overrideLocale` | 原始數據的語言（`zh_Hant_HK`） |

## 自動化

`.github/workflows/daily-fetch.yml` 會 checkout repo、執行程式、以 `github-actions[bot]` 身分 commit `data/` 的變動，再上傳 Release 檔案。同一時間只會有一次執行。亦可以在 Actions 頁面按 **Run workflow** 手動執行。

## 免責聲明

這是非官方項目，與宏利無關。數據來自宏利公開網站，可能有延遲或錯誤，作任何決定前請以官方網站為準。這裏的內容不構成任何投資建議。
