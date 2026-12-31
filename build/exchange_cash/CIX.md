# CIX Trading

Trades, Quotes and Book depth from CIX Trading, a Toronto-based alternative trading system (ATS) and Canadian equity marketplace that launched live trading on September 2026.   A consolidated tape for all Canadian equity markets is provided in the CA_COMP dataset.

* MIC List: ASPC ASPV INCC
* Country: Canada [CA]
* Mkt Hours: 09:00-16:00
* Time Zone: America/Toronto
* Start Date: 20261123
* Real Time Available: No
* Bars Available: No
* Book Depth Available: Yes
* Timestamp Type: Arrival
* Key Indices: S&P/TSX Composite Index [TDI_IDX::TS], S&P/TSX 60 [TSX_IDX::TX60]



Details are provided below

* `Table Schemas for CIX`
* `Field Enumerations for CIX`
* `Trading Hours for CIX`
* `Recent Holidays for CIX`



Includes the following coverage:

#### CIX -  Coverage

| Security Type   |   # of Symbols | % of Total   |
|-----------------|----------------|--------------|
| Total           |           6092 | 100%         |


Consists of 2 Databases

* `CIX`  - Tick Data
* `CIX_DAILY`  - End of Day Metrics




## CIX

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* MKT - Market phase / instrument status information
* STAT - Static data, e.g. ISIN, description, security type
* PRL_FULL - Full orderbook data, showing updates to each individual order (MBO)
* QTE - Best bid / offer quotes
* TRD - Trades





## CIX_DAILY

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* STAT - Static data, e.g. ISIN, description, security type


