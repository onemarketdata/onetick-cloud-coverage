# Madrid Stock Exchange (SIBE) Enumerations

Trades, quotes, bars and book depth from the Madrid Stock Exchange’s SIBE electronic platform, operated by BME (Bolsas y Mercados Españoles), with history from January 2012. Coverage includes the main Spanish market, BME Growth (formerly MAB) for smaller companies, and Latibex, the euro-denominated market for Latin American stocks. Covered stocks include IBEX 35 constituents.  A consolidated tape for all European equity markets is provided in the EU_COMP dataset.

The following fields have Enumerations:

* AUCTION_TYPE - Type of auction from which an indicative auction price / auction imbalance originates.
* BUYER - ID of the market participant on the buy side of a trade
* BOOK_TYPE - Type of order book or trading mechanism through which a trade was executed.
* MKT_PHASE - Indicates the instrument’s current market phase, as specified by the trading venue
* MMT_ALGO_IND - Identifies whether a trade involved an algorithmic order.
* MMT_BENCHMARK_IND - Identifies whether a trade was priced according to a defined benchmark (e.g. VWAP) or reference price (e.g. midpoint of the primary market BBO), or whether it was part of a trade in multiple instruments (contingent trade or portfolio trade).
* MMT_CROSS_IND - Identifies agency cross trades, where a broker crossed two client orders outside the order book.
* MMT_DEFERRAL_TYPE - Type of publication deferral or subsequent enrichment applied to a trade report.
* MMT_DIVIDEND_IND - Identifies whether a trade includes special dividend arrangements, e.g. a trade sold cum-dividend during an ex-dividend period.
* MMT_DUP_IND - Identifies trades reported to more than one Approved Publication Arrangement.
* MMT_MKT_MECH - Market mechanism through which a trade was executed.
* MMT_MOD_IND - Identifies trade cancellations, or amendments of a previous trade.
* MMT_NEGOTIATED_IND - Indicates privately negotiated trades, or Systematic Internaliser trades exempt from pre-trade transparency.
* MMT_OFF_BOOK_AUTO_IND - Identifies whether an off-book trade report was executed via a manual or automated process.
* MMT_PRICE_FORMING_IND - Identifies whether a trade is price-forming, or contributes to the price discovery process.
* MMT_PUB_MODE - Identifies whether a trade was subject to delayed publication, and the reason for the deferral.
* MMT_TRANS_CAT - Identifies various special categories of trade.
* MMT_TRD_MODE - Trading period during which an on-book trade was executed, or origin of an off-book trade report (on-exchange / off-exchange / SI).
* OMD_STATUS - Indicates an instrument’s current trading status. Values are normalized across all DBs.
* SELLER - ID of the market participant on the sell side of a trade
* TRADE_PERIOD - Market period during which a trade was executed.
* TRADE_TYPE [until 20221111] -

#### AUCTION_TYPE - Enumeration

| Enumeration ID   | Enumeration Description                 |
|------------------|-----------------------------------------|
| A                | Unspecified auction                     |
| C                | Closing auction                         |
| I                | Intraday auction                        |
| O                | Opening auction                         |
| P                | IPO / Public offering auction           |
| S                | Settlement (EDSP) auction               |
| U                | Unscheduled auction                     |
| c                | Post-close auction                      |
| o                | Opening auction (extended hours)        |
| p                | Auction initiated by market participant |
| u                | Unscheduled auction (extended hours)    |

#### BUYER - Enumeration

