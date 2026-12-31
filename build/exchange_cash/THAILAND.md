# Stock Exchange of Thailand

Trades, quotes, bars and book depth from the Stock Exchange of Thailand (SET), with history from September 2014, covering the SET main board and the Market for Alternative Investment (mai). Index data includes the SET Index, SET50 and SET100.

* MIC List: XBKK XBKF XMAI
* Country: Thailand [TH]
* Mkt Hours: 08:00-17:00
* Time Zone: Asia/Bangkok
* Start Date: 20140930
* Real Time Available: No
* Bars Available: Yes
* Book Depth Available: Yes
* Timestamp Type: Arrival
* Key Indices: SET Index [THAILAND::SET], SET50 [THAILAND::SET50], SET100 [THAILAND::SET100]



Details are provided below

* `Table Schemas for THAILAND`
* `Field Enumerations for THAILAND`
* `Trading Hours for THAILAND`
* `Recent Holidays for THAILAND`



Includes the following coverage:

#### THAILAND -  Coverage

| Security Type      |   # of Symbols | % of Total   |
|--------------------|----------------|--------------|
| ETF                |             13 | 0.22%        |
| Equity             |           2364 | 39.57%       |
| Fund               |             53 | 0.89%        |
| Index              |             58 | 0.97%        |
| NVDR               |           1604 | 26.85%       |
| Preferred Stock    |             16 | 0.27%        |
| REIT               |             64 | 1.07%        |
| Structured Product |           1720 | 28.79%       |
| Unknown            |              2 | 0.03%        |
| Warrant            |             80 | 1.34%        |
| Total              |           5974 | 100%         |


Consists of 3 Databases

* `THAILAND`  - Tick Data
* `THAILAND_BARS`  - 1 Minute Bars
* `THAILAND_DAILY`  - End of Day Metrics




## THAILAND

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* IDX - Index values
* IND - Indicative pricing, e.g. indicative auction prices and imbalance
* MKT - Market phase / instrument status information
* PRL - Market depth data, aggregated by price point (MBP)
* PRL_ODD_LOT - Odd lot orderbook data, for exchanges that have a separate book for odd lots
* QTE - Best bid / offer quotes
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades





## THAILAND_BARS

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* MKT - Market phase / instrument status information
* QTE_1M - 1-minute quote bars
* TRD_1D - Daily trade bars
* TRD_1M - 1-minute trade bars
* VWAP_1H - 1-hour VWAP bars





## THAILAND_DAILY

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* STAT - Static data, e.g. ISIN, description, security type


