# New Zealand Exchange (NZX)

Trades, quotes and bars from NZX, New Zealand’s stock exchange, with history from December 2014, covering the NZX Main Board, debt market and funds. Covered stocks include constituents of the S&P/NZX 50; index values are in NZX_IDX.

* MIC List: XNZE
* Country: New Zealand [NZ]
* Mkt Hours: 08:00-17:00
* Time Zone: Pacific/Auckland
* Start Date: 20141202
* Real Time Available: No
* Bars Available: Yes
* Book Depth Available: No
* Timestamp Type: Arrival
* Key Indices: S&P/NZX 50 [NZX_IDX::NZ50]



Details are provided below

* `Table Schemas for NZX`
* `Field Enumerations for NZX`
* `Trading Hours for NZX`
* `Recent Holidays for NZX`



Includes the following coverage:

#### NZX -  Coverage

| Security Type   |   # of Symbols | % of Total   |
|-----------------|----------------|--------------|
| Bond            |             16 | 8.21%        |
| ETF             |             44 | 22.56%       |
| Equity          |            123 | 63.08%       |
| Fund            |              5 | 2.56%        |
| Preferred Stock |              1 | 0.51%        |
| Right           |              1 | 0.51%        |
| Warrant         |              5 | 2.56%        |
| Total           |            195 | 100%         |


Consists of 3 Databases

* `NZX`  - Tick Data
* `NZX_BARS`  - 1 Minute Bars
* `NZX_DAILY`  - End of Day Metrics




## NZX

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* IND - Indicative pricing, e.g. indicative auction prices and imbalance
* MKT - Market phase / instrument status information
* QTE - Best bid / offer quotes
* TRD - Trades
* STAT - Static data, e.g. ISIN, description, security type





## NZX_BARS

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* MKT - Market phase / instrument status information
* QTE_1M - 1-minute quote bars
* TRD_1D - Daily trade bars
* TRD_1M - 1-minute trade bars
* VWAP_1H - 1-hour VWAP bars





## NZX_DAILY

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* STAT - Static data, e.g. ISIN, description, security type


