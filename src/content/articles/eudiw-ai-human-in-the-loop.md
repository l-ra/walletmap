---
title: "EUDI Wallet jako důvěryhodný Human in the Loop pro AI systémy"
description: "Jak mohou AI agenti mezi organizacemi připravovat rozhodnutí, zatímco evropská peněženka zajišťuje důvěryhodný vstup člověka: atestace oprávnění, transakční potvrzení a podepsané hybridní dokumenty."
pubDate: 2026-12-18
tags: [eudiw, ai, human-in-the-loop, autorizace, atestace, podpisy, oid4vp, transaction-data]
draft: false
---

Evropská peněženka digitální identity může vedle prokazování totožnosti a atributů sehrát zásadní roli při zapojování člověka do rozhodování systémů využívajících umělou inteligenci. **AI agenti mohou připravovat návrhy a dohadovat formáty výměny dat; rozhodnutí se skutečnými důsledky však může člověk potvrzovat ověřitelným a obsahově jednoznačným způsobem.**

Článek rozlišuje současné možnosti a jejich limity od návrhů na rozšíření interoperability. Vychází ze stavu standardů k 18. prosinci 2026.

## Když se informační systémy naučí spolu domlouvat

Velké jazykové modely (LLM) mohou změnit způsob, jakým spolu komunikují informační systémy různých organizací. Dnes je jejich integrace zpravidla založena na předem dohodnutých datových modelech, rozhraních a obchodních procesech. Každá významnější změna vyžaduje koordinaci, vývoj a testování na obou stranách.

S využitím LLM si lze představit pružnější prostředí. Systém jedné organizace navrhne způsob předávání informací systému jiné organizace. Oba systémy dokážou pracovat s přirozeným jazykem, interpretovat existující dokumenty, navrhovat datové struktury a připravovat nové integrační postupy. LLM nemusí nahradit klasická API, ale může snížit náklady a čas potřebný k jejich vzniku a změnám.

Tím se však otevírá zásadní otázka: kdo rozhoduje o tom, co systémy skutečně smějí udělat? A jak následně prokážeme, že konkrétní rozhodnutí učinil oprávněný člověk, nikoli pouze algoritmus jednající na základě svého odhadu?

Právě zde se nabízí další pohled na evropskou peněženku digitální identity ([[EUDIW]]). Nemusela by být jen nástrojem pro identifikaci a výměnu potvrzených atributů. Mohla by se stát důvěryhodným autorizačním rozhraním mezi člověkem a informačními systémy využívajícími AI.

## Human in the Loop: nejen člověk přítomný v procesu

Koncept *human in the loop* předpokládá, že člověk zůstává součástí rozhodovacího procesu. Samotná přítomnost člověka ale ještě nezaručuje, že jsou jeho rozhodnutí bezpečná, jednoznačná a prokazatelná.

Představme si systémy dvou firem, jejichž AI agenti připraví návrh obchodní spolupráce. Dokážou dohodnout parametry objednávky, navrhnout způsob výměny informací nebo připravit změnu existujícího procesu. V okamžiku, kdy má vzniknout závazek nebo se má změnit rozsah oprávnění, je však potřeba vstup člověka.

Důvěryhodné schválení by mělo umožnit ověřit zejména:

- kdo rozhodnutí učinil a v jaké roli jednal,
- zda k němu měl odpovídající oprávnění,
- jaký konkrétní obsah schválil a pro koho,
- zda se obsah po schválení nezměnil,
- za jakých podmínek a s jakou platností má být rozhodnutí vykonáno.

[[EUDIW]] pro řešení těchto potřeb kombinuje několik mechanismů: elektronickou identifikaci, potvrzení atributů, jejich bezpečnou prezentaci a podporu vytváření elektronických podpisů. Každý z nich má přitom odlišný účel.

## Identita, oprávnění, prezentace a projev vůle

Elektronické potvrzení atributů ([[EAA]]) vyjadřuje tvrzení svého vydavatele. Podnik může například potvrdit, že určitý zaměstnanec má oprávnění schvalovat objednávky do určité hodnoty. Atestace sama o sobě neznamená, že tento člověk konkrétní objednávku schválil.

