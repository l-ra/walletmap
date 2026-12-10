---
title: "Otevře EUDI Wallet závoru? Vjezd do garáže s digitálním povolením"
description: "Jak by bezobslužná závora ověřovala vjezdové povolení z evropské peněženky, kdy by stačilo přiložit telefon a co musí provozovatel ověřit před pilotem."
pubDate: 2026-12-10
tags: [eudiw, eaa, arf, iso-18013-5, ux, bezpecnost]
draft: false
---

Řidič přijede k závoře, přiloží telefon a garáž ověří jeho vjezdové povolení. Pokud je platné, závora se otevře. [[EUDIW|Evropská peněženka digitální identity]] může v takovém scénáři předložit [[EAA|elektronické potvrzení atributů]]. Zda přiložení stačí bez dalšího potvrzení, závisí na tom, jak konkrétní peněženka podporuje předautorizaci a jak ji poskytovatel sladí s požadavky na prezentaci v blízkosti čtečky.

## Co závora ověřuje

Představme si soukromou garáž, kde právo vjezdu náleží držiteli povolení. Provozovatel je [[RP|spoléhající se strana]], zařízení u závory je její ověřovací instance. Povolení může mít formu nekvalifikovaného [[EAA]] ve formátu `mso_mdoc`. Závora potřebuje ověřit vydavatele, platnost, rozsah oprávnění a případně stav zneplatnění. Jméno, [[PID|státní identifikační údaje]] ani registrační značku vozidla pro tento model nepotřebuje. Pokud je nutný identifikátor pro zneplatnění, jeho rozsah může zůstat omezený na toto povolení.

## Jak by vypadal běžný průjezd

1. **První vjezd.** Řidič přiloží telefon nebo zahájí relaci pomocí QR kódu. Peněženka ověří příjemce a ukáže, že provozovatel Garáže A žádá o údaje z vjezdového povolení. Řidič v peněžence potvrdí sdílení údajů pro aktuální žádost, například tlačítkem **Sdílet**. Závora ověří prezentaci a otevře se.
2. **Nastavení pro další vjezdy.** Peněženka může při prvním vjezdu samostatně nabídnout nastavení předautorizace pro ověřeného příjemce a vybrané atributy. Řidič ji může aktivovat i později z detailu průjezdu v historii. Záznam může předvyplnit ověřeného příjemce, službu a identifikátory předaných atributů, pokud peněženka dokáže doložit, že příjemce úspěšně autentizovala. Uživatel zkontroluje rozsah údajů, účel a záměr provozovatele údaje uchovat. Pravidlo vědomě schválí, případně s dodatečnou biometrií, a může ho kdykoli upravit nebo odvolat. Pro garáž dává smysl omezit jeho platnost nejdéle do konce platnosti povolení. [Design Guide, § 3][arf-guide] · [ARF 3.0.0, příloha 2.02, požadavek DASH_03][arf-hlr]
3. **Opakovaný vjezd s předautorizací.** Po přiložení peněženka ověří aktuální žádost, najde pravidlo pro tuto službu a předá povolené atributy. Čtečka ověří prezentaci a dá povel k otevření. Peněženka hned po předání oznámí, co komu sdílela a které údaje si příjemce hodlá ponechat. Z oznámení lze předautorizaci odvolat. Stav „sdíleno“ potvrzuje předání údajů. O výsledku vjezdu informuje závora. [ARF 3.0.0, příloha 5.02, § 3][arf-guide]

Zkušenost u závory může mít tři podoby. **Samotné přiložení** předpokládá, že telefon umí zahájit relaci v daném stavu a politika peněženky uživatelskou autentizaci považuje za splněnou. **Otevření peněženky, biometrie a přiložení** umožňuje autentizaci při každém vjezdu a předautorizaci samotného předání. **Přiložení nebo QR kód a jedno potvrzení sdílení** je výchozí varianta pro pilot s peněženkou bez předautorizace. Pokud pravidlo vyprší, lze se vrátit ke stejnému ručnímu toku. [ARF 3.0.0, příloha 2.02, témata 6, 24 a 40][arf-hlr]

### Kdo určuje texty na obrazovce

