# Korean Equity Data Pipeline

This Python project builds a MySQL database of KOSPI and KOSDAQ stocks for company-level financial analysis. It collects stock and sector information, up to five years of daily price history per run, and annual and quarterly financial statements.

The final script calculates four valuation multiples (PER, PBR, PCR, and PSR) and dividend yield (DY) for common stocks in the latest market snapshot. Each row in `kor_value` records one indicator for one stock on a given snapshot date.

## Data flow

| Stage | Python script | Data sources | Output tables |
| --- | --- | --- | --- |
| 1 | [Stock universe and sectors](./Building_an_ETL_Data_Pipeline_for_Korean_Listed_Stocks.py) | KRX Excel files, Naver Finance, WISEindex | `kor_ticker`, `kor_sector` |
| 2 | [Prices and financial statements](./Korean_Equity_Price_FS_ETL.py) | `kor_ticker`, Naver Finance, FnGuide | `kor_price`, `kor_fs` |
| 3 | [Valuation indicators](./Generate_Value_Factors.py) | `kor_ticker`, `kor_fs` | `kor_value` |

### 1. Stock universe and sectors

The first script combines the KOSPI and KOSDAQ industry classification files from the Korea Exchange (KRX). It then joins them to the KRX valuation file by stock code. An outer join retains securities that appear in only one source.

To compare stock names across files, the script trims whitespace and removes parenthetical annotations such as `(락)` from the valuation file. It uses name patterns, stock code suffixes, and differences between the two name lists to classify securities as SPACs, preferred shares, REITs, other securities, or common stocks.

The script also collects WICS sector membership from WISEindex. It assigns the same business date from Naver Finance to both `kor_ticker` and `kor_sector`.

### 2. Prices and financial statements

The second script selects common stocks from the latest `kor_ticker` snapshot.

- **Naver Finance.** The script specifies the stock code and date range in a single HTTP GET request to retrieve daily open, high, low, close, and volume data for a five-year window ending on the run date. It relies on Naver's price adjustments to limit return distortions from stock splits and reverse splits. The pipeline does not independently verify those adjustments.
- **FnGuide.** The financial statements use a consistent layout with accounts in rows and reporting periods in columns. This makes the extraction code easier to maintain and lets pandas read the tables directly without browser automation. The script filters annual columns by each company's fiscal year-end month and reshapes the data into long format. Each row in `kor_fs` holds one account value for a stock, period end, and reporting frequency (`y` for annual or `q` for quarterly).

### 3. Valuation indicators

The script takes market capitalization, closing price, and dividends per share from `kor_ticker`. It converts market capitalization from won to units of KRW 100 million to match the quarterly figures in `kor_fs`.

Quarterly figures allow the multiples to reflect new results between annual reports. The script estimates trailing twelve-month (TTM) totals by summing the latest four observations for each flow account. Equity is a balance measured at a point in time, so the script averages four quarter-end balances for PBR.

| Indicator | Calculation |
| --- | --- |
| PER | Market capitalization / TTM net income |
| PBR | Market capitalization / average equity over four quarter-ends |
| PCR | Market capitalization / TTM operating cash flow |
| PSR | Market capitalization / TTM revenue |
| DY | Dividend per share / closing price |

**Rounding and missing values**

- The script rounds all five indicators to four decimal places and retains negative multiples.
- Missing or infinite results become SQL `NULL`. For example, three quarterly observations produce a null multiple. If an account has no observations at all, the script produces no row for that multiple.
- DY is stored as a decimal (`0.025` = 2.5%). The script excludes DY rows that round to zero.

All five tables use MySQL upserts to update rows with matching primary keys. The final script writes the multiples and DY in a single transaction and rolls back both batches if either write fails.

## Interpretation and limitations

- **Look-ahead bias.** The date in `kor_value` comes from the stock snapshot. The script selects the latest observations for each account without checking whether the reporting period ended or the results were published by that date. For example, a December snapshot can include results for the following March if those figures are already in `kor_fs` when the script runs.
- **Quarterly coverage.** The rolling window counts four observations per stock and account. A missing quarter can make the window span more than 12 months. Different accounts can also have different end dates.
- **Survivorship bias.** The script requests historical prices for the latest common-stock universe. A backtest using that universe may omit companies that delisted during the study period.

## Running locally

### 1. Prepare Python and MySQL

Use **MySQL 8.0.19 or later**. The upserts rely on [row aliases in `INSERT ... ON DUPLICATE KEY UPDATE`](https://dev.mysql.com/doc/refman/8.0/en/insert-on-duplicate.html), written as `VALUES (...) AS new`.

Install the Python dependencies.

```bash
python -m pip install pandas numpy requests beautifulsoup4 lxml openpyxl python-dateutil python-dotenv SQLAlchemy PyMySQL tqdm
```

Run the SQL files in order to create `stock_db` and its tables.

1. [Stocks and sectors](./Building_an_ETL_Data_Pipeline_for_Korean_Listed_Stocks.sql)
2. [Prices and financial statements](./Korean_Equity_Price_FS_ETL.sql) — before running this file, add a semicolon after the closing parenthesis of `CREATE TABLE kor_fs`.
3. [Valuation indicators](./Generate_Value_Factors.sql)

Create a local `.env` file and update `dotenv_path` in all three scripts to point to it.

```dotenv
DB_USER=your_user
DB_PASSWORD=your_password
DB_HOST=localhost
DB_PORT=3306
DB_NAME=stock_db
```

Only the SQLAlchemy reads use `DB_PORT` as written. If your MySQL server uses a nondefault port, also pass `port=int(DB_PORT)` to each `pymysql.connect()` call.

### 2. Prepare the KRX files

Download the three KRX Excel files for the same business date. Verify that the date matches `biz_day` from Naver Finance, which the first script assigns to every row.

- `코스피_업종분류현황.xlsx`
- `코스닥_업종분류현황.xlsx`
- `PER,PBR,배당수익률(개별종목).xlsx`

In the first script, update the three `pd.read_excel()` paths and check the worksheet names (`Sheet1` by default). Comment out the legacy KRX download block from `gen_otp_url` through `sector_stk.head()`. It runs before the Excel imports and can fail when KRX requires login.

### 3. Run the scripts in order

```bash
python Building_an_ETL_Data_Pipeline_for_Korean_Listed_Stocks.py
python Korean_Equity_Price_FS_ETL.py
python Generate_Value_Factors.py
```

Use the following query to inspect the indicators stored for Samsung Electronics.

```sql
SELECT 기준일, 지표, 값
FROM stock_db.kor_value
WHERE 종목코드 = '005930'
ORDER BY 기준일 DESC, 지표;
```
