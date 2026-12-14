# Canadian Consolidated Equities (all Trades, Quotes, NBBO) Schemas

Consolidated trades, quotes, NBBO and bars for Canadian equities across all Canadian marketplaces, including TSX, TSX Venture, Cboe Canada, CSE, TSX Alpha, Nasdaq CXC/CX2 and Canadian ATSs including CIX, with history from November 2017. It is the single source for analysing how order flow in Canadian stocks is fragmented across venues. Covered stocks include constituents of the S&P/TSX Composite and S&P/TSX 60.




## CA_COMP

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* NBBO - National Best Bid / Offer quotes
* QTE - Best bid / offer quotes
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades



### CA_COMP - DAY

Daily price and statistical data, e.g. closing price, settlement price, open interest

#### CA_COMP - DAY Table Schema

| Field                  | Data Type   | Description                                                                                                                                                                                                                            |
|------------------------|-------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| SYMBOL_NAME            | string      | Symbol Name (Exchange Symbol for Equities & ETFs, and Starting with Exchange Product Code for Derivative Markets followed by expiry and strike as appropriate)                                                                         |
| TIMESTAMP              | nsectime    | Event Timestamp (typically at a nano-second resolution)                                                                                                                                                                                |
| VENUE_ID               | string[4]   | Venue to which the tick relates. Typically a MIC.                                                                                                                                                                                      |
| OPEN                   | double      | Open price for the current trading day                                                                                                                                                                                                 |
| HIGH                   | double      | DAY: High price for the current trading day  TRD_1M: Price of the highest-priced eligible trade in the current bar interval                                                                                                            |
| LOW                    | double      | DAY: Low price for the current trading day.  TRD_1M: Price of the lowest-priced eligible trade in the current bar interval                                                                                                             |
| CLOSE                  | double      | Closing price                                                                                                                                                                                                                          |
| VOLUME                 | long        | DAY: Total volume traded on the current trading day  TRD_1M, VWAP_1H: Total volume of eligible trades in the current bar interval                                                                                                      |
| TRADE_COUNT            | long        | Number of trades on the current trading day                                                                                                                                                                                            |
| TURNOVER               | double      | Total monetary value traded on the current trading day. Note: The value will typically be rounded to the nearest integer.                                                                                                              |
| VWAP                   | double      | Volume-weighted average price                                                                                                                                                                                                          |
| VOLUME_LIT             | long        | Volume traded in a lit orderbook                                                                                                                                                                                                       |
| VOLUME_DARK            | long        | Volume traded in a dark orderbook                                                                                                                                                                                                      |
| OFF_BOOK_VOLUME        | long        | Total volume traded off-book                                                                                                                                                                                                           |
| VOLUME_ODD_LOT         | long        | Volume of the Odd Lot Trades                                                                                                                                                                                                           |
| VOLUME_CONTINUOUS      | long        | Volume traded in the main orderbook during continuous trading                                                                                                                                                                          |
| VOLUME_AUCTION         | long        | Volume traded during auctions. Includes all auction types.                                                                                                                                                                             |
| VOLUME_OPENING_AUCTION | long        | Volume of the Opening Auction                                                                                                                                                                                                          |
| VOLUME_CLOSING_AUCTION | long        | Volume of the Closing Auction                                                                                                                                                                                                          |
| OMDSEQ                 | uint        | Sequence number allowing ticks of different types at the same timestamp to be sorted into the correct chronological order.  e.g. if a trade and a quote have the same timestamp, the one with the lower value of OMDSEQ arrived first. |

### CA_COMP - NBBO

National Best Bid / Offer quotes

#### CA_COMP - NBBO Table Schema

| Field          | Data Type   | Description                                                                                                                                                                                                                            |
|----------------|-------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| SYMBOL_NAME    | string      | Symbol Name (Exchange Symbol for Equities & ETFs, and Starting with Exchange Product Code for Derivative Markets followed by expiry and strike as appropriate)                                                                         |
| TIMESTAMP      | nsectime    | Event Timestamp (typically at a nano-second resolution)                                                                                                                                                                                |
| BID_PRICE      | double      | Best bid price. A null value is used if the bid side is empty, or if the best bid is set by unpriced orders (e.g. market orders)                                                                                                       |
| BID_SIZE       | long        | Best bid size                                                                                                                                                                                                                          |
| BID_SIZE_TOTAL | long        | Total size at the (national) best bid price across all participant markets                                                                                                                                                             |
| BID_EXCHANGE   | string[4]   | Exchange that set the best bid                                                                                                                                                                                                         |
| ASK_PRICE      | double      | Best ask price. A null value is used if the ask side is empty, or if the best ask is set by unpriced orders (e.g. market orders)                                                                                                       |
| ASK_SIZE       | long        | Best ask size                                                                                                                                                                                                                          |
| ASK_SIZE_TOTAL | long        | Total size at the (national) best ask price across all participant markets                                                                                                                                                             |
| ASK_EXCHANGE   | string[4]   | Exchange that set the best ask                                                                                                                                                                                                         |
| OMDSEQ         | uint        | Sequence number allowing ticks of different types at the same timestamp to be sorted into the correct chronological order.  e.g. if a trade and a quote have the same timestamp, the one with the lower value of OMDSEQ arrived first. |

### CA_COMP - QTE

Best bid / offer quotes

#### CA_COMP - QTE Table Schema

| Field       | Data Type   | Description                                                                                                                                                                                                                            |
|-------------|-------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| SYMBOL_NAME | string      | Symbol Name (Exchange Symbol for Equities & ETFs, and Starting with Exchange Product Code for Derivative Markets followed by expiry and strike as appropriate)                                                                         |
| TIMESTAMP   | nsectime    | Event Timestamp (typically at a nano-second resolution)                                                                                                                                                                                |
| EXCH_TIME   | nsectime    | Event timestamp, as provided by the exchange. For electronic trading this refers to the matching engine timestamp                                                                                                                      |
| BID_PRICE   | double      | Best bid price. A null value is used if the bid side is empty, or if the best bid is set by unpriced orders (e.g. market orders)                                                                                                       |
| BID_SIZE    | long        | Best bid size                                                                                                                                                                                                                          |
| ASK_PRICE   | double      | Best ask price. A null value is used if the ask side is empty, or if the best ask is set by unpriced orders (e.g. market orders)                                                                                                       |
| ASK_SIZE    | long        | Best ask size                                                                                                                                                                                                                          |
| QUOTE_VENUE | string[4]   | Venue (MIC) from which a quote originates                                                                                                                                                                                              |
| OMD_STATUS  | string[1]   | Indicates an instrument’s current trading status. Values are normalized across all DBs.                                                                                                                                                |
| CLOUD_DB    | string[16]  | In composite DBs: Identifies the source database for each tick.  In bars DBs: Identifies the database containing the tick data used to calculate the bars.                                                                             |
| OMDSEQ      | uint        | Sequence number allowing ticks of different types at the same timestamp to be sorted into the correct chronological order.  e.g. if a trade and a quote have the same timestamp, the one with the lower value of OMDSEQ arrived first. |

