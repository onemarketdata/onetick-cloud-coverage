# Philippine Stock Exchange

Trades, quotes and bars from the Philippine Stock Exchange (PSE), with history from December 2009, covering Philippine stocks, ETFs and REITs. Covered stocks include constituents of the PSE Composite Index (PSEi).

* MIC List: XPHS
* Country: Philippines [PH]
* Mkt Hours: 08:00-17:00
* Time Zone: Asia/Manila
* Start Date: 20091210
* Real Time Available: No
* Bars Available: Yes
* Book Depth Available: No
* Timestamp Type: Arrival
* Key Indices: PSE All Shares Index



Details are provided below

* `Table Schemas for PSE`
* `Field Enumerations for PSE`
* `Trading Hours for PSE`
* `Recent Holidays for PSE`



Includes the following coverage:

#### PSE -  Coverage

| Security Type      |   # of Symbols | % of Total   |
|--------------------|----------------|--------------|
| Depository Receipt |              2 | 0.47%        |
| ETF                |              1 | 0.24%        |
| Equity             |            287 | 67.53%       |
| Preferred Stock    |             98 | 23.06%       |
| Unknown            |             36 | 8.47%        |
| Warrant            |              1 | 0.24%        |
| Total              |            425 | 100%         |


Consists of 3 Databases

* `PSE`  - Tick Data
* `PSE_BARS`  - 1 Minute Bars
* `PSE_DAILY`  - End of Day Metrics




## PSE

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* QTE - Best bid / offer quotes
* QTE_ODD_LOT - BBO quotes from the Odd Lot book, for exchanges that have a separate order book for odd lots
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades





## PSE_BARS

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* QTE_1M - 1-minute quote bars
* TRD_1D - Daily trade bars
* TRD_1M - 1-minute trade bars
* VWAP_1H - 1-hour VWAP bars





## PSE_DAILY

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* STAT - Static data, e.g. ISIN, description, security type