**Popisky tlačítek a volbu předautorizace určuje peněženka.** Pro běžnou lokální prezentaci podle ISO/IEC 18013-5 profil EUDI Wallet nedefinuje pole, kterým by vydavatel nebo provozovatel garáže mohl předepsat jejich znění. Příloha 5.02 popisuje chování předautorizace a `RPA_07a` ponechává proces schválení pod kontrolou peněženky. Referenční Android i iOS čtou popisek **Sdílet** z vlastních lokalizačních zdrojů. Popisek přizpůsobený vjezdu by poskytovatel musel implementovat přímo v rozhraní peněženky. [ARF, příloha 2.02, téma 6][arf-hlr] · [Design Guide, § 3][arf-guide] · [Nařízení 2024/2982, příloha II][protocols] · [Android, obrazovka žádosti][android-button] · [iOS, obrazovka žádosti][ios-button]

**Vydavatel a provozovatel mohou dodat kontext žádosti.** Vydavatel může u konfigurace dokladu v metadatech [[OID4VCI]] uvést lokalizovaný název a popis dokladu v `credential_metadata.display` a názvy atributů v `credential_metadata.claims[].display`. Název dokladu může být například „Vjezdové povolení“. Provozovatel při registraci uvede název služby, například „Vjezd do Garáže A“, a účel použití údajů. ARF `RPA_06` pracuje s názvem služby z přístupového certifikátu a `RPA_10` s uživatelským popisem účelu z registračního certifikátu. Peněženka tak může vysvětlit, kdo údaje žádá a proč, i s obecným tlačítkem **Sdílet**. [OpenID pro vydávání ověřitelných dokladů, § 12.2.4 a příloha B.2][issuer-display] · [ARF, příloha 2.02, téma 6][arf-hlr] · [Registrace spoléhajících se stran][registration]

ARF `SUA_06` počítá s úpravou popisků schvalovacích tlačítek podle technické specifikace 12. Jde o zvláštní požadavek pro silnou autentizaci u elektronických plateb. Pro běžné vjezdové povolení se tento požadavek neuplatní. [ARF, příloha 2.02, téma 20][arf-hlr]

## Předpoklady

- **Vydání a ověřování povolení.** Peněženka a čtečka musí podporovat shodné schéma, atributy a formát povolení. Vydání lze řešit přes [[OID4VCI]]. Proximity prezentaci obslouží lokální tok podle ISO/IEC 18013-5 v evropském profilu. Ověřovatel kontroluje důvěru ve vydavatele a důkaz držení klíče svázaný s aktuální relací. [Prováděcí nařízení (EU) 2024/2977][issuance] · [Prováděcí nařízení (EU) 2024/2982][protocols]
- **Ověřený provozovatel a služba.** Provozovatel registruje službu a požadované atributy a vybaví čtečku přístupovým certifikátem [[WRPAC]]. Návrh má počítat také s registračním certifikátem [[WRPRC]]. Chce-li provozovatel omezit pravidlo na konkrétní garáž, musí ji peněženka umět rozpoznat z autentizované identity služby. [Prováděcí nařízení (EU) 2025/848 ve znění 2026/1730][registration]
- **Kompatibilní čtečka a telefon.** Referenční Android Wallet Core dokumentuje zahájení přes NFC a přenos přes Bluetooth Low Energy (BLE). Referenční iOS knihovna dokumentuje QR a BLE. Pro pilot na obou platformách je proto potřeba ověřit podporu NFC u cílové peněženky nebo vybavit závoru i možností číst QR kód z telefonu. [Referenční Android Wallet Core][android] · [Referenční přenosová knihovna pro iOS][ios]

## Rizika

