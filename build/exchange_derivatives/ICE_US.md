# ICE US

Futures, options and spreads with Trades, Quotes, bars and book depth from ICE Futures US, with history from November 2009. It lists the benchmark contracts for soft commodities (cocoa, Coffee C, cotton No. 2, sugar No. 11 and orange juice), the US Dollar Index (DXY) and MSCI index futures.

* MIC List: IFUS
* Country: USA United States [US]
* Mkt Hours: 09:30-16:00
* Time Zone: America/New_York
* Start Date: 20091109
* Real Time Available: Yes
* Bars Available: Yes
* Book Depth Available: Yes
* Timestamp Type: Arrival
* Key Indices:



Details are provided below

* `Table Schemas for ICE_US`
* `Field Enumerations for ICE_US`
* `Trading Hours for ICE_US`
* `Recent Holidays for ICE_US`



Includes the following coverage:

#### ICE_US -  Coverage

| Security Type   |   # of Symbols | % of Total   |
|-----------------|----------------|--------------|
| Future          |           1187 | 4.9%         |
| Futures Spread  |           2166 | 8.93%        |
| Option          |          17830 | 73.53%       |
| Option Spread   |           3064 | 12.64%       |
| Total           |          24247 | 100%         |


Consists of 3 Databases

* `ICE_US`  - Tick Data
* `ICE_US_BARS`  - 1 Minute Bars
* `ICE_US_DAILY`  - End of Day Metrics




## ICE_US

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* IND - Indicative pricing, e.g. indicative auction prices and imbalance
* LULD - Limit Up / Limit Down price levels
* MKT - Market phase / instrument status information
* PRL_FULL - Full orderbook data, showing updates to each individual order (MBO)
* QTE - Best bid / offer quotes
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades





## ICE_US_BARS

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* MKT - Market phase / instrument status information
* QTE_1M - 1-minute quote bars
* TRD_1D - Daily trade bars
* TRD_1M - 1-minute trade bars
* VWAP_1H - 1-hour VWAP bars





## ICE_US_DAILY

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* STAT - Static data, e.g. ISIN, description, security type


