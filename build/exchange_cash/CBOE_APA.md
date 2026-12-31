# Cboe Europe Trade Reporting

Off-book trade reports published through Cboe Europe’s Approved Publication Arrangement (APA), with history from February 2015, including over-the-counter, systematic internaliser (SI) and negotiated block trades in European equities. This is the off-exchange portion of European volume that does not appear on lit order books, which you need to calculate a stock’s total traded volume.  A consolidated tape for all European equity markets is provided in the EU_COMP dataset.

* MIC List: BOTC CAPA BLNK BLOX BRFQ EBLX ERFQ LEUE LIQU LNEQ XPAC XPAL XPOL XPOS XUBS XUMP
* Country: Austria Belgium Switzerland Czechia Germany Denmark Spain Finland France UK United Kindom Greece Hungary Ireland Iceland Italy Luxembourg Netherlands Norway Poland Portugal Sweden [AT BE CH CY CZ DE DK ES FI FR GB GR HU IE IS IT NL NO PL PT SE]
* Mkt Hours: 08:00-17:00
* Time Zone: Europe/London
* Start Date: 20150202
* Real Time Available: No
* Bars Available: No
* Book Depth Available: No
* Timestamp Type: Arrival
* Key Indices: STOXX 50 Index [TDI_IDX::VH], Euro STOXX 50 Index [TDI_IDX::XX]



Details are provided below

* `Table Schemas for CBOE_APA`
* `Field Enumerations for CBOE_APA`
* `Trading Hours for CBOE_APA`
* `Recent Holidays for CBOE_APA`



Includes the following coverage:

#### CBOE_APA -  Coverage

| Security Type      |   # of Symbols | % of Total   |
|--------------------|----------------|--------------|
| Bond               |              3 | 0.01%        |
| Depository Receipt |            132 | 0.55%        |
| ETC                |            578 | 2.42%        |
| ETF                |           9964 | 41.67%       |
| ETN                |            485 | 2.03%        |
| Equity             |          12747 | 53.31%       |
| Total              |          23909 | 100%         |


Consists of 2 Databases

* `CBOE_APA`  - Tick Data
* `CBOE_APA_DAILY`  - End of Day Metrics




## CBOE_APA

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades





## CBOE_APA_DAILY

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* STAT - Static data, e.g. ISIN, description, security type


