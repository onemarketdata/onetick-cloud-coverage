# Warsaw Stock Exchange

Trades, quotes, bars and book depth from the Warsaw Stock Exchange (GPW), the largest exchange in Central and Eastern Europe, with history from February 2014, covering the main market, NewConnect for smaller companies and Catalyst bonds. Covered stocks include constituents of the WIG20, mWIG40 and WIG.  A consolidated tape for all European equity markets is provided in the EU_COMP dataset.

* MIC List: XWAR XGLO XNCO WETP WIPO WBON WMTF
* Country: Poland [PL]
* Mkt Hours: 08:00-17:00
* Time Zone: Europe/Warsaw
* Start Date: 20140224
* Real Time Available: No
* Bars Available: Yes
* Book Depth Available: Yes
* Timestamp Type: Arrival
* Key Indices: WIG, WIG20



Details are provided below

* `Table Schemas for WARSAW`
* `Field Enumerations for WARSAW`
* `Trading Hours for WARSAW`
* `Recent Holidays for WARSAW`



Includes the following coverage:

#### WARSAW -  Coverage

| Security Type      |   # of Symbols | % of Total   |
|--------------------|----------------|--------------|
| Bond               |            432 | 9.19%        |
| ETF                |             50 | 1.06%        |
| Equity             |            778 | 16.55%       |
| Investment Fund    |             22 | 0.47%        |
| Municipal Bond     |            498 | 10.6%        |
| Preferred Stock    |              2 | 0.04%        |
| Right              |              1 | 0.02%        |
| Structured Product |           2917 | 62.06%       |
| Total              |           4700 | 100%         |


Consists of 3 Databases

* `WARSAW`  - Tick Data
* `WARSAW_BARS`  - 1 Minute Bars
* `WARSAW_DAILY`  - End of Day Metrics




## WARSAW

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* IND - Indicative pricing, e.g. indicative auction prices and imbalance
* MKT - Market phase / instrument status information
* PRL_FULL - Full orderbook data, showing updates to each individual order (MBO)
* QTE - Best bid / offer quotes
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades





## WARSAW_BARS

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* MKT - Market phase / instrument status information
* QTE_1M - 1-minute quote bars
* TRD_1D - Daily trade bars
* TRD_1M - 1-minute trade bars
* VWAP_1H - 1-hour VWAP bars





## WARSAW_DAILY

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* STAT - Static data, e.g. ISIN, description, security type