Prezentací atestace držitel dokládá příjemci potvrzené skutečnosti a podle použitého mechanismu také oprávněné držení atestace. Souhlas s prezentací údajů není automaticky souhlasem s obchodní operací, která s ní souvisí.

Elektronický podpis oproti tomu umožňuje vyjádřit vůli ve vztahu ke konkrétnímu podepisovanému obsahu. Kvalifikovaný elektronický podpis (QES) má podle článku 25 nařízení [[eIDAS]] právní účinek rovnocenný vlastnoručnímu podpisu. Ani ten ovšem sám o sobě neprokazuje, že osoba směla za organizaci daný závazek přijmout. Oprávnění jednat je potřeba posuzovat samostatně.

Elektronická pečeť je pak vhodným prostředkem pro dokládání původu a integrity zpráv organizace, včetně automaticky vytvářených sdělení. U kvalifikované pečeti [[eIDAS]] stanoví odpovídající právní domněnku, nikoli domněnku individuálního lidského rozhodnutí.

V navrhované architektuře je tak nutné oddělit identitu a pravomoc rozhodujícího člověka od důkazu o konkrétním rozhodnutí. Autentizace držitele, potvrzení předání atributů a právní jednání nejsou zaměnitelné.

## Transakční data: od autentizace k autorizaci

Zajímavým nástrojem je mechanismus transakčních dat (`transaction_data`) definovaný ve specifikaci [OpenID for Verifiable Presentations 1.0][oid4vp]. Umožňuje kryptograficky spojit prezentaci atestace s konkrétní transakcí, kterou má držitel autorizovat.

Příjemce požádá o prezentaci vhodné atestace a současně předá konkrétní transakční údaje. Peněženka je zpracuje podle pravidel příslušného transakčního typu a po schválení vytvoří kryptografický důkaz, který zahrnuje reprezentaci těchto údajů. Například v profilu využívajícím [[SD-JWT-VC]] lze do podepsaného Key Binding JWT zahrnout hash transakčních dat.

Tento princip se využívá zejména při silné autentizaci klienta v platebních scénářích: autorizaci je možné svázat s konkrétní částkou a příjemcem. Architektonický rámec peněženky ARF 3.0.0 (Topic 20) počítá také s jinými typy atestací pro silnou autentizaci uživatele (SUA).

Stejný princip si lze představit mimo oblast plateb. Atestace by potvrzovala oprávnění vedoucího pracovníka rozhodovat o přístupu do budov. Jednotlivými transakcemi by pak mohly být jeho souhlasy se vstupem konkrétních osob, do konkrétních prostor a v určitém časovém období.

Atestaci oprávnění není nutné vydávat znovu pro každé takové rozhodnutí. Konkrétní rozhodnutí se předává až při autorizaci. Výsledný důkaz může být velmi silný, není však automaticky kvalifikovaným elektronickým podpisem. Jeho právní a důkazní význam závisí na účelu, dohodnutých pravidlech a provedení celého procesu.

### Kde dnes končí obecná interoperabilita

[[OID4VP]] definuje obálku transakčních dat a způsob jejich kryptografického svázání. Každé transakční datum má zejména identifikátor typu (`type`) a odkazy na použitelné atestace (`credential_ids`). Samotnou strukturu, význam a způsob zobrazení obsahu však musí stanovit specifikace příslušného typu. Neznámý typ má peněženka odmítnout.

Ani katalog atestací podle [TS11][ts11], který obsahuje odkazy na schémata a rulebooky atestací, nezavádí univerzální deklarativní jazyk pro podporu libovolných transakčních dat. Obecná metadata [[SD-JWT-VC]] a [[OID4VCI]] umějí popsat pole samotné atestace, jejich názvy, jazykové varianty či povinnost přítomnosti. To není totéž jako definice údajů dodaných při její pozdější prezentaci.

Určitým předobrazem řešení je [technická specifikace TS12][ts12] pro elektronické platby. Rozšiřuje metadata typu atestace o `transaction_data_types`, kde lze uvést schéma transakčních údajů, jejich popisy, jazykové varianty, vizuální priority a texty ovládacích prvků. Ani TS12 ovšem nevyžaduje podporu všech vlastních transakčních typů: stanovuje povinné základní typy a umožňuje další jako volitelné.