- **Shoda režimu bez potvrzení.** Příloha 5.02 popisuje předautorizaci jako volitelnou možnost i pro proximity. Požadavky `ProxId_03` a `ProxId_04` v příloze 2.02 současně požadují zobrazení konkrétní žádosti a vyžádání schválení před předáním. Čl. 3 bod 9 písm. b) nařízení 2024/2982 vyžaduje ověření schválení prezentace a výslovně neřeší, zda lze použít dříve udělené schválení. Referenční aplikace dokumentují ruční akci *Share*. Režim bez potvrzení proto vyžaduje ověření podpory i posouzení shody u konkrétní peněženky. [Design Guide, § 3][arf-guide] · [ARF, téma 24][arf-hlr] · [Konsolidované znění nařízení 2024/2982][protocols] · [Referenční aplikace pro Android][android-app] · [Referenční aplikace pro iOS][ios-app]
- **Podvržená čtečka, přenos relace a rozšíření žádosti.** Peněženka automaticky sdílí pouze při shodě ověřeného příjemce, služby a rozsahu pravidla. Volitelný atribut navíc zůstane nesdílený. Nový povinný atribut vyžaduje ruční posouzení žádosti, pokud je přípustná. Vazba na relaci chrání proti opětovnému použití odpovědi. Samotné NFC nebo BLE neposkytuje spolehlivý důkaz, že relace nebyla přenesena na jiné místo. [Design Guide, § 3][arf-guide] · [Bezpečnostní doporučení referenční implementace][relay]
- **Odvolání a provoz bez sítě.** Odvolání předautorizace vypne automatické sdílení. Zneplatnění povolení musí samostatně zohlednit závora. Pokud čtečka pracuje bez sítě, potřebuje místní důvěryhodné klíče a pravidla pro stáří údajů o platnosti a zneplatnění. [ARF 3.0.0, kapitola 6.6.3][trust]
- **Soukromí záznamů o průjezdu.** Stabilní identifikátor a čas průjezdu mohou umožnit sledování pohybu. Provozovatel potřebuje zdůvodnit rozsah a dobu uchování svých záznamů. Oznámení v peněžence má odpovídat údajům, které provozovatel deklaruje. [Design Guide, § 3][arf-guide]
- **Rychlost a dostupnost u závory.** Ze sedadla řidiče je potřeba ověřit dosah čtečky, první i opakovaný průjezd, chování při zamčeném telefonu, přechod z NFC na BLE a četnost druhého přiložení. Pro pilot lze zvolit například cíl, aby 95 % úspěšných pokusů od přiložení nebo načtení QR po povel závoře trvalo nejvýše pět sekund. Jde o navrženou hranici k ověření. Vedle času má pilot sledovat i podíl neúspěšných pokusů a použitelnost náhradního vstupu.

Pilot může začít standardním potvrzením každé prezentace. Jakmile poskytovatel doloží podporu předautorizace pro dané povolení, lze na stejné čtečce porovnat oba průběhy. Pokud provozovatel potřebuje samotné přiložení od začátku, může peněženku použít při registraci oprávnění a pro každodenní vjezd vydat samostatný mobilní přístupový klíč.

[arf-guide]: https://eudi.dev/3.0.0/annexes/annex-5/annex-5.02-design-guide-data-sharing-scenarios/
[arf-hlr]: https://eudi.dev/3.0.0/annexes/annex-2/annex-2.02-high-level-requirements-by-topic/
[issuance]: https://eur-lex.europa.eu/legal-content/CS/TXT/?uri=CELEX%3A02024R2977-20260811
[protocols]: https://eur-lex.europa.eu/legal-content/CS/TXT/?uri=CELEX%3A02024R2982-20260811
[registration]: https://eur-lex.europa.eu/legal-content/CS/TXT/?uri=CELEX%3A02025R0848-20260811
[android]: https://docs.eudi.dev/latest/build/build-your-wallet/android/library-level/
[ios]: https://github.com/eu-digital-identity-wallet/eudi-lib-ios-iso18013-data-transfer
[android-app]: https://github.com/eu-digital-identity-wallet/eudi-app-android-wallet-ui#proximity-flow
[ios-app]: https://github.com/eu-digital-identity-wallet/eudi-app-ios-wallet-ui#proximity-flow
[relay]: https://github.com/eu-digital-identity-wallet/eudi-app-android-wallet-ui/blob/main/wiki/GO_LIVE.md
[trust]: https://eudi.dev/3.0.0/main/06-trust-model/
[issuer-display]: https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0-final.html
[android-button]: https://github.com/eu-digital-identity-wallet/eudi-app-android-wallet-ui/blob/aef2910e0870c17a1c00f3f4c7937a14d9d286de/common-feature/src/main/java/eu/europa/ec/commonfeature/ui/request/RequestScreen.kt#L147
[ios-button]: https://github.com/eu-digital-identity-wallet/eudi-app-ios-wallet-ui/blob/5dab8362a5906991fe6c3d223f43da35e26c2f8d/Modules/feature-common/Sources/UI/Request/BaseRequestView.swift#L370
