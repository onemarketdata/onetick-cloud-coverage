# Osaka Digital Exchange (ODX)

Trades, quotes, bars and book depth from the Osaka Digital Exchange (ODX), a proprietary trading system (PTS) for Japanese equities, with history from December 2026. ODX launched as Japan’s third equity PTS, and competes with the Tokyo Stock Exchange. Covered stocks include Nikkei 225 and TOPIX constituents. The full Japanese Equity market is avaiable in the JP_COMP dataset.

* MIC List: ODXE
* Country: Japan [JP]
* Mkt Hours: 08:00-17:00
* Time Zone: Asia/Tokyo
* Start Date: 20261208
* Real Time Available: No
* Bars Available: No
* Book Depth Available: Yes
* Timestamp Type: Arrival
* Key Indices: Nikkei 225 Index [TDI_IDX::NE], TOPIX Index [TDI_IDX::TP]



Details are provided below

* `Table Schemas for ODX`
* `Field Enumerations for ODX`
* `Trading Hours for ODX`
* `Recent Holidays for ODX`



Includes the following coverage:

#### ODX -  Coverage

| Security Type   |   # of Symbols | % of Total   |
|-----------------|----------------|--------------|
| Total           |           6049 | 100%         |


Consists of 1 Databases

* `ODX`  - Tick Data




## ODX

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* LULD - Limit Up / Limit Down price levels
* MKT - Market phase / instrument status information
* PRL_FULL - Full orderbook data, showing updates to each individual order (MBO)
* QTE - Best bid / offer quotes
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades


