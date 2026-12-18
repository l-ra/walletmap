---
title: "European Business Wallet: právnické osoby dostanou vlastní evropskou peněženku"
description: "Politická dohoda z 11. prosince 2026 potvrzuje samostatný legislativní směr podnikových peněženek. Co zůstává v eIDAS a ARF, jak se mění identifikace firem a kde jsou aktuálně standardizace a pilotní implementace?"
pubDate: 2026-12-18
tags: [eidas, arf, business-wallet, pravnicke-osoby, standardy]
draft: false
---

Dne **11. prosince 2026** dosáhly Evropský parlament a Rada EU předběžné politické dohody o návrhu nařízení o evropských podnikových peněženkách (European Business Wallets, [[EBW]]). Je to důležitý milník nejen legislativní, ale i architektonický: namísto rozšíření osobní evropské digitální peněženky na právnické osoby vzniká samostatný rámec pro organizace, který má využívat evropskou infrastrukturu digitální identity a služeb vytvářejících důvěru.

Návrh Komise [COM(2025) 838 final](https://eur-lex.europa.eu/legal-content/CS/TXT/?uri=CELEX:52025PC0838) z 19. listopadu 2025 přitom počítá i se změnou čl. 5a nařízení [[eIDAS]]: povinná nabídka osobní peněženky členskými státy se má týkat fyzických osob. Samostatnou peněženku pro hospodářské subjekty má řešit právě nové nařízení. Nejde pouze o jinou aplikaci v mobilu, ale o odlišný model držitele, uživatelů, oprávnění a životního cyklu.

Politická dohoda ovšem není totéž co přijetí a účinnost nařízení. K 18. prosinci 2026 ještě musí následovat právně-jazyková revize a formální schválení oběma institucemi. Podrobnosti níže vycházejí z platných předpisů, původního návrhu Komise a zveřejněných vyjednávacích dokumentů; číslování a znění nového nařízení se mohou změnit.

## Jak se změnil legislativní a technický směr

| Datum | Událost |
| --- | --- |
| 2024 | Přijetí nařízení (EU) 2024/1183: společný rámec pro fyzické i právnické osoby. |
| 19. 11. 2025 | Komise předkládá samostatný návrh nařízení o podnikových peněženkách. |
| 9. 6. 2026 | Rada EU přijímá vyjednávací pozici. |
| Červenec 2026 | Vydáno ARF 3.0.0, které navazuje na již provedené vyjmutí peněženek právnických osob z rozsahu osobní peněženky. |
| 12. 11. 2026 | ETSI publikuje analýzu standardizačních mezer podnikových peněženek. |
| 11. 12. 2026 | Parlament a Rada oznamují politickou dohodu. |
| Další kroky | Přijetí nařízení, prováděcí akty, technické profily a implementace. |

Zatímco osobní [[EUDIW]] je primárně prostředkem jednotlivce, podniková peněženka má být prostředkem organizace. Použití pro podniky má zůstat dobrovolné; veřejná správa má postupně umožnit její využití pro identifikaci, autentizaci, podepisování či pečetění, předkládání dokumentů a doručování v administrativních procesech.

Podle informací o dohodě se počítá s obdobím přibližně jednoho roku pro vypracování základních technických požadavků a s následnou dvouletou lhůtou pro jejich zavedení ve veřejné správě. Rozhodující však bude konečné znění nařízení a jeho prováděcí akty. Nelze zatím stanovit definitivní kalendářní termín plošné akceptace.

## Co už platí pro právnické osoby

I když se technická koncepce posunula k samostatné [[EBW]], aktuální platné znění [[eIDAS]] právnické osoby dosud zahrnuje:

- Čl. 3 odst. 3 vymezuje [[PID]] pro identifikaci fyzické či právnické osoby, případně fyzické osoby zastupující jinou osobu.
- Čl. 5a odst. 1 a odst. 5 písm. f) zahrnují právnické osoby do rámce evropské digitální identity.
- Čl. 45b stanoví právní účinky elektronických atestací atributů; čl. 45e upravuje ověřování vůči autentickým zdrojům.
- Příloha VI bod 9 zahrnuje oprávnění a mandáty k zastupování fyzických i právnických osob. Bod 11 zahrnuje finanční a firemní údaje právnických osob.

