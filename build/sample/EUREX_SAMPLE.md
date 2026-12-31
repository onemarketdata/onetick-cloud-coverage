# Eurex Sample

A sample of the Eurex database covering a subset of symbols between January 2, 2024 and March 31, 2024. Eurex is the derivatives exchange of Deutsche Boerse Group and Europe’s largest futures and options market. The sample includes trades, quotes and bars for futures, options and spreads on FDAX (DAX), FESX (EURO STOXX 50) and FTUK (FTSE 100), Eurex’s benchmark equity index contracts.

* MIC List: XEUR
* Country: Germany [DE]
* Mkt Hours: 08:00-17:00
* Time Zone: Europe/Berlin
* Start Date: 20240102
* Real Time Available: No
* Bars Available: Yes
* Book Depth Available: No
* Timestamp Type: Arrival
* Key Indices:



Details are provided below

* `Table Schemas for EUREX_SAMPLE`
* `Field Enumerations for EUREX_SAMPLE`
* `Trading Hours for EUREX_SAMPLE`
* `Recent Holidays for EUREX_SAMPLE`



Includes the following coverage:

#### EUREX_SAMPLE -  Coverage

| Security Type   |   # of Symbols | % of Total   |
|-----------------|----------------|--------------|
| Future          |             25 | 100.0%       |
| Total           |             25 | 100%         |


Consists of 2 Databases

* `EUREX_SAMPLE`  - Tick Data
* `EUREX_SAMPLE_BARS`  - 1 Minute Bars




## EUREX_SAMPLE

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* IND - Indicative pricing, e.g. indicative auction prices and imbalance
* MKT - Market phase / instrument status information
* QTE - Best bid / offer quotes
* SEC_GROUP -  Group Reference
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades





## EUREX_SAMPLE_BARS

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* MKT - Market phase / instrument status information
* QTE_1M - 1-minute quote bars
* TRD_1D - Daily trade bars
* TRD_1M - 1-minute trade bars
* VWAP_1H - 1-hour VWAP bars


