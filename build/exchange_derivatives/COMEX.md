# COMEX Futures

Futures and spreads with Trades, Quotes, bars, book depth and real-time data from COMEX, CME Group’s metals exchange, with history from November 2009. COMEX gold, silver and copper futures (including micro contracts) are global benchmarks for metals pricing.

* MIC List: XCEC
* Country: USA United States [US]
* Mkt Hours: 00:00-24:00
* Time Zone: America/Chicago
* Start Date: 20091109
* Real Time Available: Yes
* Bars Available: Yes
* Book Depth Available: Yes
* Timestamp Type: Arrival (from 20091109), Exchange (Matching Engine) from 20190331
* Key Indices:



Details are provided below

* `Table Schemas for COMEX`
* `Field Enumerations for COMEX`
* `Trading Hours for COMEX`
* `Recent Holidays for COMEX`



Includes the following coverage:

#### COMEX -  Coverage

| Security Type   |   # of Symbols | % of Total   |
|-----------------|----------------|--------------|
| Future          |           1241 | 10.93%       |
| Futures Spread  |          10108 | 89.07%       |
| Total           |          11349 | 100%         |


Consists of 4 Databases

* `COMEX`  - Tick Data
* `COMEX_BARS`  - 1 Minute Bars
* `COMEX_DAILY`  - End of Day Metrics
* `COMEX_LATEST`  - Real Time Latest Values




## COMEX

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* IND - Indicative pricing, e.g. indicative auction prices and imbalance
* FIXING - Fixing prices
* LULD - Limit Up / Limit Down price levels
* MKT - Market phase / instrument status information
* PRL_FULL - Full orderbook data, showing updates to each individual order (MBO)
* QTE - Best bid / offer quotes
* RFQ - Data related to a Request for Quote
* TRD - Trades
* STAT - Static data, e.g. ISIN, description, security type





## COMEX_BARS

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* MKT - Market phase / instrument status information
* LAT_1M - 1-minute Latency bars for real time delivered data
* QTE_1M - 1-minute quote bars
* TRD_1D - Daily trade bars
* TRD_1M - 1-minute trade bars
* VWAP_1H - 1-hour VWAP bars





## COMEX_DAILY

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* STAT - Static data, e.g. ISIN, description, security type





## COMEX_LATEST

Database includes the following tick types:

* SNAP - Latest Trade & Quote / NBBO Prices for all Instruments in the venue
* SNAP_QTE - Latest Quotes for all Instruments in the venue
* SNAP_TRD - Latest Trade Prices for all Traded Instruments in the venue


