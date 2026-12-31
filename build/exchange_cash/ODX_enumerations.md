# Osaka Digital Exchange (ODX) Enumerations

Trades, quotes, bars and book depth from the Osaka Digital Exchange (ODX), a proprietary trading system (PTS) for Japanese equities, with history from December 2026. ODX launched as Japan’s third equity PTS, and competes with the Tokyo Stock Exchange. Covered stocks include Nikkei 225 and TOPIX constituents. The full Japanese Equity market is avaiable in the JP_COMP dataset.

The following fields have Enumerations:

* AGGRESSOR_SIDE - Indicates whether a trade resulted from an incoming buy or sell order.
* TRADE_TYPE - Type of trade
* TRADE_PERIOD - Market period during which a trade was executed.
* BOOK_TYPE - Type of order book or trading mechanism through which a trade was executed.
* TRADE_SESSION - Trading session from which a trade originates, e.g. “Day”, “Night”
* QUOTE_SESSION - Trading session from which the quote originates, e.g. “Day”, “Night”
* MKT_PHASE - Indicates the instrument’s current market phase, as specified by the trading venue

#### AGGRESSOR_SIDE - Enumeration

| Enumeration ID   | Enumeration Description                                           |
|------------------|-------------------------------------------------------------------|
| ‘””’             | Undefined (e.g. off-book trades, trades against hidden liquidity) |
| B                | Buy                                                               |
| S                | Sell                                                              |

#### TRADE_TYPE - Enumeration

| Enumeration ID   | Enumeration Description   |
|------------------|---------------------------|
| ‘””’             | Regular trade             |

#### TRADE_PERIOD - Enumeration

| Enumeration ID   | Enumeration Description   |
|------------------|---------------------------|
| -                | Regular trading           |

#### BOOK_TYPE - Enumeration

|   Enumeration ID | Enumeration Description   |
|------------------|---------------------------|
|                0 | Lit order book            |

#### TRADE_SESSION - Enumeration

| Enumeration ID   | Enumeration Description   |
|------------------|---------------------------|
| Day              | Day session               |

#### QUOTE_SESSION - Enumeration

| Enumeration ID   | Enumeration Description   |
|------------------|---------------------------|
| Day              | Day session               |

#### MKT_PHASE - Enumeration

| Enumeration ID   | Enumeration Description   |
|------------------|---------------------------|
| C                | End of day                |
| E                | Closed                    |
| M                | End of trading            |
| O                | Start of day              |
| Q                | Continuous trading        |
| S                | Accepting orders          |

