# Canadian Consolidated Market Sample Enumerations

A sample of the CA_COMP consolidated tape database covering a subset of symbols across all Canadian equity marketplaces, including TSX, TSX Venture, Cboe Canada, CSE, TSX Alpha, Nasdaq CXC/CX2 and Canadian ATSs, between January 2, 2024 and March 31, 2024. It includes consolidated trades, quotes, NBBO and bars for evaluating how liquidity in Canadian stocks is split across venues. The full database covers constituents of the S&P/TSX Composite and S&P/TSX 60.

The following fields have Enumerations:

* AGGRESSOR_SIDE - Indicates whether a trade resulted from an incoming buy or sell order.
* BOOK_TYPE - Type of order book or trading mechanism through which a trade was executed.
* BUYER - ID of the market participant on the buy side of a trade
* BYPASS - Identifies whether the trade resulted from a Bypass order
* ODD_LOT - Indicates whether a trade was an odd lot
* OMD_STATUS - Indicates an instrument’s current trading status. Values are normalized across all DBs.
* QUOTE_VENUE - Venue (MIC) from which a quote originates
* SELLER - ID of the market participant on the sell side of a trade
* SPECIAL_TERMS - Indicates any non-standard settlement / execution terms associated with a trade
* TRADE_PERIOD - Market period during which a trade was executed.
* TRADE_TYPE - Type of trade
* TRADE_VENUE - Identifies the venue where a trade was executed.   Typically a MIC, with the special values “XOFF” for off-exchange and “SINT” for Systematic Internaliser trades.

#### AGGRESSOR_SIDE - Enumeration

| Enumeration ID   | Enumeration Description                          |
|------------------|--------------------------------------------------|
| ‘””’             | Undefined (e.g. auction trades, off-book trades) |
| B                | Buy                                              |
| S                | Sell                                             |

#### BOOK_TYPE - Enumeration

| Enumeration ID   | Enumeration Description   |
|------------------|---------------------------|
| 0                | Lit order book            |
| 1                | Off-book                  |
| 2                | Dark book                 |
| 3                | Odd lot book              |
| 4                | Special terms book        |
| 6                | Auction book              |
| ‘””’             | Not applicable            |

#### BUYER - Enumeration

