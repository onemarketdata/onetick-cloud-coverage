# Canadian Consolidated Equities (all Trades, Quotes, NBBO)

Consolidated trades, quotes, NBBO and bars for Canadian equities across all Canadian marketplaces, including TSX, TSX Venture, Cboe Canada, CSE, TSX Alpha, Nasdaq CXC/CX2 and Canadian ATSs including CIX, with history from November 2017. It is the single source for analysing how order flow in Canadian stocks is fragmented across venues. Covered stocks include constituents of the S&P/TSX Composite and S&P/TSX 60.

* MIC List: XTSE XTSX XTNX NEOE NEON NEOD XCNQ PURE CSE2 XATS XATX ADRK OMGA LYNX CHIC XCX2 XCXD ASPC ASPV INCC MATN XICX LICA
* Country: Canada [CA]
* Mkt Hours: 09:00-16:00
* Time Zone: America/Toronto
* Start Date: 20171101
* Real Time Available: No
* Bars Available: Yes
* Book Depth Available: No
* Timestamp Type: Arrival
* Key Indices: S&P/TSX Composite Index [TDI_IDX::TS], S&P/TSX 60 [TSX_IDX::TX60]



Details are provided below

* `Table Schemas for CA_COMP`
* `Field Enumerations for CA_COMP`
* `Trading Hours for CA_COMP`
* `Recent Holidays for CA_COMP`



Includes the following coverage:

#### CA_COMP -  Coverage

| Security Type      |   # of Symbols | % of Total   |
|--------------------|----------------|--------------|
| Debenture          |             55 | 0.93%        |
| Depositary Receipt |            219 | 3.7%         |
| ETF                |           2165 | 36.6%        |
| ETN                |              1 | 0.02%        |
| Equity             |           2982 | 50.41%       |
| Investment Fund    |             29 | 0.49%        |
| Preferred Stock    |            302 | 5.1%         |
| REIT               |             39 | 0.66%        |
| Right              |              4 | 0.07%        |
| Test               |             57 | 0.96%        |
| Unknown            |              3 | 0.05%        |
| Warrant            |             60 | 1.01%        |
| Total              |           5916 | 100%         |


Consists of 5 Databases

* `CA_COMP`  - Tick Data
* `CA_COMP_BARS`  - 1 Minute Bars
* `CA_COMP_DAILY`  - End of Day Metrics
* `CA_COMP_MKT_SHARE`  - Market Share End of Day Metrics
* `CA_COMP_TCA`  - Enriched Trades for TCA




## CA_COMP

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* NBBO - National Best Bid / Offer quotes
* QTE - Best bid / offer quotes
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades





## CA_COMP_BARS

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* QTE_1M - 1-minute quote bars
* TRD_1D - Daily trade bars
* TRD_1M - 1-minute trade bars
* VWAP_1H - 1-hour VWAP bars





## CA_COMP_DAILY

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* KEY_DATA - Key metrics including Industry Sector, Shares Outstanding, Free Float, Returns, Total Returns, SMA, ADV and Volatility
* STAT - Static data, e.g. ISIN, description, security type





## CA_COMP_MKT_SHARE

Database includes the following tick types:

* QTE_NBBO_DAY - Daily Quote Metrics by Venue related to the NBBO
* TRD_NBBO_DAY - Daily Trade Metrics by Venue related to the NBBO





## CA_COMP_TCA

Database includes the following tick types:

* TRD_TCA - Trades enriched with pravailing quotes / nbbo and offsets