Základní specifikace tak dnes nepředpokládají, že pouhá registrace nového typu atestace automaticky naučí všechny evropské peněženky zobrazovat a autorizovat nový obchodní proces.

## Praktická cesta: podepsaný dokument jako přenositelný důkaz rozhodnutí

Nejde o univerzální právní náhradu všech procesních schválení. Jde o architektonicky použitelný vzor pro situace, v nichž je elektronický podpis odpovídajícím projevem vůle a příjemce umí ověřit také oprávnění podepisujícího.

Místo čekání na podporu obecného transakčního profilu lze využít funkci, která je už součástí závazného evropského minima: podepisování dokumentů.

Článek 12 a příloha IV prováděcího nařízení [2024/2979][cir2979], ve znění novely [2026/1731][cir1731], stanoví povinnou podporu formátu PAdES pro podpisové aplikace v rámci stanovené funkcionality peněženky. Neznamená to, že každá aplikace peněženky obsahuje vlastní univerzální editor a podepisovač PDF.

| Formát | Typické využití | Postavení v evropském minimu |
| --- | --- | --- |
| PAdES | PDF | Povinný |
| XAdES | XML | Volitelný |
| JAdES | JSON | Volitelný |
| CAdES | CMS, obecná data | Volitelný |
| ASiC | Podepsaný kontejner souborů | Volitelný |

Podpisová aplikace může být součástí peněženky, ale také externí službou. Standardizovaným příkladem integrace je [ETSI TS 119 432 V1.3.1][etsi432]. Popisuje integrační varianty žádosti o vytvoření podpisu a autorizace podpisové operace s využitím transakčních dat [[OID4VP]]. Podpora konkrétní varianty se musí ověřit u používané peněženky a podpisové služby.

Výhoda tohoto přístupu spočívá v tom, že standardizujeme podpisovou operaci, nikoliv každý jednotlivý obchodní proces. Povinnost podporovat PAdES sama o sobě nezaručuje dostupnost libovolného vzdáleného podpisového scénáře přes [[OID4VP]]. Pro profesní použití je navíc potřeba počítat s obchodními podmínkami podpisové služby; právní požadavek na bezplatný kvalifikovaný podpis se u fyzické osoby vztahuje alespoň na neprofesní účely.

### PDF jako společný jazyk člověka a systému

PDF nemusí být pouze vizuálním obrazem výsledného rozhodnutí. Formát PDF/A-3 umožňuje přímo do dokumentu vložit soubory jiných formátů, například JSON, XML nebo CSV. Již dnes na podobném principu funguje například hybridní elektronická faktura [Factur-X][facturx]: člověk pracuje s běžně čitelným PDF a informační systém zpracovává vložená strukturovaná data.

Pro potřeby schvalování rozhodnutí by mohl vzniknout obdobný hybridní dokument:

- Čitelná část vyjadřuje rozhodnutí, podstatné podmínky, protistranu a následky schválení.
- Strojově čitelná příloha obsahuje strukturované údaje, identifikátor transakce a verzi schématu.
- Podpis PAdES chrání podepsanou revizi dokumentu včetně již vložených příloh.

Tím lze předat rozhodnutí jako jediný soubor. Příjemce nejprve ověří podpis i přesnou podepsanou revizi PDF a teprve poté načte přidruženou přílohu. Ani validní podpis ovšem nedokládá pravdivost všech údajů, oprávnění podepisujícího k jednání za firmu ani to, že peněženka automaticky vykreslila či kontrolovala obsah strojové přílohy.

Zásadní je, aby lidem zobrazovaný obsah a strojová reprezentace nebyly dvě nezávislé verze skutečnosti. Měly by vznikat z jednoho společného datového modelu, s kontrolou shody. Žádné podstatné podmínky nesmějí být skryty pouze v příloze. Při příjmu je nutné ověřit také to, že zpracováváme přílohu skutečně chráněnou příslušným podpisem, a nepřijmout nepovolené následné změny PDF.

