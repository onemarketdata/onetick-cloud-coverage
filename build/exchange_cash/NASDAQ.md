# The Nasdaq

Trades, Quotes, Auction Imbalances and Book depth from the Nasdaq Stock Market, the largest of the three U.S. equities exchanges operated by Nasdaq, Inc., with history from May 2025. Nasdaq is the world’s second-largest stock exchange by market capitalization and the listing venue for many of the largest technology companies. Full L1 history for NASDAQ from the Consolidated Tape is available in the US_COMP dataset.

* MIC List: XNAS XNGS XNMS XNCM
* Country: USA United States [US]
* Mkt Hours: 21:00-20:00
* Time Zone: America/New_York
* Start Date: 20250501
* Real Time Available: No
* Bars Available: No
* Book Depth Available: Yes
* Timestamp Type: Arrival
* Key Indices: S&P 500 Index [TDI_IDX::SP], Dow Jones Industrial Average Index [TDI_IDX::DJ], NASDAQ 100 Index [TDI_IDX::ND], NASDAQ Composite Index [TDI_IDX::NC]



Details are provided below

* `Table Schemas for NASDAQ`
* `Field Enumerations for NASDAQ`
* `Trading Hours for NASDAQ`
* `Recent Holidays for NASDAQ`



Includes the following coverage:

#### NASDAQ -  Coverage

| Security Type      |   # of Symbols | % of Total   |
|--------------------|----------------|--------------|
| ADR                |            404 | 3.03%        |
| Corporate Bond     |             55 | 0.41%        |
| ETF                |           5729 | 42.96%       |
| ETN                |             45 | 0.34%        |
| ETV                |             90 | 0.67%        |
| Equity             |           5204 | 39.02%       |
| Fund               |            334 | 2.5%         |
| Preferred Stock    |            431 | 3.23%        |
| Right              |            121 | 0.91%        |
| Structured Product |            155 | 1.16%        |
| Test               |             28 | 0.21%        |
| Unit               |            305 | 2.29%        |
| Unknown            |             19 | 0.14%        |
| Warrant            |            416 | 3.12%        |
| Total              |          13336 | 100%         |


Consists of 2 Databases

* `NASDAQ`  - Tick Data
* `NASDAQ_DAILY`  - End of Day Metrics




## NASDAQ

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* IND - Indicative pricing, e.g. indicative auction prices and imbalance
* LULD - Limit Up / Limit Down price levels
* MKT - Market phase / instrument status information
* MM_STATUS - Information on the market makers registered in each security
* PRL_FULL - Full orderbook data, showing updates to each individual order (MBO)
* QTE - Best bid / offer quotes
* TRD - Trades





## NASDAQ_DAILY

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* STAT - Static data, e.g. ISIN, description, security type


