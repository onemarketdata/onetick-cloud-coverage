# Osaka Exchange - Index + Equity Futures

Futures and spreads with Trades, Quotes and bars from Osaka Exchange (OSE), part of Japan Exchange Group, with history from November 2009. OSE is Japan’s main index derivatives market, with Nikkei 225 futures (including mini and micro contracts), TOPIX futures and JPX-Nikkei 400 futures.

* MIC List: XOSE
* Country: Japan [JP]
* Mkt Hours: 08:00-17:00
* Time Zone: Asia/Tokyo
* Start Date: 20091109
* Real Time Available: No
* Bars Available: Yes
* Book Depth Available: No
* Timestamp Type: Arrival
* Key Indices:



Details are provided below

* `Table Schemas for OSAKA_FUT`
* `Field Enumerations for OSAKA_FUT`
* `Trading Hours for OSAKA_FUT`
* `Recent Holidays for OSAKA_FUT`



Includes the following coverage:

#### OSAKA_FUT -  Coverage

| Security Type   |   # of Symbols | % of Total   |
|-----------------|----------------|--------------|
| Future          |            137 | 58.05%       |
| Futures Spread  |             99 | 41.95%       |
| Total           |            236 | 100%         |


Consists of 3 Databases

* `OSAKA_FUT`  - Tick Data
* `OSAKA_FUT_BARS`  - 1 Minute Bars
* `OSAKA_FUT_DAILY`  - End of Day Metrics




## OSAKA_FUT

Database includes the following tick types:

* MKT - Market phase / instrument status information
* QTE - Best bid / offer quotes
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades





## OSAKA_FUT_BARS

Database includes the following tick types:

* MKT - Market phase / instrument status information
* QTE_1M - 1-minute quote bars
* TRD_1M - 1-minute trade bars





## OSAKA_FUT_DAILY

Database includes the following tick types:

* STAT - Static data, e.g. ISIN, description, security type


