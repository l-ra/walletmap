---
title: "Týdenní EUDI Wallet přehled — 23.–30. listopadu 2026"
description: "Trust LoTE, minimalizace údajů v OpenID4VP, deferred issuance, SD-JWT VC conformance a vývoj ARF Topic AA pro SCA."
pubDate: 2026-11-30
tags: [arf, tydenni-prehled, oid4vp, oid4vci, trust, security, sd-jwt-vc]
draft: false
---

Týden **23.–30. listopadu 2026** přinesl hlavně změny v autentizaci signerů [[LoTE]], minimalizaci údajů při prezentaci, řízení deferred issuance a konformačních testech [[SD-JWT-VC]]. V [[EUDIW]] ekosystému zároveň pokračuje práce na ARF Topic AA pro Strong Customer Authentication (SCA), která je relevantní zejména pro bankovní use-cases.

## ARF a technické specifikace

### ARF Topic AA: Strong Customer Authentication — otevřený návrh

[ARF #778](https://github.com/eu-digital-identity-wallet/eudi-doc-architecture-and-reference-framework/pull/778) aktualizuje discussion paper Topic AA po třetím jednání focus group. Verze 0.95 míří do dalšího připomínkového kola EDICG.

Pro banky plánující použití [[EUDIW]] pro SCA jde o důležitý dokument ke sledování, ale zatím nejde o sloučenou normativní změnu ARF.

Ve sledovaném období nebyla identifikována nová věcná sloučená revize TS5 ani změna datového modelu registračních certifikátů.

## Sloučené změny

### Trust model: autentizace signerů [[LoTE]] na iOS

[ISO 18013 Security #154](https://github.com/eu-digital-identity-wallet/eudi-lib-ios-iso18013-security/pull/154) zavádí povinnou autentizaci signerů [[LoTE]] vůči nakonfigurovaným důvěryhodným certifikátům nebo certifikačním autoritám. Stejná politika platí pro seznamy stažené standardním mechanismem i přes vlastní loader.

Navazující změny zahrnují [Wallet Kit #598](https://github.com/eu-digital-identity-wallet/eudi-lib-ios-wallet-kit/pull/598) a [iOS Wallet UI #637](https://github.com/eu-digital-identity-wallet/eudi-app-ios-wallet-ui/pull/637), které integrují novou trust konfiguraci a trusted-list signer certificate.

**Dopad:** trust anchory signera [[LoTE]] musí pocházet z nezávislého důvěryhodného zdroje. Samotný podpis seznamu není dostačující, pokud signer není důvěryhodně ukotven.

### [[OID4VP]]: výběr credentialů a minimalizace údajů

[iOS Wallet UI #634](https://github.com/eu-digital-identity-wallet/eudi-app-ios-wallet-ui/pull/634) umožňuje uživateli vybrat konkrétní credentialy při DCQL query s `multiple: true`. Dříve bylo možné přijmout nebo odmítnout celou skupinu odpovídajících credentialů.

[iOS Wallet UI #635](https://github.com/eu-digital-identity-wallet/eudi-app-ios-wallet-ui/pull/635) přidává výběr konkrétního dokumentu také do Digital Credentials API. [Android Wallet UI #784](https://github.com/eu-digital-identity-wallet/eudi-app-android-wallet-ui/pull/784) odstraňuje z consent obrazovky možnosti, které nelze skutečně splnit dostupnými credentialy.

**Dopad:** DCQL matching, uživatelský výběr a výsledná prezentace musí používat konzistentní datový model. Wallet nesmí automaticky odeslat všechny odpovídající dokumenty jen proto, že [[Verifier]] povoluje vícenásobnou prezentaci.

### [[OID4VCI]]: správné řízení deferred issuance

Na obou platformách byl přepracován mechanismus získávání odložených credentialů: [Android Wallet UI #786](https://github.com/eu-digital-identity-wallet/eudi-app-android-wallet-ui/pull/786) a [iOS Wallet UI #639](https://github.com/eu-digital-identity-wallet/eudi-app-ios-wallet-ui/pull/639).

Původní implementace prováděly polling v pevném intervalu a byly závislé na zobrazení seznamu dokumentů. Nově je polling řízen samostatným schedulerem nebo work managerem a respektuje interval požadovaný vydavatelem.

**Dopad:** deferred issuance má být řízeno podle jednotlivých transakcí a doporučeného intervalu issueru, nikoli podle životního cyklu UI.

### [[OID4VCI]]: rozšiřitelné autorizační požadavky

[Wallet Kit #597](https://github.com/eu-digital-identity-wallet/eudi-lib-ios-wallet-kit/pull/597) přidává podporu dodatečných parametrů authorization requestu podle [[OID4VCI]] 1.0, kapitoly 5.1.3.

To umožňuje interoperabilitu s issuery, jejichž autorizační proces vyžaduje další parametry nad rámec základního protokolu.

### [[SD-JWT-VC]]: menší riziko odvozování struktury atributů

[JVM SD-JWT #534](https://github.com/eu-digital-identity-wallet/eudi-lib-jvm-sdjwt-kt/pull/534) opravuje řazení digestů v poli `_sd`. Digesty jsou nově řazeny nezávisle na tom, zda byly přidány decoy digesty, takže pořadí nemá prozrazovat původní pořadí atributů.

Jde o malou implementační změnu s přímým dopadem na ochranu soukromí.

### Ochrana osobních údajů v logování

[iOS Wallet Kit #594](https://github.com/eu-digital-identity-wallet/eudi-lib-ios-wallet-kit/pull/594) a [#595](https://github.com/eu-digital-identity-wallet/eudi-lib-ios-wallet-kit/pull/595) odstraňují z issuance logů OAuth access tokeny, autorizační kódy a obsah vydaných credentialů. Změny byly integrovány také do referenční aplikace přes [iOS Wallet UI #630](https://github.com/eu-digital-identity-wallet/eudi-app-ios-wallet-ui/pull/630).

### Nových 27 konformačních testů [[SD-JWT-VC]]

[Functional Conformance Assessment #98](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/pull/98) přidává 14 testů zpracování credentialu a [#99](https://github.com/eu-digital-identity-wallet/eudi-doc-functional-conformance-assessment/pull/99) dalších 13 testů integrity credentialu.

Testy pokrývají zejména JOSE header `typ`, claim `vct`, povinně nezakrývané atributy, Type Metadata, issuer signature, certifikátový řetězec `x5c` a validaci disclosure digestů.

**Dopad:** nové testy je vhodné promítnout do vlastních regresních a konformačních sad walletů i issuerů.

## Otevřené návrhy

### ARF / SCA

[ARF #778](https://github.com/eu-digital-identity-wallet/eudi-doc-architecture-and-reference-framework/pull/778) zůstává otevřený a připravuje Topic AA v0.95 pro další připomínky.

### [[OID4VP]]

[JVM OpenID4VP #538](https://github.com/eu-digital-identity-wallet/eudi-lib-jvm-openid4vp-kt/pull/538) opravuje client-prefix matching u vícenásobně podepsaných Digital Credentials API requestů. [Wallet Kit #601](https://github.com/eu-digital-identity-wallet/eudi-lib-ios-wallet-kit/pull/601) řeší respektování error-dispatch policy při kontrole reader certifikátu a [#600](https://github.com/eu-digital-identity-wallet/eudi-lib-ios-wallet-kit/pull/600) navrhuje vracet `access_denied` místo timeoutu u nezpracovatelného požadavku.

### [[OID4VCI]]

[Android Wallet Core #487](https://github.com/eu-digital-identity-wallet/eudi-lib-android-wallet-core/pull/487) přidává validaci `iss` podle RFC 9207. [JVM OpenID4VCI #635](https://github.com/eu-digital-identity-wallet/eudi-lib-jvm-openid4vci-kt/pull/635) izoluje nevalidní credential configurations v issuer metadata a [#636](https://github.com/eu-digital-identity-wallet/eudi-lib-jvm-openid4vci-kt/pull/636) řeší `authorization_expires_in`.

### Status List

[Statium #107](https://github.com/eu-digital-identity-wallet/eudi-lib-kmp-statium/pull/107) připravuje podporu Token Status List draft-20, včetně změn status typů, kontroly indexů, CBOR tagů a historical resolution.

### Trust a [[WSCD]]

[ETSI #226](https://github.com/eu-digital-identity-wallet/eudi-lib-kmp-etsi-1196x2/pull/226) rozšiřuje konfiguraci [[LoTE]] na iOS. [ISO Security #155](https://github.com/eu-digital-identity-wallet/eudi-lib-ios-iso18013-security/pull/155) řeší access-control policy při vytváření Secure Enclave klíčů pro [[WSCD]] scénáře.

### [[SD-JWT-VC]] a mandatory claims

[Swift SD-JWT #193](https://github.com/eu-digital-identity-wallet/eudi-lib-sdjwt-swift/pull/193) zpřístupňuje podatributy požadované claim path. [Android Wallet Core #457](https://github.com/eu-digital-identity-wallet/eudi-lib-android-wallet-core/pull/457) a [iOS Wallet Kit #520](https://github.com/eu-digital-identity-wallet/eudi-lib-ios-wallet-kit/pull/520) řeší odmítání credentialů s chybějícími mandatory claims.

## Praktický dopad pro implementátory

1. **Trust:** explicitně nakonfigurujte důvěryhodné signery [[LoTE]] a oddělte jejich root-of-trust od distribuovaného seznamu.
2. **Privacy:** auditujte DCQL matching a ověřte, že wallet odesílá pouze uživatelem vybrané credentialy a atributy.
3. **Conformance:** zařaďte 27 nových [[SD-JWT-VC]] testů do regresního testování.
4. **Logging:** ověřte, že access tokeny, authorization codes a obsah credentialů nekončí v produkčních logách.
5. **Issuance:** deferred [[OID4VCI]] transakce plánujte samostatně a respektujte interval issueru.
6. **Status:** sledujte přechod na Token Status List draft-20.
7. **Bankovní SCA:** sledujte ARF Topic AA v0.95; zatím nejde o normativní baseline.

Celkově pokračuje trend od implicitních bezpečnostních předpokladů k explicitní trust konfiguraci, přesnému řízení disclosure a systematickému konformačnímu testování.
