# Cboe BYX

Trades, Quotes, Auction Imbalances and Book depth from Cboe BYX, one of Cboe Global Markets’ four US equities exchanges, with history from May 2025. BYX runs its own order book for NMS securities and is known for its inverted (taker-maker) pricing model, which charges a fee for providing liquidity and pays a rebate for removing it, attracting order flow that wants queue priority. Full L1 history for Cboe BYX from the Consolidated Tape is available in the US_COMP dataset.

* MIC List: BATY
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

* `Table Schemas for BYX`
* `Field Enumerations for BYX`
* `Trading Hours for BYX`
* `Recent Holidays for BYX`



Includes the following coverage:

#### BYX -  Coverage

| Security Type      |   # of Symbols | % of Total   |
|--------------------|----------------|--------------|
| ADR                |            404 | 3.03%        |
| Corporate Bond     |             55 | 0.41%        |
| ETF                |           5726 | 42.98%       |
| ETN                |             45 | 0.34%        |
| ETV                |             90 | 0.68%        |
| Equity             |           5204 | 39.07%       |
| Fund               |            334 | 2.51%        |
| Preferred Stock    |            431 | 3.24%        |
| Right              |            121 | 0.91%        |
| Structured Product |            155 | 1.16%        |
| Test               |             26 | 0.2%         |
| Unit               |            305 | 2.29%        |
| Unknown            |             10 | 0.08%        |
| Warrant            |            415 | 3.12%        |
| Total              |          13321 | 100%         |


Consists of 2 Databases

* `BYX`  - Tick Data
* `BYX_DAILY`  - End of Day Metrics




## BYX

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* IND - Indicative pricing, e.g. indicative auction prices and imbalance
* MKT - Market phase / instrument status information
* PRL_FULL - Full orderbook data, showing updates to each individual order (MBO)
* QTE - Best bid / offer quotes
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades





## BYX_DAILY

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* STAT - Static data, e.g. ISIN, description, security type