Nařízení [(EU) 2024/2977](https://eur-lex.europa.eu/eli/reg_impl/2024/2977/2026-08-11), ve znění [(EU) 2026/1731](https://eur-lex.europa.eu/eli/reg_impl/2026/1731/oj), nadále obsahuje sadu identifikačních údajů právnické osoby (příloha, oddíl 2, tabulky 3 a 4):

| Atribut | Postavení |
| --- | --- |
| Aktuální název právnické osoby | Povinný |
| Jedinečný identifikátor vytvořený odesílajícím členským státem | Povinný |
| Aktuální adresa | Volitelný |
| Identifikátor pro DPH a daňový identifikátor | Volitelné |
| Evropský jedinečný identifikátor EUID, LEI, EORI | Volitelné |
| Identifikátor pro účely spotřební daně | Volitelný |

Legislativní existence datové sady sama o sobě neznamená, že je hotový interoperabilní profil firemního průkazu identity. Oddíl 4 přílohy novelizovaného nařízení detailně specifikuje kódování údajů fyzické osoby, nikoli analogický úplný profil pro právnickou osobu.

Nařízení [(EU) 2025/1569](https://eur-lex.europa.eu/eli/reg_impl/2025/1569/oj), novelizované [(EU) 2026/1735](https://eur-lex.europa.eu/eli/reg_impl/2026/1735/oj), současně stanoví pravidla pro vydávání [[QEAA]] a [[PuB-EAA]] fyzickým i právnickým osobám. V relevantních případech musí vydavatel ověřit oprávnění žadatele jednat jménem subjektu, kterého se potvrzení týká. Článek 8 upravuje katalog schémat atestací.

To je důležité pro mezidobí: ověřitelná potvrzení o společnosti, příslušnosti zaměstnance nebo jeho oprávnění lze navrhovat už nyní, nezávisle na dostupnosti plně harmonizované podnikové peněženky. Přeshraniční interoperabilita však závisí na schématu, autentickém zdroji, vydavateli a pravidlech validace.

## Co se stalo s ARF

Vývoj Architecture and Reference Framework ukazuje změnu přístupu velmi konkrétně. V [ARF 2.7.0](https://eudi.dev/2.7.0/annexes/annex-2/annex-2-high-level-requirements-by-topic/) obsahoval Topic 28 (Wallet Unit for legal persons) ještě tři požadavky:

| Požadavek | ARF 2.7.0 | ARF 3.0.0 |
| --- | --- | --- |
| LP_01 – samostatný rulebook identifikačních údajů právnické osoby | Definován | Empty |
| LP_02 – odlišný typ atestace pro právnickou osobu | Definován | Empty |
| LP_03 – soulad s příslušným rulebookem | Definován | Empty |

K vyprázdnění požadavků došlo již v ARF 2.8.0. Hlavní dokument tehdy výslovně vysvětlil, že téma bylo vyjmuto kvůli vývoji samostatné podnikové peněženky.

V [ARF 3.0.0, Annex 2.02](https://eudi.dev/3.0.0/annexes/annex-2/annex-2.02-high-level-requirements-by-topic/) zůstává Topic 29 (Representation paradigm), včetně požadavků RP_01 a RP_02 na schémata atestací zastupování, jejich rozsah, platnost a revokaci. Je však formulován pro zastupování fyzické osoby jinou fyzickou osobou. Není kompletní specifikací mandátů organizací.

Zdánlivý nesoulad tedy má vysvětlení: prováděcí předpis stále obsahuje data právnické osoby, zatímco technický návrh samostatné firemní peněženky se přesunul mimo rozsah tohoto ARF. Vyjmutí požadavku z ARF samo nemění platný právní předpis.

## Jak má podniková peněženka fungovat

### Identita organizace místo identity uživatele

Původní návrh nařízení v čl. 8 a 9 zavádí European Business Wallet Owner Identification Data ([[EBWOID]]). Atestace má obsahovat zejména úřední název organizace a jedinečný identifikátor. Pokud subjekt již má přidělen evropský identifikátor EUID, má se použít tento; pro ostatní subjekty se připravuje alternativní identifikátor.

Počítá se s vydáváním [[EBWOID]] prostřednictvím kvalifikovaných poskytovatelů nebo veřejných subjektů odpovědných za autentické zdroje, případně Komisí. Má vzniknout samostatné schéma atestace evidované v evropském katalogu. Přesná technická pravidla a profily budou předmětem dalších specifikací.

### Držitel, uživatel a oprávnění nejsou totéž

Podnikovou peněženku vlastní či provozuje organizace, ale jednotlivé operace provádějí její oprávnění zástupci nebo v určitých scénářích automatizované systémy. Návrh v čl. 5 a bodu 12 přílohy předpokládá správu více uživatelů, rolí, atributových oprávnění, jejich delegací a revokací; dále auditovatelnost operací.

| Vrstva | Příklad |
| --- | --- |
| Identita organizace | Údaje z obchodního rejstříku v [[EBWOID]]. |
| Identita jednající osoby | Osobní [[PID]] v její [[EUDIW]]. |
| Vztah osoby k organizaci | Atestace o členství, pracovním vztahu nebo statutární funkci. |
| Mandát | Oprávnění sjednávat konkrétní služby do stanoveného limitu. |
| Oprávnění organizace | Licence, povolení k činnosti či daňová registrace. |

Interní oprávnění obsluhovat peněženku není automaticky právním oprávněním zastupovat organizaci navenek. Právní účinky mandátu vyplývají z příslušných předpisů; technické oprávnění musí jejich omezení respektovat.

Návrh rovněž počítá s řetězci atestací. Například společnost prokáže svou identitu, jednatel prokáže právo jednat za společnost a dále určitým způsobem deleguje omezený mandát zaměstnanci. Ověřovatel musí být schopen posoudit autenticitu, návaznost, rozsah a aktuální platnost oprávnění. Přesný interoperabilní formát těchto řetězců a pravidla jejich validace dosud nejsou plně standardizována.

### Firemní procesy, integrace a doručování

| Osobní peněženka | Podniková peněženka (cílová koncepce) |
| --- | --- |
| Typicky osobní zařízení a jeden uživatel | Organizační prostředí, více uživatelů a potenciálně serverové služby |
| Souhlas uživatele s konkrétní operací | Role, mandáty, politiky a audit |
| Identifikační údaje jednotlivce | Identifikační údaje organizace a firemní atestace |
| Kvalifikovaný elektronický podpis fyzické osoby | Podpis zástupce a kvalifikovaná elektronická pečeť organizace |
| Interakce především s uživatelem | Integrace s podnikovými systémy a v relevantních scénářích automatizovaná komunikace |

Jedním z nových prvků je European Digital Directory ([[EDD]]), adresář s webovým a strojově dostupným rozhraním pro vyhledávání a digitální adresování subjektů. Společně s kvalifikovanou službou elektronického doporučeného doručování ([[QERDS]]) se má stát základem bezpečné komunikace mezi firmami a úřady. Připomíná některé funkce českých datových schránek, avšak nemá se s nimi právně ani technicky ztotožňovat.

## Standardizace: co již existuje a co chybí

Významným podkladem je [ETSI TR 119 060 V1.1.1 (2026-11)](https://www.etsi.org/deliver/etsi_tr/119000_119099/119060/01.01.01_60/tr_119060v010101p.pdf), *Standardization Gap Analysis for European Business Wallet (EBW) Ecosystem*, publikovaný 12. listopadu 2026. Jde o technickou zprávu mapující existující standardy a mezery, nikoli o závazný finální profil.

Řadu technických stavebních prvků lze převzít ze stávajícího ekosystému:

| Standard | Oblast |
| --- | --- |
| ETSI EN 319 401 | Obecné požadavky na poskytovatele služeb vytvářejících důvěru. |
| ETSI TS 119 471 | Politika a bezpečnost poskytovatelů atestací. |
| ETSI TS 119 472-1 až 3 | Datové modely, prezentace a vydávání atestací. |
| ETSI TS 119 475 | Atributy spoléhajících se stran. |
| ETSI TS 119 432 | Protokoly vzdáleného vytváření elektronických podpisů. |
| ETSI EN 319 521 a 522 | Služby elektronického doporučeného doručování. |

Relevantní jsou také [[OID4VCI]], [[OID4VP]], [[SD-JWT-VC]] a ISO/IEC mdoc. Jejich použitelnost v osobní peněžence ale ještě neznamená, že již řeší všechny podnikové scénáře.

Zásadní mezery zahrnují zejména:

- jednotný profil mandátů, dynamické autorizace, rolí a řetězení delegací;
- sémantiku a validaci řetězců atestací;
- schéma [[EBWOID]] a interoperabilní komunikaci mezi podnikovými peněženkami;
- podnikové profily [[QERDS]], adresování a přenositelnost obsahu peněženky;
- metodiku ověřování shody a řízení rizik poskytovatelů.

Doplňujícím dokumentem je [ETSI TR 119 479-1 V1.1.1](https://www.etsi.org/deliver/etsi_tr/119400_119499/11947901/01.01.01_60/tr_11947901v010101p.pdf), zejména příloha A.3, která popisuje model atestace mandátu fyzické osoby k obsluze podnikové peněženky.

## Praktické implementace: WE BUILD

Důležitým zdrojem technických zkušeností je [WE BUILD](https://www.webuildconsortium.eu/), velký evropský pilot zahájený v září 2025. Projekt propojuje více než 200 organizací z 28 zemí a pracuje na 13 případech užití, včetně ověřování firem, zakládání zahraničních poboček, daňových přiznání, zastupování, dopravy, elektronické fakturace a firemního bankovnictví.

Ve veřejném [inventáři poskytovatelů WE BUILD](https://webuild-consortium.github.io/wp4-wallets-group/) je k datu rešerše evidováno 35 řešení, z toho 24 osobních a 11 podnikových peněženek. Inventář uvádí sedm řešení s deklarovanou podporou [[EBWOID]], čtyři s podporou více uživatelů, rolí a delegací, dvě s automatizovanou komunikací bez přítomnosti uživatele a jedno s podporou kvalifikovaného doručování.

Jde o deklarované schopnosti řešení a výsledky pilotního testování, nikoli o certifikaci shody s dosud nedokončeným nařízením. K 18. prosinci 2026 nebyla v rešerši ověřena existence produkčního, plně harmonizovaného a celoevropsky uznávaného ekosystému podnikových peněženek.

Pro technické sledování jsou užitečné zejména:

- [WE BUILD WP4 – architektura a ADR](https://github.com/webuild-consortium/wp4-architecture)
- [WE BUILD WP4 – poskytovatelé kvalifikovaných služeb](https://github.com/webuild-consortium/wp4-qtsp-group)
- [EU Business Wallet Initiative](https://github.com/eu-business-wallet) – samostatná iniciativa připravující podklady pro standardizaci, nikoli oficiální závazný rámec Komise.

## Co to znamená pro návrh podnikových informačních systémů

Na osobní peněženky není nutné čekat až do zavedení podnikových peněženek. Již dnešní infrastrukturu lze využít k identifikaci jednající osoby a prezentaci potvrzení jejího vztahu nebo oprávnění vůči společnosti. Vhodné je však od začátku oddělit identitu subjektu, identitu jednající osoby, její mandát a oprávnění samotného subjektu.

Pro nové integrační řešení je proto rozumné navrhnout:

1. Samostatnou správu identifikátorů organizací a osob, s možností budoucí podpory [[EBWOID]].
2. Ověřování atestací včetně jejich schématu, vydavatele, platnosti, rozsahu a revokace.
3. Autorizační model, který rozlišuje autentizaci osoby, právní zastupování a oprávnění k jednotlivé transakci.
4. Oddělení kryptografických potvrzení operace od kvalifikovaného podpisu zástupce či pečeti organizace.
5. Rozšiřitelnou integraci pro budoucí serverovou podnikovou peněženku, bezpečnou komunikaci a doručování.

Přenositelnost obsahu peněženky ani možnost řetězení atestací automaticky neznamená, že libovolný credential lze předat jiné peněžence bez vydavatele. Rozhoduje jeho schéma, kryptografická vazba na držitele a autorizační pravidla.

## Závěr

Politická dohoda z 11. prosince 2026 potvrzuje strategickou změnu: evropský ekosystém bude směřovat ke dvěma interoperabilním typům peněženek, osobní a podnikové. Nová podniková peněženka nemá být pouze prostředkem identifikace právnické osoby, ale nástrojem pro řízení důvěryhodných digitálních vztahů, oprávnění a transakcí.

Legislativní základ je politicky dohodnutý, avšak finální nařízení, jeho prováděcí předpisy a technická standardizace budou rozhodující pro praktickou interoperabilitu. Právě tato část vývoje si zaslouží soustavnou pozornost.

## Primární zdroje

- [Nařízení (EU) 2024/1183](https://eur-lex.europa.eu/eli/reg/2024/1183/oj?locale=cs)
- [Návrh COM(2025) 838 final](https://eur-lex.europa.eu/legal-content/CS/TXT/?uri=CELEX:52025PC0838)
- [Legislativní proces 2025/0358(COD)](https://oeil.europarl.europa.eu/oeil/en/procedure-file?reference=2025%2F0358%28COD%29)
- [Rada EU – vyjednávací pozice z 9. června 2026](https://www.consilium.europa.eu/en/press/press-releases/2026/06/09/european-business-wallets-council-adopts-negotiating-position/)
- [Rada EU – politická dohoda z 11. prosince 2026](https://www.consilium.europa.eu/en/press/press-releases/2026/12/11/european-business-wallets-council-and-parliament-strike-deal-on-digital-tools-to-simplify-interactions-with-public-authorities/)
- [Evropská komise – oznámení politické dohody](https://digital-strategy.ec.europa.eu/en/news/commission-welcomes-political-agreement-european-business-wallets)
- [ARF 3.0.0 a historie vydání](https://github.com/eu-digital-identity-wallet/eudi-doc-architecture-and-reference-framework/releases)
- [ETSI TR 119 060 V1.1.1](https://www.etsi.org/deliver/etsi_tr/119000_119099/119060/01.01.01_60/tr_119060v010101p.pdf)
- [ETSI TR 119 479-1 V1.1.1](https://www.etsi.org/deliver/etsi_tr/119400_119499/11947901/01.01.01_60/tr_11947901v010101p.pdf)
