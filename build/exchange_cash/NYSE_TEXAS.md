# NYSE Texas

Trades, Quotes and Book depth from NYSE Texas, with history from May 2025. NYSE Texas is a fully electronic equities exchange headquartered in Dallas, part of the New York Stock Exchange group owned by Intercontinental Exchange (ICE). Launched in 2025 by reincorporating and rebranding NYSE Chicago, it provides a dedicated listing and trading venue for companies in Texas and the Southwest. Full L1 history for NYSE Texas from the Consolidated Tape is available in the US_COMP dataset.

* MIC List: XCHI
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

* `Table Schemas for NYSE_TEXAS`
* `Field Enumerations for NYSE_TEXAS`
* `Trading Hours for NYSE_TEXAS`
* `Recent Holidays for NYSE_TEXAS`



Includes the following coverage:

#### NYSE_TEXAS -  Coverage

| Security Type      |   # of Symbols | % of Total   |
|--------------------|----------------|--------------|
| ADR                |            404 | 3.03%        |
| Corporate Bond     |             55 | 0.41%        |
| ETF                |           5729 | 42.91%       |
| ETN                |             45 | 0.34%        |
| ETV                |             90 | 0.67%        |
| Equity             |           5206 | 39.0%        |
| Fund               |            334 | 2.5%         |
| Preferred Stock    |            431 | 3.23%        |
| Right              |            121 | 0.91%        |
| Structured Product |            155 | 1.16%        |
| Test               |             58 | 0.43%        |
| Unit               |            305 | 2.28%        |
| Unknown            |              1 | 0.01%        |
| Warrant            |            416 | 3.12%        |
| Total              |          13350 | 100%         |


Consists of 2 Databases

* `NYSE_TEXAS`  - Tick Data
* `NYSE_TEXAS_DAILY`  - End of Day Metrics




## NYSE_TEXAS

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* IND - Indicative pricing, e.g. indicative auction prices and imbalance
* MKT - Market phase / instrument status information
* PRL_FULL - Full orderbook data, showing updates to each individual order (MBO)
* QTE - Best bid / offer quotes
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades





## NYSE_TEXAS_DAILY

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* STAT - Static data, e.g. ISIN, description, security type