### CA_COMP - STAT

Static data, e.g. ISIN, description, security type

#### CA_COMP - STAT Table Schema

| Field       | Data Type   | Description                                                                                                                                                                                                                            |
|-------------|-------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| SYMBOL_NAME | string      | Symbol Name (Exchange Symbol for Equities & ETFs, and Starting with Exchange Product Code for Derivative Markets followed by expiry and strike as appropriate)                                                                         |
| TIMESTAMP   | nsectime    | Event Timestamp (typically at a nano-second resolution)                                                                                                                                                                                |
| NAME        | string[100] | Description of the instrument                                                                                                                                                                                                          |
| ISIN        | string[12]  | ISIN code                                                                                                                                                                                                                              |
| EXCH_SYMBOL | string[20]  | Ticker symbol specified by the exchange                                                                                                                                                                                                |
| PRIMARY_MIC | string[4]   | MIC of the instrument’s primary listing market, or the reference market for instruments traded on an MTF                                                                                                                               |
| SEC_TYPE    | string[40]  | Security type, e.g. Equity, ETF, Future                                                                                                                                                                                                |
| CURRENCY    | string[3]   | Currency in which the instrument’s price is expressed (or nominal currency for bonds traded as a % of nominal).                                                                                                                        |
| LOT_SIZE    | double      | All standard order sizes must be an integer multiple of the Lot Size                                                                                                                                                                   |
| OMDSEQ      | uint        | Sequence number allowing ticks of different types at the same timestamp to be sorted into the correct chronological order.  e.g. if a trade and a quote have the same timestamp, the one with the lower value of OMDSEQ arrived first. |

### CA_COMP - TRD

Trades

#### CA_COMP - TRD Table Schema

| Field          | Data Type   | Description                                                                                                                                                                                                                            |
|----------------|-------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| SYMBOL_NAME    | string      | Symbol Name (Exchange Symbol for Equities & ETFs, and Starting with Exchange Product Code for Derivative Markets followed by expiry and strike as appropriate)                                                                         |
| TIMESTAMP      | nsectime    | Event Timestamp (typically at a nano-second resolution)                                                                                                                                                                                |
| EXCH_TIME      | nsectime    | Event timestamp, as provided by the exchange. For electronic trading this refers to the matching engine timestamp                                                                                                                      |
| PRICE          | double      | TRD: Trade price, IDX: Index value, IND: Indicative price, PRL: Price point to which the depth entry relates, PRL_FULL: Order price, FIXING: Fixing price, RFC: Price associated with a Request for Cross                              |
| SIZE           | long        | TRD: Trade size, IND: Indicative size, PRL: Size at the relevant price point, PRL_FULL: Order size, RFQ: Size associated with a Request for Quote, RFC: Size associated with a Request for Cross                                       |
| TRADE_VENUE    | string[4]   | Identifies the venue where a trade was executed.   Typically a MIC, with the special values XOFF for off-exchange and SINT for Systematic Internaliser trades.                                                                         |
| BUYER          | string[4]   | ID of the market participant on the buy side of a trade                                                                                                                                                                                |
| SELLER         | string[4]   | ID of the market participant on the sell side of a trade                                                                                                                                                                               |
| AGGRESSOR_SIDE | string[1]   | Indicates whether a trade resulted from an incoming buy or sell order.                                                                                                                                                                 |
| TRADE_TYPE     | string[8]   | Type of trade                                                                                                                                                                                                                          |
| ODD_LOT        | string[1]   | Indicates whether a trade was an odd lot                                                                                                                                                                                               |
| BYPASS         | string[1]   | Identifies whether the trade resulted from a Bypass order                                                                                                                                                                              |
| SPECIAL_TERMS  | string[2]   | Indicates any non-standard settlement / execution terms associated with a trade                                                                                                                                                        |
| TRADE_PERIOD   | string[1]   | Market period during which a trade was executed.                                                                                                                                                                                       |
| BOOK_TYPE      | string[1]   | Type of order book or trading mechanism through which a trade was executed.                                                                                                                                                            |
| TRADE_ID       | string[24]  | Trade identifier, generally the ID assigned by the matching engine                                                                                                                                                                     |
| CLOUD_DB       | string[16]  | In composite DBs: Identifies the source database for each tick.  In bars DBs: Identifies the database containing the tick data used to calculate the bars.                                                                             |
| OMDSEQ         | uint        | Sequence number allowing ticks of different types at the same timestamp to be sorted into the correct chronological order.  e.g. if a trade and a quote have the same timestamp, the one with the lower value of OMDSEQ arrived first. |



## CA_COMP_BARS

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* QTE_1M - 1-minute quote bars
* TRD_1D - Daily trade bars
* TRD_1M - 1-minute trade bars
* VWAP_1H - 1-hour VWAP bars



### CA_COMP_BARS - DAY

Daily price and statistical data, e.g. closing price, settlement price, open interest

#### CA_COMP_BARS - DAY Table Schema

| Field                  | Data Type   | Description                                                                                                                                                                                                                            |
|------------------------|-------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| SYMBOL_NAME            | string      | Symbol Name (Exchange Symbol for Equities & ETFs, and Starting with Exchange Product Code for Derivative Markets followed by expiry and strike as appropriate)                                                                         |
| TIMESTAMP              | nsectime    | Event Timestamp (typically at a nano-second resolution)                                                                                                                                                                                |
| VENUE_ID               | string[4]   | Venue to which the tick relates. Typically a MIC.                                                                                                                                                                                      |
| OPEN                   | double      | Open price for the current trading day                                                                                                                                                                                                 |
| HIGH                   | double      | DAY: High price for the current trading day  TRD_1M: Price of the highest-priced eligible trade in the current bar interval                                                                                                            |
| LOW                    | double      | DAY: Low price for the current trading day.  TRD_1M: Price of the lowest-priced eligible trade in the current bar interval                                                                                                             |
| CLOSE                  | double      | Closing price                                                                                                                                                                                                                          |
| VOLUME                 | long        | DAY: Total volume traded on the current trading day  TRD_1M, VWAP_1H: Total volume of eligible trades in the current bar interval                                                                                                      |
| TRADE_COUNT            | long        | Number of trades on the current trading day                                                                                                                                                                                            |
| TURNOVER               | double      | Total monetary value traded on the current trading day. Note: The value will typically be rounded to the nearest integer.                                                                                                              |
| VWAP                   | double      | Volume-weighted average price                                                                                                                                                                                                          |
| VOLUME_LIT             | long        | Volume traded in a lit orderbook                                                                                                                                                                                                       |
| VOLUME_DARK            | long        | Volume traded in a dark orderbook                                                                                                                                                                                                      |
| OFF_BOOK_VOLUME        | long        | Total volume traded off-book                                                                                                                                                                                                           |
| VOLUME_ODD_LOT         | long        | Volume of the Odd Lot Trades                                                                                                                                                                                                           |
| VOLUME_CONTINUOUS      | long        | Volume traded in the main orderbook during continuous trading                                                                                                                                                                          |
| VOLUME_AUCTION         | long        | Volume traded during auctions. Includes all auction types.                                                                                                                                                                             |
| VOLUME_OPENING_AUCTION | long        | Volume of the Opening Auction                                                                                                                                                                                                          |
| VOLUME_CLOSING_AUCTION | long        | Volume of the Closing Auction                                                                                                                                                                                                          |
| OMDSEQ                 | uint        | Sequence number allowing ticks of different types at the same timestamp to be sorted into the correct chronological order.  e.g. if a trade and a quote have the same timestamp, the one with the lower value of OMDSEQ arrived first. |

