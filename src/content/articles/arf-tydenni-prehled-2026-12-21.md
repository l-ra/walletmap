---
title: "Týdenní EUDI Wallet přehled — 21.–28. prosince 2026"
description: "Android Wallet Core 2.0.0, minimalizace údajů v Digital Credentials API, vazba souhlasu na konkrétní požadavek a opravy důvěry, DCQL a vydávání dokladů."
pubDate: 2026-12-28
tags: [arf, tydenni-prehled, oid4vp, oid4vci, dcql, trust, security, soukromi]
draft: false
---

Týden 21.–28. prosince přinesl novou hlavní verzi referenční knihovny Android Wallet Core, významné opravy bezpečnosti prezentace a dokončení několika dříve otevřených změn v oblasti důvěry a vydávání dokladů. Pro implementátory [[EUDIW]] je důležité, že jde především o změny referenčního softwaru, ne o novou normativní verzi ARF.

## Sloučené změny

### Android Wallet Core 2.0.0

[Android Core #547](https://github.com/eu-digital-identity-wallet/eudi-lib-android-wallet-core/pull/547) integruje Multipaz 0.103.0 a OpenID4VCI 1.0.1. Přináší nekompatibilní změny veřejného API, zejména typů pro vyhodnocování požadavků na prezentaci ([#536](https://github.com/eu-digital-identity-wallet/eudi-lib-android-wallet-core/pull/536)) a zpracování Digital Credentials API ([#538](https://github.com/eu-digital-identity-wallet/eudi-lib-android-wallet-core/pull/538), [#539](https://github.com/eu-digital-identity-wallet/eudi-lib-android-wallet-core/pull/539)). Po migraci z 1.x je vhodné znovu otestovat prezentaci, vydávání i aktualizaci aplikace nad existujícími doklady.

[#545](https://github.com/eu-digital-identity-wallet/eudi-lib-android-wallet-core/pull/545) opravuje problém s uloženými politikami životního cyklu credentialů: místo obfuskovaných názvů tříd se nově ukládají stabilní identifikátory. U starších dat knihovna používá odvození typu politiky z uložených hodnot; některé historicky chybně interpretované záznamy už nelze jednoznačně rozlišit.

### Digital Credentials API: operační systém dostává pouze typy dokladů

[Android UI #813](https://github.com/eu-digital-identity-wallet/eudi-app-android-wallet-ui/pull/813) mění konfiguraci registrace dokumentů do Android Credential Manageru na:

```kotlin
withRegisteredData(DCAPIRegisteredData.TYPES_ONLY)
```

Namísto typů, názvů a hodnot atributů poskytuje referenční aplikace operačnímu systému pouze typy dokumentů, obdobně jako na iOS. To omezuje množství údajů předávaných mimo peněženku již při výběru poskytovatele credentialu. Zároveň může systémový výběr nabídnout i dokument bez některých požadovaných atributů; skutečné vyhodnocení požadavku v peněžence je proto nadále nezbytné. Nová konfigurace se projeví při opětovné registraci dokladů.

### Prezentace: souhlas musí patřit konkrétnímu požadavku

[Android UI #808](https://github.com/eu-digital-identity-wallet/eudi-app-android-wallet-ui/pull/808) zavádí vazbu uživatelova výběru na identifikátor požadavku. Pokud se požadavek během potvrzování vymění, původní souhlas už nesmí být použit pro nový požadavek. Tato kontrola se vztahuje také na vzdálenou prezentaci přes [[OID4VP]] a Digital Credentials API. [#809](https://github.com/eu-digital-identity-wallet/eudi-app-android-wallet-ui/pull/809) brání přerušení rozpracované online prezentace příchozí NFC interakcí. [#806](https://github.com/eu-digital-identity-wallet/eudi-app-android-wallet-ui/pull/806) opravuje chybnou indikaci úspěchu při ukončení proximity relace ještě před odesláním odpovědi.

Architektonický důsledek: souhlas, konkrétní výběr atributů, autorizace klíče a odeslání výsledku musí zůstat svázány s neměnnou identitou transakce. Samotné zobrazení potvrzovacího dialogu není důkazem dokončené prezentace.

### DCQL: typ dokumentu, výběr a deduplikace

[Android UI #815](https://github.com/eu-digital-identity-wallet/eudi-app-android-wallet-ui/pull/815) a [iOS UI #669](https://github.com/eu-digital-identity-wallet/eudi-app-ios-wallet-ui/pull/669) opravují dotaz DCQL bez pole `claims` (OpenID4VP 1.0, čl. 6.4.1). Peněženka nyní nabídne existující dokument s informací, že nejsou požadovány žádné konkrétní údaje. U [[SD-JWT-VC]] to však neznamená nulové zveřejnění: údaje, které vydavatel učinil trvale viditelnými, jsou součástí prezentace i bez selektivních disclosures. [Wallet Kit #662](https://github.com/eu-digital-identity-wallet/eudi-lib-ios-wallet-kit/pull/662) vylučuje nepoužitelné kopie z množiny kandidátů.

[Android UI #812](https://github.com/eu-digital-identity-wallet/eudi-app-android-wallet-ui/pull/812) umožňuje při `multiple: true` vybírat jednotlivé odpovídající dokumenty. Ve výchozím stavu není žádný zaškrtnutý a uživatel musí vybrat alespoň jeden pro každý takový dotaz. Dříve aplikace sdílela všechny odpovídající dokumenty. [Android Core #537](https://github.com/eu-digital-identity-wallet/eudi-lib-android-wallet-core/pull/537) deduplikuje odpověď na stejnou Credential Query, na niž odkazuje více položek `credential_sets`. [Wallet Kit #664](https://github.com/eu-digital-identity-wallet/eudi-lib-ios-wallet-kit/pull/664) stabilizuje pořadí výsledků podle identifikátoru dokumentu.

[JVM OpenID4VP #554](https://github.com/eu-digital-identity-wallet/eudi-lib-jvm-openid4vp-kt/pull/554) zpřesňuje validaci `values` v DCQL: pouze neprázdné pole řetězců, celých čísel a booleovských hodnot. Nevalidní tvar se má projevit jako chyba požadavku.

### Vydávání: DPoP nonce, identita autorizačního serveru a kódování

[Android Core #543](https://github.com/eu-digital-identity-wallet/eudi-lib-android-wallet-core/pull/543) umožňuje vlastnímu autorizačnímu handleru předat DPoP nonce pro první požadavek na token. [#544](https://github.com/eu-digital-identity-wallet/eudi-lib-android-wallet-core/pull/544) kontroluje identitu autorizačního serveru v parametru `iss`.

Dříve sledovaný [JVM OpenID4VCI #649](https://github.com/eu-digital-identity-wallet/eudi-lib-jvm-openid4vci-kt/pull/649) byl sloučen 22. prosince: přítomný neshodný `iss` se odmítne i tehdy, když server v metadatech nedeklaruje podporu tohoto parametru. Jde o ochranu před mix-up útoky dle [RFC 9207, čl. 2.4](https://www.rfc-editor.org/rfc/rfc9207.html#section-2.4). [#656](https://github.com/eu-digital-identity-wallet/eudi-lib-jvm-openid4vci-kt/pull/656) odstraňuje dvojité URL kódování `authorization_details` při volání token endpointu. Testy nyní kontrolují skutečný síťový formát.

### Trust: registrační a přístupové certifikáty, freshness seznamů

Dva návrhy z minulého týdne byly sloučeny 22. prosince:

- [ETSI #236](https://github.com/eu-digital-identity-wallet/eudi-lib-kmp-etsi-1196x2/pull/236): validace `keyUsage` u [[WRPAC]] podle typů A/B/F a odmítnutí typu C.
- [ETSI #235](https://github.com/eu-digital-identity-wallet/eudi-lib-kmp-etsi-1196x2/pull/235): cache [[LoTE]] se znovu kontroluje po uplynutí kratší z hodnot `nextUpdate` a `loadedAt + fileCacheExpiration`. Novější seznam může být vydán i před `nextUpdate`; výchozí perioda kontroly zůstává 24 hodin a `nextUpdate` je nadále horní mez platnosti.

[Trust Validator #113](https://github.com/eu-digital-identity-wallet/eudi-srv-trust-validator/pull/113) opravuje chování konfigurace založené pouze na keystore, bez seznamu důvěryhodných entit; pro kontexty [[EAA]] zůstává nutné nakonfigurovat účel použití. [ETSI #241](https://github.com/eu-digital-identity-wallet/eudi-lib-kmp-etsi-1196x2/pull/241) opravuje výjimku při vyhodnocení certifikátu splňujícího profil.

### ISO mdoc a důkaz s nulovou znalostí

[Android Core #540](https://github.com/eu-digital-identity-wallet/eudi-lib-android-wallet-core/pull/540) opravuje výběr nejbližší věkové atestace pro mDL podle ISO/IEC 18013-5. [#541](https://github.com/eu-digital-identity-wallet/eudi-lib-android-wallet-core/pull/541) implementuje `zkRequired` z návrhu druhého vydání ISO/IEC 18013-5. Pokud čtečka požaduje důkaz s nulovou znalostí, peněženka nesmí požadavek splnit zveřejněním plných údajů jako náhradou za chybějící důkaz; bez odpovídajícího ZK systému nebo při chybě generování se prezentace v daném režimu nezdaří. Nejde o potvrzení finálního normativního znění druhé edice.

### Vzdálené podepisování a přístupnost

[iOS RQES UI #132](https://github.com/eu-digital-identity-wallet/eudi-lib-ios-rqes-ui/pull/132), [Android RQES UI #177](https://github.com/eu-digital-identity-wallet/eudi-lib-android-rqes-ui/pull/177) a [Android UI #814](https://github.com/eu-digital-identity-wallet/eudi-app-android-wallet-ui/pull/814) opravují chybové stavy, práci s prohlížečem a návrat do rozpracovaného podpisu. Android SDK pokračuje po callbacku jen při shodě `state` s právě otevřenou autorizací a nejvýše jednou. Uzamčená peněženka nezobrazuje rozpracované podepisování před přihlášením.

Android UI #815 také omezuje zpřístupnění číslic PIN službám přístupnosti a odstraňuje z pole PIN automatické vyplňování; iOS UI #669 zlepšuje popisky VoiceOver včetně polí pro zadávání PIN. Jde o doplnění přístupnosti bez zveřejňování samotných tajných hodnot.

### Konformita

[FCAF #135](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/pull/135) doplňuje stránku, kde mohou zkušební laboratoře, dodavatelé testovacích nástrojů a další subjekty deklarovat verze a rozsah implementovaných testů. Záznam je vlastní prohlášení organizace, nikoliv certifikace peněženky nebo ověření Evropskou komisí.

## Otevřené návrhy

- [ETSI #243](https://github.com/eu-digital-identity-wallet/eudi-lib-kmp-etsi-1196x2/pull/243): použití `ServiceInformation` jako trust anchor pro [[LoTE]] a kontrola stavů služeb u [[PuB-EAA]].
- [JVM SD-JWT #547](https://github.com/eu-digital-identity-wallet/eudi-lib-jvm-sdjwt-kt/pull/547): správné cesty atributů při průchodu vnořenými objekty a poli; změna veřejných typů pro implementátory fold handlerů.
- [Swift OpenID4VCI #441](https://github.com/eu-digital-identity-wallet/eudi-lib-ios-openid4vci-swift/pull/441): přijetí prázdné úspěšné odpovědi na notifikačním endpointu (např. HTTP 204). [#438](https://github.com/eu-digital-identity-wallet/eudi-lib-ios-openid4vci-swift/pull/438): opakování požadavku po neplatném c_nonce.
- [JVM OpenID4VCI #651](https://github.com/eu-digital-identity-wallet/eudi-lib-jvm-openid4vci-kt/pull/651): kumulativní návrh vydání 1.1.0.
- [Swift OpenID4VP #277](https://github.com/eu-digital-identity-wallet/eudi-lib-ios-openid4vp-swift/pull/277): změna způsobu předávání protokolových chyb pro různé režimy odpovědi.
- [ARF #780](https://github.com/eu-digital-identity-wallet/eudi-doc-architecture-and-reference-framework/pull/780): návrh stránky errat zůstává otevřený. Stav dříve sledovaného [Topic I #779](https://github.com/eu-digital-identity-wallet/eudi-doc-architecture-and-reference-framework/pull/779) se nepodařilo potvrdit; API vrátilo 404.

## Praktické priority

1. Otestovat migraci Android Wallet Core 2.0.0 včetně aktualizace nad existujícími doklady a konfigurace registrace dokumentů do operačního systému.
2. Svázat souhlas s konkrétním požadavkem a ověřit správné chování při souběhu NFC a vzdálené prezentace i při výpadku relace.
3. Přidat regresní testy DCQL bez `claims`, pro `multiple: true`, překrývající se `credential_sets` a nepoužitelné credentialy.
4. Prověřit ochranu proti mix-up, práci s DPoP nonce a skutečný síťový formát token requestu.
5. Ověřit freshness seznamů důvěryhodných entit a validaci profilu přístupových certifikátů.
6. Testovat obnovu podpisového procesu, validaci callbacků a chování při uzamčení peněženky.

Rozsah: výběr sloučených a otevřených PR z organizace eu-digital-identity-wallet a kontrola dříve sledovaných položek; nejde o úplný audit přímých commitů ani všech pracovních návrhů. Rutinní aktualizace závislostí bez věcného dopadu jsou vynechány.
