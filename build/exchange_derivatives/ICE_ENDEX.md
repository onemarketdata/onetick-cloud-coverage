# ICE Endex

Futures, options and spreads with Trades, Quotes, bars and book depth from ICE Endex, with history from June 2021. ICE Endex is continental Europe’s leading energy exchange and hosts Dutch TTF natural gas futures, the benchmark for European gas prices, along with other European gas hubs, power and emissions contracts.

* MIC List: NDEX
* Country: Netherlands [NL]
* Mkt Hours: 06:00-16:00
* Time Zone: Europe/Amsterdam
* Start Date: 20210607
* Real Time Available: No
* Bars Available: Yes
* Book Depth Available: Yes
* Timestamp Type: Arrival
* Key Indices:



Details are provided below

* `Table Schemas for ICE_ENDEX`
* `Field Enumerations for ICE_ENDEX`
* `Trading Hours for ICE_ENDEX`
* `Recent Holidays for ICE_ENDEX`



Includes the following coverage:

#### ICE_ENDEX -  Coverage

| Security Type   |   # of Symbols | % of Total   |
|-----------------|----------------|--------------|
| Future          |           3261 | 7.8%         |
| Futures Spread  |           6594 | 15.78%       |
| Option          |          25470 | 60.94%       |
| Option Spread   |           6468 | 15.48%       |
| Unknown         |              2 | 0.0%         |
| Total           |          41795 | 100%         |


Consists of 3 Databases

* `ICE_ENDEX`  - Tick Data
* `ICE_ENDEX_BARS`  - 1 Minute Bars
* `ICE_ENDEX_DAILY`  - End of Day Metrics




## ICE_ENDEX

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* IND - Indicative pricing, e.g. indicative auction prices and imbalance
* LULD - Limit Up / Limit Down price levels
* MKT - Market phase / instrument status information
* PRL_FULL - Full orderbook data, showing updates to each individual order (MBO)
* QTE - Best bid / offer quotes
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades





## ICE_ENDEX_BARS

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* MKT - Market phase / instrument status information
* QTE_1M - 1-minute quote bars
* TRD_1D - Daily trade bars
* TRD_1M - 1-minute trade bars
* VWAP_1H - 1-hour VWAP bars





## ICE_ENDEX_DAILY

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* STAT - Static data, e.g. ISIN, description, security type


