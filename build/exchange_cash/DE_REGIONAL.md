# German Regional Exchanges (Berlin, Munich, Dusseldorf, Hamburg, Hannover)

Trades, quotes and bars from Germany’s regional exchanges in Berlin, Munich, Düsseldorf, Hamburg and Hanover, with history from January 2017. These venues are popular with retail investors and use market makers to quote a very wide range of German and international shares, bonds and funds, often outside Xetra hours. Use them with XETRA and FRANKFURT for a full view of German trading in stocks such as DAX constituents.  A consolidated tape for all European equity markets is provided in the EU_COMP dataset.

* MIC List: XBER XDUS XHAM XHAN XMUN BERA BERB BERC DUSA DUSB HAMA HAMB HANA HANB MUNA MUNB
* Country: Germany [DE]
* Mkt Hours: 08:00-17:00
* Time Zone: Europe/Berlin
* Start Date: 20170116
* Real Time Available: No
* Bars Available: Yes
* Book Depth Available: No
* Timestamp Type: Arrival
* Key Indices: DAX Index [TDI_IDX::DA]



Details are provided below

* `Table Schemas for DE_REGIONAL`
* `Field Enumerations for DE_REGIONAL`
* `Trading Hours for DE_REGIONAL`
* `Recent Holidays for DE_REGIONAL`



Includes the following coverage:

#### DE_REGIONAL -  Coverage

| Security Type      |   # of Symbols | % of Total   |
|--------------------|----------------|--------------|
| Bond               |          50805 | 48.86%       |
| Depository Receipt |              1 | 0.0%         |
| ETC                |            605 | 0.58%        |
| ETF                |          10890 | 10.47%       |
| ETN                |            974 | 0.94%        |
| Equity             |          28753 | 27.65%       |
| Fund               |          11949 | 11.49%       |
| Total              |         103977 | 100%         |


Consists of 3 Databases

* `DE_REGIONAL`  - Tick Data
* `DE_REGIONAL_BARS`  - 1 Minute Bars
* `DE_REGIONAL_DAILY`  - End of Day Metrics




## DE_REGIONAL

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* MKT - Market phase / instrument status information
* QTE - Best bid / offer quotes
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades





## DE_REGIONAL_BARS

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* MKT - Market phase / instrument status information
* QTE_1M - 1-minute quote bars
* TRD_1D - Daily trade bars
* TRD_1M - 1-minute trade bars
* VWAP_1H - 1-hour VWAP bars





## DE_REGIONAL_DAILY

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* STAT - Static data, e.g. ISIN, description, security type


