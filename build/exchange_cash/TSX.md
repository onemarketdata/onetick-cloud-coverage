# Toronto Stock Exchange

Trades, quotes, bars and book depth from the Toronto Stock Exchange (TSX), Canada’s main exchange for senior issuers, with history from November 2017. TSX is a major global listing venue for mining and energy companies. Covered stocks include constituents of the S&P/TSX Composite and S&P/TSX 60; index values are in TSX_IDX.   A consolidated tape for all Canadian equity markets is provided in the CA_COMP dataset.

* MIC List: XTSE
* Country: Canada [CA]
* Mkt Hours: 09:00-16:00
* Time Zone: America/Toronto
* Start Date: 20171101
* Real Time Available: No
* Bars Available: Yes
* Book Depth Available: Yes
* Timestamp Type: Arrival
* Key Indices: S&P/TSX Composite Index [TDI_IDX::TS], S&P/TSX 60 [TSX_IDX::TX60]



Details are provided below

* `Table Schemas for TSX`
* `Field Enumerations for TSX`
* `Trading Hours for TSX`
* `Recent Holidays for TSX`



Includes the following coverage:

#### TSX -  Coverage

| Security Type      |   # of Symbols | % of Total   |
|--------------------|----------------|--------------|
| Debenture          |             56 | 1.73%        |
| Depositary Receipt |            145 | 4.47%        |
| ETF                |           1911 | 58.93%       |
| Equity             |            707 | 21.8%        |
| Fund               |             27 | 0.83%        |
| Mutual Fund        |              3 | 0.09%        |
| Preferred Stock    |            295 | 9.1%         |
| REIT               |             33 | 1.02%        |
| Right              |              3 | 0.09%        |
| Test               |             45 | 1.39%        |
| Warrant            |             18 | 0.56%        |
| Total              |           3243 | 100%         |


Consists of 3 Databases

* `TSX`  - Tick Data
* `TSX_BARS`  - 1 Minute Bars
* `TSX_DAILY`  - End of Day Metrics




## TSX

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* IND - Indicative pricing, e.g. indicative auction prices and imbalance
* MKT - Market phase / instrument status information
* PRL_FULL - Full orderbook data, showing updates to each individual order (MBO)
* QTE - Best bid / offer quotes
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades





## TSX_BARS

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* MKT - Market phase / instrument status information
* QTE_1M - 1-minute quote bars
* TRD_1D - Daily trade bars
* TRD_1M - 1-minute trade bars
* VWAP_1H - 1-hour VWAP bars





## TSX_DAILY

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* STAT - Static data, e.g. ISIN, description, security type


