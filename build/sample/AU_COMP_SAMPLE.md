# Australian Consolidated Equities Sample

A sample of the AU_COMP consolidated tape database covering a subset of symbols across all Australian equity venues (ASX and Cboe Australia), between January 2, 2024 and March 31, 2024. It includes consolidated trades, NBBO, quotes and bars, so you can test cross-venue analysis of ASX-listed stocks before subscribing to the full history from 2008. The full database covers constituents of the S&P/ASX 200 and All Ordinaries.

* MIC List: XASX XASC CHIA
* Country: Australia [AU]
* Mkt Hours: 08:00-17:00
* Time Zone: Australia/Sydney
* Start Date: 20240102
* Real Time Available: No
* Bars Available: Yes
* Book Depth Available: No
* Timestamp Type: Arrival
* Key Indices: S&P ASX 200



Details are provided below

* `Table Schemas for AU_COMP_SAMPLE`
* `Field Enumerations for AU_COMP_SAMPLE`
* `Trading Hours for AU_COMP_SAMPLE`
* `Recent Holidays for AU_COMP_SAMPLE`



Includes the following coverage:

#### AU_COMP_SAMPLE -  Coverage

| Security Type   |   # of Symbols | % of Total   |
|-----------------|----------------|--------------|
|                 |              4 | 0.15%        |
| ETF             |            231 | 8.6%         |
| ETP             |             98 | 3.65%        |
| Equity          |           2006 | 74.66%       |
| Preferred Stock |             49 | 1.82%        |
| Warrant         |            299 | 11.13%       |
| Total           |           2687 | 100%         |


Consists of 3 Databases

* `AU_COMP_SAMPLE`  - Tick Data
* `AU_COMP_SAMPLE_BARS`  - 1 Minute Bars
* `AU_COMP_SAMPLE_DAILY`  - End of Day Metrics




## AU_COMP_SAMPLE

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* NBBO - National Best Bid / Offer quotes
* QTE - Best bid / offer quotes
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades





## AU_COMP_SAMPLE_BARS

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* QTE_1M - 1-minute quote bars
* TRD_1D - Daily trade bars
* TRD_1M - 1-minute trade bars
* VWAP_1H - 1-hour VWAP bars





## AU_COMP_SAMPLE_DAILY

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* STAT - Static data, e.g. ISIN, description, security type


