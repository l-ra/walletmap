---
title: "Kde jsou klíče evropských peněženek? Srovnání národních implementací"
description: "Prosincový technický přehled ochrany klíčů PID a atributových atestací: lokální keystore, vzdálené WSCD, autentizace uživatele, WIA a KA, offline prezentace a obnova identity v evropských peněženkách."
pubDate: 2026-12-03
tags: [eudiw, wscd, pid, eaa, wia, ka, bezpecnost, architektura, eu-staty, sca]
draft: false
---

Evropská digitální peněženka nemusí mít všechny soukromé klíče v telefonu. Německý projekt ukládá do telefonu zašifrované klíče, které lze použít pouze ve vzdáleném hardwarovém bezpečnostním modulu (HSM). Nizozemský projekt uchovává podobně chráněné klíče na serveru. Dánský AltID naopak podepisuje přímo v mobilním zařízení. Švédský prototyp zkouší autentizaci uživatele ke vzdálené kryptografické službě pomocí protokolu OPAQUE.

Rozdíly nejsou jen implementační detail. Určují dostupnost digitální identity při výpadku infrastruktury, bezpečnost bankovních autentizačních prostředků, možnosti migrace telefonu i to, jaká metadata o používání peněženky mohou vznikat na serveru.

Přehled zachycuje veřejné podklady k **3. prosinci 2026** a navazuje na [listopadový přehled stavu implementací ve 27 zemích](/clanky/eudiw-stav-implementace-eu-2026-11-23/) a [přehled bezpečnostních vlastností atestací](/clanky/nastaveni-atestaci-eudiw/). Zaměřuje se na projekty s dostupnými technickými podklady, nikoli na úplný inventář trhu. Důsledně odlišuje národní produkční aplikace, evropské testovací implementace, technické specifikace a certifikační profily. Tvrzení o konkrétním prototypu samo o sobě nedokládá certifikaci produkční [[EUDIW]].

## 1. Co vlastně peněženka chrání

Peněženka používá několik skupin kryptografických klíčů. Každá může mít jiné úložiště, způsob autorizace a životnost.

| Klíč | Účel |
| --- | --- |
| Dlouhodobý klíč instance | Registrace a autentizace konkrétní aplikace vůči jejímu poskytovateli. |
| Klíč [[WIA]] | Autentizace klienta vůči autorizačnímu serveru vydavatele. |
| DPoP klíč | Kryptografická vazba OAuth access a refresh tokenů. |
| Klíč držitele [[PID]] | Důkaz držení při vydání a prezentaci osobních identifikačních údajů. |
| Klíč držitele [[EAA]] | Důkaz držení jiné atributové atestace, například bankovního autentizačního prostředku. |
| Klíč poskytovatele peněženky | Podepisování atestací instance a klíčů; není klíčem držitele. |

Wallet Secure Cryptographic Application (WSCA) je aplikační vrstva, která řídí kryptografické operace a přístup ke [[WSCD]]. Fyzické úložiště může být uvnitř zařízení, externí nebo vzdálené. Běžný hardwarově podporovaný mobilní keystore nemusí automaticky splňovat požadavky na certifikované [[WSCD]].

U lokální architektury zůstává klíč držitele v telefonu (například Android StrongBox, Trusted Execution Environment nebo Apple Secure Enclave). U vzdálené architektury vzniká a používá se v serverovém HSM. Telefon může uchovávat jeho identifikátor nebo kryptograficky zabalený klíč, nikoli použitelný privátní klíč v otevřené podobě.

**Umístění zabaleného klíče není totéž co místo provedení podpisu.** Zabalený klíč v telefonu neznamená, že telefon umí podepisovat offline. Je-li rozbalení možné pouze v HSM, musí být tento HSM dostupný.

## 2. Atestace instance a atestace klíče

Podle evropské technické specifikace TS3 a prováděcího nařízení (EU) 2026/1731 jde o dvě odlišné atestace v rámci [[WUA]]:

- [[WIA]] vypovídá o důvěryhodnosti instance aplikace a slouží k autentizaci klienta při vydávání.
- [[KA]] dokládá bezpečnostní vlastnosti konkrétních klíčů a kryptografického úložiště. Uplatňuje se při vydávání kryptograficky vázaných credentialů, nejen [[PID]].

Vydavatel prostřednictvím metadat [[OID4VCI]] může uvést požadavek na atestaci klíče. V [[KA]] jsou podstatné zejména `attested_keys`, `key_storage`, `user_authentication`, `certification` a `key_storage_status`. Hodnota `iso_18045_high` označuje deklarovanou odolnost proti útokům, nikoli přímo topologii úložiště. Samotná hodnota tedy nerozlišuje lokální a vzdálené řešení a není náhradou ověření důvěryhodnosti vydavatele atestace a rozsahu certifikace.

