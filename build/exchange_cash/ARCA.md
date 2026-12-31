# NYSE Arca Equities

Trades, Quotes, Auction Imbalances and Book depth from NYSE Arca, a fully electronic US equities exchange owned by NYSE’s parent company, Intercontinental Exchange, with history from May 2025. Originally the Archipelago Exchange (ArcaEx), it merged with the NYSE in 2006, and it is now the leading listing and trading venue for exchange-traded products such as ETFs and ETNs. Full L1 history for NYSE Arca from the Consolidated Tape is available in the US_COMP dataset.

* MIC List: ARCX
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

* `Table Schemas for ARCA`
* `Field Enumerations for ARCA`
* `Trading Hours for ARCA`
* `Recent Holidays for ARCA`



Includes the following coverage:

#### ARCA -  Coverage

| Security Type      |   # of Symbols | % of Total   |
|--------------------|----------------|--------------|
| ADR                |            404 | 3.03%        |
| Corporate Bond     |             55 | 0.41%        |
| ETF                |           5726 | 42.89%       |
| ETN                |             45 | 0.34%        |
| ETV                |             90 | 0.67%        |
| Equity             |           5204 | 38.98%       |
| Fund               |            334 | 2.5%         |
| Preferred Stock    |            431 | 3.23%        |
| Right              |            121 | 0.91%        |
| Structured Product |            155 | 1.16%        |
| Test               |             58 | 0.43%        |
| Unit               |            305 | 2.28%        |
| Unknown            |              7 | 0.05%        |
| Warrant            |            415 | 3.11%        |
| Total              |          13350 | 100%         |


Consists of 2 Databases

* `ARCA`  - Tick Data
* `ARCA_DAILY`  - End of Day Metrics




## ARCA

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* IND - Indicative pricing, e.g. indicative auction prices and imbalance
* MKT - Market phase / instrument status information
* PRL_FULL - Full orderbook data, showing updates to each individual order (MBO)
* QTE - Best bid / offer quotes
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades





## ARCA_DAILY

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* STAT - Static data, e.g. ISIN, description, security type


