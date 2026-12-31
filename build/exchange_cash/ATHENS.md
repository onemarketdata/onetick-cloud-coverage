# Athens Stock Exchange

Trades, quotes, bars and book depth from the Athens Stock Exchange (ATHEX), Greece’s stock exchange, with history from August 2013. Founded in 1876, ATHEX came under the control of Euronext in November 2025 and was rebranded Euronext Athens in 2026. Its regulated securities market trades Greek stocks, bonds and ETFs. Covered stocks include constituents of the ATHEX Composite Share Price Index and the FTSE/ATHEX Large Cap index.  A consolidated tape for all European equity markets is provided in the EU_COMP dataset.

* MIC List: ASEX XATH ENAX
* Country: Greece [GR]
* Mkt Hours: 08:00-17:00
* Time Zone: Europe/Athens
* Start Date: 20130801
* Real Time Available: No
* Bars Available: Yes
* Book Depth Available: Yes
* Timestamp Type: Arrival
* Key Indices: Athens General Composite



Details are provided below

* `Table Schemas for ATHENS`
* `Field Enumerations for ATHENS`
* `Trading Hours for ATHENS`
* `Recent Holidays for ATHENS`



Includes the following coverage:

#### ATHENS -  Coverage

| Security Type      |   # of Symbols | % of Total   |
|--------------------|----------------|--------------|
| Bond               |             62 | 28.7%        |
| Depository Receipt |              1 | 0.46%        |
| ETF                |              1 | 0.46%        |
| Equity             |            150 | 69.44%       |
| Preferred Stock    |              2 | 0.93%        |
| Total              |            216 | 100%         |


Consists of 3 Databases

* `ATHENS`  - Tick Data
* `ATHENS_BARS`  - 1 Minute Bars
* `ATHENS_DAILY`  - End of Day Metrics




## ATHENS

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* IND - Indicative pricing, e.g. indicative auction prices and imbalance
* MKT - Market phase / instrument status information
* PRL_FULL - Full orderbook data, showing updates to each individual order (MBO)
* QTE - Best bid / offer quotes
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades





## ATHENS_BARS

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* MKT - Market phase / instrument status information
* QTE_1M - 1-minute quote bars
* TRD_1D - Daily trade bars
* TRD_1M - 1-minute trade bars
* VWAP_1H - 1-hour VWAP bars





## ATHENS_DAILY

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* STAT - Static data, e.g. ISIN, description, security type


