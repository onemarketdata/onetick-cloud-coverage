# Nasdaq Texas

Trades, Quotes and Book depth from Nasdaq Texas, the U.S. equities exchange formerly known as Nasdaq BX, with history from May 2025. Nasdaq reincorporated BX in Texas and launched it as Nasdaq Texas in March 2026, a dual-listing venue where companies can keep their primary listing and also list on a Texas-domiciled exchange; data before the rename reflects trading on Nasdaq BX. Full L1 history for Nasdaq Texas from the Consolidated Tape is available in the US_COMP dataset.

* MIC List: XBOS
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

* `Table Schemas for NASDAQ_TEXAS`
* `Field Enumerations for NASDAQ_TEXAS`
* `Trading Hours for NASDAQ_TEXAS`
* `Recent Holidays for NASDAQ_TEXAS`



Includes the following coverage:

#### NASDAQ_TEXAS -  Coverage

| Security Type      |   # of Symbols | % of Total   |
|--------------------|----------------|--------------|
| ADR                |            404 | 3.03%        |
| Corporate Bond     |             55 | 0.41%        |
| ETF                |           5726 | 42.94%       |
| ETN                |             45 | 0.34%        |
| ETV                |             90 | 0.67%        |
| Equity             |           5202 | 39.01%       |
| Fund               |            334 | 2.5%         |
| Preferred Stock    |            431 | 3.23%        |
| Right              |            121 | 0.91%        |
| Structured Product |            155 | 1.16%        |
| Test               |             28 | 0.21%        |
| Unit               |            305 | 2.29%        |
| Unknown            |             25 | 0.19%        |
| Warrant            |            415 | 3.11%        |
| Total              |          13336 | 100%         |


Consists of 2 Databases

* `NASDAQ_TEXAS`  - Tick Data
* `NASDAQ_TEXAS_DAILY`  - End of Day Metrics




## NASDAQ_TEXAS

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* MKT - Market phase / instrument status information
* MM_STATUS - Information on the market makers registered in each security
* PRL_FULL - Full orderbook data, showing updates to each individual order (MBO)
* QTE - Best bid / offer quotes
* TRD - Trades





## NASDAQ_TEXAS_DAILY

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* STAT - Static data, e.g. ISIN, description, security type


