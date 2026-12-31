# Johannesburg Stock Exchange

Trades, quotes and bars from the Johannesburg Stock Exchange (JSE), Africa’s largest stock exchange, with history from February 2015, covering the Main Board and AltX for smaller companies. Many JSE companies are also listed in London. Covered stocks include constituents of the FTSE/JSE Top 40 and All Share indices.

* MIC List: XJSE ALTX
* Country: South Africa [ZA]
* Mkt Hours: 08:00-17:00
* Time Zone: Africa/Johannesburg
* Start Date: 20150202
* Real Time Available: No
* Bars Available: Yes
* Book Depth Available: No
* Timestamp Type: Arrival
* Key Indices: FTSE/JSE All Share Index



Details are provided below

* `Table Schemas for JSE`
* `Field Enumerations for JSE`
* `Trading Hours for JSE`
* `Recent Holidays for JSE`



Includes the following coverage:

#### JSE -  Coverage

| Security Type      |   # of Symbols | % of Total   |
|--------------------|----------------|--------------|
| Debenture          |              6 | 0.94%        |
| Depository Receipt |              1 | 0.16%        |
| ETC                |              4 | 0.63%        |
| ETF                |            152 | 23.94%       |
| ETN                |            179 | 28.19%       |
| Equity             |            262 | 41.26%       |
| Preferred Stock    |             31 | 4.88%        |
| Total              |            635 | 100%         |


Consists of 3 Databases

* `JSE`  - Tick Data
* `JSE_BARS`  - 1 Minute Bars
* `JSE_DAILY`  - End of Day Metrics




## JSE

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* IND - Indicative pricing, e.g. indicative auction prices and imbalance
* MKT - Market phase / instrument status information
* QTE - Best bid / offer quotes
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades





## JSE_BARS

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* MKT - Market phase / instrument status information
* QTE_1M - 1-minute quote bars
* TRD_1D - Daily trade bars
* TRD_1M - 1-minute trade bars
* VWAP_1H - 1-hour VWAP bars





## JSE_DAILY

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* STAT - Static data, e.g. ISIN, description, security type


