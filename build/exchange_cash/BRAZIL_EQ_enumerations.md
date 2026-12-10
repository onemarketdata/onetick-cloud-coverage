# B3 (Bovespa) - Equities + Equity Options Enumerations

Trades, quotes and bars for B3’s equities segment (formerly Bovespa), Brazil’s stock exchange, covering stocks, ETFs, BDRs and equity options, with equities from May 2008 and indices from January 2014. Index data includes the Ibovespa, Brazil’s main equity benchmark, and other B3 indices.

The following fields have Enumerations:

* AUCTION_TYPE - Type of auction from which an indicative auction price / auction imbalance originates.
* BOOK_TYPE - Type of order book or trading mechanism through which a trade was executed.
* BUYER - ID of the market participant on the buy side of a trade
* MKT_PHASE - Indicates the instrument’s current market phase, as specified by the trading venue
* OMD_STATUS - Indicates an instrument’s current trading status. Values are normalized across all DBs.
* SELLER - ID of the market participant on the sell side of a trade
* TRADE_PERIOD - Market period during which a trade was executed.
* TRADE_TYPE - Type of trade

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

#### BOOK_TYPE - Enumeration

|   Enumeration ID | Enumeration Description   |
|------------------|---------------------------|
|                0 | Lit order book            |
|                1 | Off-book                  |

#### BUYER - Enumeration

