# Singapore Exchange - Equity + Fixed Income Derivatives

Futures and spreads with Trades, Quotes and bars from SGX’s equity and fixed income derivatives, with history from May 2011. SGX is a major hub for offshore Asian index futures, including FTSE China A50, Nikkei 225, MSCI Singapore and FTSE Taiwan index futures.

* MIC List: XSES XSIM
* Country: Singapore [SG]
* Mkt Hours: 08:00-17:00
* Time Zone: Asia/Singapore
* Start Date: 20110509
* Real Time Available: No
* Bars Available: Yes
* Book Depth Available: No
* Timestamp Type: Arrival
* Key Indices:



Details are provided below

* `Table Schemas for SGX_FUT`
* `Field Enumerations for SGX_FUT`
* `Trading Hours for SGX_FUT`
* `Recent Holidays for SGX_FUT`



Includes the following coverage:

#### SGX_FUT -  Coverage

| Security Type   |   # of Symbols | % of Total   |
|-----------------|----------------|--------------|
| Future          |           1260 | 30.43%       |
| Futures Spread  |           2881 | 69.57%       |
| Total           |           4141 | 100%         |


Consists of 3 Databases

* `SGX_FUT`  - Tick Data
* `SGX_FUT_BARS`  - 1 Minute Bars
* `SGX_FUT_DAILY`  - End of Day Metrics




## SGX_FUT

Database includes the following tick types:

* IND - Indicative pricing, e.g. indicative auction prices and imbalance
* MKT - Market phase / instrument status information
* QTE - Best bid / offer quotes
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades





## SGX_FUT_BARS

Database includes the following tick types:

* MKT - Market phase / instrument status information
* QTE_1M - 1-minute quote bars
* TRD_1D - Daily trade bars
* TRD_1M - 1-minute trade bars
* VWAP_1H - 1-hour VWAP bars





## SGX_FUT_DAILY

Database includes the following tick types:

* STAT - Static data, e.g. ISIN, description, security type


