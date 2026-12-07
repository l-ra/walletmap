---
title: "Týdenní EUDI Wallet přehled — 30. listopadu–7. prosince 2026"
description: "Přechod referenčních knihoven na 1.0.0, konformační testy registračních certifikátů, ochrana klíčů a životnost autorizace."
pubDate: 2026-12-07
tags: [arf, tydenni-prehled, oid4vp, oid4vci, trust, wrprc, security]
draft: false
---

Týden 30. listopadu–7. prosince přinesl koordinovaný přechod referenčních knihoven [[EUDIW]] na 1.0.0 a významné zpřesnění konformačních testů. Zvlášť důležité je rozlišování neplatného podpisu požadavku od neúspěšné validace registrace.

## Sloučené změny

### ARF a technické specifikace

[ARF #778](https://github.com/eu-digital-identity-wallet/eudi-doc-architecture-and-reference-framework/pull/778) byl 30. listopadu sloučen: discussion paper Topic AA o Strong Customer Authentication ve verzi 0.95 je připraven pro připomínky EDICG. Nejde o schválení normativních požadavků. V repozitáři Standards & Technical Specifications nebyl nalezen aktualizovaný PR.

[Katalog rulebooků #47](https://github.com/eu-digital-identity-wallet/eudi-doc-attestation-rulebooks-catalog/pull/47), sloučený 4. prosince, upravuje hodnotu atributu `category` u nekvalifikovaných atestací a doplňuje poznámku k ETSI TS 119 472-1.

### Referenční knihovny 1.0.0

[Android Wallet Core #502](https://github.com/eu-digital-identity-wallet/eudi-lib-android-wallet-core/pull/502) přechází na 1.0.0 bez změny API či chování oproti 0.33.0. Koordinované verze mají také [JVM OpenID4VP #541](https://github.com/eu-digital-identity-wallet/eudi-lib-jvm-openid4vp-kt/pull/541), [JVM OpenID4VCI #643](https://github.com/eu-digital-identity-wallet/eudi-lib-jvm-openid4vci-kt/pull/643), [SD-JWT #540](https://github.com/eu-digital-identity-wallet/eudi-lib-jvm-sdjwt-kt/pull/540) a [Statium #109](https://github.com/eu-digital-identity-wallet/eudi-lib-kmp-statium/pull/109). [iOS Wallet UI #649](https://github.com/eu-digital-identity-wallet/eudi-app-ios-wallet-ui/pull/649) integruje komponenty 1.0.0. Číslo verze samo o sobě neprokazuje certifikaci peněženky.

### Registrační certifikáty a autentizace požadavku

[Conformance #109](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/pull/109), sloučený 2. prosince, opravuje 44 testů. Dva negativní testy registračního certifikátu nyní očekávají varování podle WRP-VALIDATION-02 přílohy II nařízení 2024/2982 a žádnou prezentaci bez souhlasu uživatele, nikoli automatické ukončení. Naproti tomu [#112](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/pull/112) očekává nulovou odpověď při neověřitelném podpisu Request Objectu. Tyto situace nesmějí být zaměněny.

[Android Core #493](https://github.com/eu-digital-identity-wallet/eudi-lib-android-wallet-core/pull/493) ve verzi 0.33.0 rozlišuje autentizaci a trust policy, odmítá neplatné podpisy, preferuje AES-GCM a umožňuje vynucovat kontrolu registrace vydavatele i nonce pro atestaci klíčů. [Android UI #788](https://github.com/eu-digital-identity-wallet/eudi-app-android-wallet-ui/pull/788) uzavírá consent gate při selhání zpracování požadavku, aby nebylo možné odeslat předchozí požadavek.

### Ochrana klíčů a prezentace

[iOS Wallet Kit #605](https://github.com/eu-digital-identity-wallet/eudi-lib-ios-wallet-kit/pull/605) odemyká pouze klíče dokumentů odpovídajících validovanému požadavku. [#608](https://github.com/eu-digital-identity-wallet/eudi-lib-ios-wallet-kit/pull/608) a [Data Model #182](https://github.com/eu-digital-identity-wallet/eudi-lib-ios-iso18013-data-model/pull/182) předávají secure area konkrétní indexy klíčů v jednom volání. [Security #155](https://github.com/eu-digital-identity-wallet/eudi-lib-ios-iso18013-security/pull/155) aplikuje access-control policy při vytvoření Secure Enclave klíče; výchozí nastavení vyžaduje přítomnost uživatele a ochranu vázanou na zařízení s passcode.

[JVM OpenID4VP #538](https://github.com/eu-digital-identity-wallet/eudi-lib-jvm-openid4vp-kt/pull/538) opravuje výběr odpovídajícího podpisu u vícenásobně podepsaných požadavků Digital Credentials API. [Wallet Kit #601](https://github.com/eu-digital-identity-wallet/eudi-lib-ios-wallet-kit/pull/601) respektuje error-dispatch policy při kontrole reader certifikátu.

### Vydávání a životnost autorizace

[Wallet Kit #616](https://github.com/eu-digital-identity-wallet/eudi-lib-ios-wallet-kit/pull/616), sloučený 3. prosince, uchovává začátek a konec původní autorizace odděleně od refresh tokenů a životnosti jednotlivých credentialů. Nová autorizace založí novou životnost; refresh ji neposouvá. To je důležité například u německého [[PID]] s opakovaným vydáváním.

[Wallet Kit #602](https://github.com/eu-digital-identity-wallet/eudi-lib-ios-wallet-kit/pull/602) a [#606](https://github.com/eu-digital-identity-wallet/eudi-lib-ios-wallet-kit/pull/606) izolují souběžné issuance operace, obnovují token při deferred pollingu a ukládají aktualizovanou autorizaci a interval. [#610](https://github.com/eu-digital-identity-wallet/eudi-lib-ios-wallet-kit/pull/610) ruší nahrazený autorizační tok a ignoruje pozdní callbacky. [JVM OpenID4VCI #635](https://github.com/eu-digital-identity-wallet/eudi-lib-jvm-openid4vci-kt/pull/635) izoluje nevalidní credential configurations; [#639](https://github.com/eu-digital-identity-wallet/eudi-lib-jvm-openid4vci-kt/pull/639) zachovává neznámé claims token response.

### Konformační testy

[Conformance #100](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/pull/100) přidává 16 testů formátu a metadat atestací a devět testů prezentace. [#101](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/pull/101) přidává 29 testů Authorization Response, [#104](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/pull/104) sedm testů volby proof type. [#105](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/pull/105) fixuje referenční verze OpenID4VP 1.0, OpenID4VCI 1.0 a SD-JWT VC draft-13; [#107](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/pull/107) doplňuje právní odkazy u 201 testů.

[Conformance #114](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/pull/114), sloučený 3. prosince, zvyšuje issuance baseline na 66 testů. Odděluje povolené algoritmy profilu od algoritmů deklarovaných vydavatelem a kontroluje šifrování Credential Requestu: pokud obsahuje `credential_response_encryption`, musí být sám šifrovaný.

## Otevřené návrhy

- [ARF #779](https://github.com/eu-digital-identity-wallet/eudi-doc-architecture-and-reference-framework/pull/779): první návrh discussion paper Topic I pro jednání 2. prosince.
- [ETSI #229](https://github.com/eu-digital-identity-wallet/eudi-lib-kmp-etsi-1196x2/pull/229): cache má převzít `nextUpdate` a `sequenceNumber` z ověřeného [[LoTE]], nikoli z předběžného parsování. [Android Core #495](https://github.com/eu-digital-identity-wallet/eudi-lib-android-wallet-core/pull/495) zpřístupňuje vlastní parser.
- [Swift SD-JWT #199](https://github.com/eu-digital-identity-wallet/eudi-lib-sdjwt-swift/pull/199): obnovuje kontrolu, že každé disclosure má referenci v podepsané struktuře podle RFC 9901.
- [Swift OpenID4VCI #424](https://github.com/eu-digital-identity-wallet/eudi-lib-ios-openid4vci-swift/pull/424): opravuje dvojité URL kódování `authorization_details`; [#420](https://github.com/eu-digital-identity-wallet/eudi-lib-ios-openid4vci-swift/pull/420) řeší chybějící `iss` v proof při autentizovaném pre-authorized flow; [#387](https://github.com/eu-digital-identity-wallet/eudi-lib-ios-openid4vci-swift/pull/387) kontroluje identitu vydavatele v discovery.
- [Wallet Kit #619](https://github.com/eu-digital-identity-wallet/eudi-lib-ios-wallet-kit/pull/619): odmítnutí credentialu jiného typu, než byl požadován.
- [Android Core #492](https://github.com/eu-digital-identity-wallet/eudi-lib-android-wallet-core/pull/492): opětovné vyhodnocení již přijatého presentation requestu po reissuance bez opakovaného stažení jednorázového request URI.
- [Android Core #505](https://github.com/eu-digital-identity-wallet/eudi-lib-android-wallet-core/pull/505): odstranění závislosti cose-java a zranitelné eddsa knihovny (CVE-2020-36843).
- [Statium #107](https://github.com/eu-digital-identity-wallet/eudi-lib-kmp-statium/pull/107): podpora Token Status List draft-20.

## Praktický dopad

Prioritou je aktualizovat konformační sady pro registraci a podpis požadavku, oddělit životnost autorizace od životnosti credentialu a auditovat odemykání klíčů až po validaci požadavku. Při migraci na 1.0.0 ověřte kompatibilitu všech komponent a vlastní trust konfiguraci. Otevřené návrhy nejsou stabilní baseline.

Přehled vychází z PR sloučených nebo aktualizovaných v období 30. listopadu až rána 7. prosince; rutinní dependency bump změny jsou vynechány.
