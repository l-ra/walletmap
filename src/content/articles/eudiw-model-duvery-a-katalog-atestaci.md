---
title: "Odkud EUDI Wallet bere důvěru: trust anchors, ověřování atestací a katalog schémat"
description: "Jak peněženka, vydavatel a ověřovatel získávají důvěryhodné klíče, co skutečně ověřují u PID a EAA, proč přístupový certifikát nestačí k ověření atestace a jak má fungovat evropský katalog atestačních schémat podle TS11."
pubDate: 2026-12-30
tags: [eudiw, eidas, arf, trust, lote, pid, eaa, qeaa, pub-eaa, oid4vci, oid4vp, ts11]
draft: false
---

Když evropská peněženka digitální identity ([[EUDIW]]) obdrží elektronické potvrzení atributů, nestačí zjistit, že jeho digitální podpis je matematicky správný. Potřebuje vědět, zda veřejný klíč patří důvěryhodnému vydavateli a k jakému účelu je tento klíč důvěryhodný. Stejné otázky řeší i ověřovatel, kterému uživatel své potvrzení předloží.

Tento článek odpovídá na několik praktických otázek:

- Odkud peněženka, vydavatel a ověřovatel získávají trust anchors (kotvy důvěry)? Kdo garantuje důvěryhodnost samotných seznamů?
- Co přesně ověřují při vydání a prezentaci konkrétního potvrzení? Liší se posouzení kvalifikovaných a nekvalifikovaných atestací?
- Kde v metadatech vydavatele je definován zdroj důvěry pro podpis atestace? Jak se liší ověření vydavatele od ověření jeho potvrzení?
- Jak má fungovat katalog atestačních schémat podle Technical Specification 11 (TS11), kdo jej musí zřídit a jak se do něj zapisuje?
- Za jakých podmínek Evropská komise schéma přijme a znamená registrace automatickou důvěru všech peněženek a ověřovatelů?
- Jak daleko je s implementací těchto mechanismů referenční řešení?