Ani kryptografická vazba na klíč, ani DPoP samy nedokládají hardwarovou ochranu. DPoP je důkaz držení klíče svázaného s OAuth tokenem, nikoli atestace jeho vlastností. Vzdálený klíč navíc nemusí být trvale vázán na jediný fyzický telefon, pokud architektura umožňuje řízenou migraci účtu.

[TS3 – Wallet Unit Attestation](<https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/blob/main/docs/technical-specifications/ts3-wallet-unit-attestation.md>) · [Nařízení 2026/1731](<https://eur-lex.europa.eu/eli/reg_impl/2026/1731/oj>) · [OpenID4VCI 1.0](<https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html>) · [RFC 9449 – DPoP](<https://www.rfc-editor.org/rfc/rfc9449.html>)

<details>
<summary>Životnost, revokace a předgenerování</summary>

Technická expirace [[WIA]] musí nastat před uplynutím 24 hodin od ověření integrity instance. U [[KA]] technickou životnost určuje poskytovatel. Při předání musí zbývat nejméně 31 dní garantované dostupnosti příslušného revokačního stavu; vydavatel může signalizovat preferovanou delší dobu.

Podle LC_GEN-3 musí technická platnost [[PID]] skončit před oběma termíny `client_status.exp` a `key_storage_status.exp`. U dlouhodobých identifikačních credentialů se jejich revokační stav odvozuje i od revokace instance a úložiště klíče. Expirace krátkodobé atestace sama o sobě neznamená revokaci již vydaného credentialu. Pro vydavatele je důležité odlišit nedostupnost revokační informace od skutečné revokace.

Při použití důkazu typu `jwt` lze za splnění pravidel platnosti a použití připravit atestované klíče předem; čerstvý důkaz pro vydavatele podepíše klient. U typu `attestation` je nonce vydavatele přímo uvnitř [[KA]], takže předvydaná atestace bez této výzvy nestačí. Ani jedna z variant neodstraní závislost na vzdáleném HSM při pozdější prezentaci, pokud se v něm používá klíč držitele.

[TS3](<https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/blob/main/docs/technical-specifications/ts3-wallet-unit-attestation.md>) · [Německý blueprint, Wallet and Key Attestations](<https://bmi.usercontent.opencode.de/eudi-wallet/eidas-2.0-architekturkonzept/content/ecosystem-concepts/crosscutting-concepts/Wallet-Attestations/>)

</details>

## 3. Německo – d-you: vzdálené klíče v telefonu v zabalené podobě

**Doložení:** detailní architektura národní peněženky, otevřený kód a testovací implementace; nikoli potvrzení finální certifikace.

Německý model používá vzdálené HSM pro [[PID]] a pro klíč dlouhodobého refresh tokenu. Každý člen dávky identifikačních credentialů má vlastní klíč. HSM vytvoří klíčový pár a zabalí soukromý klíč pod interním master key. WSCA přidá autentizovanou kryptografickou obálku vázanou na účet konkrétní instance. Výsledný objekt je uložen v telefonu; při podpisu je předán zpět do kryptografické služby. HSM tak nemusí trvale uchovávat všechny jednotlivé soukromé klíče ve své interní paměti.

Přístup je založen na dvou faktorech: hardwarovém autentizačním klíči telefonu a znalosti šestimístného PINu. PIN se nepředává jako heslo: aplikace z něj s lokálním saltem odvodí podpisový klíč pomocí PBKDF2-HMAC-SHA256 (120 000 iterací) a výběru platného skaláru P-256. Důkaz je šifrován vůči WSCA, která uchovává chráněnou podobu veřejného PIN klíče, omezuje počet pokusů a vydává krátkodobou PIN relaci. Klíče credentialů tak zůstávají nezávislé na autentizačních klíčích.

Národní řešení počítá s lokálními klíči pro ostatní [[EAA]]. Německý blueprint výslovně konstatuje, že aktuální implementace vystavuje [[KA]] pro vzdálené klíče, nikoli pro lokální keystore. Podpora lokální atestace je evidována v roadmapě Android aplikace. Nelze proto zaměnit kryptografickou vazbu credentialu na lokální klíč s možností prokázat jeho bezpečnostní vlastnosti standardizovanou atestací.

<details>
<summary>Životnost identity a automatické doplňování</summary>

Dokumentace popisuje přibližně dvouměsíční identifikační credentialy a samostatný DPoP-vázaný refresh token s životností 720 dní. Prvotní identifikace prostřednictvím německé elektronické občanky může být po tuto dobu využita k opětovnému vydávání dalších dávek. Při obnově se znovu získávají atestace a nové klíče credentialů; po expiraci refresh oprávnění je nutná nová identifikace.

Dokumentovaný [[KA]] vytvořený vzdálenou WSCA má technickou platnost deset minut. Německá architektura pracuje s krátkodobou [[WIA]] a samostatnou údržbou revokačního stavu. Časové parametry jsou vlastností konkrétní verze řešení, nikoli obecným evropským limitem.

</details>

Z pohledu provozu nelze [[PID]] s tímto vzdáleným klíčem prezentovat bez spojení s kryptografickou službou. Oddělení samotného credentialu od služby podepisování může omezit objem dat, které server vidí; časové a účtové údaje o kryptografických operacích však mohou vznikat i bez přístupu k prezentovaným atributům.

**Podklady:** [Kryptografická architektura a životnost](<https://bmi.usercontent.opencode.de/eudi-wallet/wallet-development-documentation-public/latest/architecture-concept/02-architecture/03-cryptography.html>) · [Remote WSCA – ochrana přístupu a PIN](<https://bmi.usercontent.opencode.de/eudi-wallet/wallet-development-documentation-public/latest/architecture-concept/05-remote-wsca/01-remote-wsca.html>) · [Vydávání identity](<https://bmi.usercontent.opencode.de/eudi-wallet/wallet-development-documentation-public/latest/architecture-concept/03-data-flows/21-pid-issuance.html>) · [Blueprint atestací](<https://bmi.usercontent.opencode.de/eudi-wallet/eidas-2.0-architekturkonzept/content/ecosystem-concepts/crosscutting-concepts/Wallet-Attestations/>) · [Android roadmapa](<https://github.com/german-national-wallet/issues-tracker-android>) · [Zdrojové kódy](<https://github.com/german-national-wallet>)

## 4. Itálie – IT-Wallet: oddělení identity High od lokálních atestací

**Doložení:** národní technická specifikace verze 1.5.0 a dostupné zdrojové kódy souvisejících komponent. Nejde o ověření konkrétní produkční konfigurace.

Italský profil vyžaduje vzdálený HSM pro evropský [[PID]] na úrovni záruky High. Klíče národního IT-Wallet ID a ostatních kryptograficky vázaných [[EAA]] jsou v popsaném profilu uloženy v lokálním hardwarově podporovaném keystore. Pro oba typy úložišť se požaduje [[KA]], což je důležitý rozdíl proti nynějšímu německému řešení.

Dlouhodobý hardwarový klíč instance chrání registraci aplikace; oddělené klíče slouží pro autentizaci klienta, OAuth a vazbu credentialů. Na Androidu poskytuje nativní Key Attestation důkazy o konkrétním klíči. Na iOS se využívá platformní ověření integrity a kryptografické svázání s předkládanými klíči; tato konstrukce nemá automaticky stejné garance jako přímá atestace libovolného klíče.

Specifikace vyžaduje ověření uživatele (PIN či biometrie) před použitím chráněného klíče. Přesný produkční protokol autorizace vzdáleného HSM nebyl doložen. Běžný lokální keystore není v tomto profilu ekvivalentem úložiště s odolností High. Banka tak nemůže z pouhé existence lokální [[KA]] usuzovat na splnění svých nejvyšších bezpečnostních požadavků.

Pro vydání evropského [[PID]] dokumentace počítá s CieID na úrovni High. Automatická aktualizace credentialu pomocí refresh tokenu podle popsaných pravidel neprodlužuje původní expiraci; po ní následuje nové ověření uživatele. Obdoba německého dlouhodobého oprávnění k doplňování identifikačních credentialů nebyla potvrzena.

**Podklady:** [IT-Wallet 1.5.0 – požadavky](<https://italia.github.io/eid-wallet-it-docs/releases/1.5.0/en/wallet-solution-requirements.html>) · [Komponenty](<https://italia.github.io/eid-wallet-it-docs/releases/1.5.0/en/wallet-solution-components.html>) · [Mobilní instance](<https://italia.github.io/eid-wallet-it-docs/releases/1.5.0/en/mobile-application-instance.html>) · [Testovací matice](<https://italia.github.io/eid-wallet-it-docs/releases/1.5.0/en/test-plans-wallet-provider.html>) · [Specifikace](<https://github.com/italia/eid-wallet-it-docs>) · [Katalog komponent PagoPA](<https://pagopa.github.io/digital-identity-wallet/>)

## 5. Nizozemsko – NL Wallet: serverové zabalené klíče a dvojitě podepsané instrukce

**Doložení:** veřejná architektura a zdrojový kód verze 0.7.2, vývojová implementace.

NL Wallet používá vzdálené kryptografické služby pro klíče držitele. Na rozdíl od Německa jsou zabalené soukromé klíče ukládány v databázi backendu. Telefon pracuje s identifikátory klíčů. Tento model se uplatňuje i u dalších credentialů vydávaných prostřednictvím popsané implementace.

Přístup k serverovým operacím je řízen instrukcemi podepsanými dvěma klíči: hardwarovým klíčem zařízení a klíčem odvozeným z PINu. Backend kontroluje oba podpisy, challenge a pořadí instrukcí. Veřejný PIN klíč je na serveru šifrován a jeho vazba na certifikát peněženky je chráněna HMAC.

<details>
<summary>Detail odvození a ochrany PIN klíče</summary>

Při registraci se generuje náhodné 256bitové tajemství, označované v kódu jako `pin_salt`. V HKDF-SHA256 plní funkci vstupního tajného materiálu (IKM), PIN je parametr `info` a skutečný parametr salt funkce HKDF je prázdný. Čtyřicetibajtový výstup se redukuje modulo řád křivky P-256 minus jedna a přičte se jedna, aby vznikl platný nenulový skalár. Klíč se vytváří v paměti aplikace pro podpis a následně se odstraňuje.

Ochrana tajemství je vícevrstvá:

1. `pin_salt` je součástí registračních údajů v databázi SQLCipher.
2. Databáze je chráněna náhodným 256bitovým klíčem, uloženým spolu se samostatným databázovým saltem v šifrovaném souboru.
3. Tento soubor chrání platformní keystore: na Androidu AES-256-GCM s preferencí StrongBoxu, na iOS klíč Secure Enclave a ECIES s AES-GCM.

Androidová konfigurace ochranného klíče nevyžaduje při jeho použití samostatnou autentizaci uživatele (`setUserAuthenticationRequired(false)`). Na iOS je přístup omezen na odemčené zařízení a klíč nelze přenést na jiné zařízení. Nejde tedy o hardwarově vynucené ověřování PINu peněženky při čtení saltu.

Konstrukce chrání zejména data v klidu a proti prostému přenesení souborů. Pokud by však došlo ke kompromitaci aplikačního kontextu a k získání tajemství spolu s ověřitelným veřejným PIN klíčem, nízká entropie šestimístného PINu a rychlá HKDF umožňují offline ověřování kandidátů. Samostatný hardwarový faktor a další kontroly backendu přesto zůstávají relevantní. Jde o důsledek rozboru konstrukce, nikoli výsledek penetračního testu.

[Odvození klíče v Rustu](<https://github.com/MinBZK/nl-wallet/blob/v0.7.2/wallet_core/wallet/src/pin/key.rs>) · [HKDF](<https://github.com/MinBZK/nl-wallet/blob/v0.7.2/wallet_core/lib/crypto/src/utils.rs>) · [Registrační data](<https://github.com/MinBZK/nl-wallet/blob/v0.7.2/wallet_core/wallet/src/storage/data.rs>) · [Databázové úložiště](<https://github.com/MinBZK/nl-wallet/blob/v0.7.2/wallet_core/wallet/src/storage/database_storage.rs>) · [Šifrovaný soubor klíče](<https://github.com/MinBZK/nl-wallet/blob/v0.7.2/wallet_core/wallet/src/storage/key_file.rs>) · [Android](<https://github.com/MinBZK/nl-wallet/blob/v0.7.2/wallet_core/wallet/platform_support/android/src/main/kotlin/nl/rijksoverheid/edi/wallet/platform_support/keystore/encryption/EncryptionKey.kt>) · [iOS](<https://github.com/MinBZK/nl-wallet/blob/v0.7.2/wallet_core/wallet/platform_support/ios/PlatformSupport/HWKeyStore/SecureEnclaveKey/SecureEnclaveKey.swift>)

</details>

Verze 0.7.2 podporuje atestace klíčů s důkazem typu `attestation` v [[OID4VCI]]. Pro obnovu a migraci identity dokumentuje identifikaci přes DigiD a národní atribut `recovery_code`. Vzdálené klíče mohou usnadnit řízenou migraci účtu bez přesunu soukromého klíče mezi telefony. Z toho ale nelze odvodit, že každý vydavatel dovolí migraci již vydaného credentialu, ani že se při migraci zachová jeho revokační stav.

**Podklady:** [Architektura NL Wallet 0.7.2](<https://minbzk.github.io/nl-wallet/v0.7.2/>) · [Instrukce Wallet Backend](<https://minbzk.github.io/nl-wallet/v0.7.2/architecture/use-cases/wallet-provider-instruction.html>) · [Vydávání](<https://minbzk.github.io/nl-wallet/v0.7.2/architecture/use-cases/issuance-with-openid4vci.html>) · [Obnova a migrace](<https://minbzk.github.io/nl-wallet/v0.7.2/architecture/use-cases/recovery_usecases.html>) · [Release notes](<https://minbzk.github.io/nl-wallet/v0.7.2/release-notes/v0.7.2.html>) · [Zdrojový kód](<https://github.com/MinBZK/nl-wallet/tree/v0.7.2>)

## 6. Dánsko – AltID: lokální podepisování

**Doložení:** produkční národní peněženka a veřejná architektonická dokumentace; dosud neověřený rozsah certifikace evropského identifikačního profilu High.

AltID ukládá klíče credentialů přímo do telefonu: StrongBox nebo TEE na Androidu, Secure Enclave na iOS. Backend kontroluje klíče a vydává atestaci, avšak podpis prezentace vzniká v zařízení. Serverová HSM pro podpis vydavatele nelze zaměňovat se vzdáleným úložištěm klíčů držitelů.

Interní registrační objekt označovaný v dánské dokumentaci jako Wallet Unit Attestation je směňován za pětiminutovou [[WIA]]; dánská WKA (atestace klíče) má také platnost pět minut. Při aktivaci se používá NemLog-in a uživatel může mít jednu aktivní instanci. Národní aplikace nabízí časově omezené podepsané QR prezentace ve formátu ISO mdoc vytvářené přímo v zařízení. Věkové credentialy jsou vydávány v jednorázových dávkách; obnovení identifikačního dokladu je samostatný proces.

Jde o konkrétní důkaz realizovatelnosti lokálního modelu v národním provozu. Zatím však nelze tvrdit, že stejný keystore bude akceptován jako certifikované úložiště pro evropský [[PID]] na úrovni High.

**Podklady:** [Baggrund om AltID, str. 14–19](<https://digst.dk/media/1twiba03/baggrund-om-altid.pdf>) · [Technická integrace](<https://digst.dk/it-loesninger/altid/organisationer/teknisk-integration/>) · [Zdrojové kódy](<https://www.digitaliser.dk/altid/kildekode>)

## 7. Švédsko – Digg: vzdálené klíče a OPAQUE

**Doložení:** aktuální vývojový kód a spustitelné integrační prostředí, nikoli certifikovaná produkční peněženka.

Švédská Android aplikace obsahuje implementaci `HsmProofSigner` pro vytváření, používání a mazání vzdálených klíčů credentialů. V telefonu je samostatný klíč zařízení v Android Keystore a klíč pro ECDH používaný při PIN stretchingu.

Namísto přímého ověřování podpisu klíčem odvozeným z PINu, jak je tomu v Německu a Nizozemsku, zde klient navazuje autentizovanou relaci pomocí **OPAQUE**, rozšířeného password-authenticated key exchange (aPAKE), standardizovaného v RFC 9807. Cílem je autentizace bez přímého předání PINu serveru a odvození klíče relace. Konkrétní integrace kombinuje protokol s klíči zařízení a vzdálenou kryptografickou službou.

Backend je rozdělen na gateway a HSM workery. Operace mohou být zpracovány asynchronně. V demonstrační konfiguraci se používá SoftHSM a referenční evropský vydavatel identity s Keycloakem. Národní produkční parametry a politika ukládání klíčů ostatních typů atestací zatím nejsou potvrzeny.

<details>
<summary>Co je již implementováno u atestací a co zatím chybí</summary>

Ve zveřejněném testovacím prostředí má [[WIA]] nastavenou platnost 60 minut a údržbu statusu 365 dní. Služba pro [[KA]] používá výchozí technickou platnost 24 hodin a statusovou dobu 365 dní. Bezpečnostní hodnoty `iso_18045_high` a certifikační odkaz jsou v prohlédnutém kódu nastavené staticky; část revokačních údajů je pouze placeholder. Z toho nelze usuzovat na skutečnou certifikaci, individuální revokaci ani ověřenou odolnost klíče. Kontrola celého řetězce dalších komponent nebyla provedena.

[Služba atestace instance](<https://github.com/diggsweden/wallet-provider/blob/main/src/main/java/se/digg/wallet/provider/domain/service/WalletInstanceAttestationService.java>) · [Služba atestace klíčů](<https://github.com/diggsweden/wallet-provider/blob/main/src/main/java/se/digg/wallet/provider/domain/service/KeyAttestationService.java>) · [Konfigurace ekosystému](<https://github.com/diggsweden/wallet-ecosystem/blob/main/docker-compose.yaml>)

</details>

**Podklady:** [HsmProofSigner.kt](<https://github.com/diggsweden/wallet-app-android/blob/main/core/crypto/src/main/java/se/digg/wallet/core/crypto/HsmProofSigner.kt>) · [KeystoreManager.kt](<https://github.com/diggsweden/wallet-app-android/blob/main/core/crypto/src/main/java/se/digg/wallet/core/crypto/KeystoreManager.kt>) · [OPAQUE knihovna](<https://github.com/diggsweden/opaque-lib-java>) · [RFC 9807](<https://www.rfc-editor.org/rfc/rfc9807.html>) · [Roadmapa](<https://www.digg.se/digitala-tjanster/digital-identitetsplanbok/tidplan-for-stegvis-utveckling-av-digital-identitetsplanbok>)

## 8. Portugalsko – online a proximity certifikační profily

**Doložení:** národní certifikační schéma PT EWCS 1.4, nikoli ověřený kód finální peněženky.

Portugalský online profil PT-EUDIW-ONL staví na certifikovaném vzdáleném HSM a bezpečnostní infrastruktuře obdobné vzdálenému kvalifikovanému podepisování. Centrální frontend zahrnuje WSCA a zprostředkovává autentizaci, souhlas a komunikaci při prezentaci. Uživatelským klientem může být i prohlížeč. Prvotní registrace a obnova vyžadují identifikaci na úrovni High nebo registračního pracovníka.

Druhý profil PT-EUDIW-PRX je určen pro proximity. Dokument v této verzi výslovně uvádí, že řešení dosažení High v proximity scénářích zatím nebylo architektonicky rozhodnuto. To nebrání práci s jinými atributovými potvrzeními v tomto profilu.

Pro konkrétní rozdělení klíčů ostatních atestací, autorizaci každé vzdálené operace a životnosti atestací nemáme potvrzenou produkční konfiguraci.

**Podklady:** [PT EWCS 1.4, zejména str. 5, 54 a příloha I.A](<https://www.autenticacao.gov.pt/documents/20126/115760/pt-ewcs-v1.4.pdf/d456d47d-d80f-5479-b833-33e077cb8728?download=true>)

## 9. Rakousko – Valera a lokální atestace

**Doložení:** otevřený technologický demonstrátor A-SIT Plus, nikoli potvrzená finální architektura státní peněženky.

Valera využívá lokální hardwarově podporované klíče držitele s možností ochrany biometrikou nebo kódem. Knihovny Signum a Warden Supreme sjednocují práci s klíči a platformními atestacemi na Androidu a iOS.

Rozdíl mezi platformami je podstatný: Android umožňuje nativní atestaci vlastností konkrétního klíče. U iOS je pro obecné klíče nutné použít nepřímou vazbu na mechanismus Apple App Attest; ten sám nedokládá všechny bezpečnostní vlastnosti každého samostatného klíče Secure Enclave. Valera doplňuje samostatný backend s vydáváním [[WIA]] a [[KA]] a správou status listů.

Rakousko má také národní produkční doklady eAusweise a elektronickou identitu ID Austria. Existenci těchto služeb nelze použít jako důkaz, že jejich kryptografické komponenty budou totožné s demonstrátorem Valera nebo že jeho lokální keystore již splňuje evropské požadavky High.

**Podklady:** [Valera](<https://github.com/a-sit-plus/valera>) · [Warden Supreme](<https://github.com/a-sit-plus/warden-supreme>) · [Wallet Provider](<https://github.com/a-sit-plus/wallet-provider>) · [Vydavatel credentialů](<https://github.com/a-sit-plus/wallet-issuing-backend>)

## 10. Polsko, Francie, Španělsko a Finsko

### Polsko – mObywatel Europa

Od září 2026 je k dispozici sandbox EPTC s demonstrační aplikací mObywatel Europa. Polsko navazuje na existující národní ekosystém a pilotní identifikaci čipovým občanským průkazem. Ve veřejných podkladech však nebylo potvrzeno umístění klíčů evropského [[PID]], politika lokálních klíčů ani protokol autorizace vzdáleného úložiště. Z národní aplikace mObywatel nelze tyto parametry automaticky převzít.

[Sandbox](<https://info.mobywatel.gov.pl/eidas-2/dolacz-do-sandboxa>) · [Evropská případová studie](<https://interoperable-europe.ec.europa.eu/collection/guidelines-sharing-interoperability-solutions/document/case-study-adapting-polands-mobywatel-ecosystem-european-digital-identity-wallet>) · [Certifikace NASK](<https://certyfikacja.nask.pl/eudi-wallet/>)

### Francie – France Identité

Francie má existující elektronickou identitu na úrovni High a evropský integrační sandbox. Dokumentace sandboxu popisuje Android Keystore a prezentaci ISO mdoc přes proximity protokol. To dokládá využití lokálních kryptografických operací při testování, nikoli definitivní vyloučení vzdáleného HSM pro produkční evropské identifikační credentialy. Přesné parametry [[WIA]], [[KA]], dlouhodobé obnovy a autorizace vzdálených klíčů nebyly zjištěny.

[France Identité Playground](<https://playground.france-identite.gouv.fr/doc/marketplace/wallets/fin/>) · [Bezpečnost národní aplikace](<https://france-identite.gouv.fr/securite-application/>)

### Španělsko – Cartera Digital Beta

Národní beta peněženka pro věkové atestace vytváří dávku 30 lokálních klíčových párů, po jednom pro každý credential. Jde o mechanismus omezení korelace jednotlivých prezentací, nikoli o důkaz certifikované ochrany klíčů evropského [[PID]]. Bezpečnostní deklarace popisují kontroly integrity platformy a mobilní keystore. Povinné uložení všech klíčů v certifikovaném hardware ani finální volba vzdáleného úložiště nebyly doloženy.

[Technické specifikace](<https://digital.gob.es/especificaciones_tecnicas>) · [Bezpečnostní deklarace Android](<https://oc.ccn.cni.es/component/djcatalog2/?fid=2406&format=raw&task=download>) · [Bezpečnostní deklarace iOS](<https://oc.ccn.cni.es/en/component/djcatalog2/?fid=2422&format=raw&task=download>)

### Finsko – Suomi.fi Wallet

Finsko počítá s poskytovatelem DVV a řešením od Scytáles. Technologie evropské referenční peněženky podporují více druhů kryptografického úložiště, ale z volby dodavatele nelze odvodit, který z nich bude použit ve finském provozu. Zákon č. 812/2026 navíc upravuje digitální identifikační doklad jako samostatnou [[QEAA]], jehož životní cyklus je nutné odlišit od evropského [[PID]]. Parametry ochrany klíčů, atestací a vzdálené autentizace nebyly spolehlivě doloženy.

[Finská vládní informace](<https://valtioneuvosto.fi/-/10623/eurooppalaisen-digitaalisen-identiteetin-lompakon-mahdollistava-lainsaadanto-tulee-voimaan-lokakuussa>) · [Technická dokumentace DVV](<https://wiki.dvv.fi/spaces/EDIJD/pages/385030250/>) · [Zákon 812/2026](<https://www.finlex.fi/fi/lainsaadanto/saadoskokoelma/2026/812>)

## 11. Rumunsko a Česko – převzetí technologie versus definitivní architektura

Rumunský RO Wallet oficiálně přebírá německý otevřený kód d-you a v říjnu 2026 byl předveden v přeshraničních testech. Německý model vzdálených klíčů a jejich autorizace je proto relevantní referencí, nikoli potvrzeným parametrem rumunské produkční konfigurace.

[RO Wallet – Launchpad](<https://rowallet.gov.ro/en/noutati/ro-wallet-eudi-wallet-launchpad-2026>)

V Česku zvítězilo konsorcium vedené společností Wultra. Její produkt Secure Keystore dokumentuje vzdálenou WSCA nad HSM, správu klíčů držitele a podepisování obou druhů atestací peněženky. To potvrzuje technologickou schopnost dodavatele, nikoli definitivní volbu úložiště pro jednotlivé typy credentialů české Valetky.

[DIA – výběr dodavatele](<https://www.dia.gov.cz/cs/aktuality/stat-vybral-dodavatele-evropske-penezenky-digitalni-identity>) · [Secure Keystore – architektura](<https://developers.wultra.com/components/secure-keystore/develop/documentation/Concepts>) · [Český projekt na WalletMap](/clanky/valetka-dodavatel-2026-11-24/)

## 12. Co z rozdílů plyne pro vydavatele a banky

Vzdálené HSM umožňuje oddělit úroveň ochrany soukromého klíče od konkrétního modelu telefonu. Samotný certifikát HSM ovšem nestačí: rozhodující je také autorizace operace uživatelem, ochrana proti opakování požadavků, omezení pokusů, vazba na instanci, správa relací a certifikace celého relevantního bezpečnostního řetězce.

Lokální klíč může zjednodušit offline použití a snížit množství serverových metadat. Musí však být doložena skutečná hardwarová ochrana a bezpečnost autentizace uživatele. Offline kryptografický podpis také sám o sobě neznamená možnost offline kontroly čerstvého revokačního stavu nebo aktuálnosti atributů.

Pro banku, která chce vydat vlastní atestaci pro silnou autentizaci zákazníka (SCA), proto nejsou klíčové pouze podporované prezentační protokoly. Při integraci by měla vyhodnotit:

- zda peněženka poskytne důvěryhodnou [[KA]] pro konkrétní bankovní klíč, nikoli jen pro identifikační credential;
- jaká je úroveň ochrany klíče a autentizace jeho uživatele a jaký je rozsah příslušné certifikace;
- zda lze vynutit čerstvou autorizaci konkrétní operace, včetně vazby na transakční data, pokud je požadována;
- zda lze klíč používat po migraci telefonu a jak se taková migrace promítne do revokace a registrace autentizačního prostředku;
- jaká je dostupnost vzdálené kryptografické služby, zda je možné offline použití a jaká metadata může provozovatel získat.

SCA vyžaduje samostatné posouzení právních a technických podmínek; samotné držení [[PID]], existence [[KA]] nebo dvě podpisové operace automaticky neprokazují splnění všech požadavků na SCA. Viz také [transakční data pro SCA a kvalifikovaný podpis](/clanky/transaction-data-sca-qes/).

## 13. Souhrnné srovnání ochrany klíčů

Tabulka hodnotí konkrétní veřejně popsaný profil, nikoli všechny peněženky daného státu. „Lokální“ znamená provedení kryptografické operace v zařízení; nejde automaticky o certifikované [[WSCD]]. „Vzdálené“ označuje serverové provádění operací, bez ohledu na fyzické umístění zabaleného klíče. „Nedoloženo“ neznamená, že daná vlastnost není podporována.

| Země / řešení | Stav podkladů | Klíče [[PID]] | Klíče ostatních [[EAA]] | Ochrana přístupu ke vzdáleným klíčům | Offline podpis identity |
| --- | --- | --- | --- | --- | --- |
| Německo / d-you | Národní architektura, kód | Vzdálený HSM; wrapped keys v telefonu | Lokální; atestace lokálních klíčů zatím chybí | Hardwarový klíč telefonu + PIN klíč odvozený PBKDF2; šifrovaný důkaz, serverový limit pokusů a PIN relace | Ne |
| Itálie / IT-Wallet | Specifikace 1.5.0 | Vzdálený HSM pro High | Lokální keystore; atestace klíčů předepsána | Autentizace uživatele požadována; produkční protokol vzdáleného přístupu nedoložen | Ne pro vzdálený profil |
| Nizozemsko / NL Wallet | Vývojová verze 0.7.2 | Vzdálený HSM; wrapped keys na backendu | Vzdálené v popsaném profilu | Hardwarový podpis + podpis PIN klíčem odvozeným HKDF z lokálního tajemství; challenge, pořadí instrukcí a limit pokusů | Ne |
| Dánsko / AltID | Národní provoz | Lokální pro národní identifikační doklad; evropský High nedoložen | Lokální StrongBox / TEE / Secure Enclave | Nepoužívá se pro popsané klíče držitele | Ano pro popsaný národní profil |
| Švédsko / Digg | Vývojová implementace | Vzdálené v testovacím řešení | Vzdálené operace podporovány; produkční politika nedoložena | Klíč zařízení + ECDH PIN stretching + OPAQUE autentizovaná relace | Ne pro vzdálené klíče |
| Portugalsko / PT EWCS | Certifikační schéma | Vzdálený HSM pro online profil; High proximity nerozhodnuto | Rozdělení podle typu atestace nedoloženo | Centrální autentizace a souhlas; detail autorizace operací nedoložen | Ne pro vzdálený profil |
| Rakousko / Valera | Otevřený demonstrátor | Lokální v demonstrátoru; státní profil nedoložen | Lokální v demonstrátoru | Nepoužívá se v popsaném lokálním modelu | Možný v demonstrátoru |
| Polsko / mObywatel Europa | Sandbox | Nedoloženo | Nedoloženo | Nedoloženo | Nedoloženo |
| Francie / France Identité | Národní služba, sandbox | Lokální operace v sandboxu; finální úložiště nedoloženo | Nedoloženo | Nedoloženo | Pro evropský profil nepotvrzen |
| Španělsko / Cartera Digital Beta | Národní beta | Nedoloženo | Lokální klíče věkových atestací | Nedoloženo | Pro evropský profil nedoložen |
| Finsko / Suomi.fi Wallet | Vývoj a dodavatel | Nedoloženo | Nedoloženo | Nedoloženo | Nedoloženo |
| Rumunsko / RO Wallet | Převzetí d-you, testy | Německý vzdálený model jako výchozí technologie; místní konfigurace nedoložena | Nedoloženo | Německý model jako reference, místní nastavení nedoloženo | Nedoloženo |
| Česko / Valetka | Výběr dodavatele, produktová dokumentace | Vzdálený HSM dostupný v technologii dodavatele; finální volba nedoložena | Nedoloženo | Finální mechanismus nedoložen | Nedoloženo |