|   Enumeration ID | Enumeration Description                  |
|------------------|------------------------------------------|
|              821 | AHORRO Y CORPORACION FINANCIERA S.A. SVB |
|              822 | J.P. MORGAN SECURITIES PLC SUC ESPAÑA    |
|              824 | MORGAN STANLEY, S.V., S.A.U.             |
|              825 | AURIGA GLOBAL INVESTORS S.V., S.A.       |
|              826 | MORGAN STANLEY EUROPE, SE                |
|              829 | UBS LIMITED                              |
|              830 | DEUTSCHE BANK A.G, SUCURSAL EN LONDRES   |
|              832 | GVC GAESCO BEKA, S.V., S.A.              |
|              834 | CITIGROUP GLOBAL MARKETS LIMITED         |
|              835 | BARCLAYS CAPITAL SECURITIES LIMITED      |
|              836 | BESTINVER, SOCIEDAD DE VALORES, S.A.     |
|              837 | KEPLER CHEUVREUX, S.A, S.V               |
|              839 | CECABANK, S.A.                           |
|              355 | AURIGA GLOBAL INVESTORS S.V., S.A.       |
|              366 | BANCO INVERSIS, S.A.                     |
|              369 | SOCIETE GENERALE SUCURSAL EN ESPAÑA      |
|              370 | SANTANDER INVESTMENT BOLSA,SDAD.VALORES  |
|              373 | BANCO BILBAO VIZCAYA ARGENTARIA, S.A.    |
|              378 | AHORRO Y CORPORACION FINANCIERA S.A. SVB |
|              382 | BANKINTER, SECURITIES SOCIEDAD DE VALORE |
|              387 | BANCO MEDIOLANUM, S.A.                   |
|              389 | CAIXABANK S.A.                           |
|              392 | RENTA 4 BANCO, S.A.                      |
|              394 | GVC GAESCO BEKA, S.V., S.A.              |
|              397 | BANCO DE SABADELL, S.A.                  |
|              399 | GVC GAESCO BEKA, S.V., S.A.              |
|              403 | BNP PARIBAS S.A. SUCURSAL EN ESPAÑA      |
|              404 | BANCO DE SABADELL, S.A.                  |
|              407 | CM CAPITAL MARKETS BOLSA S.V., S.A.      |
|              410 | BANCO MEDIOLANUM, S.A.                   |
|              416 | LINK SECURITIES, SOCIEDAD DE VALORES,S.A |
|              419 | GVC GAESCO BEKA, S.V., S.A.              |
|              426 | CAIXABANK S.A.                           |
|              427 | GVC GAESCO BEKA, S.V., S.A.              |
|              431 | SOCIETE GENERALE SUCURSAL EN ESPAÑA      |
|              435 | AURIGA GLOBAL INVESTORS S.V., S.A.       |
|              438 | BANCO INVERSIS, S.A.                     |
|              441 | GESTION DE PATRIMONIOS MOBIL.AVB         |
|              443 | DEUTSCHE BANK A.G, SUCURSAL EN LONDRES   |
|              444 | SOLVENTIS A.V., S.A.                     |
|              465 | BANCO ALCALA, S.A.                       |
|              467 | BANKINTER, SECURITIES SOCIEDAD DE VALORE |
|              472 | SANTANDER INVESTMENT BOLSA,SDAD.VALORES  |
|              474 | AHORRO Y CORPORACION FINANCIERA S.A. SVB |
|              475 | RENTA 4 BANCO, S.A.                      |
|              484 | BANCO BILBAO VIZCAYA ARGENTARIA, S.A.    |
|              561 | FINECO, S.V., S.A.                       |
|              573 | NORBOLSA, SOCIEDAD DE VALORES, S.A.      |
|              575 | BANCO BILBAO VIZCAYA ARGENTARIA, S.A.    |
|              577 | SANTANDER INVESTMENT BOLSA,SDAD.VALORES  |
|              581 | CONSULNOR SER. FINANCIEROS, S.V., S.A.U. |
|              582 | RENTA 4 BANCO, S.A.                      |
|              583 | CAJA LABORAL POPULAR COOP. DE CREDITO    |
|              584 | CAIXABANK S.A.                           |
|              588 | BANCO DE SABADELL, S.A.                  |
|              802 | BANCO INVERSIS, S.A.                     |
|              816 | RENTA 4 BANCO, S.A.                      |
|              819 | CREDIT SUISSE SECURITIES S.V.,S.A.       |
|              820 | BANCO BILBAO VIZCAYA ARGENTARIA, S.A.    |
|              831 | MEDIACION BURSATIL, SOCIEDAD DE VALORES  |
|              833 | MERCADOS Y GESTION DE VALORES,S.A.A.V.B. |
|              838 | SANTANDER INVESTMENT BOLSA,SDAD.VALORES  |
|              843 | BANKINTER, SECURITIES SOCIEDAD DE VALORE |
|              845 | LINK SECURITIES, SOCIEDAD DE VALORES,S.A |
|              846 | POPULAR BOLSA, SOCIEDAD DE VALORES, S.A. |
|              847 | GESTION DE PATRIMONIOS MOBIL.AVB         |
|              851 | CAIXABANK S.A.                           |
|              854 | INTERMONEY VALORES,SOCIEDAD DE VALORES   |
|              856 | FINANDUERO,S.V.B.,S.A.                   |
|              860 | GEFONSA, S.A., A.V.                      |
|              869 | GVC GAESCO BEKA, S.V., S.A.              |
|              871 | BNP PARIBAS S.A. SUCURSAL EN ESPAÑA      |
|              872 | BANCO DE SABADELL, S.A.                  |
|              880 | MERRILL LYNCH CAPITAL MARKETS ESPAÑA,S.A |
|              883 | BANCO MEDIOLANUM, S.A.                   |
|              889 | IBERCAJA BANCO, S.A.U.                   |
|              890 | SOCIETE GENERALE SUCURSAL EN ESPAÑA      |
|              891 | CM CAPITAL MARKETS BOLSA S.V., S.A.      |
|              894 | SELF TRADE BANK, S.A.                    |
|              896 | BANCO INVERSIS, S.A.                     |
|             9897 | JB CAPITAL MARKETS, S.V., S.A.           |

