# Aquis Stock Exchange

Trades, quotes, bars and book depth from the Aquis Stock Exchange (AQSE, formerly NEX Exchange), with history from November 2020. AQSE is a UK listing venue for growth companies, with its AQSE Growth Market split into the Access and Apex segments, and its trading platform also trades other UK securities.  A consolidated tape for all European equity markets is provided in the EU_COMP dataset.

* MIC List: AQSE AQSD AQSF AQSG AQSL AQSN AQST NEXX NEXD NEXF NEXG NEXL NEXN NEXT
* Country: UK United Kindom [GB]
* Mkt Hours: 08:00-17:00
* Time Zone: Europe/London
* Start Date: 20201123
* Real Time Available: No
* Bars Available: Yes
* Book Depth Available: Yes
* Timestamp Type: Exchange (Matching Engine)
* Key Indices: FTSE 100, FTSE All Share



Details are provided below

* `Table Schemas for AQSE`
* `Field Enumerations for AQSE`
* `Trading Hours for AQSE`
* `Recent Holidays for AQSE`



Includes the following coverage:

#### AQSE -  Coverage

| Security Type   |   # of Symbols | % of Total   |
|-----------------|----------------|--------------|
| Bond            |              1 | 0.11%        |
| ETC             |            141 | 15.51%       |
| ETF             |            465 | 51.16%       |
| Equity          |            300 | 33.0%        |
| Preferred Stock |              1 | 0.11%        |
| Unknown         |              1 | 0.11%        |
| Total           |            909 | 100%         |


Consists of 3 Databases

* `AQSE`  - Tick Data
* `AQSE_BARS`  - 1 Minute Bars
* `AQSE_DAILY`  - End of Day Metrics




## AQSE

Database includes the following tick types:

* MKT - Market phase / instrument status information
* PRL_FULL - Full orderbook data, showing updates to each individual order (MBO)
* QTE - Best bid / offer quotes
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades





## AQSE_BARS

Database includes the following tick types:

* MKT - Market phase / instrument status information
* QTE_1M - 1-minute quote bars
* TRD_1D - Daily trade bars
* TRD_1M - 1-minute trade bars
* VWAP_1H - 1-hour VWAP bars





## AQSE_DAILY

Database includes the following tick types:

* STAT - Static data, e.g. ISIN, description, security type


