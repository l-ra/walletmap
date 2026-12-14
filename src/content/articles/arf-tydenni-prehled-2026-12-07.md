---
title: "Týdenní EUDI Wallet přehled — 7.–14. prosince 2026"
description: "Konformační testy, revokační cache, registrační certifikáty a zpřísnění vydávání credentialů."
pubDate: 2026-12-14
tags: [arf, tydenni-prehled, oid4vp, oid4vci, trust, wrprc, security]
draft: false
---

Týden 7.–14. prosince přinesl další zpřesnění referenčních implementací [[EUDIW]], zejména validace metadat vydavatele, revokace certifikátů a zpracování registračních certifikátů. Významně se rozšířily a přepracovaly konformační testy.

## Sloučené změny

### Konformační testy prezentace a metadat

[Conformance #116](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/pull/116) přidává 20 testů zpracování autorizačních požadavků a odpovědí protistrany, včetně nevalidního JSON, HTTP chyb, nepodporovaných identifikátorů klienta a kombinací scope a dcql_query. Nahrazují 25 starších testů.

[Conformance #118](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/pull/118) přidává 23 testů Digital Credentials API, transakčních dat a metadat protistrany. Pokrývají mimo jiné neočekávaný origin, nepodepsaný požadavek, neodpovídající transakční data a samostatný DeviceResponse pro každý dotaz na mdoc. Část starších testů je nahrazena nebo odstraněna.

[Conformance #117](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/pull/117) přidává 25 testů [[SD-JWT-VC]]: selektivní zpřístupnění, dědičnost Type Metadata, cyklické odkazy, lokalizaci, interní síťové adresy metadat a velikost data URI. Celkem jde o 68 nově formulovaných testů ve třech PR, nikoli čistý přírůstek 68 testů.

### Trust a revokace

[Android Core #515](https://github.com/eu-digital-identity-wallet/eudi-lib-android-wallet-core/pull/515) umožňuje dodat vlastní zdroj CRL, cachovat seznamy a omezit čas revokační validace. Cache může přežít restart v šifrovaném úložišti s klíčem v Android Keystore. Výchozí chování se bez konfigurace nemění. Revokační politika nadále rozhoduje o chybějících použitelných CRL.

[ETSI #229](https://github.com/eu-digital-identity-wallet/eudi-lib-kmp-etsi-1196x2/pull/229) přebírá nextUpdate a sequenceNumber z již ověřeného [[LoTE]], nikoli z nezávislého předběžného parseru. Tím sjednocuje freshness, ochranu proti regresi a lastKnownGood. [ETSI #226](https://github.com/eu-digital-identity-wallet/eudi-lib-kmp-etsi-1196x2/pull/226) upravuje konfigurační API pro iOS.

[Wallet Kit #636](https://github.com/eu-digital-identity-wallet/eudi-lib-ios-wallet-kit/pull/636) respektuje síťového klienta aplikace i při získávání status listů, včetně nastavených timeoutů.

### Registrační certifikáty

[Wallet Kit #634](https://github.com/eu-digital-identity-wallet/eudi-lib-ios-wallet-kit/pull/634) opravuje dekódování registračního certifikátu bez volitelného srv_description. Dříve mohl chybějící atribut způsobit ztrátu celé registrační politiky. Oprava je integrována v [iOS Wallet UI #653](https://github.com/eu-digital-identity-wallet/eudi-app-ios-wallet-ui/pull/653).

### Vydávání credentialů

[Swift OpenID4VCI #387](https://github.com/eu-digital-identity-wallet/eudi-lib-ios-openid4vci-swift/pull/387) vyžaduje přesnou shodu credential_issuer s identifikátorem použitým při discovery, pro JSON i podepsaná metadata. [#424](https://github.com/eu-digital-identity-wallet/eudi-lib-ios-openid4vci-swift/pull/424) opravuje dvojité URL kódování authorization_details a [#426](https://github.com/eu-digital-identity-wallet/eudi-lib-ios-openid4vci-swift/pull/426) umožňuje transakční kód bez deklarované délky.

[Wallet Kit #520](https://github.com/eu-digital-identity-wallet/eudi-lib-ios-wallet-kit/pull/520) zavádí volitelnou kontrolu povinných atributů při vydání, včetně vnořených cest a mdoc. Výchozí hodnota rejectMissingMandatoryClaims je false. Při zapnutí se neúplný credential neuloží; kontrola platí také pro odložené vydávání.

[Wallet Kit #619](https://github.com/eu-digital-identity-wallet/eudi-lib-ios-wallet-kit/pull/619) odmítá vydaný credential jiného typu, [#631](https://github.com/eu-digital-identity-wallet/eudi-lib-ios-wallet-kit/pull/631) zachovává původní dokument při nekompatibilním opakovaném vydání. [#637](https://github.com/eu-digital-identity-wallet/eudi-lib-ios-wallet-kit/pull/637) odstraňuje přebytečné klíče, pokud vydavatel vrátí méně credentialů než bylo požadováno, a udržuje konzistentní evidenci použití.

### Prezentace a integrita

[JVM OpenID4VP #544](https://github.com/eu-digital-identity-wallet/eudi-lib-jvm-openid4vp-kt/pull/544) vrací odmítnutí protistranou i při ne-JSON chybové odpovědi místo výjimky parseru. [JVM SD-JWT #542](https://github.com/eu-digital-identity-wallet/eudi-lib-jvm-sdjwt-kt/pull/542) zpřesňuje parsování prezentací bez disclosures, odmítá neplatné prázdné segmenty a hodnotu null v _sd_alg.

[Wallet Kit #622](https://github.com/eu-digital-identity-wallet/eudi-lib-ios-wallet-kit/pull/622) odstraňuje strukturální claims z evidence sdílených údajů; [#623](https://github.com/eu-digital-identity-wallet/eudi-lib-ios-wallet-kit/pull/623) zachovává požadované atributy v historii i při opakování neúspěšné prezentace.

## Otevřené návrhy

- [ARF #780](https://github.com/eu-digital-identity-wallet/eudi-doc-architecture-and-reference-framework/pull/780): návrh stránky errat; nejde o schválenou normativní revizi.
- [Registrátor #60](https://github.com/eu-digital-identity-wallet/eudi-srv-web-relyingparty-registration-py/pull/60): samostatný EJBCA profil pro [[WRPAC]] fyzických osob. Dosavadní profil právnické osoby NCP-l může vést k odmítnutí certifikátu bez organizationName. Návrh umožňuje konfigurovat profil NCP-n; nasazení vyžaduje také konfiguraci certifikační autority.
- [Verifier Endpoint #653](https://github.com/eu-digital-identity-wallet/eudi-srv-verifier-endpoint/pull/653): ověření podpisu status listu a důvěry vydavatele.
- [Swift OpenID4VP #277](https://github.com/eu-digital-identity-wallet/eudi-lib-ios-openid4vp-swift/pull/277): protokolová chybová zpětná vazba, kontrola nonce a konfliktů response mode.
- [Wallet Kit #629](https://github.com/eu-digital-identity-wallet/eudi-lib-ios-wallet-kit/pull/629): nezávislé SwiftPM traits pro vydávání a prezentaci, obě výchozí zapnuté; možnost sestavení pouze s úložištěm a proximity prezentací.
- [Conformance #121](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/pull/121): rozšíření dokumentace testů mdoc o ISO/IEC TS 18013-7 a zdroj ICS.

## Praktický dopad

Prioritou je ověřit revokační politiku a chování při nedostupnosti CRL, přesnou identitu vydavatele, kontrolu povinných atributů a konzistenci evidence klíčů při neúplné batch issuance. Registrační certifikát nesmí být odmítnut pouze kvůli absenci volitelného popisu služby. Konformační sady je vhodné aktualizovat včetně odstraněných a přečíslovaných testů.

Přehled vychází z vyhledávání PR sloučených nebo aktualizovaných od 7. prosince do rána 14. prosince. V nalezených výsledcích nebyla identifikována nová sloučená normativní revize ARF ani TS5. Rutinní aktualizace závislostí a přesuny bezpečnostní politiky na úroveň organizace jsou vynechány.
