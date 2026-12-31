# Euronext Equity + Index Derivatives Enumerations

Futures, options and spreads with Trades, Quotes and bars from Euronext’s equity and index derivatives markets in Paris, Amsterdam, Brussels, Lisbon and Oslo, with futures from January 2011 and options from March 2023. Key contracts include CAC 40, AEX and OBX index futures and options, and single-stock options on large European companies.

The following fields have Enumerations:

* MMT_CROSS_IND - Identifies agency cross trades, where a broker crossed two client orders outside the order book.
* MMT_DEFERRAL_TYPE - Type of publication deferral or subsequent enrichment applied to a trade report.
* MMT_DIVIDEND_IND - Identifies whether a trade includes special dividend arrangements, e.g. a trade sold cum-dividend during an ex-dividend period.
* MMT_DUP_IND - Identifies trades reported to more than one Approved Publication Arrangement.
* MMT_MKT_MECH - Market mechanism through which a trade was executed.
* MMT_MOD_IND - Identifies trade cancellations, or amendments of a previous trade.
* MMT_OFF_BOOK_AUTO_IND - Identifies whether an off-book trade report was executed via a manual or automated process.
* MMT_PRICE_FORMING_IND - Identifies whether a trade is price-forming, or contributes to the price discovery process.
* MMT_PUB_MODE - Identifies whether a trade was subject to delayed publication, and the reason for the deferral.
* MMT_TRANS_CAT - Identifies various special categories of trade.
* MMT_TRD_MODE - Trading period during which an on-book trade was executed, or origin of an off-book trade report (on-exchange / off-exchange / SI).
* TRADE_TYPE - Type of trade

#### MMT_CROSS_IND - Enumeration

| Enumeration ID   | Enumeration Description   |
|------------------|---------------------------|
| -                | Not a cross trade         |
| X                | Agency cross trade        |

#### MMT_DEFERRAL_TYPE - Enumeration

| Enumeration ID   | Enumeration Description   |
|------------------|---------------------------|
| -                | No deferral / unspecified |

#### MMT_DIVIDEND_IND - Enumeration

| Enumeration ID   | Enumeration Description   |
|------------------|---------------------------|
| -                | Not applicable            |

#### MMT_DUP_IND - Enumeration

| Enumeration ID   | Enumeration Description   |
|------------------|---------------------------|
| -                | Unique trade report       |

#### MMT_MKT_MECH - Enumeration

|   Enumeration ID | Enumeration Description   |
|------------------|---------------------------|
|                1 | Central Limit Order Book  |
|                4 | Off Book                  |
|                6 | Request for Quote         |

#### MMT_MOD_IND - Enumeration

| Enumeration ID   | Enumeration Description   |
|------------------|---------------------------|
| -                | New trade                 |
| A                | Amended trade             |
| C                | Trade cancellation        |

#### MMT_OFF_BOOK_AUTO_IND - Enumeration

| Enumeration ID   | Enumeration Description   |
|------------------|---------------------------|
| -                | Not applicable            |

#### MMT_PRICE_FORMING_IND - Enumeration

| Enumeration ID   | Enumeration Description                               |
|------------------|-------------------------------------------------------|
| J                | Trade not contributing to the price discovery process |
| P                | Plain vanilla (price-forming) trade                   |
| Z                | Price not applicable                                  |

#### MMT_PUB_MODE - Enumeration

| Enumeration ID   | Enumeration Description   |
|------------------|---------------------------|
| -                | Immediate publication     |

#### MMT_TRANS_CAT - Enumeration

| Enumeration ID   | Enumeration Description   |
|------------------|---------------------------|
| -                | Not applicable            |
| Y                | Exchange for Physical     |
| Z                | Package trade             |

#### MMT_TRD_MODE - Enumeration

| Enumeration ID   | Enumeration Description       |
|------------------|-------------------------------|
| 2                | Continuous trading            |
| 5                | Trade reporting (on-exchange) |
| O                | Opening auction               |
| U                | Unscheduled auction           |

#### TRADE_TYPE - Enumeration

|   Enumeration ID | Enumeration Description                      |
|------------------|----------------------------------------------|
|               10 | Guaranteed Cross                             |
|               11 | Against Actual                               |
|               12 | Asset Allocation                             |
|               14 | Exchange for Swap                            |
|               29 | Strategy leg trade                           |
|               30 | LIS leg trade                                |
|               31 | Basis leg trade                              |
|               33 | Guaranteed Cross leg trade                   |
|               34 | Against Actual leg trade                     |
|               35 | Asset Allocation leg trade                   |
|               37 | EFS leg trade                                |
|               38 | EFP leg trade                                |
|               39 | AtomX trade                                  |
|               43 | Request for Cross (RFC) trade                |
|               44 | RFC leg trade                                |
|               49 | Delta Neutral trade - underlying futures leg |
|                6 | Standard trade                               |
|                7 | Large in Scale (LIS) trade                   |
|                8 | Basis trade                                  |
|                9 | Large in Scale Package Trade                 |