### CA_COMP_BARS - QTE_1M

1-minute quote bars

#### CA_COMP_BARS - QTE_1M Table Schema

| Field                 | Data Type   | Description                                                                                                                                                                                                                                       |
|-----------------------|-------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| SYMBOL_NAME           | string      | Symbol Name (Exchange Symbol for Equities & ETFs, and Starting with Exchange Product Code for Derivative Markets followed by expiry and strike as appropriate)                                                                                    |
| TIMESTAMP             | nsectime    | Event Timestamp (typically at a nano-second resolution)                                                                                                                                                                                           |
| FIRST_BID_TIME        | nsectime    | Time of the first best bid update in the current bar interval                                                                                                                                                                                     |
| FIRST_BID_PRICE       | double      | Price of the first best bid update in the current bar interval                                                                                                                                                                                    |
| FIRST_BID_SIZE        | long        | Size of the first best bid update in the current bar interval                                                                                                                                                                                     |
| FIRST_ASK_TIME        | nsectime    | Time of the first best ask update in the current bar interval                                                                                                                                                                                     |
| FIRST_ASK_PRICE       | double      | Price of the first best ask update in the current bar interval                                                                                                                                                                                    |
| FIRST_ASK_SIZE        | long        | Size of the first best ask update in the current bar interval                                                                                                                                                                                     |
| HIGH_BID_TIME         | nsectime    | Time of the bid quote that set HIGH_BID.  If there are multiple quotes at that price, the first one is used.                                                                                                                                      |
| HIGH_BID              | double      | Highest bid price in the current bar interval                                                                                                                                                                                                     |
| HIGH_BID_SIZE         | long        | Size of the bid quote that set HIGH_BID.  If there are multiple quotes at that price, the first one is used.                                                                                                                                      |
| ASK_PRICE_AT_HIGH_BID | double      | Ask price of the quote that set HIGH_BID.  If there are multiple bid quotes at HIGH_BID, the first one is used.                                                                                                                                   |
| ASK_SIZE_AT_HIGH_BID  | long        | Ask size of the quote that set HIGH_BID.  If there are multiple bid quotes at HIGH_BID, the first one is used.                                                                                                                                    |
| LOW_ASK_TIME          | nsectime    | Time of the bid quote that set LOW_ASK.  If there are multiple quotes at that price, the first one is used.                                                                                                                                       |
| LOW_ASK               | double      | Lowest ask price in the current bar interval                                                                                                                                                                                                      |
| LOW_ASK_SIZE          | long        | Size of the ask quote that set LOW_ASK.  If there are multiple quotes at that price, the first one is used.                                                                                                                                       |
| BID_PRICE_AT_LOW_ASK  | double      | Bid price of the quote that set LOW_ASK. If there are multiple ask quotes at LOW_ASK, the first one is used.                                                                                                                                      |
| BID_SIZE_LOW_ASK      | long        | Bid size of the quote that set LOW_ASK.  If there are multiple ask quotes at LOW_ASK, the first one is used.                                                                                                                                      |
| LAST_BID_TIME         | nsectime    | Time of the last best bid update in the current bar interval                                                                                                                                                                                      |
| LAST_BID_PRICE        | double      | Price of the last best bid update in the current bar interval                                                                                                                                                                                     |
| LAST_BID_SIZE         | long        | Size of the last best bid update in the current bar interval                                                                                                                                                                                      |
| LAST_ASK_TIME         | nsectime    | Time of the last best ask update in the current bar interval                                                                                                                                                                                      |
| LAST_ASK_PRICE        | double      | Price of the last best ask update in the current bar interval                                                                                                                                                                                     |
| LAST_ASK_SIZE         | long        | Size of the last best ask update in the current bar interval                                                                                                                                                                                      |
| MID_TWAP              | double      | Time-weighted average of the midpoint of the best bid/ask over the current bar interval.  [Note: One-sided or empty quotes are excluded from the calculation]                                                                                     |
| MID_MEDIAN            | double      | Median of the midpoint of the best bid/ask quotes over the current bar interval. [Note: One-sided or empty quotes are excluded from the calculation]                                                                                              |
| MID_LAST              | double      | Midpoint of the last best bid/ask in the current bar interval. [Note: One-sided or empty quotes are excluded from the calculation]                                                                                                                |
| SPREAD_MIN            | double      | Narrowest bid/ask spread, i.e. the lowest value of (best ask price - best bid price) over the current bar interval.   [Note: May be zero or negative if the book was locked/crossed. One-sided or empty quotes are excluded from the calculation] |
| SPREAD_MAX            | double      | Widest bid/ask spread, i.e. the highest value of (best ask price - best bid price) over the current bar interval.   [Note: May be zero or negative if the book was locked/crossed. One-sided or empty quotes are excluded from the calculation]   |
| SPREAD_TWAP           | double      | Time-weighted average of (best ask price - best bid price) over the current bar interval.  [Note: May be zero or negative if the book was locked/crossed. One-sided or empty quotes are excluded from the calculation]                            |
| SPREAD_MEDIAN         | double      | Median value of (best ask price - best bid price) over the current bar interval.   [Note: May be zero or negative if the book was locked/crossed. One-sided or empty quotes are excluded from the calculation]                                    |
| SPREAD_LAST           | double      | Last value of (best ask price - best bid price) over the current bar interval.  [Note: May be zero or negative if the book was locked/crossed. One-sided or empty quotes are excluded from the calculation]                                       |
| QUOTE_CURRENCY        | string[3]   | Currency in which a quote price is expressed.                                                                                                                                                                                                     |
| QUOTE_TICK_COUNT      | long        | Number of BBO quotes in the current bar interval                                                                                                                                                                                                  |
| CLOUD_DB              | string[32]  | In composite DBs: Identifies the source database for each tick.  In bars DBs: Identifies the database containing the tick data used to calculate the bars.                                                                                        |
| OMDSEQ                | uint        | Sequence number allowing ticks of different types at the same timestamp to be sorted into the correct chronological order.  e.g. if a trade and a quote have the same timestamp, the one with the lower value of OMDSEQ arrived first.            |

### CA_COMP_BARS - TRD_1D

Daily trade bars

#### CA_COMP_BARS - TRD_1D Table Schema