|   Enumeration ID | Enumeration Description                                      |
|------------------|--------------------------------------------------------------|
|                1 | NEON CORRETORA DE TÍTULOS E VALORES MOBILIÁRIOS S.A          |
|                3 | XP INVESTIMENTOS CCTVM S/A                                   |
|                4 | ALFA CCVM S.A.                                               |
|                8 | UBS BRASIL CCTVM S/A                                         |
|               10 | SPINELLI S.A. CVMC                                           |
|               13 | MERRILL LYNCH S/A CTVM                                       |
|               15 | GUIDE INVESTIMENTOS S.A. CV                                  |
|               16 | 1. 1. MORGAN CCVM S.A.                                       |
|               18 | BOCOM BBM CCVM S/A                                           |
|               21 | BV DISTRIBUIDORA DE TITULOS E VALORES MOBILIARIOS S.A        |
|               23 | NECTON INVESTIMENTOS - BTG PACTUAL CTVM S.A                  |
|               27 | SANTANDER CCVM S/A                                           |
|               29 | UNILETRA CCTVM S.A.                                          |
|               33 | LEROSA S.A. CVC                                              |
|               35 | FINAXIS CTVM S/A                                             |
|               37 | UM INVESTIMENTOS S.A. CTVM                                   |
|               39 | AGORA CTVM S/A                                               |
|               40 | MORGAN STANLEY CTVM S/A                                      |
|               45 | CREDIT SUISSE BRASIL S.A. CTVM                               |
|               47 | SOLIDEZ CCTVM LTDA                                           |
|               54 | HAITONG SECURITIES                                           |
|               58 | SOCOPA SC PAULISTA S.A.                                      |
|               59 | 1. SAFRA CVC LTDA.                                           |
|               63 | NOVINVEST CVM LTDA.                                          |
|               72 | BRADESCO S/A CTVM                                            |
|               74 | COINVALORES CCVM LTDA.                                       |
|               77 | CITIGROUP GMB CCTVM S.A.                                     |
|               83 | MASTER S/A CCTVM                                             |
|               85 | BTG PACTUAL CTVM S.A.                                        |
|               86 | WALPIRES S.A. CCTVM                                          |
|               88 | CM CAPITAL MARKETS CCTVM LTDA                                |
|               90 | NU INVEST CORRETORA DE VALORES S.A.                          |
|               92 | RENASCENÇA DTVM LTDA                                         |
|               93 | NOVA FUTURA CTVM LTDA                                        |
|              106 | MERCANTIL DO BRASIL C. S/A CTVM                              |
|              107 | TERRA INVESTIMENTOS DTVM LTDA                                |
|              110 | SLW CVC LTDA.                                                |
|              114 | ITAÚ CV S/A                                                  |
|              115 | H.COMMCOR DTVM LTDA                                          |
|              120 | GENIAL INSTITUCIONAL CCTVM S/A                               |
|              122 | BGC LIQUIDEZ DTVM                                            |
|              127 | TULLETT PREBON                                               |
|              129 | PLANNER CV S.A                                               |
|              131 | FXC CORRETORA DE VALORES S.A                                 |
|              133 | DIBRAN DTVM LTDA                                             |
|              147 | ATIVA INVESTIMENTOS S.A. CTCV                                |
|              172 | BANRISUL S/A CVMC                                            |
|              173 | GENIAL INVESTIMENTOS CORRETORA DE VALORES MOBILIARIOS S.A.   |
|              174 | ELITE CCVM LTDA.                                             |
|              177 | SIM PAUL CORRETORA DE CAMBIO E VALORES MOBILIARIOS S.A       |
|              181 | MUNDINVEST S.A. CCVM                                         |
|              186 | CORRETORA GERAL DE VC LTDA                                   |
|              187 | SITA SCCVM S.A.                                              |
|              190 | WARREN CVMC LTDA                                             |
|              191 | SENSO CCVM S.A.                                              |
|              206 | BCO JP MORGAN                                                |
|              226 | AMARIL FRANKLIN CTV LTDA.                                    |
|              227 | GRADUAL CCTVM S/A                                            |
|              232 | H.H. PICCHIONI S.A. CCVM                                     |
|              234 | CODEPE CV E CAMBIO S/A                                       |
|              238 | GOLDMAN SACHS DO BRASIL CTVM                                 |
|              251 | BANCO BNP PARIBAS BRASIL S/A                                 |
|              262 | MIRAE ASSET WEALTH MANAGEMENT                                |
|              269 | BANCO BBM                                                    |
|              298 | CITIBANK DTVM S.A.                                           |
|              301 | BEXS CORRETORA DE CAMBIO S/A                                 |
|              302 | BANCO NAC DE DESN ECO E SOCIAL - BNDES                       |
|              304 | BANCO SAFRA S/A                                              |
|              308 | CLEAR CORRETORA - GRUPO XP                                   |
|              336 | ID CORRETORA DE TITULOS E VALORES MOBILIARIOS S.A.           |
|              359 | BANCO DAYCOVAL S/A                                           |
|              386 | RICO INVESTIMENTOS - GRUPO XP                                |
|              442 | BANCO OURINVEST                                              |
|              476 | BR PARTNERS BANCO DE INVESTIMENTO S/A                        |
|              497 | BANCO BRADESCO                                               |
|              622 | BANCO SANTANDER                                              |
|              659 | DEUTSCHE BANK                                                |
|              683 | BANCO MODAL                                                  |
|              688 | ABN AMRO CORRETORA DE TITULOS E VALORES MOBILIARIOS LTDA     |
|              713 | BB GESTAO DE RECURSOS DTVM S.A.                              |
|              735 | ICAP DO BRASIL CTVM LTDA                                     |
|              743 | TRINUS CAPITAL DTVM S.A.                                     |
|              746 | LEV DTVM LTDA                                                |
|              795 | BANCO INDUSVAL S/A                                           |
|              810 | BANCO CENTRAL DO BRASIL                                      |
|              820 | BB BANCO DE INVESTIMENTO S/A                                 |
|              833 | BANCO DE INVEST. CREDIT SUISSE (BRASIL) S.A.                 |
|              990 | SSM - SISTEMA DE SIMULACAO DE MARGENS                        |
|             1026 | BANCO BTG PACTUAL                                            |
|             1081 | BANCOSEGURO S.A.                                             |
|             1089 | RB CAPITAL INVESTIMENTOS DTVM LTDA                           |
|             1093 | BANCO SOFISA S/A                                             |
|             1097 | BANCO BRADESCO                                               |
|             1099 | INTER DTVM LTDA                                              |
|             1106 | OURINVEST DTVM S.A.                                          |
|             1110 | BANCO VOTORANTIM                                             |
|             1130 | STONEX DISTRIBUIDORA DE TITULOS E VALORES MOBILIARIOS LTDA   |
|             1267 | BANCO J.P. MORGAN                                            |
|             1269 | BANCO J.P.MORGAN                                             |
|             1401 | BRASIL PLURAL S/A                                            |
|             1445 | VIC DTVM S/A                                                 |
|             1570 | CAIXA ECONOMICA FEDERAL                                      |
|             1618 | IDEAL CTVM S.A.                                              |
|             1817 | BANK OF AMERICA MERRILL LYNCH                                |
|             1850 | BANCO COOPERATIVO SICREDI S/A                                |
|             1855 | VITREO DTVM S.A.                                             |
|             1953 | BANCO COOPERATIVO SICOOB S.A. - BANCO SICOOB                 |
|             1982 | MODAL DTVM LTDA                                              |
|             2014 | ITAÚ DTVM S.A.                                               |
|             2028 | ITAU UNIBANCO                                                |
|             2159 | BANCO ITAU BBA                                               |
|             2197 | BANCO FIBRA S/A                                              |
|             2205 | BCO CREDIT AGRICOLE BRASIL                                   |
|             2217 | BANCO BBM                                                    |
|             2509 | BNY MELLON SERV FINANC DTVM                                  |
|             2570 | SANTANDER CACEIS BRASIL DTVM S.A.                            |
|             2640 | ANDBANK DISTRIBUIDORA DE TÍTULOS E VALORES MOBILIÁRIOS LTDA  |
|             2659 | BANCO DO BRASIL                                              |
|             2786 | BANCO ABN AMRO                                               |
|             2949 | BCV                                                          |
|             3088 | BANCO PAULISTA                                               |
|             3142 | SANTANDER DISTRIBUIDORA DE TITULOS E VALORES MOBILIARIOS S.A |
|             3371 | RIO BRAVO INVESTIMENTOS DTVM LTDA                            |
|             3594 | BANCO BRADESCO                                               |
|             3611 | BNY MELLON BANCO S/A                                         |
|             3701 | ORAMA DTVM S/A                                               |
|             3762 | RJI CTVM LTDA                                                |
|             4002 | BANCO ANDBANK (BRASIL) S.A.                                  |
|             4015 | BS2 DTVM S.A.                                                |
|             4090 | TORO CTVM LTDA                                               |
|             5496 | GOLDMAN SACHS DO BRASIL BANCO MULTIPLO S/A                   |
|             6003 | C6 CORRETORA DE TITULOS E VALORES MOBILIARIOS LTDA           |
|             6064 | BANESTES S/A BANCO DO ESTADO DO ESPIRITO SANTO               |
|             7029 | LIGA INVEST DTVM LTDA                                        |
|             7078 | SCOTIABANK BRASIL S.A. CTVM                                  |
|             9903 | BANCO NAC DE DESN ECO E SOCIAL - BNDES                       |