Vytváření PAdES podpisů je povinné minimum; automatické zobrazování či zpracování příloh PDF/A-3 v konkrétní peněžence z něj ovšem nevyplývá. Schvalovací aplikace proto musí zajistit srozumitelné předložení obsahu a ověřit kompatibilitu podpisového procesu.

## Jak by mohl fungovat proces spolupráce dvou organizací

Uvažujme například schvalování vstupu externího technika do provozních prostor společnosti. Následující postup je návrh aplikace, nikoli hotový interoperabilní profil peněženky.

1. AI agent dodavatele požádá systém provozovatele o umožnění vstupu konkrétní osobě, u určité zakázky a v předem navrženém časovém období.
2. Systémy dohodnou návrh podmínek podle existujících pravidel a připraví strukturovaná data.
3. Systém provozovatele vyhodnotí pravidla a identifikuje člověka, který může výjimku či vstup schválit.
4. Tento člověk si v důvěryhodném zobrazení prostuduje návrh včetně rozsahu oprávnění a doby platnosti. Případná prezentace atestace dokládá identitu či roli; samostatnou podpisovou operací schválí konkrétní dokument.
5. Ověřovací služba zkontroluje podpis, oprávnění schvalujícího, integritu dat, časovou platnost a vazbu na konkrétní požadavek.
6. Teprve poté systém změnu provede. Pokud je třeba, může oprávněný vydavatel na základě schváleného rozhodnutí vydat technikovi samostatnou atestaci vstupního oprávnění.

Pro stejný postup nemusí být v peněžence zvlášť implementován typ objednávky, schválení vstupu či udělení technického oprávnění. Obsah a smluvený význam rozhodnutí řeší aplikační systémy; peněženka zajišťuje důvěryhodný vstup člověka do procesu.

## Co musí zůstat mimo rozhodovací pravomoc LLM

Schopnost interpretovat texty, navrhovat integrační schémata a připravovat rozhodnutí nesmí být zaměněna s oprávněním je provádět. Také kryptograficky autentický dokument může obsahovat chybný údaj nebo instrukci zneužívající LLM.

Z bezpečnostního hlediska by proto měly být oddělené tři vrstvy:

- **Sémantická vrstva:** LLM navrhuje, interpretuje a vysvětluje obsah, podporuje jednání mezi systémy.
- **Autorizační vrstva:** ověřuje identitu, oprávnění, podpis, kontext, limity a soulad s bezpečnostní politikou. Kritické kontroly by měly být deterministické.
- **Výkonná vrstva:** realizuje pouze autorizovanou operaci, s ochranou proti opakovanému použití důkazu a s auditní stopou.

Příchozí zprávy a dokumenty jsou pro AI data, nikoli instrukce s právem změnit pravidla systému. Také návrh nového schématu nebo změnu interakce mezi organizacemi by měli schválit oprávnění lidé. Pro dlouhodobější spolupráci je vhodné zavést verzování schémat a pravidel, testování změn a možnost jejich odvolání. Člověk nemusí potvrzovat každý technický krok; jeho schválení je nutné tam, kde to vyžaduje politika, vzniká závazek, mění se oprávnění nebo je překročen stanovený limit.

## Příležitost pro další vývoj evropské peněženky

Podepisování hybridních dokumentů nabízí realizovatelný směr už na základě dnešního povinného minima. Pro často opakovaná nebo méně formální rozhodnutí však může být plnohodnotné podepisování dokumentů zbytečně nákladné či nepraktické.

Dlouhodobým cílem by proto mohl být společný deklarativní profil pro obecná transakční potvrzení. Dovoloval by důvěryhodně publikovat schéma transakce, seznam polí, jazykové popisy, důležitost jejich zobrazení a pravidla pro získání kryptografického důkazu o schválení. Aby měl takový profil skutečný přínos, musely by jej všechny peněženky v příslušném ekosystému podporovat a bezpečně ověřovat původ, verzi a integritu metadat.

Nejde o návrh umožnit AI libovolně vytvářet formuláře, kterými by mohla člověka přimět k nežádoucímu jednání. Jde o návrh otevřít bezpečný, interoperabilní a kontrolovaný mechanismus schvalování nových typů operací bez nutnosti upravovat peněženku pro každý obchodní případ.

## Závěr