#### BOOK_TYPE - Enumeration

| Enumeration ID   | Enumeration Description   |
|------------------|---------------------------|
| 0                | Lit order book            |
| 1                | Off-book                  |
| 2                | Dark book                 |
| 9                | Off-exchange              |
| R                | Request for Quote         |

#### MKT_PHASE - Enumeration

| Enumeration ID   | Enumeration Description                          |
|------------------|--------------------------------------------------|
| -                | Inactive [until 20221111]                        |
| 1                | Pre-trading                                      |
| 100              | Trading at last price                            |
| 101              | End of closing auction                           |
| 102              | Closing price calculation                        |
| 2                | Opening auction                                  |
| 3                | Continuous trading                               |
| 4                | Closing auction                                  |
| 5                | Post-trading                                     |
| 6                | Intraday auction                                 |
| 9                | Unscheduled auction                              |
| A                | Accepting orders                                 |
| a                | Auction                                          |
| B                | Break                                            |
| C                | Closed                                           |
| c                | Extended closing auction                         |
| E                | Post-trading                                     |
| H                | Halted                                           |
| H100             | Regulatory halt [until 20221111]                 |
| H101             | Halted by Market Surveillance [until 20221111]   |
| H102             | Knocked out [until 20221111]                     |
| H103             | Knock-in pending [until 20221111]                |
| I                | Intraday auction                                 |
| k                | Knocked out                                      |
| L                | Closing auction                                  |
| m                | Manual auction                                   |
| M                | Pre-trading                                      |
| n                | Not tradable                                     |
| N                | Unscheduled auction [until 20221111]             |
| N100             | Manual auction [until 20221111]                  |
| N101             | Opening auction extension [until 20221111]       |
| N102             | Closing auction extension [until 20221111]       |
| N103             | Volatility auction [until 20221111]              |
| o                | Extended opening auction                         |
| r                | Regulatory halt                                  |
| s                | Halted by Market Surveillance                    |
| T                | Continuous trading                               |
| U                | Underlying halted                                |
| V                | Suspended                                        |
| v                | Volatility auction                               |
| X                | Extraordinary market conditions [until 20221111] |
| Z                | Trading at last price                            |

#### MMT_ALGO_IND - Enumeration

| Enumeration ID   | Enumeration Description   |
|------------------|---------------------------|
| -                | Not an algorithmic trade  |
| H                | Algorithmic trade         |

#### MMT_BENCHMARK_IND - Enumeration

| Enumeration ID   | Enumeration Description   |
|------------------|---------------------------|
| -                | Not a benchmark trade     |
| B                | Benchmark trade           |
| S                | Reference price trade     |

#### MMT_CROSS_IND - Enumeration

| Enumeration ID   | Enumeration Description   |
|------------------|---------------------------|
| -                | Not a cross trade         |
| X                | Agency cross trade        |

#### MMT_DEFERRAL_TYPE - Enumeration

| Enumeration ID   | Enumeration Description                                                          |
|------------------|----------------------------------------------------------------------------------|
| -                | No deferral / unspecified                                                        |
| 1                | Limited details                                                                  |
| 2                | Daily aggregated trade                                                           |
| 3                | Volume omission trade                                                            |
| 4                | 4 weeks aggregated trade                                                         |
| 5                | Indefinite aggregated trade                                                      |
| 6                | Volume omission trade eligible for enrichment in aggregated form                 |
| 7                | Full details of earlier Limited Details trade                                    |
| 8                | Full details of earlier Daily Aggregated trade                                   |
| 9                | Full details of earlier Volume Omission trade                                    |
| V                | Full details of 4 Weeks Aggregated trade                                         |
| W                | Full details of Volume Omission trade eligible for enrichment in aggregated form |

