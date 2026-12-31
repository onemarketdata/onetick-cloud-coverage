# Borsa Istanbul - Equities

Trades, quotes and bars from Borsa Istanbul’s equity market, with history from November 2009. Borsa Istanbul is Turkey’s sole exchange, and its equity market covers Turkish stocks, ETFs and warrants. Covered stocks include constituents of the BIST 100 and BIST 30; index values are in ISTANBUL_IDX.

* MIC List: XIST XEQY
* Country: Turkey [TR]
* Mkt Hours: 08:00-17:00
* Time Zone: Asia/Istanbul
* Start Date: 20091110
* Real Time Available: No
* Bars Available: Yes
* Book Depth Available: No
* Timestamp Type: Arrival
* Key Indices: ISE National 100 Index [TDI_IDX::TU]



Details are provided below

* `Table Schemas for ISTANBUL`
* `Field Enumerations for ISTANBUL`
* `Trading Hours for ISTANBUL`
* `Recent Holidays for ISTANBUL`



Includes the following coverage:

#### ISTANBUL -  Coverage

| Security Type      |   # of Symbols | % of Total   |
|--------------------|----------------|--------------|
| ETC                |              2 | 0.02%        |
| ETF                |             72 | 0.79%        |
| Equity             |           1265 | 13.79%       |
| Investment Fund    |             48 | 0.52%        |
| REIT               |             16 | 0.17%        |
| Structured Product |           7767 | 84.7%        |
| Total              |           9170 | 100%         |


Consists of 3 Databases

* `ISTANBUL`  - Tick Data
* `ISTANBUL_BARS`  - 1 Minute Bars
* `ISTANBUL_DAILY`  - End of Day Metrics




## ISTANBUL

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* IND - Indicative pricing, e.g. indicative auction prices and imbalance
* MKT - Market phase / instrument status information
* QTE - Best bid / offer quotes
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades





## ISTANBUL_BARS

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* MKT - Market phase / instrument status information
* QTE_1M - 1-minute quote bars
* TRD_1D - Daily trade bars
* TRD_1M - 1-minute trade bars
* VWAP_1H - 1-hour VWAP bars





## ISTANBUL_DAILY

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* STAT - Static data, e.g. ISIN, description, security type


