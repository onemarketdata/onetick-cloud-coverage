# NYMEX Futures

Futures and spreads with Trades, Quotes, bars, book depth and real-time data from NYMEX, CME Group’s energy exchange, with history from November 2009. NYMEX lists the global benchmark WTI crude oil futures, Henry Hub natural gas, RBOB gasoline and NY Harbor ULSD (heating oil), plus platinum and palladium futures.

* MIC List: XNYM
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

* `Table Schemas for NYMEX`
* `Field Enumerations for NYMEX`
* `Trading Hours for NYMEX`
* `Recent Holidays for NYMEX`



Includes the following coverage:

#### NYMEX -  Coverage

| Security Type   |   # of Symbols | % of Total   |
|-----------------|----------------|--------------|
| Future          |          44898 | 39.02%       |
| Futures Spread  |          70172 | 60.98%       |
| Total           |         115070 | 100%         |


Consists of 4 Databases

* `NYMEX`  - Tick Data
* `NYMEX_BARS`  - 1 Minute Bars
* `NYMEX_DAILY`  - End of Day Metrics
* `NYMEX_LATEST`  - Real Time Latest Values




## NYMEX

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* FIXING - Fixing prices
* IND - Indicative pricing, e.g. indicative auction prices and imbalance
* LULD - Limit Up / Limit Down price levels
* MKT - Market phase / instrument status information
* PRL_FULL - Full orderbook data, showing updates to each individual order (MBO)
* QTE - Best bid / offer quotes
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades





## NYMEX_BARS

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* MKT - Market phase / instrument status information
* LAT_1M - 1-minute Latency bars for real time delivered data
* QTE_1M - 1-minute quote bars
* TRD_1D - Daily trade bars
* TRD_1M - 1-minute trade bars
* VWAP_1H - 1-hour VWAP bars





## NYMEX_DAILY

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* STAT - Static data, e.g. ISIN, description, security type





## NYMEX_LATEST

Database includes the following tick types:

* SNAP - Latest Trade & Quote / NBBO Prices for all Instruments in the venue
* SNAP_QTE - Latest Quotes for all Instruments in the venue
* SNAP_TRD - Latest Trade Prices for all Traded Instruments in the venue