#### MMT_DIVIDEND_IND - Enumeration

| Enumeration ID   | Enumeration Description   |
|------------------|---------------------------|
| -                | Not applicable            |
| E                | Ex-/cum-dividend          |

#### MMT_DUP_IND - Enumeration

| Enumeration ID   | Enumeration Description                         |
|------------------|-------------------------------------------------|
| -                | Unique trade report                             |
| 1                | Duplicative trade reported to more than one APA |

#### MMT_MKT_MECH - Enumeration

|   Enumeration ID | Enumeration Description   |
|------------------|---------------------------|
|                1 | Central Limit Order Book  |
|                3 | Dark Book                 |
|                4 | Off Book                  |
|                5 | Periodic auction          |
|                6 | Request for Quotes        |

#### MMT_MOD_IND - Enumeration

| Enumeration ID   | Enumeration Description   |
|------------------|---------------------------|
| -                | New trade                 |
| A                | Amended trade             |
| C                | Trade cancellation        |

#### MMT_NEGOTIATED_IND - Enumeration

| Enumeration ID   | Enumeration Description                                                                                             |
|------------------|---------------------------------------------------------------------------------------------------------------------|
| -                | Not applicable                                                                                                      |
| 1                | Negotiated trade in liquid instruments                                                                              |
| 2                | Negotiated trade in illiquid instruments                                                                            |
| 3                | Negotiated trade subject to conditions other than the market price                                                  |
| 4                | Pre-trade transparency waiver for illiquid instrument on an SI                                                      |
| 5                | Pre-trade transparency waiver for trade larger than Standard Market Size on an SI                                   |
| 6                | Pre-trade transparency waivers for trade larger than Standard Market Size on an SI and illiquid instrument on an SI |
| N                | Negotiated trade                                                                                                    |

#### MMT_OFF_BOOK_AUTO_IND - Enumeration

| Enumeration ID   | Enumeration Description   |
|------------------|---------------------------|
| -                | Not applicable            |
| M                | Off-book manual           |
| Q                | Off-book automated        |

#### MMT_PRICE_FORMING_IND - Enumeration

| Enumeration ID   | Enumeration Description                               |
|------------------|-------------------------------------------------------|
| J                | Trade not contributing to the price discovery process |
| N                | Price not available but pending                       |
| P                | Plain vanilla (price-forming) trade                   |
| T                | Non-price forming (technical) trade                   |

#### MMT_PUB_MODE - Enumeration

| Enumeration ID   | Enumeration Description                                                    |
|------------------|----------------------------------------------------------------------------|
| -                | Immediate publication                                                      |
| 1                | Delayed publication / late reported                                        |
| 2                | Deferred publication (Large in Scale)                                      |
| 3                | Deferred publication (illiquid instrument)                                 |
| 4                | Deferred publication (size specific to instrument)                         |
| 5                | Deferred publication (illiquid instrument and size specific to instrument) |
| 6                | Deferred publication (illiquid instrument and Large in Scale)              |

#### MMT_TRANS_CAT - Enumeration

| Enumeration ID   | Enumeration Description           |
|------------------|-----------------------------------|
| -                | Not applicable                    |
| D                | Dark trade                        |
| R                | Trade receiving price improvement |
| Y                | Exchange for physical             |
| Z                | Package trade                     |

#### MMT_TRD_MODE - Enumeration

| Enumeration ID   | Enumeration Description                   |
|------------------|-------------------------------------------|
| 2                | Continuous trading                        |
| 3                | Trading at closing price                  |
| 5                | Trade reporting (on-exchange)             |
| 6                | Trade reporting (off-exchange)            |
| 7                | Trade reporting (Systematic Internaliser) |
| I                | Intraday auction                          |
| K                | Closing auction                           |
| O                | Opening auction                           |
| U                | Unscheduled auction                       |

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

#### SELLER - Enumeration