#### MKT_PHASE - Enumeration

|   Enumeration ID | Enumeration Description               |
|------------------|---------------------------------------|
|               02 | Trading halt (Pause)                  |
|               04 | No-Open (Close)                       |
|               17 | Ready to trade (Open)                 |
|               18 | Not available for trading (Pre-close) |
|               21 | Pre-Open                              |
|              101 | Final Closing Call                    |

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

|   Enumeration ID | Enumeration Description                                      |
|------------------|--------------------------------------------------------------|
|                1 | NEON CORRETORA DE TÍTULOS E VALORES MOBILIÁRIOS S.A          |
|                3 | XP INVESTIMENTOS CCTVM S/A                                   |
|                4 | ALFA CCVM S.A.                                               |
|                8 | UBS BRASIL CCTVM S/A                                         |
|               10 | SPINELLI S.A. CVMC                                           |
|               13 | MERRILL LYNCH S/A CTVM                                       |
|               15 | GUIDE INVESTIMENTOS S.A. CV                                  |
|               16 | 1. 1. MORGAN CCVM S.A.                                       |
|               18 | BOCOM BBM CCVM S/A                                           |
|               21 | BV DISTRIBUIDORA DE TITULOS E VALORES MOBILIARIOS S.A        |
|               23 | NECTON INVESTIMENTOS - BTG PACTUAL CTVM S.A                  |
|               27 | SANTANDER CCVM S/A                                           |
|               29 | UNILETRA CCTVM S.A.                                          |
|               33 | LEROSA S.A. CVC                                              |
|               35 | FINAXIS CTVM S/A                                             |
|               37 | UM INVESTIMENTOS S.A. CTVM                                   |
|               39 | AGORA CTVM S/A                                               |
|               40 | MORGAN STANLEY CTVM S/A                                      |
|               45 | CREDIT SUISSE BRASIL S.A. CTVM                               |
|               47 | SOLIDEZ CCTVM LTDA                                           |
|               54 | HAITONG SECURITIES                                           |
|               58 | SOCOPA SC PAULISTA S.A.                                      |
|               59 | 1. SAFRA CVC LTDA.                                           |
|               63 | NOVINVEST CVM LTDA.                                          |
|               72 | BRADESCO S/A CTVM                                            |
|               74 | COINVALORES CCVM LTDA.                                       |
|               77 | CITIGROUP GMB CCTVM S.A.                                     |
|               83 | MASTER S/A CCTVM                                             |
|               85 | BTG PACTUAL CTVM S.A.                                        |
|               86 | WALPIRES S.A. CCTVM                                          |
|               88 | CM CAPITAL MARKETS CCTVM LTDA                                |
|               90 | NU INVEST CORRETORA DE VALORES S.A.                          |
|               92 | RENASCENÇA DTVM LTDA                                         |
|               93 | NOVA FUTURA CTVM LTDA                                        |
|              106 | MERCANTIL DO BRASIL C. S/A CTVM                              |
|              107 | TERRA INVESTIMENTOS DTVM LTDA                                |
|              110 | SLW CVC LTDA.                                                |
|              114 | ITAÚ CV S/A                                                  |
|              115 | H.COMMCOR DTVM LTDA                                          |
|              120 | GENIAL INSTITUCIONAL CCTVM S/A                               |
|              122 | BGC LIQUIDEZ DTVM                                            |
|              127 | TULLETT PREBON                                               |
|              129 | PLANNER CV S.A                                               |
|              131 | FXC CORRETORA DE VALORES S.A                                 |
|              133 | DIBRAN DTVM LTDA                                             |
|              147 | ATIVA INVESTIMENTOS S.A. CTCV                                |
|              172 | BANRISUL S/A CVMC                                            |
|              173 | GENIAL INVESTIMENTOS CORRETORA DE VALORES MOBILIARIOS S.A.   |
|              174 | ELITE CCVM LTDA.                                             |
|              177 | SIM PAUL CORRETORA DE CAMBIO E VALORES MOBILIARIOS S.A       |
|              181 | MUNDINVEST S.A. CCVM                                         |
|              186 | CORRETORA GERAL DE VC LTDA                                   |
|              187 | SITA SCCVM S.A.                                              |
|              190 | WARREN CVMC LTDA                                             |
|              191 | SENSO CCVM S.A.                                              |
|              206 | BCO JP MORGAN                                                |
|              226 | AMARIL FRANKLIN CTV LTDA.                                    |
|              227 | GRADUAL CCTVM S/A                                            |
|              232 | H.H. PICCHIONI S.A. CCVM                                     |
|              234 | CODEPE CV E CAMBIO S/A                                       |
|              238 | GOLDMAN SACHS DO BRASIL CTVM                                 |
|              251 | BANCO BNP PARIBAS BRASIL S/A                                 |
|              262 | MIRAE ASSET WEALTH MANAGEMENT                                |
|              269 | BANCO BBM                                                    |
|              298 | CITIBANK DTVM S.A.                                           |
|              301 | BEXS CORRETORA DE CAMBIO S/A                                 |
|              302 | BANCO NAC DE DESN ECO E SOCIAL - BNDES                       |
|              304 | BANCO SAFRA S/A                                              |
|              308 | CLEAR CORRETORA - GRUPO XP                                   |
|              336 | ID CORRETORA DE TITULOS E VALORES MOBILIARIOS S.A.           |
|              359 | BANCO DAYCOVAL S/A                                           |
|              386 | RICO INVESTIMENTOS - GRUPO XP                                |
|              442 | BANCO OURINVEST                                              |
|              476 | BR PARTNERS BANCO DE INVESTIMENTO S/A                        |
|              497 | BANCO BRADESCO                                               |
|              622 | BANCO SANTANDER                                              |
|              659 | DEUTSCHE BANK                                                |
|              683 | BANCO MODAL                                                  |
|              688 | ABN AMRO CORRETORA DE TITULOS E VALORES MOBILIARIOS LTDA     |
|              713 | BB GESTAO DE RECURSOS DTVM S.A.                              |
|              735 | ICAP DO BRASIL CTVM LTDA                                     |
|              743 | TRINUS CAPITAL DTVM S.A.                                     |
|              746 | LEV DTVM LTDA                                                |
|              795 | BANCO INDUSVAL S/A                                           |
|              810 | BANCO CENTRAL DO BRASIL                                      |
|              820 | BB BANCO DE INVESTIMENTO S/A                                 |
|              833 | BANCO DE INVEST. CREDIT SUISSE (BRASIL) S.A.                 |
|              990 | SSM - SISTEMA DE SIMULACAO DE MARGENS                        |
|             1026 | BANCO BTG PACTUAL                                            |
|             1081 | BANCOSEGURO S.A.                                             |
|             1089 | RB CAPITAL INVESTIMENTOS DTVM LTDA                           |
|             1093 | BANCO SOFISA S/A                                             |
|             1097 | BANCO BRADESCO                                               |
|             1099 | INTER DTVM LTDA                                              |
|             1106 | OURINVEST DTVM S.A.                                          |
|             1110 | BANCO VOTORANTIM                                             |
|             1130 | STONEX DISTRIBUIDORA DE TITULOS E VALORES MOBILIARIOS LTDA   |
|             1267 | BANCO J.P. MORGAN                                            |
|             1269 | BANCO J.P.MORGAN                                             |
|             1401 | BRASIL PLURAL S/A                                            |
|             1445 | VIC DTVM S/A                                                 |
|             1570 | CAIXA ECONOMICA FEDERAL                                      |
|             1618 | IDEAL CTVM S.A.                                              |
|             1817 | BANK OF AMERICA MERRILL LYNCH                                |
|             1850 | BANCO COOPERATIVO SICREDI S/A                                |
|             1855 | VITREO DTVM S.A.                                             |
|             1953 | BANCO COOPERATIVO SICOOB S.A. - BANCO SICOOB                 |
|             1982 | MODAL DTVM LTDA                                              |
|             2014 | ITAÚ DTVM S.A.                                               |
|             2028 | ITAU UNIBANCO                                                |
|             2159 | BANCO ITAU BBA                                               |
|             2197 | BANCO FIBRA S/A                                              |
|             2205 | BCO CREDIT AGRICOLE BRASIL                                   |
|             2217 | BANCO BBM                                                    |
|             2509 | BNY MELLON SERV FINANC DTVM                                  |
|             2570 | SANTANDER CACEIS BRASIL DTVM S.A.                            |
|             2640 | ANDBANK DISTRIBUIDORA DE TÍTULOS E VALORES MOBILIÁRIOS LTDA  |
|             2659 | BANCO DO BRASIL                                              |
|             2786 | BANCO ABN AMRO                                               |
|             2949 | BCV                                                          |
|             3088 | BANCO PAULISTA                                               |
|             3142 | SANTANDER DISTRIBUIDORA DE TITULOS E VALORES MOBILIARIOS S.A |
|             3371 | RIO BRAVO INVESTIMENTOS DTVM LTDA                            |
|             3594 | BANCO BRADESCO                                               |
|             3611 | BNY MELLON BANCO S/A                                         |
|             3701 | ORAMA DTVM S/A                                               |
|             3762 | RJI CTVM LTDA                                                |
|             4002 | BANCO ANDBANK (BRASIL) S.A.                                  |
|             4015 | BS2 DTVM S.A.                                                |
|             4090 | TORO CTVM LTDA                                               |
|             5496 | GOLDMAN SACHS DO BRASIL BANCO MULTIPLO S/A                   |
|             6003 | C6 CORRETORA DE TITULOS E VALORES MOBILIARIOS LTDA           |
|             6064 | BANESTES S/A BANCO DO ESTADO DO ESPIRITO SANTO               |
|             7029 | LIGA INVEST DTVM LTDA                                        |
|             7078 | SCOTIABANK BRASIL S.A. CTVM                                  |
|             9903 | BANCO NAC DE DESN ECO E SOCIAL - BNDES                       |

#### TRADE_PERIOD - Enumeration

| Enumeration ID   | Enumeration Description      |
|------------------|------------------------------|
| -                | Regular trading              |
| C                | Closing auction              |
| L                | Outside hours (Late session) |
| O                | Opening auction              |
| U                | Unscheduled auction          |

#### TRADE_TYPE - Enumeration

| Enumeration ID   | Enumeration Description         |
|------------------|---------------------------------|
| 0                | Regular trade                   |
| 1                | Cross trade                     |
| 24               | After-hours trade               |
| 25               | Retail Liquidity Provider trade |
| 26               | Out of sequence trade           |
| RLP              | Retail Liquidity Provider trade |