| Field            | Data Type   | Description                                                                                                                                                                                                                            |
|------------------|-------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| SYMBOL_NAME      | string      | Symbol Name (Exchange Symbol for Equities & ETFs, and Starting with Exchange Product Code for Derivative Markets followed by expiry and strike as appropriate)                                                                         |
| TIMESTAMP        | nsectime    | Event Timestamp (typically at a nano-second resolution)                                                                                                                                                                                |
| FIRST_TIME       | nsectime    | Timestamp of the first eligible trade in the current bar interval                                                                                                                                                                      |
| FIRST            | double      | Price of the first eligible trade in the current bar interval                                                                                                                                                                          |
| FIRST_SIZE       | long        | Size of the first eligible trade in the current bar interval                                                                                                                                                                           |
| HIGH_TIME        | nsectime    | Timestamp of the highest-priced eligible trade in the current bar interval.  If there are multiple eligible trades at that price, the first one is used.                                                                               |
| HIGH             | double      | DAY: High price for the current trading day  TRD_1M: Price of the highest-priced eligible trade in the current bar interval                                                                                                            |
| HIGH_SIZE        | long        | Size of the highest-priced eligible trade in the current bar interval.  If there are multiple eligible trades at that price, the first one is used.                                                                                    |
| LOW_TIME         | nsectime    | Timestamp of the lowest-priced eligible trade in the current bar interval.  If there are multiple eligible trades at that price, the first one is used.                                                                                |
| LOW              | double      | DAY: Low price for the current trading day.  TRD_1M: Price of the lowest-priced eligible trade in the current bar interval                                                                                                             |
| LOW_SIZE         | long        | Size of the lowest-priced eligible trade in the current bar interval.  If there are multiple eligible trades at that price, the first one is used.                                                                                     |
| LAST_TIME        | nsectime    | Timestamp of the last eligible trade in the current bar interval                                                                                                                                                                       |
| LAST             | double      | Price of the last eligible trade in the current bar interval                                                                                                                                                                           |
| LAST_SIZE        | long        | Size of the last eligible trade in the current bar interval                                                                                                                                                                            |
| VWAP             | double      | Volume-weighted average price                                                                                                                                                                                                          |
| TWAP             | double      | TIme-weighted average price                                                                                                                                                                                                            |
| VOLUME           | long        | DAY: Total volume traded on the current trading day  TRD_1M, VWAP_1H: Total volume of eligible trades in the current bar interval                                                                                                      |
| BUY_VOLUME       | long        | Traded volume originating from incoming buy orders.  Excludes trades involving hidden orders, as well as off-book trades and auction trades, for the which the side of the aggressive order is undefined or unknown.                   |
| SELL_VOLUME      | long        | Traded volume originating from incoming sell orders. Excludes trades involving hidden orders, as well as off-book trades and auction trades, for the which the side of the aggressive order is undefined or unknown.                   |
| TRADE_CURRENCY   | string[3]   | Currency in which a trade was executed.                                                                                                                                                                                                |
| TRADE_TICK_COUNT | long        | Number of eligible trades in the current bar interval                                                                                                                                                                                  |
| CLOUD_DB         | string[32]  | In composite DBs: Identifies the source database for each tick.  In bars DBs: Identifies the database containing the tick data used to calculate the bars.                                                                             |
| OMDSEQ           | uint        | Sequence number allowing ticks of different types at the same timestamp to be sorted into the correct chronological order.  e.g. if a trade and a quote have the same timestamp, the one with the lower value of OMDSEQ arrived first. |

### CA_COMP_BARS - TRD_1M

1-minute trade bars

#### CA_COMP_BARS - TRD_1M Table Schema

| Field            | Data Type   | Description                                                                                                                                                                                                                            |
|------------------|-------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| SYMBOL_NAME      | string      | Symbol Name (Exchange Symbol for Equities & ETFs, and Starting with Exchange Product Code for Derivative Markets followed by expiry and strike as appropriate)                                                                         |
| TIMESTAMP        | nsectime    | Event Timestamp (typically at a nano-second resolution)                                                                                                                                                                                |
| FIRST_TIME       | nsectime    | Timestamp of the first eligible trade in the current bar interval                                                                                                                                                                      |
| FIRST            | double      | Price of the first eligible trade in the current bar interval                                                                                                                                                                          |
| FIRST_SIZE       | long        | Size of the first eligible trade in the current bar interval                                                                                                                                                                           |
| HIGH_TIME        | nsectime    | Timestamp of the highest-priced eligible trade in the current bar interval.  If there are multiple eligible trades at that price, the first one is used.                                                                               |
| HIGH             | double      | DAY: High price for the current trading day  TRD_1M: Price of the highest-priced eligible trade in the current bar interval                                                                                                            |
| HIGH_SIZE        | long        | Size of the highest-priced eligible trade in the current bar interval.  If there are multiple eligible trades at that price, the first one is used.                                                                                    |
| LOW_TIME         | nsectime    | Timestamp of the lowest-priced eligible trade in the current bar interval.  If there are multiple eligible trades at that price, the first one is used.                                                                                |
| LOW              | double      | DAY: Low price for the current trading day.  TRD_1M: Price of the lowest-priced eligible trade in the current bar interval                                                                                                             |
| LOW_SIZE         | long        | Size of the lowest-priced eligible trade in the current bar interval.  If there are multiple eligible trades at that price, the first one is used.                                                                                     |
| LAST_TIME        | nsectime    | Timestamp of the last eligible trade in the current bar interval                                                                                                                                                                       |
| LAST             | double      | Price of the last eligible trade in the current bar interval                                                                                                                                                                           |
| LAST_SIZE        | long        | Size of the last eligible trade in the current bar interval                                                                                                                                                                            |
| VWAP             | double      | Volume-weighted average price                                                                                                                                                                                                          |
| TWAP             | double      | TIme-weighted average price                                                                                                                                                                                                            |
| VOLUME           | long        | DAY: Total volume traded on the current trading day  TRD_1M, VWAP_1H: Total volume of eligible trades in the current bar interval                                                                                                      |
| BUY_VOLUME       | long        | Traded volume originating from incoming buy orders.  Excludes trades involving hidden orders, as well as off-book trades and auction trades, for the which the side of the aggressive order is undefined or unknown.                   |
| SELL_VOLUME      | long        | Traded volume originating from incoming sell orders. Excludes trades involving hidden orders, as well as off-book trades and auction trades, for the which the side of the aggressive order is undefined or unknown.                   |
| TRADE_CURRENCY   | string[3]   | Currency in which a trade was executed.                                                                                                                                                                                                |
| TRADE_TICK_COUNT | long        | Number of eligible trades in the current bar interval                                                                                                                                                                                  |
| CLOUD_DB         | string[32]  | In composite DBs: Identifies the source database for each tick.  In bars DBs: Identifies the database containing the tick data used to calculate the bars.                                                                             |
| OMDSEQ           | uint        | Sequence number allowing ticks of different types at the same timestamp to be sorted into the correct chronological order.  e.g. if a trade and a quote have the same timestamp, the one with the lower value of OMDSEQ arrived first. |

### CA_COMP_BARS - VWAP_1H

1-hour VWAP bars

