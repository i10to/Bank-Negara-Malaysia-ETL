#BNM Data Documentation

BNM contains multiple datasets that can accessed using their APIs (source : https://data.gov.my/data-catalogue)
specifically the 'Daily Exchange Rates (1700)' that one can get from finding 'Daily Exchange Rates (1700)' under 'Foreign Exchange' from 'Financial Markets'(source : https://data.gov.my/data-catalogue/exchangerates_daily_1700?rate_type=buying&visual=table)

TLDR: An exchange of Malaysian Ringgit with other currencies. 

The link showed daily exchange rates of Malaysian Ringgit with 27 other currencies tracked from December Last year (2025-12-03)
Until the recent date (2026-12-03). The data consists of 29 variables explained below:

1. date (yyyy-mm-dd):
   The date of the exchange being conducted ?
   
2. rate_type (string) : What they do with their Ringgits, that consists of 3 values
   - Buying, buying Ringgit using foreign currency
   - Selling, selling Ringgit using foreign currency
   - Middle, the midpoint of both
  
3. 27 currency code (float):
   There are 27 variables of country codes, from:
   1. aed
   2. aud
   3. bnd
   4. cad
   5. chf
   6. cny
   7. egp
   8. eur
   9. gbp
   10. hkd
   11. idr
   12. inr
   13. jpy
   14. khr
   15. krw
   16. mmk
   17. npr
   18. nzd
   19. php
   20. pkr
   21. sar
   22. sgd
   23. thb
   24. twd
   25. usd
   26. vnd
   27. xdr<br><br>

The values on each country indicates the worth Ringgit per 1 unit to its' country currency.
Higher values indicates depreciation, meaning ringgit got weaker.<br><br>
Depreciation: Currency depreciation is the loss of value of a country's currency with respect to one or more foreign reference currencies
source (https://en.wikipedia.org/wiki/Currency_appreciation_and_depreciation)<br><br>
Lower values indicates an appreciation, meaning ringgit got stronger<br><br>
Appreciation: Currency appreciation in the same context is an increase in the value of the currency. Short-term changes in the value of a currency are reflected in changes in the exchange rate.
source (https://en.wikipedia.org/wiki/Currency_appreciation_and_depreciation)
   

Reference:
https://data.gov.my/data-catalogue/exchangerates_daily_1700?rate_type=buying&visual=table
https://en.wikipedia.org/wiki/Currency_appreciation_and_depreciation
   
