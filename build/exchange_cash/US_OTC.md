# US OTC Equities (Trades only)

FINRA-reported trades in US OTC equities (non-NMS securities), with history from January 2016, covering OTCQX, OTCQB, Pink and other over-the-counter trades reported to FINRA. It contains trades only: for OTC quotes use OTCM, and for exchange-listed (NMS) securities use US_COMP.

* MIC List: FINO XOTC OOTC
* Country: USA United States [US]
* Mkt Hours: 09:30-16:00
* Time Zone: America/New_York
* Start Date: 20160104
* Real Time Available: No
* Bars Available: Yes
* Book Depth Available: No
* Timestamp Type: Arrival
* Key Indices: S&P 500 Index [TDI_IDX::SP], Dow Jones Industrial Average Index [TDI_IDX::DJ], NASDAQ 100 Index [TDI_IDX::ND], NASDAQ Composite Index [TDI_IDX::NC]



Details are provided below

* `Table Schemas for US_OTC`
* `Field Enumerations for US_OTC`
* `Trading Hours for US_OTC`
* `Recent Holidays for US_OTC`



Includes the following coverage:

#### US_OTC -  Coverage

| Security Type      |   # of Symbols | % of Total   |
|--------------------|----------------|--------------|
| Bond               |              1 | 0.01%        |
| Depository Receipt |           1844 | 10.45%       |
| ETF                |            757 | 4.29%        |
| ETN                |             17 | 0.1%         |
| Equity             |          14391 | 81.55%       |
| Preferred Stock    |            270 | 1.53%        |
| REIT               |             45 | 0.26%        |
| Right              |             18 | 0.1%         |
| Unit               |            120 | 0.68%        |
| Unknown            |              9 | 0.05%        |
| Warrant            |            174 | 0.99%        |
| Total              |          17646 | 100%         |


Consists of 3 Databases

* `US_OTC`  - Tick Data
* `US_OTC_BARS`  - 1 Minute Bars
* `US_OTC_DAILY`  - End of Day Metrics




## US_OTC

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* MKT - Market phase / instrument status information
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades





## US_OTC_BARS

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* MKT - Market phase / instrument status information
* TRD_1D - Daily trade bars
* TRD_1M - 1-minute trade bars
* VWAP_1H - 1-hour VWAP bars





## US_OTC_DAILY

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* STAT - Static data, e.g. ISIN, description, security type


