#BNM Data Documentation

BNM contains multiple datasets that can accessed using their APIs (source : https://data.gov.my/data-catalogue)
specifically the 'Daily Exchange Rates (1700)' that one can get from finding 'Daily Exchange Rates (1700)' under 'Foreign Exchange' from 'Financial Markets'(source : https://data.gov.my/data-catalogue/exchangerates_daily_1700?rate_type=buying&visual=table)

TLDR: An exchange of Malaysian Ringgit with other currencies. 

The link showed daily exchange rates of Malaysian Ringgit with 27 other currencies tracked from December Last year (2025-12-03)
Until the recent date (2026-12-03). The data consists of 29 variables explained below:

1. date (yyyy/mm/dd):
   The date of the exchange being conducted ?
   
2. rate_type (string) : What they do with their Ringgits, that consists of 3 values
   - Buying, buying Ringgit using foreign currency
   - Selling, selling Ringgit using foreign currency
   - Midpoint, the midpoint of both
  
3. currency_code (float):
   This variable consisting of 27 country codes with their rate of exchange against Ringgit, higher value indicates
   depreciation, lower values indicate an appreciation<br><br>
   Depreciation: Currency depreciation is the loss of value of a country's currency with respect to one or more foreign reference currencies
   source (https://en.wikipedia.org/wiki/Currency_appreciation_and_depreciation)<br><br>
   Appreciation: Currency appreciation in the same context is an increase in the value of the currency. Short-term changes in the value of a currency are reflected in changes in the exchange rate.
   source (https://en.wikipedia.org/wiki/Currency_appreciation_and_depreciation)
   

Reference:
https://data.gov.my/data-catalogue/exchangerates_daily_1700?rate_type=buying&visual=table
https://en.wikipedia.org/wiki/Currency_appreciation_and_depreciation
   
