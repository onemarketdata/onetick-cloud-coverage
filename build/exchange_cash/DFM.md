# Dubai Financial Market

Trades, quotes and bars from the Dubai Financial Market (DFM), with history from November 2015, covering UAE equities, bonds, ETFs and Sharia-compliant products. Index data includes the DFM General Index (DFMGI), the main benchmark for Dubai-listed stocks.

* MIC List: XDFM
* Country: UAE [AE]
* Mkt Hours: 08:00-17:00
* Time Zone: Asia/Dubai
* Start Date: 20151123
* Real Time Available: No
* Bars Available: Yes
* Book Depth Available: No
* Timestamp Type: Arrival
* Key Indices: DFM General Index (DFMGI) [DFM::DFMGI]



Details are provided below

* `Table Schemas for DFM`
* `Field Enumerations for DFM`
* `Trading Hours for DFM`
* `Recent Holidays for DFM`



Includes the following coverage:

#### DFM -  Coverage

| Security Type   |   # of Symbols | % of Total   |
|-----------------|----------------|--------------|
| Total           |         103977 | 100%         |


Consists of 3 Databases

* `DFM`  - Tick Data
* `DFM_BARS`  - 1 Minute Bars
* `DFM_DAILY`  - End of Day Metrics




## DFM

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* IDX - Index values
* MKT - Market phase / instrument status information
* QTE - Best bid / offer quotes
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades





## DFM_BARS

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* MKT - Market phase / instrument status information
* QTE_1M - 1-minute quote bars
* TRD_1D - Daily trade bars
* TRD_1M - 1-minute trade bars
* VWAP_1H - 1-hour VWAP bars





## DFM_DAILY

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* STAT - Static data, e.g. ISIN, description, security type


