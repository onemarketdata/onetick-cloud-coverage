# Taipei Exchange

Trades, quotes and bars from the Taipei Exchange (TPEx), Taiwan’s over-the-counter market, with history from June 2016. TPEx lists many small- and mid-cap technology companies as well as bonds and ETFs. Index data includes the TPEx Index.   A consolidated tape for both Taiwanese equity markets is provided in the TW_COMP dataset.

* MIC List: ROCO
* Country: Taiwan [TW]
* Mkt Hours: 08:00-17:00
* Time Zone: Asia/Taipei
* Start Date: 20160602
* Real Time Available: No
* Bars Available: Yes
* Book Depth Available: No
* Timestamp Type: Arrival
* Key Indices: TAIEX [TWSE_IDX::IX0001], FTSE TWSE Taiwan 50 [TWSE_IDX::TW50]



Details are provided below

* `Table Schemas for TAIPEI`
* `Field Enumerations for TAIPEI`
* `Trading Hours for TAIPEI`
* `Recent Holidays for TAIPEI`



Includes the following coverage:

#### TAIPEI -  Coverage

| Security Type   |   # of Symbols | % of Total   |
|-----------------|----------------|--------------|
| Corporate Bond  |            394 | 2.67%        |
| ETF             |            117 | 0.79%        |
| ETN             |              6 | 0.04%        |
| Equity          |           1279 | 8.66%        |
| Index           |            100 | 0.68%        |
| Investment Fund |              3 | 0.02%        |
| Preferred Stock |              1 | 0.01%        |
| Unknown         |             34 | 0.23%        |
| Warrant         |          12829 | 86.9%        |
| Total           |          14763 | 100%         |


Consists of 3 Databases

* `TAIPEI`  - Tick Data
* `TAIPEI_BARS`  - 1 Minute Bars
* `TAIPEI_DAILY`  - End of Day Metrics




## TAIPEI

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* IDX - Index values
* IND - Indicative pricing, e.g. indicative auction prices and imbalance
* MKT - Market phase / instrument status information
* QTE - Best bid / offer quotes
* QTE_ODD_LOT - BBO quotes from the Odd Lot book, for exchanges that have a separate order book for odd lots
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades





## TAIPEI_BARS

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* MKT - Market phase / instrument status information
* QTE_1M - 1-minute quote bars
* TRD_1D - Daily trade bars
* TRD_1M - 1-minute trade bars
* VWAP_1H - 1-hour VWAP bars





## TAIPEI_DAILY

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* STAT - Static data, e.g. ISIN, description, security type


