# National Stock Exchange of India - Derivatives

Futures, options and spreads with Trades, Quotes, bars and book depth from the derivatives segment of the National Stock Exchange of India (NSE), with futures from December 2009 and options from January 2026. Based in Mumbai, NSE has been ranked the world’s largest derivatives exchange by number of contracts traded for several consecutive years, driven by options on the Nifty 50 and Nifty Bank indices. It also lists single-stock futures and options and currency derivatives.

* MIC List: XNSE
* Country: India [IN]
* Mkt Hours: 08:00-17:00
* Time Zone: Asia/Kolkata
* Start Date: 20091211 - Futures, 20260101 - Options
* Real Time Available: No
* Bars Available: Yes
* Book Depth Available: Yes
* Timestamp Type: Arrival (from 20091211), Exchange (Matching Engine) from 20260101
* Key Indices:



Details are provided below

* `Table Schemas for NSE_FUT`
* `Field Enumerations for NSE_FUT`
* `Trading Hours for NSE_FUT`
* `Recent Holidays for NSE_FUT`



Includes the following coverage:

#### NSE_FUT -  Coverage

| Security Type   |   # of Symbols | % of Total   |
|-----------------|----------------|--------------|
| Future          |            669 | 2.01%        |
| Futures Spread  |            416 | 1.25%        |
| Option          |          32144 | 96.73%       |
| Total           |          33229 | 100%         |


Consists of 3 Databases

* `NSE_FUT`  - Tick Data
* `NSE_FUT_BARS`  - 1 Minute Bars
* `NSE_FUT_DAILY`  - End of Day Metrics




## NSE_FUT

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* PRL_FULL - Full orderbook data, showing updates to each individual order (MBO)
* QTE - Best bid / offer quotes
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades





## NSE_FUT_BARS

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* QTE_1M - 1-minute quote bars
* TRD_1D - Daily trade bars
* TRD_1M - 1-minute trade bars
* VWAP_1H - 1-hour VWAP bars





## NSE_FUT_DAILY

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* STAT - Static data, e.g. ISIN, description, security type