|   Enumeration ID | Enumeration Description                                       |
|------------------|---------------------------------------------------------------|
|                1 | Anonymous                                                     |
|                2 | RBC Capital Markets                                           |
|                3 | Altacorp Capital Inc.                                         |
|                4 | Cantor Fitzgerald Canada Corporation                          |
|                5 | Citadel Securities Canada ULC                                 |
|                6 | INFOR Financial Inc.                                          |
|                7 | TD Securities Inc.                                            |
|                8 | Eight Capital                                                 |
|                9 | BMO Nesbitt Burns Inc.                                        |
|               11 | Macquarie Capital Markets Canada Ltd.                         |
|               12 | Electronic Transaction Clearing Canada Inc.                   |
|               13 | Instinet Canada Ltd.                                          |
|               14 | ITG Canada Corp.                                              |
|               15 | UBS Securities Canada Inc./UBS Valeurs Mobilieres Canada Inc. |
|               16 | Paradigm Capital Inc.                                         |
|               17 | Integral Wealth Securities Limited                            |
|               18 | Echelon Wealth Partners Inc.                                  |
|               19 | Desjardins Securities Inc.                                    |
|               21 | Pavilion Global Markets Ltd.                                  |
|               22 | Fidelity Clearing Canada ULC                                  |
|               23 | State Street Global Markets Canada Inc.                       |
|               24 | Clarus Securities Inc.                                        |
|               25 | Odlum Brown Ltd.                                              |
|               27 | Dundee Securities Ltd.                                        |
|               28 | BBS Securities Inc.                                           |
|               33 | Canaccord Genuity Corp.                                       |
|               34 | Maison Placements Canada Inc.                                 |
|               35 | Friedberg Mercantile Group                                    |
|               36 | W.D. Latimer Co. Ltd.                                         |
|               38 | Liquidnet Canada Inc.                                         |
|               39 | Merrill Lynch Canada Inc.                                     |
|               42 | Global Maxfin Capital Inc.                                    |
|               43 | Caldwell Securities Ltd.                                      |
|               47 | Timber Hill Canada Company                                    |
|               48 | Laurentian Bank Securities Inc.                               |
|               53 | Morgan Stanley Canada Ltd.                                    |
|               55 | Velocity Trade Capital Ltd.                                   |
|               56 | Edward Jones                                                  |
|               57 | Interactive Brokers Canada Inc.                               |
|               58 | Qtrade Securities Inc.                                        |
|               59 | PI Financial Corp.                                            |
|               62 | Haywood Securities Inc.                                       |
|               65 | Goldman Sachs Canada Inc.                                     |
|               68 | Leede Jones Gable Inc.                                        |
|               70 | Manulife Securities Incorporated                              |
|               72 | Credit Suisse Securities (Canada), Inc.                       |
|               73 | Cormark Securities Inc./Valeurs Mobilieres Cormark Inc.       |
|               74 | GMP Securities Limited                                        |
|               76 | Industrial Alliance Securities Inc.                           |
|               77 | Peters & Co. Ltd.                                             |
|               79 | CIBC World Markets Inc.                                       |
|               80 | National Bank Financial Inc.                                  |
|               81 | HSBC Securities (Canada) Inc.                                 |
|               82 | Stifel Nicolaus Canada Inc.                                   |
|               83 | Mackie Research Capital Corp.                                 |
|               84 | Independent Trading Group                                     |
|               85 | Scotia Capital Inc.                                           |
|               86 | Pictet Canada L.P.                                            |
|               87 | Beacon Securities Ltd.                                        |
|               88 | Credential Securities Inc.                                    |
|               89 | Raymond James Ltd.                                            |
|               90 | Barclays Capital Canada Inc.                                  |
|               91 | JonesTrading Canada Inc.                                      |
|               92 | Pollitt & Co. Inc.                                            |
|               94 | Hampton Securities Ltd.                                       |
|               97 | M Partners Inc.                                               |
|               99 | JitneyTrade Inc.                                              |
|              100 | TSX Buy-Ins                                                   |
|              101 | Société Générale Capital Canada Inc.                          |
|              102 | Lakeshore Securities Inc.                                     |
|              123 | Citigroup Global Markets Canada                               |
|              124 | Questrade Inc.                                                |
|              132 | Acker Finley Inc.                                             |
|              143 | Pershing Securities Canada Ltd.                               |
|              150 | Trapeze Capital Corp.                                         |
|              200 | Acumen Capital Finance Partners Ltd.                          |
|              201 | Altus Securities Inc.                                         |
|              203 | Assante Capital Management Ltd.                               |
|              205 | Lightyear Capital Inc.                                        |
|              207 | Gravitas Securities Inc.                                      |
|              208 | Kingwest and Company                                          |
|              212 | Virtu Financial Canada, ULC                                   |
|              217 | Kingsdale Capital Markets Inc.                                |
|              218 | Emerging Equities Inc.                                        |
|              222 | JP Morgan Securities Canada Inc.                              |
|              234 | Clearpool Execution Services (Canada) Ltd.                    |
|              261 | NBCN CLEARING INC.                                            |
|              300 | CSE Buy-Ins                                                   |
|              301 | NEO Exchange                                                  |

#### BYPASS - Enumeration

| Enumeration ID   | Enumeration Description   |
|------------------|---------------------------|
| ‘””’             | Not a bypass trade        |
| Y                | Bypass trade              |

#### ODD_LOT - Enumeration

| Enumeration ID   | Enumeration Description   |
|------------------|---------------------------|
| ‘””’             | Board lot                 |
| Y                | Odd lot                   |

#### OMD_STATUS - Enumeration

| Enumeration ID   | Enumeration Description       |
|------------------|-------------------------------|
| A                | Auction                       |
| B                | Break / Pause                 |
| C                | Closing auction               |
| D                | Delisted / Pending deletion   |
| H                | Halted                        |
| I                | Scheduled intraday auction    |
| M                | Mandatory quoting period      |
| N                | New instrument / Pre-listing  |
| O                | Opening auction               |
| P                | Pre-market                    |
| Q                | Indicative quoting period     |
| R                | Off-book trade reporting      |
| S                | Suspended                     |
| T                | Continuous trading            |
| U                | Unscheduled auction           |
| c                | Closed                        |
| i                | IPO / Public offering auction |
| n                | No market phase / Unspecified |
| o                | Order management              |
| p                | Post-market                   |
| t                | Trading at last price         |

