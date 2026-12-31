# Korea Exchange - ETFs and ETNs

Trades, quotes and bars for exchange-traded funds (ETFs) and exchange-traded notes (ETNs) listed on the Korea Exchange, with history from October 2016. Korea has one of Asia’s most active ETF markets, including leveraged and inverse ETFs on the KOSPI 200 and KOSDAQ 150.  A consolidated tape for both Korean equity markets is provided in the KR_COMP dataset.

* MIC List: XKRX
* Country: Korea [KR]
* Mkt Hours: 09:00-15:30
* Time Zone: Asia/Seoul
* Start Date: 20161010
* Real Time Available: No
* Bars Available: Yes
* Book Depth Available: No
* Timestamp Type: Arrival
* Key Indices: KOSPI 200 [TDI_IDX::KM]



Details are provided below

* `Table Schemas for KOREA_ETF`
* `Field Enumerations for KOREA_ETF`
* `Trading Hours for KOREA_ETF`
* `Recent Holidays for KOREA_ETF`



Includes the following coverage:

#### KOREA_ETF -  Coverage

| Security Type   |   # of Symbols | % of Total   |
|-----------------|----------------|--------------|
| ETF             |           1197 | 30.65%       |
| ETN             |            371 | 9.5%         |
| Warrant         |           2337 | 59.85%       |
| Total           |           3905 | 100%         |


Consists of 3 Databases

* `KOREA_ETF`  - Tick Data
* `KOREA_ETF_BARS`  - 1 Minute Bars
* `KOREA_ETF_DAILY`  - End of Day Metrics




## KOREA_ETF

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* QTE - Best bid / offer quotes
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades





## KOREA_ETF_BARS

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* QTE_1M - 1-minute quote bars
* TRD_1D - Daily trade bars
* TRD_1M - 1-minute trade bars
* VWAP_1H - 1-hour VWAP bars





## KOREA_ETF_DAILY

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* STAT - Static data, e.g. ISIN, description, security type


