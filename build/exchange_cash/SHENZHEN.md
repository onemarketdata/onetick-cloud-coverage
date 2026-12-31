# Shenzhen Stock Exchange

Trades, quotes and bars from the Shenzhen Stock Exchange (SZSE), one of mainland China’s two stock exchanges, with history from June 2015, covering the main board and ChiNext growth market, A-shares and B-shares, and Shenzhen-Hong Kong Stock Connect. Covered stocks include constituents of the SZSE Component Index, ChiNext Index and CSI 300.

* MIC List: XSHE XSEC
* Country: China [CN]
* Mkt Hours: 08:00-17:00
* Time Zone: Asia/Hong_Kong
* Start Date: 20150601
* Real Time Available: No
* Bars Available: Yes
* Book Depth Available: No
* Timestamp Type: Arrival
* Key Indices: Shenzhen SE Composite Index [TDI_IDX::SO]



Details are provided below

* `Table Schemas for SHENZHEN`
* `Field Enumerations for SHENZHEN`
* `Trading Hours for SHENZHEN`
* `Recent Holidays for SHENZHEN`



Includes the following coverage:

#### SHENZHEN -  Coverage

| Security Type    |   # of Symbols | % of Total   |
|------------------|----------------|--------------|
| Bond             |           1747 | 7.13%        |
| Convertible Bond |            163 | 0.67%        |
| Corporate Bond   |           3218 | 13.14%       |
| ETF              |            782 | 3.19%        |
| Equity           |           2941 | 12.01%       |
| Government Bond  |          15267 | 62.32%       |
| Mutual Fund      |            344 | 1.4%         |
| Preferred Stock  |              2 | 0.01%        |
| REIT             |             32 | 0.13%        |
| Unknown          |              1 | 0.0%         |
| Total            |          24497 | 100%         |


Consists of 3 Databases

* `SHENZHEN`  - Tick Data
* `SHENZHEN_BARS`  - 1 Minute Bars
* `SHENZHEN_DAILY`  - End of Day Metrics




## SHENZHEN

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* LULD - Limit Up / Limit Down price levels
* MKT - Market phase / instrument status information
* QTE - Best bid / offer quotes
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades





## SHENZHEN_BARS

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* MKT - Market phase / instrument status information
* QTE_1M - 1-minute quote bars
* TRD_1D - Daily trade bars
* TRD_1M - 1-minute trade bars
* VWAP_1H - 1-hour VWAP bars





## SHENZHEN_DAILY

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* STAT - Static data, e.g. ISIN, description, security type


