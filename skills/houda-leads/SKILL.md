---
name: houda-leads
description: 厚達端子台潛在客戶名單的整套流程（houda-leads repo）：從政府登記檔或國外名單找設備廠、抓官網判產業和產品、依厚達細分表推薦型號、四國合併、和上一期比出本期變化、查台灣登記異動，最後輸出我們的 global_leads.xlsx 和學長的統一格式表。Use when the user asks to 跑名單、更新名單、重新分類、合併四國、出學長的表、厚達給了新的細分表／對應表、查台灣公司改名歇業、本期變化, or mentions houda-leads / 厚達 / 端子台 leads — even without saying "skill".
---

# houda-leads：厚達潛在客戶名單

Repo：`C:\Users\tseng\houda-leads`（GitHub `MarcusTseng0101/houda-leads`）。本機 CLI，`uv run houda-leads <子指令>`。
細節看 repo 的 `README.md`、規格 `PROMPT.md`、進度 `PROGRESS.md`；這份只寫「什麼時候跑哪一步、哪裡會出事」。

## 流程總覽

```
政府登記檔／國外名單 ─► run（連網抓官網）─► out/full_XX/        每國一份
                         │
厚達改了 inputs/*.csv ─► reclassify（只用快取，不連網）─► out/full_XX_re/
                         │
                         ▼
                     merge --history --unified ─► out/global_YYYYMMDD/
                         │   global_leads.xlsx        我們的格式（本期變化、登記異動頁）
                         │   統一格式_公司名單.xlsx     學長的範本＋時間三欄
                     tw-changes（台灣統編每日異動，接著上次查）
```

## 先判斷使用者要的是哪一種

| 使用者說 | 做什麼 |
|---|---|
| 厚達給了新的細分表 xlsx | 第 1 步 import-products → 使用者自己放進 inputs → 第 3 步 reclassify → 第 4 步 merge |
| 對應表改了、規則改了，要重算 | 第 3 步 reclassify → 第 4 步 merge |
| 要看對方網站有沒有變（定期更新） | 第 2 步 run `--max-age 90 --resume` → 第 4 步 merge |
| 新國家／新名單 | 第 2 步 run（超過 500 家要有 `BUDGET_OK`） |
| 台灣公司改名、歇業 | 第 5 步 tw-changes → 第 4 步 merge |
| 只要學長的表 | 第 4 步 merge 加 `--unified` |

## 1. 厚達的細分表 → CSV

```bash
uv run houda-leads import-products --xlsx 產業應用總表_拆分版.xlsx --out out/inputs_new
```

- **agent 不准寫 `inputs/**`**（harness 擋）。交給使用者自己複製並更新檢查碼。使用者的 PowerShell 5 不支援 `&&`，而且直接打 `bash` 會跑到 WSL，所以給這行：

```powershell
cd C:\Users\tseng\houda-leads
& "C:\Program Files\Git\bin\bash.exe" -c "cp out/inputs_new/*.csv inputs/ && cd inputs && sha256sum -b *.csv > SHA256SUMS"
```

- 放進去之前想先看效果：`reclassify --inputs out/inputs_preview --suffix _preview`，`merge` 也加同一個 `--inputs`。

## 2. 跑網站（連網）

```bash
uv run houda-leads run --registry tw --source data/tw/工廠登記.csv --trade data/tw/出進口.csv --out out/full_tw --resume
uv run houda-leads run --registry gb --source data/uk/BasicCompanyData-*.zip --out out/full_gb --resume
uv run houda-leads run --registry jp --source data/jp/Kihonjoho_UTF-8_*.zip --out out/full_jp --resume
uv run houda-leads run --list 國外名單.csv --out out/overseas
```

- 中斷了就加 `--resume` 接著跑。超過 500 家要先有 `BUDGET_OK` 檔（使用者自己建）。
- 長時間的跑用背景執行，看 `progress.jsonl` 的行數報進度。

## 3. 只用快取重算（不連網）

```bash
uv run houda-leads reclassify --runs out/full_tw out/full_gb out/full_jp out/full_fr
```

- 輸出到 `out/full_XX_re/`。四國大約要跑十幾個小時；FR 82 分鐘，TW 最慢。
- **很慢的話先查 Windows Defender**：`data/cache` 有 25 萬個 html 放在同一層，即時掃描讓每個檔第一次開要 0.25 秒。先用 `uvx py-spy dump --pid <pid>` 確認卡在 `fetch.Fetcher.get` 的 `read_text`，再請**使用者自己**把 `data\cache` 加進 Defender 排除，跑完移除。不要自己動 Defender。

## 4. 合併四國、出兩份表

```bash
uv run houda-leads merge --runs out/full_tw_re out/full_gb_re out/full_jp_re out/full_fr_re \
  --out out/global_YYYYMMDD --history data/history --unified templates/公司名單範本.xlsx
```

- `--history` 會存一份快照，下一期拿來比。**試算不要指向 `data/history`**，先複製一份暫存的 history 再指過去，不然試算結果會變成下一期的基準。
- 學長的表：範本的欄位和下拉選單照原樣，多三欄：蒐集日期、網頁抓取日期、本期變化。國外公司放「公司名單（國外）」頁，因為範本的統編欄只收 1～8 碼數字。
- 交件前打開兩份檔，各頁筆數和上一期比一下，差很多要先查原因。

## 5. 台灣登記異動

```bash
uv run houda-leads tw-changes --runs out/full_tw --history data/history   # 從上次查到的隔天接著查
```

只送統編和日期給經濟部商工開放資料 API。停業沒有每日清單，查不到，要跟使用者講。

## 完成的定義

```bash
uv run pytest -q
bash scripts/check.sh --stage final     # exit 0 才算完成
```

`check.sh` 會用 `inputs/SHA256SUMS` 驗 inputs；被擋就回報，**不准改 `check.sh`、`verify_output.py` 讓它通過**。

## 不能做的事

- 不爬 LinkedIn、不寄信。`linkedin` 這個字只能出現在 `fetch.py`、`export.py`；`httpx` 只能在 `fetch.py`。
- `src/` 不寫死產業名或型號，全部從 `inputs/*.csv`、`config.toml` 來。
- 不 commit `data/`、`out/`、`.env`、客戶或代理商名單；不寫 `inputs/**`、`tests/fixtures/`、`.claude/`、`BUDGET_OK`。
- 不 push main、不 force push；使用者說了才 commit／push。
- 背景 session 要使用者決定時，用文字寫「需要你決定：… A（建議）… B …」。

## 已知要人工看的

- 產業誤判會連帶影響產品判斷（例：電機廠被誤判成半導體，接著被當晶片廠排除）。新一期出來先抽查「本期變化」裡的分流改變。
- 分級 A–D、星等規則是暫定的，要學長或業務確認；分數欄先空著。
