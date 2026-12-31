# Binance

Trades, Quotes and Book depth from Binance, the world’s largest cryptocurrency exchange by trading volume, with spot and futures from July 2024 and options from August 2026. Coverage includes major pairs such as BTC/USDT and ETH/USDT and perpetual and dated futures.

* MIC List:
* Country: Global [Global]
* Mkt Hours: 00:00-24:00
* Time Zone: UTC
* Start Date: 20240701 - Spots, Futures, 20260829 - Options
* Real Time Available: No
* Bars Available: No
* Book Depth Available: Yes
* Timestamp Type: Arrival
* Key Indices:



Details are provided below

* `Table Schemas for BINANCE`
* `Field Enumerations for BINANCE`
* `Trading Hours for BINANCE`
* `Recent Holidays for BINANCE`



Includes the following coverage:

#### BINANCE -  Coverage

| Security Type   |   # of Symbols | % of Total   |
|-----------------|----------------|--------------|
| FX Spot         |           1385 | 31.12%       |
| Future          |            843 | 18.94%       |
| Option          |           2223 | 49.94%       |
| Total           |           4451 | 100%         |


Consists of 2 Databases

* ```
  `BINANCE`_
  ```

    - Tick Data
* `BINANCE_DAILY`  - End of Day Metrics




## BINANCE

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* PRL - Market depth data, aggregated by price point (MBP)
* QTE - Best bid / offer quotes
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades





## BINANCE_DAILY

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* STAT - Static data, e.g. ISIN, description, security type


