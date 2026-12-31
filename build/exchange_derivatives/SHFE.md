# Shanghai Futures Exchange

Futures and options with Trades, Quotes and bars from the Shanghai Futures Exchange (SHFE), one of China’s main futures exchanges, with history from October 2015. SHFE lists China’s benchmark contracts for copper, aluminium, zinc, nickel, gold, silver, steel rebar, natural rubber and fuel oil.

* MIC List: XSGE
* Country: China [CN]
* Mkt Hours: 08:00-17:00
* Time Zone: Asia/Hong_Kong
* Start Date: 20151012
* Real Time Available: No
* Bars Available: Yes
* Book Depth Available: No
* Timestamp Type: Arrival
* Key Indices:



Details are provided below

* `Table Schemas for SHFE`
* `Field Enumerations for SHFE`
* `Trading Hours for SHFE`
* `Recent Holidays for SHFE`



Includes the following coverage:

#### SHFE -  Coverage

| Security Type   |   # of Symbols | % of Total   |
|-----------------|----------------|--------------|
| Future          |            238 | 3.69%        |
| Futures Spread  |            140 | 2.17%        |
| Option          |           6066 | 94.13%       |
| Total           |           6444 | 100%         |


Consists of 3 Databases

* `SHFE`  - Tick Data
* `SHFE_BARS`  - 1 Minute Bars
* `SHFE_DAILY`  - End of Day Metrics




## SHFE

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* QTE - Best bid / offer quotes
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades





## SHFE_BARS

Database includes the following tick types:

* QTE_1M - 1-minute quote bars
* TRD_1D - Daily trade bars
* TRD_1M - 1-minute trade bars
* VWAP_1H - 1-hour VWAP bars





## SHFE_DAILY

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* STAT - Static data, e.g. ISIN, description, security type


