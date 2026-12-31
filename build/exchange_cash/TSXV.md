# TSX Venture Exchange

Trades, quotes, bars and book depth from the TSX Venture Exchange, Canada’s market for early-stage and small-cap companies, with history from November 2017. It lists many junior mining and exploration companies and also covers the NEX board for companies that no longer meet TSXV listing requirements. Covered stocks include constituents of the S&P/TSX Venture Composite.   A consolidated tape for all Canadian equity markets is provided in the CA_COMP dataset.

* MIC List: XTSX XTNX
* Country: Canada [CA]
* Mkt Hours: 09:00-16:00
* Time Zone: America/Toronto
* Start Date: 20171101
* Real Time Available: No
* Bars Available: Yes
* Book Depth Available: Yes
* Timestamp Type: Arrival
* Key Indices: S&P/TSX Composite Index [TDI_IDX::TS], S&P/TSX 60 [TSX_IDX::TX60]



Details are provided below

* `Table Schemas for TSXV`
* `Field Enumerations for TSXV`
* `Trading Hours for TSXV`
* `Recent Holidays for TSXV`



Includes the following coverage:

#### TSXV -  Coverage

| Security Type   |   # of Symbols | % of Total   |
|-----------------|----------------|--------------|
| Debenture       |              3 | 0.17%        |
| Equity          |           1671 | 95.87%       |
| Fund            |              2 | 0.11%        |
| Preferred Stock |              7 | 0.4%         |
| REIT            |              7 | 0.4%         |
| Right           |              3 | 0.17%        |
| Test            |             12 | 0.69%        |
| Unknown         |              1 | 0.06%        |
| Warrant         |             37 | 2.12%        |
| Total           |           1743 | 100%         |


Consists of 3 Databases

* `TSXV`  - Tick Data
* `TSXV_BARS`  - 1 Minute Bars
* `TSXV_DAILY`  - End of Day Metrics




## TSXV

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* IND - Indicative pricing, e.g. indicative auction prices and imbalance
* MKT - Market phase / instrument status information
* PRL_FULL - Full orderbook data, showing updates to each individual order (MBO)
* QTE - Best bid / offer quotes
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades





## TSXV_BARS

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* MKT - Market phase / instrument status information
* QTE_1M - 1-minute quote bars
* TRD_1D - Daily trade bars
* TRD_1M - 1-minute trade bars
* VWAP_1H - 1-hour VWAP bars





## TSXV_DAILY

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* STAT - Static data, e.g. ISIN, description, security type


