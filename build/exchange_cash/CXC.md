# Nasdaq CXC

Trades, Quotes and Book depth from Nasdaq CXC (formerly Chi-X Canada), Nasdaq Canada’s main lit order book, with history from May 2017. It trades TSX- and TSX Venture-listed securities and is one of the largest alternative venues in Canada. Covered stocks include constituents of the S&P/TSX 60.   A consolidated tape for all Canadian equity markets is provided in the CA_COMP dataset.

* MIC List: CHIC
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

* `Table Schemas for CXC`
* `Field Enumerations for CXC`
* `Trading Hours for CXC`
* `Recent Holidays for CXC`



Includes the following coverage:

#### CXC -  Coverage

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

* `CXC`  - Tick Data
* `CXC_DAILY`  - End of Day Metrics




## CXC

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* MKT - Market phase / instrument status information
* PRL_FULL - Full orderbook data, showing updates to each individual order (MBO)
* QTE - Best bid / offer quotes
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades





## CXC_DAILY

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* STAT - Static data, e.g. ISIN, description, security type


