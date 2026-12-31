# Budapest Stock Exchange

Trades, quotes and bars from the Budapest Stock Exchange (BÉT), Hungary’s stock exchange, with history from January 2014. It includes the regulated market, the BETa market (where foreign stocks already listed elsewhere in the EU trade in forints) and the Xtend market for smaller companies. Covered stocks include constituents of the BUX index.

* MIC List: XBUD BETA XTND
* Country: Hungary [HU]
* Mkt Hours: 08:00-17:00
* Time Zone: Europe/Budapest
* Start Date: 20140102
* Real Time Available: No
* Bars Available: Yes
* Book Depth Available: No
* Timestamp Type: Arrival
* Key Indices: Budapest Index [TDI_IDX::UO]



Details are provided below

* `Table Schemas for BUDAPEST`
* `Field Enumerations for BUDAPEST`
* `Trading Hours for BUDAPEST`
* `Recent Holidays for BUDAPEST`



Includes the following coverage:

#### BUDAPEST -  Coverage

| Security Type      |   # of Symbols | % of Total   |
|--------------------|----------------|--------------|
| Bond               |             52 | 1.03%        |
| Corporate Bond     |            349 | 6.93%        |
| ETF                |             42 | 0.83%        |
| Equity             |             91 | 1.81%        |
| Future             |            811 | 16.1%        |
| Government Bond    |             48 | 0.95%        |
| Investment Fund    |             10 | 0.2%         |
| Option             |           3321 | 65.93%       |
| Structured Product |            313 | 6.21%        |
| Total              |           5037 | 100%         |


Consists of 3 Databases

* `BUDAPEST`  - Tick Data
* `BUDAPEST_BARS`  - 1 Minute Bars
* `BUDAPEST_DAILY`  - End of Day Metrics




## BUDAPEST

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* IND - Indicative pricing, e.g. indicative auction prices and imbalance
* MKT - Market phase / instrument status information
* QTE - Best bid / offer quotes
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades





## BUDAPEST_BARS

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* MKT - Market phase / instrument status information
* QTE_1M - 1-minute quote bars
* TRD_1D - Daily trade bars
* TRD_1M - 1-minute trade bars
* VWAP_1H - 1-hour VWAP bars





## BUDAPEST_DAILY

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* STAT - Static data, e.g. ISIN, description, security type