#### QUOTE_VENUE - Enumeration

| Enumeration ID   | Enumeration Description             |
|------------------|-------------------------------------|
| CHIC             | Chi-X Canada                        |
| CSE2             | Canadian Securities Exchange        |
| LICA             | Liquidnet Canada                    |
| LYNX             | Lynx                                |
| MATN             | CBOE Canada - MatchNow              |
| NEOD             | CBOE Canada - Neo Dark              |
| NEOE             | CBOE Canada - Neo  L                |
| NEON             | CBOE Canada - Neo  LN               |
| OMGA             | Omega                               |
| PURE             | Canadian Securities Exchange - Pure |
| XATS             | Alpha Exchange                      |
| XATX             | Alpha-X                             |
| XCX2             | CX2                                 |
| XCXD             | Nasdaq CXD                          |
| XICX             | Instinet Canada Cross               |
| XTSE             | Toronto Stock Exchange              |

#### SELLER - Enumeration

|   Enumeration ID | Enumeration Description                                       |
|------------------|---------------------------------------------------------------|
|                1 | Anonymous                                                     |
|                2 | RBC Capital Markets                                           |
|                3 | Altacorp Capital Inc.                                         |
|                4 | Cantor Fitzgerald Canada Corporation                          |
|                5 | Citadel Securities Canada ULC                                 |
|                6 | INFOR Financial Inc.                                          |
|                7 | TD Securities Inc.                                            |
|                8 | Eight Capital                                                 |
|                9 | BMO Nesbitt Burns Inc.                                        |
|               11 | Macquarie Capital Markets Canada Ltd.                         |
|               12 | Electronic Transaction Clearing Canada Inc.                   |
|               13 | Instinet Canada Ltd.                                          |
|               14 | ITG Canada Corp.                                              |
|               15 | UBS Securities Canada Inc./UBS Valeurs Mobilieres Canada Inc. |
|               16 | Paradigm Capital Inc.                                         |
|               17 | Integral Wealth Securities Limited                            |
|               18 | Echelon Wealth Partners Inc.                                  |
|               19 | Desjardins Securities Inc.                                    |
|               21 | Pavilion Global Markets Ltd.                                  |
|               22 | Fidelity Clearing Canada ULC                                  |
|               23 | State Street Global Markets Canada Inc.                       |
|               24 | Clarus Securities Inc.                                        |
|               25 | Odlum Brown Ltd.                                              |
|               27 | Dundee Securities Ltd.                                        |
|               28 | BBS Securities Inc.                                           |
|               33 | Canaccord Genuity Corp.                                       |
|               34 | Maison Placements Canada Inc.                                 |
|               35 | Friedberg Mercantile Group                                    |
|               36 | W.D. Latimer Co. Ltd.                                         |
|               38 | Liquidnet Canada Inc.                                         |
|               39 | Merrill Lynch Canada Inc.                                     |
|               42 | Global Maxfin Capital Inc.                                    |
|               43 | Caldwell Securities Ltd.                                      |
|               47 | Timber Hill Canada Company                                    |
|               48 | Laurentian Bank Securities Inc.                               |
|               53 | Morgan Stanley Canada Ltd.                                    |
|               55 | Velocity Trade Capital Ltd.                                   |
|               56 | Edward Jones                                                  |
|               57 | Interactive Brokers Canada Inc.                               |
|               58 | Qtrade Securities Inc.                                        |
|               59 | PI Financial Corp.                                            |
|               62 | Haywood Securities Inc.                                       |
|               65 | Goldman Sachs Canada Inc.                                     |
|               68 | Leede Jones Gable Inc.                                        |
|               70 | Manulife Securities Incorporated                              |
|               72 | Credit Suisse Securities (Canada), Inc.                       |
|               73 | Cormark Securities Inc./Valeurs Mobilieres Cormark Inc.       |
|               74 | GMP Securities Limited                                        |
|               76 | Industrial Alliance Securities Inc.                           |
|               77 | Peters & Co. Ltd.                                             |
|               79 | CIBC World Markets Inc.                                       |
|               80 | National Bank Financial Inc.                                  |
|               81 | HSBC Securities (Canada) Inc.                                 |
|               82 | Stifel Nicolaus Canada Inc.                                   |
|               83 | Mackie Research Capital Corp.                                 |
|               84 | Independent Trading Group                                     |
|               85 | Scotia Capital Inc.                                           |
|               86 | Pictet Canada L.P.                                            |
|               87 | Beacon Securities Ltd.                                        |
|               88 | Credential Securities Inc.                                    |
|               89 | Raymond James Ltd.                                            |
|               90 | Barclays Capital Canada Inc.                                  |
|               91 | JonesTrading Canada Inc.                                      |
|               92 | Pollitt & Co. Inc.                                            |
|               94 | Hampton Securities Ltd.                                       |
|               97 | M Partners Inc.                                               |
|               99 | JitneyTrade Inc.                                              |
|              100 | TSX Buy-Ins                                                   |
|              101 | Société Générale Capital Canada Inc.                          |
|              102 | Lakeshore Securities Inc.                                     |
|              123 | Citigroup Global Markets Canada                               |
|              124 | Questrade Inc.                                                |
|              132 | Acker Finley Inc.                                             |
|              143 | Pershing Securities Canada Ltd.                               |
|              150 | Trapeze Capital Corp.                                         |
|              200 | Acumen Capital Finance Partners Ltd.                          |
|              201 | Altus Securities Inc.                                         |
|              203 | Assante Capital Management Ltd.                               |
|              205 | Lightyear Capital Inc.                                        |
|              207 | Gravitas Securities Inc.                                      |
|              208 | Kingwest and Company                                          |
|              212 | Virtu Financial Canada, ULC                                   |
|              217 | Kingsdale Capital Markets Inc.                                |
|              218 | Emerging Equities Inc.                                        |
|              222 | JP Morgan Securities Canada Inc.                              |
|              234 | Clearpool Execution Services (Canada) Ltd.                    |
|              261 | NBCN CLEARING INC.                                            |
|              300 | CSE Buy-Ins                                                   |
|              301 | NEO Exchange                                                  |

