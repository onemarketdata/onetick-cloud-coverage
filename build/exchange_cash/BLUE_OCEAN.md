# Blue Ocean ATS

Trades, Quotes, Auction Imbalances, and Book depth from Blue Ocean ATS (BOATS), with history from December 2025. Operated by Blue Ocean Technologies, BOATS launched in 2021 as the first US alternative trading system built for overnight trading of NMS stocks. It runs from 8 PM to 4 AM ET, Sunday to Thursday, bridging the gap between US sessions when Asian markets are most active.

* MIC List: OCEA
* Country: USA United States [US]
* Mkt Hours: 20:00-04:00
* Time Zone: America/New_York
* Start Date: 20251211
* Real Time Available: No
* Bars Available: No
* Book Depth Available: Yes
* Timestamp Type: Arrival
* Key Indices: S&P 500 Index [TDI_IDX::SP], Dow Jones Industrial Average Index [TDI_IDX::DJ], NASDAQ 100 Index [TDI_IDX::ND], NASDAQ Composite Index [TDI_IDX::NC]



Details are provided below

* `Table Schemas for BLUE_OCEAN`
* `Field Enumerations for BLUE_OCEAN`
* `Trading Hours for BLUE_OCEAN`
* `Recent Holidays for BLUE_OCEAN`



Includes the following coverage:

#### BLUE_OCEAN -  Coverage

| Security Type      |   # of Symbols | % of Total   |
|--------------------|----------------|--------------|
| ADR                |            404 | 3.02%        |
| Corporate Bond     |             55 | 0.41%        |
| ETF                |           5729 | 42.88%       |
| ETN                |             45 | 0.34%        |
| ETV                |             90 | 0.67%        |
| Equity             |           5206 | 38.97%       |
| Fund               |            334 | 2.5%         |
| Preferred Stock    |            431 | 3.23%        |
| Right              |            121 | 0.91%        |
| Structured Product |            155 | 1.16%        |
| Test               |             58 | 0.43%        |
| Unit               |            305 | 2.28%        |
| Unknown            |             11 | 0.08%        |
| Warrant            |            416 | 3.11%        |
| Total              |          13360 | 100%         |


Consists of 2 Databases

* `BLUE_OCEAN`  - Tick Data
* `BLUE_OCEAN_DAILY`  - End of Day Metrics




## BLUE_OCEAN

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* MKT - Market phase / instrument status information
* PRL_FULL - Full orderbook data, showing updates to each individual order (MBO)
* QTE - Best bid / offer quotes
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades





## BLUE_OCEAN_DAILY

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* STAT - Static data, e.g. ISIN, description, security type


