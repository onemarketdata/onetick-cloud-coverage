# BSE (Bombay Stock Exchange)

Trades, quotes and bars from BSE (formerly the Bombay Stock Exchange), with equities history from September 2014 and futures and options from February 2026. Located on Dalal Street in Mumbai, BSE is one of India’s largest securities markets. Its benchmark is the Sensex, a free-float market-weighted index of 30 well-established Indian companies, and its derivatives segment includes index futures and options.

* MIC List: XBOM BSME
* Country: India [IN]
* Mkt Hours: 08:00-17:00
* Time Zone: Asia/Kolkata
* Start Date: 20140930 - Equities, 20260209 - Derivatives
* Real Time Available: No
* Bars Available: Yes
* Book Depth Available: No
* Timestamp Type: Arrival
* Key Indices: Nifty 50 [NSE_CASH::NIFTY50]



Details are provided below

* `Table Schemas for BSE`
* `Field Enumerations for BSE`
* `Trading Hours for BSE`
* `Recent Holidays for BSE`



Includes the following coverage:

#### BSE -  Coverage

| Security Type   |   # of Symbols | % of Total   |
|-----------------|----------------|--------------|
| Bond            |             10 | 0.02%        |
| Corporate Bond  |          10528 | 16.52%       |
| ETF             |            119 | 0.19%        |
| Equity          |           6801 | 10.67%       |
| Future          |            657 | 1.03%        |
| Futures Spread  |             63 | 0.1%         |
| Government Bond |           2732 | 4.29%        |
| Option          |          40842 | 64.11%       |
| Option Spread   |            793 | 1.24%        |
| Unknown         |           1165 | 1.83%        |
| Total           |          63710 | 100%         |


Consists of 3 Databases

* `BSE`  - Tick Data
* `BSE_BARS`  - 1 Minute Bars
* `BSE_DAILY`  - End of Day Metrics




## BSE

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* IND - Indicative pricing, e.g. indicative auction prices and imbalance
* MKT - Market phase / instrument status information
* QTE - Best bid / offer quotes
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades





## BSE_BARS

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* MKT - Market phase / instrument status information
* QTE_1M - 1-minute quote bars
* TRD_1D - Daily trade bars
* TRD_1M - 1-minute trade bars
* VWAP_1H - 1-hour VWAP bars





## BSE_DAILY

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* STAT - Static data, e.g. ISIN, description, security type


