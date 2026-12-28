---
title: "Jak se bude testovat evropská peněženka: první beta certifikačních scénářů FCAF"
description: "Dne 17. prosince 2026 vyšla první beta FCAF se 339 testy. Co již ověřuje z pohledu držitele peněženky, od vydání a zobrazení dokladu po souhlas, selektivní sdílení a transakční data, a co zatím v sadě chybí."
pubDate: 2026-12-21
tags: [eudiw, certifikace, fcaf, oid4vci, oid4vp, soukromi, interoperabilita]
draft: false
---

> **Aktualizace 28. 12. 2026:** [Přečtěte si novější verzi článku](/clanky/eudiw-fcaf-certifikacni-scenare-2026-12-28), která zahrnuje také pracovní návrh FCAF, odlišuje jej od formálně vydané bety a popisuje aktuální testy i zbývající mezery v pokrytí.

Dne 17. prosince 2026 zveřejnil projekt evropské peněženky digitální identity první beta verzi **Functional Conformance Assessment Framework (FCAF), v0.1.0-beta.1**. Jde o první společnou revidovanou sadu testů funkční shody, která má pomoci sjednotit posuzování různých implementací [[EUDIW]] napříč členskými státy. Sada je zajímavá také pro zadavatele a produktové týmy: dovoluje nahlédnout do toho, jak konkrétně má peněženka reagovat při interakci s uživatelem, vydavatelem dokladu nebo službou požadující údaje.

**Nejde však ještě o úplnou certifikační sadu.** Beta ověřuje především vydávání a prezentaci potvrzení; mnoho požadavků na uživatelské funkce zůstává bez referenčních testů. Tento článek vychází z vydaného tagu, nikoli z průběžně měněného pracovního návrhu, a shrnuje stav k 21. prosinci 2026.

