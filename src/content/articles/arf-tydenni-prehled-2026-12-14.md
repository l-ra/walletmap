---
title: "Týdenní EUDI Wallet přehled — 14.–21. prosince 2026"
description: "První beta konformačních testů, ochrana revokační cache, registrace, důvěra vydavatelů a interoperabilita prezentace."
pubDate: 2026-12-21
tags: [arf, tydenni-prehled, oid4vp, oid4vci, trust, wrprc, security]
draft: false
---

Týden 14.–21. prosince přinesl první přesun konformačních testů [[EUDIW]] do reviewed fáze pro beta verzi, opravy trust infrastruktury a podporu standardizovaného schématu eu-eaap. Přehled vychází z PR sloučených nebo aktualizovaných v tomto období; rutinní aktualizace závislostí jsou vynechány.

## Sloučené změny

### Konformita: první beta a nové testy

[FCAF #125](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/pull/125) přesouvá do reviewed větve pro v0.1.0-beta.1 celkem 339 testů: 142 prezentace, 186 vydávání a 11 sdílených. Dalších 474 dosud nerevidovaných testů zůstává v draftu; tři revidované testy závislé na otevřené otázce registračních certifikátů nejsou zahrnuty. Nejde o finální certifikační baseline.

[FCAF #129](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/pull/129), [#131](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/pull/131) a [#132](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/pull/132) formulují 52 testů [[OID4VP]] (25 + 9 + 18), které zčásti nahrazují starší případy. Pokrývají DCQL, transakční data, identifikátory klienta, metadata, registrační certifikáty a přesnou sémantiku cest atributů. Nevalidní registrace nebo překročení registrovaného rozsahu má v příslušných testech vést k varování a žádné prezentaci bez souhlasu.

[FCAF #122](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/pull/122) přidává 33 testů Type Metadata pro [[SD-JWT-VC]]. [#123](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/pull/123) promítá publikovaná errata: volitelnost vct#integrity a vyloučení x5u v cnf z profilu. [#121](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/pull/121) rozšiřuje dokumentaci ISO mdoc.

### Trust a registrační certifikáty

[Android Core #523](https://github.com/eu-digital-identity-wallet/eudi-lib-android-wallet-core/pull/523) a [#524](https://github.com/eu-digital-identity-wallet/eudi-lib-android-wallet-core/pull/524) brání návratu ke starším CRL i při souběžném načítání cache a při expiraci novějšího seznamu. Pokud není použitelný seznam, rozhoduje revokační politika. Opravy nemění API.

[Wallet Kit #650](https://github.com/eu-digital-identity-wallet/eudi-lib-ios-wallet-kit/pull/650) vyžaduje x5c u vydávaného [[SD-JWT-VC]], pokud není dvojice vydavatel a typ dokumentu explicitně povolena pro použití klíčů z issuer metadata. Seznam výjimek je implicitně prázdný; režim enforce odmítá, warning zaznamenává varování.

[Wallet Kit #652](https://github.com/eu-digital-identity-wallet/eudi-lib-ios-wallet-kit/pull/652) odděluje nesplnitelný DCQL dotaz od selhání validace [[WRPRC]]. Chybějící credential vede k access_denied a odpovídající aplikační chybě; kontrola překročení registrovaného rozsahu u splnitelného dotazu zůstává.

[Verifier Endpoint #653](https://github.com/eu-digital-identity-wallet/eudi-srv-verifier-endpoint/pull/653) přidává ověření podpisu status listu a důvěry vydavatele. [Registrátor #61](https://github.com/eu-digital-identity-wallet/eudi-srv-web-relyingparty-registration-py/pull/61) dokumentuje implementované verze TS5/TS6; nejde o změnu samotných specifikací.

### Prezentace a správa klíčů

[Android UI #798](https://github.com/eu-digital-identity-wallet/eudi-app-android-wallet-ui/pull/798) a [iOS UI #655](https://github.com/eu-digital-identity-wallet/eudi-app-ios-wallet-ui/pull/655) doplňují podporu schématu eu-eaap podle ETSI TS 119 472-2, čl. 6.4.1.

[Wallet Kit #645](https://github.com/eu-digital-identity-wallet/eudi-lib-ios-wallet-kit/pull/645) paralelizuje přípravu podpisů více dokumentů při [[OID4VP]], což umožňuje společnou autorizaci použití klíčů. Vlastní secure area musí zvládnout překrývající se volání. [#653](https://github.com/eu-digital-identity-wallet/eudi-lib-ios-wallet-kit/pull/653) opravuje prezentaci credentialů bez exp, pokud zbývá povolené použití. [#629](https://github.com/eu-digital-identity-wallet/eudi-lib-ios-wallet-kit/pull/629) zavádí nezávislé SwiftPM traits pro [[OID4VP]] a [[OID4VCI]], implicitně zapnuté.

### Produkční nasazení

[Wallet Provider #172](https://github.com/eu-digital-identity-wallet/eudi-srv-wallet-provider/pull/172) a [Verifier Endpoint #659](https://github.com/eu-digital-identity-wallet/eudi-srv-verifier-endpoint/pull/659) výslovně upozorňují, že jde o testovací nástroje bez produkčního hardeningu. Diagnostické endpointy mohou vracet podrobné chyby a nemají být bez dalšího vystaveny produkčním klientům.

## Otevřené návrhy

- [ETSI #236](https://github.com/eu-digital-identity-wallet/eudi-lib-kmp-etsi-1196x2/pull/236): validace keyUsage u [[WRPAC]] podle typů A/B/F, odmítnutí typu C.
- [ETSI #235](https://github.com/eu-digital-identity-wallet/eudi-lib-kmp-etsi-1196x2/pull/235): freshness cache [[LoTE]] jako minimum nextUpdate a loadedAt + fileCacheExpiration; novější seznam může vyjít před nextUpdate.
- [JVM OpenID4VCI #649](https://github.com/eu-digital-identity-wallet/eudi-lib-jvm-openid4vci-kt/pull/649): odmítnutí neshodného iss i bez deklarace podpory v metadatech autorizačního serveru, ochrana proti mix-up.
- [Android Core #518](https://github.com/eu-digital-identity-wallet/eudi-lib-android-wallet-core/pull/518): refresh u původního autorizačního serveru; [#520](https://github.com/eu-digital-identity-wallet/eudi-lib-android-wallet-core/pull/520) evidence možnosti reissuance.
- [Swift OpenID4VP #280](https://github.com/eu-digital-identity-wallet/eudi-lib-ios-openid4vp-swift/pull/280): HTTP 503 nesmí být interpretováno jako úspěšná prezentace.
- [Swift OpenID4VCI #434](https://github.com/eu-digital-identity-wallet/eudi-lib-ios-openid4vci-swift/pull/434) a [#433](https://github.com/eu-digital-identity-wallet/eudi-lib-ios-openid4vci-swift/pull/433): vlastní síťová session pro nonce endpoint a propagace rate limiting.
- [iOS Data Transfer #191](https://github.com/eu-digital-identity-wallet/eudi-lib-ios-iso18013-data-transfer/pull/191): společná autorizace podpisů více dokumentů také v proximity.
- [ARF #780](https://github.com/eu-digital-identity-wallet/eudi-doc-architecture-and-reference-framework/pull/780) a [#779](https://github.com/eu-digital-identity-wallet/eudi-doc-architecture-and-reference-framework/pull/779): stránka errat a refinement Topic I zůstávají otevřené. V nalezených sloučených PR není nová normativní revize ARF ani TS5.

## Praktické priority

Implementátoři by měli aktualizovat regresní testy podle reviewed beta sady a nových DCQL případů, ověřit monotónnost revokační cache, explicitně konfigurovat důvěru klíčů vydavatelů, oddělit chybu dotazu od registrační chyby a otestovat eu-eaap. U vzdálených secure areas je důležitá autorizace konkrétních podpisů a souběh volání. Otevřené návrhy nejsou stabilní baseline.

Rozsah: vyhledávání PR v organizaci, nikoli audit všech přímých commitů mimo PR.
