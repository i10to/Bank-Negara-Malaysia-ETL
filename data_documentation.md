# BNM Data Documentation

## Source

- **Dataset:** Daily Exchange Rates (1700), published by Bank Negara Malaysia (BNM) on Malaysia's open data portal. On the site it's under Financial Markets > Foreign Exchange.
- **Page:** https://data.gov.my/data-catalogue/exchangerates_daily_1700
- **API endpoint:** `https://api.data.gov.my/data-catalogue?id=exchangerates_daily_1700`. No API key or special header is needed.
- **Coverage:** business days from 2003-05-02 to the latest available date (2026-12-04 when last checked).
- **Update frequency:** once per business day. There are no rows for weekends or Malaysian public holidays.

**TL;DR:** the value of 27 foreign currencies in Malaysian Ringgit (MYR), recorded at 5:00pm each business day.

## Structure

Each row is **one date and one rate type**, so every business day has 3 rows (buying, middle, selling). Each currency is its own column. The data is in "wide" format, which will need reshaping in the transform step.

The data has 29 columns:

### 1. `date` (string, `yyyy-mm-dd`)

The business day the rates apply to. The rates are fixed by BNM at 5:00pm (17:00) Malaysia time, which is where "1700" in the dataset name comes from.

### 2. `rate_type` (string)

There are 3 possible values. Buying and selling are from the **bank's point of view**:

| Value | Meaning | Example (USD, 2026-12-02) |
|---|---|---|
| `buying` | The rate at which the bank buys the foreign currency from you. You hand over 1 USD and receive this many ringgit. | 4.1610 |
| `selling` | The rate at which the bank sells the foreign currency to you. You pay this many ringgit to receive 1 USD. | 4.1660 |
| `middle` | The midpoint between buying and selling. Use this one for analysis and trends. | 4.1635 |

`buying` is always the lowest and `selling` the highest. The gap between them (the spread) is the bank's margin.

### 3. Currency columns (float, 27 columns)

The value is **how many ringgit 1 unit of the foreign currency is worth**.

| Column | Currency |
|---|---|
| `aed` | UAE Dirham |
| `aud` | Australian Dollar |
| `bnd` | Brunei Dollar |
| `cad` | Canadian Dollar |
| `chf` | Swiss Franc |
| `cny` | Chinese Yuan |
| `egp` | Egyptian Pound |
| `eur` | Euro |
| `gbp` | British Pound |
| `hkd` | Hong Kong Dollar |
| `idr` | Indonesian Rupiah |
| `inr` | Indian Rupee |
| `jpy` | Japanese Yen |
| `khr` | Cambodian Riel |
| `krw` | South Korean Won |
| `mmk` | Myanmar Kyat |
| `npr` | Nepalese Rupee |
| `nzd` | New Zealand Dollar |
| `php` | Philippine Peso |
| `pkr` | Pakistani Rupee |
| `sar` | Saudi Riyal |
| `sgd` | Singapore Dollar |
| `thb` | Thai Baht |
| `twd` | New Taiwan Dollar |
| `usd` | US Dollar |
| `vnd` | Vietnamese Dong |
| `xdr` | Special Drawing Rights (IMF). This isn't a country's currency. It's a reserve asset created by the International Monetary Fund and valued against a basket of major currencies. |

**How to read a change in value:**
- **Value goes up**: the ringgit has **depreciated** (got weaker) against that currency, because 1 unit of it now costs more ringgit.
- **Value goes down**: the ringgit has **appreciated** (got stronger).

For example, USD went from 3.80 (2003-05-02) to about 4.16 (2026-12-02), so the ringgit is weaker against the US dollar than it was in 2003.

Some currencies are tiny per unit (for example `idr` ≈ 0.000226 and `vnd` ≈ 0.000159), so keep full decimal precision and don't round them.

## Data quality notes

- **`xdr` is only filled on `middle` rows.** It's null on `buying` and `selling` rows.
- **Not every currency exists for the whole history.** In 2003, `aed`, `aud`, `cad`, `cny`, `egp`, `inr`, `krw`, `mmk`, `npr`, `nzd` and `pkr` are null. They were added to the dataset later. Nulls in early years mean "not published yet", not missing data.
- **No weekend or holiday rows.** If you ask the API for a date with no data, it returns the next available date. If nothing is available after it, it returns an empty list (`[]`).
- **Lag:** the newest row is usually one or two business days behind today.

## References

- Dataset: https://data.gov.my/data-catalogue/exchangerates_daily_1700
- API documentation: https://developer.data.gov.my/
- Special Drawing Rights: https://www.imf.org/en/Topics/special-drawing-right
- Currency appreciation and depreciation: https://en.wikipedia.org/wiki/Currency_appreciation_and_depreciation
