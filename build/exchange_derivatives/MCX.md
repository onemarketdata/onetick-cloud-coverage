# Multi Commodity Exchange of India (MCX)

Futures, spreads and indices with Trades, Quote and bars from the Multi Commodity Exchange of India (MCX), India’s largest commodity derivatives exchange, with history from November 2009. Key contracts include rupee-denominated gold, silver, crude oil, natural gas, copper and other base metals, plus MCX’s iCOMDEX commodity indices.

* MIC List: XIMC
* Country: India [IN]
* Mkt Hours: 08:00-17:00
* Time Zone: Asia/Kolkata
* Start Date: 20091111
* Real Time Available: No
* Bars Available: Yes
* Book Depth Available: No
* Timestamp Type: Arrival
* Key Indices:



Details are provided below

* `Table Schemas for MCX`
* `Field Enumerations for MCX`
* `Trading Hours for MCX`
* `Recent Holidays for MCX`



Includes the following coverage:

#### MCX -  Coverage

| Security Type   |   # of Symbols | % of Total   |
|-----------------|----------------|--------------|
| Future          |            169 | 29.7%        |
| Index           |            400 | 70.3%        |
| Total           |            569 | 100%         |


Consists of 3 Databases

* `MCX`  - Tick Data
* `MCX_BARS`  - 1 Minute Bars
* `MCX_DAILY`  - End of Day Metrics




## MCX

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* IDX - Index values
* MKT - Market phase / instrument status information
* QTE - Best bid / offer quotes
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades





## MCX_BARS

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* MKT - Market phase / instrument status information
* QTE_1M - 1-minute quote bars
* TRD_1D - Daily trade bars
* TRD_1M - 1-minute trade bars
* VWAP_1H - 1-hour VWAP bars





## MCX_DAILY

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* STAT - Static data, e.g. ISIN, description, security type


