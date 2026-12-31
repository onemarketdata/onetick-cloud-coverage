# Hong Kong Stock Exchange

Trades, quotes and bars from the Hong Kong Stock Exchange (HKEX), with history from May 2008, covering the Main Board and GEM as well as trading in mainland China A-shares through Shanghai and Shenzhen Stock Connect. Covered stocks include constituents of the Hang Seng Index, Hang Seng China Enterprises Index and Hang Seng TECH Index.

* MIC List: XHKG XGEM SHSC SZSC
* Country: Hong Kong SAR China [HK]
* Mkt Hours: 08:00-17:00
* Time Zone: Asia/Hong_Kong
* Start Date: 20080513
* Real Time Available: No
* Bars Available: Yes
* Book Depth Available: No
* Timestamp Type: Arrival
* Key Indices: Hang Seng Index [TDI_IDX::HI]



Details are provided below

* `Table Schemas for HKSE`
* `Field Enumerations for HKSE`
* `Trading Hours for HKSE`
* `Recent Holidays for HKSE`



Includes the following coverage:

#### HKSE -  Coverage

| Security Type      |   # of Symbols | % of Total   |
|--------------------|----------------|--------------|
| Bond               |           1378 | 5.6%         |
| Depository Receipt |              2 | 0.01%        |
| ETF                |            458 | 1.86%        |
| Equity             |           2822 | 11.47%       |
| REIT               |             11 | 0.04%        |
| Right              |              8 | 0.03%        |
| Statistics         |              2 | 0.01%        |
| Unknown            |           5382 | 21.88%       |
| Warrant            |          14532 | 59.09%       |
| Total              |          24595 | 100%         |


Consists of 3 Databases

* `HKSE`  - Tick Data
* `HKSE_BARS`  - 1 Minute Bars
* `HKSE_DAILY`  - End of Day Metrics




## HKSE

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* IDX - Index values
* IND - Indicative pricing, e.g. indicative auction prices and imbalance
* MKT - Market phase / instrument status information
* QTE - Best bid / offer quotes
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades





## HKSE_BARS

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* MKT - Market phase / instrument status information
* QTE_1M - 1-minute quote bars
* TRD_1D - Daily trade bars
* TRD_1M - 1-minute trade bars
* VWAP_1H - 1-hour VWAP bars





## HKSE_DAILY

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* STAT - Static data, e.g. ISIN, description, security type


