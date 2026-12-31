# JSE Derivatives (SAFEX)

Futures and spreads with Trades, Quotes and bars from the JSE’s derivatives markets, with history from March 2016, including SAFEX equity and index derivatives, commodity derivatives such as white and yellow maize and wheat, and currency derivatives such as USD/ZAR futures. Key index futures are on the FTSE/JSE Top 40.

* MIC List: XSAF XSFA ZFXM
* Country: South Africa [ZA]
* Mkt Hours: 08:00-17:00
* Time Zone: Africa/Johannesburg
* Start Date: 20160307
* Real Time Available: No
* Bars Available: Yes
* Book Depth Available: No
* Timestamp Type: Arrival
* Key Indices:



Details are provided below

* `Table Schemas for JSE_FUT`
* `Field Enumerations for JSE_FUT`
* `Trading Hours for JSE_FUT`
* `Recent Holidays for JSE_FUT`



Includes the following coverage:

#### JSE_FUT -  Coverage

| Security Type   |   # of Symbols | % of Total   |
|-----------------|----------------|--------------|
| CFD             |            222 | 2.48%        |
| Future          |           7004 | 78.19%       |
| Futures Spread  |           1732 | 19.33%       |
| Total           |           8958 | 100%         |


Consists of 3 Databases

* `JSE_FUT`  - Tick Data
* `JSE_FUT_BARS`  - 1 Minute Bars
* `JSE_FUT_DAILY`  - End of Day Metrics




## JSE_FUT

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* MKT - Market phase / instrument status information
* QTE - Best bid / offer quotes
* STAT - Static data, e.g. ISIN, description, security type





## JSE_FUT_BARS

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* MKT - Market phase / instrument status information
* QTE_1M - 1-minute quote bars
* TRD_1D - Daily trade bars
* TRD_1M - 1-minute trade bars
* VWAP_1H - 1-hour VWAP bars





## JSE_FUT_DAILY

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* STAT - Static data, e.g. ISIN, description, security type


