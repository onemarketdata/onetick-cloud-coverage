# Turquoise Europe

Trades, quotes and bars from Turquoise Europe, the Amsterdam-based EU MTF that LSEG set up after Brexit, with history from November 2020. It operates lit, dark (Turquoise Plato) and auction books for EU equities and ETFs. Covered stocks include constituents of the EURO STOXX 50, DAX and CAC 40.  A consolidated tape for all European equity markets is provided in the EU_COMP dataset.

* MIC List: TQEX TQEA TQEB TQEM
* Country: Austria Belgium Switzerland Czechia Germany Denmark Spain Finland France UK United Kindom Greece Hungary Ireland Iceland Italy Luxembourg Netherlands Norway Poland Portugal Sweden [AT BE CH CY CZ DE DK ES FI FR GB GR HU IE IS IT NL NO PL PT SE]
* Mkt Hours: 08:00-17:00
* Time Zone: Europe/Amsterdam
* Start Date: 20201130
* Real Time Available: No
* Bars Available: Yes
* Book Depth Available: No
* Timestamp Type: Arrival
* Key Indices: STOXX 50 Index [TDI_IDX::VH], Euro STOXX 50 Index [TDI_IDX::XX]



Details are provided below

* `Table Schemas for TURQUOISE_EU`
* `Field Enumerations for TURQUOISE_EU`
* `Trading Hours for TURQUOISE_EU`
* `Recent Holidays for TURQUOISE_EU`



Includes the following coverage:

#### TURQUOISE_EU -  Coverage

| Security Type   |   # of Symbols | % of Total   |
|-----------------|----------------|--------------|
| ETF             |            315 | 12.9%        |
| Equity          |           2126 | 87.06%       |
| Unknown         |              1 | 0.04%        |
| Total           |           2442 | 100%         |


Consists of 3 Databases

* `TURQUOISE_EU`  - Tick Data
* `TURQUOISE_EU_BARS`  - 1 Minute Bars
* `TURQUOISE_EU_DAILY`  - End of Day Metrics




## TURQUOISE_EU

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* IND - Indicative pricing, e.g. indicative auction prices and imbalance
* MKT - Market phase / instrument status information
* QTE - Best bid / offer quotes
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades





## TURQUOISE_EU_BARS

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* MKT - Market phase / instrument status information
* QTE_1M - 1-minute quote bars
* TRD_1D - Daily trade bars
* TRD_1M - 1-minute trade bars
* VWAP_1H - 1-hour VWAP bars





## TURQUOISE_EU_DAILY

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* STAT - Static data, e.g. ISIN, description, security type