#### CA_COMP_BARS - VWAP_1H Table Schema

| Field       | Data Type   | Description                                                                                                                                                                                                                            |
|-------------|-------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| SYMBOL_NAME | string      | Symbol Name (Exchange Symbol for Equities & ETFs, and Starting with Exchange Product Code for Derivative Markets followed by expiry and strike as appropriate)                                                                         |
| TIMESTAMP   | nsectime    | Event Timestamp (typically at a nano-second resolution)                                                                                                                                                                                |
| VWAP        | double      | Volume-weighted average price                                                                                                                                                                                                          |
| TWAP        | double      | TIme-weighted average price                                                                                                                                                                                                            |
| VOLUME      | double      | DAY: Total volume traded on the current trading day  TRD_1M, VWAP_1H: Total volume of eligible trades in the current bar interval                                                                                                      |
| CURRENCY    | string[64]  | Currency in which the instrument’s price is expressed (or nominal currency for bonds traded as a % of nominal).                                                                                                                        |
| CLOUD_DB    | string[32]  | In composite DBs: Identifies the source database for each tick.  In bars DBs: Identifies the database containing the tick data used to calculate the bars.                                                                             |
| OMDSEQ      | uint        | Sequence number allowing ticks of different types at the same timestamp to be sorted into the correct chronological order.  e.g. if a trade and a quote have the same timestamp, the one with the lower value of OMDSEQ arrived first. |



## CA_COMP_DAILY

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* KEY_DATA - Key metrics including Industry Sector, Shares Outstanding, Free Float, Returns, Total Returns, SMA, ADV and Volatility
* STAT - Static data, e.g. ISIN, description, security type



### CA_COMP_DAILY - DAY

Daily price and statistical data, e.g. closing price, settlement price, open interest

#### CA_COMP_DAILY - DAY Table Schema

| Field                  | Data Type   | Description                                                                                                                                                                                                                            |
|------------------------|-------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| SYMBOL_NAME            | string      | Symbol Name (Exchange Symbol for Equities & ETFs, and Starting with Exchange Product Code for Derivative Markets followed by expiry and strike as appropriate)                                                                         |
| TIMESTAMP              | nsectime    | Event Timestamp (typically at a nano-second resolution)                                                                                                                                                                                |
| VENUE_ID               | string[4]   | Venue to which the tick relates. Typically a MIC.                                                                                                                                                                                      |
| OPEN                   | double      | Open price for the current trading day                                                                                                                                                                                                 |
| HIGH                   | double      | DAY: High price for the current trading day  TRD_1M: Price of the highest-priced eligible trade in the current bar interval                                                                                                            |
| LOW                    | double      | DAY: Low price for the current trading day.  TRD_1M: Price of the lowest-priced eligible trade in the current bar interval                                                                                                             |
| CLOSE                  | double      | Closing price                                                                                                                                                                                                                          |
| VOLUME                 | long        | DAY: Total volume traded on the current trading day  TRD_1M, VWAP_1H: Total volume of eligible trades in the current bar interval                                                                                                      |
| TRADE_COUNT            | long        | Number of trades on the current trading day                                                                                                                                                                                            |
| TURNOVER               | double      | Total monetary value traded on the current trading day. Note: The value will typically be rounded to the nearest integer.                                                                                                              |
| VWAP                   | double      | Volume-weighted average price                                                                                                                                                                                                          |
| VOLUME_LIT             | long        | Volume traded in a lit orderbook                                                                                                                                                                                                       |
| VOLUME_DARK            | long        | Volume traded in a dark orderbook                                                                                                                                                                                                      |
| OFF_BOOK_VOLUME        | long        | Total volume traded off-book                                                                                                                                                                                                           |
| VOLUME_ODD_LOT         | long        | Volume of the Odd Lot Trades                                                                                                                                                                                                           |
| VOLUME_CONTINUOUS      | long        | Volume traded in the main orderbook during continuous trading                                                                                                                                                                          |
| VOLUME_AUCTION         | long        | Volume traded during auctions. Includes all auction types.                                                                                                                                                                             |
| VOLUME_OPENING_AUCTION | long        | Volume of the Opening Auction                                                                                                                                                                                                          |
| VOLUME_CLOSING_AUCTION | long        | Volume of the Closing Auction                                                                                                                                                                                                          |
| OMDSEQ                 | uint        | Sequence number allowing ticks of different types at the same timestamp to be sorted into the correct chronological order.  e.g. if a trade and a quote have the same timestamp, the one with the lower value of OMDSEQ arrived first. |

### CA_COMP_DAILY - KEY_DATA

Key metrics including Industry Sector, Shares Outstanding, Free Float, Returns, Total Returns, SMA, ADV and Volatility

#### CA_COMP_DAILY - KEY_DATA Table Schema