Vycházíme z [Architecture and Reference Framework (ARF) 3.0.0](https://github.com/eu-digital-identity-wallet/eudi-doc-architecture-and-reference-framework/releases/tag/v3.0.0), souvisejících technických specifikací, prováděcích nařízení včetně novelizací z roku 2026 a dokumentace referenční implementace. **Stav rešerše k 30. prosinci 2026.** ARF, legislativa a vývojová implementace nejsou totéž; zejména u registrací a katalogů rozlišujeme cílové požadavky od aktuální dostupnosti služeb.

## 1. Důvěra není jedna kontrola

Ekosystém nemá jednu univerzální kořenovou certifikační autoritu, které by automaticky důvěřovaly všechny jeho komponenty pro všechny účely. Rozlišuje několik nezávislých otázek:

| Otázka | Co se ověřuje |
|---|---|
| Kdo se mnou komunikuje? | Identita vydavatele nebo ověřovatele, autenticita protokolové komunikace |
| Co má subjekt registrováno? | Role, typy vydávaných potvrzení, účel a rozsah požadovaných údajů |
| Kdo skutečně podepsal potvrzení? | Podpis a certifikační cesta ke kotvě důvěry použitelné pro příslušnou kategorii atestace |
| Je potvrzení stále platné? | Časová platnost, stav vydavatele, certifikátů a samotného potvrzení |
| Předkládá je správný držitel? | Kryptografická vazba na klíč držitele a případné další ověření osoby |
| Stačí potvrzení pro konkrétní službu? | Doménový rulebook, očekávaný typ, právní kategorie a akceptační politika |

Důvěra v identitu poskytovatele sama o sobě nezaručuje důvěru v jakékoli jeho tvrzení. A platný podpis není důkazem aktuální věcné správnosti údaje nezávisle na tom, jak jej vydavatel zjistil.

## 2. Zdroje trust anchorů

Kotva důvěry je nezávisle důvěryhodný veřejný klíč s příslušnými identifikačními údaji a kontextem použití. Podle profilu může jít o certifikát certifikační autority, případně o přímo důvěryhodný koncový podpisový certifikát.

V architektuře evropské peněženky jsou zdroje rozděleny podle role a účelu:

| Co ověřujeme | Zdroje kotvy důvěry podle ARF |
|---|---|
| Podpis identifikačních údajů – [[PID]] | [[LoTE]] poskytovatelů identifikačních údajů |
| Podpis kvalifikovaného potvrzení – [[QEAA]] | Národní Trusted Lists podle čl. 22 nařízení [[eIDAS]], dostupné prostřednictvím evropské LoTL |
| Podpis potvrzení veřejného sektoru – [[PuB-EAA]] | [[LoTE]] příslušných poskytovatelů; příslušný profil stanovuje rovněž požadavky na kvalifikovanou pečeť či podpis |
| Podpis nekvalifikovaného [[EAA]] | Doménový model důvěry podle Attestation Rulebooku; například sektorový seznam, soukromá infrastruktura veřejných klíčů nebo předem získaný důvěryhodný certifikát |
| Atestace instance peněženky ([[WIA]]) a klíčů ([[KA]]) | [[LoTE]] poskytovatelů peněženek |
| Autentizace vydavatele nebo ověřovatele | [[LoTE]] autorit vydávajících přístupové certifikáty ([[WRPAC]]) |
| Ověření registračního certifikátu | [[LoTE]] poskytovatelů registračních certifikátů ([[WRPRC]]) |
| Podpis informací o stavu potvrzení či atestace peněženky | Příslušná důvěryhodná služba pro stav/revokaci; její kotva může být odlišná od klíče pro vydávání |

Rozdělení vychází z [kapitoly 6 ARF – Trust Model](https://github.com/eu-digital-identity-wallet/eudi-doc-architecture-and-reference-framework/blob/v3.0.0/docs/main/06-trust-model.md), zejména oddílů 6.2–6.4 a 6.6, a z Topic 31 v [katalogu požadavků ARF](https://github.com/eu-digital-identity-wallet/eudi-doc-architecture-and-reference-framework/blob/main/docs/annexes/annex-2/annex-2.03-high-level-requirements-by-category.md).

### Trusted List, LoTL a seznamy důvěryhodných subjektů

Evropská komise není univerzální vystavující certifikační autoritou. Zajišťuje důvěryhodnou publikaci informací, které jí oznamují členské státy.

- **Trusted List (ETSI TS 119 612)** popisuje služby vytvářející důvěru, jejich certifikáty, stav a historii stavu. Komise publikuje evropský seznam odkazů na národní seznamy, List of Trusted Lists (LoTL).
- **[[LoTE]] (ETSI TS 119 602)** je obecnější datový model seznamů důvěryhodných subjektů a služeb. Evropský ekosystém jej používá pro seznamy poskytovatelů identifikačních údajů, peněženek, přístupových a registračních certifikátů a potvrzení veřejného sektoru. Stejnou techniku lze použít i v samostatných doménách.
- Záznam v seznamu není jen veřejný klíč. Důležité jsou také identita poskytovatele, druh služby a její stav. Klíč důvěryhodný pro jeden účel nemusí být přijatelný pro jiný.

Jak ale ověřit samotný seznam, pokud právě on dodává kořenové certifikáty? Počáteční důvěru v jeho podpisový klíč je nutné získat nezávislou cestou. ARF Topic 31, požadavek `AS-MS-31-027` (dříve `TLPub_07`), předpokládá zveřejnění kotev pro ověření podpisu seznamů v Úředním věstníku EU. Článek 5 [nařízení 2024/2980](https://eur-lex.europa.eu/eli/reg_impl/2024/2980/oj) stanovuje publikaci adres seznamů, certifikátů pro jejich ověření a mechanismů kontroly změn.

Praktické zdroje:

- [Evropská LoTL ve formátu XML](https://ec.europa.eu/tools/lotl/eu-lotl.xml) a [eIDAS Trusted List Browser](https://eidas.ec.europa.eu/efda/trust-services/browse/eidas/tls/);
- [ETSI TS 119 602 V1.1.1](https://www.etsi.org/deliver/etsi_TS/119600_119699/119602/01.01.01_60/ts_119602v010101p.pdf);
- [referenční Trusted List Service](https://docs.eudi.dev/latest/build/supporting-ecosystem-services/trusted-list-service/).

Peněženka a ověřovatel musí důvěru spravovat průběžně: načítat aktuální autentizované seznamy, zohledňovat jejich stav a aktualizace, doplňovat nové kotvy a vyřazovat neplatné. Nemusí přitom při každé transakci kontaktovat Komisi; lze pracovat s důvěryhodnou, dostatečně aktuální lokální kopií. Stav seznamu, revokace certifikátu a revokace konkrétního potvrzení jsou tři různé kontroly.

## 3. Co ověřuje peněženka při vydávání

Při vydávání prostřednictvím [[OID4VCI]] se uplatňují tři odlišné kryptografické vztahy.

### Autentizace vydavatele

Peněženka ověří podepsaná metadata Credential Issuera. Podpis je podle profilu vytvářen privátním klíčem odpovídajícím jeho přístupovému certifikátu ([[WRPAC]]). Peněženka ověřuje podpis, certifikační cestu vůči příslušnému seznamu autorit, platnost a revokační informace a vazbu na očekávaného vydavatele.

Samotné HTTPS nenahrazuje autentizaci podle evropského trust modelu.

### Registrovaná role a rozsah

V cílovém modelu ARF peněženka ověřuje také registrační certifikát ([[WRPRC]]). Z něj zjišťuje mimo jiné kategorii a registrované typy vydávaných potvrzení. Musí posoudit autenticitu, stav a shodu identity a identifikátoru služby s přístupovým certifikátem. Pokud zjistí nesoulad v kategorii nebo registrovaném typu, ARF předpokládá zastavení vydávání.

Registrační údaj je důkazem toho, co bylo registrováno, nikoli náhradou věcné kontroly všech oprávnění poskytovatele podle odvětvových předpisů. Uplatní se registrační pravidla [nařízení 2025/848](https://eur-lex.europa.eu/eli/reg_impl/2025/848/oj) ve znění [2026/1730](https://eur-lex.europa.eu/eli/reg_impl/2026/1730/oj).

**Přechodné období:** podle novelizace [2026/1731](https://eur-lex.europa.eu/eli/reg_impl/2026/1731/oj) se čl. 3 odst. 4 nařízení 2024/2982, který stanoví povinnost autentizovat a validovat registrační certifikát, použije od 11. srpna 2028. Cílovou architekturu nelze automaticky ztotožňovat s požadavky, které již musí každá implementace splňovat.

### Ověření přijatého potvrzení

Peněženka následně kontroluje podpis vydané atestace, její integritu, typ, časovou platnost a případnou vazbu na vlastní klíč. Pro kategorie se společným evropským modelem důvěry používá odpovídající seznam poskytovatelů.

U nekvalifikovaných potvrzení ARF připouští, že peněženka nemusí mít k dispozici všechny doménové kotvy důvěry. Důvěryhodně autentizovaný issuer tedy může dodat potvrzení, jehož podpisovou důvěru peněženka neumí plně posoudit; to není totéž jako potvrzení s ověřeným vydavatelem.

V opačném směru vydavatel ověřuje atestace instance peněženky a případně vlastností jejích klíčů ([[WIA]], [[KA]]) vůči seznamu poskytovatelů peněženek. Nemusí vždy nezávisle vyhodnocovat platformové kořenové certifikáty: důvěra ve vlastnosti chráněných klíčů se přenáší přes důvěryhodného Wallet Providera. Konkrétní povinnosti závisí na typu vydávaných údajů, bezpečnostním profilu a platných předpisech, zejména [2024/2979 v konsolidovaném znění](https://eur-lex.europa.eu/eli/reg_impl/2024/2979/2026-08-11).

## 4. Co ověřuje peněženka a ověřovatel při prezentaci

Při [[OID4VP]] nebo kontaktní prezentaci mdoc peněženka nejprve autentizuje žadatele o údaje, ověří příslušný certifikát a v cílovém modelu také registraci požadovaného rozsahu údajů a účelu jejich použití. Vyhodnocuje případnou politiku sdílení a informuje uživatele. Uživatel schvaluje poskytnutí údajů. Při překročení registrovaného rozsahu je třeba rozlišovat povinnost varovat, politiku peněženky a právní povinnosti žadatele; samotné schválení uživatele nadbytečný požadavek nelegalizuje.

Ověřovatel pak nezávisle posuzuje prezentované potvrzení.

| Kontrola | Podklad k ověření |
|---|---|
| Formát a typ | `vct` u [[SD-JWT-VC]], `docType` u mdoc a očekávaná kategorie |
| Podpis a autenticita vydavatele | [[JWS]] nebo COSE, podpisový certifikát, řetězec a nezávislý trust anchor |
| Integrita sdílených atributů | Podepsané hashe, disclosures nebo Mobile Security Object |
| Časová platnost a stav | Údaje o platnosti, stavové seznamy a další mechanismy podle profilu |
| Stav certifikátů | Certifikační politika, CRL, OCSP, údaje v seznamu důvěry |
| Vazba na držitele | Doklad držení privátního klíče, pokud je potvrzení vázané na klíč |
| Ochrana proti opakování prezentace | Nonce, audience nebo session transcript podle formátu a protokolu |
| Věcná akceptace | Doménový rulebook, právní kategorie, účel a politika ověřující služby |

U formátu [[SD-JWT-VC]] lze kryptografickou vazbu na klíč při prezentaci prokazovat prostřednictvím Key Binding JWT. U mdoc se uplatní Device Authentication a Session Transcript. Vazba na klíč je povinná u identifikačních údajů a mdoc; u jiných atestací záleží na formátu a profilu.

Ověřovatel nemusí při každé běžné prezentaci přímo ověřovat znovu všechny atestace peněženky a klíčů; u potvrzení vázaných na klíč může využít důvěru v proces vydávání a ověřit aktuální důkaz držení tohoto klíče.

Podrobnosti: ARF, oddíly 6.6.2 a 6.6.3, a [OpenID4VC High Assurance Interoperability Profile 1.0](https://openid.net/specs/openid4vc-high-assurance-interoperability-profile-1_0-final.html).

## 5. Proč jsou nekvalifikovaná potvrzení jiná

Pro nekvalifikované [[EAA]] neexistuje univerzální seznam podpisových kotev všech vydavatelů, které by Komise na základě jejich registrace automaticky publikovala. ARF § 6.3.2.4 a Topic 12 (`EW-DM-12-030`, dříve `ARB_26`) doporučují, aby příslušný rulebook popsal způsob, jak má ověřovatel důvěryhodně získat podpisové kotvy používaných vydavatelů.

Příkladem může být oborová databáze důvěryhodných vydavatelů profesních osvědčení nebo vlastní seznam podle ETSI TS 119 602. Jeden přístupový certifikát identifikuje vydavatele vůči peněžence, zatímco samostatný klíč pro podpis potvrzení je důvěryhodný v konkrétním oboru. Vydavatel může mít více různých podpisových klíčů a poskytovat více typů potvrzení.

Ani použití kvalifikované elektronické pečeti společnosti pro podpis běžného potvrzení samo o sobě z tohoto potvrzení nevytvoří [[QEAA]]. Kvalifikovaný status služby vydávání potvrzení atributů a status služby vydávání kvalifikovaných certifikátů pro elektronické pečetě jsou odlišné. Platná pečeť rovněž sama nedokládá doménovou kompetenci vydat konkrétní osvědčení.

Srovnání právních kategorií viz [Základní srovnání nekvalifikovaných a kvalifikovaných potvrzení](/clanky/zakladni-srovnani-eaa-qeaa).

## 6. Je zdroj důvěry pro podpis atestací v metadatech issuera?

**Obecná metadata Credential Issuera podle OpenID4VCI 1.0 nemají univerzální standardní parametr, kterým by issuer peněžence nařídil, odkud má získat důvěryhodnou kořenovou autoritu pro podpis konkrétní atestace.**

Na `/.well-known/openid-credential-issuer` nalezneme informace o vydavateli, endpointy a podporované konfigurace. Zjednodušený ilustrativní výřez podepsaného payloadu:

```json
{
  "credential_issuer": "https://issuer.example.org",
  "credential_endpoint": "https://issuer.example.org/credential",
  "credential_configurations_supported": {
    "professional_certificate": {
      "format": "dc+sd-jwt",
      "vct": "https://example.org/credentials/professional",
      "credential_signing_alg_values_supported": ["ES256"]
    }
  },
  "issuer_info": [
    {
      "format": "registration_cert",
      "data": "<JWT registračního certifikátu>"
    }
  ]
}
```

Podle [ETSI TS 119 472-3, § 4.2](https://www.etsi.org/deliver/etsi_TS/119400_119499/11947203/01.01.01_60/ts_11947203v010101p.pdf) a úprav v nařízení 2026/1731 se přístupový certifikát nachází v hlavičce `x5c` podpisu metadat, registrační certifikát v `issuer_info`. Ani jedno automaticky neprokazuje důvěru v podpisový klíč samotného credentialu. Pole `credential_signing_alg_values_supported` říká, jaké podpisové algoritmy jsou podporovány, nikoli komu důvěřovat.

Vydaná atestace ve formátu [[SD-JWT-VC]] má vlastní podpis. V profilu HAIP obsahuje její hlavička `x5c` podpisový certifikát a případné mezilehlé certifikáty; samotná kotva důvěry se do řetězce tohoto profilu nevkládá. Ověřující subjekt ji musí získat nezávisle. U mdoc se analogicky pracuje s podpisovým certifikátem v `x5chain`. Obecné [[SD-JWT-VC]] navíc podporuje mechanismus rozlišení veřejných klíčů pomocí `/.well-known/jwt-vc-issuer` a `jwks` nebo `jwks_uri`. Získat ověřovací klíč ale není totéž jako prokázat důvěryhodnost vydavatele a jeho oprávnění v ekosystému.

Zdroj: [OpenID4VCI 1.0](https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html), [HAIP 1.0](https://openid.net/specs/openid4vc-high-assurance-interoperability-profile-1_0-final.html) a ARF § 6.6.2.2–3 a 6.6.3.6.

## 7. Jak má pomoci katalog atestačních schémat (TS11)

Právě pro popis typu potvrzení a jeho modelu důvěry existuje [Technical Specification 11 – Interfaces and formats for catalogue of attributes and catalogue of schemes](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/blob/main/docs/technical-specifications/ts11-interfaces-and-formats-for-catalogue-of-attributes-and-catalogue-of-schemes.md).

Katalog obsahuje strojově čitelný popis schématu `SchemaMeta`, který odkazuje na lidsky čitelný Attestation Rulebook. Obsahuje zejména identifikátor schématu, verzi, podporované formáty, odkazy na formátově specifická schémata, požadovanou úroveň bezpečnosti, typ vazby na držitele a model důvěry.

Z hlediska trustu je důležitý parametr `trustedAuthorities` (§ 4.3.1 a § 4.3.3), například:

```json
{
  "trustedAuthorities": [
    {
      "frameworkType": "etsi_tl",
      "value": "https://trust.example.org/issuers.jwt",
      "isLoTE": true
    }
  ]
}
```

Jde o ilustrativní výřez z metadat **schématu**, nikoliv z metadat Credential Issuera. TS11 definuje tyto možnosti:

| `frameworkType` | `value` | Význam |
|---|---|---|
| `aki` | Authority Key Identifier ve formátu base64url | Identifikátor klíče autority; sám o sobě nepřenáší důvěru |
| `etsi_tl` | URI identifikující příslušný seznam | Pokud `isLoTE` je `true`, jde o ETSI TS 119 602; pokud `false`, o ETSI TS 119 612 |
| `openid_federation` | Identifikátor entity | Federovaný model důvěry; TS11 jej připouští pro nekvalifikované typy |

URI v katalogu může pomoci resolveru zdroj identifikovat. **Přítomnost odkazu sama o sobě nenahrazuje ověření autenticity seznamu a počáteční důvěru v jeho podpisový klíč.** Při nasazení je také třeba brát v úvahu, že formulace TS11 o seznamech pro jednotlivé kategorie jsou starší než detailní rozdělení v ARF 3.0.0 a souvisejících novelizacích.

Logické propojení může vypadat takto:

```text
Typ atestace (vct / docType)
        |
        v
SchemaMeta + Attestation Rulebook
        |
        v
trustedAuthorities / doménová validační politika
        |
        v
Důvěryhodný seznam nebo jiný zdroj kotev
        |
        v
Validace podpisu konkrétní atestace
```

Nejde o univerzální povinnost při každém ověření dynamicky volat katalog. Vydavatel, peněženka a ověřovatel mohou potřebné údaje předem získat, nakonfigurovat a aktualizovat.

Související funkcí je `trusted_authorities` v dotazu DCQL podle [OpenID4VP 1.0, § 6.1.1](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html). Umožňuje ověřovateli omezit výběr potvrzení podle identifikátoru autority nebo trust frameworku. Jde o kritérium výběru, nikoliv náhradu kryptografického ověření výsledné prezentace.

## 8. Musí katalogy vzniknout a bude registrace povinná?

Ano, jejich zřízení je povinností Evropské komise podle [prováděcího nařízení (EU) 2025/1569 v konsolidovaném znění](https://eur-lex.europa.eu/legal-content/CS/ALL/?uri=CELEX%3A02025R1569-20260811).

| Katalog | Právní základ | Účel |
|---|---|---|
| Katalog atributů | čl. 7 | Jednoznačné identifikátory atributů, jejich význam, datové typy a podklady pro zjištění autentického zdroje |
| Katalog schémat pro potvrzování atributů | čl. 8 | Typy potvrzení, jejich datová schémata, pravidla vydávání a používání, model důvěry a revokace |

Komise zajistí bezplatnou veřejnou dostupnost katalogů bez předchozí autentizace, zabezpečený přístup, strojově i lidsky čitelný formát, vyhledávání a integritu a autenticitu publikovaných informací, včetně elektronické pečeti Komise. Členské státy obecně nemají podle článku 8 povinnost budovat další samostatný národní katalog schémat.

Povinnost katalog **zřídit** neznamená povinnost každé schéma **zaregistrovat**. ARF připouští dobrovolnou registraci kvalifikovaných potvrzení a potvrzení veřejného sektoru i nekvalifikovaných typů. TS11 registraci doporučuje. Samotné zařazení schématu nevytváří automatickou povinnost ověřovatele akceptovat daný typ v libovolné službě ani záruku přeshraničního právního uznání.

Pro peněženku je však tato informace podstatná: ARF požadavek `AS-AP-10-060` (dříve `ISSU_33b`) požaduje podporu potvrzení odpovídajících registrovaným schématům, pokud používají formát a vydávací protokol podporovaný podle příslušných prováděcích nařízení. Technická podpora se nesmí zaměnit s automatickým přijetím tvrzení nebo vytvořením důvěry v libovolného jeho vydavatele.

## 9. Jak se bude zapisovat do katalogu a podle čeho Komise rozhoduje?

Článek 8 odstavce 2–5 nařízení 2025/1569 předpokládá formální proces:

1. Vlastník schématu připraví žádost včetně rulebooku a souvisejících popisů.
2. Žádost je podána prostřednictvím zabezpečeného systému Komise. Musí být opatřena kvalifikovaným elektronickým podpisem či pečetí nebo zaručeným podpisem či pečetí založenou na kvalifikovaném certifikátu.
3. Komise posoudí žádost, přihlédne k případnému stanovisku Cooperation Group a zkontroluje zákonné náležitosti.
4. Pokud Komise schéma zařadí, publikuje jeho popis; technická specifikace TS11 pro registrovaná schémata předpokládá jednoznačné identifikátory URI.

Žádost musí zahrnovat alespoň:

- jedinečný název schématu, identifikaci a kontaktní údaje vlastníka, verzi a stav;
- případné právní předpisy, standardy a pravidla pro vydávání, validaci a používání;
- formáty potvrzení, jmenné prostory, identifikátory atributů, sémantiku a datové typy;
- popis trust modelu, governance a revokace;
- požadavky na vydavatele a zdroje údajů;
- informaci o právní kategorii potvrzení podle čl. 8 odst. 3 písm. i).

Článek 8 odst. 4 navíc vyžaduje, aby všechny atributy v navrženém schématu byly identifikovatelné prostřednictvím jedinečných identifikátorů. Mohou být definovány v katalogu atributů nebo obdobně přímo v rámci schématu. Pro jednotlivé formáty se dodávají schémata popsaná v TS11 § 4.3.4. Vlastník schématu nemusí být jediným vydavatelem potvrzení podle daného schématu.

### Hodnoticí kritéria nejsou detailní

Komise má při hodnocení posuzovat přínos schématu k interoperabilitě a ke společnému základu pro bezpečnou elektronickou interakci respektující soukromí mezi občany, podniky a veřejnou správou. Zohlední rovněž odvětvové předpisy, pokud jsou relevantní.

Samotný článek 8 neurčuje například minimální počet vydavatelů, uživatelů nebo států, nutnost schválení členským státem, lhůtu rozhodnutí ani bodový práh. Formulace odstavce 5 ponechává Komisi rozhodnutí, zda schéma po posouzení zařadí. Dokonalá formální příprava proto sama o sobě nezakládá automatický nárok na registraci.

Žádost může podat vlastník schématu; ustanovení tuto roli výslovně neomezuje na veřejný sektor. ARF a TS11 počítají i s nekvalifikovanými potvrzeními. Přesto je potřeba upozornit na nesoulad rozsahu: nařízení 2025/1569 se zaměřuje na kvalifikovaná potvrzení a potvrzení veřejného sektoru a čl. 8 odst. 3 písm. i) výslovně popisuje tyto dvě kategorie. Podrobné podmínky praktického přijímání čistě nekvalifikovaných schémat proto nelze z tohoto ustanovení jednoduše dovodit.

Například obecné interoperabilní schéma profesního osvědčení může mít širší přínos než schéma pro identický údaj používané jen jedinou aplikací. Nejde ale o oficiální rozhodovací kritérium nad rámec článku 8 – jde o ilustraci významu interoperability.

### Technické rozhraní katalogu a jeho stav

TS11 § 5 specifikuje REST API pro zpřístupnění a správu strojově čitelných schémat:

| Metoda | Endpoint | Účel |
|---|---|---|
| GET | `/schemas` | Vyhledávání a stránkování schémat |
| GET | `/schemas/{schemaId}` | Získání konkrétního schématu |
| PUT | `/schemas/{schemaId}` | Změna existujícího schématu |
| DELETE | `/schemas/{schemaId}` | Odstranění schématu |

Čtení je veřejné, správa má být dostupná pouze autentizovaným a autorizovaným zástupcům registrujícího subjektu. TS11 popisuje podepsané odpovědi pro čtení a aktualizaci. **Prvotní registraci přes POST toto API aktuálně nedefinuje.** Tu ponechává registračnímu procesu Komise; způsob autorizace změn a jejich soulad s legislativním požadavkem na posuzování žádostí vyžadují dopracování. Samotná TS11 § 4.5.3 výslovně označuje úplnější governance za rozpracovanou, s odkazem na připravovanou ISO 23220-7.

[GitHub katalog Attestation Rulebooks](https://github.com/eu-digital-identity-wallet/eudi-doc-attestation-rulebooks-catalog) již existuje a nabízí šablonu a příspěvky formou pull requestů. To ale samo o sobě není důkazem provedení formální registrace podle článku 8. K datu rešerše se nepodařilo potvrdit veřejně dostupný produkční registrační portál ani úplnější detailní pravidla rozhodování Komise.

Na technické zpracování katalogů navazuje také [pracovní návrh ETSI EN 319 482-3 V0.0.7 (listopad 2026)](https://docbox.etsi.org/esi/open/Archive/Latest_Drafts/ETSI%20DRAFT%20EN_319_482-3v0.0.7-public.pdf), zejména oddíly 5.1 a 5.3. Rozpracovává požadavky na správce katalogu, obsah žádosti a společný strojově čitelný popis schématu. Základ hodnocení však nadále vychází z čl. 8; ani tento pracovní návrh nestanoví kvantitativní hranici, po jejímž splnění by žádost byla automaticky přijata. Jde o vývojový návrh standardu, ne o vydanou konečnou normu.

Podstatnou otázkou pro další vývoj je škálovatelnost tohoto procesu. Má-li katalog pomáhat dynamickému získávání schémat a zdrojů důvěry ve velkém množství oborů, individuální posuzování každého nového typu může představovat organizační úzké hrdlo. Vedle centrálního katalogu budou proto důležité i doménové mechanismy důvěry a možnost opakovaného použití dobře navržených obecných schémat.

## 10. Co již dělá referenční implementace

Dokumentace oficiální vývojové implementace ukazuje, že části modelu již mají technickou realizaci. Je však nutné odlišit referenční kód od produkčního bezpečnostního profilu.

| Komponenta | Mechanismus |
|---|---|
| [Android Wallet Core](https://github.com/eu-digital-identity-wallet/eudi-lib-android-wallet-core) | `configureEtsiTrust`: zdroje seznamů, klasifikace typů, kotvy pro podpis seznamů a validační politiky |
| [Android Wallet UI – konfigurace](https://github.com/eu-digital-identity-wallet/eudi-app-android-wallet-ui/blob/main/wiki/CONFIGURATION.md) | Varianty dev a demo využívají explicitní URL seznamů a přibalený důvěryhodný certifikát podepisovatele seznamů |
| [Trust Validator Service](https://github.com/eu-digital-identity-wallet/eudi-srv-trust-validator) | Ověřování certifikačních cest v kontextu služeb, zdroje LoTL a seznamů důvěryhodných subjektů, cache a nastavení revokace |
| [Verifier Endpoint](https://github.com/eu-digital-identity-wallet/eudi-srv-verifier-endpoint) | Externí trust validator, konfigurace očekávaných kategorií potvrzení |
| [Referenční vydavatel identifikačních údajů](https://github.com/eu-digital-identity-wallet/eudi-srv-pid-issuer) | Externí služba ověřující důvěru v poskytovatele peněženky |

Referenční Android peněženka přiřazuje `vct` nebo `docType` ke kategoriím a podle nich volí zdroj důvěry. Nepřebírá tedy jako důvěryhodný certifikát libovolnou kotvu oznámenou issuerem v jeho metadatech.

Dokumentace obou referenčních variant popisuje striktní režim `ENFORCE` pro identifikační údaje a `INFORM` pro ostatní typy. Při režimu `INFORM` lze potvrzení uložit i bez potvrzené důvěry v jeho vydavatele. Testovací varianty využívají u certifikačních cest také vypnutou kontrolu revokace či uvolněné kontroly certifikačních profilů, nikoliv doporučený produkční režim. Podpis metadat má samostatnou politiku `RequireSigned`.

Pozor také na serverové komponenty: dokumentace Trust Validator Service upozorňuje, že ověření podpisu seznamů důvěryhodných subjektů v této službě dosud není implementováno. Referenční ověřovatel bez nastavení `VERIFIER_TRUSTVALIDATOR_SERVICEURL` ve výchozím stavu považuje všechny vydavatele za důvěryhodné; obdobně referenční vydavatel bez nastavení `ISSUER_TRUST_SERVICE_URL` nepoužívá externí ověření důvěry v poskytovatele peněženky. Jde o popis vývojového kódu podle veřejně dostupné dokumentace, nikoliv audit nebo tvrzení o nastavení konkrétní nasazené služby.

Úspěšná demonstrace protokolu tak sama o sobě nedokazuje kompletní validaci produkčního trust modelu. Produkční implementace musí mít správně nastavenou důvěru v podpisy seznamů i účelové kotvy, ověřovat stav a pracovat s příslušnými bezpečnostními politikami.

## Závěr

Model důvěry evropské peněženky se skládá z několika nezávislých vrstev. Přístupové certifikáty autentizují účastníky, registrační certifikáty dokládají jejich registraci, podpisové certifikáty umožňují ověřit konkrétní potvrzení a důvěryhodné seznamy poskytují nezávislý základ pro výběr kotev a účelu jejich použití.

Katalog atestačních schémat má propojit datový typ potvrzení s jeho technickými, bezpečnostními a doménovými pravidly, včetně zdroje důvěry. Nenahrazuje ale truststore ani validaci podpisu, registraci vydavatele nebo rozhodnutí ověřovatele o přijetí potvrzení.

Největší rozdíl zůstává u nekvalifikovaných potvrzení: **důvěra v registrovaného issuera neznamená automaticky důvěru ve všechny jeho atestace.** Pro ty musí být jasně definováno, kde se získávají podpisové kotvy a podle jakých pravidel se posuzuje jejich použití pro příslušný typ tvrzení.

### Právní a technické zdroje

- [eIDAS – nařízení (EU) č. 910/2014 v platném znění](https://eur-lex.europa.eu/eli/reg/2014/910)
- [2024/2977 – identifikační údaje a elektronická potvrzení atributů](https://eur-lex.europa.eu/eli/reg_impl/2024/2977/oj)
- [2024/2979 – integrita a základní funkce peněženek](https://eur-lex.europa.eu/eli/reg_impl/2024/2979/oj)
- [2024/2980 – oznamování údajů o ekosystému Komisi](https://eur-lex.europa.eu/eli/reg_impl/2024/2980/oj)
- [2024/2982 – protokoly a rozhraní](https://eur-lex.europa.eu/eli/reg_impl/2024/2982/oj)
- [2025/848 – registrace relying parties](https://eur-lex.europa.eu/eli/reg_impl/2025/848/oj) ve znění [2026/1730](https://eur-lex.europa.eu/eli/reg_impl/2026/1730/oj)
- [2025/1569 – kvalifikovaná potvrzení, potvrzení veřejného sektoru a katalogy (čl. 7–8)](https://eur-lex.europa.eu/legal-content/CS/TXT/?uri=CELEX%3A02025R1569-20260811) ve znění [2026/1735](https://eur-lex.europa.eu/eli/reg_impl/2026/1735/oj)
- [2026/1731 – aktualizace základních technických požadavků](https://eur-lex.europa.eu/eli/reg_impl/2026/1731/oj)
- [ARF 3.0.0](https://github.com/eu-digital-identity-wallet/eudi-doc-architecture-and-reference-framework/releases/tag/v3.0.0), zejména kapitola 6 a Topic 10, 12, 31, 38 a 44
- [ETSI TS 119 602 V1.1.1 – seznamy důvěryhodných subjektů](https://www.etsi.org/deliver/etsi_TS/119600_119699/119602/01.01.01_60/ts_119602v010101p.pdf)
- [ETSI TS 119 472-1 V1.2.1 – profily elektronických potvrzení atributů](https://www.etsi.org/deliver/etsi_TS/119400_119499/11947201/01.02.01_60/ts_11947201v010201p.pdf)
- [ETSI TS 119 472-3 V1.1.1 – profily vydávání](https://www.etsi.org/deliver/etsi_TS/119400_119499/11947203/01.01.01_60/ts_11947203v010101p.pdf)
- [Technical Specification 11 – katalogy atributů a schémat](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/blob/main/docs/technical-specifications/ts11-interfaces-and-formats-for-catalogue-of-attributes-and-catalogue-of-schemes.md)
- [Attestation Rulebooks Catalog](https://github.com/eu-digital-identity-wallet/eudi-doc-attestation-rulebooks-catalog)
- [OpenID4VCI 1.0](https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html), [OpenID4VP 1.0](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html), [HAIP 1.0](https://openid.net/specs/openid4vc-high-assurance-interoperability-profile-1_0-final.html)

### Související články

- [Jaké atestace lze v EUDI Wallet vydávat](/clanky/nastaveni-atestaci-eudiw)
- [Základní srovnání EAA a QEAA](/clanky/zakladni-srovnani-eaa-qeaa)
- [Omezení použití potvrzení](/clanky/omezeni-pouziti-potvrzeni)
