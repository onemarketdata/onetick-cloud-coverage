# Euronext Commodity Derivatives

Futures, options and spreads with Trades, Quotes and bars from Euronext’s commodity derivatives market (formerly MATIF), with futures from January 2011 and options from January 2025. Euronext’s milling wheat future is the European benchmark for wheat prices, and the market also lists rapeseed and corn contracts.

* MIC List: XMAT XECO XEUC
* Country: France Netherlands [FR NL]
* Mkt Hours: 08:00-17:00
* Time Zone: Europe/Paris
* Start Date: 20110104 - Futures 20250102 - Options
* Real Time Available: No
* Bars Available: Yes
* Book Depth Available: No
* Timestamp Type: Arrival
* Key Indices:



Details are provided below

* `Table Schemas for EURONEXT_COM`
* `Field Enumerations for EURONEXT_COM`
* `Trading Hours for EURONEXT_COM`
* `Recent Holidays for EURONEXT_COM`



Includes the following coverage:

#### EURONEXT_COM -  Coverage

| Security Type   |   # of Symbols | % of Total   |
|-----------------|----------------|--------------|
| Future          |            209 | 2.48%        |
| Futures Spread  |             91 | 1.08%        |
| Option          |           8140 | 96.45%       |
| Total           |           8440 | 100%         |


Consists of 2 Databases

* `EURONEXT_COM`  - Tick Data
* `EURONEXT_COM_BARS`  - 1 Minute Bars




## EURONEXT_COM

Database includes the following tick types:

* QTE - Best bid / offer quotes
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades





## EURONEXT_COM_BARS

Database includes the following tick types:

* QTE_1M - 1-minute quote bars
* TRD_1D - Daily trade bars
* TRD_1M - 1-minute trade bars
* VWAP_1H - 1-hour VWAP bars


