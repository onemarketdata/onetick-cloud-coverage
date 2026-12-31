# Bucharest Stock Exchange

Trades and quotes from the Bucharest Stock Exchange (BVB), Romania’s stock exchange, with history from December 2014, covering its regulated market and alternative trading system. Index data is included, such as the BET index of the most traded Romanian companies.

* MIC List: XBSE XCAN
* Country: Romania [RO]
* Mkt Hours: 08:00-17:00
* Time Zone: Europe/Bucharest
* Start Date: 20141215
* Real Time Available: No
* Bars Available: No
* Book Depth Available: No
* Timestamp Type: Arrival
* Key Indices: BET [BUCHAREST::BET]



Details are provided below

* `Table Schemas for BUCHAREST`
* `Field Enumerations for BUCHAREST`
* `Trading Hours for BUCHAREST`
* `Recent Holidays for BUCHAREST`



Includes the following coverage:

#### BUCHAREST -  Coverage

| Security Type      |   # of Symbols | % of Total   |
|--------------------|----------------|--------------|
| Bond               |            262 | 29.34%       |
| ETF                |             11 | 1.23%        |
| Equity             |            348 | 38.97%       |
| Index              |             14 | 1.57%        |
| Investment Fund    |              3 | 0.34%        |
| Structured Product |            255 | 28.56%       |
| Total              |            893 | 100%         |


Consists of 2 Databases

* `BUCHAREST`  - Tick Data
* `BUCHAREST_DAILY`  - End of Day Metrics




## BUCHAREST

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* IDX - Index values
* IND - Indicative pricing, e.g. indicative auction prices and imbalance
* MKT - Market phase / instrument status information
* QTE - Best bid / offer quotes
* QTE_AUCT - BBO quotes for trading in a special auction book (e.g. for public offerings held outside the main orderbook)
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades





## BUCHAREST_DAILY

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* STAT - Static data, e.g. ISIN, description, security type


