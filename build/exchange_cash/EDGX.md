# Cboe EDGX

Trades, Quotes and Book depth from the Cboe EDGX Equities Exchange, operated by Cboe Global Markets, with history from May 2025. EDGX is known for its early trading session starting at 4:00 a.m. ET, where it holds a large share of pre-market volume, and for Retail Priority, which places attested retail investors’ displayed orders ahead of other orders at the same price. Full L1 history for Cboe EDGX from the Consolidated Tape is available in the US_COMP dataset.

* MIC List: EDGX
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

* `Table Schemas for EDGX`
* `Field Enumerations for EDGX`
* `Trading Hours for EDGX`
* `Recent Holidays for EDGX`



Includes the following coverage:

#### EDGX -  Coverage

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

* `EDGX`  - Tick Data
* `EDGX_DAILY`  - End of Day Metrics




## EDGX

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* MKT - Market phase / instrument status information
* PRL_FULL - Full orderbook data, showing updates to each individual order (MBO)
* QTE - Best bid / offer quotes
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades





## EDGX_DAILY

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* STAT - Static data, e.g. ISIN, description, security type