#### SPECIAL_TERMS - Enumeration

| Enumeration ID   | Enumeration Description                |
|------------------|----------------------------------------|
| ‘””’             | No special terms (standard settlement) |
| C                | Cash                                   |
| CT               | Cash today                             |
| DC               | Derivative-related contingent trade    |
| DD               | Delayed delivery                       |
| ND               | Next day                               |
| NN               | Non-net                                |
| NR               | Non-resident                           |
| Y                | Special settlement terms               |

#### TRADE_PERIOD - Enumeration

| Enumeration ID   | Enumeration Description                 |
|------------------|-----------------------------------------|
| -                | Regular trading                         |
| A                | Auction                                 |
| C                | Closing auction                         |
| E                | Extended hours (early session)          |
| I                | Intraday auction                        |
| L                | Extended hours (late session)           |
| O                | Opening auction                         |
| P                | Public offering / buyback auction       |
| T                | Trading at closing price                |
| U                | Unscheduled auction                     |
| c                | Post-close auction                      |
| e                | Extended hours                          |
| o                | Opening auction (extended hours)        |
| p                | Auction initiated by market participant |
| u                | Unscheduled auction (extended hours)    |
| ‘””’             | Not applicable                          |

#### TRADE_TYPE - Enumeration

| Enumeration ID   | Enumeration Description   |
|------------------|---------------------------|
| ‘””’             | As for underlying venues  |

#### TRADE_VENUE - Enumeration

| Enumeration ID   | Enumeration Description             |
|------------------|-------------------------------------|
| CHIC             | Chi-X Canada                        |
| CSE2             | Canadian Securities Exchange        |
| LICA             | Liquidnet Canada                    |
| LYNX             | Lynx                                |
| MATN             | CBOE Canada - MatchNow              |
| NEOD             | CBOE Canada - Neo Dark              |
| NEOE             | CBOE Canada - Neo  L                |
| NEON             | CBOE Canada - Neo  LN               |
| OMGA             | Omega                               |
| PURE             | Canadian Securities Exchange - Pure |
| XATS             | Alpha Exchange                      |
| XATX             | Alpha-X                             |
| XCX2             | CX2                                 |
| XCXD             | Nasdaq CXD                          |
| XICX             | Instinet Canada Cross               |
| XTSE             | Toronto Stock Exchange              |