| Field                     | Data Type   | Description                                                                                                                                                                                                                            |
|---------------------------|-------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| SYMBOL_NAME               | string      | Symbol Name (Exchange Symbol for Equities & ETFs, and Starting with Exchange Product Code for Derivative Markets followed by expiry and strike as appropriate)                                                                         |
| TIMESTAMP                 | nsectime    | Event Timestamp (typically at a nano-second resolution)                                                                                                                                                                                |
| INDUSTRY_SECTOR           | string[64]  | Broad industry classification                                                                                                                                                                                                          |
| HIGH_52W                  | double      | Highest price over the last 52 weeks                                                                                                                                                                                                   |
| LOW_52W                   | double      | Lowest price over the last 52 weeks                                                                                                                                                                                                    |
| HIGH_52W_DATE             | string[64]  | Date of the 52-week high                                                                                                                                                                                                               |
| LOW_52W_DATE              | string[64]  | Date of the 52-week low                                                                                                                                                                                                                |
| SHARES_OUTSTANDING        | double      | Shares / quantity outstanding                                                                                                                                                                                                          |
| FREE_FLOAT                | double      | Number of shares available for public trading                                                                                                                                                                                          |
| RETURN_YTD                | double      | Price return year to date                                                                                                                                                                                                              |
| RETURN_MTD                | double      | Price return month to date                                                                                                                                                                                                             |
| RETURN_1D                 | double      | Price return over the last 1 trading day                                                                                                                                                                                               |
| RETURN_5D                 | double      | Price return over the last 5 trading days                                                                                                                                                                                              |
| RETURN_10D                | double      | Price return over the last 10 trading days                                                                                                                                                                                             |
| RETURN_20D                | double      | Price return over the last 20 trading days                                                                                                                                                                                             |
| RETURN_30D                | double      | Price return over the last 30 trading days                                                                                                                                                                                             |
| RETURN_50D                | double      | Price return over the last 50 trading days                                                                                                                                                                                             |
| RETURN_90D                | double      | Price return over the last 90 trading days                                                                                                                                                                                             |
| RETURN_252D               | double      | Price return over the last 252 trading days                                                                                                                                                                                            |
| TOTAL_RETURN_YTD          | double      | Total return (including dividends) year to date                                                                                                                                                                                        |
| TOTAL_RETURN_MTD          | double      | Total return (including dividends) month to date                                                                                                                                                                                       |
| TOTAL_RETURN_1D           | double      | Total return (including dividends) over the last 1 trading day                                                                                                                                                                         |
| TOTAL_RETURN_5D           | double      | Total return (including dividends) over the last 5 trading days                                                                                                                                                                        |
| TOTAL_RETURN_10D          | double      | Total return (including dividends) over the last 10 trading days                                                                                                                                                                       |
| TOTAL_RETURN_20D          | double      | Total return (including dividends) over the last 20 trading days                                                                                                                                                                       |
| TOTAL_RETURN_30D          | double      | Total return (including dividends) over the last 30 trading days                                                                                                                                                                       |
| TOTAL_RETURN_50D          | double      | Total return (including dividends) over the last 50 trading days                                                                                                                                                                       |
| TOTAL_RETURN_90D          | double      | Total return (including dividends) over the last 90 trading days                                                                                                                                                                       |
| TOTAL_RETURN_252D         | double      | Total return (including dividends) over the last 252 trading days                                                                                                                                                                      |
| SMA_5D                    | double      | Simple moving average of price over the last 5 trading days                                                                                                                                                                            |
| SMA_10D                   | double      | Simple moving average of price over the last 10 trading days                                                                                                                                                                           |
| SMA_20D                   | double      | Simple moving average of price over the last 20 trading days                                                                                                                                                                           |
| SMA_30D                   | double      | Simple moving average of price over the last 30 trading days                                                                                                                                                                           |
| SMA_50D                   | double      | Simple moving average of price over the last 50 trading days                                                                                                                                                                           |
| SMA_252D                  | double      | Simple moving average of price over the last 252 trading days                                                                                                                                                                          |
| VOLATILITY_5D             | double      | Price volatility over the last 5 trading days                                                                                                                                                                                          |
| VOLATILITY_10D            | double      | Price volatility over the last 10 trading days                                                                                                                                                                                         |
| VOLATILITY_20D            | double      | Price volatility over the last 20 trading days                                                                                                                                                                                         |
| VOLATILITY_30D            | double      | Price volatility over the last 30 trading days                                                                                                                                                                                         |
| VOLATILITY_50D            | double      | Price volatility over the last 50 trading days                                                                                                                                                                                         |
| VOLATILITY_252D           | double      | Price volatility over the last 252 trading days                                                                                                                                                                                        |
| AVERAGE_DAILY_VOLUME_5D   | double      | Average daily traded volume over the last 5 trading days                                                                                                                                                                               |
| AVERAGE_DAILY_VOLUME_10D  | double      | Average daily traded volume over the last 10 trading days                                                                                                                                                                              |
| AVERAGE_DAILY_VOLUME_20D  | double      | Average daily traded volume over the last 20 trading days                                                                                                                                                                              |
| AVERAGE_DAILY_VOLUME_30D  | double      | Average daily traded volume over the last 30 trading days                                                                                                                                                                              |
| AVERAGE_DAILY_VOLUME_50D  | double      | Average daily traded volume over the last 50 trading days                                                                                                                                                                              |
| AVERAGE_DAILY_VOLUME_252D | double      | Average daily traded volume over the last 252 trading days                                                                                                                                                                             |
| AVERAGE_DAILY_VALUE_5D    | double      | Average daily traded value over the last 5 trading days                                                                                                                                                                                |
| AVERAGE_DAILY_VALUE_10D   | double      | Average daily traded value over the last 10 trading days                                                                                                                                                                               |
| AVERAGE_DAILY_VALUE_20D   | double      | Average daily traded value over the last 20 trading days                                                                                                                                                                               |
| AVERAGE_DAILY_VALUE_30D   | double      | Average daily traded value over the last 30 trading days                                                                                                                                                                               |
| AVERAGE_DAILY_VALUE_50D   | double      | Average daily traded value over the last 50 trading days                                                                                                                                                                               |
| AVERAGE_DAILY_VALUE_252D  | double      | Average daily traded value over the last 252 trading days                                                                                                                                                                              |
| OMDSEQ                    | uint        | Sequence number allowing ticks of different types at the same timestamp to be sorted into the correct chronological order.  e.g. if a trade and a quote have the same timestamp, the one with the lower value of OMDSEQ arrived first. |

### CA_COMP_DAILY - STAT

Static data, e.g. ISIN, description, security type

#### CA_COMP_DAILY - STAT Table Schema

| Field       | Data Type   | Description                                                                                                                                                                                                                            |
|-------------|-------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| SYMBOL_NAME | string      | Symbol Name (Exchange Symbol for Equities & ETFs, and Starting with Exchange Product Code for Derivative Markets followed by expiry and strike as appropriate)                                                                         |
| TIMESTAMP   | nsectime    | Event Timestamp (typically at a nano-second resolution)                                                                                                                                                                                |
| NAME        | string[100] | Description of the instrument                                                                                                                                                                                                          |
| ISIN        | string[12]  | ISIN code                                                                                                                                                                                                                              |
| EXCH_SYMBOL | string[20]  | Ticker symbol specified by the exchange                                                                                                                                                                                                |
| PRIMARY_MIC | string[4]   | MIC of the instrument’s primary listing market, or the reference market for instruments traded on an MTF                                                                                                                               |
| SEC_TYPE    | string[40]  | Security type, e.g. Equity, ETF, Future                                                                                                                                                                                                |
| CURRENCY    | string[3]   | Currency in which the instrument’s price is expressed (or nominal currency for bonds traded as a % of nominal).                                                                                                                        |
| LOT_SIZE    | double      | All standard order sizes must be an integer multiple of the Lot Size                                                                                                                                                                   |
| OMDSEQ      | uint        | Sequence number allowing ticks of different types at the same timestamp to be sorted into the correct chronological order.  e.g. if a trade and a quote have the same timestamp, the one with the lower value of OMDSEQ arrived first. |



## CA_COMP_MKT_SHARE

Database includes the following tick types:

* QTE_NBBO_DAY - Daily Quote Metrics by Venue related to the NBBO
* TRD_NBBO_DAY - Daily Trade Metrics by Venue related to the NBBO



### CA_COMP_MKT_SHARE - QTE_NBBO_DAY

Daily Quote Metrics by Venue related to the NBBO

#### CA_COMP_MKT_SHARE - QTE_NBBO_DAY Table Schema

