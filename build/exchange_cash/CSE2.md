# CSE2 Exchange

Trades, Quotes and Book depth from CSE2, a second order book operated by the Canadian Securities Exchange, with history from November 2022. CSE2 is an unprotected market, meaning its quotes are not protected under Canada’s order protection rule, and it trades securities listed on the CSE and other Canadian marketplaces.   A consolidated tape for all Canadian equity markets is provided in the CA_COMP dataset.

* MIC List: CSE2
* Country: Canada [CA]
* Mkt Hours: 09:00-16:00
* Time Zone: America/Toronto
* Start Date: 20221117
* Real Time Available: No
* Bars Available: No
* Book Depth Available: Yes
* Timestamp Type: Arrival
* Key Indices: S&P/TSX Composite Index [TDI_IDX::TS], S&P/TSX 60 [TSX_IDX::TX60]



Details are provided below

* `Table Schemas for CSE2`
* `Field Enumerations for CSE2`
* `Trading Hours for CSE2`
* `Recent Holidays for CSE2`



Includes the following coverage:

#### CSE2 -  Coverage

| Security Type      |   # of Symbols | % of Total   |
|--------------------|----------------|--------------|
| Debenture          |             61 | 1.0%         |
| Depositary Receipt |            219 | 3.59%        |
| ETF                |           2175 | 35.7%        |
| ETN                |              1 | 0.02%        |
| Equity             |           3249 | 53.33%       |
| Preferred Stock    |            305 | 5.01%        |
| Right              |              6 | 0.1%         |
| Test               |             11 | 0.18%        |
| Unknown            |              3 | 0.05%        |
| Warrant            |             62 | 1.02%        |
| Total              |           6092 | 100%         |


Consists of 2 Databases

* `CSE2`  - Tick Data
* `CSE2_DAILY`  - End of Day Metrics




## CSE2

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* MKT - Market phase / instrument status information
* PRL_FULL - Full orderbook data, showing updates to each individual order (MBO)
* QTE - Best bid / offer quotes
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades





## CSE2_DAILY

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* STAT - Static data, e.g. ISIN, description, security type


