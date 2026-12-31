# Vienna Stock Exchange

Trades, quotes, bars and book depth, with real-time data, from the Vienna Stock Exchange (Wiener Börse), Austria’s stock exchange, with history from June 2012, covering its prime, standard, direct and global market segments. Covered stocks include ATX constituents, and Wiener Börse also calculates Central and Eastern European indices such as CECE; index values are in VIENNA_IDX.  A consolidated tape for all European equity markets is provided in the EU_COMP dataset.

* MIC List: XWBO WBAH WBDM WBGF
* Country: Austria [AT]
* Mkt Hours: 08:00-17:00
* Time Zone: Europe/Vienna
* Start Date: 20120601
* Real Time Available: Yes
* Bars Available: Yes
* Book Depth Available: Yes
* Timestamp Type: Arrival
* Key Indices: Austrian Traded ATX Index [TDI_IDX::AT]



Details are provided below

* `Table Schemas for VIENNA`
* `Field Enumerations for VIENNA`
* `Trading Hours for VIENNA`
* `Recent Holidays for VIENNA`



Includes the following coverage:

#### VIENNA -  Coverage

| Security Type      |   # of Symbols | % of Total   |
|--------------------|----------------|--------------|
| Bond               |          34375 | 79.55%       |
| Convertible Bond   |            301 | 0.7%         |
| Depository Receipt |             23 | 0.05%        |
| ETF                |            384 | 0.89%        |
| Equity             |           1157 | 2.68%        |
| Investment Fund    |              9 | 0.02%        |
| Municipal Bond     |             48 | 0.11%        |
| Preferred Stock    |             14 | 0.03%        |
| Structured Product |           6898 | 15.96%       |
| Unknown            |              1 | 0.0%         |
| Total              |          43210 | 100%         |


Consists of 4 Databases

* `VIENNA`  - Tick Data
* `VIENNA_BARS`  - 1 Minute Bars
* `VIENNA_DAILY`  - End of Day Metrics
* `VIENNA_LATEST`  - Real Time Latest Values




## VIENNA

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* IND - Indicative pricing, e.g. indicative auction prices and imbalance
* MKT - Market phase / instrument status information
* PRL - Market depth data, aggregated by price point (MBP)
* QTE - Best bid / offer quotes
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades





## VIENNA_BARS

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* LAT_1M - 1-minute Latency bars for real time delivered data
* MKT - Market phase / instrument status information
* QTE_1M - 1-minute quote bars
* TRD_1D - Daily trade bars
* TRD_1M - 1-minute trade bars
* VWAP_1H - 1-hour VWAP bars





## VIENNA_DAILY

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* STAT - Static data, e.g. ISIN, description, security type





## VIENNA_LATEST

Database includes the following tick types:

* SNAP - Latest Trade & Quote / NBBO Prices for all Instruments in the venue
* SNAP_QTE - Latest Quotes for all Instruments in the venue
* SNAP_TRD - Latest Trade Prices for all Traded Instruments in the venue


