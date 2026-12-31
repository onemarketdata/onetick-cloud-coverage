# Nasdaq CX2

Trades, Quotes and Book depth from Nasdaq CX2, one of Nasdaq Canada’s marketplaces, with history from May 2017. CX2 is a lit order book for Canadian-listed securities that runs separately from Nasdaq CXC with its own fee schedule and order-type rules, so comparing the two shows how Canadian liquidity is split between Nasdaq’s books.   A consolidated tape for all Canadian equity markets is provided in the CA_COMP dataset.

* MIC List: XCX2
* Country: Canada [CA]
* Mkt Hours: 09:00-16:00
* Time Zone: America/Toronto
* Start Date: 20170529
* Real Time Available: No
* Bars Available: No
* Book Depth Available: Yes
* Timestamp Type: Arrival
* Key Indices: S&P/TSX Composite Index [TDI_IDX::TS], S&P/TSX 60 [TSX_IDX::TX60]



Details are provided below

* `Table Schemas for CX2`
* `Field Enumerations for CX2`
* `Trading Hours for CX2`
* `Recent Holidays for CX2`



Includes the following coverage:

#### CX2 -  Coverage

| Security Type      |   # of Symbols | % of Total   |
|--------------------|----------------|--------------|
| Debenture          |             61 | 1.0%         |
| Depositary Receipt |            219 | 3.58%        |
| ETF                |           2175 | 35.57%       |
| Equity             |           3245 | 53.07%       |
| Preferred Stock    |            304 | 4.97%        |
| Right              |              6 | 0.1%         |
| Test               |             40 | 0.65%        |
| Unknown            |              3 | 0.05%        |
| Warrant            |             62 | 1.01%        |
| Total              |           6115 | 100%         |


Consists of 2 Databases

* `CX2`  - Tick Data
* `CX2_DAILY`  - End of Day Metrics




## CX2

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* MKT - Market phase / instrument status information
* PRL_FULL - Full orderbook data, showing updates to each individual order (MBO)
* QTE - Best bid / offer quotes
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades





## CX2_DAILY

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* STAT - Static data, e.g. ISIN, description, security type


