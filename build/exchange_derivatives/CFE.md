# Cboe Futures Exchange (CFE)

Futures, options and spreads with Trades, Quotes, bars and real-time data from Cboe Futures Exchange (CFE), with history from June 2012. CFE is best known for VIX and Mini VIX futures, which trade the market’s expectation of 30-day S&P 500 volatility, and also lists other volatility and index products.

* MIC List: XCBF
* Country: USA United States [US]
* Mkt Hours: 00:00-24:00
* Time Zone: America/Chicago
* Start Date: 20120619
* Real Time Available: Yes
* Bars Available: Yes
* Book Depth Available: No
* Timestamp Type: Arrival
* Key Indices:



Details are provided below

* `Table Schemas for CFE`
* `Field Enumerations for CFE`
* `Trading Hours for CFE`
* `Recent Holidays for CFE`



Includes the following coverage:

#### CFE -  Coverage

| Security Type   |   # of Symbols | % of Total   |
|-----------------|----------------|--------------|
| Future          |             80 | 5.51%        |
| Futures Spread  |            245 | 16.88%       |
| Option          |           1126 | 77.6%        |
| Total           |           1451 | 100%         |


Consists of 4 Databases

* `CFE`  - Tick Data
* `CFE_BARS`  - 1 Minute Bars
* `CFE_DAILY`  - End of Day Metrics
* `CFE_LATEST`  - Real Time Latest Values




## CFE

Database includes the following tick types:

* MKT - Market phase / instrument status information
* QTE - Best bid / offer quotes
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades





## CFE_BARS

Database includes the following tick types:

* LAT_1M - 1-minute Latency bars for real time delivered data
* MKT - Market phase / instrument status information
* QTE_1M - 1-minute quote bars
* TRD_1D - Daily trade bars
* TRD_1M - 1-minute trade bars
* VWAP_1H - 1-hour VWAP bars





## CFE_DAILY

Database includes the following tick types:

* STAT - Static data, e.g. ISIN, description, security type





## CFE_LATEST

Database includes the following tick types:

* SNAP - Latest Trade & Quote / NBBO Prices for all Instruments in the venue
* SNAP_QTE - Latest Quotes for all Instruments in the venue
* SNAP_TRD - Latest Trade Prices for all Traded Instruments in the venue