|   Enumeration ID | Enumeration Description                  |
|------------------|------------------------------------------|
|             8821 | BANCO PORTUGUES DE INVESTIMENTO, S.A.    |
|             8822 | J.P. MORGAN SECURITIES PLC SUC ESPAÑA    |
|             8824 | MORGAN STANLEY, S.V., S.A.U.             |
|             8825 | AURIGA GLOBAL INVESTORS S.V., S.A.       |
|             8826 | MORGAN STANLEY EUROPE, SE                |
|             8829 | UBS LIMITED                              |
|             8830 | DEUTSCHE BANK A.G, SUCURSAL EN LONDRES   |
|             8832 | TOWER RESEARCH CAPITAL EUROPE LIMITED    |
|             8834 | CITIGROUP GLOBAL MARKETS LIMITED         |
|             8835 | BARCLAYS CAPITAL SECURITIES LIMITED      |
|             8836 | SOLVENTIS A.V., S.A.                     |
|             8837 | KEPLER CHEUVREUX, S.A, S.V               |
|             8839 | CECABANK, S.A.                           |
|             9355 | AURIGA GLOBAL INVESTORS S.V., S.A.       |
|             9366 | BANCO INVERSIS, S.A.                     |
|             9369 | SOCIETE GENERALE SUCURSAL EN ESPAÑA      |
|             9370 | SANTANDER INVESTMENT BOLSA,SDAD.VALORES  |
|             9373 | BANCO BILBAO VIZCAYA ARGENTARIA, S.A.    |
|             9378 | AHORRO Y CORPORACION FINANCIERA S.A. SVB |
|             9382 | BANKINTER, SECURITIES SOCIEDAD DE VALORE |
|             9387 | BANCO MEDIOLANUM, S.A.                   |
|             9389 | CAIXABANK S.A.                           |
|             9392 | RENTA 4 BANCO, S.A.                      |
|             9394 | GVC GAESCO BEKA, S.V., S.A.              |
|             9397 | BANCO DE SABADELL, S.A.                  |
|             9399 | GVC GAESCO BEKA, S.V., S.A.              |
|             9403 | BNP PARIBAS S.A. SUCURSAL EN ESPAÑA      |
|             9404 | BANCO DE SABADELL, S.A.                  |
|             9407 | CM CAPITAL MARKETS BOLSA S.V., S.A.      |
|             9410 | BANCO MEDIOLANUM, S.A.                   |
|             9416 | LINK SECURITIES, SOCIEDAD DE VALORES,S.A |
|             9419 | GVC GAESCO BEKA, S.V., S.A.              |
|             9426 | CAIXABANK S.A.                           |
|             9427 | GVC GAESCO BEKA, S.V., S.A.              |
|             9431 | SOCIETE GENERALE SUCURSAL EN ESPAÑA      |
|             9435 | AURIGA GLOBAL INVESTORS S.V., S.A.       |
|             9438 | BANCO INVERSIS, S.A.                     |
|             9441 | GESTION DE PATRIMONIOS MOBIL.AVB         |
|             9443 | DEUTSCHE BANK A.G, SUCURSAL EN LONDRES   |
|             9444 | SOLVENTIS A.V., S.A.                     |
|             9465 | BANCO ALCALA, S.A.                       |
|             9467 | BANKINTER, SECURITIES SOCIEDAD DE VALORE |
|             9472 | SANTANDER INVESTMENT BOLSA,SDAD.VALORES  |
|             9474 | AHORRO Y CORPORACION FINANCIERA S.A. SVB |
|             9475 | RENTA 4 BANCO, S.A.                      |
|             9484 | BANCO BILBAO VIZCAYA ARGENTARIA, S.A.    |
|             9561 | FINECO, S.V., S.A.                       |
|             9573 | NORBOLSA, SOCIEDAD DE VALORES, S.A.      |
|             9575 | BANCO BILBAO VIZCAYA ARGENTARIA, S.A.    |
|             9577 | SANTANDER INVESTMENT BOLSA,SDAD.VALORES  |
|             9581 | CONSULNOR SER. FINANCIEROS, S.V., S.A.U. |
|             9582 | RENTA 4 BANCO, S.A.                      |
|             9583 | CAJA LABORAL POPULAR COOP. DE CREDITO    |
|             9584 | CAIXABANK S.A.                           |
|             9588 | BANCO DE SABADELL, S.A.                  |
|             9802 | BANCO INVERSIS, S.A.                     |
|             9816 | RENTA 4 BANCO, S.A.                      |
|             9819 | CREDIT SUISSE SECURITIES S.V.,S.A.       |
|             9820 | BANCO BILBAO VIZCAYA ARGENTARIA, S.A.    |
|             9821 | AHORRO Y CORPORACION FINANCIERA S.A. SVB |
|             9831 | MEDIACION BURSATIL, SOCIEDAD DE VALORES  |
|             9832 | GVC GAESCO BEKA, S.V., S.A.              |
|             9833 | MERCADOS Y GESTION DE VALORES,S.A.A.V.B. |
|             9836 | BESTINVER, SOCIEDAD DE VALORES, S.A.     |
|             9838 | SANTANDER INVESTMENT BOLSA,SDAD.VALORES  |
|             9843 | BANKINTER, SECURITIES SOCIEDAD DE VALORE |
|             9845 | LINK SECURITIES, SOCIEDAD DE VALORES,S.A |
|             9846 | POPULAR BOLSA, SOCIEDAD DE VALORES, S.A. |
|             9847 | GESTION DE PATRIMONIOS MOBIL.AVB         |
|             9851 | CAIXABANK S.A.                           |
|             9854 | INTERMONEY VALORES,SOCIEDAD DE VALORES   |
|             9856 | FINANDUERO,S.V.B.,S.A.                   |
|             9860 | GEFONSA, S.A., A.V.                      |
|             9869 | GVC GAESCO BEKA, S.V., S.A.              |
|             9871 | BNP PARIBAS S.A. SUCURSAL EN ESPAÑA      |
|             9872 | BANCO DE SABADELL, S.A.                  |
|             9880 | MERRILL LYNCH CAPITAL MARKETS ESPAÑA,S.A |
|             9883 | BANCO MEDIOLANUM, S.A.                   |
|             9889 | IBERCAJA BANCO, S.A.U.                   |
|             9890 | SOCIETE GENERALE SUCURSAL EN ESPAÑA      |
|             9891 | CM CAPITAL MARKETS BOLSA S.V., S.A.      |
|             9894 | SELF TRADE BANK, S.A.                    |
|             9896 | BANCO INVERSIS, S.A.                     |
|             9897 | JB CAPITAL MARKETS, S.V., S.A.           |

