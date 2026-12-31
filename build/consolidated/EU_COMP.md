# European Consolidated Equities

Consolidated trades and NBBO best bid/offer across European equity markets, combining primary exchanges (LSE, Euronext, Xetra, SIX, Nasdaq Nordic, Borsa Italiana, BME and others), MTFs (Cboe Europe, Aquis, Turquoise, Equiduct) and APA trade reports in 21 countries, with history from January 2015. It gives a unified, cross-venue view of each European stock in a single query. Covered stocks include constituents of all European equity indices including STOXX 50, STOXX Europe 600, FTSE 100, DAX and CAC 40.

* MIC List: AIMX ALXB ALXL ALXP AQEA AQED AQEU AQEU AQXA AQXD AQXE ASEX AVEU AVXE BATD BATE BATF BATP BERA BERB BERC BETA BEUP BGEM BLOX BOTC BRFQ CEUD CEUO CEUX CHID CHIO CHIX DCSE DHEL DICE DMAD DNDK DNFI DNIS DNSE DOSE DSME DSTO DUSA DUSB EBLX ECEU ECHO ENAX ENXL EQTA EQTB EQTC ERFQ ESTO ETFP EXGM FNDK FNFI FNIS FNSE FRAA FRAB FSME GROW HAMA HAMB HANA HANB LIQF LIQU LISX LNEQ MABX MCSE MERK MHEL MICE MIVX MLXB MNDK MNFI MNIS MNSE MOSE MSTO MTAA MTAH MUNA MUNB NAPA ONSE SSME STUA STUB STUD TNLA TNLB TRQA TRQB TRQM TRQX VPXB WBAH WBDM WBGF WETP WIPO XACD XAIM XAMC XAMS XATH XBER XBRU XBUD XCSE XCYS XDUB XDUS XECM XEMA XEMB XEMI XEQT XESM XETA XETB XETR XETS XFRA XGAT XGLO XGRM XHAM XHAN XHEL XICE XLAT XLIS XLOM XLON XLOX XMAD XMIL XMLI XMSM XMUN XNCO XOAS XOSL XPAC XPAL XPAR XPMC XPOL XPOS XPRA XPRM XPVT XQOD XSEB XSTO XSTU XSWM XSWX XUBS XUMP XVTX XWAR XWBO
* Country: Austria Belgium Switzerland Czechia Germany Denmark Spain Finland France UK United Kindom Greece Hungary Ireland Iceland Italy Luxembourg Netherlands Norway Poland Portugal Sweden [AT BE CH CZ DE DK ES FI FR GB GR HU IE IS IT LU NL NO PL PT SE]
* Mkt Hours: 08:00-17:00
* Time Zone: Europe/Paris
* Start Date: 20150101
* Real Time Available: No
* Bars Available: Yes
* Book Depth Available: No
* Timestamp Type: Arrival
* Key Indices: STOXX 50 Index [TDI_IDX::VH], Euro STOXX 50 Index [TDI_IDX::XX]



Details are provided below

* `Table Schemas for EU_COMP`
* `Field Enumerations for EU_COMP`
* `Trading Hours for EU_COMP`
* `Recent Holidays for EU_COMP`



Includes the following coverage:

#### EU_COMP -  Coverage

| Security Type      |   # of Symbols | % of Total   |
|--------------------|----------------|--------------|
| Bond               |            135 | 0.44%        |
| Corporate Bond     |              4 | 0.01%        |
| Depository Receipt |            180 | 0.59%        |
| ETC                |            332 | 1.09%        |
| ETF                |           4821 | 15.77%       |
| ETN                |            466 | 1.52%        |
| Equity             |          18605 | 60.85%       |
| Fund               |           4707 | 15.4%        |
| Investment Fund    |           1282 | 4.19%        |
| Preferred Stock    |             18 | 0.06%        |
| Right              |             24 | 0.08%        |
| Total              |          30574 | 100%         |


Consists of 3 Databases

* `EU_COMP`  - Tick Data
* `EU_COMP_BARS`  - 1 Minute Bars
* `EU_COMP_DAILY`  - End of Day Metrics




## EU_COMP

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* NBBO - National Best Bid / Offer quotes
* QTE - Best bid / offer quotes
* STAT - Static data, e.g. ISIN, description, security type
* TRD - Trades





## EU_COMP_BARS

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* QTE_1M - 1-minute quote bars
* TRD_1D - Daily trade bars
* TRD_1M - 1-minute trade bars
* VWAP_1H - 1-hour VWAP bars





## EU_COMP_DAILY

Database includes the following tick types:

* DAY - Daily price and statistical data, e.g. closing price, settlement price, open interest
* STAT - Static data, e.g. ISIN, description, security type


