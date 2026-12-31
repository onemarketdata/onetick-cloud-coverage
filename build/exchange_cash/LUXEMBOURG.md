# Luxembourg Stock Exchange

Trades, quotes and bars from the Luxembourg Stock Exchange (LuxSE), with history from February 2015, covering its regulated market and the Euro MTF market. LuxSE is one of the world’s largest venues for listing international bonds, including green, social and sustainability bonds through the Luxembourg Green Exchange. Covered stocks include constituents of the LuxX index.

* MIC List: XLUX EMTF
* Country: Luxembourg [LU]
* Mkt Hours: 08:00-17:00
* Time Zone: Europe/Paris
* Start Date: 20150202
* Real Time Available: No
* Bars Available: Yes
* Book Depth Available: No
* Timestamp Type: Arrival
* Key Indices: LuxX [LUXEMBOURG::LUXX]



Details are provided below

* `Table Schemas for LUXEMBOURG`
* `Field Enumerations for LUXEMBOURG`
* `Trading Hours for LUXEMBOURG`
* `Recent Holidays for LUXEMBOURG`



Includes the following coverage:

#### LUXEMBOURG -  Coverage

| Security Type      |   # of Symbols | % of Total   |
|--------------------|----------------|--------------|
| Bond               |          48643 | 83.45%       |
| Convertible Bond   |             11 | 0.02%        |
| Corporate Bond     |            189 | 0.32%        |
| Depository Receipt |             97 | 0.17%        |
| ETF                |            160 | 0.27%        |
| Equity             |             26 | 0.04%        |
| Index              |             33 | 0.06%        |
| Investment Fund    |           2217 | 3.8%         |
| Mortgage Bond      |            269 | 0.46%        |
| Municipal Bond     |            361 | 0.62%        |
| Preferred Stock    |              4 | 0.01%        |
| REIT               |              3 | 0.01%        |
| Right              |              1 | 0.0%         |
| Structured Product |           5454 | 9.36%        |
| Warrant            |            825 | 1.42%        |
| Total              |          58293 | 100%         |


Consists of 3 Databases

* `LUXEMBOURG`  - Tick Data
* `LUXEMBOURG_BARS`  - 1 Minute Bars
* `LUXEMBOURG_DAILY`  - End of Day Metrics




## LUXEMBOURG

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* IND - Indicative pricing, e.g. indicative auction prices and imbalance
* MKT - Market phase / instrument status information
* QTE - Best bid / offer quotes
* REF_PRICE - Benchmark / reference prices
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades





## LUXEMBOURG_BARS

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* MKT - Market phase / instrument status information
* QTE_1M - 1-minute quote bars
* TRD_1D - Daily trade bars
* TRD_1M - 1-minute trade bars
* VWAP_1H - 1-hour VWAP bars





## LUXEMBOURG_DAILY

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* STAT - Static data, e.g. ISIN, description, security type


