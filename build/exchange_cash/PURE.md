# CSE - TSX/Venture Listed (formerly Pure Trading)

Trades, Quotes and Book depth from the Canadian Securities Exchange’s PURE order book (formerly Pure Trading), with history from May 2017. Unlike the CSE database, PURE covers trading in securities listed on the TSX and TSX Venture rather than CSE listings. Use it with CSE and CSE2 to cover all of the Canadian Securities Exchange’s books.

* MIC List: PURE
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

* `Table Schemas for PURE`
* `Field Enumerations for PURE`
* `Trading Hours for PURE`
* `Recent Holidays for PURE`



Includes the following coverage:

#### PURE -  Coverage

| Security Type      |   # of Symbols | % of Total   |
|--------------------|----------------|--------------|
| Debenture          |             60 | 1.12%        |
| Depositary Receipt |            219 | 4.08%        |
| ETF                |           2175 | 40.5%        |
| Equity             |           2540 | 47.29%       |
| Preferred Stock    |            303 | 5.64%        |
| Right              |              6 | 0.11%        |
| Test               |             11 | 0.2%         |
| Unknown            |              2 | 0.04%        |
| Warrant            |             55 | 1.02%        |
| Total              |           5371 | 100%         |


Consists of 2 Databases

* `PURE`  - Tick Data
* `PURE_DAILY`  - End of Day Metrics




## PURE

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* IND - Indicative pricing, e.g. indicative auction prices and imbalance
* MKT - Market phase / instrument status information
* PRL_FULL - Full orderbook data, showing updates to each individual order (MBO)
* QTE - Best bid / offer quotes
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades





## PURE_DAILY

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* STAT - Static data, e.g. ISIN, description, security type


