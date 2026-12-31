# London Stock Exchange - UK Market

Trades, quotes, bars and book depth, with real-time data, for the London Stock Exchange’s UK market, with history from January 2012, covering the Main Market and AIM and related LSEG trade reporting. Covered stocks include constituents of the FTSE 100, FTSE 250 and FTSE AIM All-Share. For depositary receipts on the International Order Book, use LSE_INT.  A consolidated tape for all European equity markets is provided in the EU_COMP dataset.

* MIC List: XLON AIMX XLOM XLOX ECHO ECEU XPOL XPAL LIQF LEUF
* Country: UK United Kindom [GB]
* Mkt Hours: 08:00-17:00
* Time Zone: Europe/London
* Start Date: 20120103
* Real Time Available: Yes
* Bars Available: Yes
* Book Depth Available: Yes
* Timestamp Type: Arrival
* Key Indices: FTSE 100, FTSE All Share



Details are provided below

* `Table Schemas for LSE`
* `Field Enumerations for LSE`
* `Trading Hours for LSE`
* `Recent Holidays for LSE`



Includes the following coverage:

#### LSE -  Coverage

| Security Type      |   # of Symbols | % of Total   |
|--------------------|----------------|--------------|
| Bond               |           2948 | 5.0%         |
| Convertible Bond   |             51 | 0.09%        |
| Corporate Bond     |          42756 | 72.56%       |
| Depository Receipt |            134 | 0.23%        |
| ETC                |            321 | 0.54%        |
| ETF                |           4118 | 6.99%        |
| ETN                |            947 | 1.61%        |
| Equity             |           4610 | 7.82%        |
| Government Bond    |           1027 | 1.74%        |
| Structured Product |           1826 | 3.1%         |
| Test               |             53 | 0.09%        |
| Warrant            |            134 | 0.23%        |
| Total              |          58925 | 100%         |


Consists of 4 Databases

* `LSE`  - Tick Data
* `LSE_BARS`  - 1 Minute Bars
* `LSE_DAILY`  - End of Day Metrics
* `LSE_LATEST`  - Real Time Latest Values




## LSE

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* IND - Indicative pricing, e.g. indicative auction prices and imbalance
* MKT - Market phase / instrument status information
* PRL_FULL - Full orderbook data, showing updates to each individual order (MBO)
* QTE - Best bid / offer quotes
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades





## LSE_BARS

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* LAT_1M - 1-minute Latency bars for real time delivered data
* MKT - Market phase / instrument status information
* QTE_1M - 1-minute quote bars
* TRD_1D - Daily trade bars
* TRD_1M - 1-minute trade bars
* VWAP_1H - 1-hour VWAP bars





## LSE_DAILY

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* STAT - Static data, e.g. ISIN, description, security type





## LSE_LATEST

Database includes the following tick types:

* SNAP - Latest Trade & Quote / NBBO Prices for all Instruments in the venue
* SNAP_QTE - Latest Quotes for all Instruments in the venue
* SNAP_TRD - Latest Trade Prices for all Traded Instruments in the venue