- [Vydání v0.1.0-beta.1 z 17. 12. 2026](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/releases/tag/v0.1.0-beta.1)
- [Čitelná dokumentace této verze](https://conformance.eudi.dev/0.1.0-beta.1/)
- [Změny a rozsah beta verze](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/v0.1.0-beta.1/docs/fcaf/CHANGELOG.md)

## Co FCAF pokrývá

Právním základem je příloha III [prováděcího nařízení (EU) 2024/2981](https://eur-lex.europa.eu/eli/reg_impl/2024/2981/oj) o certifikaci. Odkazuje na funkční požadavky na integritu a základní funkce (2024/2979), protokoly a rozhraní (2024/2982) a vydávání identifikačních údajů a elektronických potvrzení atributů (2024/2977). FCAF převádí jejich požadavky a navázané technické standardy do opakovatelných testovacích případů.

| Druh testů | Vydáno v beta verzi |
|---|---:|
| Peněženka vůči vydavateli atestací – vydávání (WS_AP) | 186 |
| Peněženka vůči spoléhající se straně – prezentace (WS_RP) | 142 |
| Sdílené kontroly JSON, podpisů a šifrování | 11 |
| **Celkem** | **339** |

Podrobnější členění dvou rozhraní:

| Vrstva | Vydávání | Prezentace |
|---|---:|---:|
| Interakce a průběh protokolu | 31 | 38 |
| Struktury zpráv a dat | 125 | 72 |
| Bezpečnostní mechanismy | 27 | 31 |
| Případy užití | 3 | 1 |

Testovaným systémem je peněženka, nikoli samostatně vydavatel či spoléhající se strana. Okolní služby představují kontrolované testovací protějšky. Samostatné kapitoly [uživatelské rozhraní](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/v0.1.0-beta.1/docs/fcaf/suts/wallet_solution/ui/ws_ui.md), [infrastruktura](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/v0.1.0-beta.1/docs/fcaf/suts/wallet_solution/infrastructure/ws_inf.md) a [poskytovatel identifikačních údajů](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/v0.1.0-beta.1/docs/fcaf/suts/wallet_solution/pid_provider/ws_pp.md) neobsahují v tomto tagu vlastní testovací scénáře. To ovšem neznamená, že mezi 339 případy nejsou žádné kontroly uživatelského chování.

Podle poznámek k vydání zůstalo 474 dosud nerevidovaných případů mimo betu. Další tři revidované případy nebyly zařazeny kvůli otevřené otázce registračních certifikátů. Počty popisují stav při vydání, nikoli aktuální počet souborů v živé větvi `submitted`.

## Co již lze testovat očima uživatele

### 1. Přijetí a uložení elektronického dokladu

Uživatel může zahájit vydávání z webové služby prostřednictvím odkazu `eu-eaa-offer://`. Peněženka musí být správně vyvolána; alternativní schéma `haip-vci://` je testováno, pokud jej peněženka podporuje. Testy dále ověřují vydání prostřednictvím [[OID4VCI]], správné zpracování odpovědi a dostupnost přijatého dokladu pro budoucí prezentaci.

- [Vyvolání peněženky pro vydávání](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/v0.1.0-beta.1/docs/fcaf/suts/wallet_solution/attestation_provider/Interaction/Engagement/WS_AP_IA_Engagement_007b.md) a [úspěšné uložení dokladu](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/v0.1.0-beta.1/docs/fcaf/suts/wallet_solution/attestation_provider/Interaction/MainInteraction/WS_AP_IA_MainInteraction_031a.md).
- [Odmítnuté vydání](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/v0.1.0-beta.1/docs/fcaf/suts/wallet_solution/attestation_provider/Interaction/MainInteraction/WS_AP_IA_MainInteraction_031b_UF.md): pokud vydavatel vrátí `credential_request_denied`, peněženka nepřidá nový doklad ani nepokračuje v tomto pokusu; uživatele informuje, je-li to relevantní.
- [Neplatný podpis vydavatele](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/v0.1.0-beta.1/docs/fcaf/suts/wallet_solution/attestation_provider/SecurityMechanisms/IssuerIntegrity/WS_AP_SM_IssuerIntegrity_002a.md) a [neplatný certifikační řetězec](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/v0.1.0-beta.1/docs/fcaf/suts/wallet_solution/attestation_provider/SecurityMechanisms/IssuerIntegrity/WS_AP_SM_IssuerIntegrity_004.md): doklad se nesmí zpřístupnit k použití.

Velká část testů ověřuje ochranu, kterou uživatel na obrazovce nevidí: validaci formátu, důvěryhodnost vydavatele, atestaci klíče ([[KA]]), čerstvou nonce, kontrolu metadat a kryptografickou vazbu dokladu na peněženku. Nejde pouze o to, zda se v seznamu objeví nová karta.

### 2. Zobrazení obsahu dokladu, jazyk a přístupnost

Překvapivě mnoho uživatelsky viditelných kontrol je zařazeno ve vrstvě *Message Structure* na straně vydávání, protože vycházejí z metadat typu [[SD-JWT-VC]]. Nejde o předepsaný vzhled aplikace, nýbrž o správnou interpretaci údajů, které vydavatel poskytl.

| Co může uživatel pozorovat | Příklady testů |
|---|---|
| Název dokladu a názvy atributů ve vhodném jazyce | [050](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/v0.1.0-beta.1/docs/fcaf/suts/wallet_solution/attestation_provider/MessageStructure/Metadata/WS_AP_MS_Metadata_050.md), [070](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/v0.1.0-beta.1/docs/fcaf/suts/wallet_solution/attestation_provider/MessageStructure/Metadata/WS_AP_MS_Metadata_070.md), [076](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/v0.1.0-beta.1/docs/fcaf/suts/wallet_solution/attestation_provider/MessageStructure/Metadata/WS_AP_MS_Metadata_076.md) |
| Popis atributu či typu dokladu v jazyce uživatele, pokud jej peněženka zobrazuje | [080](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/v0.1.0-beta.1/docs/fcaf/suts/wallet_solution/attestation_provider/MessageStructure/Metadata/WS_AP_MS_Metadata_080.md), [087](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/v0.1.0-beta.1/docs/fcaf/suts/wallet_solution/attestation_provider/MessageStructure/Metadata/WS_AP_MS_Metadata_087.md) |
| Odpovídající logo, pozadí a barvy dle metadat | [051](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/v0.1.0-beta.1/docs/fcaf/suts/wallet_solution/attestation_provider/MessageStructure/Metadata/WS_AP_MS_Metadata_051.md) až [054](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/v0.1.0-beta.1/docs/fcaf/suts/wallet_solution/attestation_provider/MessageStructure/Metadata/WS_AP_MS_Metadata_054.md) |
| SVG šablona odpovídající jazyku, orientaci displeje, tmavému režimu a kontrastu | [044a](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/v0.1.0-beta.1/docs/fcaf/suts/wallet_solution/attestation_provider/MessageStructure/Metadata/WS_AP_MS_Metadata_044a.md), [058](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/v0.1.0-beta.1/docs/fcaf/suts/wallet_solution/attestation_provider/MessageStructure/Metadata/WS_AP_MS_Metadata_058.md), [059](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/v0.1.0-beta.1/docs/fcaf/suts/wallet_solution/attestation_provider/MessageStructure/Metadata/WS_AP_MS_Metadata_059.md), [061](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/v0.1.0-beta.1/docs/fcaf/suts/wallet_solution/attestation_provider/MessageStructure/Metadata/WS_AP_MS_Metadata_061.md), [063](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/v0.1.0-beta.1/docs/fcaf/suts/wallet_solution/attestation_provider/MessageStructure/Metadata/WS_AP_MS_Metadata_063.md) |
| Správná interpretace zděděných metadat a přepsaných názvů | [068](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/v0.1.0-beta.1/docs/fcaf/suts/wallet_solution/attestation_provider/MessageStructure/Metadata/WS_AP_MS_Metadata_068.md), [069](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/v0.1.0-beta.1/docs/fcaf/suts/wallet_solution/attestation_provider/MessageStructure/Metadata/WS_AP_MS_Metadata_069.md), [099](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/v0.1.0-beta.1/docs/fcaf/suts/wallet_solution/attestation_provider/MessageStructure/Metadata/WS_AP_MS_Metadata_099.md) |
| Chybějící atribut nebo speciální znaky v šabloně; bezpečné vykreslování | [065a](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/v0.1.0-beta.1/docs/fcaf/suts/wallet_solution/attestation_provider/MessageStructure/Metadata/WS_AP_MS_Metadata_065a.md), [066](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/v0.1.0-beta.1/docs/fcaf/suts/wallet_solution/attestation_provider/MessageStructure/Metadata/WS_AP_MS_Metadata_066.md), [067](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/v0.1.0-beta.1/docs/fcaf/suts/wallet_solution/attestation_provider/MessageStructure/Metadata/WS_AP_MS_Metadata_067.md) |

U většiny těchto testů je podmínkou deklarovaná podpora konkrétního mechanismu vykreslování nebo načítání metadat. Beta například **neříká, že každý dodavatel musí podporovat SVG šablony**. Pokud je ale používá, má je zpracovat správně. Samostatný povinný test [WS_RP_UC_Presentation_006](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/v0.1.0-beta.1/docs/fcaf/suts/wallet_solution/relying_party/UseCases/Presentation/WS_RP_UC_Presentation_006.md) kontroluje, že mimořádně dlouhé texty a speciální znaky v dokladu nerozbijí rozhraní ani nejsou interpretovány jako značkovací jazyk.

### 3. Prokázání totožnosti nebo atributu vůči službě

Pro vzdálenou prezentaci přes [[OID4VP]] beta obsahuje vyvolání aplikace z webu pomocí odkazu `eu-eaap://` i prostřednictvím W3C Digital Credentials API (nebo rovnocenného platformního rozhraní). Uživatelskému agentu se má nabídnout zahájení interakce a peněženka se má vyvolat.

- [Vyvolání přes odkaz](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/v0.1.0-beta.1/docs/fcaf/suts/wallet_solution/relying_party/Interaction/Engagement/WS_RP_IA_Engagement_001b.md) a [vyvolání přes API](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/v0.1.0-beta.1/docs/fcaf/suts/wallet_solution/relying_party/Interaction/Engagement/WS_RP_IA_Engagement_002.md).
- [Šifrovaná odpověď přes API](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/v0.1.0-beta.1/docs/fcaf/suts/wallet_solution/relying_party/Interaction/ProtocolFlow/WS_RP_IA_ProtocolFlow_003a.md) oproti [odmítnutí nepřípustného režimu odpovědi](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/v0.1.0-beta.1/docs/fcaf/suts/wallet_solution/relying_party/Interaction/ProtocolFlow/WS_RP_IA_ProtocolFlow_003b_UF.md).
- [Návrat do služby po úspěšné prezentaci na stejném zařízení](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/v0.1.0-beta.1/docs/fcaf/suts/wallet_solution/relying_party/Interaction/MainInteraction/WS_RP_IA_MainInteraction_067.md); [bez cílové návratové adresy](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/v0.1.0-beta.1/docs/fcaf/suts/wallet_solution/relying_party/Interaction/MainInteraction/WS_RP_IA_MainInteraction_066.md) se nemá uživatel přesměrovat na frontend služby.

Pro osobní předložení dokladu ve formátu ISO mdoc (např. mobilního řidičského průkazu) FCAF [popisuje využití standardizovaných testů ISO/IEC TS 18013-6:2025](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/v0.1.0-beta.1/docs/fcaf/suts/wallet_solution/relying_party/testsuite_isomdoc.md). Pro výběr testů se deklaruje podporovaná kombinace technologií, například QR, NFC či Bluetooth. Testování datového modelu konkrétního dokladu zůstává mimo tento ISO profil. Nejde o tvrzení, že každý z těchto přenosových mechanismů je samostatně povinný.

### 4. Souhlas, ověření uživatele a selektivní sdílení

Z hlediska ochrany soukromí jde o jedny z nejdůležitějších vydaných scénářů.

| Situace | Očekávané chování |
|---|---|
| Uživatel odmítne sdílení | Peněženka zobrazí žádost o souhlas; při odmítnutí odešle chybu nebo ukončí spojení, bez prezentace. [Test 148](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/v0.1.0-beta.1/docs/fcaf/suts/wallet_solution/relying_party/MessageStructure/ProtocolMessages/WS_RP_MS_ProtocolMessages_148.md) |
| Ověření uživatele se nezdaří | Peněženka vyžádá ověření, ale nedokončí předání dokladu. [Test 149](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/v0.1.0-beta.1/docs/fcaf/suts/wallet_solution/relying_party/MessageStructure/ProtocolMessages/WS_RP_MS_ProtocolMessages_149.md) |
| Služba žádá jeden údaj z dokladu | Předá se požadovaný údaj, nikoli ostatní selektivně sdělitelné údaje. [Test SD-JWT](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/v0.1.0-beta.1/docs/fcaf/suts/wallet_solution/relying_party/Interaction/MainInteraction/WS_RP_IA_MainInteraction_012a.md), [test mdoc](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/v0.1.0-beta.1/docs/fcaf/suts/wallet_solution/relying_party/Interaction/MainInteraction/WS_RP_IA_MainInteraction_012b.md) |
| Služba žádá údaj, který doklad neobsahuje | U povinné části požadavku se prezentace neuskuteční; uživatel může být informován, podle situace. [Test 012c](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/v0.1.0-beta.1/docs/fcaf/suts/wallet_solution/relying_party/Interaction/MainInteraction/WS_RP_IA_MainInteraction_012c_UF.md), [test 012d](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/v0.1.0-beta.1/docs/fcaf/suts/wallet_solution/relying_party/Interaction/MainInteraction/WS_RP_IA_MainInteraction_012d_UF.md) |
| Služba žádá více různých dokladů | Odpověď rozlišuje jednotlivé požadované doklady; nepřidává nevyžádané položky. [Test 039](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/v0.1.0-beta.1/docs/fcaf/suts/wallet_solution/relying_party/Interaction/MainInteraction/WS_RP_IA_MainInteraction_039.md) |
| Volitelný doklad chybí | Peněženka může předat vyhovující doklady a chybějící volitelný vynechá. [Test 042](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/v0.1.0-beta.1/docs/fcaf/suts/wallet_solution/relying_party/Interaction/MainInteraction/WS_RP_IA_MainInteraction_042.md) |

Například pro ověření věku je praktickým cílem předat údaj o splnění věkové hranice, nikoli automaticky celé datum narození, pokud jej dané potvrzení umožňuje oddělit. Selektivní sdílení ale není totéž co důkaz, že příjemce obdrží výhradně zvolený údaj: některé technické informace o dokladu jsou součástí formátu vždy. [Test PrivacyMechanisms_001](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/v0.1.0-beta.1/docs/fcaf/suts/wallet_solution/relying_party/SecurityMechanisms/PrivacyMechanisms/WS_RP_SM_PrivacyMechanisms_001.md) proto výslovně ověřuje, že uživatel ještě před odsouhlasením ví, že se kromě požadovaných atributů předá i informace o typu potvrzení (`vct`).

### 5. Kdo požaduje moje údaje?

Peněženka ověřuje podpis požadavku a důvěryhodnost protistrany. Při neplatném podpisu nebo autentizaci spoléhající se strany se například v redirect flow prezentace zastaví; podle případu se neodesílá ani chybová odpověď na nedůvěryhodný endpoint. Viz [RpIntegrity_013b](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/v0.1.0-beta.1/docs/fcaf/suts/wallet_solution/relying_party/SecurityMechanisms/RpIntegrity/WS_RP_SM_RpIntegrity_013b_UF.md).

Beta rovněž obsahuje [pozitivní test platného registračního certifikátu](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/v0.1.0-beta.1/docs/fcaf/suts/wallet_solution/relying_party/SecurityMechanisms/TrustMechanisms/WS_RP_SM_TrustMechanisms_101.md) ([[WRPRC]]). Je však důležité odlišit přijetí platného certifikátu od kompletního ověření všech důvodů odmítnutí nebo varování, například při překročení registrovaného rozsahu oprávnění. Tři případy byly z bety výslovně vyňaty: `WS_RP_SM_TrustMechanisms_101b_UF`, `WS_RP_SM_TrustMechanisms_101c_UF` a `WS_RP_MS_ProtocolMessages_180`. Zůstávají v pracovním návrhu. První dva se týkají varování uživatele při neplatném podpisu registračního certifikátu nebo nesouladu organizace v registračním a přístupovém certifikátu. Třetí řeší umístění registračních informací v podepsaném požadavku přes Digital Credentials API.

Splnění testu kryptografické kontroly tedy ještě není důkazem, že peněženka ve všech variantách zobrazí uživateli srozumitelnou identitu příjemce, účel a registrační rozsah požadavku.

### 6. Autorizace konkrétní transakce

Další část bety ověřuje parametr `transaction_data` v [[OID4VP]]. Pokud peněženka tento mechanismus podporuje, musí dokázat kryptograficky svázat prezentaci dokladu s konkrétními daty transakce ([test 135](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/v0.1.0-beta.1/docs/fcaf/suts/wallet_solution/relying_party/MessageStructure/ProtocolMessages/WS_RP_MS_ProtocolMessages_135.md)). Nepodporovaný typ, chybějící povinný parametr, nesprávná hodnota nebo odkaz na nedostupný doklad mají vést k odmítnutí ([136](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/v0.1.0-beta.1/docs/fcaf/suts/wallet_solution/relying_party/MessageStructure/ProtocolMessages/WS_RP_MS_ProtocolMessages_136.md), [157](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/v0.1.0-beta.1/docs/fcaf/suts/wallet_solution/relying_party/MessageStructure/ProtocolMessages/WS_RP_MS_ProtocolMessages_157.md), [159](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/v0.1.0-beta.1/docs/fcaf/suts/wallet_solution/relying_party/MessageStructure/ProtocolMessages/WS_RP_MS_ProtocolMessages_159.md)). Peněženka bez podpory tohoto parametru má při jeho použití odmítnout prezentaci ([221](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/v0.1.0-beta.1/docs/fcaf/suts/wallet_solution/relying_party/MessageStructure/ProtocolMessages/WS_RP_MS_ProtocolMessages_221.md)).

Praktickým příkladem může být autorizace platby či jiné operace, pokud existuje odpovídající typ transakčních dat. Tato sada však není kompletním testem uživatelského potvrzení všech obchodních parametrů ani náhradou testů kvalifikovaného elektronického podpisu. Kryptografická vazba na transakční data sama o sobě neznamená kvalifikovaný podpis.

## Co zatím chybí ve vydané certifikační sadě

Srovnáme-li rozsah bety s čl. 5a [[eIDAS]] a s [konsolidovaným prováděcím nařízením 2024/2979](https://eur-lex.europa.eu/legal-content/CS/TXT/?uri=CELEX:02024R2979-20260811), je zřejmé, že řada důležitých uživatelských funkcí ještě nemá vlastní ucelenou sadu testů v této verzi. Následující tabulka je autorské posouzení pokrytí vydaného tagu, nikoli oficiální úplná gap analýza FCAF.

| Uživatelská funkce | Stav v beta verzi |
|---|---|
| První instalace, aktivace, ztotožnění a vydání prvotního [[PID]] | Testy většinou předpokládají již zřízenou peněženku s platným [[PID]]. Chybí samostatný onboarding end-to-end. |
| Správa dokladů – seznam, detail, odstranění a životní cyklus | Uložení a vybrané vlastnosti prezentace/zobrazení jsou testovány. Kompletní správa dokladů nikoli. |
| Přehled historie transakcí a export záznamů | Bez vlastních komplexních scénářů (čl. 9 nařízení 2024/2979). |
| Žádost příjemci o výmaz osobních údajů, hlášení podezřelého požadavku dozorovému orgánu | Bez vlastních scénářů v betě (čl. 5a odst. 4 písm. d) [[eIDAS]]). |
| Kvalifikovaný elektronický podpis nebo pečeť | Bez ucelených scénářů pro získání certifikátu, podepsání dokumentu a zobrazení výsledku (čl. 11–12 nařízení 2024/2979). |
| Přímá interakce dvou peněženek | Bez samostatné sady scénářů pro autentizaci jiné peněženky a bezpečnou výměnu údajů dle čl. 5a odst. 4 písm. c) [[eIDAS]]; tím není míněn přenos nepřenositelných klíčů nebo dokladů. |
| Pseudonymy vůči jednotlivým službám | Bez vlastních scénářů (čl. 14 nařízení 2024/2979). |
| Export a přenositelnost dat při změně peněženky | Bez uceleného testu; přenositelnost má právní i kryptografické limity, zejména u kritických aktiv (čl. 13). |
| Zneplatnění peněženky, ztráta telefonu a obnova | Nejde o pokrytý samostatný end-to-end životní cyklus; obnova není automaticky totéž jako přenos soukromých klíčů. |
| Zásady sdílení vložené v potvrzení | Selektivní sdílení a některé typy validace ano, ucelené testy vyhodnocení embedded disclosure policies a informování uživatele nikoli (čl. 10). |
| Přístupnost a celková použitelnost aplikace | Vybrané testy lokalizace, kontrastu a vykreslení dokladů; nikoli celková evaluace uživatelského rozhraní, asistivních technologií a použitelnosti. |

[Deklarace výchozí konfigurace](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/v0.1.0-beta.1/docs/fcaf/defaults.md) je v tomto ohledu výmluvná: aplikace je již nainstalována, personalizována, má nastavené místní ověřování uživatele, dostupné kryptografické prostředky a platný [[PID]]. Úspěšné absolvování testů nad touto výchozí konfigurací neprokazuje, že zřízení této konfigurace funguje správně.

Chybějící scénáře v betě žádný závazný požadavek neruší. V českém kontextu viz také [rozbor národního certifikačního schématu EUDIW-CZ 1.2](/clanky/narodni-certifikacni-schema-eudiw-cr): při neúplném pokrytí FCAF musí být doplněny odpovídající testy přímo podle právních požadavků a zdokumentována jejich návaznost.

## Certifikační testy versus testy referenční aplikace

V organizaci EUDI Wallet existuje rovněž [repozitář eudi-doc-testing-application](https://github.com/eu-digital-identity-wallet/eudi-doc-testing-application). Obsahuje manuální a automatizované end-to-end testy Android/iOS referenční aplikace v Gherkinu. Mezi [funkčními scénáři](https://github.com/eu-digital-identity-wallet/eudi-doc-testing-application/tree/main/src/test/resources/features) jsou například historie transakcí, žádost o výmaz údajů, hlášení podezřelé transakce, opětovné vydávání, revokace potvrzení, vzdálené podepisování, prezentace přes Digital Credentials API nebo zpracování transakčních dat.

Tyto testy jsou užitečnou inspirací pro další uživatelské akceptační testy (a obsahují konkrétnější kroky v referenční aplikaci). **Nelze je však automaticky vydávat za normativní certifikační scénáře FCAF**, ani z jejich existence odvodit úspěšné provedení testů nebo certifikaci referenční aplikace.

## Co si z toho odnést pro implementaci a akceptaci peněženky

FCAF je katalog testovatelných podmínek, kroků, vstupů a očekávaných výsledků. Nepředepisuje konkrétní automatizační nástroj ani neposkytuje hotovou spustitelnou testovací sadu. Před testováním dodavatel vyplňuje [Implementation Conformance Statement (ICS)](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/v0.1.0-beta.1/docs/fcaf/ics.md), tedy deklaraci podporovaných formátů, profilů a technologií. Podle ní se vyberou relevantní případy. Povinný scénář pro podporovanou volitelnou technologii není totéž jako povinnost implementovat samotnou technologii.

Pro produktový tým nebo zadavatele bych doporučil vést dvě propojené matice:

1. **Funkční shoda** – identifikátor testu FCAF a verze sady, ustanovení předpisu či standardu, aplikovatelný profil, testovací data, skutečný výsledek a důkaz.
2. **Uživatelská akceptace** – kompletní cesta uživatele (zřízení, získání dokladu, jeho zobrazení, sdílení nebo odmítnutí, historie, podpis, ztráta zařízení), včetně chybových stavů a chování na podporovaných platformách. U každého kroku uvést pokrytí FCAF nebo zdůvodnění doplňkového testu.

Právě negativní scénáře jsou podstatné: peněženka nesmí při chybě autentizace, neplatném požadavku či odmítnutí souhlasu předat chráněná data. Nestačí demonstrovat bezchybný průchod jedním vybraným případem.

**Závěr:** První beta představuje konkrétní krok k interoperabilní a ověřitelné peněžence, nikoli důkaz úplné certifikovatelnosti. Už nyní poskytuje hodnotné testy pro základní životní situaci „získám doklad a bezpečně jej prokážu“. Aby bylo možné posoudit celý produkt z hlediska uživatele, musí se k ní přidat scénáře pro zbývající zákonné funkce. Podle [verzovacího modelu FCAF](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/site/README.md#versioning-and-maturity) je první úplná sada pro certifikační použití cílem verze 1.0.0; beta má jen dílčí pokrytí a ještě neprošla validačním pilotem.

## Zdroje

- [FCAF – první beta, metodika, scénáře, výchozí konfigurace a ICS](https://conformance.eudi.dev/0.1.0-beta.1/)
- [FCAF – repozitář a poznámky k vydání](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/releases/tag/v0.1.0-beta.1)
- [FCAF – pracovní větev submitted](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/tree/submitted)
- [FCAF – metodika a způsob použití](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/blob/v0.1.0-beta.1/docs/fcaf/using-fcaf.md)
- [Nařízení (EU) 2024/1183 – čl. 5a rámce evropské digitální identity](https://eur-lex.europa.eu/eli/reg/2024/1183/oj)
- [Prováděcí nařízení (EU) 2024/2981 – certifikace](https://eur-lex.europa.eu/eli/reg_impl/2024/2981/oj)
- [Konsolidované prováděcí nařízení (EU) 2024/2979 – integrita a základní funkce](https://eur-lex.europa.eu/legal-content/CS/TXT/?uri=CELEX:02024R2979-20260811)
- [Prováděcí nařízení (EU) 2024/2982 – protokoly a rozhraní](https://eur-lex.europa.eu/eli/reg_impl/2024/2982/oj)
- [Prováděcí nařízení (EU) 2024/2977 – identifikační údaje a potvrzení atributů](https://eur-lex.europa.eu/eli/reg_impl/2024/2977/oj)
- [End-to-end testy referenčních aplikací](https://github.com/eu-digital-identity-wallet/eudi-doc-testing-application)
