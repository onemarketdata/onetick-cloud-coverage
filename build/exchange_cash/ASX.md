# Australian Stock Exchange

Trades, quotes and bars from the Australian Securities Exchange (ASX), with history from May 2008. ASX is Australia’s primary listing venue for equities, ETFs, hybrids and warrants, and its opening and closing auctions set official prices for S&P/ASX 200 and All Ordinaries constituents. For the Australian Equity consolidated tape including TMX Australia Exchange (formerly Cboe Australia) as well, use AU_COMP.

* MIC List: XASX XASC
* Country: Australia [AU]
* Mkt Hours: 08:00-17:00
* Time Zone: Australia/Sydney
* Start Date: 20080506
* Real Time Available: No
* Bars Available: Yes
* Book Depth Available: No
* Timestamp Type: Arrival
* Key Indices: S&P ASX 200



Details are provided below

* `Table Schemas for ASX`
* `Field Enumerations for ASX`
* `Trading Hours for ASX`
* `Recent Holidays for ASX`



Includes the following coverage:

#### ASX -  Coverage

| Security Type      |   # of Symbols | % of Total   |
|--------------------|----------------|--------------|
| Bond               |            489 | 8.96%        |
| Convertible Bond   |             36 | 0.66%        |
| Depository Receipt |             73 | 1.34%        |
| ETF                |            398 | 7.29%        |
| ETP                |             87 | 1.59%        |
| Equity             |           1805 | 33.06%       |
| Government Bond    |             90 | 1.65%        |
| Index              |             44 | 0.81%        |
| Unknown            |             92 | 1.69%        |
| Warrant            |           2345 | 42.96%       |
| Total              |           5459 | 100%         |


Consists of 2 Databases

* `ASX`  - Tick Data
* `ASX_BARS`  - 1 Minute Bars




## ASX

Database includes the following tick types:

* MKT - Market phase / instrument status information
* QTE - Best bid / offer quotes
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades





## ASX_BARS

Database includes the following tick types:

* MKT - Market phase / instrument status information
* QTE_1M - 1-minute quote bars
* TRD_1D - Daily trade bars
* TRD_1M - 1-minute trade bars
* VWAP_1H - 1-hour VWAP bars


