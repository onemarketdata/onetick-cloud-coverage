# Taiwan Consolidated Equities

Consolidated trades, NBBO, and exchange quotes and bars for Taiwanese equities from the Taiwan Stock Exchange (TWSE) and the Taipei Exchange (TPEx), with history from September 2014. It covers both main-board listings and TPEx over-the-counter stocks in one database. Covered stocks include constituents of the TAIEX and FTSE TWSE Taiwan 50.

* MIC List: ROCO XTAI
* Country: Taiwan [TW]
* Mkt Hours: 08:00-17:00
* Time Zone: Asia/Taipei
* Start Date: 20140902
* Real Time Available: No
* Bars Available: Yes
* Book Depth Available: No
* Timestamp Type: Arrival
* Key Indices: TAIEX [TWSE_IDX::IX0001], FTSE TWSE Taiwan 50 [TWSE_IDX::TW50]



Details are provided below

* `Table Schemas for TW_COMP`
* `Field Enumerations for TW_COMP`
* `Trading Hours for TW_COMP`
* `Recent Holidays for TW_COMP`



Includes the following coverage:

#### TW_COMP -  Coverage

| Security Type      |   # of Symbols | % of Total   |
|--------------------|----------------|--------------|
| Depository Receipt |              6 | 0.21%        |
| ETF                |            352 | 12.39%       |
| ETN                |             20 | 0.7%         |
| Equity             |           2391 | 84.19%       |
| Investment Fund    |              3 | 0.11%        |
| Preferred Stock    |             28 | 0.99%        |
| REIT               |              6 | 0.21%        |
| Unknown            |             34 | 1.2%         |
| Total              |           2840 | 100%         |


Consists of 3 Databases

* `TW_COMP`  - Tick Data
* `TW_COMP_BARS`  - 1 Minute Bars
* `TW_COMP_DAILY`  - End of Day Metrics




## TW_COMP

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* QTE - Best bid / offer quotes
* QTE_ODD_LOT - BBO quotes from the Odd Lot book, for exchanges that have a separate order book for odd lots
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades





## TW_COMP_BARS

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* QTE_1M - 1-minute quote bars
* TRD_1D - Daily trade bars
* TRD_1M - 1-minute trade bars
* VWAP_1H - 1-hour VWAP bars





## TW_COMP_DAILY

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* STAT - Static data, e.g. ISIN, description, security type


