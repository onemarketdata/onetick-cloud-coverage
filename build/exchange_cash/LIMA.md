# Lima Stock Exchange

Trades, quotes and bars from the Lima Stock Exchange (Bolsa de Valores de Lima, BVL), Peru’s stock exchange, with history from June 2016. BVL lists many mining companies, and covered stocks include constituents of the S&P/BVL Peru General and S&P/BVL Lima 25 indices. BVL is now part of the nuam regional exchange group with the Santiago and Colombia exchanges.

* MIC List: XLIM
* Country: Peru [PE]
* Mkt Hours: 08:00-17:00
* Time Zone: America/Lima
* Start Date: 20160627
* Real Time Available: No
* Bars Available: Yes
* Book Depth Available: No
* Timestamp Type: Arrival
* Key Indices: S&P/BVL Peru General Index



Details are provided below

* `Table Schemas for LIMA`
* `Field Enumerations for LIMA`
* `Trading Hours for LIMA`
* `Recent Holidays for LIMA`



Includes the following coverage:

#### LIMA -  Coverage

| Security Type   |   # of Symbols | % of Total   |
|-----------------|----------------|--------------|
| Bond            |            460 | 33.7%        |
| ETF             |            345 | 25.27%       |
| Equity          |            458 | 33.55%       |
| Index           |              3 | 0.22%        |
| Unknown         |             99 | 7.25%        |
| Total           |           1365 | 100%         |


Consists of 3 Databases

* `LIMA`  - Tick Data
* `LIMA_BARS`  - 1 Minute Bars
* `LIMA_DAILY`  - End of Day Metrics




## LIMA

Database includes the following tick types:

* IDX - Index values
* MKT - Market phase / instrument status information
* QTE - Best bid / offer quotes
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades





## LIMA_BARS

Database includes the following tick types:

* MKT - Market phase / instrument status information
* QTE_1M - 1-minute quote bars
* TRD_1D - Daily trade bars
* TRD_1M - 1-minute trade bars
* VWAP_1H - 1-hour VWAP bars





## LIMA_DAILY

Database includes the following tick types:

* STAT - Static data, e.g. ISIN, description, security type


