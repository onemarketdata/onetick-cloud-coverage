# Bitfinex

Trades, Quotes and Book depth for spot and futures (perpetual swaps) on Bitfinex, with history from September 2024. Bitfinex is operated by iFinex, registered in the British Virgin Islands, and is known for deep spot order books, margin trading and its links to Tether (USDT).

* MIC List:
* Country: Global [Global]
* Mkt Hours: 00:00-24:00
* Time Zone: UTC
* Start Date: 20240901
* Real Time Available: No
* Bars Available: No
* Book Depth Available: Yes
* Timestamp Type: Arrival
* Key Indices:



Details are provided below

* `Table Schemas for BITFINEX`
* `Field Enumerations for BITFINEX`
* `Trading Hours for BITFINEX`
* `Recent Holidays for BITFINEX`



Includes the following coverage:

#### BITFINEX -  Coverage

| Security Type   |   # of Symbols | % of Total   |
|-----------------|----------------|--------------|
| FX Spot         |            168 | 64.62%       |
| Future          |             92 | 35.38%       |
| Total           |            260 | 100%         |


Consists of 2 Databases

* ```
  `BITFINEX`_
  ```

    - Tick Data
* `BITFINEX_DAILY`  - End of Day Metrics




## BITFINEX

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* PRL - Market depth data, aggregated by price point (MBP)
* QTE - Best bid / offer quotes
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades





## BITFINEX_DAILY

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* STAT - Static data, e.g. ISIN, description, security type


