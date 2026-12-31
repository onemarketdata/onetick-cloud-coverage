# Tradegate Exchange

Trades, quotes and bars from Tradegate Exchange, a Berlin-based exchange, with history from December 2014. Tradegate is popular with retail brokers because of its long trading hours (7:30-22:00 CET) and market maker pricing, and it covers thousands of German and international shares, ETFs and bonds.

* MIC List: TGAT XGAT XGRM
* Country: Germany [DE]
* Mkt Hours: 08:00-17:00
* Time Zone: Europe/Berlin
* Start Date: 20141201
* Real Time Available: No
* Bars Available: Yes
* Book Depth Available: No
* Timestamp Type: Arrival
* Key Indices: DAX Index [TDI_IDX::DA]



Details are provided below

* `Table Schemas for TRADEGATE`
* `Field Enumerations for TRADEGATE`
* `Trading Hours for TRADEGATE`
* `Recent Holidays for TRADEGATE`



Includes the following coverage:

#### TRADEGATE -  Coverage

| Security Type   |   # of Symbols | % of Total   |
|-----------------|----------------|--------------|
| Bond            |           7098 | 35.05%       |
| ETC             |            186 | 0.92%        |
| ETF             |           2970 | 14.67%       |
| ETN             |            202 | 1.0%         |
| Equity          |           6557 | 32.38%       |
| Fund            |           3239 | 15.99%       |
| Total           |          20252 | 100%         |


Consists of 3 Databases

* `TRADEGATE`  - Tick Data
* `TRADEGATE_BARS`  - 1 Minute Bars
* `TRADEGATE_DAILY`  - End of Day Metrics




## TRADEGATE

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* MKT - Market phase / instrument status information
* QTE - Best bid / offer quotes
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades





## TRADEGATE_BARS

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* MKT - Market phase / instrument status information
* QTE_1M - 1-minute quote bars
* TRD_1D - Daily trade bars
* TRD_1M - 1-minute trade bars
* VWAP_1H - 1-hour VWAP bars





## TRADEGATE_DAILY

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* STAT - Static data, e.g. ISIN, description, security type


