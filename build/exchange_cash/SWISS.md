# SIX Swiss Exchange

Trades, quotes, bars and book depth, with real-time data, from SIX Swiss Exchange, Switzerland’s principal stock exchange in Zurich, with history from January 2012. It covers Swiss blue chips and mid caps, ETFs, structured products and bonds. Covered stocks include constituents of the SMI, SMIM and SPI; index values are in SWISS_IDX.  A consolidated tape for all European equity markets is provided in the EU_COMP dataset.

* MIC List: XSWX XSWM XSEB XQOD XVTX
* Country: Switzerland [CH]
* Mkt Hours: 08:00-17:00
* Time Zone: Europe/Zurich
* Start Date: 20120103
* Real Time Available: Yes
* Bars Available: Yes
* Book Depth Available: Yes
* Timestamp Type: Arrival
* Key Indices: Swiss Market Index [TDI_IDX::SW]



Details are provided below

* `Table Schemas for SWISS`
* `Field Enumerations for SWISS`
* `Trading Hours for SWISS`
* `Recent Holidays for SWISS`



Includes the following coverage:

#### SWISS -  Coverage

| Security Type   |   # of Symbols | % of Total   |
|-----------------|----------------|--------------|
| Bond            |           3024 | 41.17%       |
| ETF             |           2354 | 32.04%       |
| Equity          |           1964 | 26.74%       |
| Right           |              4 | 0.05%        |
| Total           |           7346 | 100%         |


Consists of 4 Databases

* `SWISS`  - Tick Data
* `SWISS_BARS`  - 1 Minute Bars
* `SWISS_DAILY`  - End of Day Metrics
* `SWISS_LATEST`  - Real Time Latest Values




## SWISS

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* IND - Indicative pricing, e.g. indicative auction prices and imbalance
* MKT - Market phase / instrument status information
* PRL_FULL - Full orderbook data, showing updates to each individual order (MBO)
* QTE - Best bid / offer quotes
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades





## SWISS_BARS

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* LAT_1M - 1-minute Latency bars for real time delivered data
* MKT - Market phase / instrument status information
* QTE_1M - 1-minute quote bars
* TRD_1D - Daily trade bars
* TRD_1M - 1-minute trade bars
* VWAP_1H - 1-hour VWAP bars





## SWISS_DAILY

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* STAT - Static data, e.g. ISIN, description, security type





## SWISS_LATEST

Database includes the following tick types:

* SNAP - Latest Trade & Quote / NBBO Prices for all Instruments in the venue
* SNAP_QTE - Latest Quotes for all Instruments in the venue
* SNAP_TRD - Latest Trade Prices for all Traded Instruments in the venue