| Field                   | Data Type   | Description                                                                                                                                                    |
|-------------------------|-------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| SYMBOL_NAME             | string      | Symbol Name (Exchange Symbol for Equities & ETFs, and Starting with Exchange Product Code for Derivative Markets followed by expiry and strike as appropriate) |
| TIMESTAMP               | nsectime    | Event Timestamp (typically at a nano-second resolution)                                                                                                        |
| NBBO_DURATION           | double      | Main Session Duration in seconds that a valid NBBO is present                                                                                                  |
| AT_NBBO_BOTH_DURATION   | double      | Main Session Duration in seconds for the exchange to be at both the NBBO Bid and Ask                                                                           |
| AT_NBBO_BID_DURATION    | double      | Main Session Duration in seconds for the exchange to be at the NBBO Bid                                                                                        |
| AT_NBBO_ASK_DURATION    | double      | Main Session Duration in seconds for the exchange to be at the NBBO Ask                                                                                        |
| AT_NBBO_EITHER_DURATION | double      | Main Session Duration in seconds for the exchange to be at either or both the NBBO Bid or Ask                                                                  |
| AT_NBBO_BOTH_SIZE       | double      | Main Session Time Weighted Average of the sum of BID_SIZE and ASK_SIZE from Exchange, when at the NBBO                                                         |
| AT_NBBO_BID_SIZE        | double      | Main Session Time Weighted Average of the BID_SIZE from Exchange, when at the NBBO Bid                                                                         |
| AT_NBBO_ASK_SIZE        | double      | Main Session Time Weighted Average of the ASK_SIZE from Exchange, when at the NBBO Ask                                                                         |
| AT_NBBO_EITHER_SIZE     | double      | Main Session Time Weighted Average of the Bid and Ask Size from Exchange, when at either or both the NBBO Bid or Ask.  Size not at NBBO is not included.       |
| VENUE_ID                | string[4]   | Venue to which the tick relates. Typically a MIC.                                                                                                              |

### CA_COMP_MKT_SHARE - TRD_NBBO_DAY

Daily Trade Metrics by Venue related to the NBBO

#### CA_COMP_MKT_SHARE - TRD_NBBO_DAY Table Schema

| Field                       | Data Type   | Description                                                                                                                                                    |
|-----------------------------|-------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| SYMBOL_NAME                 | string      | Symbol Name (Exchange Symbol for Equities & ETFs, and Starting with Exchange Product Code for Derivative Markets followed by expiry and strike as appropriate) |
| TIMESTAMP                   | nsectime    | Event Timestamp (typically at a nano-second resolution)                                                                                                        |
| TRADE_VALUE                 | double      | Total monetary value traded on the current trading day.  Note: The value will typically be rounded to the nearest integer.                                     |
| VOLUME                      | double      | DAY: Total volume traded on the current trading day  TRD_1M, VWAP_1H: Total volume of eligible trades in the current bar interval                              |
| TRADE_COUNT                 | double      | Number of trades on the current trading day                                                                                                                    |
| TRADE_VALUE_CONTINUOUS      | double      | Traded Value in the main orderbook during continuous trading                                                                                                   |
| VOLUME_CONTINUOUS           | double      | Volume traded in the main orderbook during continuous trading                                                                                                  |
| TRADE_COUNT_CONTINUOUS      | double      | Trade Count in the main orderbook during continuous trading                                                                                                    |
| TRADE_VALUE_AT_MID          | double      | Main Session Traded Value for Trades at the NBBO Mid                                                                                                           |
| VOLUME_AT_MID               | double      | Main Session Volume for Trades at the NBBO Mid                                                                                                                 |
| TRADE_COUNT_AT_MID          | double      | Main Session Trade Count for Trades at the NBBO Mid                                                                                                            |
| TRADE_VALUE_AT_NBBO         | double      | Main Session Traded Value for Trades at the NBBO                                                                                                               |
| VOLUME_AT_NBBO              | double      | Main Session Volume for Trades at the NBBO                                                                                                                     |
| TRADE_COUNT_AT_NBBO         | double      | Main Session Trade Count for Trades at the NBBO                                                                                                                |
| TRADE_VALUE_INSIDE_NBBO     | double      | Main Session Traded Value for Trades inside the NBBO, excluding Mid                                                                                            |
| VOLUME_INSIDE_NBBO          | double      | Main Session Volume for Trades inside the NBBO, excluding Mid                                                                                                  |
| TRADE_COUNT_INSIDE_NBBO     | double      | Main Session Trade Count for Trades inside the NBBO, excluding Mid                                                                                             |
| TRADE_VALUE_OUTSIDE_NBBO    | double      | Main Session Traded Value for Trades outside the NBBO                                                                                                          |
| VOLUME_OUTSIDE_NBBO         | double      | Main Session Volume for Trades outside the NBBO                                                                                                                |
| TRADE_COUNT_OUTSIDE_NBBO    | double      | Main Session Trade Count for Trades outside the NBBO                                                                                                           |
| TRADE_VALUE_AUCTION         | double      | Traded Value traded during auctions. Includes all auction types.                                                                                               |
| VOLUME_AUCTION              | double      | Volume traded during auctions. Includes all auction types.                                                                                                     |
| TRADE_COUNT_AUCTION         | double      | Trade Count during auctions. Includes all auction types.                                                                                                       |
| TRADE_VALUE_OPENING_AUCTION | double      | Trade Value for Opening Auction Trades                                                                                                                         |
| VOLUME_OPENING_AUCTION      | double      | Volume of the Opening Auction                                                                                                                                  |
| TRADE_COUNT_OPENING_AUCTION | double      | Trade Count for Opening Auction Trades                                                                                                                         |
| TRADE_VALUE_CLOSING_AUCTION | double      | Trade Value for Closing Auction Trades                                                                                                                         |
| VOLUME_CLOSING_AUCTION      | double      | Volume of the Closing Auction                                                                                                                                  |
| TRADE_COUNT_CLOSING_AUCTION | double      | Trade Count for Closing Auction Trades                                                                                                                         |
| TRADE_VALUE_ODD_LOT         | double      | Traded Value for Odd Lot Trades                                                                                                                                |
| VOLUME_ODD_LOT              | double      | Volume of the Odd Lot Trades                                                                                                                                   |
| TRADE_COUNT_ODD_LOT         | double      | Trade Count for Odd Lot Trades                                                                                                                                 |
| TRADE_VALUE_ROUND_LOT       | double      | Traded Value for Round Lot Trades                                                                                                                              |
| VOLUME_ROUND_LOT            | double      | Volume of Round Lot Trades                                                                                                                                     |
| TRADE_COUNT_ROUND_LOT       | double      | Trade Count for Round Lot Trades                                                                                                                               |
| TRADE_VALUE_BLOCK           | double      | Block Traded Value where block is a trade with value > $200,000 or volume > 10,000                                                                             |
| BLOCK_VOLUME                | double      | Total volume of block trades executed on the current day                                                                                                       |
| TRADE_COUNT_BLOCK           | double      | Block Count where block is a trade with value > $200,000 or volume > 10,000                                                                                    |
| TRADE_VALUE_OFF_BOOK        | double      | Traded Value traded off-book                                                                                                                                   |
| OFF_BOOK_VOLUME             | double      | Total volume traded off-book                                                                                                                                   |
| TRADE_COUNT_OFF_BOOK        | double      | Trade Count traded off-book                                                                                                                                    |
| TRADE_VALUE_DARK            | double      | Traded Value traded in a dark orderbook                                                                                                                        |
| VOLUME_DARK                 | double      | Volume traded in a dark orderbook                                                                                                                              |
| TRADE_COUNT_DARK            | double      | Trade Count traded in a dark orderbook                                                                                                                         |
| TRADE_VALUE_LIT             | double      | Traded Value traded in a lit orderbook                                                                                                                         |
| VOLUME_LIT                  | double      | Volume traded in a lit orderbook                                                                                                                               |
| TRADE_COUNT_LIT             | double      | Trade Count traded in a lit orderbook                                                                                                                          |
| VENUE_ID                    | string[4]   | Venue to which the tick relates. Typically a MIC.                                                                                                              |



