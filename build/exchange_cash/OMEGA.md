# Omega ATS

Trades, Quotes and Book depth from Omega ATS, a Canadian alternative trading system that trades TSX- and TSX Venture-listed securities, with history from October 2017. Omega ATS is operated by Tradelogiq Markets (formerly Omega Securities), which also runs Lynx ATS, and is known for its inverted taker-maker pricing. Combined with the other Canadian venue databases, or CA_COMP for consolidated data, it shows how liquidity in Canadian stocks such as S&P/TSX 60 constituents is split across marketplaces.   A consolidated tape for all Canadian equity markets is provided in the CA_COMP dataset.

* MIC List: OMGA
* Country: Canada [CA]
* Mkt Hours: 09:00-16:00
* Time Zone: America/Toronto
* Start Date: 20171023
* Real Time Available: No
* Bars Available: No
* Book Depth Available: Yes
* Timestamp Type: Arrival
* Key Indices: S&P/TSX Composite Index [TDI_IDX::TS], S&P/TSX 60 [TSX_IDX::TX60]



Details are provided below

* `Table Schemas for OMEGA`
* `Field Enumerations for OMEGA`
* `Trading Hours for OMEGA`
* `Recent Holidays for OMEGA`



Includes the following coverage:

#### OMEGA -  Coverage

| Security Type      |   # of Symbols | % of Total   |
|--------------------|----------------|--------------|
| Debenture          |             59 | 0.98%        |
| Depositary Receipt |            219 | 3.62%        |
| ETF                |           2175 | 35.96%       |
| Equity             |           3222 | 53.27%       |
| Preferred Stock    |            304 | 5.03%        |
| Right              |              4 | 0.07%        |
| Unknown            |              4 | 0.07%        |
| Warrant            |             62 | 1.02%        |
| Total              |           6049 | 100%         |


Consists of 2 Databases

* `OMEGA`  - Tick Data
* `OMEGA_DAILY`  - End of Day Metrics




## OMEGA

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* MKT - Market phase / instrument status information
* PRL_FULL - Full orderbook data, showing updates to each individual order (MBO)
* QTE - Best bid / offer quotes
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades





## OMEGA_DAILY

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* STAT - Static data, e.g. ISIN, description, security type


