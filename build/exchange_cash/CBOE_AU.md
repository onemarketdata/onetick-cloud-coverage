# TMX Australia (formerly Cboe Australia) (CXA)

Trades, quotes and bars from TMX Australia Exchange (formerly Cboe Australia and before that Chi-X Australia), Australia’s alternative trading venue to the ASX, with history from June 2016. TMX Group acquired the exchange from Cboe in July 2026. It trades ASX-listed equities and ETFs and also lists its own ETFs, warrants and structured products. Covered stocks include constituents of the S&P/ASX 200.  A consolidated tape for both Australian equity markets is provided in the AU_COMP dataset.

* MIC List: CHIA
* Country: Australia [AU]
* Mkt Hours: 08:00-17:00
* Time Zone: Australia/Sydney
* Start Date: 20160614
* Real Time Available: No
* Bars Available: Yes
* Book Depth Available: No
* Timestamp Type: Arrival
* Key Indices: S&P ASX 200



Details are provided below

* `Table Schemas for CBOE_AU`
* `Field Enumerations for CBOE_AU`
* `Trading Hours for CBOE_AU`
* `Recent Holidays for CBOE_AU`



Includes the following coverage:

#### CBOE_AU -  Coverage

| Security Type      |   # of Symbols | % of Total   |
|--------------------|----------------|--------------|
| Depository Receipt |             73 | 2.02%        |
| ETF                |            518 | 14.34%       |
| Equity             |           1777 | 49.18%       |
| Preferred Stock    |             36 | 1.0%         |
| Unknown            |             23 | 0.64%        |
| Warrant            |           1186 | 32.83%       |
| Total              |           3613 | 100%         |


Consists of 3 Databases

* `CBOE_AU`  - Tick Data
* `CBOE_AU_BARS`  - 1 Minute Bars
* `CBOE_AU_DAILY`  - End of Day Metrics




## CBOE_AU

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* QTE - Best bid / offer quotes
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades





## CBOE_AU_BARS

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* QTE_1M - 1-minute quote bars
* TRD_1D - Daily trade bars
* TRD_1M - 1-minute trade bars
* VWAP_1H - 1-hour VWAP bars





## CBOE_AU_DAILY

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* STAT - Static data, e.g. ISIN, description, security type


