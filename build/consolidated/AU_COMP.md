# Australian Consolidated Equities

Consolidated trades, NBBO, exchange quotes and bars for Australian equities from the ASX and TMX Australia Exchange (formerly Cboe Australia and Chi-X Australia), with history from May 2008. Combining both venues gives the complete picture of trading in ASX-listed stocks, ETFs and warrants. Covered stocks include constituents of the S&P/ASX 200 and All Ordinaries.

* MIC List: XASX XASC CHIA
* Country: Australia [AU]
* Mkt Hours: 08:00-17:00
* Time Zone: Australia/Sydney
* Start Date: 20080506
* Real Time Available: No
* Bars Available: Yes
* Book Depth Available: No
* Timestamp Type: Arrival
* Key Indices: S&P ASX 200



Details are provided below

* `Table Schemas for AU_COMP`
* `Field Enumerations for AU_COMP`
* `Trading Hours for AU_COMP`
* `Recent Holidays for AU_COMP`



Includes the following coverage:

#### AU_COMP -  Coverage

| Security Type      |   # of Symbols | % of Total   |
|--------------------|----------------|--------------|
| Bond               |              6 | 0.21%        |
| Convertible Bond   |             36 | 1.27%        |
| Depository Receipt |             73 | 2.57%        |
| ETF                |            435 | 15.3%        |
| ETP                |             87 | 3.06%        |
| Equity             |           1805 | 63.49%       |
| Unknown            |            107 | 3.76%        |
| Warrant            |            294 | 10.34%       |
| Total              |           2843 | 100%         |


Consists of 3 Databases

* `AU_COMP`  - Tick Data
* `AU_COMP_BARS`  - 1 Minute Bars
* `AU_COMP_DAILY`  - End of Day Metrics




## AU_COMP

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* NBBO - National Best Bid / Offer quotes
* QTE - Best bid / offer quotes
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades





## AU_COMP_BARS

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* QTE_1M - 1-minute quote bars
* TRD_1D - Daily trade bars
* TRD_1M - 1-minute trade bars
* VWAP_1H - 1-hour VWAP bars





## AU_COMP_DAILY

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* STAT - Static data, e.g. ISIN, description, security type


