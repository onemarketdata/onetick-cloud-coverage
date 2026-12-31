# B3 (Bovespa) - Equities + Equity Options

Trades, quotes and bars for B3’s equities segment (formerly Bovespa), Brazil’s stock exchange, covering stocks, ETFs, BDRs and equity options, with equities from May 2008 and indices from January 2014. Index data includes the Ibovespa, Brazil’s main equity benchmark, and other B3 indices.

* MIC List: BVMF
* Country: Brazil [BR]
* Mkt Hours: 08:00-17:00
* Time Zone: America/Sao_Paulo
* Start Date: 20080506 - Equities, 20140120 - Indices
* Real Time Available: No
* Bars Available: Yes
* Book Depth Available: No
* Timestamp Type: Arrival
* Key Indices: Ibovespa [BRAZIL_EQ::IBOV]



Details are provided below

* `Table Schemas for BRAZIL_EQ`
* `Field Enumerations for BRAZIL_EQ`
* `Trading Hours for BRAZIL_EQ`
* `Recent Holidays for BRAZIL_EQ`



Includes the following coverage:

#### BRAZIL_EQ -  Coverage

| Security Type      |   # of Symbols | % of Total   |
|--------------------|----------------|--------------|
| Corporate Bond     |             16 | 0.02%        |
| Depository Receipt |           1141 | 1.17%        |
| ETF                |            257 | 0.26%        |
| Equity             |           4350 | 4.47%        |
| Forward            |            852 | 0.88%        |
| Index              |            142 | 0.15%        |
| Option             |          90094 | 92.63%       |
| Preferred Stock    |            236 | 0.24%        |
| Right              |             10 | 0.01%        |
| Test               |             62 | 0.06%        |
| Unit               |             41 | 0.04%        |
| Unknown            |             10 | 0.01%        |
| Warrant            |             52 | 0.05%        |
| Total              |          97263 | 100%         |


Consists of 3 Databases

* `BRAZIL_EQ`  - Tick Data
* `BRAZIL_EQ_BARS`  - 1 Minute Bars
* `BRAZIL_EQ_DAILY`  - End of Day Metrics




## BRAZIL_EQ

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* IDX - Index values
* IND - Indicative pricing, e.g. indicative auction prices and imbalance
* MKT - Market phase / instrument status information
* QTE - Best bid / offer quotes
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades
* TRD_ODD_LOT - Trades from the odd lot book





## BRAZIL_EQ_BARS

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* MKT - Market phase / instrument status information
* QTE_1M - 1-minute quote bars
* TRD_1D - Daily trade bars
* TRD_1M - 1-minute trade bars
* VWAP_1H - 1-hour VWAP bars





## BRAZIL_EQ_DAILY

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* STAT - Static data, e.g. ISIN, description, security type