## CA_COMP_TCA

Database includes the following tick types:

* TRD_TCA - Trades enriched with pravailing quotes / nbbo and offsets



### CA_COMP_TCA - TRD_TCA

Trades enriched with pravailing quotes / nbbo and offsets

#### CA_COMP_TCA - TRD_TCA Table Schema

| Field             | Data Type   | Description                                                                                                                                                                                                                            |
|-------------------|-------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| SYMBOL_NAME       | string      | Symbol Name (Exchange Symbol for Equities & ETFs, and Starting with Exchange Product Code for Derivative Markets followed by expiry and strike as appropriate)                                                                         |
| TIMESTAMP         | nsectime    | Event Timestamp (typically at a nano-second resolution)                                                                                                                                                                                |
| PRICE             | double      | TRD: Trade price, IDX: Index value, IND: Indicative price, PRL: Price point to which the depth entry relates, PRL_FULL: Order price, FIXING: Fixing price, RFC: Price associated with a Request for Cross                              |
| SIZE              | long        | TRD: Trade size, IND: Indicative size, PRL: Size at the relevant price point, PRL_FULL: Order size, RFQ: Size associated with a Request for Quote, RFC: Size associated with a Request for Cross                                       |
| TRADE_VENUE       | string[4]   | Identifies the venue where a trade was executed.   Typically a MIC, with the special values XOFF for off-exchange and SINT for Systematic Internaliser trades.                                                                         |
| BUYER             | string[4]   | ID of the market participant on the buy side of a trade                                                                                                                                                                                |
| SELLER            | string[4]   | ID of the market participant on the sell side of a trade                                                                                                                                                                               |
| AGGRESSOR_SIDE    | string[1]   | Indicates whether a trade resulted from an incoming buy or sell order.                                                                                                                                                                 |
| TRADE_TYPE        | string[8]   | Type of trade                                                                                                                                                                                                                          |
| ODD_LOT           | string[1]   | Indicates whether a trade was an odd lot                                                                                                                                                                                               |
| BYPASS            | string[1]   | Identifies whether the trade resulted from a Bypass order                                                                                                                                                                              |
| SPECIAL_TERMS     | string[2]   | Indicates any non-standard settlement / execution terms associated with a trade                                                                                                                                                        |
| TRADE_PERIOD      | string[1]   | Market period during which a trade was executed.                                                                                                                                                                                       |
| BOOK_TYPE         | string[1]   | Type of order book or trading mechanism through which a trade was executed.                                                                                                                                                            |
| TRADE_ID          | string[24]  | Trade identifier, generally the ID assigned by the matching engine                                                                                                                                                                     |
| CLOUD_DB          | string[16]  | In composite DBs: Identifies the source database for each tick.  In bars DBs: Identifies the database containing the tick data used to calculate the bars.                                                                             |
| OMDSEQ            | uint        | Sequence number allowing ticks of different types at the same timestamp to be sorted into the correct chronological order.  e.g. if a trade and a quote have the same timestamp, the one with the lower value of OMDSEQ arrived first. |
| ASK_PRICE         | double      | Best ask price. A null value is used if the ask side is empty, or if the best ask is set by unpriced orders (e.g. market orders)                                                                                                       |
| BID_PRICE         | double      | Best bid price. A null value is used if the bid side is empty, or if the best bid is set by unpriced orders (e.g. market orders)                                                                                                       |
| MID_PRICE         | double      | Midpoint of the best bid/ask; set to null (NaN) if the book is crossed                                                                                                                                                                 |
| MID_PRICE_B60000  | double      | Mid Price back 60s before the Trade Execution                                                                                                                                                                                          |
| MID_PRICE_B30000  | double      | Mid Price back 30s before the Trade Execution                                                                                                                                                                                          |
| MID_PRICE_B10000  | double      | Mid Price back 10s before the Trade Execution                                                                                                                                                                                          |
| MID_PRICE_B1000   | double      | Mid Price back 1s before the Trade Execution                                                                                                                                                                                           |
| MID_PRICE_B100    | double      | Mid Price back 100ms before the Trade Execution                                                                                                                                                                                        |
| MID_PRICE_B10     | double      | Mid Price back 10ms before the Trade Execution                                                                                                                                                                                         |
| MID_PRICE_F10     | double      | Mid Price forward 10ms after the Trade Execution                                                                                                                                                                                       |
| MID_PRICE_F100    | double      | Mid Price forward 100ms after the Trade Execution                                                                                                                                                                                      |
| MID_PRICE_F500    | double      | Mid Price forward 500ms after the Trade Execution                                                                                                                                                                                      |
| MID_PRICE_F1000   | double      | Mid Price forward 1s after the Trade Execution                                                                                                                                                                                         |
| MID_PRICE_F2000   | double      | Mid Price forward 2s after the Trade Execution                                                                                                                                                                                         |
| MID_PRICE_F5000   | double      | Mid Price forward 5s after the Trade Execution                                                                                                                                                                                         |
| MID_PRICE_F10000  | double      | Mid Price forward 10s after the Trade Execution                                                                                                                                                                                        |
| MID_PRICE_F30000  | double      | Mid Price forward 30s after the Trade Execution                                                                                                                                                                                        |
| MID_PRICE_F60000  | double      | Mid Price forward 1min after the Trade Execution                                                                                                                                                                                       |
| MID_PRICE_F90000  | double      | Mid Price forward 90s after the Trade Execution                                                                                                                                                                                        |
| MID_PRICE_F120000 | double      | Mid Price forward 2mins after the Trade Execution                                                                                                                                                                                      |
| MID_PRICE_F180000 | double      | Mid Price forward 3mins after the Trade Execution                                                                                                                                                                                      |
| MID_PRICE_F300000 | double      | Mid Price forward 5mins after the Trade Execution                                                                                                                                                                                      |
| MID_PRICE_F600000 | double      | Mid Price forward 10mins after the Trade Execution                                                                                                                                                                                     |
| MID_PRICE_F900000 | double      | Mid Price forward 15mins after the Trade Execution                                                                                                                                                                                     |
| OPEN              | double      | Open price for the current trading day                                                                                                                                                                                                 |
| HIGH              | double      | DAY: High price for the current trading day  TRD_1M: Price of the highest-priced eligible trade in the current bar interval                                                                                                            |
| LOW               | double      | DAY: Low price for the current trading day.  TRD_1M: Price of the lowest-priced eligible trade in the current bar interval                                                                                                             |
| CLOSE             | double      | Closing price                                                                                                                                                                                                                          |