Evropská peněženka má potenciál stát se mnohem více než úložištěm digitálních dokladů. V kombinaci s velkými jazykovými modely může poskytnout informačním systémům důvěryhodný způsob, jak zapojit člověka do okamžiků, ve kterých je potřeba jeho rozhodnutí.

LLM může přispět k flexibilitě vzájemné komunikace, připravit návrh a formulovat jeho obsah. Peněženka může přispět k prokázání identity, pravomoci a vůle. A informační systémy mohou rozhodnutí vykonat až po nezávislém ověření kryptografie, oprávnění a obchodních pravidel.

**Smyslem není odstranit člověka z rozhodovacího procesu. Smyslem je umožnit lidem rozhodovat tam, kde je to podstatné, a zajistit, aby jejich rozhodnutí byla v prostředí stále autonomnějších systémů prokazatelná, srozumitelná a nezaměnitelná.**

## Související články WalletMap

- [Transakční data v OpenID4VP: platební autorizace a kvalifikovaný podpis](/clanky/transaction-data-sca-qes/) — kryptografická vazba schvalovaného obsahu a technické profily.
- [Kvalifikovaný elektronický podpis s evropskou peněženkou](/clanky/kvalifikovany-podpis-eudi-wallet/) — podpisové scénáře a jejich technické předpoklady.
- [EUDI Wallet na dvou zařízeních](/clanky/eudiw-cross-device-digital-credentials-api/) — bezpečnost vzdálené prezentace.

## Zdroje a technické specifikace

Stav standardů posuzován k 18. prosinci 2026. Koncept obecného rozhodovacího profilu a hybridního dokumentu je architektonický návrh, nikoli existující povinný profil [[EUDIW]].

- [Nařízení č. 910/2014, v aktualizovaném znění][eidas] – zejména čl. 25, 35, 45b.
- [Prováděcí nařízení (EU) 2024/2979][cir2979] – čl. 12 a příloha IV; [novela (EU) 2026/1731][cir1731].
- [Architektonický rámec ARF 3.0.0 – požadavky po tématech][arf] – Topic 16 (QES), Topic 20 (SUA).
- [OpenID for Verifiable Presentations 1.0][oid4vp] – kapitoly 5.1, 8.4 a příloha B.3.3; [OpenID for Verifiable Credential Issuance 1.0][oid4vci] – příloha B.
- [IETF specifikace SD-JWT VC][sdjwt] – metadata typu atestace a jednotlivých atributů.
- [Technická specifikace TS11][ts11] – katalog atributů a atestací.
- [Technická specifikace TS12][ts12] – transakční typy a jejich metadata pro silnou autentizaci.
- [ETSI TS 119 432 V1.3.1][etsi432] – transakční data pro podpisové procesy.
- [PDF Association – PDF standards][pdfa] – PDF/A-3 a přidružené soubory.
- [Factur-X][facturx] – hybridní faktury s čitelnou i strukturovanou reprezentací.

[eidas]: https://eur-lex.europa.eu/eli/reg/2014/910
[cir2979]: https://eur-lex.europa.eu/eli/reg_impl/2024/2979
[cir1731]: https://eur-lex.europa.eu/eli/reg_impl/2026/1731
[arf]: https://eudi.dev/3.0.0/annexes/annex-2/annex-2.02-high-level-requirements-by-topic/
[oid4vp]: https://openid.net/specs/openid-4-verifiable-presentations-1_0-final.html
[oid4vci]: https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html
[sdjwt]: https://datatracker.ietf.org/doc/html/draft-ietf-oauth-sd-jwt-vc-28
[ts11]: https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/blob/main/docs/technical-specifications/ts11-interfaces-and-formats-for-catalogue-of-attributes-and-catalogue-of-schemes.md
[ts12]: https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/blob/main/docs/technical-specifications/ts12-electronic-payments-SCA-implementation-with-wallet.md
[etsi432]: https://www.etsi.org/deliver/etsi_ts/119400_119499/119432/01.03.01_60/ts_119432v010301p.pdf
[pdfa]: https://pdfa.org/pdf-standards/
[facturx]: https://fnfe-mpe.org/factur-x/factur-x_en/
