# manulife-mpf

**English** · [繁體中文](README_zh_Hant.md)

Daily price data for all 29 constituent funds of the Manulife Global Select (MPF) Scheme in Hong Kong, fetched from Manulife's public fund pages and saved as CSV files with Traditional Chinese names.

A GitHub Actions workflow runs `fetch_funds.py` every half hour (at :17 and :47, Hong Kong time). When the data changes it commits the new files, then publishes or updates that day's release (`vYYYY.MM.DD`).

## What you get

Each daily release has 32 files:

| File | Contents |
| --- | --- |
| `宏利強積金全部檔案.zip` | All 31 CSV files below in one archive |
| `宏利強積金基金當日總覽.csv` | Today's summary for all 29 funds: code, name, currency, asset class, NAV, as-of date, daily change, risk level and period returns |
| `宏利強積金基金投資檔案.csv` | Fund profiles: launch date, launch price, investment objective, management fees |
| 29 × `宏利強積金<fund>.csv` | Full NAV history of each fund (date, fund code, name, NAV, status) |

The same files are kept in the repository: the two summaries in `data/`, the histories in `data/history/` and the raw fund detail JSON in `data/details_json/`.

To download, open the [latest release](https://github.com/ShingWong08/manulife-mpf/releases/latest).

## Run it yourself

You need Python 3.11 or later and Google Chrome (or Chromium). The script runs Chrome headless to load each data URL, so no browser driver is needed.

```
pip install -r requirements.txt
python fetch_funds.py
```

The output goes to `data/`. `config.json` controls what is fetched:

| Key | Meaning |
| --- | --- |
| `fetch_summary` | Write the daily summary CSV |
| `fetch_history` / `fetch_all_funds_history` | Write the NAV history CSVs |
| `fetch_details` | Save fund details and write the profile CSV |
| `target_funds` | Fund codes to fetch (`DHK121`, `SHK122` … `SHK150`) |
| `request_delay` | Seconds to wait between requests |
| `overrideLocale` | Language of the source data (`zh_Hant_HK`) |

## Automation

`.github/workflows/daily-fetch.yml` checks out the repository, runs the script, commits any change in `data/` as `github-actions[bot]`, and uploads the release assets. Only one run happens at a time. You can also start it by hand from the Actions tab with **Run workflow**.

## Disclaimer

This is an unofficial project and is not affiliated with Manulife. The data comes from Manulife's public website and may be late or wrong; check the official site before making any decision. Nothing here is investment advice.
