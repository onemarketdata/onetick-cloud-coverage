# New York Stock Exchange NYSE

Trades, Quotes, Auction Imbalances and Book depth from the New York Stock Exchange (NYSE), with history from May 2025. Owned by Intercontinental Exchange (ICE) and located on Wall Street in New York City, the NYSE is the world’s largest stock exchange by market capitalization of its listed companies and the primary listing venue for many of the largest US and global companies. Full L1 history for NYSE from the Consolidated Tape is available in the US_COMP dataset.

* MIC List: XNYS
* Country: USA United States [US]
* Mkt Hours: 09:30-16:00
* Time Zone: America/New_York
* Start Date: 20250501
* Real Time Available: No
* Bars Available: No
* Book Depth Available: Yes
* Timestamp Type: Arrival
* Key Indices: S&P 500 Index [TDI_IDX::SP], Dow Jones Industrial Average Index [TDI_IDX::DJ], NASDAQ 100 Index [TDI_IDX::ND], NASDAQ Composite Index [TDI_IDX::NC]



Details are provided below

* `Table Schemas for NYSE`
* `Field Enumerations for NYSE`
* `Trading Hours for NYSE`
* `Recent Holidays for NYSE`



Includes the following coverage:

#### NYSE -  Coverage

| Security Type      |   # of Symbols | % of Total   |
|--------------------|----------------|--------------|
| ADR                |            404 | 3.03%        |
| Corporate Bond     |             55 | 0.41%        |
| ETF                |           5729 | 42.92%       |
| ETN                |             45 | 0.34%        |
| ETV                |             90 | 0.67%        |
| Equity             |           5206 | 39.0%        |
| Fund               |            334 | 2.5%         |
| Preferred Stock    |            431 | 3.23%        |
| Right              |            121 | 0.91%        |
| Structured Product |            155 | 1.16%        |
| Test               |             56 | 0.42%        |
| Unit               |            305 | 2.28%        |
| Unknown            |              1 | 0.01%        |
| Warrant            |            416 | 3.12%        |
| Total              |          13348 | 100%         |


Consists of 2 Databases

* `NYSE`  - Tick Data
* `NYSE_DAILY`  - End of Day Metrics




## NYSE

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* IND - Indicative pricing, e.g. indicative auction prices and imbalance
* MKT - Market phase / instrument status information
* PRL_FULL - Full orderbook data, showing updates to each individual order (MBO)
* QTE - Best bid / offer quotes
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades





## NYSE_DAILY

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* STAT - Static data, e.g. ISIN, description, security type