#### TRADE_PERIOD - Enumeration

| Enumeration ID   | Enumeration Description   |
|------------------|---------------------------|
| A                | Auction                   |
| C                | Closing Auction           |
| I                | Intraday Auction          |
| O                | Opening Auction           |
| T                | Trading at last price     |
| U                | Unscheduled Auction       |
| -                | Regular trading           |

#### TRADE_TYPE [until 20221111] - Enumeration

| Enumeration ID   | Enumeration Description                              |
|------------------|------------------------------------------------------|
| 1001             | Communicated application                             |
| 1002             | Authorised application (volume)                      |
| 1003             | Authorised application (corporate interest)          |
| 1004             | Authorised application (execution of contracts)      |
| 1005             | Authorised application (other reasons)               |
| 1006             | Validation (communicated)                            |
| 1007             | Authorised validation (volume)                       |
| 1008             | Authorised validation (corporate interest)           |
| 1009             | Authorised validation (execution of contracts)       |
| 1010             | Authorised validation (other reasons)                |
| 1011             | Transaction between members (communicated)           |
| 1012             | Transaction between members (authorised)             |
| 1013             | Transaction between members (volume)                 |
| 1014             | Transaction between members (corporate interest)     |
| 1015             | Transaction between members (execution of contracts) |
| 1016             | Transaction between members (other reasons)          |
| 1017             | Application to cater for a linked position           |
| 1018             | Transaction to cater for a linked position           |
| 1019             | Option exercise                                      |
| 1020             | Block trade                                          |
| 1021             | Public offer (buy)                                   |
| 1022             | Public offer (sell)                                  |
| 1023             | Public offer (subscription)                          |
| 1024             | Special trade (Delta neutral)                        |
| 1025             | Special trade (VWAP)                                 |
| 1026             | Forced buying                                        |
| 1027             | Forced selling                                       |
| 1028             | NAV special trade T+1                                |
| 1029             | NAV special trade T+2                                |
| 1030             | NAV special trade T+3                                |
| 1031             | Transaction without CCP                              |
| 1032             | Application without CCP                              |
| 1033             | Investment fund T+1                                  |
| 1034             | Investment fund T+2                                  |
| 1035             | Investment fund T+3                                  |
| 1036             | VWAP trade                                           |
| 34               | Block trade                                          |
| D                | Trade cancellation [until 20161230]                  |
| I                | Regular trade [until 20161230]                       |
| T1               | Trade from continuous trading                        |
| T2               | Opening auction trade                                |
| T3               | Closing auction trade                                |
| T4               | Volatility auction trade                             |
| T5               | Trade from manual auction                            |
| T6               | Trade from extended opening auction                  |
| T7               | Trade from extended closing auction                  |
| T8               | Trade from closing price trading                     |

