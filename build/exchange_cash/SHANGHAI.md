# Shanghai Stock Exchange - Equities

Trades, quotes, bars and book depth from the Shanghai Stock Exchange (SSE), with history from January 2015, covering the main board and STAR Market, A-shares and B-shares, and Shanghai-Hong Kong Stock Connect. Covered stocks include constituents of the SSE Composite, SSE 50 and CSI 300; index values are in SHANGHAI_IDX.

* MIC List: XSHG XSSC
* Country: China [CN]
* Mkt Hours: 08:00-17:00
* Time Zone: Asia/Hong_Kong
* Start Date: 20150126
* Real Time Available: No
* Bars Available: Yes
* Book Depth Available: Yes
* Timestamp Type: Arrival (from 20150126), Exchange (Matching Engine) from 20250110
* Key Indices: Shanghai SE Composite Index [TDI_IDX::SH]



Details are provided below

* `Table Schemas for SHANGHAI`
* `Field Enumerations for SHANGHAI`
* `Trading Hours for SHANGHAI`
* `Recent Holidays for SHANGHAI`



Includes the following coverage:

#### SHANGHAI -  Coverage

| Security Type    |   # of Symbols | % of Total   |
|------------------|----------------|--------------|
| Bond             |          16256 | 61.61%       |
| Convertible Bond |           1036 | 3.93%        |
| Corporate Bond   |           1446 | 5.48%        |
| ETF              |           1007 | 3.82%        |
| Equity           |           2430 | 9.21%        |
| Government Bond  |           4124 | 15.63%       |
| REIT             |             68 | 0.26%        |
| Repo             |              9 | 0.03%        |
| Unknown          |             10 | 0.04%        |
| Total            |          26386 | 100%         |


Consists of 3 Databases

* `SHANGHAI`  - Tick Data
* `SHANGHAI_BARS`  - 1 Minute Bars
* `SHANGHAI_DAILY`  - End of Day Metrics




## SHANGHAI

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* MKT - Market phase / instrument status information
* PRL_FULL - Full orderbook data, showing updates to each individual order (MBO)
* QTE - Best bid / offer quotes
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades





## SHANGHAI_BARS

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* MKT - Market phase / instrument status information
* QTE_1M - 1-minute quote bars
* TRD_1D - Daily trade bars
* TRD_1M - 1-minute trade bars
* VWAP_1H - 1-hour VWAP bars





## SHANGHAI_DAILY

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* STAT - Static data, e.g. ISIN, description, security type


