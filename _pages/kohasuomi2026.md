---
title: 'Koha-Suomen vuoden 2026 muistiot'
header:
  overlay_color: '#5e616c'
  overlay_image: /assets/images/cropped-pexels-photo-113850.jpeg
permalink: /kohasuomi2026
redirect_from:
  - /theme-setup/
toc: true
layout: single
hidden: true
---

Muistioiden laadinnassa voidaan hyödyntää huhtikuusta 2026 alkaen kielimalleihin ja GitHub APIin perustuvaa automaatiota. Muistiot kuitenkin tarkistetaan Koha-Suomen henkilökunnan toimesta.

## Viikko 53

Aika: Ma 28.12.2026 klo 9<br/>
Läsnä: Ari, Anneli, Lari, Kodo, Olli, Emmi

### Vastuuttomat tiketit
* [kaikki tiketit](https://github.com/issues?q=is%3Aopen+is%3Aissue+owner%3AKohaSuomi+archived%3Afalse+sort%3Aupdated-desc+no%3Aassignee+-repo%3AKohaSuomi%2FBugiton+-repo%3AKohaSuomi%2FFinna-kehitysehdotukset)

### Viikolla 52 tehtyä

#### Emmi

* [Kaukolaina-taulukon haku-kentässä tulee Virhe 500](https://github.com/KohaSuomi/Koha-26x/issues/160): Selvitetty, tuotu yhteisöstä korjaus, joka vaikuttaisi korjanneen ongelman.
* [Vahvalla tunnistautumisella asiakkaaksi rekisteröityminen](https://github.com/KohaSuomi/koha-plugin-strong-identification/issues/1): Lomaketta jatkettu validoinnin osalta.

## Viikko 52

Aika: Ma 21.12.2026 klo 9<br/>
Läsnä: Anneli, Kodo, Olli, Emmi, Pasi

### Vastuuttomat tiketit
* [kaikki tiketit](https://github.com/issues?q=is%3Aopen+is%3Aissue+owner%3AKohaSuomi+archived%3Afalse+sort%3Aupdated-desc+no%3Aassignee+-repo%3AKohaSuomi%2FBugiton+-repo%3AKohaSuomi%2FFinna-kehitysehdotukset)

### Viikolla 51 tehtyä

#### Emmi

* [Asetus AllowRenewalLimitOverride ei toimi kuvatunlaisesti](https://github.com/KohaSuomi/Koha-26x/issues/144): Huomautustekstistä puuttui välilyönti ja piste, korjattu.
* [Uusinta-sarakkeesta katoaa valinta-ruudut, kun uusii lainan maksurajoituksen ohittamalla](https://github.com/KohaSuomi/Koha-26x/issues/155): Tutkittu ja todettu, että ongelma toistuu yhteisössä. Tehty muutos sinne ja tuotu sen nexteille testattavaksi.
* [Lappi: Kittilän pääkirjaston Kirjastomaatin asennus ja tunnukset](https://github.com/KohaSuomi/Koha/issues/2601): Tunnukset poistettu.
* [SIP-tunnuksen poisto](https://github.com/KohaSuomi/Koha/issues/2612): Tunnukset poistettu.
* kuinka GDPR tiketti testataan
* [Vahvalla tunnistautumisella asiakkaaksi rekisteröityminen](https://github.com/KohaSuomi/koha-plugin-strong-identification/issues/1): Lomakkeen tekeminen aloitettu
* Kehittäjien ohjeisiin päivitetty tarkempi kuvaus uuden Koha-ympäristön rakentamisen kanssa toimimiseen.
* Yhteisöpalaveri 16.12.2026

## Viikko 51

Aika: Ma 14.12.2026 klo 9<br/>
Läsnä: Ari, Anneli, Emmi, Johanna, Kodo, Pasi, Lari, Olli

### Vastuuttomat tiketit
* [kaikki tiketit](https://github.com/issues?q=is%3Aopen+is%3Aissue+owner%3AKohaSuomi+archived%3Afalse+sort%3Aupdated-desc+no%3Aassignee+-repo%3AKohaSuomi%2FBugiton+-repo%3AKohaSuomi%2FFinna-kehitysehdotukset)

### Muut asiat
* Pääkäyttäjäkanavalla tuli toive, että maanantaisin kerrottaisiin esim. pääkäyttäjien kanavalla, ketä ovat kyseisellä viikolla päivystysvuorossa.
  * Päivystäjä(t) ilmoittavat itsensä pääkäyttäjä-kanavalla viikon aluksi. 
* Versionvaihdon tilannekatsaus
  * Käydään läpi mikä tilanne meillä on, jaetaan tikettejä uusiks jos tarvis yms.
* Viikon 51 päivitys

### Viikolla 50 tehtyä

#### Lari

  Tiketit

  * [Vaara: Kontiolahden kirjastoauton automaatti & SIP2-tunnukset](https://github.com/KohaSuomi/Koha/issues/2588) https://github.com/KohaSuomi/Koha/issues/2588
    [7.12.] Lisätty uusi toimipiste-id ja määritetty tälle uudelle tunnukselle sip-konfiguraatioon.

  * [Lumme: Kaukolainapyynnön päivitys -viestityypin poisto](https://github.com/KohaSuomi/Koha/issues/2589) https://github.com/KohaSuomi/Koha/issues/2589
    [7.12.] Ajettu tuotantoon ja nextille:  MariaDB [lummeprod]> delete from message_transports where letter_code = 'ILL_REQUEST_UPDATE'; Query OK, 3 rows affected (0.008 sec)  Viestiasetus näkyy vielä virkailijaliittymässä, mutta sille ei voi nyt lisätä toimitustapaa.

  * [OUTI: Ylimääräisten viestiasetusten poistaminen](https://github.com/KohaSuomi/Koha/issues/2593) https://github.com/KohaSuomi/Koha/issues/2593
    [8.12.] Päätimme devaajapalaverissa, että ei aleta poistamaan noita itiva/phone-transporteja kun ne saa piiloon järjestelmäasetuksilla. Expiry noticeille olisi viisainta tehdä Finnan päässä piilotus, jotta tulevassa versiossa ei sitten lakkaa tilien vanhentumisviestien lähetys. 

    [8.12.] Ajoin jo nextille nuo:  MariaDB [outinext]> delete from message_transports where letter_code = 'ILL_REQUEST_UPDATE'; Query OK, 2 rows affected (0.007 sec)  MariaDB [outinext]> delete from message_transports where letter_code = 'HOLDDGST'; Query OK, 3 rows affected (0.003 sec)  HOLDDGST:n poiston seurauksena:  <img width="1448" height="492" alt="image" src="https://github.com/user-attachments/assets/40748e0e-d6e8-492a-bbd7-82a4c7c7ba24" />  Ennen noutoilmoituksien perässä luki ", kooste ei käytössä", nyt se on poistui. Kaukolainan päivitys ei näkynyt vaihtoehdoissa ennen ajoakaan.

    [10.12.] Ajettu tuotantoon:  MariaDB [outiprod]> delete from message_transports where letter_code = 'ILL_REQUEST_UPDATE'; Query OK, 2 rows affected (0.005 sec)  MariaDB [outiprod]> delete from message_transports where letter_code = 'HOLDDGST'; Query OK, 3 rows affected (0.004 sec) 

  * [G1613 add processing for no_block issues' existing reserves by SIP config -ominaisuus SIP2-tunnusten virkailijaliittymähallintaan](https://github.com/KohaSuomi/Koha-26x/issues/149) https://github.com/KohaSuomi/Koha-26x/issues/149
    [8.12.] https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38955

    [8.12.] Testattavana Nexteillä on SIP-tunnusten hallintanäkymässä uusi asetus No-block existing reserve handling:  <img width="800" height="152" alt="image" src="https://github.com/user-attachments/assets/4f30bfc0-e3f9-41fc-b89b-59d52fa743d7" /

  * [Bug 42180 - Add patron lookup tool to SIP2 account creation](https://github.com/KohaSuomi/Koha-26x/issues/138) https://github.com/KohaSuomi/Koha-26x/issues/138
    [10.12.] Toinen Koha-Suomen koodimuutos rikkoi tämän toiminnan ja tämän muutoksen koodissa ei ollutkaan vika. Yhteensopimaton koodi on korjattu ja tämä ominaisuus on taas testattavana nexteillä.  Testaus:  Testaa, että uutta sip-tiliä luodessa (https://*-next.koha-suomi.fi/cgi-bin/koha/sip2/accounts/add) Staff userid for SIP2 authentication-ikkunasta käynnistyy asiakashaku, joka listaa järjestelmään tallennettuja asiakastilejä, jotka täsmäävät hakukentän tekstiin.

  * [OUTI: Jääkärinkankaan ovikoneelle uusi SIP2](https://github.com/KohaSuomi/Koha/issues/2602) https://github.com/KohaSuomi/Koha/issues/2602
    [10.12.] Uusi sip-tunnus lisätty sip-palvelinkonfiguraatioon. Käytettävissä huomisesta alkaen.

  Kommitit

  * KohaSuomi/Koha-26x
    * `d200b77` [8.12.] KS26-1613 noblock issue processing for existing reserves for SIP accounts

#### Emmi

- [Vaski: Reviren käyttämä SFTP-palvelin vaihtuu](https://github.com/KohaSuomi/Koha/issues/2597): Vaihto tehty palvelimelle ja varmistettu, että laskut lähetetään edelleen eteenpäin normaalisti.
- Koha-Suomen ominaisuuksien tiketöiminen yhteisöön.
- Asiantuntijapalaveri 8.12.2026

#### Anneli
##### Testaus ja kehittäminen
* Testasin tietuenäyttöjen mukautuksia ja uusia ominaisuuksia.
* Kävin läpi tikettejä, testasin korjauksia ja kirjoitin testisuunnitelmia.
* Testasin [tikettiä #56](https://github.com/KohaSuomi/Koha-26x/issues/56).
* Selvitin varausten massapoiston siirtymistä taustatöihin ja havaitsin, ettei toiminto käyttäydy odotetusti.
* Kommentoin [tikettiä #149](https://github.com/KohaSuomi/Koha-26x/issues/149) terminologian näkökulmasta.
* Tein [tikettiin #154](https://github.com/KohaSuomi/Koha-26x/issues/154) liittyvän käännösmuutoksen.
* Tarkistin versionvaihdon Uutta-wikin sisältöjä ja kävin läpi aiempia tarkistusmerkintöjä.

##### Pääkäyttäjien tukeminen ja selvitystyö
* Kävin pääkäyttäjien kanssa läpi version 26.05 uusia ominaisuuksia ja tallensin läpikäynnin Youtubeen.
* Käsittelin Lapin kirjaston tarvitsemia raportteja.
* Laadin raportin käyttäjistä, jotka eivät olleet vielä vaihtaneet salasanaansa, ja ehdotin pääkäyttäjille jatkotoimenpiteitä.
* Laadin salasanan vaihtamiseen liittyvän tiedotteen.

##### Kokoukset ja yhteistyö
* Osallistuin asiantuntijaryhmän ja kuvailuryhmän kokouksiin.
* Seurasin Finna-kehityksen tilannekatsausta.

##### Tiedottaminen ja dokumentointi
* Julkaisin asiantuntijaryhmän muistion ja tiedotin siitä.
* Julkaisin hallituksen tiedotteen.
* Valmistelin seuraavan vuoden muistioiden pohjat.
* Tein joulukortin.

## Viikko 50

Aika: Ma 7.12.2026 klo 9<br/>
Läsnä: Pasi, Emmi, Lari, Ari, Olli, Anneli

### Vastuuttomat tiketit
* [kaikki tiketit](https://github.com/issues?q=is%3Aopen+is%3Aissue+owner%3AKohaSuomi+archived%3Afalse+sort%3Aupdated-desc+no%3Aassignee+-repo%3AKohaSuomi%2FBugiton+-repo%3AKohaSuomi%2FFinna-kehitysehdotukset)

### Muut asiat
* Hakuhistoria-tiedotus

### Viikolla 49 tehtyä

#### Emmi

- [Kaikkien asiakastietojen haun esto - ksdev/ks-0143-KOHA-467-prevent-search-for-all-patrons](https://github.com/KohaSuomi/Koha-26x/issues/32): Haku-painikkeen lukkiutuminen korjattu ja kehotuksen "Täytä tämä kenttä" ulkoasu yhtenäistetty muiden vastaavien kehotusten mukaiseksi.
- [Asetus AllowRenewalLimitOverride ei toimi kuvatunlaisesti](https://github.com/KohaSuomi/Koha-26x/issues/144): Selvitetty kuinka eri estojen näkyminen taulukossa toimii.
- Floatrules-järjestelmäasetuksen parannusta
- Yhteisöpalaveri 2.12.2026

#### Johanna

- [Kyyti: kaukolainamoduulin käyttöönotto tuotantokannassa](https://github.com/KohaSuomi/Koha/issues/2585): vastuutettu; kommentoitu, että kaukolainamoduuli on lisätty tuotantoon.
- [Lumme: kaukolainamoduulin käyttöönotto tuotannossa](https://github.com/KohaSuomi/Koha/issues/2586): vastuutettu; kommentoitu, että kaukolainamoduuli on lisätty tuotantoon.
- [Kirjemuotoiset saapumisilmoitukset eivät muodostu](https://github.com/KohaSuomi/Koha-26x/issues/142): kommentoitu Suomi.fi-viestipohjan toiminnasta ja liitetty kaksi kyselyä.
- [Virheellisistä EditX-sanomista ei tule sähköposti-ilmoitusta](https://github.com/KohaSuomi/koha-plugin-editx/issues/21): tiketti suljettu.
- [Tietosuojan vaikutusarviointi Koha Rovaniemi 8.12. mennessä.](https://github.com/KohaSuomi/koha-suomi-utility/issues/183): vastuutettu.
- [Turpeat import_records -taulut](https://github.com/KohaSuomi/koha-suomi-utility/issues/191): kommentoitu import_records-taulujen kasvusta ja ehdotettu cleanup_database.pl-ajon lisäämistä.
- koha-plugin-bibframe-manager: kehitetty Bibframe-hakutoimintoa (hakusuodattimet, peitekuvat, nide- ja saatavuustiedot, näppäimistösaavutettavuus, välilyöntien ja ulkoasun säätö), lisätty julkisen BIBFRAME-URI-resolverin ja konfiguroitavan perus-URI:n tuki, parannettu tietueen yksityiskohtien modaalia (klikattavat URI:t, otsikon koko, täytteet), korjattu UTF-8-tulostus ja XSLT-kielikoodien normalisointi, nopeutettu MARC→Bibframe-muunnosta poistamalla resurssikohtaiset host-skannaukset, sekä tehty käyttöliittymän ja työkalusivun parannuksia.

## Viikko 49

Aika: Ma 30.11. klo 9<br/>
Läsnä: Johanna, Lari, Ari, Pasi, Emmi, Kodo ja Anneli

### Vastuuttomat tiketit
* [kaikki tiketit](https://github.com/issues?q=is%3Aopen+is%3Aissue+owner%3AKohaSuomi+archived%3Afalse+sort%3Aupdated-desc+no%3Aassignee+-repo%3AKohaSuomi%2FBugiton+-repo%3AKohaSuomi%2FFinna-kehitysehdotukset)

### Viikolla 48 tehtyä

#### Johanna
- [Kirjemuotoiset saapumisilmoitukset eivät muodostu](https://github.com/KohaSuomi/Koha-26x/issues/142): kommentoitu Suomi.fi-viestipohjan toiminnasta.
- [Hyllyjen noutopaikat -ylläpito: prioriteetin pudotusvalikko ei näytä arvoja hyllyjen kokonaismäärää suurempina](https://github.com/KohaSuomi/Koha-26x/issues/146): tiketti avattu ja vastuutettu.
- [Editx: Toistetut tilaukset eivät yhdisty, koska ISBN-täsmätyksessä haetaan vain ensimmäinen tunniste](https://github.com/KohaSuomi/koha-plugin-editx/issues/17): tiketti suljettu.
- [Raportteri-liitännäinen: Aineiston kasaaminen kaatuu kesken ajon](https://github.com/KohaSuomi/koha-plugin-report-services/issues/21): tiketti avattu.
- [Ympäristöjen symlinkit ajantasalle cronjobs-hakemistossa.](https://github.com/KohaSuomi/koha-suomi-utility/issues/127): vastuutettu; korjattu virheelliset symlinkkipolut next-ympäristöissä.
- [Kohan tietoturva-skannaus: suunnitelma (SAST + SCA), ksdev/ks26 + ks25 (tuotanto)](https://github.com/KohaSuomi/koha-suomi-utility/issues/181): vastuutettu;
- [Haaranimeämiskäytännön automaattinen valvonta GitHubissa (ruleset/Action)](https://github.com/KohaSuomi/koha-suomi-utility/issues/182): vastuutettu yhdessä emta001:n kanssa; lisätty haaran nimen tarkistava toiminto.
- [Tietosuojan vaikutusarviointi Koha Rovaniemi 8.12. mennessä.](https://github.com/KohaSuomi/koha-suomi-utility/issues/183): tiketti avattu ja vastuutettu; koostettu vaikutusarviointidokumentti.
- koha-suomi-utility: jatkettu Kohan tietoturva-skannauksen työnkulun viimeistelyä (Perl::Critic-suodatus, Semgrep-yhteenveto koodikatkelmineen, haavoittuvuusraportit) ja lisätty haaranimeämiskäytännön valvonta.
- Koha-26x: lisätty haaranimeämiskäytännön tarkistus ks26-haaraan ja jatkettu hyllyjen noutopaikkojen (Bug 39140) kehitystä.
- koha-plugin-strong-identification: lisätty Suomi.fi OIDC -suunnitelma.
- Ajettu tati-nextille Bibframe konversio, tutkitaan tuloksia.

#### Emmi

- [Häiriö sähköpostien lähetyksessä 24.11. klo 12.45 - 25.11. klo 12.10](https://github.com/KohaSuomi/Koha/issues/2582): Palvelimella tehtyjen muutosten vuoksi sähköpostit eivät välttämättä päätyneet asiakkaille asti. Sähköpostitse lähteviä varausten saapumisilmoituksia lähetetty uudestaan 3.12 ja 4.12
- [Kaikkien asiakastietojen haun esto - ksdev/ks-0143-KOHA-467-prevent-search-for-all-patrons](https://github.com/KohaSuomi/Koha-26x/issues/32): Tyhjän haun tekeminen poistaa käytöstä Haku-napin, joka vapautuu vain tyhjennä napista tai päivittämällä sivun. Samoin teksti "Please fill out this field" ei enää muotoudu oikein.
- [Asetus AllowRenewalLimitOverride ei toimi kuvatunlaisesti](https://github.com/KohaSuomi/Koha-26x/issues/144): Korjaus viety testattavaksi nexteille.
- Next-ympäristöihin lisättävien kehityshaaroihin lisättiin validointia, testattu validoinnin toimivuutta. 
- Liitännäisten käännöksien korjausta, käännökset viety next-ympäristöihin testattavaksi
- Perintäpalvelu Reviren palvelin vaihtuu, toimitettu vaihtoon tarvittavat tiedot, sovittava vielä vaihdon ajankohta
- Suomi.fi-tunnistautumisen rajapinnan dokumentaatioon tutustuminen
- Kifi-tilastoaineiston lähettävän skriptin korjaus ja datan lähettäminen Kifin palvelimelle
- Versionvaihto-projektin testattuja tikettejä suljettu

## Viikko 48

Aika: Ma 23.11. klo 9<br/>
Läsnä: Emmi, Pasi, Ari, Kodo, Anneli, Johanna

### Vastuuttomat tiketit
* [kaikki tiketit](https://github.com/issues?q=is%3Aopen+is%3Aissue+owner%3AKohaSuomi+archived%3Afalse+sort%3Aupdated-desc+no%3Aassignee+-repo%3AKohaSuomi%2FBugiton+-repo%3AKohaSuomi%2FFinna-kehitysehdotukset)

### Muuta
* *.koha-suomi.fi-sertifikaatti vanhenee 28.11. Tehtävä tällä viikolla!
* Scrummin aloituksen siirtäminen klo 10?
  * Klo 10 ei onnistu pääkäyttäjäpalaverin vuoksi. Kokeillaan klo 10.30.

### Viikolla 47 tehtyä

#### Johanna
- [Rinnakkaisvaraus](https://github.com/KohaSuomi/Koha/issues/1604): vastuutettu ja kommentoitu napin näkyvyydestä.
- [Kiireettömän varauksen -tilan lisäys](https://github.com/KohaSuomi/Koha/issues/2215): vastuutettu yhdessä Annelin kanssa; kommentoitu toimivuudesta.
- [Useamman lehden vastaanotossa mahdollista aiheuttaa virhe 500](https://github.com/KohaSuomi/Koha/issues/2443): tiketti suljettu.
- [Kyytin tuotannon automaattitunnukselle järjestelmäasetuksen HoldsNeedProcessing ohitus](https://github.com/KohaSuomi/Koha/issues/2522): tiketti suljettu.
- [Suomi.fi-viestien osoitesivun luontitapa konfiguroitavaksi (createAddressPage)](https://github.com/KohaSuomi/koha-plugin-KSMessaging/issues/5): tiketti avattu ja vastuutettu.
- [Suomi.fi-viestien TKJ-toimittajan vaihtuminen Edita Primaan: tuki v3-rajapinnoille ja osoitesivun päivitys](https://github.com/KohaSuomi/koha-plugin-KSMessaging/issues/6): tiketti avattu ja vastuutettu.
- [Account locked aiheuttaa rajapinnasta HTTP 500 Internal Server Error -virheen](https://github.com/KohaSuomi/koha-plugin-borrowersstatus/issues/7): tiketti suljettu.
- [Estä export/import-jonopainikkeiden toistuvat klikkaukset](https://github.com/KohaSuomi/koha-plugin-broadcast-biblios/issues/22): tiketti avattu ja vastuutettu.
- [DNS palvelimen siirto Bittigurulle.](https://github.com/KohaSuomi/koha-suomi-utility/issues/179): tiketti avattu.
- [*.koha-suomi.fi sertifikaatin uusiminen ennen 28.11.](https://github.com/KohaSuomi/koha-suomi-utility/issues/180): tiketti avattu; kommentoitu tilanteesta.
- [Kohan tietoturva-skannaus: suunnitelma (SAST + SCA), ksdev/ks26 + ks25 (tuotanto)](https://github.com/KohaSuomi/koha-suomi-utility/issues/181): tiketti avattu ja vastuutettu; kommentoitu kohinatasosta ja ensimmäisestä askeleesta.
- [Haaranimeämiskäytännön automaattinen valvonta GitHubissa (ruleset/Action)](https://github.com/KohaSuomi/koha-suomi-utility/issues/182): tiketti avattu ja vastuutettu yhdessä emta001:n kanssa.
- koha-suomi-utility: lisätty Kohan tietoturva-skannauksen työnkulku, asetukset ja dokumentaatio sekä korjattu Perl::Critic-asennusvaihe.
- kohasuomi.github.io: lisätty viikko 46:n yhteenveto.

#### Emmi

- [Ongelmat-taulu: Konsoliin virheilmoituksia perustiedot-näytöllä](https://github.com/KohaSuomi/Koha-26x/issues/141): Selaimen konsoliin tulostui Uncaught TypeError-virhettä. Virhe johtuu Ongelmat-taulun asetuksien virheellisestä hakemisesta. Koska ominaisuus ei ole käytössä kimpoissa korjausta ei tässä vaiheessa tuoda. Kehotettu paria kimppaa laittamaan CatalogConcerns-asetus pois päältä.
- [Konsoliin virheilmoitus cookiesta](https://github.com/KohaSuomi/Koha-26x/issues/140): Eväste "KVSESSION" estetään Kohassa, koska se tulee kolmannen osapuolen palavelusta (Storia). Todettu, että evästeen asetuksia tulisi muuttaa lähettäjän päässä.
- [Uudet ja muuttuneet käyttäjäoikeudet versiossa 26.05](https://github.com/KohaSuomi/Koha-26x/issues/137): Tarkistettu oikeudet vielä kerran ja todettu, ettei view_checkout_history ja view_holds_history oikeuksia sittenkään lisätä tarpeettomasti, koska kimpoissa ei ole käytössä asetuksia IntranetReadingHistoryHolds tai intranetreadinghistory. Oikeuden send_messages_to_borrowers_sms lisäämisestä käyttäjille tehtävä erillinen tiketti.
- [Kohan itsepalvelun palautus-toiminto - ksdev/ks-0020-bug-22322-SCOreturns](https://github.com/KohaSuomi/Koha-26x/issues/5): Tuotu next-ympäristöihin.
- [Hyllytarkenne - ksdev/ks-0040-bug-34142-items_sublocation](https://github.com/KohaSuomi/Koha-26x/issues/16): Hyllytarkenne-sarake lisätty nide haun hakuehtoihin sekä -tuloksiin. Muutettu myös yhteisön tikettiin, joka odottaa nyt testauksia.
- Liitännäisten korjattujen käännöksien läpikäyminen ja vieminen next-ympäristöihin
- Vaskin kifi-tilastoaineiston viemistä pyydetty sähköpostitse, aineiston koostaminen tehdään maanantai-iltana. Kehotettu jatkossa lähettämään pyyntö myös Koha-Suomen contact-sähköpostiosoitteeseen.
- Uuden työaikapohjan luominen ja lisäys GitHubiin.
- Asiantuntijapalaveri 16.11.2026

## Viikko 47

Aika: Ma 16.11. klo 9<br/>
Läsnä: Anneli, Lari, Emmi, Pasi, Johanna, Kodo

### Vastuuttomat tiketit
* [kaikki tiketit](https://github.com/issues?q=is%3Aopen+is%3Aissue+owner%3AKohaSuomi+archived%3Afalse+sort%3Aupdated-desc+no%3Aassignee+-repo%3AKohaSuomi%2FBugiton+-repo%3AKohaSuomi%2FFinna-kehitysehdotukset)

### Muuta
* *.koha-suomi.fi-sertifikaatti vanhenee 28.11.
* Yritysnet.fi on edelleen alhaalla, siirretään domainin hallinta Bittigurulle.

### Viikolla 46 tehtyä

#### Johanna

- [Lumme: Suomi.fi-viestien käyttöönotto](https://github.com/KohaSuomi/Koha/issues/2160): Tiketti suljettu.
- [Vaara: Lehtien vastaanotossa error 500](https://github.com/KohaSuomi/Koha/issues/2426): Tiketti suljettu.
- [Varaushyllyominaisuus - ksdev/ks-0243-on-0015-bug-39140-add-feature-to-define-hold-pickup-shelves](https://github.com/KohaSuomi/Koha-26x/issues/45): Tiketti vastuutettu ja laadittu testaussuunnitelma Bug 39140 (noutohyllyt).
- [Lisätään audit-lokitus borrowers/status-rajapintaan (BORROWERS_STATUS)](https://github.com/KohaSuomi/koha-plugin-borrowersstatus/issues/8): Tiketti avattu ja vastuutettu.
- [Procurement::Logger kaataa REST-rajapinnan ja cronjobin lokitiedoston kirjoitusvirheeseen](https://github.com/KohaSuomi/koha-plugin-editx/issues/25): Tiketti avattu ja suljettu.
- koha-suomi-utility: rebase- ja build-skriptien parannuksia (commitien ja haarojen ohitus, vanhojen build-haarojen siivous, updatedatabase.pl:n päivitysten haku, tuotettujen OPAC-CSS- ja Vue-dist-tiedostojen sisällyttäminen release-haaroihin).
- koha-plugin-hold-prioritizer: hyllytyspriorisoinnin toteutus plugin-koukkujen kautta, vanhojen fulfillment-skip-tietokantamuutosten poisto asennuksessa/päivityksessä, SQL-siivousskripti, dokumentaatio ja suomen/ruotsin käännökset.
- koha-plugin-bibframe-manager: työklusterointimoottorin ja hakuehdokkaiden tarkastelun käyttöliittymän lisäys.
- kohasuomi.github.io: viikkoyhteenvedon ja osallistujien lisäys.

#### Anneli
* 26-version erilaisten wikien päivitystä
* 26-version testailua
* asetukset-sivun päivitystä
* käännösten tekemistä ja liitännäisten käännöstikettien kytkemistä 26-version tiketteihin
* Koha-Suomen palaveri, pääkäyttäjien palaveri, kuvailijoiden palaveri
* palapeli- ja videopeli-aineistotyyppien testailua ja raporttien luontia
* vastaanotettavan aineiston käsittelyaika- ja mediaani-raportin ajamista kimpoissa projektin pyynnöstä

#### Emmi

- [Kohan itsepalvelun palautus-toiminto - ksdev/ks-0020-bug-22322-SCOreturns](https://github.com/KohaSuomi/Koha-26x/issues/5): Yhteisöön vietyjä patcheja paranneltu yhteisöltä tulleen palautteen mukaan sekä korjattu eri viestien näkyminen näytöllä. Tuotu samat korjaukset next-testiympäristöihin.
- [Uudet ja muuttuneet käyttäjäoikeudet versiossa 26.05](https://github.com/KohaSuomi/Koha-26x/issues/137): Käyty läpi Annelin keräämät uudet ja muuttuneet käyttöoikeudet ja tarkistettu millä ehdoilla ne lisätään. Parista keskusteltava pääkäyttäjien kanssa.
- [Tietueiden poistossa ongelmia useissa kimpoissa - ksdev/ks-0319-KOHA-2395-biblio-delete-problems](https://github.com/KohaSuomi/Koha-26x/issues/71): Jätetty odottamaan lähemmäksi versionvaihtoa tuleeko yhteisöön tehtyyn tikettiin kommentteja ja testejä. Jos ei, otetaan vanha lokituksen korjaus käyttöön. 
- [Uuden niteen tallennus antaa Internal server error - ksdev/ks-0266-KOHA-1667-invalid-itypes](https://github.com/KohaSuomi/Koha-26x/issues/55): Jätetty odottamaan kunnes versionvaihto on lähempänä. Sillä välin tutkitaan, jos aikaa on, tuotannoissa  löytyisikö tähän ongelmaan lisää ratkaisuja. Jos mitään ratkaisevaa ei selviä ja ongelmaa ei saada poistettua ennen versionvaihtoa, otetaan tämä korjaus jälleen matkaan.
- Finna-toimistolta kysytty, kuinka uusi sublocation-sarake saadaan näkymään Finnassa hakutuloksissa.
- Next-testiympäristöjen korjauksia.

## Viikko 46

Aika: Ma 9.11. klo 9<br/>
Läsnä: Johanna, Anneli, Lari, Pasi ja Ari

### Vastuuttomat tiketit
* [kaikki tiketit](https://github.com/issues?q=is%3Aopen+is%3Aissue+owner%3AKohaSuomi+archived%3Afalse+sort%3Aupdated-desc+no%3Aassignee+-repo%3AKohaSuomi%2FBugiton+-repo%3AKohaSuomi%2FFinna-kehitysehdotukset)

### Muuta
* Viikon 46 päivitys
* Päivystysvuorot

### Viikolla 45 tehtyä

#### Johanna

- [Hyllyvarauslistalla näkyy väärä noutokirjasto kun ensimmäisenä oleva nidevaraus ei ole poimittavissa](https://github.com/KohaSuomi/Koha/issues/2259): Tiketti suljettu.
- [Kyytin nextille RunTestCronjobs](https://github.com/KohaSuomi/Koha/issues/2511): Tiketti suljettu.
- [Kyytin nextin testiautomaattitunnukselle järjestelmäasetuksen HoldsNeedProcessing ohitus](https://github.com/KohaSuomi/Koha/issues/2512): Tiketti suljettu.
- [Suomi.fi-kirjeiden seuranta ja linkitys määrityssivulla](https://github.com/KohaSuomi/koha-plugin-KSMessaging/issues/4): Tiketti avattu ja vastuutettu; configure-sivulle lisättiin Suomi.fi-kirjeiden seuranta ja linkitys, kirjekieliversioiden tilan näyttö, kielivalikosta johdettu kielilista, puuttuvan oletuskieliversion näyttö, Font Awesome -ikonit ja värikoodaus sekä wiki-ohjeet.
- [Laskutustyökalu: Finvoice-lähetystiedostossa kenttien merkkimäärien rajoitukset tuottavat ongelmia laskujen luonnissa](https://github.com/KohaSuomi/koha-plugin-overdue-tool/issues/39): Tiketti suljettu.
- [Availability-ratkaisu on hidas: CheckReserves-kutsu ei hyödynnä RealTimeHolds-jonoa](https://github.com/KohaSuomi/koha-plugin-rest-di/issues/14): Vastuutettu; optimointi tuodaan tuotantoon ensi viikolla.
- [EDItX-pluginin lokihakemisto /var/log/koha/editx ei ole kirjoitettavissa REST-prosessille](https://github.com/KohaSuomi/koha-suomi-utility/issues/177): Tiketti avattu ja suljettu.

#### Emmi

- [Asiakkaalle lähetettyjen viestien sisältö näyttää Ilmoitukset-näkymässä tyhjää](https://github.com/KohaSuomi/Koha/issues/2569): Viikkopäivityksessä viety ominaisuus tarvitsikin yllättäen toisen muutoksen koodia, jotta viestien sisältö pystyttiin näyttämään käyttöliittymässä oikein. Ongelma korjattiin tuotannoissa aluksi palauttamalla koodikanta muutosta edeltäneeseen tilaan ja tuomalla sitten seuraavassa viikkopäivityksessä korjaus.
- [Taustatyöt eivät toimi nexteillä](https://github.com/KohaSuomi/Koha-26x/issues/131): Syyksi paljastui taustatyö-skriptien daemon, joka käynnistyessään hakee sen hetkisen tietokantaskeeman ja käyttää sitä kunnes palvelu käynnistetään uudestaan. Tämän vuoksi hyllytarkenne-sarakkeeseen tehty muutos aiheutti taustatöiden epäonnitumiset.
- Väärät nidetyypit aiheuttavat edelleen hälytyksiä joissakin kimpoissa, vaikka tilannetta on paikottu useamman muutoksen avulla jo parempaan suuntaan.
- Versionvaihdon tikettien viemistä nexteille
- Vahvan tunnistautumisen työryhmän aloitustuspalaveri 5.11.2026
- Pääkäyttäjäpalaveri 3.11.2026

## Viikko 45

Aika: Ma 2.11. klo 9<br/>
Läsnä: Anneli, Pasi, Ari, Lari, Johanna, Emmi

### Vastuuttomat tiketit
* [kaikki tiketit](https://github.com/issues?q=is%3Aopen+is%3Aissue+owner%3AKohaSuomi+archived%3Afalse+sort%3Aupdated-desc+no%3Aassignee+-repo%3AKohaSuomi%2FBugiton+-repo%3AKohaSuomi%2FFinna-kehitysehdotukset)

### Muuta
* Viikon 45 päivitys

### Viikolla 44 tehtyä

#### Johanna

- [Vanhat väliaikaisten rajoitteiden viestit tulevat näkyviin uuden rajoitteen yhteydessä](https://github.com/KohaSuomi/Koha/issues/2130): Tiketti suljettu.
- [OUTI: 008-kenttä jää liian lyhyeksi osassa Hankintaportaalista tulevista ennakkotietueista](https://github.com/KohaSuomi/Koha/issues/2488): Tiketti suljettu.
- [EDitX sanomien portaali_order-numerot eivät enää näy EDIFACT-viestit sivulla](https://github.com/KohaSuomi/Koha/issues/2538): Vastuutettu; todettiin, että "Tiedoston nimi" muodostetaan sanoman ShipNoticeNumberista ja IssueDateTimesta, ja tiedostot nimetään esim. portaali_order_20261015154043.xml (viimeinen luku on aikaleima).
- [Uuden ovikoneen tunnuksen lisääminen SIP-palvelimelle](https://github.com/KohaSuomi/Koha/issues/2540): Vastuutettu; tunnus lisätty asetuksiin.
- [Sivutus tietueen Varaukset-sivulle - ksdev/ks-0015-bug-23269-holds-page-REST](https://github.com/KohaSuomi/Koha-26x/issues/3): Tiketti suljettu.
- [Broadcast biblios: Käännökset tarvitaan](https://github.com/KohaSuomi/koha-plugin-broadcast-biblios/issues/20): Vastuutettu; käännökset päivitettiin tarkistetun issue #20 mukaan ja ovat testattavana testeillä.
- [Ceepos: Käännökset tarvitaan](https://github.com/KohaSuomi/koha-plugin-ceepos-integration/issues/8): Vastuutettu; käännökset päivitettiin tarkistetun issue #8 mukaan ja ovat testattavana testeillä.
- [Vaihda XML::Simple moduuli toiseen.](https://github.com/KohaSuomi/koha-plugin-editx/issues/19): Tiketti suljettu.
- [Virheellisistä EditX-sanomista ei tule sähköposti-ilmoitusta](https://github.com/KohaSuomi/koha-plugin-editx/issues/21): Kommentoitu; muutetaan viestin sisältöä niin, että siinä näkyvät tiedoston nimi ja `<ShipNoticeNumber>_<IssueDateTime>`.
- [OUTI: Taivalkosken kirjaston tilaukset eivät näy Kohassa vaikka EditX-sanomat on lähetetty onnistuneesti](https://github.com/KohaSuomi/koha-plugin-editx/issues/22): Vastuutettu; todettiin, että palvelimella olevat sanomat ja tietokannan virheet käsitellään vain siltä päivältä, ja sanomat siirretään toiseen hakemistoon.
- [Epäonnistunutta EditX-sanoman käsittelyä ei voi ajaa uudelleen ilman duplikaatteja](https://github.com/KohaSuomi/koha-plugin-editx/issues/23): Vastuutettu; uudelleenajosta tehtiin turvallinen (jo kirjoitetut rivit ohitetaan, sanoma validoidaan ennen käsittelyä), lisättiin fixture-tuki (luokkien lataus, vastaanotto, otsikkolista, --clear-siivousjärjestys). Testattu Tupulla.
- [Epäonnistuneiden EDItX-tilaussanomien virheilmoitusten ongelmat](https://github.com/KohaSuomi/koha-plugin-editx/issues/24): Vastuutettu; korjattiin viestin sisältö (tiedoston nimi näkyviin), lisättiin --verbose-vaihtoehto notify_failed_editx.sh:hen ja suomennettiin duplikaattitiedoston lokiviesti. Testattu Tupulla erilaisilla virhetilanteilla.
- [Import remote biblios: Käännökset tarvitaan](https://github.com/KohaSuomi/koha-plugin-import-remote-biblios/issues/3): Vastuutettu; käännökset päivitettiin tarkistetun issue #3 mukaan ja ovat testattavana testeillä.
- [IntranetUserJS: Holds statistics: Käännökset tarvitaan](https://github.com/KohaSuomi/koha-plugin-intranetjs-hold-statistics/issues/1): Vastuutettu; lisättiin pluginin käyttöliittymän käännökset (issue #1) ja ne ovat testattavana testeillä.
- [Aktiivisten varausten näyttäminen tietuesivulla](https://github.com/KohaSuomi/koha-plugin-intranetjs-hold-statistics/issues/2): Vastuutettu; lisättiin aktiivisten varausten määrän näyttö tietuesivulle, testattavana veljenpojilla; intranetuserjs:stä poistettiin päällekäinen koodi.
- [Raportteri: Käännökset tarvitaan](https://github.com/KohaSuomi/koha-plugin-report-services/issues/16): Vastuutettu; käännökset päivitettiin issue #16 mukaan ja ovat testattavana testeillä; merge remote-tracking branch origin/ks25.
- [Availability-ratkaisu on hidas: CheckReserves-kutsu ei hyödynnä RealTimeHolds-jonoa](https://github.com/KohaSuomi/koha-plugin-rest-di/issues/14): Tiketti avattu ja vastuutettu; optimoitiin availability held()-tarkistus hyödyntämään RealTimeHolds-jonoa, lisättiin eräajo (batch) transfer- ja checkout-hauille, benchmark-skripti, populate_holds-testiapuskripti sekä syspref RESTDIDisableHeldOptimization ja ympäristömuuttuja REST_DI_DISABLE_HELD_OPTIMIZATION optimoinnin poiskytkentään. Testattu tupu-test-palvelimella.
- [Tarratulostustyökalu: Käännökset tarvitaan](https://github.com/KohaSuomi/koha-plugin-visual-label-tool/issues/13): Vastuutettu; käännökset päivitettiin issue #13 mukaan ja ovat testattavana testeillä.
- [Kohan raporttirajapintaa kutsutaan liian usein: viivakoodien duplikaatteja ei estetä](https://github.com/KohaSuomi/rfid-harava/issues/1): Tiketti suljettu; README:n kuvakaappaus päivitettiin.

#### Emmi

- Versionvaihdon tikettien viemistä nexteille
- Vahvan tunnistautumisen tyhöryhmä kutsuttu koolle
- Yhteisöpalaveri 28.10.

## Viikko 44

Aika: Ma 26.10. klo 9<br/>
Läsnä: Lari, Pasi, Ari, Emmi, Johanna, Kodo, Anneli

### Vastuuttomat tiketit
* [kaikki tiketit](https://github.com/issues?q=is%3Aopen+is%3Aissue+owner%3AKohaSuomi+archived%3Afalse+sort%3Aupdated-desc+no%3Aassignee+-repo%3AKohaSuomi%2FBugiton+-repo%3AKohaSuomi%2FFinna-kehitysehdotukset)

### Muuta
* Viikon 44 päivitys
* Nextien tilanne
  * noutohyllyihin liittyvät muutokset (hold_pickup_shelf_id) olisi hyvä saada nexteille mahdollisimman pian, koska niiden puute aiheuttaa virheilmoituksia siellä täällä ja vaikeuttaa testaamista
  * priorisoinnin fulfillment_skips aiheuttaa myös virheilmoituksia

### Viikolla 43 tehtyä

#### Johanna

- [koha-plugin-editx - Epäonnistunutta EditX-sanoman käsittelyä ei voi ajaa uudelleen ilman duplikaatteja](https://github.com/KohaSuomi/koha-plugin-editx/issues/23): Tiketti avattiin ja vastuutettiin. Uudelleenajosta tehtiin turvallinen: jo kirjoitetut rivit ohitetaan ja sanoma validoidaan ennen käsittelyä (KPEDX-23), ja uudelleenajolle lisättiin fixture-tuki (luokkien lataus, lähetyksen vastaanotto, otsikkolista ja --clear-siivouksen järjestys). Tupulle ajettiin testisanomat.
- [koha-suomi-utility - Uusi build-skripti siivoamaan vanhat build-branchit pois palvelimelta](https://github.com/KohaSuomi/koha-suomi-utility/issues/170): Tiketti vastuutettu. fetch-build-and-deploy.sh siivoaa nyt deployn jälkeen vanhentuneet build-branchit, toistaiseksi vain paikalliset; testiympäristön next-haarat poistetaan käsin.
- [koha-suomi-utility](https://github.com/KohaSuomi/koha-suomi-utility/commits/development): Dokumentoitiin trigger-build-workflow.sh:n tarvitsemat GitHub-oikeudet.
- [rfid-harava - Kohan raporttirajapintaa kutsutaan liian usein: viivakoodien duplikaatteja ei estetä](https://github.com/KohaSuomi/rfid-harava/issues/1): Tiketti vastuutettu. Viivakoodijono puretaan nyt joka tikillä, ja hakukriteerien muutos vaikuttaa myös uudelleen luettuihin niteisiin; muutokselle lisättiin TTL-testiajurin regressiotesti. Uusi versio sisältää myös listan tyhjennysnapin, ja versiot 1.1.1 ja 1.1.2 julkaistiin. Dokumentaation kuvakaappaus todettiin vanhentuneeksi ja testaaja toimitti uuden kuvan.

#### Emmi

- [Bug 34142 - Add column sublocation to items table](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=34142): Uudistukset tehty ja viety yhteisöön sekä tuotu meille testattavaksi nexteillä.
  - tähän liittyvien nexteille tehty muutosajoja ja korjauksia 
- Next-kantojen päivitykset uuteen versioon ja uudelleenindeksoinnit
- Versionvaihdon tikettien viemistä nexteille
- [Bug 43771 - Override ability for "no renewal before" part of AllowRenewalLimitOverride is not working from patron accounts unless another block exists](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=43771): Johtuen tiketistä [Bug 23415 - Notify patron fines when renewing](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=23415), Kohassa ei pystynyt ohittamaan lainojen uusimisrajoituksia kuin vain harvoissa tapauksissa ja ristiriitaisesti järjestelmäasetuksiin nähden. Yhteisöön viety korjaus tähän.

## Viikko 43

Aika: Ma 19.10. klo 9<br/>
Läsnä: Ari, Anneli, Emmi, Kodo, Johanna, Pasi

### Vastuuttomat tiketit
* [kaikki tiketit](https://github.com/issues?q=is%3Aopen+is%3Aissue+owner%3AKohaSuomi+archived%3Afalse+sort%3Aupdated-desc+no%3Aassignee+-repo%3AKohaSuomi%2FBugiton+-repo%3AKohaSuomi%2FFinna-kehitysehdotukset)

### Muuta
* Viikon 43 päivitys
* Versionvaihdon tikettien vastuutus
  * Käydään läpi myöhemmin kun kaikki ovat paikalla. 

### Viikolla 42 tehtyä

#### Johanna

- [KohaSuomi/Koha-26x - Sotuteekki - koha-plugin-ssn-provider](https://github.com/KohaSuomi/Koha-26x/issues/112): Kommentoitu, että liitännäisen siirtäessä voitaisiin käyttää koha-plugin-ssn-providerin tikettiä [#9](https://github.com/KohaSuomi/koha-plugin-ssn-provider/issues/9) koskevia testivastauksia.
- [KohaSuomi/Koha-26x - Tietuesiirtäjä - koha-plugin-broadcast-biblios](https://github.com/KohaSuomi/Koha-26x/issues/114): Tiketti vastuutettu.
- [KohaSuomi/Koha-26x - Send messages to Suomi.fi and iPost - koha-plugin-KSMessaging Public](https://github.com/KohaSuomi/Koha-26x/issues/116): Tiketti vastuutettu.
- [KohaSuomi/Koha-26x - CSP käyttöön palvelimilla koha-conf.xml-asetuksiin](https://github.com/KohaSuomi/Koha-26x/issues/117): Tiketti avattu ja vastuutettu.
- [KohaSuomi/Koha-26x - Do not allow script tags in Koha news - ksdev/ks-0037-K25-202-no-scripts-in-additional-contents](https://github.com/KohaSuomi/Koha-26x/issues/15): Tiketti vastuutettu.
- [KohaSuomi/Koha-26x - GetSuomiFiMessages - ksdev/ks-0054-K25-suomifi-messages](https://github.com/KohaSuomi/Koha-26x/issues/19): Tiketti vastuutettu.
- [KohaSuomi/Koha-26x - Taululukon vaihtaminen proccessing-tilaan viestiä luodessa - ksdev/ks-0134-bug-35734-message-queue-table-lock](https://github.com/KohaSuomi/Koha-26x/issues/28): Tiketti vastuutettu.
- [KohaSuomi/Koha-26x - Sivutus tietueen Varaukset-sivulle - ksdev/ks-0015-bug-23269-holds-page-REST](https://github.com/KohaSuomi/Koha-26x/issues/3): Tiketti vastuutettu.
- [KohaSuomi/Koha-26x - Kuljetusten hallinta RESTin kautta - ksdev/ks-0254-bug-35722-create-item-transfer-rest-api](https://github.com/KohaSuomi/Koha-26x/issues/49): Tiketti vastuutettu.
- [KohaSuomi/Koha-26x - Varausten priorisointi - ksdev/ks-0274-on-0243-KOHA-1563-prioritize-holds](https://github.com/KohaSuomi/Koha-26x/issues/57): Tiketti vastuutettu.
- [KohaSuomi/Koha-26x - EDItX-plugin - koha-plugin-editx](https://github.com/KohaSuomi/Koha-26x/issues/81): Tiketti vastuutettu.
- [KohaSuomi/Koha-26x - Import remote biblios - koha-plugin-import-remote-biblios](https://github.com/KohaSuomi/Koha-26x/issues/82): Tiketti vastuutettu.
- [koha-plugin-editx - Editx: Toistetut tilaukset eivät yhdisty, koska ISBN-täsmätyksessä haetaan vain ensimmäinen tunniste](https://github.com/KohaSuomi/koha-plugin-editx/issues/17): Tiketti avattu ja vastuutettu. Korjaus tehty ja testattu; liittyy tikettiin [#18](https://github.com/KohaSuomi/koha-plugin-editx/issues/18), jossa päätettiin täsmätä myös vanhat 10-merkkiset ISBN-tunnukset.
- [koha-plugin-editx - Vanhojen 10-merkkiä pitkien ja uusien 13-merkkiä pitkien isbn-tunnusten täsmäyttäminen](https://github.com/KohaSuomi/koha-plugin-editx/issues/18): Tiketti vastuutettu. Korjaus tehty ja testattu.
- [koha-plugin-editx - Vaihda XML::Simple moduuli toiseen.](https://github.com/KohaSuomi/koha-plugin-editx/issues/19): Tiketti avattu ja vastuutettu. XML::Simple korvattu XML::LibXML:llä hankinta-asetusten käsittelyssä (KPEDX-19).
- [koha-plugin-editx](https://github.com/KohaSuomi/koha-plugin-editx/commits/master): ISBN-täsmäystä laajennettu kattamaan kaikki tunnisteet ja molemmat ISBN-muodot (KPEDX-17, KPEDX-18). Lisätty palvelinpuolen fixture-skripti ja testit ISBN-automatch-skenaarioille, seedatuille tietueille lisätty MARC-tietue ja ks25-haara yhdistetty.
- [koha-plugin-KSMessaging - Vaihda XML::Simple moduuli toiseen.](https://github.com/KohaSuomi/koha-plugin-KSMessaging/issues/3): Tiketti avattu ja vastuutettu. XML::Simple korvattu toisella moduulilla liitännäisessä.
- [koha-plugin-ssn-provider - Testivastaukset kun on kytketty testiympäristöön.](https://github.com/KohaSuomi/koha-plugin-ssn-provider/issues/9): Kommentoitu, että testivastaukset voitaisiin tehdä versionvaihdon yhteydessä.
- [koha-suomi-utility - Selainturvallisuus: selainlaajennusten rajoittaminen](https://github.com/KohaSuomi/koha-suomi-utility/issues/163): Tiketti avattu ja saman viikon aikana suljettu.
- [koha-suomi-utility - Skelin tarkastus var/svar-hakemistojen osalta](https://github.com/KohaSuomi/koha-suomi-utility/issues/167): Kommentoitu, että Tupun, Hupun ja Lupun polut vaihdettu osoittamaan oikeaan.
- [rfid-harava - Kohan raporttirajapintaa kutsutaan liian usein: viivakoodien duplikaatteja ei estetä](https://github.com/KohaSuomi/rfid-harava/issues/1): Asiaa tutkittu tarkemmin ja julkaistu [versio 1.1](https://github.com/KohaSuomi/rfid-harava/releases/tag/v1.1).
- [rfid-harava](https://github.com/KohaSuomi/rfid-harava/commits/main): Korjattu RFID-tunnisteiden purkuvirheet palaamalla None-arvolla virheen sijaan, lisätty purkujen ja viestijaon testistö sekä estetty viivakoodien uudelleenpyyntöjen kautta raporttirajapinnan liian usein kutsuminen. Julkaisuprosessia kehitetty: versio nostettu 1.1:een, changelog ja julkaisumuistiinpannot, Windows-käännös GitHub Actionsissa sekä julkaisuskriptin korjaukset. Dokumentaatioon lisätty v1.0:n käyttöohjeet.

#### Kodo

- [Lokakuun kuukausihuolto 14.10. klo 7-9](https://github.com/KohaSuomi/Koha/discussions/2524); huoltoikkunassa asennettiin tietoturva- ja muita päivityksiä kaikille palvelimille alkaen tietokantapalvelimista. Katkot pysyivät lyhyinä eikä huollon jälkeisiä ongelma ole havaittu.
- [Koha#2505 Kimppojen yhteiset testikannat](https://github.com/KohaSuomi/Koha/issues/2505); yhteiset testiympäristöt (tupu-test, hupu-test, lupu-test) luotu ja konfiguroitu: tietokantapohjat, DNS-tietueet ja Haproxy-front/back-endit tehty. Elasticsearchin käynnistysongelmat (OCFS2-rakenne ja puuttuva varmuuskopiorepositorio) korjattu myös skeliin ja konew-skriptiin, ja testien koodikanta päivitetty ja buildattu. Tiketti suljettu.
- [Koha#2511 Kyytin nextille RunTestCronjobs](https://github.com/KohaSuomi/Koha/issues/2511); RunTestCronjobs-paikallisasetus korjattu toimimaan kaikkien kimppojen testeillä.
- [Koha#2512 Kyytin nextin testiautomaattitunnukselle järjestelmäasetuksen HoldsNeedProcessing ohitus](https://github.com/KohaSuomi/Koha/issues/2512); testiautomaatin SIP-konfiguraatioon tehty laitekohtainen HoldsNeedProcessing-ohitus pyydetysti. Toimii ilmeisesti tarkoitetusti.
- [Koha#2525 Asiakasvarmenne Broomworksille](https://github.com/KohaSuomi/Koha/issues/2525); luotiin uusi varmenneauktoriteetti (CA) ja siihen yleiskäyttöinen testivarmenne, jolla Broomworksille voidaan antaa pääsy vain testiympäristöihin ilman tuotantopääsyä. Tiketti suljettu.
- [Koha#2530 Automaatti siirtyy kirjastosta toiseen](https://github.com/KohaSuomi/Koha/issues/2530); Haminasta Ruissaloon siirtyvän lainausautomaatin institution muutettu SIP-palvelimella ja tunnuksen branchcode tietokantaan, SIP-palvelinmuutos astuu voimaan yön ajon myötä. Seuraavaksi: varmistetaan automaatín toimivuus uudessa kirjastossa.
- [Koha#2532 Veljenpoikien cronjobit](https://github.com/KohaSuomi/Koha/issues/2532); tupu-, hupu- ja lupu-testien crontabit päivitetty tottelemaan RunTestCronjobs-asetusta ja cron käynnistetty uudelleen, asetus näkyy 16.10. klo 9.30 alkaen. Seuraavaksi: harkitaan skeliin testiversiocrontabia oletukseksi.
- [koha-plugin-editx#21 Virheellisistä EditX-sanomista ei tule sähköposti-ilmoitusta](https://github.com/KohaSuomi/koha-plugin-editx/issues/21); korjaus on jo tuotannossa (ks25-branch) ja tuotannossa epäonnistuneiden sanomien sähköposti-ilmoitukset palautuvat. Seuraavaksi: pushataan korjaus myös master-branchiin ja tiedotetaan asiasta seuraavassa päivitystiedotteessa.
- [koha-suomi-utility#160 Päivitettävä konew tukemaan muuttunutta OCFS2 mount-konfiguraatiota](https://github.com/KohaSuomi/koha-suomi-utility/issues/160); konew päivitetty tukemaan uutta OCFS2-layoutia ja .map-tiedosto päivitetty uusia kontainereita varten + vanhat siivottu pois. Tiketti suljettu.
- [koha-suomi-utility#161 Kontainer skel-hakemistojen tarkistus ennen uusien kontainerien luontia](https://github.com/KohaSuomi/koha-suomi-utility/issues/161); skel-hakemisto tarkistettu ja ajantasaistettu ennen tupu-, hupu- ja lupu-test-kontainerien luontia. Tiketti suljettu.
- [koha-suomi-utility#164 elasticsearchin nodenimet skelissä väärin?](https://github.com/KohaSuomi/koha-suomi-utility/issues/164); nodenimi on jaettujen konffitiedostojen vuoksi kaikilla testinodeilla sama eikä vaikuta indekseihin, voitaisiin korvata geneerisellä nimellä kaikkien roolien konteissa. Varsinaisten indeksien nimet ovat kuitenkin konttikohtaiset ja oikein.
- [koha-suomi-utility#165 Skel-päivitykset](https://github.com/KohaSuomi/koha-suomi-utility/issues/165); skelin /var/run ja /var/lock päivitetty vastaamaan uutta OCFS2-konfiguraatiota ja sipconfig.xml korvattu placeholder-tiedostolla ilman tunnuksia. Tiketti suljettu.
- [koha-suomi-utility#166 /mnt/onsite/\[kontti\] konew:ssä tarvitsee elasticsearchin](https://github.com/KohaSuomi/koha-suomi-utility/issues/166); elasticsearchin varmuuskopiorepositorion luonti lisätty konew:hön uusien kontien luonnissa ja bin-hakemistoja siivottu. Tiketti suljettu.
- [koha-suomi-utility#167 Skelin tarkastus var/svar-hakemistojen osalta](https://github.com/KohaSuomi/koha-suomi-utility/issues/167); veljenpoikien koha-conf.xml:n pluginipolut vaihdettu osoittamaan /svar/lib/plugins.
- [koha-suomi-utility#169 Huoltoyhteydet epävakaiden nettiyhteyksien läpi](https://github.com/KohaSuomi/koha-suomi-utility/issues/169); moshin korvikkeeksi vibe-koodattu piss (Poor Internet Secure Shell), joka kaiuttaa näppäimet paikallisesti "confidence-gatedetusti" ja sietää paremmin pitkiä latensseja ja hidasta tiedonsiirtoa; yhteyksien katkeiluun ja IP-muutoksiin varaudutaan screenillä/tmuxilla. Seuraavaksi: kokeilu käytännön huoltoyhteyksissä.
- [koha-suomi-utility#168 Palvelinten kellojen viisarit vinksottaa](https://github.com/KohaSuomi/koha-suomi-utility/issues/168); Kelloissa on 5–22 sekunnin heittoja kimpoittain, koska UDP:n sulkemisen vuoksi kellot eivät synkronoidu NTP-palvelimilta. Ratkaisuvaihtoehtoja operaattorin NTP, UDP:n avaaminen tietyille palvelimille, udp2raw-tunnelointi, HTTPS-synkkaus. Tutkitaan lisää.

#### Emmi

- [Bug 34142 - Add column sub_location to items table](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=34142): Sovittu pääkäyttäjien kanssa, että hylllytarkenne eriytetään omaksi sarakkeekseen. Tehdään muutos yhteisöön ja tuodaan meille versionvaihdon yhteydessä.
- [Kirkes: kaukolainamoduuli toimimaan myös nextillä](https://github.com/KohaSuomi/Koha/issues/2528): Tunnukset lisätty palvelimelle.
- Versionvaihdon tikettien tekemistä valmiiksi paikallisesti, jotta ne voidaan viedä nexteille testattavaksi.
- Uusien testikantojen ongelmien selvittelyä.
- Pääkäyttäjäpalaveri 13.10.2026
- Yhteisöpalaveri 14.10.2026

## Viikko 42

Aika: Ma 12.10. klo 9<br/>
Läsnä: Ari, Anneli, Emmi, Lari, Kodo, Johanna, Pasi

### Vastuuttomat tiketit
* [kaikki tiketit](https://github.com/issues?q=is%3Aopen+is%3Aissue+owner%3AKohaSuomi+archived%3Afalse+sort%3Aupdated-desc+no%3Aassignee+-repo%3AKohaSuomi%2FBugiton+-repo%3AKohaSuomi%2FFinna-kehitysehdotukset)

### Muuta
* Viikon 42 päivitys
* Versionvaihdon tikettien vastuutus
  * Jokainen käy ottamassa omansa vko 42 loppuun mennessä ja katsotaan jäljelle jääneet yhdessä vkon 43 viikkopalaverissa. 

### Viikolla 41 tehtyä

#### Emmi

- [Bug 34671 - Collapsing fields in patron form allows saving without mandatory fields](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=34671): Tiketissä havaittu ongelma asiakastyypin vaihtuessa kesken asiakkaan luonnin korjattu. Samalla yksinkertaisettu korjauksen koodia.
- [Bug 34142 - Add column sub_location to items table ](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=34142): Tiketissä mainittuja QA-ongelmia korjattu. Havaittu, että osassa Kokoelmat-taulun sarakkeissa ongelmia filtteröinnin kanssa yhteisön main-kehityshaaraassa. Todettu myös, että hyllypaikalla suodatus ei toimi next-kannoissa. Harkittava onko hyllypaikka erotettava omaksi sarakkeekseen.
- [Bug 43753 - Filtering Shelving location and Collection in Holdings table uses authorized value code instead of description](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=43753): Ongelmaa tutkittu, todettu ettei ole helppo korjata. Odotellaan tarttuuko joku yhteisössä tähän.
- [Bug 43653 - Show or hide collapse/show controls on funds page based on state ](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=43653): Tiketti testattu ja sign offattu.
- KohaCon 2026 esitysten seuraaminen

#### Johanna

- [KohaSuomi/Koha - Varausten priorisointi](https://github.com/KohaSuomi/Koha/issues/1563): Kommentoitu, että asia kannattaa nostaa erilliseksi tiketiksi, jossa priorisointia havainnollistetaan tarkemmin. Todettu lisäksi, että nykyisessä toteutuksessa on selvästi häikkää. Kiitokset testituloksista, jotka auttoivat paljon.
- [KohaSuomi/Koha - Lumme: Suomi.fi-viestien käyttöönotto](https://github.com/KohaSuomi/Koha/issues/2160): Tiketti suljettu, Suomi.fi-viestit on otettu tuotantokäyttöön.
- [KohaSuomi/Koha - Palauta-nappi melkein kadonnut tietueen muutoslokilta](https://github.com/KohaSuomi/Koha/issues/2450): Tiketti suljettu.
- [KohaSuomi/Koha - Palautus-kenttä jää varausikkunan alle aktiiviseksi silloin, kun käytössä on noutohyllyt](https://github.com/KohaSuomi/Koha/issues/2489): Korjaus viety nexteille, jossa Palautus-kenttä lukitaan varaus löydetty -ikkunan ollessa auki. Selvitettiin, että aiemman korjauksen ([#2362](https://github.com/KohaSuomi/Koha/issues/2362)) yhteydessä palautuskenttä oli mennyt rikki, ja pyydettiin testaamaan molemmat tapaukset sekä käymään muutkin modaalit läpi.
- [KohaSuomi/Koha - RTHQ ei jaa niteitä noutokirjaston varaukselle, vaikka nide on siellä vapaana](https://github.com/KohaSuomi/Koha/issues/2521): Tiketti avattu ja otettu vastuulle.
- [KohaSuomi/Koha - RTHQ ei huomioi LocalHoldsPriority-rajoituksia](https://github.com/KohaSuomi/Koha/issues/2523): Analysointia varten tehty skriptit, joilla seurattiin miten prioriteettirajoitukset ohjautuvat. Epäilty ongelma välimuistissa; pyydettiin testaamaan tilannetta uudestaan LocalHoldsPriority asetuksen ollessa päällä.
- [KohaSuomi/koha-plugin-KSMessaging - Tallenna Suomi.fi-sähköpostilaatikon tila asiakaskohtaisesti (SUOMIFIMB)](https://github.com/KohaSuomi/koha-plugin-KSMessaging/issues/1): Tiketti avattu ja otettu vastuulle.
- [KohaSuomi/koha-plugin-KSMessaging - REST-virheiden näyttäminen järkevämmin](https://github.com/KohaSuomi/koha-plugin-KSMessaging/issues/2): Tiketti avattu ja otettu vastuulle. Korjaus viety päähaaraan.
- [KohaSuomi/rfid-harava - Kohan raporttirajapintaa kutsutaan liian usein: viivakoodien duplikaatteja ei estetä](https://github.com/KohaSuomi/rfid-harava/issues/1): Tiketti avattu ja otettu vastuulle.
- [KohaSuomi/koha-plugin-bibframe-manager](https://github.com/KohaSuomi/koha-plugin-bibframe-manager/commits/main): Viikon aikana kehitettiin BIBFRAME Manageria: XSLT-muunnokset tallennetaan semanttiseen varastoon, MARC 240 -alkuperäinen otsikko säilytetään, semanttiseen yhteenvetoon lisättiin toimijat ja standarditunnukset, korjattiin JSON-serialisoinnin päättymätön rekursio sekä API-vastaus karsittiin määrittelemättömistä kentistä. Lisäksi lisättiin esimerkkiset API-pyynnöt.
- [KohaSuomi/koha-suomi-utility](https://github.com/KohaSuomi/koha-suomi-utility/commits/development): Lisättiin holdsqueue-aiheisille testiskriptit ja korjattiin niiden toimintaa.
- KohaCon 2026 esityksien seuraamista.

## Viikko 41

Aika: Ma 5.10. klo 9<br/>
Läsnä: Emmi, Johanna, Pasi, Lari, Anneli

### Vastuuttomat tiketit
* [kaikki tiketit](https://github.com/issues?q=is%3Aopen+is%3Aissue+owner%3AKohaSuomi+archived%3Afalse+sort%3Aupdated-desc+no%3Aassignee+-repo%3AKohaSuomi%2FBugiton+-repo%3AKohaSuomi%2FFinna-kehitysehdotukset)

### Muuta
* Viikon 41 päivitys
* Päivystysvuorot viikosta 42 alkaen
* Versionvaihdon tikettien vastuutus
  * Jokainen käy ottamassa omansa vko 42 loppuun mennessä ja katsotaan jäljelle jääneet yhdessä vkon 43 viikkopalaverissa. 

### Viikolla 40 tehtyä

#### Johanna

- [KohaSuomi/Koha - Varausten priorisointi](https://github.com/KohaSuomi/Koha/issues/1563): RTHQ ja cron käyttävät samaa funktiota, joten myös ne huomioivat priorisoinnin. Tein listan huomioitavista asetuksista RTHQ:n osalta. Korjattu myös kadonneiden nimikkeiden puuttuminen (KOHA-2090) nexteillä.
- [KohaSuomi/Koha - Tietueiden siirto Melindaan takkuaa](https://github.com/KohaSuomi/Koha/issues/2256): Lisätty ohjeistus virheilmoituksista Broadcast-biblios-liitännäisen wikiin.
- [KohaSuomi/Koha - Uusi kaukolainapyyntö lomakkeelta katoaa Lisäkentät, jos asiakkaan kortin lukee tassulla](https://github.com/KohaSuomi/Koha/issues/2466): Tiketti suljettu.
- [KohaSuomi/Koha - Palautus-kenttä jää varausikkunan alle aktiiviseksi silloin, kun käytössä on noutohyllyt](https://github.com/KohaSuomi/Koha/issues/2489): Korjaus nexteillä.
- [KohaSuomi/koha-plugin-intranetjs-search-helpers - Haku-apurin dokumentointi](https://github.com/KohaSuomi/koha-plugin-intranetjs-search-helpers/issues/1): Ohjeistus lisätty liitännäisen README-tiedostoon.
- [KohaSuomi/koha-plugin-overdue-tool - Laskutustyökalu: Finvoice-lähetystiedostossa kenttien merkkimäärien rajoitukset tuottavat ongelmia laskujen luonnissa](https://github.com/KohaSuomi/koha-plugin-overdue-tool/issues/39): Ohjeistus lisätty laskutustyökalun dokumentaatioon.
- [KohaSuomi/koha-suomi-utility - Palvelimen auditointi skriptit](https://github.com/KohaSuomi/koha-suomi-utility/issues/159): Lisätty palvelimen auditointiskriptit ja audit-analysoija. Tiketti suljettu.
- [KohaSuomi/koha-plugin-KSMessaging](https://github.com/KohaSuomi/koha-plugin-KSMessaging/commits/main): Työstetty viestiliitännäistä (Suomi.fi-integraatio, asetukset, käännökset, testit, dokumentointi). Useita commiteja.
- [KohaSuomi/kohasuomi.github.io - Bug 0039: Dokumentoi laskuttajan nimi Finvoice-sanomassa](https://github.com/KohaSuomi/kohasuomi.github.io/commit/6691205d3a63cc9576c136eaba091f864138c001): Dokumentointikorjaus.

#### Emmi

- [Bug 34671 - Collapsing fields in patron form allows saving without mandatory fields](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=34671): Lomakkeen validoinnissa edelleen ongelmia, jos asiakastyypin vaihtaa kesken asiakkaan luonnin.
- [Takaajan muutos ei lokitu #2491](https://github.com/KohaSuomi/Koha/issues/2491): Työ aloitettu ja uusi lokitus viety yhteisöön testattavaksi. Odotellaan hetki sieltä palautetta ja katsotaan sitten missä vaiheessa tuodaan meillekin.
- [Kaukopalvelu: ILLRequestsTabs-asetus ei ota huomioon ILL_STATUS_ALIAS-auktorisoituja arvoja #2152](https://github.com/KohaSuomi/Koha/issues/2152): Tutkittu ja havaittu kaksi ongelmaa:
  - Alkuperäinen ongelma testattu yhteisössä, auktorisoiduilla arvoilla ei pysty suodattamaan. Tästä on tehty tiketti [Bug 41854 - Could ILLRequestsTabs take authorized values from ILL_STATUS_ALIAS-settings into account?](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=41854).
  - Edellisen lisäksi todettu ettei suodatus toimi muillakaan arvoilla oikein, [Bug 40892 - ILL tab with no requests shows all instead](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40892). Tikettiin avattu ongelman juurisyy ja ehdotettu yhteisölle, että sivussa olevassa suodatus valikossa tulisi näkyä kaikki tilat kerralla. Odotellaan hetki tuleeko tähän kommentteja. 
- [Tilit-näkymän Avaa kaikki / Supista kaikki -painikkeet eivät toimi #2425](https://github.com/KohaSuomi/Koha/issues/2425): Tutkittu ongelmaa. Todettu, että painikkeet toimivat kyllä oikein, mutta ne piilottavat vain alitilit (joiden käyttö meillä taitaa olla vähäistä). Anneli teki yhteisöön tiketin, jossa ehdotettiin painikkeiden nimien muuttamista ja tein siihen patchin. Meidän tikettiin ehdotettu, että jos kaikki tilit halutaan piilottumaan, tulisi tehdä kehitysehdotus.
- [IntranetUserJS: Checkout report link: Käännökset tarvitaan #3](https://github.com/KohaSuomi/koha-plugin-intranetjs-checkout-report-link/issues/3): Käännökset päivitetty vielä kerran ja viety nexteille testattavaksi.

## Viikko 40

Aika: Ma 28.9. klo 9<br/>
Läsnä: Ari, Anneli, Kodo, Emmi, Johanna, Lari, Pasi

### Vastuuttomat tiketit
* [kaikki tiketit](https://github.com/issues?q=is%3Aopen+is%3Aissue+owner%3AKohaSuomi+archived%3Afalse+sort%3Aupdated-desc+no%3Aassignee+-repo%3AKohaSuomi%2FBugiton+-repo%3AKohaSuomi%2FFinna-kehitysehdotukset)

### Muuta
* Viikon 40 päivitys
* String Freeze 30.10., viimeinen päivitys vk 45 / 3.11.

### Viikolla 39 tehtyä

#### Kodo

- [koha-suomi-utility#158 Timeout muutos Apachen proxy-passeihin](https://github.com/KohaSuomi/koha-suomi-utility/issues/158); Lisätty timeout kaikkiin rooleihin Kohan apache-konfiguraation ProxyPass-riveille, jotta Apache ei jää odottamaan hyytyneitä Starman-workereita. Tiketti suljettu.
- [koha-suomi-utility#154 Starman kaatuilut](https://github.com/KohaSuomi/koha-suomi-utility/issues/154); Starmanin systemd-unitin muutettu pakottamaan uudelleenkäynnistys kaatumistapauksissa. Muutos viety tuotantoihin ja testiympäristöihin. Tiketti suljettu.
- [koha-suomi-utility#155 Vaski: SIP-palvelimen forkkien määrän kasvatus](https://github.com/KohaSuomi/koha-suomi-utility/issues/155); Todellinen juurisyy oli pitkät varausjonot (\~1500 varausta) suosituilla nimekkeillä, mikä voisi ratketa RealTimeHoldsQueue-järjestelmäasetuksella. Tiketti suljettu.
- [koha-suomi-utility#153 Satunnaiset starman jumit](https://github.com/KohaSuomi/koha-suomi-utility/issues/153); Kirjoitettu watchdog, joka valvoo Starman- ja Apache2-prosesseja ja käynnistää Plack/Apache-sekvenssin uudelleen, jos etusivu ei vastaa määritelyn ajan sisällä. Toimii oikein ja Plack-jumien automaattinen toipuminen on käytössä. Tiketti suljettu.
- [Koha#2509 Vaskin kirjastokorttitulostuksen toteutus](https://github.com/KohaSuomi/Koha/issues/2509); Toteutus käytiin läpi palaverissa: käytetään borrowers/statusta, integraatio-ohjeistus toimitettu Pusatecille. Seuraavaksi testaukset vaski-nextillä.
- [Koha#2461 Kyyti/ Kotkan pääkirjasto: Uuden toimittajan varaustennoutoautomaatin integroiminen Kohaan](https://github.com/KohaSuomi/Koha/issues/2461); Laitevalmistajan suunnittelema lokerikon täyttötapa voi olla teknisesti ongelmallinen, koska SIP2-palautuksissa varaukset siirtyvät processing-tilaan holds-need-processing-asetuksen mukaisesti eivät noudettavana-tilaan. Asia on mahdollisesti ratkaistavissa automaatin konfiguraatiolla ja SIP-tunnusta viilaamalla. Seuraavaksi: selvitetään processing-tilan SIP-tunnuskohtaisuus.
- [Koha#2358 SIP-sanomista puuttuvat AO-kentät](https://github.com/KohaSuomi/Koha/issues/2358); Vaskissa kaikki paitsi MY-alkuiset tunnukset pitäisi olla nyt kunnossa toimittajan korjausten jälkeen. Ongelmien juurisyy oli pääosin 17/18-viestiparin Item Information -sanomissa lähettävien hälytinporttien ohjelmistopuute. Seuraavaksi: Varmistetaan Vaskin AO-puuttumislistan lyhentyminen ja seurataan MY-alkuisia tunnuksia.
- [Koha#2502 Tiedote palvelunestohyökkäyksestä 16.-17.9.2026](https://github.com/KohaSuomi/Koha/discussions/2502); 16.-17.9. palvelunestohyökkäykseen liittyvät selvitykset ja jälkihoito. Hyökkäys saatiin hallintaan torstai-aamuna, verkkoliikennettä priorisoitiin pyynnön alkuperän perusteella. Tietojen vaarantumisesta ei ole näyttöä eikä tietojen ole syytä epäillä vaarantuneen.
- [Koha Wiki: Integration Guides](https://github.com/KohaSuomi/Koha/wiki/Integration-Guides); Integraatio-ohjeistusta täydennetty OAI-PMH:n ja verkkoliikenteen priorisoinnin osalta.


#### Johanna

- [Niteen siirtäminen kuljetettavaksi mahdolliseksi rajapinnan kautta](https://github.com/KohaSuomi/Koha/issues/1732): Tiketti minulle osoitettu. Selvitin, että siirto-rajapinta ei anna määritellä lähettäjäkirjastoa, vaan Koha ottaa sen niteen holdingbranch-kentästä.
- [Varausten priorisointi: Uusi asetus, johon määritetään, kuinka monta kertaa varaus voidaan ohittaa](https://github.com/KohaSuomi/Koha/issues/2029): Tiketti minulle osoitettu. Tein aiheeseen liittyvän parannuksen nexteille, jonka jälkeen ohitusten määrä ei kasva enää samalla tavalla kuin aiemmin. Koha-25x-haarassa ksdev/ks-0274-on-0243-KOHA-1563-prioritize-holds kirjataan toteutuneet ohitukset ja huomioidaan uudet asetusarvot.
- [SIP2-rajapinnan kautta palautetun niteen notforloan-tilan päivitys ennen palautusviestin muodostamista](https://github.com/KohaSuomi/Koha/issues/2040): Tiketti suljettu.
- [Tee koha-suomi-messaging liitännäinen](https://github.com/KohaSuomi/koha-suomi-messaging/issues/9): Avasin itselleni osoitetun tiketin ja aloitin liitännäisen toteutuksen. Paikallisessa koha-plugin-KSMessaging-repossa on Pate-kirjaston tiedostot siirretty liitännäiseen, SOAP-komennot poistettu ja koodia mukautettu liitännäiseen, testit ja testisuunnitelma kirjoitettu sekä käännökset lisätty. Työ on kesken eikä sitä ole vielä julkaistu GitHubissa.
- [Authorised values: Käännökset tarvitaan](https://github.com/KohaSuomi/koha-plugin-authorised-values/issues/1): Tiketti minulle osoitettu ja tarkistetut käännökset sovellettu liitännäiseen. Käännökset ovat testattavana nexteillä.
- [Borrowersstatus: Käännökset tarvitaan](https://github.com/KohaSuomi/koha-plugin-borrowersstatus/issues/5): Tiketti minulle osoitettu ja tarkistetut käännökset sovellettu liitännäiseen. Käännökset ovat testattavana nexteillä.
- [IntranetUserJS: ItemHistoryReportLink: Käännökset tarvitaan](https://github.com/KohaSuomi/koha-plugin-intranetjs-item-history-report-link/issues/3): Tiketti minulle osoitettu, tarkistetut käännökset sovellettu ja duplikaattiset käännösavaimet yhdistetty. Käännökset ovat testattavana nexteillä.
- [IntranetUserJS: Qslip keyboard shortcut: Käännökset tarvitaan](https://github.com/KohaSuomi/koha-plugin-intranetjs-qslip-key-shortcut/issues/4): Tiketti minulle osoitettu, käännökset sovellettu ja asennussivulta poistettiin käyttämätön koodi. Käännökset asennettiin nexteille uudelleen, koska niitä ei ollut asennettu aiemmin tehdyn asennussivumuutoksen jälkeen, ja ovat nyt testattavana nexteillä.
- [IntranetUserJS: SessionExpiryNotice: Käännökset tarvitaan](https://github.com/KohaSuomi/koha-plugin-intranetjs-session-expiry-notice/issues/1): Tiketti minulle osoitettu ja tarkistetut käännökset sovellettu liitännäiseen. Käännökset ovat testattavana nexteillä.
- [IntranetUserJS: Transfers to receive patron info to checkmark: Käännökset tarvitaan](https://github.com/KohaSuomi/koha-plugin-intranetjs-transferstoreceive-patron-info-checkmark/issues/4): Tiketti minulle osoitettu. Korjasin liitännäisen nimet ja kuvaukset, poistin käyttämättömät asennusmäärittelyt ja korjasin asennussivun otsikkoerottimen. Käännökset asennettiin nexteille.
- koha-plugin-bibframe-manager: Lisäsin vaiheen 25, jossa XSLT-muunnoksen tulos tallennetaan semanttiseen storeen. Lisäksi poistin vanhan biblio_metadata-rakenteen ja siihen liittyvät käyttämättömät toiminnot sekä nimesin muunnoksen standardiarvon arvoksi bibframe2.
- koha-plugin-broadcast-biblios: Lisäsin README-ohjeistukseen kohdan SRU-hausta.
- koha-suomi-utility: Lisäsin SIP2-itsepalveluliikenteen päivittäisen seurantatyökalun, joka raportoi halutun päivän tapahtumat, tulostaa raporttiin välimerkit ja soveltaa pyyntömäärän raja-arvoja asiakaskohtaisesti. Kirjautumistunnuksia verrataan case-insensitive-muassa sekä analyysissä että päivittäisessä raportissa, ja työkalu lukee myös lokien kierrätysarkistot uusimmasta vanimpaan numerojärjestyksessä. Lisäksi seuraan /var/log/koha-hakemiston virhelokeja kierrätysarkistoineen sekä SIP2-päätteiden ja salasanojen käyttöä tapahtuma-analyysin kanssa, ja vaihdoin lokien oletuspolun. Kehitys-haaraan tuli lisäksi työkalu, joka raportoi seuraavaan Koha-versioon puuttuvat ksdev-haarat, sekä prepare-upgrade hyväksyy nyt sekä GH_TOKEN- että GITHUB_TOKEN-muuttujan.

#### Emmi

- Versionvaihdon tiketöinti: 26x-tietovarantoon luotu tiketit tuotavista ominaisuuksista ja Koha-Suomen liitännäisistä.
- [Bug 34671 - Collapsing fields in patron form allows saving without mandatory fields](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=34671): Asiakastyyppiä vaihtaessa pakollisen asiakasmääreen tarkistus menee rikki. Korjataan yhteisön tikettiin ja tuodaan korjaus meillekin versionvaihdon yhteydessä.
- Yhteisöön on tehty remonttia Kalenteri-työkaluun, jolla on vaikutusta myös meillä työkaluun tehtyihin korjauksiin. Tutkittu työkalujn toimivuutta.
- [IntranetUserJS: Checkout report link: Käännökset tarvitaan](https://github.com/KohaSuomi/koha-plugin-intranetjs-checkout-report-link/issues/3): Käännökset päivitetty ja viety nexteille testattavaksi. 
- [OUTI: Muhoksen kirjaston palautusautomaatille uusi SIP-tunnus](https://github.com/KohaSuomi/Koha/issues/2503): Tunnukset lisätty palvelimelle.
- [Kyytin testikantaan kirjastokoodit kaukolainamoduulia varten](https://github.com/KohaSuomi/Koha/issues/2340): Kyyti-nextille lisätty vielä pari kirjastokoodia.
- Asiantuntijapalaveri 21.9.2026
- Pääkäyttäjäpalaveri 22.9.2026

## Viikko 39

Aika: Ma 21.9.2026 klo 9<br/>
Läsnä: Ari, Anneli, Pasi, Lari, Kodo, Johanna, Emmi

### Vastuuttomat tiketit
* [kaikki tiketit](https://github.com/issues?q=is%3Aopen+is%3Aissue+owner%3AKohaSuomi+archived%3Afalse+sort%3Aupdated-desc+no%3Aassignee+-repo%3AKohaSuomi%2FBugiton+-repo%3AKohaSuomi%2FFinna-kehitysehdotukset)

### Muuta
* Viikon 39 päivitys

### Viikolla 38 tehtyä

#### Johanna

- [EditX-sanomien lähetys REST-rajapinnan kautta](https://github.com/KohaSuomi/koha-plugin-editx/issues/6): tiketti suljettu. EditX-sanomien lähetys REST-rajapinnan kautta on valmistunut (koha-plugin-editx).
- Kehittäjien tapaaminen ja Koha-seminaariin Oulussa.
- "Varastolokerotieto niteille"-palaveri Turun kanssa.

#### Emmi

- [OKM-raportointityökaluun mahdollisuus määritellä tietty nidetyyppi tilastoinnista pois](https://github.com/KohaSuomi/koha-plugin-OKM-stats/issues/26): Asetuksessa ilmeni virhe, jonka vuoksi asetuksen puuttuminen esti raporttien ajamisen palvelimelle. Virhe korjattu ja ominaisuus on jälleen testattavissa.
- [OKM-raportointiliitännäinen: Ylimääräisten koodien siivous](https://github.com/KohaSuomi/koha-plugin-OKM-stats/issues/27): Ylimääräiset koodit siivottu ja testattu, ettei siivouksella ollut vaikutusta liitännäisen toimintaan. Viedään tuotantoon.
- [IntranetUserJS: HoldID: Käännökset tarvitaan](https://github.com/KohaSuomi/koha-plugin-intranetjs-holdid/issues/2): Ruotsinkäännösryhmässä tarkistetut käännökset tehty liitännäiseen. Tämän yhteydessä huomattu, että liitännäisessä on edelleen asetuksiin liittyvää koodia, jota ei tarvita JS-liitännäisissä. Turha koodi siivottu pois ja käännöksien korjaus testattu, viedään käännökset seuraavaksi tuotantoon.
- [IntranetUserJS: Changes to search page: Käännökset tarvitaan](https://github.com/KohaSuomi/koha-plugin-intranetjs-changes-to-search-page/issues/2): Ruotsinkäännösryhmässä tarkistetut käännökset tehty liitännäiseen. Myös tästä liitännäisestä löytyi turhaa koodia, joka on nyt siivottu pois ja käännöksien korjaus testattu, viedään käännökset seuraavaksi tuotantoon.

## Viikko 38

Aika: Ma 14.9.2026 klo 9<br/>
Läsnä: Anneli, Ari, Emmi, Johanna, Kodo, Lari, Pasi

### Vastuuttomat tiketit
* [kaikki tiketit](https://github.com/issues?q=is%3Aopen+is%3Aissue+owner%3AKohaSuomi+archived%3Afalse+sort%3Aupdated-desc+no%3Aassignee+-repo%3AKohaSuomi%2FBugiton+-repo%3AKohaSuomi%2FFinna-kehitysehdotukset)

### Muuta
* Viikon 38 päivitys
* Päivystysvuorot viikosta 39 alkaen

### Viikolla 37 tehtyä

#### Emmi

- [OKM-raportointityökaluun mahdollisuus määritellä tietty nidetyyppi tilastoinnista pois](https://github.com/KohaSuomi/koha-plugin-OKM-stats/issues/26): Todettu, että KAUKOLAINA-nidetyyppi on otettava pois kaikista tilastoista. Asetus tehty ja viety testattavaksi.
- [OKM-raportointityökalu: Käännökset tarvitaan](https://github.com/KohaSuomi/koha-plugin-OKM-stats/issues/24): Käännökset tehty ja viety testattavaksi. Ruotsinkäännösryhmä käy läpi ruotsinnokset, niitä korjattava tarvittaessa.
- [OKM-raportointiliitännäinen: Ylimääräisten koodien siivous](https://github.com/KohaSuomi/koha-plugin-OKM-stats/issues/27): Liitännäisestä on siivottava pois muihin kuin OKM:n raportteihin liittyvä koodi. Tiketöity, työn alla.
- [Lappi : EditX-virheistä ei ole tullut sähköposteja 11/2025 jälkeen](https://github.com/KohaSuomi/Koha/issues/2487): EditX-virheilmoituksista huomattiin ettei uusia ilmoituksia ole tullut 5.3.2026 jälkeen (Lapissa 2025 marraskuuta jälkeen). Virheilmoitusten lähettämiseen tarkoitettua cron-skriptiä ei ollut enää symlinkattuna palvelimelle, jolloin crontab ei enää löytänyt sitä. Symlinkkaus on korjattu.
- [Laskutustyökalu: Finvoice-lähetystiedostossa kenttien merkkimäärien rajoitukset tuottavat ongelmia laskujen luonnissa](https://github.com/KohaSuomi/koha-plugin-overdue-tool/issues/39): Testattu muutosta ja todettu toimivaksi.
- [Bug 43469 - Duplicate records in biblio and deletedbiblio tables if deleting records metadata fails](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=43469): Korjaus viety yhteisöön testattavaksi.
- Melindapalaveri 10.9.2026

#### Johanna

- [Nide tarttui palautuksessa kiinni varaukseen, joka ei ollut jonon ensimmäinen](https://github.com/KohaSuomi/Koha/issues/1550): vastuutettu. Analysoitu palautuksen täsmäytysprosessia. Todennäköiseksi syyksi arvioitu, että niteen tai varauksen tila ehtii muuttua ennen palautusta, eikä täsmäytys tee enää uutta laskentaa.
- [Varausten priorisointi](https://github.com/KohaSuomi/Koha/issues/1563): vastuutettu. Kirjastoryhmän omituinen priorisointi jäljitettiin tähän ominaisuuteen, ja siitä tehty tiketti Kansalliskirjaston koha-plugin-rest-di -projektiin (issue #46). Ryhmätäsmäytyksen korjausta työstetty oksalla ks-0274-on-0243-KOHA-1563-prioritize-holds: GiveLibraryAndGroup täytti aiemmin viimeisen ryhmäosuman ensimmäisen sijaan (KOHA-1563).
- [Laskutustyökalu: Finvoice-lähetystiedostossa kenttien merkkimäärien rajoitukset tuottavat ongelmia laskujen luonnissa](https://github.com/KohaSuomi/koha-plugin-overdue-tool/issues/39): vastuutettu. Lisätty yksikkötestit Finvoice-osion process_xml- ja finvoice_to_html-funktioille. Muutos on testattavissa nexteilla ja testeillä, mutta lopullinen testaus on Koha-Suomen vastuulla, koska tarkistus tehdään siirron yhteydessä.
- [Laskutukseen liittyvän rajoituksen automaattinen poistuminen](https://github.com/KohaSuomi/koha-plugin-overdue-tool/issues/40): vastuutettu. Uusi versio viety nexteille ja testeille: laskutusrajoitus poistuu automaattisesti, kun laskutettu nide palautetaan, vaikka muita myöhässä olevia lainoja olisi (KPODUE-40).
- koha-plugin-editx: korjattu fi-FI-käännösvirhe, lisätty REST API:n POST-päätepisteen käyttöoikeustiedot, korjattu ilmoituksen vastaanottajan käsittely ja lisätty konfigurointiapuskriptit. Päivityssuunnitelmaa täydennetty SQL-skriptillä, ja ks25-haara yhdistelty masteriin.
- koha-suomi-utility: kehitetty viikkokooste-skriptiä, muun muassa paikallisten git-repojen rekursiivinen haku. fetch-build-and-deploy.sh:ssä paikalliset muutokset stasataan ennen checkoutia ja epäonnistuneesta checkoutista näytetään oikea git-virhe.
- Melindapalaveri 10.9.
- Koha-seminaariesityksen tekemistä ja hiomista.

## Viikko 37

Aika: Ma 7.9.2026 klo 9<br/>
Läsnä: Ari, Anneli, Lari, Pasi, Emmi, Johanna, Kodo

### Vastuuttomat tiketit
* [kaikki tiketit](https://github.com/issues?q=is%3Aopen+is%3Aissue+owner%3AKohaSuomi+archived%3Afalse+sort%3Aupdated-desc+no%3Aassignee+-repo%3AKohaSuomi%2FBugiton+-repo%3AKohaSuomi%2FFinna-kehitysehdotukset)

### Muuta
* Viikon 37 päivitys
* Turun aineistohotelli-palaveritiedustelu support-lootassa


### Viikolla 36 tehtyä

#### Kodo

- [koha-suomi-utility#156 Plack workermäärien ja SIP2 forkkien optimointi](https://github.com/KohaSuomi/koha-suomi-utility/issues/156); Plack workerien ja SIP2 palvelinforkkien määrät optimoidaan. Muutoksia testataan 3.-7.9. ja otetaan käyttöön syyskuun huollossa. Seuraavaksi: Toteutetaan suunnitellut konfiguraatiomuutokseti huollossa. [Tiedotettu githubin discussionsissa](https://github.com/KohaSuomi/Koha/discussions/2482).
- [koha-suomi-utility#155 Vaski: SIP-palvelimen forkkien määrän kasvatus](https://github.com/KohaSuomi/koha-suomi-utility/issues/155); SIP-palvelimen sanomien kulun hitauden vuoksi Vaskin Plack workermäärää kasvatettiin. Workermäärät määritettiin sittemmin uusiksi kaikille kimpoille (ks #156). SIP-hitailun todennäköiseksi syyksi paljastui kuitenkin tiettyihin nimekkeisiin (esimerkiksi Satu Rämön Tinna) liittyvät pitkät varausjonot. Suositellaan että Vaski ottaa käyttöön real time holds queuen varausten täyttämisen nopeuttamiseksi.
- [koha-suomi-utility#154 Starman kaatuilut](https://github.com/KohaSuomi/koha-suomi-utility/issues/154); Starman kaatuu satunnaisesti (hyvin harvoin, mutta joskus), jolloin Koha lakkaa vastaamasta. Korjataan muuttamalla starman systemd-unittia pakottamaan uudelleenkäynnistyksen kaatumistapauksissa. Muutos tehty ja testattavana.
- [koha-suomi-utility#153 Satunnaiset starman jumit](https://github.com/KohaSuomi/koha-suomi-utility/issues/153); Starman jumittelee satunnaisesti 1-2 kertaa kuussa. Ratkaisuna kehitetään watchdog, joka valvoo workereiden käytettävyyttä ja tarvittaessa lisää workereitä sekä tyhjentää Apache-request-jonon. Watchdog on kehitetty ja on testikäytössä.
- [koha-suomi-utility#152 Uusi service-check apache/plack read-erroreiden seuraamiseen](https://github.com/KohaSuomi/koha-suomi-utility/issues/152); Luotu service-check, joka raportoi plack-error.logissa havaituista read-erroreista. Testattavana.
- [koha-suomi-utility#151 Harkkatunnuksen poistaminen käytöstä](https://github.com/KohaSuomi/koha-suomi-utility/issues/151); Kesä-Ollin tunnukset poistettu käytöstä. Tiketti suljettu.
- [koha-suomi-utility#150 Apache konfiguraatiomuutos (workerimäärän lisäys)](https://github.com/KohaSuomi/koha-suomi-utility/issues/150); Apachen scoreboardilta loppuu tila käyttötilanteissa, joten kasvatetaan kokeeksi serverimäärää ja worker-threadien määrää tuotannoissa. Todennäköisempi ongelma on kuitenkin starman workereihin eikä apacheen liittyvä, joten emme odota tältä liikoja.
- [Koha#2474 Integraatiot ylläpidettäväksi vain Wikissä](https://github.com/KohaSuomi/Koha/issues/2474); Integraatiot siirretään ylläpidettäväksi vain Wikissä, jossa niiden ylläpito on tarpeellista. Seuraavaksi: Siirto Wikiin käynnistetty. Täydennettävä vielä OAI:n ja EDItX REST:in osalta.
- [Koha#2464 Ovikoneet "spämmäävät" Item Information Requesteja](https://github.com/KohaSuomi/Koha/issues/2464); RFID-ovikoneet lähettävät samasta niteestä useita Item Information Request -sanomia sekunnin sisällä. Asiasta on neuvoteltu ovikonevalmistajan kanssa ja korjaus on lupeissa. Aikataulusta ei kuitenkaan tällä hetkellä varmaa tietoa.
- [Koha#2370 Task scheduler -toiminnon käyttö raporteissa](https://github.com/KohaSuomi/Koha/issues/2370); Task scheduler -toiminto otettu käyttöön raporteissa. Ei toteuteta. Tiketti suljettu.
- [Koha#2358 SIP-sanomista puuttuvat AO-kentät](https://github.com/KohaSuomi/Koha/issues/2358); Useasta kimpasta tulee SIP-sanomia, joista puuttuu AO-kenttä. Tarkistuslistat toimitettu kimppojen pääkäyttäjille. Tietyissä kimpoissa edelleen puutteita, selvittely ja korjaus jatkuu.
- [Koha#1829 EDItX RSA1 avainten vaihto](https://github.com/KohaSuomi/Koha/issues/1829); Kirjastopalvelun avain vaihdettu ja testattu. RSA1 voidaan poistaa käytöstä (avaan erillisen tiketin). Tiketti suljettu.
- [Koha#2475 Syyskuun kuukausihuolto 9.9. klo 7-9](https://github.com/KohaSuomi/Koha/discussions/2475); Syyskuun kuukausihuollossa asennetaan tietoturva- ja muut päivitykset kaikille palvelimille alkaen tietokantapalvelimista. Lisäksi optimoidaan starman workerien ja SIP2-palvelinforkkien määrää.
- [Koha#2461 Kyyti/Kotkan pääkirjasto: Uuden toimittajan varaustennoutoautomaatin integroiminen Kohaan](https://github.com/KohaSuomi/Koha/issues/2461); Kotkaan tulossa syksyllä uuden toimittajan ulkoautomaatti varausten noutoa varten. Seuraavaksi: Aloituspalaveri laitevalmistajan kanssa 7.9. klo 12.00.

#### Emmi

- [OKM-liitännäinen: Sarakkeet piilottuvat väärin](https://github.com/KohaSuomi/koha-plugin-OKM-stats/issues/23): Osa sarakkeiden piilotuksista esti sarakkeen lukuja näkymästä käyttöliittymässä. Korjattu, testattu ja viedään tällä viikolla tuotantoon.
- [OKM-raportointityökaluun mahdoll
isuus määritellä tietty nidetyyppi tilastoinnista pois](https://github.com/KohaSuomi/koha-plugin-OKM-stats/issues/26): Yritetty selvittää mistä kaikista tilastoista KAUKOLAINA-nidetyyppi tulisi ottaa pois. 
- [Useamman lehden vastaanotossa mahdollista aiheuttaa virhe 500](https://github.com/KohaSuomi/Koha/issues/2443): Yhteisöstä tuotu muutos "Item type for older issues" kentän vihjetekstiin.  
- [Tietopyyntö asiakkaalta](https://github.com/KohaSuomi/Koha/issues/2479): Asiakkaan tiedot toimitettu kimpan pääkäyttäjälle.
- [Kirkes: IntranetUserJS-päivitys](https://github.com/KohaSuomi/Koha/issues/2476): Päivitys tehty yhdessä kimpan pääkäyttäjän kanssa.
- [SIP2-tunnukset Keravan uuden palautusautomaatin toiselle koneelle](https://github.com/KohaSuomi/Koha/issues/2481): Tunnukset lisätty palvelimelle.
- [Bug 43469 - Duplicate records in biblio and deletedbiblio tables if deleting records metadata fails](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=43469): Kesällä meillä ilmeni ongelmia tietueiden metadatan poistamisessa, joka aiheutti kantaan tupla-tietueita biblio- ja deletedbiblio-tauluhin, reikiä indeksiin yms. Tehty yhteisöön tiketti, jossa ehdotetaan poiston "perumista" virhetilanteen ilmetessä. Korjaus työn alla.
- [Vahvalla tunnistautumisella asiakkaaksi rekisteröityminen](https://github.com/KohaSuomi/Koha/issues/2418): Ajatuksesta hyödyntää Joensuun FormBox-palvelua luovuttu, toteutetaan todennäköisesti itse. Palautetaan tiketti asiantuntijaryhmään, joka päättää jatkosta.
- Vaskin hidastelut ja kaatumiset:
  - Hidastelua 31.8.2026, palvelut käynnistetty uusiksi.
  - Koko Kohan kaatuminen 1.9.2026, palavelut käynnistetty uusiksi.
  - SIP-automaattejen hidastelun selvittelyä, hidastelun syynä todennäköisesti joidenkin tietueiden pitkät varasujonot.
- Seuraavan versionvaihdon suunnittelua, seuraavaksi versioksi valittu versio 26.05.04
- Pääkäyttäjäpalaveri 1.9.2026
- Yhteisöpalaveri 2.9.2026

#### Johanna

* [Editx: Käännökset tarvitaan](https://github.com/KohaSuomi/koha-plugin-editx/issues/16): Vastuutettu. Käännökset on viety next- ja testiympäristöihin.
* [Laskutukseen liittyvän rajoituksen automaattinen poistuminen](https://github.com/KohaSuomi/koha-plugin-overdue-tool/issues/40): Vastuutettu. Rajoituksen automaattista poistumista testattu OUTin nextillä.
* [Salasanan automaattinen uusiminen](https://github.com/KohaSuomi/koha-suomi-messaging/issues/5): Vastuutettu. Automaattiset ajot on lisätty kaikkiin mainittuihin tuotantoihin.
* koha-suomi-utility: kehityshaaralla fetch-build-and-deploy.sh-skriptiin lisätty GitHub-token-tuki ja pakotettu token-pohjainen haku.
* koha-plugin-editx: master- ja ks25-v2-haaroilla korjattu process_edi_messages-tiedostonimi, poistettu käyttämättömiä metodikutsuja, lisätty REST-rajapinnan kuvaus README:hen sekä päivitetty käännökset (KPEDX-16).
* koha-plugin-bibframe-manager: Viety hybridisuunnitelmaa käytäntöön usealla osalla: lisätty hierarkkinen tietokantakaavio tietomallille (Work→Expression→Manifestation→Item), otettu LoC:n BIBFRAME 3-tasoinen malli kanoniseksi tallennusmuodoksi (Option A) ja johdettu siitä nelitasoinen WEMI, lisätty LoC BIBFRAME 2.0 -kaksoisstandardin tuki editointinäkymässä, semanttinen normalisoija (nide linkitetään Kohan items-tauluun), kielen tunnistus Work-klusteroinnille, summary-rakentaja, komponenttiosien synkronointi (Phase 9), MARC- ja BIBFRAME-tallennusgeneraattorit (Phases 10–11), Elasticsearch-hakemistosynkronointi konfiguroitavilla dokumenttimalleilla (Phase 12) sekä summary-pohjaiset API-lukemat (Phase 13). Suunnitelmaa täydennetty myös työklusteroinnilla ja ihmistarkistuksella.
* koha-suomi-messaging: salasanasta rajattu pois kenoviivat (ks25, master).

## Viikko 36

Aika: Ma 31.8.2026 klo 9<br/>
Läsnä: Ari, Anneli, Pasi, Emmi, Johanna, Lari, Olli, Kodo

### Vastuuttomat tiketit
* [kaikki tiketit](https://github.com/issues?q=is%3Aopen+is%3Aissue+owner%3AKohaSuomi+archived%3Afalse+sort%3Aupdated-desc+no%3Aassignee+-repo%3AKohaSuomi%2FBugiton+-repo%3AKohaSuomi%2FFinna-kehitysehdotukset)

### Muuta
* [Viikon 36 päivitys](https://github.com/KohaSuomi/Koha/discussions/2471)

### Viikolla 35 tehtyä

#### Johanna

* [Lainaus-välilehdelle huomautus ettei tyhjä asiakashaku ole mahdollista](https://github.com/KohaSuomi/Koha/issues/2075): Kommentoitu: selaimen valkoinen varoitus tulee automaattisesti, kun kenttä on määritelty pakolliseksi html-tasolla, ja se käyttää selaimen kieltä Kohan kielen sijaan. Mustat varoitukset on tehty JavaScriptillä. Ratkaisu katsottu toimivaksi; jos yhteisöstä tulee muutoksia, ne otetaan käyttöön.
* [Epäonnistuneiden taustatöiden säilytysaika ja lisäys siivousajoon päätöksen mukaisesti](https://github.com/KohaSuomi/Koha/issues/2408): Tiketti vastuutettu eteenpäin ja asian käsittely jatkuu.
* [Nidepakettiin liitetyille niteille kertymään lainaustilastot](https://github.com/KohaSuomi/Koha/issues/2416): Tiketti vastuutettu eteenpäin ja asian käsittely jatkuu.
* [Palauta-nappi melkein kadonnut tietueen muutoslokilta](https://github.com/KohaSuomi/Koha/issues/2450): Vastuutettu. Selvitetty, että lastun next-ympäristössä Tietuesiirtäjä on disabled-tilassa, minkä takia nappi ei näy.
* [Kokeillaan, saako Kansalliskirjaston EDItX-liitännäisen mergettyä meidän liitännäisen kanssa](https://github.com/KohaSuomi/koha-plugin-editx/issues/15): Vastuutettu. Kommentoitu testaushuomioita outi-nextiltä.
* [Laskutustyökalu: Finvoice-lähetystiedostossa kenttien merkkimäärien rajoitukset tuottavat ongelmia laskujen luonnissa](https://github.com/KohaSuomi/koha-plugin-overdue-tool/issues/39): Vastuutettu Johanna ja Olmih02.
* [Salasanan automaattinen uusiminen](https://github.com/KohaSuomi/koha-suomi-messaging/issues/5): Vastuutettu. Toimintoa koottu; loput on tarkoitus laittaa maanantaina.
* [Kahden kloonin tuki prod/test-ympäristöille](https://github.com/KohaSuomi/koha-suomi-utility/issues/125): Tiketti suljettu.
* [TLS 1.3 protokolla lähettäminen palvelimelta.](https://github.com/KohaSuomi/koha-suomi-utility/issues/147): Tiketti vastuutettu eteenpäin ja asia käsitelty.
* koha-plugin-editx: ks25-v2-haaraan lisätty päivityssuunnitelma, epäonnistuneet edifact_messages -viestit mukaan notify-skriptiin sekä breadcrumbs- ja tyylimuutoksia.
* koha-plugin-print-pdf-notices: ks25-haaraan korjattu peruutus-/uudelleenlähetys-toimintojen kilpailutilanne; peruutettaessa viestit haetaan uudelleen (KOHA-2221).
* Koha-25x: ksdev/ks-0310-haaralla (bug 34460) korjattu henkilöstökategorian tarkistus käyttämään data-typename-attribuuttia sekä tt-tiedoston käännöslauseiden syntaksi.
* Koha-translations: ks25- ja ks25-v2-haaroihin korjattu po-tiedostojen sekainen järjestys, päivitetty default-flag ja yhdistelty haaroja.
* Tehty Koha-seminaarin BIBFRAME-esitystä.

#### Anneli

##### Vikojen selvittely ja testaus

- Tutkittu Vaskin raportoima ongelma: uudella hyllyvarausraportin skriptillä hyllyvarauslistalla näkyy vain ensimmäinen nidevaraus ([Tiketti #2259](https://github.com/KohaSuomi/Koha/issues/2259#issuecomment-5369856455))
- Tutkittu kaukolainan lisäyslomakkeen lisäkenttien katoamisongelmaa, kun kirjastokortin lukee viivakoodilukijalla ([Tiketti #2466](https://github.com/KohaSuomi/Koha/issues/2466))
- Testattu emottomat osakohteet -raportin nimekehakuun tehtyä muutosta ([Tiketti #1739](https://github.com/KohaSuomi/Koha/issues/1739))
- Tutkittu tieteellisten järjestelmässä ilmennyttä Koha-Suomen käytössä ollutta vanhaa items.paidfor-sarakkeen ilmestymistä heille. Sarake esti tietueiden haravoitumisen Finnaan. Kenttä oli tullut mukaan jostain heidän käyttämästään kuvailupohjasta, Koha-Suomella sitä ei ollut enää useampaan vuoteen ja se on poistettu tietokannasta ja kuvailupohjista.

##### Muutosten toteutus

- Lisätty Tätin tietuenäyttöjen mukautuksiin Liittyvä nimeke -rimpsut pyynnön mukaisesti ([Tiketti #2284](https://github.com/KohaSuomi/Koha/issues/2284#issuecomment-5369884052))
- Lisätty Raporttikirjastoon Jaetun kuvailutietokannan siivouksiin liittyviä raportteja
- Viety Kohan ruotsinkieliset käännökset Githubiin ja lisätty mukaan seuraavaan päivitykseen
- Kerätty liitännäisten käännöksiä suljetuista käännöstiketeistä ja avattu tikettejä uudelleen

##### Päivitykset ja julkaisut

- Tehty ja julkaistu viikon 35 päivitystiedote ([Tiedote](https://github.com/KohaSuomi/Koha/discussions/2462))
- Muutettu päivityksessä mukana olleiden tikettien tilaksi "Ratkaisu ehdotettu"
- Asetukset-dokumentaation päivitystyötä

##### Kyselyt ja palautekeruu

- Kysytty pääkäyttäjiltä mielipiteitä kaukopalvelun tekstimuutosehdotuksesta ([Tiketti #2437](https://github.com/KohaSuomi/Koha/issues/2437))
- Kysytty tiketissä, onko tarvetta päivittää Kohan ohjetta suomeksi tiketissä tehtyjen muutosten vuoksi ([Tiketti #2075](https://github.com/KohaSuomi/Koha/issues/2075))
- Kysytty Koha-seminaarin esittelijöiltä, voiko heidän osuutensa striimata ja tallentaa, jos striimaus päätetään järjestää.

##### Palaverit ja yhteistyö

- Osallistuttu pääkäyttäjäpalaveriin
- Osallistuttu kuvailuryhmän kokoukseen
- Osallistuttu tieteellisten palaveriin
- Osallistuttu ruotsin käännösryhmän palaveriin, jossa käyty läpi uudet käännökset ja liitännäisten käännökset


##### Hallinnolliset tehtävät

- Tehty tilavarauksia Keskustakirjasto Saareen Koha-Suomelle 16.9.2026
- Luettu ja ajantasaistettu Mattermostin ja Slackin keskusteluja
- Päivitetty ja lähetetty Elementin/Matrixin liittymisohjeita kuvailuryhmälle


##### Tikettien hallinta

- Käyty läpi avoimia tikettejä ja päivitetty niiden tiloja


#### Kodo

- [Koha#2469 Nide ja tietue poistettu Kohasta, silti näkyy Finnassa](https://github.com/KohaSuomi/Koha/issues/2469); Korjataan olemalla yhteydessä Finna-toimistoon, Finna-indeksit ovat kansalliskirjaston hallinnassa eikä meillä ole keinoja auditoida ja korjata Finna-indeksejä. OAIn toiminta tarkistettu ja se toimii oikein. Tiketti suljettu.
- [Koha#2465 Vaaran tietopyyntö: PIN-koodin pituus](https://github.com/KohaSuomi/Koha/issues/2465); Vaaraan tullut tietopyyntö PIN-koodin maksimipituudesta. PIN-koodit tallennetaan vakiomittaisina suolattuina tiivisteinä, varsinainen salasana ei ole tallennettuna. PIN-koodin tai salasanan pituudelle ei ole järjestelmän pakottamaa teknistä ylärajaa. Tiketti suljettu.
- [Koha#2464 Ovikoneet "spämmäävät" Item Information Requesteja](https://github.com/KohaSuomi/Koha/issues/2464);  Lähtevien pyyntöjen määrää ei ole nykyiseessä ohjelmistossa mahdollista rajoittaa, mutta laitevalmistaja lupaa ohjelmistokorjauksen, aikataulu selvinnee ensi viikolla. 
- [koha-suomi-utility#148 SIPoHTTP integraatio-ohje](https://github.com/KohaSuomi/koha-suomi-utility/issues/148); SIPoHTTP tarvitsee ulospäin jaeltavan integraatio-ohjeen. Ohje luotu, yhdistetty vanhemman ohjeen kanssa ja siirretty julkiseen wikiin. Ohjeistusta täydennetty. Seuraavaksi täydennetään vielä OAI:n osalta.
- [koha-suomi-utility#147 TLS 1.3 protokolla lähettäminen palvelimelta](https://github.com/KohaSuomi/koha-suomi-utility/issues/147); Suomi.fi-viestit alkaa hyväksymään vain TLS 1.3 protokollan requesteja. Molemmat suunnat käyttävät TLSv1.3, ei vaadi muutoksia.
- [Koha#2431 Biblio\_control\_fields -taulun päivitys](https://github.com/KohaSuomi/Koha/issues/2431); Taulun päivitysväliä tihennetty kuvailuryhmän toivomuksen mukaisesti 15 minuuttiin. Tiketti suljettu.
- [Koha#2370 Task scheduler -toiminnon käyttö raporteissa](https://github.com/KohaSuomi/Koha/issues/2370); Ei voida toteuttaa turvallisesti ja luotettavasti. Task Schedulerissä on suhteellisen hiljattain ollut mm. Remote Code Execution-haavoittuvuus ja siinä on ilmeinen SQL-injektioriski. Seuraavaksi: Keskustelua pääkäyttäjäpalaverissa tarpeesta cronin kautta ajettavalle raportille.
- [Koha#2358 SIP-sanomista puuttuvat AO-kentät](https://github.com/KohaSuomi/Koha/issues/2358); Useasta kimpasta tulee SIP-sanomia, joista puuttuu AO-kenttä. Suurin osa kimpoista kunnossa. Vaaraan ja Vaskiin AO:ttomia vielä tulee.
- [Koha#1829 EDItX RSA1 avainten vaihto](https://github.com/KohaSuomi/Koha/issues/1829); RSA1 disabloitu uusissa OpenSSH-versioissa jo yli vuosi sitten, koska se käyttää haavoittuvaa SHA1-algoritmia. Meillä RSA1 on vielä EDItX:lle sallittu, koska on annettu aineistontoimittajille aikaa uusia avaimensa. Storia, Woima ja Puppe kunnossa. Kirjastopalvelua odotetaan edelleen. RSA1-tuki poistetaan syyskuun loppuun mennessä, josta varoitettu Kirjastopalvelua.
- [Koha#746 Nideryhmät-toiminnon kehittäminen ja käyttöönotto](https://github.com/KohaSuomi/Koha/issues/746); Vaskissa testattu EnableItemGroupHolds. Asia on Finna-työpajassa käsiteltävien listalla. Nostetaan asia esille kansalliskirjaston Koha-tiimin kanssa Koha-Seminaarissa Oulussa.

## Viikko 35

Aika: Ma 24.8.2026 klo 9<br/>
Läsnä:

### Vastuuttomat tiketit
* [kaikki tiketit](https://github.com/issues?q=is%3Aopen+is%3Aissue+owner%3AKohaSuomi+archived%3Afalse+sort%3Aupdated-desc+no%3Aassignee+-repo%3AKohaSuomi%2FBugiton+-repo%3AKohaSuomi%2FFinna-kehitysehdotukset)

### Muuta
* Viikon 35 päivitys

### Viikolla 34 tehtyä

#### Johanna

* [Emottomien osakohteiden listaus käyttöliittymään](https://github.com/KohaSuomi/Koha/issues/2055): Tiketti suljettu.
* [Tulosta ilmoituksia -liitännäisessä peruuta-painiketta painaessa sivu ei päivity automaattisesti](https://github.com/KohaSuomi/Koha/issues/2221): Vastuutettu. Peruuta- ja uudelleenlähetys-toimintojen kilpailutilanne (race condition) korjattu ja korjaus viety master-haaraan; uusi versio toimitettu testi- ja next-ympäristöihin. Tikettiin kommentoitu, että korjaus voidaan sisällyttää seuraavaan päivitykseen, sillä liitännäinen poistuu käytöstä Suomi.fi-siirtymän myötä.
* ["email"-oletusyhteydenottotapa-ajo kimppoihin, joilla asiakkaan vanhentumisilmoitusviestit pakotettuna](https://github.com/KohaSuomi/Koha/issues/2342): Tiketti suljettu.
* [Varausten noutohyllyt: Hyllyä lisätessä valikkojen sisältö ei järjesty kuvauksen/nimen mukaan](https://github.com/KohaSuomi/Koha/issues/2394): Vastuutettu. Korjaus saatettu nexteille: järjestysvertailu tehdään nyt kirjaimet isoiksi muuntaen, jolloin valikoiden sisältö järjestyy kuvauksen/nimen mukaan odotetusti.
* [Varauksen noutomuistutukset eivät lähde määrittelyiden mukaisesti](https://github.com/KohaSuomi/Koha/issues/990): Vastuutettu. Tikettiin jätetty kommentti toimivuuden varmistamiseksi ja tiketin sulkemisen arvioimiseksi.
* [Varauslokiin ei päivity tietoa osasta Varaukset-sivun kautta tehdyistä muutoksista](https://github.com/KohaSuomi/Koha/issues/1333): Vastuutettu. Ongelmat liittyvät rajapintoihin, jotka päivittävät vain yhden tilan. Pitäisi tehdä yhteisöön tiketit lokituksesta.
* [Tietokannan tietojen siivousautomatiikkaa tietueille](https://github.com/KohaSuomi/Koha/issues/511): Vastuutettu. Tikettiin kommentoitu: kesäkuun muutosmäärät ovat vähäisiä, mutta Vaski-aineistosta löytyi yksi tapaus, jossa termin muutos ei ollut onnistunut (tietue 3970203: "vuorovaikutusterapia" olisi pitänyt muuttua muotoon "hoitomenetelmät"). Tämä on tapahtunut sen takia, että $2-osakentässä ei ole ollut arvoa yso/fin, siinä on pelkkä yso.
* [Kokeillaan, saako Kansalliskirjaston EDItX-liitännäisen mergettyä meidän liitännäisen kanssa](https://github.com/KohaSuomi/koha-plugin-editx/issues/15): Vastuutettu. Havaittu, että lähderepossa oli vaihdettu versiohaaraa; haara aiotaan palauttaa ja tavoitteena on saada uusi versio tuotantoon.
* [Laskutukseen liittyvän rajoituksen automaattinen poistuminen](https://github.com/KohaSuomi/koha-plugin-overdue-tool/issues/40): Vastuutettu. Korjaus (KPODUE-40: lainauskiellon automaattinen poisto laskutetun aineiston palautuksen yhteydessä) saatettu testi- ja next-versioille sekä yhdistetty master-haaraan; laadittu testaussuunnitelma.
* [Korjaa pdf.css:n polku oikeaan liitännäiseen](https://github.com/KohaSuomi/koha-plugin-print-pdf-notices/issues/4): Tiketti suljettu.
* [Full CI Build + Server Pull Deploy](https://github.com/KohaSuomi/koha-suomi-utility/issues/140): Tiketti suljettu.
* [TLS 1.3 protokolla lähettäminen palvelimelta.](https://github.com/KohaSuomi/koha-suomi-utility/issues/147): Uusi tiketti avattu.
* koha-plugin-bibframe-manager: Bibframe-tallennusta koskevia suunnitelmia lisätty ja toteutuksen suunnitelma siirretty docs-kansioon, suunnitelma on laitettu Kansalliskirjastolle arvioitavaksi; lisäksi korjattu strukturoitua JSON-tulostusta (UTF-8-käsittely ja sisäkkäisten elementtien poiminta).
* koha-plugin-broadcast-biblios: korjattu update_finto_vocab.pl-skripti ohittamasta tietueita sivutuksen yhteydessä (ks25-haara) sekä hiljennetty ylimääräinen debug-tulostus.
* Koha-25x: KOHA-1563-siirtohaaralla peruutettu aiempi paikallisten varausten priorisointikorjaus (GiveLibraryAndGroup) revertillä.
* Suomi.fi:n infotilaisuus kehittäjille torstaina 20.8.2026 klo 13-14.30. Poiminnat: Vanhat rajapinnat lopettavat toimintansa 31.12.2026, käytetään vain RESTiä. DDV:n TKJ-sopimus on kilpailutettu uudestaan, voi joutua tekemään jotain muutoksia PDF-asetteluihin ja rajapintaan lähetettävään datarakenteeseen. REST-kutsut tulee lähettää TLS 1.3 muodossa, jossain vaiheessa hyväksytään vain se.

#### Anneli

##### Seminaari- ja tapahtumatoimet

* Koha-seminaarin ohjelman viimeistely, julkistus ja ilmoittautumisen avaaminen
* Seminaarikutsujen lähettäminen
* Seminaarin striimauskyselyiden käsittely (monipuolinen tiedontarve eri puolilta)
* Uutta ja tulossa -esityksen suunnittelua
* Tutustumisleikin täydennystä
* Ideointipajan suunnittelua


##### Kehitystyö ja tekninen toteutus

* Emottomat osakohteet -raportin testausta, tulosten säätöä (hakulinkki emoon) ja Tätiin lisäämistä. [Tiketti 1739](https://github.com/KohaSuomi/Koha/issues/1739)
* Kehitysehdotuksen kommentointia kaukolainojen viestiasetuksista. [Tiketti 2459](https://github.com/KohaSuomi/Koha/issues/2459)
* Editx-liitännäisen testaaminen kahden kimpan next-kannassa. [Tiketti #15](https://github.com/KohaSuomi/koha-plugin-editx/issues/15)
* Bugzilla-bugin  sign-off: [Prevent reserves of items the users have already on their possession](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=39977)
* Ongelmanratkaisua ja tukipyyntöjen käsittely
* Raportterin ongelman selvittelyä: [Tiketti #2458](https://github.com/KohaSuomi/Koha/issues/2458)
* Laskutusliitännäisen ongelma, jossa käyttäjälle näkyi edelleen edellisen toimipisteen laskutettavat. Ehdotettu sivun lataamista ctrl+F5.
* OUTIn varausvirheen analyysi: OUTIssa oli Kellossa palautettu yksi vanhentunut varaus, mutta se ei ollutkaan ollut vanhentunut. Lokeilta näkyi, että virkailija oli muuttanut varauksen viimeiseksi noutopäiväksi 21.8., joten varaus ei ole ollut ajon mielestä vanhentunut ajohetkellä. Viimeiseksi noutopäiväksi päivittyi nidettä palautettaessa 19.8., mikä aiheutti sen, että se näytti päivämäärän mukaan olevan vanhentunut.
* Z39.50-haun käyttämättömien hakukohteiden piilottamisen neuvominen
* Keskustelua 15 vuotta täyttäneet yhteystietojen tarkistustarpeesta Kirkesissä

##### Kokoukset ja yhteistyö

* Maanantainen viikkopalaveri
* Asiantuntijaryhmän kokouskutsu, kokous, muistio ja muistion julkistus
* Pääkäyttäjäpalaveri
* Ruotsin kielen käännöspalaveriin valmistautuminen (palaveriajan etsintä)
* Tieteellisten kirjastojen kanssa keskustelua Kaukopalvelu-toiminnoista

##### Käännökset ja lokalisaatio

* Laskutustyökalun käännösten keräys ja tarkistus
* Liitännäisten käännöstikettien tilan muutos odottaa-tilaan
* Weblate-käännösongelman korjaus ([Renew-termien](https://translate.koha-community.org/translate/koha/main/messages/fi/?checksum=bf8d2dfff6bae21c) epätoivottu muutos kertautuneena muutoksena)


##### Dokumentaatio ja hallinto

* [Asiakastyypit-dokumentaation](https://koha-suomi.fi/dokumentaatio/asetukset/#5-asiakastyypit) päivitys asiantuntijaryhmässä päätettyjen muutosten mukaisesti
* Testattavien tikettien läpikäynti ja testaaja-tietojen päivittäminen
* Kyytiläisille pohja uutiskirjettä varten

## Viikko 34

Aika: Ma 17.8.2026 klo 9<br/>
Läsnä: Anneli, Johanna, Ari, Olli, Kodo, Lari

### Vastuuttomat tiketit
* [kaikki tiketit](https://github.com/issues?q=is%3Aopen+is%3Aissue+owner%3AKohaSuomi+archived%3Afalse+sort%3Aupdated-desc+no%3Aassignee+-repo%3AKohaSuomi%2FBugiton+-repo%3AKohaSuomi%2FFinna-kehitysehdotukset)

### Muuta
* Viikon 34 päivitys
* Päivystysvuorot viikosta 34 lähtien

### Viikolla 33 tehtyä

#### Anneli
##### Järjestelmäasetukset, dokumentointi ja ohjeistukset
- **Asetus‑päivitykset** — Asetukset-sivun asiakastyyppi‑osion päivitys tiketin [#2237](https://github.com/KohaSuomi/Koha/issues/2237) mukaisesti sekä yleinen ajantasaistus.  
- **ClearPermissionsAutomatically‑dokumentointi** — Lisäys järjestelmäasetuksiin.  
- **Asiakastyyppioikeuksien dokumentointi** — Huomio, että oikeus sallia käyttäjäoikeudet puuttui dokumentaatiosta; tiketin avaus dokumentointia varten.  
- **Poimintaryhmien dokumentointi** — Lisäys Käyttöönotto-ohjeisiin: [https://koha-suomi.fi/dokumentaatio/kayttoonotto-ohjeita/#poimintaryhm%C3%A4t-hyllyvarausraportille](https://koha-suomi.fi/dokumentaatio/kayttoonotto-ohjeita/#poimintaryhm%C3%A4t-hyllyvarausraportille)  

##### Testaus, tiketit ja tekniset selvitykset
- **Nidetyyppien varattavuusongelman selvitys** — Tiketti [#2453](https://github.com/KohaSuomi/Koha/issues/2453): varattavuus estetty oletussäännöissä (LaNu 63 vrk).  
- **Raporttikirjaston päivitys** — Tiketin [#2327](https://github.com/KohaSuomi/Koha/issues/2327) raporttien lisäys raporttikirjastoon ja tiketin sulkeminen.  
- **Bugzilla‑tikettien läpikäynti** — Sähköpostitse tulleiden tikettien heräteviestien läpikäynti.  
- **Käännösten tarkistus ja lisäys** — Useiden tikettien käännösten lisääminen ja tarkistaminen.  
- **Raporttien päivitykset ja testaus**  
  - Tiketti [#2373](https://github.com/KohaSuomi/Koha/issues/2373): ylimääräiset välilyönnit 001/003-kentissä.  
  - Tiketti [#2306](https://github.com/KohaSuomi/Koha/issues/2306): raportin lisäys Tätiin ja testaus.  
  - Tiketti [#2380](https://github.com/KohaSuomi/Koha/issues/2380): kyselyn korjaus puuttuvan 773w-sarakkeen vuoksi.  
  - Tiketti [#2218](https://github.com/KohaSuomi/Koha/issues/2218): tiketin vapautus seuraavalle yrittäjälle.  
- Tiketin [#2455](https://github.com/KohaSuomi/Koha/issues/2455) toteutuksen pohdintaa.  
- **Asiakasvarmenteen testaus** — Uuden varmenteen asennus ja toimivuuden testaus.

##### Viestintä, tiedotus ja koordinointi
- **Viikkopäivityksen tiedote** — Viikon tilannekatsaus.  
- **Lihavointi-ohjeen näkyvyystiedotus** — Ohje näkyy nyt suomeksi ja ruotsiksi.  
- **Bugzilla‑viestien käsittely** — Saapuneiden viestien läpikäynti.  
- **Pääkäyttäjien muistuttaminen** — FA-pohjan 003-kentän lisäämisen kuittaukset sekä tiketin #2375 kuittauspuutteet.  

#####  Koha-seminaari ja asiantuntijaryhmät
- **Seminaariohjelman kehittely ja alustava tiedotus** — Ohjelman suunnittelu ja viestintä esittelijöille.  
- **Asiantuntijaryhmän esityslista** — koonti ja lähetys.  
- **Tieteellisten Koha-kirjastojen palaveriin** osallistuminen
- **Pääkäyttäjien viikkopalaveri**

##### Selvitykset ja ongelmatilanteet
- **Koha-hitauspalautteen selvitys Lastussa** — Palvelimilla ei näkynyt ongelmia; järjestelmä toimi normaalisti. Kyseessä ehkä paikallinen verkon hidastelu
- **Viestiasetusten järjestys** — Käyttäjien tarpeiden kartoitus.

##### Viikkotyöt
- **[Viikkopäivityksen tiedote](https://github.com/KohaSuomi/Koha/discussions/2451)**  
- **Ajantasalle pyrkiminen loman jälkeen** — Sähköpostin, Matrixin ja moninaisten keskustelukanavien läpikäyntiä.
 
#### Johanna

* [Varausten priorisointi](https://github.com/KohaSuomi/Koha/issues/1563): Vastuutettu. Kommentti: Tuohon suorituskykyyn ollaan mietitty, että voisikohan kokeilla RealTimeHoldsQueue-järjestelmäasetusta. Luulen, että testeillä ei anna oikeaa kuvaa, koska siellä ei ole oikeasti liikennettä. Kommentti: Kirjastoryhmän hassu priorisointi jäljittyi sitten kuitenkin tähän pääominaisuuteen. Se olisi tärkeä korjata, jotta koko ominaisuus olisi edes käyttökelpoinen.
* [Siirto-toiminnossa puutteita kun siirrettävään teokseen kohdistuu varaus](https://github.com/KohaSuomi/Koha/issues/1564): Tiketti suljettu.
* [Lokien katselu -toiminnossa palautettujen tietueiden toistettuja osakenttiä katoaa](https://github.com/KohaSuomi/Koha/issues/1913): Vastuutettu. Kommentti: Tähän on tuotu korjaus nexteille.
* [Vaski: Raporttien ajaminen Raportterin kautta epäonnistunut](https://github.com/KohaSuomi/Koha/issues/2232): Tiketti suljettu.
* [IntranetUserJS: Muutokset hakusivulla - väärä ruotsinkielinen termi](https://github.com/KohaSuomi/Koha/issues/2386): Kommentti: Master-haaran muutoksia ei ole viety ks25-haaraan, se pitäisi tehdä niin saadaan kommitit ajan tasalle ja voidaan päivittää tuotannossa.
* [Palauta-nappi melkein kadonnut tietueen muutoslokilta](https://github.com/KohaSuomi/Koha/issues/2450): Vastuutettu. Kommentti: Tämä on nexteillä. Kommentti: Nappi on nyt korjattu, ongelma oli suomenkielisessä versiossa. Lisäsin sille myös Kohan nappivärin.
* [View reports ja View saved -käännösten korjaus](https://github.com/KohaSuomi/Koha-translations/issues/89): Tiketti suljettu.
* [IntranetUserJS: Add links to record in Finna: Käännökset tarvitaan](https://github.com/KohaSuomi/koha-plugin-intranetjs-cart-link-to-record-in-finna/issues/3): Tiketti suljettu.
* [Sivutus raporttirajapintaan](https://github.com/KohaSuomi/koha-plugin-report-services/issues/17): Tiketti suljettu.
* koha-plugin-broadcast-biblios: Muutoksia termien ja nappien tyyleihin sekä palautettujen tietueiden käsittelyyn toimintolokista.
* koha-suomi-utility: Käännösten asennus swapin jälkeen.
* kohasuomi.github.io: Viikon 32 yhteenvedon lisääminen.

#### Kodo
- [Elokuun kuukausihuolto](https://github.com/KohaSuomi/Koha/discussions/2447); Kuukausihuolto tehtiin normaalisti keskiviikkoaamuna. Huollon yhteydessä tuotantokohien ajoa front-end nodeilla muutettiin hieman huoltokatkoaikojen minimoimiseksi.
- [koha-suomi-utility#145 Uuden ajojärjestyksen vaatimat muutokset](https://github.com/KohaSuomi/koha-suomi-utility/issues/145); Uusi ajotapa vaatii muutoksia plan:iin. Toteutettu koplaniin -c (cycle) optio nodejen kierrättämiseen + mahdollisuus tallentaa ja palauttaa useampia planeja sekä pika-avuste. Seuraavaksi: Tiedotetaan meillä sisäisesti.
- [koha-suomi-utility#144 Kuukausihuollon dokumentaatio](https://github.com/KohaSuomi/koha-suomi-utility/issues/144); Dokumentaation ensimmäinen versio on githubissa, mutta se on ajotavan muuttuessa jo valmiiksi vanhentunut. Seuraavaksi: Päivitetään dokumentaatio.
- [koha-suomi-utility#143 Update holds to pull service-checkin päivitys](https://github.com/KohaSuomi/koha-suomi-utility/issues/143); Uuden update-skriptin tarvitsema muutos service-checkkiin tehty prod, test, next ja pushattu githubiin development/master. Tiketti suljettu.
- [Koha#2370 Task scheduler -toiminnon käyttö raporteissa](https://github.com/KohaSuomi/Koha/issues/2370); Raporttien ajastamista suoraan käyttöliittymästä ei voida toteuttaa turvallisesti ja luotettavasti. Vaihtoehdoksi jää tehdä tarvittaessa palvelinpäähän cron-skriptejä, jotka toimittavat sähköpostitse tai muuta soveltuvaa tiedonsiirtoväylää pitkin tiedot haluttuun paikkaan.
- [Koha#1858 About-sivu herjaa puuttuvasta Weasyprint-työkalusta](https://github.com/KohaSuomi/Koha/issues/1858); Tämä natkutus on jossain kohtaa kadonnut, vaikka weasyprinttiä ei ole asennettu. Tiketti suljettu.

## Viikko 33

Aika: Ma 10.8.2026 klo 9<br/>
Läsnä: Johanna, Lari, Anneli, Kodo

### Vastuuttomat tiketit
* [kaikki tiketit](https://github.com/issues?q=is%3Aopen+is%3Aissue+owner%3AKohaSuomi+archived%3Afalse+sort%3Aupdated-desc+no%3Aassignee+-repo%3AKohaSuomi%2FBugiton+-repo%3AKohaSuomi%2FFinna-kehitysehdotukset)

### Muuta
* [Manuaalisesti asetettujen eräpäivien aikakorjaus](https://github.com/KohaSuomi/Koha/issues/2415)
  * Pohditaan pääkäyttäjien palaverissa ti 11.8.2026, otetaanko triggeri käyttöön.
* Viikon 33 päivitys

### Viikolla 32 tehtyä

#### Kodo

- [Koha#2449 Vanhojen Koha-koodivarantojen arkistointi](https://github.com/KohaSuomi/Koha/issues/2449); Vanhojen Koha-versioiden (Koha-22x, Koha-23x ja Koha-24.05) koodivarannot täytyy arkistoida. Arkistoitu. Tiketti suljettu.
- [Koha#2448 Porlammin lainausautomaatin lainauspaikka on Pohjan kirjasto](https://github.com/KohaSuomi/Koha/issues/2448); Asiakas näkee Porlammin automaatilla lainatessaan väärän lainauspaikan (Pohjan kirjasto). Korjattu virheellinen konfiguraatio SIP-palvelimella. Tiketti suljettu.
- [Koha#2446 Koha-tietovarannon siivous](https://github.com/KohaSuomi/Koha/issues/2446); Tietovarannosta on siivottu pois vanhan Kohan branchit sekä koodikanta. Brancheista on paikalliset kopiot, joita säilytän hetken aikaa siltä varalta, että jotain tulee ikävä. Vanhan Kohan koodi löytyy edelleen repositorion git-historiasta. Tiketti suljettu.
- [Koha#2442 Tietokantaan roikkumaan jäävät kuljetukset](https://github.com/KohaSuomi/Koha/issues/2442); OUTIssa havaittu tapaus, jossa vanha kuljetus jäi roikkumaan tietokantaan uuden kuljetuksen luomisen jälkeen. Ratkaisisin tämän ehkä branchtransfersissa suoraan. Siellä voitaisiin uutta kuljetusta luotaessa perua lähtökohtaisesti pois kaikki aiemmat niteeseen kohdistuvat kuljetukset ja merkitä cancellation_reasoniin "New transfer". Ainakin yksi tapauksista näyttää liittyvän siihen että joitain niteitä on siirrelty toimipisteestä toiseen palauttamatta niitä Kohassa. Seuraavaksi: Implementoidaan suunnitellut muutokset branchtransfersiin.
- [Koha#2431 Biblio_control_fields -taulun päivitys lukitsee biblio_metadata taulun](https://github.com/KohaSuomi/Koha/issues/2431); Vanha päivitys-skripti aiheutti deadlock-tilanteita. Uusi skripti kirjoitettu ja otettu käyttöön. Ei enää vaikuta aiheuttavan ongelmia. Tiketti suljettu.
- [koha-suomi-utility#142 Mistral AI käyttöönotto](https://github.com/KohaSuomi/koha-suomi-utility/issues/142); Github Co-pilotin käyttöehtojen ja kustannusten muuttuessa testataan niiden korvaajaksi vaihtoehtoista eurooppalaisia Mistral AI kielimalleja. Tutkitaan myös mallien integroitumista Koha-Suomen kehitysympäristöihin sekä yleistä suorituskykyä Kohan koodimuokkauksissa ja ylläpidossa. Seuraavaksi: Testataan ja arvioidaan mallien sopivuutta tarkemmin.
- [Koha#2415 Eräpäivän kellonajaksi muodostuu 00:00 mikäli eräpäivän kirjoittaa käsin](https://github.com/KohaSuomi/Koha/issues/2415); Järkevää ratkaista yhteisön kautta, mutta purkkarautalankaratkaisuna yhteisön toimintaa odotellessa voitaisiin lisätä issues-tauluun triggeri, joka muuttaa date_due kellonajan aina 23:59:00:ksi. Seuraavaksi: Larilla on korjaus datepickeriin, mutta tehdään mahdollinen triggeri, odotetaan yhteisön korjausta ja poistetaan triggeri myöhemmin.
- [Koha#2370 Task scheduler -toiminnon käyttö raporteissa](https://github.com/KohaSuomi/Koha/issues/2370); Periaatteessa mahdollista, mutta kuormanhallinnan näkökulmasta ei välttämättä oikein toivottavaa. Varmastikin tarvitaan ainakin selkeät "guidelinet" mitä saa ajastaa. Seuraavaksi: Keskustellaan meillä sisäisesti, käytetään mahdollisesti asiantuntijaryhmässä ja määritellään ohjeet/säännöt raporttien ajastamiseen.

#### Emmi

* [Plugari signum_builder_ks.pl:stä varoitus "Unrecognized escape.."](https://github.com/KohaSuomi/Koha/issues/2441): Huomattu tutkiessa nidetyyppien häviämistä. Plugarissa ei ole escapetettu regexiä oikein, jolloin lokeille syntyy runsaasti varoituksia. Muuten plugari toimii kuten pitääkin. Korjaus viety testiympäristöihin testattavaksi.
* [Nidetyypin generointi ei virheen sattuessa vapauta nidetyyppi-kenttää](https://github.com/KohaSuomi/Koha/issues/2444): Nidetyypin generoinnin value builderista on jäänyt puuttumaan nidetyyppi-kentän vapautus virheen sattuessa. Tällä on voinut olla jotain tekemistä puuttuvien nidetyyppien kanssa. Korjaus viety testiympäristöihin testattavaksi. 
* [Useamman lehden vastaanotossa mahdollista aiheuttaa virhe 500](https://github.com/KohaSuomi/Koha/issues/2443): Jos asetus makePreviousSerialAvailable on käytössä ja kausijulkaisuiden vastaanotossa unohtaa täyttää jonkin pakollisen kentän, voi nidetyyppi kadota kokonaan. Näin tapahtuu kuitenkin vain, jos lisättäviä niteitä on 3. Korjaus viety yhteisöön ja testiympäristöihin testattavaksi.
* [Bug 41500 - Expired hold charge value containing decimal with fraction dropped when editing a rule](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=41500): Korjauksessa ilmennyt ongelmia, kun asetuksessa CurrencyFormat on käytössä arvo FR. Pilkut ja pisteet eivät toimi tällöin oikein. Tämä johtui tarpeettomasta koodinpätkästä, joka on nyt poistettu patchista. Liittyy tikettiin [Laina- ja maksusääntöjen muokkaus: sääntöön tallennettu 'Vanhentuneen varauksen maksu' -arvo ei aina näy säännön muokkauksessa](https://github.com/KohaSuomi/Koha-25x/issues/187). Ei vaadi muutoksia meidän päässä, koodi toimii meillä sellaisenaan. Ei aiheuta myöskään muutoksia kentän toiminnallisuuteen tulevassa versionvaihdossa.
* [OKM-liitännäinen: bde-taulun rivien päivittymisessä ongelmia](https://github.com/KohaSuomi/koha-plugin-OKM-stats/issues/22): Kaikille kimpoille on ajettu korjaukset bde-taulun deleted- ja deleted_on-sarakkeisiin.
* Paranneltu kehittäjien ohjeistusta
* Yhteisöpalaveri 5.8.

#### Johanna

* [Koha#2369 Muuta item.yaml määrityksessä external_id vastaamaan tietokannan barcode-arvoa](https://github.com/KohaSuomi/Koha/issues/2369): Vastuutettu. Pidempiä viivakoodeja voi kokeilla testi- ja next-ympäristöissä. Uutta ympäristöjen rakennustapaa kehitetään; siinä tarkistetaan tietokannasta merkkimäärä ja tehdään muutos swagger-kuvaukseen.
* [Koha#2386 IntranetUserJS: Muutokset hakusivulla - väärä ruotsinkielinen termi](https://github.com/KohaSuomi/Koha/issues/2386): Tiketti suljettu.
* [Koha#2394 Varausten noutohyllyt: Hyllyä lisätessä valikkojen sisältö ei järjesty kuvauksen/nimen mukaan](https://github.com/KohaSuomi/Koha/issues/2394): Vastuutettu. Myös aineistotyypit järjestetään nyt luonnollisesti. Korjaus viety testeille ja nexteille.
* [Koha#2396 Varausten noutohyllyt: Prioritettijärjestys lakkasi toimimasta](https://github.com/KohaSuomi/Koha/issues/2396): Vastuutettu. Korjaus viety testeille ja nexteille. Alasvetovalikon sisältö järjestyy prioriteettijärjestykseen, mutta haussa luonnolliseen järjestykseen.
* [koha-plugin-ceepos-integration#10 Ceepos-maksutoiminto ilmoittaa lähettäneensä maksun kassaan, vaikka oikeaa kassaa (maksutyyppiä) ei ole valittuna](https://github.com/KohaSuomi/koha-plugin-ceepos-integration/issues/10): Vastuutettu. Toimipistetarkistus siirretty ennen kassakutsua ja käsittelyilmoitus palautettu entiseen paikkaansa. Korjaus testeillä (KPCPU-10).
* [koha-suomi-utility#140 Full CI Build + Server Pull Deploy](https://github.com/KohaSuomi/koha-suomi-utility/issues/140): Vastuutettu. Kokonaisuus testattu testi- ja next-ympäristöissä ja toimii paria verkkohäiriötä lukuunottamatta. Buildia ja deployta kehitetty edelleen: fetch-build-and-deploy.sh, cache ja uusintayritykset, container-rooli, swap, ympäristömuuttujat ja token-parannukset, vanhojen ympäristöbranchien poisto sekä käyttökatkosyhteenveto.
* Koha-25x: Bug 39140 -korjaus biblio_level_itemtypes-kentän luonnolliseen lajitteluun osana priorisointihaaraa (KOHA-1563).

## Viikko 32

Aika: Ma 3.8.2026 klo 9<br/>
Läsnä: Johanna, Emmi, Kodo, Ari ja Lari

### Vastuuttomat tiketit

### Muuta
* Viikon 32 päivitys
  * OKM tilastotaulun (biblio_data_elements korjauksia)
  * biblio_control_fields parannuksia
* Asiakasvarmenteiden tekeminen ja jakaminen kimppoihin.
  * Sovittava pääkäyttäjäpalaverissa kennelle varmenteet toimitetaan
  * Lari tekee varmenteet
  
### Viikolla 31 tehtyä

#### Kodo
* [Koha#1829 EDItX RSA1 avainten vaihto](https://github.com/KohaSuomi/Koha/issues/1829);
Keskusteltu kirjastopäivillä KiPan edustajien kanssa RSA-avaimista. He lupasivat hoitaa asian, mutta uutta avainta ei edelleenkään ole saatu 31.7. mennessä.
* [Koha#2306 001+003 kentissä päällekkäisyyksiä](https://github.com/KohaSuomi/Koha/issues/2306); Raportti tarkistettu, ei vaadi muutoksia uudistuneen biblio_control_fieldsin vuoksi.
* [Koha#2372 Tietueet, joissa on tyhjä 003-kenttä](https://github.com/KohaSuomi/Koha/issues/2372); Raportti tarkistettu, ei vaadi muutoksia muuttuneen biblio_control_fieldsin vuoksi.
* [Koha#2373 Raportti tietueista, joissa on 001- tai 003-kentissä alussa tai lopussa ylimääräisiä välilyöntejä](https://github.com/KohaSuomi/Koha/issues/2373);
Koska biblio_control_fields -taulun kenttiin menevä data on osakohde- ja tietueyhdistelyn vuoksi nyt normalisoitu, ei tätä kyselyä enää voi tehdä biblio_control_fieldsistä. Raportti muutettu kyselemään suoraan biblio_metadatasta kahdella erilaisella ratkaisulla, ExtractValue ja Regexp, joista Regexp -tapa on nopeampi. Raportin ajamiseen meni testissä noin kaksi minuuttia, joka ei ole nopea, mutta on siedettävä. Kyselyä voi vielä olla mahdollista hieman nopeuttaa.
* [Koha#2380 Raportti tuplaosakohdetietueista, joissa on sama 001+003-yhdistelmä](https://github.com/KohaSuomi/Koha/issues/2380);
Osakohteiden linkkitiedot lisätty biblio_control_fields-tauluun, joten raportti muutettiin kyselemään siitä biblio_metadatan parsimisen sijaan. Tämä tapa on nopeampi ja aiheuttaa vähemmän kuormaa tietokantapalvelimelle.
* [Koha#2405: OUTI: Itsepalvelutoiminnon Valmis-painikkeessa toimimattomuutta](https://github.com/KohaSuomi/Koha/issues/2405); Osa SCO:n tarvitsemista resursseista oli asiakasvarmenteen takana. SCO:ta varten on lisätty poikkeukset palomuurille ja tarvittavat resurssit ovat nyt käytettävissä myös ilman asiakasvarmennetta. Testattu OUTIssa ja vaikuttaisi nyt toimivan oikein.
* [Koha#2431 Biblio_control_fields -taulun päivitys lukitsee biblio_metadata taulun](https://github.com/KohaSuomi/Koha/issues/2431);
Entinen päivitysskripti aiheutti deadlock-tilanteita ja hidasti/jumitteli Kohaa. Skripti on kirjoitettu kokonaan uudelleen (SQL -> Perl). Data käsitellään erissä eikä taululukkoja enää pitäisi syntyä. Ainoastaan uudet ja muuttuneet tietueet käsitellään kullakin ajokerralla, joka nipistää päivitysajon keston muutamaan sekuntiin. Testattu vaski-testillä ja commitoitu utilityyn (development & master). Otettu käyttöön kaikissa tuotannoissa tunnin päivitysvälillä. Seurataan toimintaa ja mahdollisesti tihennetään tarvittaessa päivitysväliä.
* [Koha#2435 TäTi-testin biblio* tauluista puuttuu indeksit](https://github.com/KohaSuomi/Koha/issues/2435);
Tätin biblio* -tauluista oli tietokantayhdistelyn seurauksena pudonnut taulujen indeksit, joka hidasti tauluihin tehtäviä hakuja merkittävästi. Lisätty puuttuvat indeksit + poistettu tällä välin kantaan syntyneet biblionumber 0 duplikaatit.

#### Johanna
* [FIx syntax error on workflow](https://github.com/KohaSuomi/koha-suomi-utility/commit/af0e8fdf520c568939b43b733f505b05c7ea64e3) (master)
* [FIx syntax error on workflow](https://github.com/KohaSuomi/koha-suomi-utility/commit/83fd817471b77ed3fcc5ac9f48b4f2365e240663) (development)
* [KOHA-2369: Add schema check to build workflow](https://github.com/KohaSuomi/koha-suomi-utility/commit/9d4006bd2142af5c913966077296934b19f83c9e) (master)
* [KOHA-2369: Add schema check to build workflow](https://github.com/KohaSuomi/koha-suomi-utility/commit/c2028498c6a6b940362d498f5da7e2803304438a) (development)
* [Update workflow to newer node version](https://github.com/KohaSuomi/koha-suomi-utility/commit/2a77b4e11ab31f39d670d7e3ed5ba42449d9e32d) (master)
* [Update workflow to newer node version](https://github.com/KohaSuomi/koha-suomi-utility/commit/8f950137bce3ed9e6674f7dd2989ea259dfc1315) (development)
* [Add swagger bundle and css to be force created](https://github.com/KohaSuomi/koha-suomi-utility/commit/2933441c4aae8916f67dc2f382984d69f1b6184f) (master)
* [Add swagger bundle and css to be force created](https://github.com/KohaSuomi/koha-suomi-utility/commit/c7bcf26c73b3687753c12e04f051471f5cf58f71) (development)
* [Merge branch 'development' of https://github.com/KohaSuomi/koha-suomi-utility into development](https://github.com/KohaSuomi/koha-suomi-utility/commit/070f38d6f5e70410db26e3e4a717200250f2da6a) (development)
* [Allow user to define more env variables](https://github.com/KohaSuomi/koha-suomi-utility/commit/2d6fcb1a572f8fabcc36b7201d374a44b2a6b61e) (master)
* [Allow user to define more env variables](https://github.com/KohaSuomi/koha-suomi-utility/commit/55c71c2aec48d38a0b66cccb2bbe0fb004effcf1) (development)
* [Delete the existing branch](https://github.com/KohaSuomi/koha-suomi-utility/commit/b5a8d8acd1c1eb4496afdff572250b46a2cab68d) (master)
* [Delete the existing branch](https://github.com/KohaSuomi/koha-suomi-utility/commit/c475ba5c525e6a147afb0ae9e37ffc5fb5aa3d73) (development)
* [Change to remote_branch](https://github.com/KohaSuomi/koha-suomi-utility/commit/dbc5758260237104b0060c5494428c4f07828b05) (development)
* [Change to remote_branch](https://github.com/KohaSuomi/koha-suomi-utility/commit/000cc17c6d7ca230168505740fe20d832f030a46) (master)
* [Delete old branch and format message](https://github.com/KohaSuomi/koha-suomi-utility/commit/9f441c0231567ff1b226f715ee711f0dcef596fa) (master)
* [Delete old branch and format message](https://github.com/KohaSuomi/koha-suomi-utility/commit/62e614252fcf909e2439fc0c409e793869d324e5) (development)
* [Build Koha resouces with yarn](https://github.com/KohaSuomi/koha-suomi-utility/commit/80c34134e48412deee29ba58ba3453770e556be0) (development)
* [Build Koha resouces with yarn](https://github.com/KohaSuomi/koha-suomi-utility/commit/0feedcec36d070c436fdeb64d88135ac98e946ff) (master)
* [Add default commiter](https://github.com/KohaSuomi/koha-suomi-utility/commit/791df25fc535ca422b681473cbb3c2dd26c2896f) (master)
* [Add default commiter](https://github.com/KohaSuomi/koha-suomi-utility/commit/065a2b604cd70f422c9406131fbe164ea2f602dc) (development)
* [Merge branch 'master' of https://github.com/KohaSuomi/koha-suomi-utility](https://github.com/KohaSuomi/koha-suomi-utility/commit/04392ee3b93eea8ad784ed9fc3f57705230cc1fb) (master)
* [Add more logging to build and better mapping](https://github.com/KohaSuomi/koha-suomi-utility/commit/45088536316735699d11653bdf1a61d1c80176ac) (master)
* [Add more logging to build and better mapping](https://github.com/KohaSuomi/koha-suomi-utility/commit/bc32f056767c49bf4570cfa82aa8025ea405f213) (development)
* [Merge branch 'development' of https://github.com/KohaSuomi/koha-suomi-utility into development](https://github.com/KohaSuomi/koha-suomi-utility/commit/cf19877eb453e717c6b55121abf1dce962b95871) (development)
* [Create build CI](https://github.com/KohaSuomi/koha-suomi-utility/commit/196e781c9ea457c97601be609fcbf991e4dadcb5) (development)
* [Create build CI](https://github.com/KohaSuomi/koha-suomi-utility/commit/24b91bf267d856e5a2ba95c53b8bdbbd961b42e6) (master)
* Bug 39140: Add natural sorting to settings lists (ks25dev/ks-0274-on-0243-KOHA-1563-prioritize-holds)
* Bug 39140: Add natural sorting to hold pickup shelf selector
* Bug 39140: Filter search results
* Bug 39140: Order shelves with priority and shelf_name
* [Fix formatting and add week 31 updates](https://github.com/KohaSuomi/kohasuomi.github.io/commit/fbd980b037c4902ca0b856a9a9ffb60da3f3fe79) (master)
* [Add week 32 notes and updates](https://github.com/KohaSuomi/kohasuomi.github.io/commit/fcf1ca428a45508875a5f515e3c8809ed418704c) (master)
* [Update paakayttajat2026](https://github.com/KohaSuomi/kohasuomi.github.io/commit/9c4430aa83897bbad5a14671d9896f58d3f2fa80) (master)
* [KPCPU-9: Add exception translations](https://github.com/KohaSuomi/koha-plugin-ceepos-integration/commit/b54e65e91b4c6f2f5416d46a0ddb6e1764ad42b3) (master)
* [KohaSuomi/Koha - Hyllyvarausraportin kaikki suodattimet eivät toimi](https://github.com/KohaSuomi/Koha/issues/2276);
Tiketti suljettu.
* [KohaSuomi/Koha - Hyllyvarausraportin sarakkeiden tekstikentät eivät toimi tabletilla](https://github.com/KohaSuomi/Koha/issues/2292);
Tiketti suljettu.
* [KohaSuomi/koha-plugin-ceepos-integration - Ceepos-maksutoiminto ilmoittaa lähettäneensä maksun kassaan, vaikka oikeaa kassaa (maksutyyppiä) ei ole valittuna](https://github.com/KohaSuomi/koha-plugin-ceepos-integration/issues/10);
Kommentti: Tänään pohdin tätä kuviota, se kassan rajapinta on synkrooninen, joten kun maksu lähetetään, Koha jää odottamaan kassalta maksun käsittelyn valmistumista. Tuo alert ilmestyy ennen kuin yhteys tehdään, jotta käyttäjä ymmärtää katsella sitä kassan puolella. Luulen, että nyt tuossa käy niin, että käyttäjä saa alertin vasta sitten kun on käsitellyt maksun kassassa, eli vasta kun kaikki on jo valmista.
Kommentti: Alertin pitäisi näkyä ennen uudelleenohjausta, se tapahtuu vasta kun painaa nappia.
* [KohaSuomi/koha-plugin-ceepos-integration - Ceepos-liitännäinen: Onko käännettävissä?](https://github.com/KohaSuomi/koha-plugin-ceepos-integration/issues/9);
Vastuutettu: johannaraisa.
Kommentti: Nyt pitäisi näkyä testeillä ja nexteillä nuokin käännettyinä, ctrl+f5.
Kommentti: Puhuin höpöjä, kyllä nuo backendin virheet saa sellaiseen muotoon, että javascriptin päässä voi laittaa käännökset.
* [KohaSuomi/koha-suomi-utility - Automaatio Githubin tikettien sulkemiseen](https://github.com/KohaSuomi/koha-suomi-utility/issues/118);
Tiketti suljettu.
* [KohaSuomi/koha-suomi-utility - Full CI Build + Server Pull Deploy](https://github.com/KohaSuomi/koha-suomi-utility/issues/140);
Tiketti avattu.
Vastuutettu: johannaraisa.

#### Emmi

* [LAPPI, VAARA, LUMME: Varausten voimassaoloaika tippunut 3 vuoteen](https://github.com/KohaSuomi/Koha/issues/2429): Varaukset korjattu myös Lumpeille.
* [OKM-liitännäinen: Sarakkeet piilottuvat väärin](https://github.com/KohaSuomi/koha-plugin-OKM-stats/issues/23): Sarakkeiden piilotus oli taas mennyt rikki, kun tilastointiin lisättiin uusia kenttiä. Piilotusta on nyt parannettu niin, että se perustuu sarakkeiden avain-arvoihin eikä niiden indekseihin. Näin uusi sarakkeita lisätessä ei tarvitse ruveta laskemaan niiden indeksejä ja käydä muuttamassa muiden sarakkeiden piilotukseen käytettyjä indeksejä.
* [OKM-liitännäinen: bde-taulun rivien päivittymisessä ongelmia](https://github.com/KohaSuomi/koha-plugin-OKM-stats/issues/22): Ainakin deleted, deleted_on ja host_record sarakkeiden päivittymisessä on ollut jossain vaiheessa ongelmia ja sarakkeissa on nyt väärää dataa. Poistettujen tietueiden korjaukseen on tehty skripti, joka on vielä ajettava tuotantoihin. Tämän jälkeen tarkastellaan toistuuko ongelma uudestaan ja tutkitaan mahdollista syytä. Sarakkeen host_record päivittymiseen ei luotu uutta skriptiä, vaan se tehdään yksittäisen sarakkeen päivityksenä joka nyt lokittaa virheelliset rivit lokeille. Ennen kuin tämä ajetaan, yritetään parantaa ajoa tiketin [OKM-liitännäinen: Tietuepakettien hakeminen määrän mukaan biblionumberin sijasta](https://github.com/KohaSuomi/koha-plugin-OKM-stats/issues/20) mukaan.
* [OKM-raportointityökaluun mahdollisuus määritellä tietty nidetyyppi tilastoinnista pois](https://github.com/KohaSuomi/koha-plugin-OKM-stats/issues/26): Uuden asetuksen tekeminen aloitettu, pitää vielä varmistaa koskihan tämä kaikkia tilastoja vai vain osaa.
* [Plugari signum_builder_ks.pl:stä varoitus "Unrecognized escape.."](https://github.com/KohaSuomi/Koha/issues/2441): Huomattu tutkiessa nidetyyppien häviämistä. Plugarissa ei ole escapetettu regexiä oikein, jolloin lokeille syntyy runsaasti varoituksia. Muuten plugari toimii kuten pitääkin. Korjaus työn alla.
* [Nidetyypin generointi ei virheen sattuessa vapauta nidetyyppi-kenttää](https://github.com/KohaSuomi/Koha/issues/2444): Nidetyypin generoinnin value builderista on jäänyt puuttumaan nidetyyppi-kentän vapautus virheen sattuessa. Tällä on voinut olla jotain tekemistä puuttuvien nidetyyppien kanssa. Korjaus työn alla. 
* [Useamman lehden vastaanotossa mahdollista aiheuttaa virhe 500](https://github.com/KohaSuomi/Koha/issues/2443): Jos asetus makePreviousSerialAvailable on käytössä ja kausijulkaisuiden vastaanotossa unohtaa täyttää jonkin pakollisen kentän, voi nidetyyppi kadota kokonaan. Näin tapahtuu kuitenkin vain, jos lisättäviä niteitä on 3. Korjaus työn alla.
* [Viivakoodin generointi ei osaa aina käsitellä useamman niteen lisäystä oikein](https://github.com/KohaSuomi/Koha/issues/2440): Huomattu tutkiessa nidetyyppien häviämistä. Jos viivakoodissa on käytetty prefixissä merkkijonoja, Koha ei osaa käsitellä viivakoodeja useamman kausijulkaisun lisäyksessä, vaan yhden niteen viivakoodiin lisätään kaksi viivakoodia. Tiketöity.
* [Tietokantaan roikkumaan jäävät kuljetukset](https://github.com/KohaSuomi/Koha/issues/2442): OUTIssa huomattu kummallisuuksia niteiden kuljetusten kirjaamisessa perutuiksi/valmiiksi. Selvitelty asiaa hieman pääkäyttäjän kanssa, kehotettu tekemään tiketti.

## Viikko 31

Aika: Ma 27.7.2026 klo 9<br/>
Läsnä: Emmi, Johanna, Kodo, Pasi, Olli

### Vastuuttomat tiketit
* [kaikki tiketit](https://github.com/issues?q=is%3Aopen+is%3Aissue+owner%3AKohaSuomi+archived%3Afalse+sort%3Aupdated-desc+no%3Aassignee+-repo%3AKohaSuomi%2FBugiton+-repo%3AKohaSuomi%2FFinna-kehitysehdotukset)

### Muuta
* Viikon 31 päivitys 

### Viikolla 30 tehtyä

#### Emmi

* [Vaara: SIP2-tunnukset Viinijärven automaateille](https://github.com/KohaSuomi/Koha/issues/2434): Tunnukset lisätty automaattiasetuksiin.
* [OUTI: Koskelan kirjaston automaattien SIP-tunnusten poisto](https://github.com/KohaSuomi/Koha/issues/2433): Tunnukset poistettu automaattiasetuksista.
* [LAPPI, VAARA, LUMME: Varausten voimassaoloaika tippunut 3 vuoteen](https://github.com/KohaSuomi/Koha/issues/2429): Lapissa huomattiin, että DefaultHoldExpirationdate-asetuksen arvo on tippunut 5 vuodesta 3 vuoteen ja varauksille on muodostunut väärä vanhenemispäivämäärä. Lapille tehtiin ajo näiden korjaamiseksi ja samalla tarkistettiin muutkin kimpat sekä test- ja next-ympäristöt. Arvo on ilmeisesti kopioitunut tuotantoon ja testeille nexteiltä. Kehotettu Lappia muuttamaan asetukset sekä otettu yhteyttä Vaaran ja Lumpeen pääkäyttäjiin ja kehotettu heitäkin muuttamaan asetukset. Vaaraan tehty korjausajo, Lumpeesta odotellaan vielä vastausta.
* [Laskutustyökalu: Käännökset tarvitaan](https://github.com/KohaSuomi/koha-plugin-overdue-tool/issues/37): Käännökset tehty ja viety testeille ja nexteille odottamaan tarkistuksia.
* [Maksun maksu tai poisto onnistuu useampaan kertaan usealla välilehdellä](https://github.com/KohaSuomi/Koha/issues/2427): Lastussa oli saatu poistettua maksu kahteen kertaan, jolloin asiakkaalle muodostui kaksi hyvitystä. Ilmeisesti Maksa maksuja-sivu on ollut auki kahdella välilehdellä. Testattu kaikki 3 tapaa tehdä poisto/maksu ja 2 niistä johti vastaavaan tilanteeseen, jos Maksa maksuja-sivu on auki kahdella välilehdellä.
* [Kalenterissa kiinniolojen muokkaus aikavälillä mahdolliseksi](https://github.com/KohaSuomi/Koha/issues/340): Korjattu toiminnallisuudesta kaksi virhettä. Toinen aiheutti sen, ettei sunnuntaista kiinniolopäivää voinut muokata aikavälillä, toinen taas sen että kiinniolopäivien muokkaukset ja poistot tehtiin liian moneen paikkaan. Tutkitaan vielä voiko toiminnallisuutta parantaa, jos samalla päivällä sattuu olemaan kaksi eri tyyppistä kiinniolopäivää.
* [Kalenteri: kaikkiin kirjastoihin lisättyä sulkujaksoa ei voi muokata tai osittain poistaa kaikilta kirjastoilta ongelmitta](https://github.com/KohaSuomi/Koha/issues/2399): Tutkittu tiketissä mainitut skenaariot ja todettu, että kohta kaksi korjautuu jo toisen tiketin korjauksella ja kohta kolme ei ole korjattavissa. Kohtaa yksi en saanut toistumaan.
* [Kalenterin korjaukset ](https://github.com/KohaSuomi/Koha/issues/2411): Testattu tiketissä mainitut yhteisötiketit ja todettu, että molemmat ongelmat näyttäisivät poistuneen jossain vaiheessa.
* Pääkäyttäjäpalaveri
* Yhteisöpalaveri

## Viikko 30

Aika: Ma 20.7.2026 klo 9<br/>
Läsnä: Kodo, Olli, Emmi

### Vastuuttomat tiketit
* [kaikki tiketit](https://github.com/issues?q=is%3Aopen+is%3Aissue+owner%3AKohaSuomi+archived%3Afalse+sort%3Aupdated-desc+no%3Aassignee+-repo%3AKohaSuomi%2FBugiton+-repo%3AKohaSuomi%2FFinna-kehitysehdotukset)

### Muuta
* Viikon 30 päivitys
  * ei päivitystä tällä viikolla 

### Viikolla 29 tehtyä

#### Emmi

* [Vaski: IntranetUserJS päivitys. Palautuksen pikanäppäimet](https://github.com/KohaSuomi/Koha/issues/2424): Autettu Vaskin pääkäyttäjää asetuksen päivittämisessä.
* [Vahvalla tunnistautumisella asiakkaaksi rekisteröityminen](https://github.com/KohaSuomi/Koha/issues/2418): Rajapinta tehty ja testattu periaatteessa toimivaksi. Vaatii vielä ratkaisuja taattavien lisäämiseen, uuden asiakastyypin määrittelyyn sekä kimpan määrittelyyn.
* [Epäonnistuneet niteiden eräpoistot](https://github.com/KohaSuomi/Koha/issues/2403): Vaarassa ajettiin uudelleen 12.6.-29.6. epäonnistuneita taustatöitä. Liittyy tikettiin [Tietueiden poistossa ongelmia useissa kimpoissa](https://github.com/KohaSuomi/Koha/issues/2395).
* [OUTI: Itsepalvelutoiminnon Valmis-painikkeessa toimimattomuutta](https://github.com/KohaSuomi/Koha/issues/2405): Ongelmaa yritettiin korjata siivoamalla selaimen evästeet lainaustapahtuman päättymisen jälkeen, mutta tällä ei ollut vaikutusta. Vika näyttäisi nyt paikallistuneen käyttäjävarmenteen puuttumiseen.
* [Vaara: Lehtien vastaanotossa error 500](https://github.com/KohaSuomi/Koha/issues/2426): Vaarassa käytetään muista kimpoista poiketen liitännäistä koodatun paikkamääreen määrittelyyn. Liitännäinen on kuitenkin tällä hetkellä rikki ja sen käyttö aiheutti sen, että kenttä menee lukkoon jolloin sen arvoa ei lähetetä lomakkeelta eteenpäin. Tästä johtuen lomakkeen arvot "hyppäävät" niiden käsittelyssä yhden kentän ylöspäin ja niteen nidetyyppi-kenttä jää tyhjäksi. Virheellisiä nidetyyppejä ei anneta tallentaa Kohaan, sillä ne aiheuttavat mm. ongelmia tietueen niteiden avaamisessa. Liitännäinen on nyt korjattu ja korjaus viety testattavaksi. 
  * Yllä oleva liittyy myös tikettiin [Uuden niteen tallennus antaa Internal server error](https://github.com/KohaSuomi/Koha/issues/1667): Aiemmin on epäilty, että nidetyypin katoaminen voisi liittyä kenttien lukittumiseen, mihin saatiin nyt ainakin kausijulkaisuiden osalta varmuus. Niteiden lisäyksessä samaa tilannetta ei pääse syntymään ellei nidetyyppi-kenttä itsessään mene lukkoon.
* [Ceepos-maksutoiminto ilmoittaa lähettäneensä maksun kassaan, vaikka oikeaa kassaa (maksutyyppiä) ei ole valittuna](https://github.com/KohaSuomi/koha-plugin-ceepos-integration/issues/10): Jos maksuja maksaa Ceepos-maksuna, Maksutyyppi-alasvetovalikosta tulee valita oikea kassa. Valinnan voi kuitenkin jättää tekemättä ja yrittää tehdä maksua, jolloin ilmoitetaan että maksu on lähetetty. Kun tämän ilmoituksen kuittaa, näkyykin heti sen jälkeen ilmoitus "Office is missing!" eikä maksua ole oikeasti lähetetty. Koodia on korjattu niin, että edellinen ilmoitus näytetään heti kun kassaa ei löydetä.
* OUTIssa ilmeni hitautta Kohassa ja automaattien tippumisia 16.7. Lokien perusteella hidastelun ja tippumisien aikaan starman ei ole saanut yhteyttä workereihin, mutta ongelma on oiennut itsestään jossain vaiheessa. Loppuviikosta vastaavaa ei enää tapahtunut
* Laadin viikon 29 päivitystiedotteen
* Pääkäyttäjäpalaveri 14.7.

## Viikko 29

Aika: Ma 13.7.2026 klo 9<br/>
Läsnä: Pasi, Olli, Emmi, Lari

### Vastuuttomat tiketit
* [kaikki tiketit](https://github.com/issues?q=is%3Aopen+is%3Aissue+owner%3AKohaSuomi+archived%3Afalse+sort%3Aupdated-desc+no%3Aassignee+-repo%3AKohaSuomi%2FBugiton+-repo%3AKohaSuomi%2FFinna-kehitysehdotukset)

### Muuta
* Viikon 29 päivitys

### Viikolla 28 tehtyä

#### Anneli

##### Yleiset viikkotyöt ja dokumentointi
- Viikkotyömuistio viikon 27 osalta sekä pääkäyttäjien muistiopohja viikolle 28.  
- [Päivitystiedote viikolle 28](https://github.com/KohaSuomi/Koha/discussions/2412)  
- [Tiedote huijausviesteistä](https://github.com/KohaSuomi/Koha/discussions/2413)  
- 740-kentän (Liittyvä paikka) mukautuksen dokumentointi ja esityslistalle vienti: [Tietuenäytöt/](https://koha-suomi.fi/dokumentaatio/tietuenaytot/)  
- Työkoneen Ladatut tiedostot -kansion siivous (satojen tiedostojen läpikäynti).  
- Kirjaus vahvalla tunnistautumisella asiakkaaksi -tikettiin: [Koha #2418](https://github.com/KohaSuomi/Koha/issues/2418#issuecomment-4933799628)  
- Selitys redusoidun varausjonon käyttäytymisestä tikettiin: [Koha #2259](https://github.com/KohaSuomi/Koha/issues/2259#issuecomment-4934120981)  

##### Bugitestaukset ja tiketit
- Holdings-taulukon tilan tallennus:  
  - Toiminto ei toiminut, kuten piti eli ei säilyttänyt käyttäjän valitsemia valintoja.
  Linkki: [bug 42910](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=42910)  

- Sotuteekki-liitännäisen virheilmoitus (catcode is not defined):  
  - Tiketti luotu ja korjaus testattu toimivaksi.  
  Linkki: [Koha #2417](https://github.com/KohaSuomi/Koha/issues/2417)  

- Patron-nimen toisto HidePatronName-tilassa (Bug 42661):  
  - Testaus ja signoff.  
  Linkki: [https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=42661](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=42661)  
  Liittyvä Koha-Suomi-tiketti: [Koha-translations #86](https://github.com/KohaSuomi/Koha-translations/issues/86)  

- Lainaukseen ilmoitus, kun lainattu nide täyttää toisella niteellä noudettavana olevan tai kuljetettavan varauksen (Bug 41282):  
  - Sininen alertbox ilmestyi turhaan; ehdotettu lisäparannuksia.  
  Linkki: [bug 41282](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=41282)  

- Modification history & restore (Bug 42610):  
  - Kolme ongelmaa: taulukon ylivuoto, focus jää taustaan, muutosten tarkastelu ja palautus estyy.  
  Linkki: [bug 42610](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=42610)  

- Custom patron messages & ILL-informaatio (Bug 40426):  
  - Keskustelua ideasta ja sen soveltamisesta Hellen ja OUTIn kanssa.  

##### Käännökset ja lokalisointi
- Käännösten poiminta Raportteri-liitännäiseen: [koha-plugin-report-services #16](https://github.com/KohaSuomi/koha-plugin-report-services/issues/16)  
- Pääkäyttäjäpalaverissa sovitut käännösmuutokset: [Koha-translations #89](https://github.com/KohaSuomi/Koha-translations/issues/89)  
- Ceepos-käännösten tarkistus: [koha-plugin-ceepos-integration #9](https://github.com/KohaSuomi/koha-plugin-ceepos-integration/issues/9)  
- Käännösmuutos Allow multiple holds -ominaisuuteen: [Koha-translations #88](https://github.com/KohaSuomi/Koha-translations/issues/88)

##### Käyttöliittymä, asetukset ja ohjeistus
- Regex-ohjeistus ulkomaisille puhelinnumeroille Lapille.  
- Asiakastietojen tallennusvirheen selvitys (puuttuva kelvollinen numero → regex-vaihto).  
- CSS-rimpsun etsiminen Peruuta varaus -napin piilottamiseen Lapille.  
- Hakulinkin lisäämisohje Tietuenäyttöjen mukautuksissa (Mattermost).  
- Tikettien seurannan termin päivitys: “Testanneet kimpat” → “Toimivaksi testanneet kimpat”.

##### Hankinta, integraatiot ja muut selvitykset
- Hankintaportaalista siirtymättömät tilaukset:  
  - Pari tilausta siirtyi viiveellä Lapissa, mutta lopulta saavuttuaan sisälsivät ne virheellisen fundnumber.  
- Kansalliskirjastolle toimitettu TäTin kuvailupohjia Vankilakirjastoja varten ja selvittelyä, onko meillä ollut joskus puhetta YKL-integraation tekemisestä kuvailuun:  
  - Integraatio ollut suunnitteilla, mutta luovuttu hakutarkkuuden vaatimusten vuoksi.  

#### Emmi

* [Vahvalla tunnistautumisella asiakkaaksi rekisteröityminen](https://github.com/KohaSuomi/Koha/issues/2418): Testiaineisto vastaanotettu ja työ aloitettu.
* [Kalenterissa kiinniolojen muokkaus aikavälillä mahdolliseksi](https://github.com/KohaSuomi/Koha/issues/340): Kalenteri-työkalussa ei tällä hetkellä ole mahdollista muokata kiinniolopäivä tietyllä aikavälillä. Tähän on tehty yhteisöön korjausehdotus, joka tuotiin myös meille testattavaksi. Tällä hetkellä vaikuttaa kuitenkin sille, ettei korjaus toimi täysin toivotulla tavalla.
* [Kalenteri: Muokkaa kiinniolopäivää-toiminto](https://github.com/KohaSuomi/Koha/issues/564): Kiinniolopäivän muokkauksessa on mahdollista valita menneitä päiviä Päivään-kenttään. Koodista puuttuu kyseisen kentän kohdalta kokonaan tarkistus Päivästä-kentän arvon tarkistamiseen, millä estettäsiin menneiden päiviä valitseminen toiseen kenttään. Tähän tehty korjausehdotus yhteisöön ja tuotu se meille testattavaksi.
* [Raportteri: Tarvittavien ominaisuuksien vienti masterista ks25 kehityshaaraan](https://github.com/KohaSuomi/koha-plugin-report-services/issues/19): Raportteri-liitännäisen päivityksessä ilmeni epäselvyyttä siinä mitä muutoksia kehityshaarasta on tuotava tuotantohaaraan. Tämän vuoksi tuotannoissa oli hetken käytössä kehityshaara. Muutokset tuotiin tuotantohaaraan ja tuontaihin vahdettiin käyttöön oikea haara. Tuonnissa jäi kuitenkin tuomatta yksi oleellinen muutos, mikä rikkoi esim. RFID-haravoiden käytön. Ongelma korjattiin ja nyt Raportteri-liitännäisen tulisi toimia kuten pitääkin tuotannoissa.
* [Epäonnistuneet niteiden eräpoistot](https://github.com/KohaSuomi/Koha/issues/2403): Lapissa ja Kyytissä ajettiin uudelleen 12.6.-29.6. epäonnistuneita taustatöitä. Liittyy tikettiin [Tietueiden poistossa ongelmia useissa kimpoissa](https://github.com/KohaSuomi/Koha/issues/2395). 
* [Versionvaihdossa automaattisesti tulleen list_borrowers-oikeuden poistaminen tietyiltä käyttäjiltä](https://github.com/KohaSuomi/Koha/issues/2192): Käyttäjäoikeus siivottiin pois Lapin ja Kyytin automaateilta.
* [Lappi: Tietueita puuttuu indeksistä](https://github.com/KohaSuomi/Koha/issues/2423): Lapissa indeksistä puuttui 20 tietuetta. Tarkemman tutkimisen jälkeen selvisi, että kaikki tietueet olivat emottomia osakohteita. Näiden poistoajo on kirjattu onnistuneeksi ja tietueet olivat poistuneet indeksistä, mutta jostain syystä ne eivät poistuneet tietokannasta. Lokeilta ei löytynyt virheilmoitusta asiaan liittyen, joten tämä ei luultavasti liity aiemmin ilmenneeseen ongelmaan tietueiden poisto-ongelmaan.
* Yhteisöpalaveri 8.7.2026

## Viikko 28

Aika: Ma 6.7.2026 klo 9<br/>
Läsnä: Emmi, Pasi, Olli, Lari, Anneli

### Vastuuttomat tiketit
* [kaikki tiketit](https://github.com/issues?q=is%3Aopen+is%3Aissue+owner%3AKohaSuomi+archived%3Afalse+sort%3Aupdated-desc+no%3Aassignee+-repo%3AKohaSuomi%2FBugiton+-repo%3AKohaSuomi%2FFinna-kehitysehdotukset)

### Muuta
* Viikon 28 päivitys

### Viikolla 27 tehty

#### Anneli

##### **Wiki‑työ, dokumentointi ja käännökset**
- Uutta versiossa 26 ‑wikiin version 25.11 muutokset.  
- Pääkäyttäjien muistilista 26‑wikiin.  
- Järjestelmäasetusten dokumentointi 26‑wikiin.  
- Uutta‑wikiin suomennoksia ja kuvakaappauksia.  
- Käännöstiedostojen tarkistus ja uudesta Allow multiple holds -fraasista tiketti: [https://github.com/KohaSuomi/Koha-translations/issues/88](https://github.com/KohaSuomi/Koha-translations/issues/88)  
- Käännösongelman Laskun poiston vahvistusviesti englanniksi -tiketin testaus ja kommentointi. Ongelma johtunee samasta "lennossa kääntämisen" ongelmasta, mitä on muuallakin ollut jo pari vuotta: [https://github.com/KohaSuomi/Koha-translations/issues/68](https://github.com/KohaSuomi/Koha-translations/issues/68)  

##### **Tikettien käsittely ja bugiselvitykset**
- Selvitin tikettiin Sotusiilon syntymäajan muodostamiseen kaikki käytössä olevat välimerkit, mitä halutaan ja mistä syntymäaika poimitaan: [https://github.com/KohaSuomi/Koha/issues/2115](https://github.com/KohaSuomi/Koha/issues/2115)  
- Viikon 27 päivitystiedote: [https://github.com/KohaSuomi/Koha/discussions/2400](https://github.com/KohaSuomi/Koha/discussions/2400)  
- Varausten noutomuistutuksen ristiriitainen näkymä Finnassa: Kohassa oli viestitäppä ja päivää ennen -valintana 0. Finnassa se näytti siltä että toiminto on päällä ja viesti lähtee päivää ennen, koska 0-vaihtoehto oli piilotettu.  
- Testasin yhteisössä bugia 42483, joka liittyi järjestelmäasetuksen HoldsQueuePrioritizeBranch kuvaukseen, joka väitti että asiakkaan kotikirjastoa verrataan niteen koti/sijaintikirjastoon, kun oikeasti verrataan varauksen noutokirjastoa. Sain todennettua, että niin tosiaan tehdään, mutta huomasin samalla toiminnossa omituisuutta. Vaikka valittuna oli sijaintikirjasto, tuntui toiminto vertaavan aina ensisijaisesti kotikirjastoon ja vasta sitten, kun kotikirjastossa ei ole nidettä paikalla, verrattiin sitten vasta sijaintikirjastoon: [https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=42483](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=42483)  
- Vinkkaus uudesta bugitiketistä: [When a waiting hold is filled by another item it should have a status that can be seen in the interface](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=42945)  
- Varausjonon prioriteettivirheen selvitys Vaarassa. Kaksi varausta oli noussut varausta tehtäessä jonon kärkeen ilman syytä. Lokeilta näkyi, että varaukset olivat saaneet prioriteetiksi 1, mutta en keksinyt mistä se voisi johtua. Käyttäjä tai Vaaran pääkäyttäjät eivät saaneet toistettua ongelmaa. [Varaukset ilmestyivät varausjonon kärkeen ilman nostoa](https://github.com/KohaSuomi/Koha/issues/2410)
- Kyytissä käyttäjä oli saanut Muutosloki‑sivulle mennessä virhe 500 ‑ilmoituksen. Todennäköisesti ilmoitus johtui siitä, että joku muu poisti tietueen samaan aikaan.

##### **Tietokannat, taustatyöt ja tekninen selvitys**
- Poisto‑ongelmien mahdollinen syy: biblio_control_fields‑aputaulun ajastus → ajastus pois päältä. Selvittelyssä auttoi Lastusta saatu virheilmoitus, jossa tietueiden yhdistely oli epäonnistunut ja käyttäjä oli saanut virheilmoituksen, jossa viitattiin tiettyyn kohtaan Kohan koodissa.
- Indeksipuutteiden läpikäynti kaikista tietokannoista ja raportointi.  
- TäTi: feilanneiden taustatöiden tarkistus ja puuttuvan tietueen ilmoittaminen.  
- Tarkistus: löytyykö outi‑nextiltä runtestcronjobs‑asetus (ei löytynyt).  
- Annoin pääkäyttäjien kanavalla vinkkejä, miten tarkistaa feilanneiden taustatöiden niteet raportilla. Lastussa jalostettiin ohjeistusta eteenpäin paremmaksi raportiksi.  
- Kyytissä oli käyttäjä vahingossa muokannut tietuetta, kun hänen oli tarkoitus tehdä siitä kopio. He halusivat perua muutokset tai palauttaa vanhat tiedot, mutta se ei onnistu millään työkalulla tällä hetkellä. Neuvoin katsomaan muutoslokilta, mitä tiedot olivat ennen tallennusta ja muuttamaan ne sen perusteella takaisin kuvailutietueeseen.  

##### **Käyttäjätuki ja kysymykset**
- Hellestä kysyttiin, mitä vaatimuksia on Kohan puolelta lajittelevalle palautusautomaatille: tuki SIP2-formaatille ja Koha-Suomen SIPoHTTP-rajapinnalle.
- Kansalliskirjastosta kyseltiin, löytyisikö meiltä hyvä kuvailupohjia vankilakirjastoille. Laitoin heille Tätistä Kirja‑pohjan, hankinnan oletuspohjan ja kausijulkaisupohjan sillä varoituksella, että ne voivat sisältää linkityksiä meidän omiin auktorisoituihin arvoihin (RDA-termistöä) ja linkitykset kannattaa purkaa.  
- Lumpeissa käyttäjä ei päässyt laskutustyökaluun vaan sai virhe 403 ‑ilmoituksen. Ongelma johtui siitä, että käyttäjä ei sallittujen listalla työkalun asetuksissa.  

##### **Yhteisö, viestintä ja ylläpito**
- Yhtiökokousmateriaalien lisääminen nettisivuille.  
- Tiedote: ensi viikolla ei ole huoltokatkoa.  
- Pääkäyttäjäpalaveri.  
- Linkkaus: yhteisön uutiskirje Matrixiin.  
- Koha‑US‑videon [Reviewing Item Renewal Workflows](https://www.youtube.com/watch?v=qZa8OsMDYxw) katsominen ja kommentointi, että lainojen uusiminen onnistuu myös lainaamalla nide asiakkaalle uudelleen, jolloin Koha kysyy, uusitaanko laina.  

#### Emmi

* [Lappi: IntranetUserJSn päivitys tuotantoon 3.7.](https://github.com/KohaSuomi/Koha/issues/2409): IntranetUserJS päivitetty.
* [Vaski: IntranetUserJS päivitys pikänäppäinten mappaukseen](https://github.com/KohaSuomi/Koha/issues/2401): IntranetUserJS päivitetty.
* [Helle: uuden automaatin tunnustiedot SIP-palvelimelle](https://github.com/KohaSuomi/Koha/issues/2406): Uudet tunnukset lisätty palvelimelle.
* [Tietueiden poistossa ongelmia useissa kimpoissa](https://github.com/KohaSuomi/Koha/issues/2395): Ongelman syyksi paljastui biblio_control_fields-aputaulun päivitys, jota ajettiin cronista 5 minuutin välein. Päivitys sekä tietueiden poisto käsittelevät molemmat biblio_metadata-taulua ja kun tämä tapahtuu yhtäaikaa, seuraa siitä tauluun deadlock. Tämän vuoksi aputaulun päivitys on otettu pois käytöstä tuotannoista ja sitä käyttävät raportit eivät tällä hetkellä toimi. Liittyvät tiketit:
  * [Indekseissä aukkoja joissakin kimpoissa](https://github.com/KohaSuomi/Koha/issues/2393): Indeksejä korjailtu pitkin viikkoa.
  * [Epäonnistuneita taustatöitä 12.6. alkaen](https://github.com/KohaSuomi/Koha/issues/2392): Myös taustatyöt epäonnistuivat deadlockin takia.
  * [Epäonnistuneet niteiden eräpoistot](https://github.com/KohaSuomi/Koha/issues/2403): 12.6. alkaen epäonnistuineita taustatöitä on käyty laittamassa uudestaan käsittelyyn muutamassa kimpassa. Tämän yhteydessä nousi esille tarve siivota taustatöistä pois myös epäonnistuneet työt, mihin meillä ei vielä ole automaatiikkaa. Pyydetty pääkäyttäjää tekemään asiasta oma tikettinsä.
* [Nextien nosto ja päivitys](https://github.com/KohaSuomi/Koha/issues/2402): Yhteistietokantatyön myötä ominaisuuksien testaaminen testeillä on koettu hankalaksi. Tämän vuoksi palvelimelle on nostettu next-ympäristöt testaamista varten. Ympäristöt on päivitetty ja pyritty samaan toimimaan kuten testit. Testit pidetään vielä ylhäällä. 
* [Versionvaihdossa automaattisesti tulleen list_borrowers-oikeuden poistaminen tietyiltä käyttäjiltä](https://github.com/KohaSuomi/Koha/issues/2192): Oikeuksia poistettu poistoa toivoneista kimpoista, osa on siivonnut oikeudet käsin. Tikettiin odotellaan vielä hetki vastauksia niiltä kimpoilta, joille ajoa ei ole vielä tehty. Jos vastauksia ei tule, suljetaan tiketti.
* [Kalenterissa kiinniolojen muokkaus aikavälillä mahdolliseksi](https://github.com/KohaSuomi/Koha/issues/340): Parannusehdotus viety yhteisöön ja tuotu meille testattavaksi.
* [Varaus vanhenee ajossa patron_expiration_daten mukaan, vaikka expiration_datea päivitetään](https://github.com/KohaSuomi/Koha/issues/2280): Parannusehdotus viety yhteisöön. Tätä ei voida tuoda meille vielä, sillä muutoksen koodi ei ole yhteensopiva meillä vielä kehitteillä olevan hyllyvaraus ominaisuuden kanssa. Kunhan hyllyvarauksien aktiivinen kehitystyö saadaan päätökseen, yritetään tuoda tämä korjaus myös meille. Muuten odotetaan seuraavaa versionvaihtoa.
* Pääkäyttäjäpalaveri 30.6.2026

## Viikko 27
Aika: Ma 29.6.2026 klo 9<br/>
Läsnä: Lari, Anneli, Pasi, Olli, Emmi ja Ari

### Vastuuttomat tiketit
* [kaikki tiketit](https://github.com/issues?q=is%3Aopen+is%3Aissue+owner%3AKohaSuomi+archived%3Afalse+sort%3Aupdated-desc+no%3Aassignee+-repo%3AKohaSuomi%2FBugiton+-repo%3AKohaSuomi%2FFinna-kehitysehdotukset)

### Muuta
* Viikon 27 päivitys
* Päivystysvuorot viikosta 28 alkaen

### Viikolla 26 tehty

#### Lari

  Tiketit

  * [OUTI: Varauksen noutomuistutus käyttöön 22.6.2026](https://github.com/KohaSuomi/Koha/issues/2387) https://github.com/KohaSuomi/Koha/issues/2387
    [22.6.] Lisätty "päivää ennen"-täppä tuotantoon:  UPDATE message_attributes SET takes_days = 1 WHERE message_name = 'Hold_Reminder' 

    [22.6.] Lisätty noutomuistutusten muodostus:    13 09 * * *        $TRIGGER cronjobs/holds/hold_reminder_new.pl -v -c  Käytössä ei ole päivää ennen-oletusvipua joten asiakkaalle lähtee noutomuistutus vain, jos hänelle on tallennettu myös päivää ennen -arvo tietokantaan.

  * [Kirjautumisten lokittuminen](https://github.com/KohaSuomi/Koha/issues/1926) https://github.com/KohaSuomi/Koha/issues/1926
    [22.6.] Tämä odottelee vielä muutoksen 99-sanomien käsittely SIP-palvelimen ohi https://github.com/KohaSuomi/koha-plugin-SIPoHTTP/issues/1 testausta Bibliothecan kanssa. Kunhan on testattu, että on OK ja muutos saatu tuotantoon, voidaan pitää jossain tuotantokannassa testijakso AuthSuccess-lokituksen kanssa. Jos lokit eivät tarkasteluvälillä kasva aivan tolkuttomasti, voidaan toiminto ottaa sitten kimpoissa käyttöön.

  * [SIP2:n CR-kenttä](https://github.com/KohaSuomi/Koha/issues/2391) https://github.com/KohaSuomi/Koha/issues/2391
    [22.6.] Mitä sip-lokeilta löytyi, niin 09/10-sanomissa (palautus) kenttä välittyy ja arvot ovat kokoelmakoodeja. En löytänyt Kohan ohjeesta kyseisen kentän muokkausohjetta, mutta konfiguraatiotiedostoon määritys asetetaan tunnuskohtaisesti näin: https://github.com/Koha-Community/Koha/blob/51bdab13ee648fafc2412859debea4c44f68d760/etc/SIPconfig.xml#L70

    [26.6.] Jos nyt siis haluaisi automaatin sanomaan kulkemaan hyllypaikan, pitäsi sipconfig.xml:ään määrittää jokaiselle tunnukselle cr_item_field="shelving_location".  Seuraavassa versionvaihdossa tämän voi valita virkailijaliittymästä käsin, mutta jos tälle muutokselle on tarvetta jo nyt, voidaan SIP-palvelinkonfiguraatiot muuttaa nytkin. Versionvaihdossa arvo tulisi sitten kopioitumaan tietokantaan valmiiksi.  

    [26.6.] CR-kentän datan muutamiselle ei näytä olevan tarvetta (lajittelut hoidettu sip2sortbinmapping-asetuksella), korkeintaan yksittäisille tunnuksille voisi harkita muutosta erikoistapauksissa. Tämä nyt vain tiedoksi, että on mahdollista.

  * [Hyllyvarauslistalla näkyy väärä noutokirjasto kun ensimmäisenä oleva nidevaraus ei ole poimittavissa](https://github.com/KohaSuomi/Koha/issues/2259) https://github.com/KohaSuomi/Koha/issues/2259
    [25.6.] Tämä bugi on korjattu uudessa hylyvarauslistan generointiskriptissä, joka perustuu yhteisön tapaan kerätä hyllyvaraukset. Tämä pitäisi testata nyt uudelleen testeillä.

  * [Vaski: Hyllyvarausraportissa viivettä](https://github.com/KohaSuomi/Koha/issues/2383) https://github.com/KohaSuomi/Koha/issues/2383
    [25.6.] Testeille on viety uusi versio hyllyvarauslistan datan generointiskriptistä ja se noudattaa yhteisön logiikkaa tietojen keruussa. Alustavien ajokokeilujen mukaan skripti ajautuu n. 4 kertaa nopeammin, kuin vanha skripti. Vaara-testillä kerätty data on muuten yhteneväinen uuden ja vanhan skriptin kanssa, paitsi verrattuna vanhaan skriptiin löytyi pari uutta listalle päätynyttä varausta, jotka eivät jääneet vanhaan skriptiin kiinni, mutta kuuluisivat näkyville hyllyvarauslistalle.  Vanhalta listalta puuttui Alec: https://vaara-test.koha-suomi.fi/cgi-bin/koha/catalogue/detail.pl?biblionumber=4811 ja Lumienkeleitä Rantakylässä: https://vaara-test.koha-suomi.fi/cgi-bin/koha/catalogue/detail.pl?biblionumber=653.  Syytä, miksi ne puuttuivat vanhan skriptin keräämästä datasta, ei ole vielä saatu selville.  Uusi versio update-holds-to-pull-new.pl on lisätty ajastettuihin ajoihin testeillä (vanha korvattu tällä, samat ajastukset kuin ennenkin). Tätä voisi nyt testata testeillä ja katsoa, ettei listalta puutu mitään, mikä sinne kuuluisi ja että data on muutenkin oikein muodostunut ja paikkaansapitävää. Yhteisötoteutuksesta poiketen tietuetta kohden lasketut varaukset lasketaan yksittäisistä varauksista kuten ennenkin meidän versiossa (yhteisössä yhden asiakkaan useammat varaukset samaan tietueeseen laskettin yhdeksi varaukseksi, eli uniikkien varaavien asiakkaiden lukumäärä ilmoitettiin). Myös järjestelmäasetus item-level_itypes on ohitettu ja materiaalitiedot haetaan biblioitems.itemtype:sta.  Skriptissä on mukana korjaus tiketin https://github.com/KohaSuomi/Koha/issues/2259 ongelmaan.  

  * [Myös asiakkaan yksityisoikeudelliset maksut estävät varaamisen verkkokirjastossa](https://github.com/KohaSuomi/Koha/issues/2365) https://github.com/KohaSuomi/Koha/issues/2365
    [26.6.] Testeille on muutettu metodia, joka tarkastaa maksujen määrän varausta tehdessä. Nyt ei yksityisoikeudelliset maksut pitäisi aiheuttaa debt_limit-herjaa. Testatkaa kimppojenne Finna-Pre-osoitteessa. Huom. Vaaran testi-Finna toimii väärin ja on näköjään kytköksissä tuotanto-Kohaan. Siitä voisi pistää palautetta Finna-toimistoon.  Korjaus branchissa ksdev/ks-0320-KOHA-2365-non-issue-charges-for-opac-api-reserves.

  * ["email"-oletusyhteydenottotapa-ajo kimppoihin, joilla asiakkaan vanhentumisilmoitusviestit pakotettuna](https://github.com/KohaSuomi/Koha/issues/2342) https://github.com/KohaSuomi/Koha/issues/2342
    [26.6.] Ajettu myös Lumpeisiin.

  Kommitit

  * KohaSuomi/Koha-25x
    * `040bd16` [25.6.] Revert "KOHA-2259 Select first pickable hold for pull list pickup branch, check items"
    * `fb96212` [25.6.] KOHA-2259 revamped holds to pull with community logic + 2259 bugfix
    * `118410d` [25.6.] new script show total reserves count instead of distinct borrowercount, chmod
    * `0ad8380` [26.6.] KOHA-2365 pass only non_issues_charges with debt_check for API/OPAC

#### Anneli

##### Käännöstyö
- Tein käännöksiä Weblatessa useana päivänä ja vein uusimmat Koha‑Suomi‑käännökset koha‑translations‑repoon.
- Keräsin liitännäisten käännöksiä suoraan koodista ja tarkistin suomen- ja englanninkieliset tekstit.
- Kommentoin käännöstiketteihin, että suomi ja englanti on tarkistettu ja ruotsi tulossa myöhemmin.
- Tarkistin ruotsinkieliset termit tikettiin [#2386](https://github.com/KohaSuomi/Koha/issues/2386).
- Ihmettelin Finna-käännöksiä outilaisten kanssa.


##### Bugit, tiketit ja testaus
- Tein tiketin SIP2:n CR‑kentästä: [#2391](https://github.com/KohaSuomi/Koha/issues/2391).
- Kommentoin bugia, jossa pohdittiin hankintaehdotuksen käyttöä wishlist‑toiminnon sijaan:
[bugi 42887](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=42887)
- Testasin lehtivarausten aiheuttamaa noutohyllyjen kuormitusta: [#2331](https://github.com/KohaSuomi/Koha/issues/2331).
- Tein tiketin noutohyllyjen ylläpidossa olevien valikoiden aakkostusongelmasta: [#2394](https://github.com/KohaSuomi/Koha/issues/2394).
- Tutkin kimpoissa esiintyneitä tietueita, jotka olivat sekä biblio‑ että deletedbiblio‑tauluissa: [#2395](https://github.com/KohaSuomi/Koha/issues/2395).
- Testasin tietueiden poistoa samaa tikettiä varten.
- Tarkistin, mitkä teokset nousivat uudelle hyllyvarauslistalle (liittyy tikettiin [#2259](https://github.com/KohaSuomi/Koha/issues/2259)).
- Selvitin ongelmaa, jossa takaajatiedot piiloutuivat CSS‑piilotuksen vuoksi. Ongelman syyksi paljastui se, että kimpassa ei oltu vielä tehty ajoa, jossa kaikille asiakkaille lisätään primary_contact_method-kenttään arvo 'email' (liittyy tikettiin
[https://github.com/KohaSuomi/koha-plugin-intranetjs-set-defaults/issues/3](https://github.com/KohaSuomi/koha-plugin-intranetjs-set-defaults/issues/3)).


##### Noutohyllyt ja varaukset
- Kyselin noutohyllyt‑huoneessa aineistotyyppikohtaisen noutohyllyn logiikasta ja varmistin, että nykyinen toiminta on tarkoituksenmukaista.
- Selvitin lukkiutuneisiin noutohyllyihin liittyviä ongelmia ja ohjasin asian eteenpäin korjattavksi viikon päivystävälle kehittäjälle.

##### Palaverit, tiedotus ja yhteistyö 
- Osallistuin Koha‑Suomen viikkopalaveriin.
- Julkaisin **viikon 26 päivitystiedotteen** ([linkki](https://github.com/KohaSuomi/Koha/discussions/2390))
- Osallistuin pääkäyttäjien viikkopalaveriin.
- Kävin keskusteluja Matrixissa ja Mattermostissa eri ongelmista ja ratkaisuista.

#### Emmi

* [Tietueiden poistossa ongelmia useissa kimpoissa](https://github.com/KohaSuomi/Koha/issues/2395): Joissakin kimpoissa tietueiden poistaminen epäonnistuu, kun poistettavan tietueen metadataa yritetään siirtää deletedbiblio_metadata-tauluun. Syy tähän ei ole vielä selvillä, koska virheilmoituksen tulostaminen epäonnistuu koodivirheeseen. Koska epäonnistuneita poistoja syntyy nyt koko ajan ja ne aiheuttavat kantaan tuplatietueen biblio- ja deletedbiblio-tauluihin, virheilmoituksen korjaukseen on tehty pikainen korjaus jota ei ole vielä ehdotettu yhteisöön. Samaan ongelmaan liittyy myös seuraava tiketti:
  * [Indekseissä aukkoja joissakin kimpoissa](https://github.com/KohaSuomi/Koha/issues/2393): Tietueen epäonnistunut poisto aiheuttaa aukkoja indeksointiin. Näitä on korjailtu kimpoille aina kun niitä havaitaan. 
* Kifin tilastointiaineisto on saatuu lähetettyä onnistuneesti eteenpäin. Ensimmäinen lähetysyritys keskeytyi jostain syystä, toinen meni onnistuneesti perille. Aineiston keräämiseen tehtiin seuraavat muutokset: 
  * [Raportteri: Kellutuksen määrittelyssä ongelmia](https://github.com/KohaSuomi/koha-plugin-report-services/issues/18): Kellutuksen määrittely ei ottanut riittävän tarkasti huomioon kellutussääntöjen vaikutusta niteen kellumiseen. Tämä korjattiin, jolloin ajoon menevä aika kasvoi huomattavasti ja määrittelyä oli vielä optiomoitava.       
  * [Raportteri: Nidepaketit tulisi hakea määrän, ei itemnumberin mukaan](https://github.com/KohaSuomi/koha-plugin-report-services/issues/10): Aiemmin niteet haettiin käsiteltäväksi nidenumeron (itemnumber) mukaan. Tällöin niteitä käsiteltiin niin, että yhteen nide pakettiin otettiin mukaan niteet joiden nidenumero on välillä 0-10000, 10001-20000 jne. ja kussakin paketissa oli vaihteleva määrä niteitä. Tämä johtaa ennen pitkään tilanteeseen, jossa käsittelyaika kasvaa suhteettoman suureksi nidenumeroiden arvojen kasvaessa. Nyt käsittelyä on muutettu siten, että kukin paketti sisältää aina 10000 nidettä ja käsittelyajan pitäisi teoriassa pysyä maltillisena. 
* [Laskutustyökalu: Käännökset tarvitaan](https://github.com/KohaSuomi/koha-plugin-overdue-tool/issues/37): Käännösten tekemistä jatkettu.
* Yhteisöpalaveri 24.6.
* Palaveri vahvantunnistautumisen luomisesta 25.6.
* Siilinjärven uuden kuntasovelluksen aloituspalaveri 25.6.

## Viikko 26
Aika: Ma 22.6.2026 klo 9<br/>
Läsnä: Ari, Anneli, Pasi, Emmi, Lari, Olli

### Vastuuttomat tiketit
* [kaikki tiketit](https://github.com/issues?q=is%3Aopen+is%3Aissue+owner%3AKohaSuomi+archived%3Afalse+sort%3Aupdated-desc+no%3Aassignee+-repo%3AKohaSuomi%2FBugiton+-repo%3AKohaSuomi%2FFinna-kehitysehdotukset)

### Muuta
* Viikon 26 päivitys
* [Tiketin 2259](https://github.com/KohaSuomi/Koha/issues/2259) korjaus jouduttiin ottamaan pois tuotannosta, koska se hidasti hyllyvarausraportin toimintaa huomattavasti.

### Viikolla 25 tehty

#### Johanna
* [Merge branch 'development' of https://github.com/KohaSuomi/koha-suomi-utility into development](https://github.com/KohaSuomi/koha-suomi-utility/commit/9b8d75978bb254c49a40fc1d503e44e7f336fee6) (development)
* [Update admin/hold_pickup_shelves.js](https://github.com/KohaSuomi/koha-suomi-utility/commit/a3a3320ae2f5b00ba45204d11cc66d635965e51a) (development)
* [Bug 39140: Add allow multiple holds feature](https://github.com/KohaSuomi/Koha-25x/commit/1dd72d1f711a4890ee5a3ed2d4f90328abdf389a) (ksdev/ks-0274-on-0243-KOHA-1563-prioritize-holds)
* [Add filename to order_object](https://github.com/KohaSuomi/koha-plugin-editx/commit/705b88fae896be97ccafb98e039c0e581c4f3a58) (ks25-v2)
* Remove revert_found method, it is not implemented yet (ks25/ksdev/ks-0317-KOHA-2320-Bug-41267-prevent-itemtype-from-filling-other-biblio-level-holds, ks25dev/ks-0317-KOHA-2320-Bug-41267-prevent-itemtype-from-filling-other-biblio-level-holds)
* [Add button reload and change color](https://github.com/KohaSuomi/koha-plugin-editx/commit/d47fba6197d7e60cb66320f30d2967eee001e115) (ks25-v2)
* [Remove revert_found method, it is not implemented yet](https://github.com/KohaSuomi/Koha-25x/commit/3ccf626576c0d7b933adc989fe1644348fe60ce7) (ksdev/ks-0317-KOHA-2320-Bug-41267-prevent-itemtype-from-filling-other-biblio-level-holds)
* [Add translations and UI fixes](https://github.com/KohaSuomi/koha-plugin-ceepos-integration/commit/3bfe5ebb87a13e1abc7b5d8f646c03f777d4c3ea) (master)
* [Improve runEditXImport.pl](https://github.com/KohaSuomi/koha-plugin-editx/commit/68b412fc8a3a998401d8657130cbabf1e3e59609) (ks25-v2)
* [Add information about processing file](https://github.com/KohaSuomi/koha-plugin-editx/commit/e255af074290ef3d7359303fbb647f6c467f1d4f) (ks25-v2)
* [Change button location](https://github.com/KohaSuomi/koha-plugin-editx/commit/44bdc90ff12802ca29f98334ded59e93e879b72d) (ks25-v2)
* [Add translations to editxButton.js](https://github.com/KohaSuomi/koha-plugin-editx/commit/604eb109c512fcb3a9ccc8d4859681ed9a5baa12) (ks25-v2)
* [Remove app.js file](https://github.com/KohaSuomi/koha-plugin-editx/commit/6ce6547b6b45de64d2cea368501780f1ce603b6a) (ks25-v2)
* [Remove deprecated EdiMessage methods](https://github.com/KohaSuomi/koha-plugin-editx/commit/6468468ed820c5cdbca1e9bf36e6050974eaea9a) (ks25-v2)
* [Remove unused translations](https://github.com/KohaSuomi/koha-plugin-editx/commit/de5c0c0e4a285bdd6aa5d49e3ddecb926958345b) (ks25-v2)
* [Remove unused code](https://github.com/KohaSuomi/koha-plugin-editx/commit/51b7aa68b0f4b73b40a182bdf16d80bc583e7f1e) (ks25-v2)
* [Add editxButton.js](https://github.com/KohaSuomi/koha-plugin-editx/commit/b0f3654051e9bb2cd234d2bb3cce1fbacf54110b) (ks25-v2)
* [Modify runEditXImport to match REST process](https://github.com/KohaSuomi/koha-plugin-editx/commit/8249af53046cdcd10687bae5cc9b8b42f242cc0a) (ks25-v2)
* [Reset objectName when no vendor candidate matches](https://github.com/KohaSuomi/koha-plugin-editx/commit/3e7b2176221162b46de4fec25e62815bcb04377b) (ks25-v2)
* [Delete unused file](https://github.com/KohaSuomi/koha-plugin-editx/commit/cfcfd2d1cd0cbd05e7213535b6ff2113be704a36) (ks25-v2)
* [Improve error messages for edifact_errors](https://github.com/KohaSuomi/koha-plugin-editx/commit/7cee958b106ffbf1875f62ce0d5f8ed96b921c65) (ks25-v2)
* [KohaSuomi/Koha - Hyllyvarauslistalla näkyy väärä noutokirjasto kun ensimmäisenä oleva nidevaraus ei ole poimittavissa](https://github.com/KohaSuomi/Koha/issues/2259);
Kommentti: Tämä hidasti ajoa liikaa, esim. Vaskissa meni 37 min. Otettu pois tuotannosta ja vaatii uudelleen miettimistä.
* [KohaSuomi/Koha - Ylläpito/Asiakastyypit -taulukkoon käyttöön uusi sarake: Asiakastyypille voi lisätä käyttäjäoikeuksia](https://github.com/KohaSuomi/Koha/issues/2353);
Kommentti: Tämän voi tehdä tähän branchiin, ksdev/ks-0310-bug-34460-add-can_have_permissions_to_categories
Kommentti: Tarvitsee tuon siihen alle kuitenkin.
* [KohaSuomi/Koha - Uusi popup asiakastiedon Virkailija-asiakastyyppimuutoksen tallennukseen](https://github.com/KohaSuomi/Koha/issues/2354);
Kommentti: Tämän voi tehdä tähän branchiin, ksdev/ks-0310-bug-34460-add-can_have_permissions_to_categories
Kommentti: Tarvitsee sen kuitenkin siihen alle.
* [KohaSuomi/Koha - Varausten noutohyllyt: Kotikirjastoon kuljetuksen aikana tehty varaus estää valitsemasta noutohyllyä](https://github.com/KohaSuomi/Koha/issues/2362);
Tiketti suljettu.
* [KohaSuomi/Koha - Vaara: Ceepos-kassa ei poista asiakkaan maksuja](https://github.com/KohaSuomi/Koha/issues/2379);
Kommentti: Voisitko antaa borrowernumberin tällaisesta asiakkaasta?
* [KohaSuomi/Koha - Varausten noutohyllyt: noutohyllyvalikosta etsiminen kirjoittamalla ja modaaliin käyttöön otetut pikanäppäimet](https://github.com/KohaSuomi/Koha/issues/2382);
Vastuutettu: johannaraisa.
* [KohaSuomi/Koha - Vaski: Hyllyvarausraportissa viivettä](https://github.com/KohaSuomi/Koha/issues/2383);
* [KohaSuomi/Koha - Jos nide on odottamassa jo jollekin muulle ja lainauksessa valitsee "Revert waiting status", tulee 500-virhe.](https://github.com/KohaSuomi/Koha/issues/2385);
Tiketti avattu.
Vastuutettu: johannaraisa.
Kommentti: Nyt on tähän korjaus testillä.
* [KohaSuomi/koha-plugin-ceepos-integration - Ceepos: Käännökset tarvitaan](https://github.com/KohaSuomi/koha-plugin-ceepos-integration/issues/8);
Vastuutettu: johannaraisa.
Kommentti: Nyt on testeillä käännökset ja parantelin asetussivua.
* [KohaSuomi/koha-plugin-editx - Kokeillaan, saako Kansalliskirjaston EDItX-liitännäisen mergettyä meidän liitännäisen kanssa](https://github.com/KohaSuomi/koha-plugin-editx/issues/15);
Vastuutettu: johannaraisa.
Kommentti: Tuo sivu liittyi tähän tikettiin, https://github.com/KohaSuomi/koha-plugin-editx/issues/6. Uusin koodi on nyt testilläkin.
Kommentti: Olen muuttanut tuota jo niin, ettei erillistä sivua ole vaan ne asiat hoituu siellä Editfact message sivulle Kohassa. Testillä ei taida olla viimeisintä versiota, se on nextillä. Kun ei noiden vientiä voi testata testillä.
* [KohaSuomi/koha-plugin-editx - EditX-sanomien lähetys REST-rajapinnan kautta](https://github.com/KohaSuomi/koha-plugin-editx/issues/6);
Vastuutettu: johannaraisa.
Kommentti: Nyt se lisää huomatukseen tuon tiedon, kun tilaus käsitellään.
Kommentti: Voisihan tuon lisätä myös sinne.
* [KohaSuomi/koha-plugin-ssn-provider - Testivastaukset kun on kytketty testiympäristöön.](https://github.com/KohaSuomi/koha-plugin-ssn-provider/issues/9);
Tiketti avattu.
* [KohaSuomi/koha-suomi-utility - Test-ympäristöjen elasticsearch-mappings.yaml](https://github.com/KohaSuomi/koha-suomi-utility/issues/126);
Tiketti suljettu.
* [KohaSuomi/koha-suomi-utility - Ollille pääsy palvelimella test-ympäristöihin.](https://github.com/KohaSuomi/koha-suomi-utility/issues/131);
Tiketti suljettu.
* [KohaSuomi/koha-suomi-utility - Voiko start transactionia käyttää tietokannan päivityksissä?](https://github.com/KohaSuomi/koha-suomi-utility/issues/73);
Kommentti: Olen kyllä käyttänyt tätä jo monesti, enkä ole huomannut ongelmia.
* [KohaSuomi/koha-suomi-utility - Tarkitetaan ja lisätään get_patron_data.pl skriptiin tarvittavat tiedot](https://github.com/KohaSuomi/koha-suomi-utility/issues/86);
Tiketti suljettu.
* [KohaSuomi/koha-suomi-utility - Toimitalokien seuranta](https://github.com/KohaSuomi/koha-suomi-utility/issues/88);
Tiketti suljettu.
* [KohaSuomi/koha-suomi-utility - Maksun muokkaus](https://github.com/KohaSuomi/koha-suomi-utility/issues/89);
Tiketti suljettu.
* [KohaSuomi/koha-suomi-utility - Asiakastietojen käsittely](https://github.com/KohaSuomi/koha-suomi-utility/issues/90);
Tiketti suljettu.
* [KohaSuomi/koha-suomi-utility - Asiakastietojen katselu](https://github.com/KohaSuomi/koha-suomi-utility/issues/91);
Tiketti suljettu.
* [KohaSuomi/koha-suomi-utility - Järjestelmäasetusten käsittely](https://github.com/KohaSuomi/koha-suomi-utility/issues/92);
Tiketti suljettu.
* [KohaSuomi/koha-suomi-utility - Kirjautumisten onnistuminen ja epäonnistuminen](https://github.com/KohaSuomi/koha-suomi-utility/issues/93);
Tiketti suljettu.

#### Kodo

* [koha-suomi-utility#135 Service-check elasticsearch haulle](https://github.com/KohaSuomi/koha-suomi-utility/issues/135);
Elasticsearch-haun service-check toteutettu. `responses-elasticsearch` lisätty ja viety tuotantoon. Tiketti suljettu.
* [koha-suomi-utility#136 Service check API:lle](https://github.com/KohaSuomi/koha-suomi-utility/issues/136);
API:lle lisätty service-check. `responses-api` lisätty ja viety tuotantoon. Tiketti suljettu.
* [koha-suomi-utility#138 Toimintaohje tietokantapalvelimen (tai Kohien) oikutellessa](https://github.com/KohaSuomi/koha-suomi-utility/issues/138);
Kirjattu toimintaohje mahdollisia tietokantapalvelimen/Koha-ympäristöjen häiriöitä varten loman ajaksi, sisältäen testien KaTi-viewien pudottamisen ja nextien nostamisen ohjeet.
* [Koha#2388 Lumme: Internal server error orders API:ssa](https://github.com/KohaSuomi/Koha/issues/2388);
Tarkistettu lokit. Ongelma näyttää liittyvän mahdollisiin biblio consistency -epäjohdonmukaisuuksiin. Lumpeissa löytyi biblioita joilta puuttui biblioitem/biblio_metadata, ja päivystäjää pyydettiin korjaamaan epäjohdonmukaisuudet. Ongelma poistui korjauksilla.
* [Koha#2389 OUTI: Puppe tarvitsee Holds- ja raporttioikeuksia](https://github.com/KohaSuomi/Koha/issues/2389);
Tarkistettu ja testattu pyydetyt raportit sekä oikeustarve. Todettu, ettei raporttien käytölle ja pyydettyjen oikeuksien lisäämiselle näytä olevan teknisiä esteitä. Kommentoitu raporttien ja Holds-oikeuden käyttötarkoitukset hankinnan priorisoinnissa ja virheellisesti käsitellyn aineiston takaisinkutsussa.
* [Koha-keskustelu #2384 Käyttöhäiriö 16.6. noin 13.25-13.45](https://github.com/KohaSuomi/Koha/discussions/2384);
Laadittu ja julkaistu häiriötiedote Lastun, Vaaran ja Vaskin hitaushäiriöstä 16.6. Syytä selvitettiin lokien, versioiden, muistin ja laitteiston osalta ilman yksiselitteistä löydöstä. Palvelut palautuivat uudelleenkäynnistyksillä ja tilannetta jäätiin seuraamaan.

#### Anneli

##### Dokumentaatio, ohjeet ja wiki‑päivitykset
- Täydensin [versionvaihdon uudet ominaisuudet ‑wikiä](https://github.com/KohaSuomi/Koha-26x/wiki/Uutta-versiossa-26.xx).  
- Laadin [viikon 25 päivitystiedotteen](https://github.com/KohaSuomi/Koha/discussions/2378).  
- Päivitin Kaukolaina-moduulin käyttöönotto-ohjeeseen uudemman version FA‑kuvailupohjasta.  
- Päivitin Järjestelmäasetukset-sivulle IntranetNav‑asetuksen HTML‑sisällön vastaamaan versiota 25.05.  
- Päivitin [IntranetUserJS‑kirjaston](https://koha-suomi.fi/dokumentaatio/intranetuserjs/) version 25.05 mukaiseksi.
##### Bugien ja virheiden selvitys
- Selvitin Kodin kuvalehden vastaanoton 500‑virhettä (sarjajulkaisun numerointiongelma).  
- Kävin läpi viimeisen viikon aikana lisätyt bugit ([bugilista](https://bugs.koha-community.org/bugzilla3/buglist.cgi?chfield=%5BBug%20creation%5D&chfieldfrom=7d&list_id=624995)).  
- Poistimme tuotannosta tiketin [#2259](https://github.com/KohaSuomi/Koha/issues/2259), koska se hidasti hyllyvarausraportin luontia. Lisäsin päivitystiedotteeseen tiedon poistosta.
- Keskustelin tieteellisen kirjaston pääkäyttäjän kanssa kaukolainapyyntöjen 500‑virheestä ja ohjasin tarkistamaan palvelinlokit.  
- Tutkin, miksi *Fill other holds on record* ‑asetus ei toiminut ja löysin puuttuvan merkinnän *circulation_rules*‑taulusta. Käyttöliittymä näytti valinnan, mutta *circulation_rules*‑taulussa ei ollut vastaavaa merkintää. Ehdotin säännön poistamista ja uudelleenluontia.
- OUTIssa selvitimme monistuneita uusintoja, jotka olivat syntyneet APIn (Finnan) kautta parin sekunnin sisällä toisistaan. Näitä ei ollut monia, mutta hyvä tietää, että tällaisiakin voi tapahtua.
- Testasin tiketin [Lainaus-välilehdelle huomautus ettei tyhjä asiakashaku ole mahdollista](https://github.com/KohaSuomi/Koha/issues/2075) — ei toiminut.  
- Testasin tiketin [Revert waiting status aiheuttaa 500‑virheen](https://github.com/KohaSuomi/Koha/issues/2385) — korjaus toimi.  
- Testasin siili-testillä osakohteiden hakua ja kommentoin tikettiin [Jaetun kuvailutietovarannon muodostaminen testeille](https://github.com/KohaSuomi/Koha/issues/2253), ettei osakohteiden haku toimi.
- Testasin EditX‑toimintoja tiketeissä  
  - [#15](https://github.com/KohaSuomi/koha-plugin-editx/issues/15)  
  - [#6](https://github.com/KohaSuomi/koha-plugin-editx/issues/6)  
- Tein [tiketin](https://github.com/KohaSuomi/koha-suomi-utility/issues/137) Lastun toimimattomasta redirectistä http→https.  
##### Raportit
- Tein raportin BTJ:n tuplaosakohteista ([#2380](https://github.com/KohaSuomi/Koha/issues/2380)).  
- Päivitin 001+003‑tuplaraportin versiota lisäämällä ISBN:n ja EAN:n ([kommentti](https://github.com/KohaSuomi/Koha/issues/2306#issuecomment-4706709605)).
##### Käännökset
- Osallistuin Ruotsin käännöspalaveriin.  
- Lisäsin käännökset tiketteihin  
  - [intranetjs-cart-link-to-record-in-finna #3](https://github.com/KohaSuomi/koha-plugin-intranetjs-cart-link-to-record-in-finna/issues/3)  
  - [intranetjs-search-helpers #2](https://github.com/KohaSuomi/koha-plugin-intranetjs-search-helpers/issues/2)  
- Tarkistin käännösmuutokset yllä mainittuihin tiketteihin.  
- Tein käännöksiä Weblatessa (useina päivinä).  
- Tein uuden tiketin väärästä ruotsinkielisestä termistä: [IntranetUserJS: Muutokset hakusivulla](https://github.com/KohaSuomi/Koha/issues/2386#top).
##### Palaverit ja yhteistyö
- Osallistuin Koha-Suomen viikkopalaveriin.  
- Osallistuin pääkäyttäjien viikkopalaveriin.
- Osallistuin tieteellisten kirjastojen palaveriin.

## Viikko 25
Aika: Ma 15.6.2026<br/>
Läsnä: Anneli, Johanna, Lari, Kodo, Olli, Pasi

### Vastuuttomat tiketit
* [kaikki tiketit](https://github.com/issues?q=is%3Aopen+is%3Aissue+owner%3AKohaSuomi+archived%3Afalse+sort%3Aupdated-desc+no%3Aassignee+-repo%3AKohaSuomi%2FBugiton+-repo%3AKohaSuomi%2FFinna-kehitysehdotukset)

### Muuta
* Viikon 25 päivitys

### Viikolla 24 tehty

#### Emmi
* [Tulosta ilmoituksia: Käännökset tarvitaan](https://github.com/KohaSuomi/koha-plugin-print-pdf-notices/issues/5): Käännökset tehty ja viety testeille.
* [Laskutustyökalu: Käännökset tarvitaan](https://github.com/KohaSuomi/koha-plugin-overdue-tool/issues/37): Käännösten tekeminen aloitettu.
* [Bug 41883 - Modifications using batch hold modification tool aren't logged](https://github.com/KohaSuomi/Bugiton/issues/80): Varaustyökalu ei tällä hetkellä lokita muutoksia. Tähän tuotu yhteisöstä korjaus.
* [Vaski: Laskujen lähetys epäonnistunut](https://github.com/KohaSuomi/Koha/issues/2371): Turun laskujen lähetys ei ollut onnistunut, ilmeisesti vastaanottavan palvelimen virheen vuoksi. Laskut laitettu uudelleen jonoon ja tarkistettu, että ajo toimii kuten pitääkin. Seurataan tilannetta ja jos ongelma jatkuu, ollaan yhteydessä vastaanottajaan.
* Kifi-aineistojen keräämisen optiomointia
* Yhteisöpalaveri 10.6.2026

#### Kodo
* [Koha#2358 SIP-sanomista puuttuvat AO-kentät](https://github.com/KohaSuomi/Koha/issues/2358);
Tarkistuslistojen pohjalta todettu puutteellisia sanomia Helle-, Lappi-, Lumme-, Outi-, Vaara- ja Vaski-kimpoissa. Listat toimitettu kimppoihin ja pyydetty korjauksia.
* [koha-suomi-utility#102 Taustatyöt: Asetuksen elasticsearch_indexer_batch_size käyttöönotto](https://github.com/KohaSuomi/koha-suomi-utility/issues/102); Batch-size-asetus lisätty next-ympäristöihin.
* [Koha#2253 Jaetun kuvailutietovarannon muodostaminen testeille](https://github.com/KohaSuomi/Koha/issues/2253);
KaTi-ryhmän kokous pidetty 11.6. Siellä käyty läpi projektin nykytilanne ja jatkotoimenpiteet. 
* [Koha#2361 Kyyti: testillä ei synny kaukolainoihin nimeketietuetta](https://github.com/KohaSuomi/Koha/issues/2361);
Kyyti-next nostettu ja branches-asetukset lisätty sen koha-confiin. Kaukolainatilauksen nimeketietueen muodostuminen todettu toimivaksi ja tiketti suljettu. Ongelma kaukolainojen lisäämisessä kuitenkin selvitettävä test-ympäristöissä.
* [Koha#2364 OUTIn EditX-liitännäiseen uudet hyllypaikat Lapset ja Nuoret](https://github.com/KohaSuomi/Koha/issues/2364). Uudet hankintahyllypaikat lisätty procurement-config:iin ja tiketti suljettu.
* [Koha#2366 Lappi: Liian isojen OVERDUE-maksujen korjaaminen](https://github.com/KohaSuomi/Koha/issues/2366);
Selvitetty korjaustapa ja hahmoteltu rajauksia ja korjausvaihtoehtoja. Ajettu korjaus, minkä jälkeen maksujen todettiin korjautuneen ja tiketti suljettiin.
* [Koha#2343 Lumme: varausten noutomuistutuksen käyttöönotto](https://github.com/KohaSuomi/Koha/issues/2343);
Muistutusten generointi lisätty crontabiin, mutta huomautettu tuotantomuutosten ajoituksesta. Seuraavana Lari ajaa oletusasetustäpät.
* [Koha#2372 Tietueet, joissa on tyhjä 003-kenttä](https://github.com/KohaSuomi/Koha/issues/2372);
Ajastettu biblio_control_fields-taulujen päivittyminen tuotannoissa 5 min välein. Lisäksi lisätty tauluun uusi indeksi ja rajattu päivitys muuttuneisiin/uusiin tietueisiin, jolloin ajoaika putosi noin 1,5 minuutista alle 10 sekuntiin. Otetaan vielä pois käytöstä viikonlopun ajaksi ja palautetaan takaisin maanantaina aamulla.
* [Koha#2367 Lappi: IntranetUserJS:n päivittäminen 12.6. noin klo 8-9](https://github.com/KohaSuomi/Koha/issues/2367);
Sovittu päivitysajankohta, valmius varmistettu, muutokset tehty ja testattu ja tiketti suljettu. Lapin IntranetuserJS-asetuksessa kuitenkin vielä ilmeisesti snippet-duplikaatteja yms epäjohdonmukaisuuksia. Lapin pääkäyttäjät tarkistavat ja tiketöivät korjauksesta aiheutuvan checksum-päivityksen.
* [koha-suomi-utility#134 Hold reminder cronjobi väärässä paikkaa crontabeissa](https://github.com/KohaSuomi/koha-suomi-utility/issues/134); Hold-reminder-cronjobin sijainti tiketöity. Lari korjasi.
* [Kesäkuun huolto 10.6. klo 7-9](https://github.com/KohaSuomi/Koha/discussions/2356);
Viety läpi kesäkuun huolto vaiheittain: replica-, edustanodi- ja tietokantamain-booteista aiheutuneet katkot tiedotettu kimpoittain, palvelut palautettu vaiheittain ja huolto päätetty onnistuneesti. Testit sekä Kirkeksen ja Vaskin nextit nostettu lopuksi takaisin. Toimintaongelmia API:n kassa huollon jälkeen muutamassa kimpassa. Korjaantuivat apachen/starmanin uudelleenkäynnistyksellä. Pasi oli kisällinä ja teki huollosta pääkohdittaiset muistiinpanot, joiden pohjalta voidaan työstää huolto-ohje.
* Asiantuntijaryhmän kokous 10.6. Kokouksessa käyty mm. läpi KaTin tilanne.
* BIBFRAME-kokous Kansalliskirjaston kanssa 10.6.
* Support-sähköposti Vaarasta Ceepos-kassaongelmasta; tarkistettu lokit, ei virheitä havaittu. Pyydetty tiketöimään muutamassa kirjastoyksikössä havaitut ongelmat, joskin on melko epätodennäköistä, että ongelma on Kohassa, koska muiden kirjastoyksiköiden maksut Vaarassa siirtyvät Ceepokseen oikein ja kaikki yksiköt käyttävät samaa Ceepos-yhteyttä ja konfiguraatiota.

### Anneli

#### Käännökset
- Lähetin liitännäisten käännökset ruotsin käännösryhmälle ennakkoon ja kävimme niitä läpi keskiviikon palaverissa. Osa jäi vielä kesken, mutta sovimme seuraavan palaverin ensi viikolle. Kävin loput käännökset vielä läpi niiltä, osin mitä pystyin kopioimaan käännöksen jo olemassa olevista vastaavista, jotta ensi viikolla ei tarvitse käydä samoja asioita läpi uudelleen.
- Latasin Johannan tekemät uudet käännöstiedostot, mutta en vielä ehtinyt kääntämään niitä.  

#### Bugit, tiketit ja tekniset selvitykset
- Kävin läpi kaikki minulle assignatut tiketit.  
- Yritit lisätä kentät 490 ja 830 Sarja-tiedon Template Toolkit -rimpsuun, mutta muutos rikkoi toiminnallisuuden. [800-kenttä perustiedot-näytöllä #2218](https://github.com/KohaSuomi/Koha/issues/2218)
- Kommentoin tikettiä [#2368](https://github.com/KohaSuomi/Koha/issues/2368), että MARC21-formaattiin lisätyt 007- ja 008-kenttien tiedot pitäisi päivittää marc21_field_007.pl- ja marc21_field_008.pl-liitännäisiin.
- Testasin tikettiä [#1636](https://github.com/KohaSuomi/Koha/issues/1636), eli Kausijulkaisun julkaisupäivä tallentuu menneisyyteen Irregular-tyyppisillä kausijulkaisutilauksilla, että ongelma on korjattu versiossa 25.05.09. 
- Tarkistin tiketin [#1190](https://github.com/KohaSuomi/Koha/issues/1190) tilanteen – ei muutoksia.  
- Kyselin Matrixissa, mikä estää Task schedulerin käytön, tiketti [#2370](https://github.com/KohaSuomi/Koha/issues/2370), mutta asia ei vielä selvinnyt.
- Tein raportin tietueista, joilla on tyhjä 003-kenttä, tiketti [#2372](https://github.com/KohaSuomi/Koha/issues/2372).  
- Huomasin myös, että 001- ja 003-kenttien alussa/lopussa ylimääräisiä välilyöntejä ja tein niille oman raportin.  
- Laitoin Broomworksille tiedoksi, että meillä on työn alla muutos, että rajapinnan kautta sallitaan jatkossa yli 20-merkkiset viivakoodit. Nyt ne aiheuttavat virhetilanteita ulkoisissa järjestelmissä.

#### Kuvailu ja tietueet
- Selvitin, miten 775t-kentän puuttuminen vaikuttaa *Julkaistu myös* -tietojen näkymiseen. Ilman t-kenttää Perustiedot-näytölle ei muodostu hakulinkkiä.  
- Tein ohjeen 003-kentän lisäämisestä FA-kuvailupohjaan. Tiketti [#2375](https://github.com/KohaSuomi/Koha/issues/2375)

#### Raportointi ja tiedotus
- Tein [viikon 24 päivitystiedotteen](https://github.com/KohaSuomi/Koha/discussions/2357)
- Tein tiedotteen asiantuntijaryhmän [muistion 6/2026 julkaisemista](https://github.com/KohaSuomi/Koha/discussions/2376)
- Laadin OUTI-kirjastoille raportin virkailijoista ja heidän käyttäjäoikeuksistaan. He pystyvät säätämään sitä edelleen omien käyttäjäryhmien mukaiseksi.

#### Testaus ja selvitystyö
- Testasin saisinko aikaiseksi laskutustyökalun virheilmoitusta – en saanut toistettua ongelmaa omalla koneella. [Laskutusliitännäisen virheilmoitus #38](https://github.com/KohaSuomi/koha-plugin-overdue-tool/issues/38)
- Tutkin Matrixissa raportoidun Listat-toiminnon järjestysongelmaa, jossa listaa muokatessa järjestäytyminen tallentui aina julkaisuvuoden mukaiseksi valinnoista huolimatta. Ongelmaan on tulossa korjaus seuraavassa versionvaihdossa.  
- Tarkastelin sandboxissa tulevaa *Supplied ILL* -toimintoa. Se vaikutti olevan kovin "insinöörin tekemä" ja käyttöliittymä pohjautui hyvin vahvasti kaukolainauksen ISO-standardin termistöön.
- Testasin, miksi teoslistauksessa näkyy “Ei varattavissa” toisin kuin sandboxissa. Tähän ei löytynyt selkeää syytä ja korjausta, mutta asia korjaantunee seuraavassa versionvaihdossa.
- Ihmettelin OUTIlaisten kanssa, miksi asiakas ei voinut tehdä varausta, jos hänellä oli lainakieltoon vaikuttamattomien maksujen summa yli lainakieltorajan.
- Lapista kyseltiin, pitäisikö kaukolainoista lähteä eräpäivämuistutukset ja kerroin, että pitäisi, jos ne ovat lainassa.
- Hellessä ei onnistu Kirja-kuvailupohjalla toistuvien kenttien poistaminen, asia nousi uudelleen esille. Alunperin raportoitu maaliskuussa. Tiketti [#2217](https://github.com/KohaSuomi/Koha/issues/2217)

#### Kokoukset ja yhteistyö
- Koha-Suomen viikkopalaveri maanantaina
- Pääkäyttäjäpalaveri tiistaina.  
- Asiantuntijaryhmän kokous keskiviikkona ja muistion täydennys.  
- Käännöspalaveri ruotsin käännösryhmän kanssa torstaina.  

#### Muut tehtävät
- Liityin Kansalliskirjaston Kiwiin ja uusille Koha-Suomi-yhteistyön Slack-kanaville.  
- Katsoin Finna-versiopäivityksen demon.  
- Lisäsin kalenteriin muistutuksen Finna-toimiston informoimisesta seuraavan versionvaihdon aikataulusta.

### Johanna
* Kansalliskirjastolla 11.6. keskustelemassa Bibframesta.
* Bug 39140:  Remove block from condition (ks25/ksdev/ks-0274-on-0243-KOHA-1563-prioritize-holds, ks25dev/ks-0274-on-0243-KOHA-1563-prioritize-holds)
* [Add info about endpoint](https://github.com/KohaSuomi/koha-suomi-messaging/commit/027c5b42555060a4335b4da75fb811e70c67846b) (master)
* [Bug 39140:  Remove block from condition](https://github.com/KohaSuomi/Koha-25x/commit/2d732a0c00e31da26d24d7a2612d8fdc37fdff8e) (ksdev/ks-0274-on-0243-KOHA-1563-prioritize-holds)
* [Add logging to file response](https://github.com/KohaSuomi/koha-suomi-messaging/commit/29c045c6f87ca6eb848c02c50e1f6f0162986b5d) (master)
* Bug 39140: Fix modal block issue and add tests
* [Add update-swagger-maxlength.pl](https://github.com/KohaSuomi/koha-suomi-utility/commit/2c1cdadfc3a372b2d1b12a6337ba981bad3414ff) (development)
* [Update hold_pickup_shelves.js](https://github.com/KohaSuomi/koha-suomi-utility/commit/7dfb90c996081ca51b38c663089a19048daf630a) (development)
* [Bug 39140: Fix modal block issue and add tests](https://github.com/KohaSuomi/Koha-25x/commit/fa5cc99fb80529b7d8997cd9949841b88f66c349) (ksdev/ks-0274-on-0243-KOHA-1563-prioritize-holds)
* [Update hold_pickup_shelves.js](https://github.com/KohaSuomi/koha-suomi-utility/commit/04b106f2f292a7da47d4cc59fe23151895ef3317) (development)
* Bug 39140: Fix dropdown scrolling
* [Generate translations](https://github.com/KohaSuomi/Koha-translations/commit/d9fdbd190ab770d471c4ec85366c2ffe63934a2a) (ks25-v2)
* [Merge master](https://github.com/KohaSuomi/Koha-translations/commit/ae88573d1826b999841625d247603fa6c72c5182) (ks25-v2)
* [Add new hold_pickup_shelves.js](https://github.com/KohaSuomi/koha-suomi-utility/commit/e2a5e824e0e1f6319ac28f407d536e64931b8ef9) (development)
* [Merge branch 'development' of https://github.com/KohaSuomi/koha-suomi-utility into development](https://github.com/KohaSuomi/koha-suomi-utility/commit/e6ede04dbc212d7e91117d0915ec29d10ab221b2) (development)
* [Improve adding new translations](https://github.com/KohaSuomi/koha-suomi-utility/commit/929ab23b8f4eb750a475dcbc41ef8bacad33d6a6) (development)
* [Add summary week 23](https://github.com/KohaSuomi/kohasuomi.github.io/commit/20d877dfa4c5143eb805246f9e067e5bd74e410f) (master)
* [Bug 39140: Fix dropdown scrolling](https://github.com/KohaSuomi/Koha-25x/commit/f9ced92a03616382215b010afb8052402a348e13) (ksdev/ks-0274-on-0243-KOHA-1563-prioritize-holds)
* Bug 39140: Add natural sorting
* Bug 39140: Optimize availability search
* Fix syntax error (ks25/ksdev/ks-0000-KohaSuomi-global, ks25dev/ks-0000-KohaSuomi-global)
* [Add new translations](https://github.com/KohaSuomi/Koha-translations/commit/89e848b47cd5445c9e85e1bf1900888f5a92a1e1) (master)
* [Merge branch 'ks25'](https://github.com/KohaSuomi/Koha-translations/commit/666e02335caa87cc63606551664cf0abf0888f78) (master)
* [Bug 39140: Add natural sorting](https://github.com/KohaSuomi/Koha-25x/commit/f2e83e59d81d5c43da464ae7ac55c28da69e4e44) (ksdev/ks-0274-on-0243-KOHA-1563-prioritize-holds)
* [Bug 39140: Optimize availability search](https://github.com/KohaSuomi/Koha-25x/commit/179909b8ac92a1523d7b73200a84f3152f53ad43) (ksdev/ks-0274-on-0243-KOHA-1563-prioritize-holds)
* [Fix syntax error](https://github.com/KohaSuomi/Koha-25x/commit/b9b0a309812c125d659487d3eed51f5178608521) (ksdev/ks-0000-KohaSuomi-global)
* [Merge branch 'master' of https://github.com/KohaSuomi/koha-suomi-messaging](https://github.com/KohaSuomi/koha-suomi-messaging/commit/a4d7317d0b127bed2d0604d65192e168ced66239) (master)
* [Add verbose response](https://github.com/KohaSuomi/koha-suomi-messaging/commit/2deeab146f9e3e6ca4700b64f145e93722d7322c) (master)
* [KohaSuomi/Koha - Varausten noutohyllyt: Hitaus varausten käsittelyssä kun varaushyllyjä on runsaasti](https://github.com/KohaSuomi/Koha/issues/2359);
Vastuutettu: johannaraisa.
Kommentti: Tämän voi kai tuoda seuraavassa päivityksessä?
Kommentti: Minulla nuo hyllyt näkyivät, ctrl+f5 voi auttaa. Sen ainakin huomasin, että jos liikkuu hyllyissä näppäimistön nuolilla niin hyllyt ei scrollaa, vaan jäävät piiloon popupin alle. Hiirellä sai vieritettyä hyllyjä alaspäin.
* [KohaSuomi/Koha - Varausten noutohyllyt: valikosta ei saa kaikkia hyllyjä haettua](https://github.com/KohaSuomi/Koha/issues/2360);
Vastuutettu: johannaraisa.
Kommentti: En tiedä vaatiiko meiltä mitään, mutta vaihdoin tilaa.
Kommentti: Tein tähän korjausta, nyt alasvetovalikko ei mene enää footerin alle ja sitä voi scrollata. Sivu kannattaa ladata ctrl+f5:llä. Testailin myös vähän enemmän tuleeko kaikki hyllyt näkyviin, itsellä kävi ainakin sillein että olin määritellyt max_items arvoksi 0 ja ne ei näy listalla. 😅
* [KohaSuomi/Koha - Varausten noutohyllyt: Kotikirjastoon kuljetuksen aikana tehty varaus estää valitsemasta noutohyllyä](https://github.com/KohaSuomi/Koha/issues/2362);
Vastuutettu: johannaraisa.
Kommentti: Nyt on testeillä uusi versio testattavana.
Kommentti: Siellä on if-lause, joka säätää noita, katson asiaa.
* [KohaSuomi/Koha - Muuta item.yaml määrityksessä external_id vastaamaan tietokannan barcode-arvoa.](https://github.com/KohaSuomi/Koha/issues/2369);
Tiketti avattu.
Vastuutettu: johannaraisa.


## Viikko 24
Aika: Ma 8.6.2026<br/>
Läsnä: Pasi, Ari, Lari, Emmi, Anneli, Johanna, Kodo, Olli

### Vastuuttomat tiketit
* [kaikki tiketit](https://github.com/issues?q=is%3Aopen+is%3Aissue+owner%3AKohaSuomi+archived%3Afalse+sort%3Aupdated-desc+no%3Aassignee+-repo%3AKohaSuomi%2FBugiton+-repo%3AKohaSuomi%2FFinna-kehitysehdotukset)

### Muuta
* Viikon 24 päivitys
* Keskiviikon huoltokatko

### Viikolla 23 tehty

#### Johanna
* Kirjastopäivillä 3.-5.6.
* [Add more utf8 fixes](https://github.com/KohaSuomi/koha-plugin-editx/commit/ab6b1b438daa97984897946b38987b6d606335d5) (ks25-v2)
* [Add utf8 to a file](https://github.com/KohaSuomi/koha-plugin-editx/commit/1c5844f3db96f718e5c6c06098be8a8b308c4afe) (ks25-v2)
* [Add fix to encoding problem](https://github.com/KohaSuomi/koha-plugin-editx/commit/ee80e2c419d87e82b1d927aa97f8aab0cd977637) (ks25-v2)
* [Fix typo](https://github.com/KohaSuomi/koha-plugin-borrowersstatus/commit/c6818cfaed6f704c7d6904c9c684e4854765cb3f) (master)
* [Add translations](https://github.com/KohaSuomi/koha-plugin-borrowersstatus/commit/e4cfeef004f58e8ee392e2a326ec9432fb0b2c47) (master)
* [Add translations](https://github.com/KohaSuomi/koha-plugin-import-remote-biblios/commit/49a77003705175c78ac708d13c014eb66216b4e5) (master)
* [Add info text](https://github.com/KohaSuomi/Koha-translations/commit/7e4155ec98ff2c7b91bfbe07b47383d9d7ce56a1) (master)
* [Add default language filters](https://github.com/KohaSuomi/Koha-translations/commit/fefe868b03dbb997071f068f1bb17ba14442e4e9) (master)
* [Fix merge](https://github.com/KohaSuomi/Koha-translations/commit/ee080e77be7de33b8877f47967cfd03f2b5d7f60) (master)
* [Merge branch 'ks25-v2'](https://github.com/KohaSuomi/Koha-translations/commit/a94ae3b8526f42652d5a262a3162f5c7b4135c65) (master)
* [Merge branch 'ks25-v2' of https://github.com/KohaSuomi/Koha-translations into ks25-v2](https://github.com/KohaSuomi/Koha-translations/commit/0b8aad7482e0a93a7c69c7c783f320bd9cf5b8b4) (ks25-v2, master)
* [Add copy and install script](https://github.com/KohaSuomi/Koha-translations/commit/8c88b9326b5ef339c0be111922e7d22d2167431d) (ks25-v2, master)
* [Add translations](https://github.com/KohaSuomi/koha-plugin-report-services/commit/b2efaa94efa23352d7bb145393734293eca4540d) (master)
* [KohaSuomi/Koha - Lainaus-välilehdelle huomautus ettei tyhjä asiakashaku ole mahdollista](https://github.com/KohaSuomi/Koha/issues/2075);
Vastuutettu: johannaraisa, Olmih02.
* [KohaSuomi/Koha - Kaukopalvelu:  ILLRequestsTabs-asetus ei ota huomioon ILL_STATUS_ALIAS-auktorisoituja arvoja](https://github.com/KohaSuomi/Koha/issues/2152);
Vastuutettu: johannaraisa, Olmih02.
* [KohaSuomi/Koha - Laina- ja maksusäännöille kopiointimahdollisuus](https://github.com/KohaSuomi/Koha/issues/2155);
Vastuutettu: johannaraisa, Olmih02.
* [KohaSuomi/Koha - Vastaanotettavien kuljetusten listaukseen hyllypaikka näkyviin](https://github.com/KohaSuomi/Koha/issues/2231);
Vastuutettu: johannaraisa, Olmih02.
* [KohaSuomi/Koha - cancellation_reason-sarake mukaan varausten vanhenemisajoon](https://github.com/KohaSuomi/Koha/issues/2238);
Tiketti suljettu.
* [KohaSuomi/Koha - TUPK:n noutohyllyjen tuonti .csv-tiedostosta](https://github.com/KohaSuomi/Koha/issues/2345);
Vastuutettu: johannaraisa.
Kommentti: Tämä on nyt tehty.
* [KohaSuomi/Koha-translations - Käännöstiedostojen luonti](https://github.com/KohaSuomi/Koha-translations/issues/87);
Kommentti: Oliko tää kunnossa, ruotsinnoksetkin taitaa olla jo paikallaan?
* [KohaSuomi/koha-plugin-borrowersstatus - Borrowersstatus: Käännökset tarvitaan](https://github.com/KohaSuomi/koha-plugin-borrowersstatus/issues/5);
Vastuutettu: johannaraisa.
Kommentti: Testeillä
* [KohaSuomi/koha-plugin-import-remote-biblios - Import remote biblios: Käännökset tarvitaan](https://github.com/KohaSuomi/koha-plugin-import-remote-biblios/issues/3);
Tiketti suljettu.
* [KohaSuomi/koha-plugin-intranetjs-cart-link-to-record-in-finna - IntranetUserJS: Add links to record in Finna: Käännökset tarvitaan](https://github.com/KohaSuomi/koha-plugin-intranetjs-cart-link-to-record-in-finna/issues/3);
* [KohaSuomi/koha-plugin-intranetjs-changes-to-search-page - IntranetUserJS: Changes to search page: Käännökset tarvitaan](https://github.com/KohaSuomi/koha-plugin-intranetjs-changes-to-search-page/issues/2);
* [KohaSuomi/koha-plugin-intranetjs-generate-pin - IntranetUserJS: Generate PIN codes: Käännökset tarvitaan](https://github.com/KohaSuomi/koha-plugin-intranetjs-generate-pin/issues/2);
Vastuutettu: johannaraisa.
* [KohaSuomi/koha-plugin-intranetjs-holdid - IntranetUserJS: HoldID: Käännökset tarvitaan](https://github.com/KohaSuomi/koha-plugin-intranetjs-holdid/issues/2);
* [KohaSuomi/koha-plugin-intranetjs-moremember-borrower-barcode - IntranetUserJS: Show borrower barcode: Käännökset tarvitaan](https://github.com/KohaSuomi/koha-plugin-intranetjs-moremember-borrower-barcode/issues/1);
* [KohaSuomi/koha-plugin-intranetjs-qslip-key-shortcut - IntranetUserJS: Qslip keyboard shortcut: Käännökset tarvitaan](https://github.com/KohaSuomi/koha-plugin-intranetjs-qslip-key-shortcut/issues/4);
* [KohaSuomi/koha-plugin-intranetjs-restrict-patron-modification - IntranetUserJS: Restrict patron modification by category: Käännökset tarvitaan](https://github.com/KohaSuomi/koha-plugin-intranetjs-restrict-patron-modification/issues/2);
* [KohaSuomi/koha-plugin-intranetjs-search-helpers - IntranetUserJS: Hakuapuri: Käännökset tarvitaan](https://github.com/KohaSuomi/koha-plugin-intranetjs-search-helpers/issues/2);
Vastuutettu: johannaraisa, Olmih02.
Kommentti: Nimen ja kuvauksen kääntämiseen voi ottaa mallia tästä tiedostosta. Siihen on lisätty `get_localized_metadata` metodi.
Kommentti: koha-suomi-utility-repossa on skripti jolla saa tehtyä tt-tiedostojen käännösten tägitykset kuntoon. Siihen pitää vain lukea parametrina liitännäisen polku esim. `perl create-plugin-translations.pl /path/to/koha-plugin`
* [KohaSuomi/koha-plugin-intranetjs-transferstoreceive-patron-info-checkmark - IntranetUserJS: Transfers to receive patron info to checkmark: Käännökset tarvitaan](https://github.com/KohaSuomi/koha-plugin-intranetjs-transferstoreceive-patron-info-checkmark/issues/4);
* [KohaSuomi/koha-plugin-ssn-provider - Sotuteekki: Käännökset tarvitaan](https://github.com/KohaSuomi/koha-plugin-ssn-provider/issues/8);
Tiketti suljettu.
* [KohaSuomi/koha-suomi-utility - Ollille pääsy palvelimella test-ympäristöihin.](https://github.com/KohaSuomi/koha-suomi-utility/issues/131);
Tiketti avattu.

#### olli
* Add notice to loan page (ksdev/ks-0316-KOHA-add-notice-to-loan-page)
* Add translations to plugin (master, origin/master)
* Add translation to plugin (master, origin/master)
* Add translations to plugin
* Add translations to plugin (ks25)
* Add translations to plugin (master, origin/master)
* Add translation to plugin (master, origin/master)
* fix typo (master, origin/master)
* Add translation to plugin
* Remove .bak file (main, origin/main)
* Add translation to plugin
* Fix typo (master, origin/master)
* Add translations (master, origin/master)
* Fix issue with localized metadata
* Fix syntax error
* Fix syntax errors
* Add translations

#### Emmi
* Kifi-aineiston keräämisessä kellutuksen määrittely ei toiminut oikein. Määrittelyä muokattu.
* [Bug 42699 - Editing an already received serial with a duplicate barcode leads to Error 500](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=42699): Yhteisöön ehdotettu korjausta.

## Viikko 23
Aika: Ma 1.6.2026<br/>
Läsnä: Ari, Anneli, Kodo, Emmi, Lari, Johanna, Olli, Pasi

### Vastuuttomat tiketit
* [kaikki tiketit](https://github.com/issues?q=is%3Aopen+is%3Aissue+owner%3AKohaSuomi+archived%3Afalse+sort%3Aupdated-desc+no%3Aassignee+-repo%3AKohaSuomi%2FBugiton+-repo%3AKohaSuomi%2FFinna-kehitysehdotukset)

### Muuta
* [Viikon 23 päivitys](https://github.com/orgs/KohaSuomi/projects/4/views/11)

### Viikolla 22 tehty

#### Lari

  Tiketit

  * [Toimiiko tilin vanhentumisilmoitusten pakottaminen?](https://github.com/KohaSuomi/koha-plugin-intranetjs-set-defaults/issues/3) https://github.com/KohaSuomi/koha-plugin-intranetjs-set-defaults/issues/3
    [26.5.] Kehittäjät: Ajetaan kimppoihin, joilla asiakastyypeille on pakotettu vanhentumisilmoitus, tietokantaan "email"-oletusyhteydenottotapa, jotta saadaan asiakkaille (joilla määritetty email-osoite) lähtemään vanhentumisiloitukset. Kimpat, jotka käyttävät vanhentumisilmoituksen pakotusta varmistavat, että asiakkaan muokkauslomakkeella on ensisijainen yhteydenottotapa-kenttä käytössä. Valintaboksi pitää pakottaa emailiksi ja piilottaa halutessa käyttämällä IntranetUserJS: Set defaults for Koha fields and checkboxes -pluginia, jotta uudet asiakkaat saavat email-arvon oletuksena tietoihinsa asiakakkaan tallennuksen yhteydessä.  Viedään tämä asia vielä asiantuntijaryhmään ja pohditaan, miten muidenkin kimppojen kanssa toimitaan, joilla ei ole vanhentumisilmoituksen pakottamista tällä hetkellä käytössä (kaikilla tai osalla asiakastyypeistä) ja yritetään edistää yhteisössä jotain järkevämpää tapaa hoitaa vanhentumisilmoitusten lähteminen.

  * ["email"-oletusyhteydenottotapa-ajo kimppoihin, joilla asiakkaan vanhentumisilmoitusviestit pakotettuna](https://github.com/KohaSuomi/Koha/issues/2342) https://github.com/KohaSuomi/Koha/issues/2342
    [26.5.] #Seuranta kimpoista, joilla on oletusyhteydenottotapa-valinta konfiguroituna pluginiin ja ajo tehty:  - [ ] Lappi (Ei pakotettu, ei ajettu) - [x] OUTI - [x] Siili - [ ] Vaara - [ ] Lumme (Ei pakotettu, ei ajettu) - [x] Kyyti - [x] Helle - [x] Kirkes (API, AUTOM ei pakotettu, ei ajettu näille) - [x] Lastu - [x] Vaski

  * [Hyllyvarauslistalla näkyy väärä noutokirjasto kun ensimmäisenä oleva nidevaraus ei ole poimittavissa](https://github.com/KohaSuomi/Koha/issues/2259) https://github.com/KohaSuomi/Koha/issues/2259
    [27.5.] Löysin ongelman tuon datan keräävästä SQL-lausekkeesta, alikyselyihin ei ollut käytetty samoja ehtoja kuin pääkyselyssä, jolloin nuo tiedot saatoivat heittää juuri noiden nidevarausten kanssa. Kyselyskripti on korjattu testeille (update_holds_to_pull.pl).

  * [Sivutus raporttirajapintaan](https://github.com/KohaSuomi/koha-plugin-report-services/issues/17) https://github.com/KohaSuomi/koha-plugin-report-services/issues/17
    [28.5.] Testattu toimivaksi Vaski-testillä.
  * SIP-sanomien kanssa havaittujen ongelmien selvittämistä/raportointia
    
#### Johanna

* [Add strict permissions for listing and modification](https://github.com/KohaSuomi/koha-plugin-editx/commit/6394c9fcb0e20bf758cea94675dbf4ee501c28eb) (ks25-v2)
* [KPREP-17: Add hardened value validation](https://github.com/KohaSuomi/koha-plugin-report-services/commit/b3b44e411a9c7d24a1a9de27d2fdb069937511b8) (master)
* [KPREP-17: Add pagination to endpoint](https://github.com/KohaSuomi/koha-plugin-report-services/commit/d22ce6ed28711632c0e4b71ba3cb9e5c8b3c0309) (master)
* [Optimize endpoint handling and tests](https://github.com/KohaSuomi/koha-plugin-report-services/commit/960c7472054866ea45afc178e7f8689dc0afc6d2) (master)
* Add cache clearing script (ks25/ksdev/ks-0314-KOHA-2339-fix-cache-pollution, ks25dev/ks-0314-KOHA-2339-fix-cache-pollution)
* Add memcache version check to I18N.pm
* [Try to find text on its own row](https://github.com/KohaSuomi/koha-plugin-editx/commit/f9b2c773eb08dbb67b9632decf97e7070cd56dd6) (ks25-v2)
* [Add cache clearing script](https://github.com/KohaSuomi/Koha-25x/commit/6fb7dcb3117c4bc0e7503a035fa794b1cbebef47) (ksdev/ks-0314-KOHA-2339-fix-cache-pollution)
* [Add memcache version check to I18N.pm](https://github.com/KohaSuomi/Koha-25x/commit/232083e594c3eb33f117b8f361bf55fd4eedc8cd) (ksdev/ks-0314-KOHA-2339-fix-cache-pollution)
* [Add new branch information for cache pollution fix](https://github.com/KohaSuomi/koha-suomi-utility/commit/58d920746ef36ac677033e1276d4326986d637ed) (master)
* [Skip html entities](https://github.com/KohaSuomi/koha-plugin-editx/commit/0cd229b614381330b4ba599c4591a9512069d264) (ks25-v2)
* [Add translations](https://github.com/KohaSuomi/koha-plugin-ceepos-integration/commit/7b3443642fa529072573489bb1a55bdb35db6d69) (master)
* [Skip script and style tags](https://github.com/KohaSuomi/koha-plugin-editx/commit/693264298c33f123b882740c261403b3e5d7e3e1) (ks25-v2)
* [Translate the strings](https://github.com/KohaSuomi/koha-plugin-editx/commit/0a148a9c505e042c26da70bff4f1ac4c035649ed) (ks25-v2)
* [Silence the dumper](https://github.com/KohaSuomi/koha-plugin-broadcast-biblios/commit/0abf21633e352cf70b91a34957412bf365b069f9) (master)
* [Run tests only manually](https://github.com/KohaSuomi/koha-plugin-editx/commit/a5a2f70783b843ab4d952c8f1fec14a66e32036e) (ks25-v2)
* [Add translations to plugin name and description](https://github.com/KohaSuomi/koha-plugin-editx/commit/14e3db6babaf8d8b17f31387305d160a3401b261) (ks25-v2)
* [Add create-translations.pl script and i18n files for Editx plugin](https://github.com/KohaSuomi/koha-plugin-editx/commit/db5a7eae6f20b5a1d45e8e94c06f9c6d705f440b) (ks25-v2)
* [Update tests](https://github.com/KohaSuomi/koha-plugin-ceepos-integration/commit/6bb2c8fa1787871c1bae9ee724a09ec891f4794f) (master)
* [KohaSuomi/Koha - Perustiedot-näytöllä ja hakutuloksissa näkyy tuplapilkku e-osakenttien välissä](https://github.com/KohaSuomi/Koha/issues/2212);
Tiketti suljettu.
* [KohaSuomi/Koha - Helle, asiakkaalle muodostunut Varauksen noutomuistutus voimassa olevasta lähiaikoina vanhenevasta varauksesta](https://github.com/KohaSuomi/Koha/issues/2227);
Tiketti suljettu.
* [KohaSuomi/Koha - Vaski: Raporttien ajaminen Raportterin kautta epäonnistunut](https://github.com/KohaSuomi/Koha/issues/2232);
Vastuutettu: johannaraisa.
Kommentti: Optimoitu rajapinta on testeillä, mutta tätä ei oikein pysty testaamaan kuin me. @lmstrand testaa meiltä tätä toisena.
Kommentti: Minulla on suunnitelmia miten tuota rajapintaa voisi optimoida, katsotaan saako niistä apuja tähän ongelmaan.
* [KohaSuomi/Koha - Varaushyllyominaisuus: iso määrä lehtivarauksia samaan tietueeseen kuluttaa liikaa noutohyllyjä](https://github.com/KohaSuomi/Koha/issues/2331);
Vastuutettu: johannaraisa.
Kommentti: Kaikki hyllyt menevät tuohon tarkistukseen, että löytyykö sieltä jo kiinni jäänyt varaus. Piti tarkistaa tämä, kun en enää muistanut. Ei siis pysty pelkällä parametroinnilla toteuttamaan.
* [KohaSuomi/Koha - Käännöksien välimuistin erottelu omiksi parametreiksi](https://github.com/KohaSuomi/Koha/issues/2339);
Tiketti avattu.
Vastuutettu: johannaraisa.
Kommentti: Ei vaikuttanut toimivan, en jättänyt muutosta tuotantoon.
Kommentti: Seuraavassa päivityksessä kokeillaan nimetä ongelmallisten käännösten parametrit kielen mukaan. Tätä joudutaan kokeilemaan tuotannossa, koska testeillä ongelman toistaminen on haastavaa.
* [KohaSuomi/Koha - TUPK:n noutohyllyjen tuonti .csv-tiedostosta](https://github.com/KohaSuomi/Koha/issues/2345);
Vastuutettu: johannaraisa.
* [KohaSuomi/Koha - Lappi: Listaus varauksista, joihin on tehty massamuutos tiettynä päivänä](https://github.com/KohaSuomi/Koha/issues/2346);
Vastuutettu: johannaraisa.
Kommentti: Nyt on lisätty, jotkut reserve_id:t oli tuolla useampaan kertaan. Tämä osui 57 varaukselle.
Kommentti: Okei, lisään sen noille mitkä laitoit.
* [KohaSuomi/koha-plugin-broadcast-biblios - OAI-setin siivousskripti](https://github.com/KohaSuomi/koha-plugin-broadcast-biblios/issues/19);
Tiketti suljettu.
* [KohaSuomi/koha-plugin-broadcast-biblios - Broadcast biblios: Käännökset tarvitaan](https://github.com/KohaSuomi/koha-plugin-broadcast-biblios/issues/20);
Tiketti suljettu.
* [KohaSuomi/koha-plugin-ceepos-integration - Ceepos: Käännökset tarvitaan](https://github.com/KohaSuomi/koha-plugin-ceepos-integration/issues/8);
Vastuutettu: johannaraisa.
* [KohaSuomi/koha-plugin-intranetjs-hold-statistics - IntranetUserJS: Holds statistics: Käännökset tarvitaan](https://github.com/KohaSuomi/koha-plugin-intranetjs-hold-statistics/issues/1);
Vastuutettu: johannaraisa.
* [KohaSuomi/koha-plugin-intranetjs-search-helpers - IntranetUserJS: Hakuapuri: Käännökset tarvitaan](https://github.com/KohaSuomi/koha-plugin-intranetjs-search-helpers/issues/2);
Vastuutettu: johannaraisa.
* [KohaSuomi/koha-plugin-report-services - Sivutus raporttirajapintaan](https://github.com/KohaSuomi/koha-plugin-report-services/issues/17);
Tiketti avattu.
Vastuutettu: johannaraisa.
Kommentti: Tämä on nyt testillä testattavana.
* [KohaSuomi/koha-plugin-visual-label-tool - Virhekäsittelyt eivät toimi oikein](https://github.com/KohaSuomi/koha-plugin-visual-label-tool/issues/11);
Tiketti suljettu.
* [KohaSuomi/koha-plugin-visual-label-tool - Tarratulostustyökalu: Käännökset tarvitaan](https://github.com/KohaSuomi/koha-plugin-visual-label-tool/issues/13);
Tiketti suljettu.

#### Kodo

* [koha-suomi-utility#129 Varmuuskopioiden eheystarkistuksen raportointi hidasta](https://github.com/KohaSuomi/koha-suomi-utility/issues/129);
Raportin cache päivitettäväksi integriteettitarkistuksen jälkeen. Korjattu myös tilanne jossa raportin näyttäminen liipaisi päivityksen kesken loginin (päivitys ja näyttäminen erotettu). Todettu toimivaksi ja tiketti suljettu.
* [Koha#2235 Vaara: Ceepos kassajärjestelmän muutostyöt](https://github.com/KohaSuomi/Koha/issues/2235);
Selvitetty Confirmalle tällä kertaa paluuviestin tiivisteen tarkistustapa + toimitettu linkki koodiin. Confirma korjannut tiivisteen laskennan. Vaara-pääkäyttäjät varmistaneet toiminnan. Tuotannon lokitustaso tipautettu DEBUG-tasolta. Tämä kunnossa eikä tarvitse enää lisätoimenpiteitä.
* [Koha#2253 Jaetun kuvailutietovarannon muodostaminen testeille](https://github.com/KohaSuomi/Koha/issues/2253);
Jaettujen kuvailutietueiden käyttöönottoa laajennettu testeissä. Mukana nyt kaikkien muiden kimppojen testit lukuunottamatta OUTIa ja Vaskia. OUTI jätetty pois kirjastopäivien (3.-5.5.) demoympäristönä toimimisen vuoksi ja Vaski koska tietokanta on testikäyttöön liian iso (vaatii redusoinnin). Jaettujen taulujen käyttö tällä menetelmällä vaikuttaa hitaalta ja asiaa tutkitaan.

#### Emmi

* [Varaus vanhenee ajossa patron_expiration_daten mukaan, vaikka expiration_datea päivitetään](https://github.com/KohaSuomi/Koha/issues/2280): Työtä jatkettu. Ongelmana vielä, että yksikkötestit palauttavat API-kutsussa virhe 500.
* [OKM-raportointityökalu: Käännökset tarvitaan](https://github.com/KohaSuomi/koha-plugin-OKM-stats/issues/24): Käännösten tekeminen aloitettu. 
* [Siirto-toiminnossa puutteita kun siirrettävään teokseen kohdistuu varaus](https://github.com/KohaSuomi/Koha/issues/1564): KOrjattu korjauksessa ilmennyt vika.
* [Koha muistuttamaan tilauksen poistotarpeesta, kun tietueen hankinnassa oleva nide poistetaan](https://github.com/KohaSuomi/Koha/issues/2318): Tästä löytyi yhteisöstä kaksikin tikettiä, joista toiseen oli jo tehty patchi. Sitä voisi testata jossain vaiheessa.
* [Kyytin testikantaan kirjastokoodit kaukolainamoduulia varten](https://github.com/KohaSuomi/Koha/issues/2340): Kaukolainamoduulin asetukset lisätty Kyytin testille.
* [Esimerkkejä OUTIn erityyppisistä EditX-sanomista](https://github.com/KohaSuomi/Koha/issues/2344): Helmet-kirjastot ovat pyytäneet Kohan EditX:n tilaus- ja vastaanottosanomista esimerkkejä Helmetin sisäiseen käyttöön. Tiedostot toimitettu OUTI:n pääkäyttäjälle Matrixissa. 
* [Lastu: Hollolan Finvoice-laskutuksen käyttöönotto](https://github.com/KohaSuomi/Koha/issues/2274): Käyttöönottopalaveri pidettiin 29.5.2026 ja se sujui ilman mainittavia ongelmia.
* Kifi-aineistossa selvinneiden ongelmien selvittelyä
* Version 26.05 uusien ominaisuuksien ja korjausten läpikäyminen
* Tietovarannon luominen versiolle 26.05
* Pääkäyttäjäpalaveri 26.5.2026
* Yhteisöpalaveri 27.5.2026

### Anneli

#### Tekninen selvitys ja kehitystyö**
- Työstin **001+003‑kenttien** aikataulua ja selvitin, voidaanko korjatut arvot saada päivittymään aputauluun.
- Testasin sandboxissa **Bug 42666** (Next‑painike Asiakastyypeissä ja Nidetyypeissä).  
  - Ongelmaa ei voitu toistaa Asiakastyypeissä.  
  - Nidetyypeissä alkuperäinen ongelma toistui, mutta korjaus ei toiminut.
- Tein yhteisöön bugin **Bug 42690** koskien kaukolainamoduulin terminologiaa (“Not held”).
- Jatkoin **returndate‑virheen** selvitystä Oulun automaateilla.  
  - Kolmelle niteelle oli kirjautunut väärä returndate (12.1.2026).  
  - Syynä todennäköisesti virkailijasyötön “takauttamistoiminnon” väärä päivämäärä. Ilmeisesti joku on sen sinne vahingossa valinnut ja se on jäänyt päälle pidemmäksi aikaa.
  - Ongelma näyttää poistuneen testauksen jälkeen 26.5., jolloin takauttamistoimintoon valittiin toinen päivä ja se myös otettiin pois.
- Yritin tunnistaa, mitkä automaatit lähettävät väärää returndatea, mutta SQL‑kysely oli liian hidas ja anonymisoidut lainat vaikeuttivat yhdistämistä. Jokin myös näytäisi päivittävän old_issues-taulun timestamp-kenttää palautuksen jälkeen, joten returndaten ja timestampin vertailu ei tuntuisi olevan luotettava tapa.
- Vastasin kommenttiin tiketissä **#2292 – Hyllyvarausraportin suodattimet tabletilla** ja selitin alasvetovalikoiden toimintalogiikkaa. Valikot eivät reagoi siihen, että taulukon toiseen suodatusvalikkoon on valittu jotain.
- Koostin EDItX‑liitännäisen käännökset Exceliin ja tarkistin suomenkieliset versiot.  

#### Bugzilla ja yhteisön työ
- Kävin läpi Bugzillan uudet tiketit neljältä päivältä ja otin seurantaan **Bug 42676 – ILL‑tyyppien konfigurointi**.
- Tein suomenkielisiä käännöksiä **Weblatessa**.

#### Dokumentointi, viestintä ja materiaalit
- [Laadin tiedotteen viikon 22 päivityksestä](https://github.com/KohaSuomi/Koha/discussions/2341)
- Päivitin ja käänsin suomeksi **Koha‑Suomi in a nutshell** ‑diasarjan.
- [Kopioin Koha 26.05 ‑version kiinnostavat muutokset wikiin](https://github.com/KohaSuomi/Koha-26x/wiki/Uutta-versiossa-26.xx)

#### Koulutus, tuki ja sisäinen viestintä
- Osallistuin Turun esittelyyn uudesta **Noutohylly‑toiminnosta**.

#### Kokoukset
- Koha‑Suomen viikkopalaveri 25.5.2026
- Pääkäyttäjäpalaveri 26.5.2026

## Viikko 22
Aika: Ma 25.5.2026<br/>
Läsnä: Anneli, Ari, Emmi, Johanna, Kodo, Lari, Pasi

### Vastuuttomat tiketit
* [kaikki tiketit](https://github.com/issues?q=is%3Aopen+is%3Aissue+owner%3AKohaSuomi+archived%3Afalse+sort%3Aupdated-desc+no%3Aassignee+-repo%3AKohaSuomi%2FBugiton+-repo%3AKohaSuomi%2FFinna-kehitysehdotukset)

### Muut asiat
* [Viikon 22 päivitys](https://github.com/orgs/KohaSuomi/projects/4/views/11)
* Päivystysvuorot vko 23 lähtien
* Kirjastopäivät, messuvuorot, tarviiko varata jotain kokoustilaa, ym. tarvittavaa tietoa?

### Viikolla 21 tehty

#### Lari

 Tiketit

  * [Tietueen perusnäytöllä HASH sidosasussa](https://github.com/KohaSuomi/Koha/issues/2321) https://github.com/KohaSuomi/Koha/issues/2321
    [18.5.] Tämä on jo korjattu custom XSLT:n .TT-rimpsun uusimpaan versioon. Vaski-testillä oli vain vanha versio rimpsusta.

  * [Genre/muoto-asiasanassa olevat sulkumerkit rikkovat hakulausekkeen](https://github.com/KohaSuomi/Koha/issues/2316) https://github.com/KohaSuomi/Koha/issues/2316
    [18.5.] Ongelmaan löytyi ratkaisu sysprefeistä.

    [18.5.] Testeiltä on poistettu XSLT-muutos, jolla poistettiin nuo sulkeet.

  * [Siivousajon muokkaaminen estämään huoltajien tietueiden siivoutuminen](https://github.com/KohaSuomi/Koha/issues/2187) https://github.com/KohaSuomi/Koha/issues/2187
    [18.5.] Ratkaisuvaihtoehtojen pohtimista.

    [19.5.] Kehittäjäpalaverissa tuli ehdotus, että suojattu-täpän lisääminen laskutettavalle voitaisiin lisätä laskutustyökalu-pluginiin, jolloin asiakastilin suojaamisen voisi tehdä sitä kautta muutkin kuin pääkäyttäjät/superlibrarianit.

    [19.5.] <img width="980" height="366" alt="Image" src="https://github.com/user-attachments/assets/409d6e4a-3b3a-4fb5-b34d-00aa6d7cce09" />  Jotain tämäntapaista, mutta suojattu-tilan kanssa.  Ongelmana on vain sitten suojattu-tilojen poistaminen, miten ja kuka tekee kun suojaus ei ole enää aiheellista..

  * [Vaara: Varausten noutomuistutus käyttöön 18.5. alkaen](https://github.com/KohaSuomi/Koha/issues/2257) https://github.com/KohaSuomi/Koha/issues/2257
    [18.5.] Tuotantoon ajettu: ``` MariaDB [vaaraprod]> UPDATE message_attributes     ->             SET takes_days = 1     ->             WHERE message_name = 'Hold_Reminder'; Query OK, 1 row affected (0.002 sec) Rows matched: 1  Changed: 1  Warnings: 0 ``` 

    [18.5.] Ajastettu ajo lisätty:    15 09 * * *        $TRIGGER cronjobs/holds/hold_reminder_new.pl -v -c -d 1  Jos asiakkaalla ei siis ole jostain syystä valittuna "päivää ennen"-arvoa, mutta viestitäppä löytyy (vanhan noutomuistutustoteutuksen jäljiltä), lähtee noutomuistutus oletuksena 1 päivää ennen eräpäivää.

    [18.5.] Noutomuistutusviestien generointi ajautuu siis ensimmäisen kerran huomisaamuna.

  * [Hyllyvarausraportin kaikki suodattimet eivät toimi](https://github.com/KohaSuomi/Koha/issues/2276) https://github.com/KohaSuomi/Koha/issues/2276
    [19.5.] Lisäsin testeille koodia, jossa noiden tekstipohjaisten suodattimien toiminta ottaa huomioon ääkköset eikä esim. "yo" täsmää enää "yö":n sisältäviin kenttiin ja signumsuodatuksella "kyö" täsmää vain "KYÖ".

  * [Vaara: Viinijärveltä Kiihtelysvaaraan siirtyneen lainausautomaatin SIP-tunnukset](https://github.com/KohaSuomi/Koha/issues/2330) https://github.com/KohaSuomi/Koha/issues/2330
    [21.5.] Uusi toimipiste ja uusi automaattitunnus lisätty sip-palvelinkonfiguraatioon, käytettävissä huomisesta alkaen.

  * [Vaara: Varauksen noutomuistutuksia lähtee tarpeettomasti, raporttitarve](https://github.com/KohaSuomi/Koha/issues/2332) https://github.com/KohaSuomi/Koha/issues/2332
    [22.5.] Poistin noutomuistutusajosta vivun, jolla muistutukset luodaan myös asiakkaille, joilla ei ole "päivää ennen"-valintaa tallennettuna tietokantaan. Tästä päivästä eteenpäin ei muistutuksia enää muodostu, vaikka asiakkaalla olisi täppä noutomuistutusten lähettämiselle ilman "päivää ennen"-arvoa.

  * [Hyllyvarauslistalla näkyy väärä noutokirjasto kun ensimmäisenä oleva nidevaraus ei ole poimittavissa](https://github.com/KohaSuomi/Koha/issues/2259) https://github.com/KohaSuomi/Koha/issues/2259
    [22.5.] merkitty kadonneeksi vaurioitunut-tilassa  saadaan tietokannasta items.itemlost ja items.damaged

  Kommitit

  * KohaSuomi/Koha-25x
    * `eb29378` [19.5.] KOHA-2276 Use diacritic aware matching for text filters

#### Emmi

* [Siirto-toiminnossa puutteita kun siirrettävään teokseen kohdistuu varaus](https://github.com/KohaSuomi/Koha/issues/1564): Tehty kaksi korjausta, varatun tietueen niteen kuljetuksesta ei syntynyt kuljetusta eikä varausta voinut ohittaa ja kuljettaa nidettä toiseen kirjastoon. Molemmat korjaukset on viety sekä yhteisöön että meille testattavaksi. Meidän testeissä ilmeni puutteita jälkimmäisessä korjauksessa, jotka vielä korjaamatta.
* [Varausten käsittelyssä muodostuu ylimääräisiä kuljetuksia](https://github.com/KohaSuomi/Koha/issues/2319): Tähän löytyi korjaus yhteisöstä, joka tuotiin meille testattavaksi. Korjaus todettiin toimivaksi ja se viedään seuraavassa viikkopäivityksessä tuotantoon.
* [Asiakasmääreillä haku toimii vain asiakkaat-sivulla](https://github.com/KohaSuomi/Koha/issues/2018): Korjaus viety yhteisöön testattavaksi. Koska muutos on koodillisesti hyvin pieni ja määreillä haku toimii Asiakkaat-sivulla, odotellaan että tämä tulee meille uudessa versiossa.
* [Varaus vanhenee ajossa patron_expiration_daten mukaan, vaikka expiration_datea päivitetään](https://github.com/KohaSuomi/Koha/issues/2280): Työ aloitettu. Ratkaistaan ongelma niin, että mahdollistetaan asiakkaan asettaman varauksen vanhenemispäivän muokkaus virkailijaliittymästä ja lisätään arvolle oma sarake varaustaulukoihin. 
* Luotu tiketit liitännäisten käännöksille.
* Asiantuntijaryhmän palaveri 21.5.2026

#### Johanna
* Bug 42647: Fix search by patron attribute using "starts with" and space in attribute value (Bug-42647)
* [Drop separate plugin table](https://github.com/KohaSuomi/koha-plugin-editx/commit/9793a7010c8d12c6d14a6d94f9493e86dbecf836) (ks25-v2)
* [Add file handling fixes](https://github.com/KohaSuomi/koha-plugin-editx/commit/48607788f46d194140fdaf1105dd6dfc2e561f56) (ks25-v2)
* [Add cross-cron hardening](https://github.com/KohaSuomi/koha-plugin-editx/commit/d7e65bb7480424f5b57523fa5bb3bbe1331e1918) (ks25-v2)
* [Refactor to use edifact_messages table](https://github.com/KohaSuomi/koha-plugin-editx/commit/9a369cd90563cbc755e8f89e162aeb510e982ec4) (ks25-v2)
* Cache pollution fix (Bug-language-cache)
* [Run tests with v flag](https://github.com/KohaSuomi/koha-plugin-editx/commit/b4e7fc890947e1d750a77842941ee542af56a690) (ks25-v2)
* [Change finding the borrower](https://github.com/KohaSuomi/koha-plugin-editx/commit/0764ee4f5a6820a6dca8a12cf2ebb1991aa4a653) (ks25-v2)
* [Fix etc path](https://github.com/KohaSuomi/koha-plugin-editx/commit/08573ef901e2c35fcf5ccf644430c257c7806967) (ks25-v2)
* [Replace log dir from log4perl.conf](https://github.com/KohaSuomi/koha-plugin-editx/commit/3b8fa308f40920188c8225699150ac3d67dea195) (ks25-v2)
* [Replace paths in config file](https://github.com/KohaSuomi/koha-plugin-editx/commit/7bfbec84d346c8f6ccb18baf2cd3bb1012698792) (ks25-v2)
* [Add memcache and directory permissions](https://github.com/KohaSuomi/koha-plugin-editx/commit/1269601072d9e3eca66faf5dd3574a8c50ab4dd4) (ks25-v2)
* [Add cache for perl dependencies](https://github.com/KohaSuomi/koha-plugin-editx/commit/0aee089c136e59cd783715f49bcfd2c88853d611) (ks25-v2)
* [Fix healtcheck](https://github.com/KohaSuomi/koha-plugin-editx/commit/ca6e615166fb8f6998f8d69711c6e8584eaa5911) (ks25-v2)
* [Create perl test workflow](https://github.com/KohaSuomi/koha-plugin-editx/commit/d9c4a51e3fb0da51badc4fbaf86d3d88f01a3e04) (ks25-v2)
* [Add server-side pagination](https://github.com/KohaSuomi/koha-plugin-editx/commit/1807601d8dd6f8cff4c7f7c9a6cf6a9a00f9f904) (ks25-v2)
* [Remove unused file](https://github.com/KohaSuomi/koha-plugin-editx/commit/fba979f3ab18d2fe1d15a2a479202fe51ba6bbcd) (ks25-v2)
* [Add validation to REST endpoint](https://github.com/KohaSuomi/koha-plugin-editx/commit/b31ee71040cd321aced39287eb5b8579742251b2) (ks25-v2)
* [Fetch language on every init](https://github.com/KohaSuomi/koha-plugin-report-services/commit/a689b8bd118c97dcdccfa0eec2a6baa0e0b0b36a) (master)
* [Add validator tests](https://github.com/KohaSuomi/koha-plugin-editx/commit/1b1673478678b92aef35e92c3f01a630644b2431) (ks25-v2)
* [Refactor validator](https://github.com/KohaSuomi/koha-plugin-editx/commit/3045fc37314d8b10479a88c56fbad894aac32261) (ks25-v2)
* [Add css path](https://github.com/KohaSuomi/koha-plugin-editx/commit/540828696c87c6a32931ff4e2158a8705d68c6fc) (ks25-v2)
* [Change fallback default value](https://github.com/KohaSuomi/kohasuomi.github.io/commit/10bd75565fc8050cde8d477287c94f96c620a362) (master)
* [KohaSuomi/Koha - 942c-kenttä ei päivity, kun pohjaa vaihtaa](https://github.com/KohaSuomi/Koha/issues/2030);
Tiketti suljettu.
* [KohaSuomi/Koha - [Bugi]  Itsepalvelulainauksessa väärän pin-koodin virheilmoitus puuttuu](https://github.com/KohaSuomi/Koha/issues/211);
Tiketti suljettu.
* [KohaSuomi/Koha - Varoitus liian pitkän viivakoodin tallentamisesta.](https://github.com/KohaSuomi/Koha/issues/2324);
Tiketti avattu.
Vastuutettu: johannaraisa.
* [KohaSuomi/Koha - Helle: Raportterin käyttöönotto](https://github.com/KohaSuomi/Koha/issues/2329);
Vastuutettu: johannaraisa.
* [KohaSuomi/Koha - Varaushyllyominaisuus: iso määrä lehtivarauksia samaan tietueeseen kuluttaa liikaa noutohyllyjä](https://github.com/KohaSuomi/Koha/issues/2331);
Vastuutettu: johannaraisa.
* [KohaSuomi/koha-plugin-ceepos-integration - OUTI: Maksu ei siirtynyt Ceeposiin ja Koha antoi virheilmoituksen "Missing from configuration"](https://github.com/KohaSuomi/koha-plugin-ceepos-integration/issues/7);
Tiketti suljettu.
* [KohaSuomi/koha-plugin-editx - Editx REST - Piilota nappi kun tila on pending.](https://github.com/KohaSuomi/koha-plugin-editx/issues/12);
Tiketti suljettu.
* [KohaSuomi/koha-plugin-editx - Editx REST - Lisää tt-tiedostolle utf8-merkistökoodaus](https://github.com/KohaSuomi/koha-plugin-editx/issues/13);
Tiketti suljettu.
* [KohaSuomi/koha-plugin-editx - EditX REST - Lisää sivulle breadcrumb-polku](https://github.com/KohaSuomi/koha-plugin-editx/issues/14);
Tiketti suljettu.
* [KohaSuomi/koha-plugin-editx - Kokeillaan, saako Kansalliskirjaston EDItX-liitännäisen mergettyä meidän liitännäisen kanssa](https://github.com/KohaSuomi/koha-plugin-editx/issues/15);
Vastuutettu: johannaraisa.
Kommentti: Nämä on testeillä testattavana.
* [KohaSuomi/koha-plugin-editx - Editx: Käännökset tarvitaan](https://github.com/KohaSuomi/koha-plugin-editx/issues/16);
Vastuutettu: johannaraisa.
* [KohaSuomi/koha-plugin-editx - EditX-sanomien lähetys REST-rajapinnan kautta](https://github.com/KohaSuomi/koha-plugin-editx/issues/6);
Vastuutettu: johannaraisa.
Kommentti: Testaaminen pitääkin hoitaa nextillä KaTin takia.
Kommentti: Tämä on testeillä testattavana ja olen pyytänyt Broomworksia testaamaan vientiä RESTin kautta. Vaatii API-käyttäjälle edi_manage-oikeuden.
* [KohaSuomi/koha-plugin-editx - Koha versio 25.05: Editx-sanomien virheilmoitukset lokittumaan uuteen edifact_errors-tauluun](https://github.com/KohaSuomi/koha-plugin-editx/issues/7);
Vastuutettu: johannaraisa.
Kommentti: Olen lisännyt tämän mukaan, kun kehitin REST-toteutusta.
* [KohaSuomi/koha-plugin-report-services - Liitännäisen käännökset eivät vaihdu](https://github.com/KohaSuomi/koha-plugin-report-services/issues/15);
Tiketti avattu.
Vastuutettu: johannaraisa.
Kommentti: Tämä korjaus on tehty liitännäiseen Report Service, muut saattavat olla vielä sekaisin.
Kommentti: Nyt tätä voi testata testeillä, vaihtuuko käännökset Liitännäiset-sivulla.

#### Anneli

* Ylläpito ja dokumentaatio
  * Ajantasalle räpistelyä loman jälkeen.
  * QueryRegexEscapeOptions-suositusten lisääminen [Järjestelmäasetukset-sivulle](https://koha-suomi.fi/dokumentaatio/jarjestelmaasetukset/#yksitt%C3%A4isiin-asetuksiin-suosituksia).
  * UseICUStyleQuotes-suositusten lisääminen [Järjestelmäasetukset-sivulle](https://koha-suomi.fi/dokumentaatio/jarjestelmaasetukset/#yksitt%C3%A4isiin-asetuksiin-suosituksia).
  * Heikkisen Antti pyysi kaksi raporttia TäTi-tietokantaan 006- ja 007-kenttien siivouksia varten. Liittyy [tikettiin #2327](https://github.com/KohaSuomi/Koha/issues/2327)
  * Noutomuistutuksen 0-vaihtoehdon piilottamisen pohdintaa Matrixissa.
  * [SQL-koulun](https://koha-suomi.fi/dokumentaatio/sqlkoulu/) ja Koha-Suomen skeematiedoston päivitys verkkosivuilla.
  * Weblate-käännösten läpikäynti ja uusien ominaisuuksien testaus sandboxissa, jotta ymmärtäisin, mitä uudet ominaisuudet tekevät ja pystyisin kääntämään ne suomeksi.

* Kokoukset
  * Koha-Suomen viikkopalaveri.
  * Pääkäyttäjien esityslistan täydennys ja viikkopalaveri.
  * Asiantuntijaryhmän esityslistan valmistelu, lähetys, varsinainen palaveri ja sen jälkeen muistion teko ja julkaisu.
  * Palaveri Joensuun hankintaa tekevien kanssa siirtymisestä useammasta asiakasnumerosta yhteen Hankintaportaalissa ja toimittajien verkkokaupassa.
  * Kuvailuryhmän kokoukseen osallistuminen.

* Viestintä ja tukipyynnöt
  * Broomworksiltä Urho viestitteli Oulun liian pitkistä viivakoodeista, jotka estivät Puppe-ohjelman toiminnan APIssa olevan 20 merkin rajoituksen vuoksi.
  * Viikkopäivityksen tiedotteen kirjoitus ja julkaisu.
  * Vaara-Hannan kysely Pupen lisäoikeuksista ja API-avaimesta; asian eteenpäin ohjaus Johannalle ja Urholle.
  * Heikkisen Antillle pyyntö tehdä ohje 001+003-kenttien tuplien korjaamisesta.
  * Koha-Suomen hallituksen tiedotteen 5/2026 julkaisu.
  * Lapissa oli tullut EDItX-hankinnan kautta triplatietueita. Pikaisella katselmoinnilla vaikutti siltä, että Hankintaportaalista on tullut EDItX-sanomassa vääriä tietoja EAN13- ja ISBN-tägeissä ja se on aiheuttanut deduplikoinnin epäonnistumisen. Pyydetty olla yhteydessä Hankintaportaaliin.

* Bugiraportointi ja testaus
  * [Bugin #42661](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=42661) luonti yhteisöön (meidän GitHub-tiketti #86).
  * [Tiketin #85](https://github.com/KohaSuomi/Koha-translations/issues/85) käsittely: “Varaus tehty niteeseen” → “Varaus tehty”. Tulee seuraavaan viikkopäivitykseen.
  * [Bugin #40255](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40255) testaus (debit-maksun kuvauksen lisäys).
  * [Bugin #42670](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=42670) luonti (terminologia: “Are you sure you want to cancel all holds in this hold's group?”).
  * Pasin 740f-kentän TT-rimpsun testaus ja käännökset eri kielille. Liittyy [tikettiin #2284](https://github.com/KohaSuomi/Koha/issues/2284).
  * Kysely [tiketissä #1484](https://github.com/KohaSuomi/Koha/issues/1484) sen kriittisyydestä ja tarviiko tuoda ennen seuraavaa versionvaihtoa meille.

* Itsensä kehittäminen, suunnittelu ja katselmointi
  * Kansalliskirjaston kuvailun tiedotuspäivän tekoälyvideoiden ja muun materiaalin katselua.
  * Koha-US-videoiden ja Monday Minutes -materiaalien katselua.

#### Pasi
* 740-kentän näkyminen tietuenäytöllä: #2248
* Signum-muutokseen liittyvien raporttien korjauksia
* Outin tulevan signum-muutoksen tarkistus 
* Tietuenäytön mukauttamiseen kehitysehdotus yhteisöön, koodimuutos ja plugarin luonti

#### Kodo

* [Koha#2235 Vaara: Ceepos kassajärjestelmän muutostyöt](https://github.com/KohaSuomi/Koha/issues/2235);
18.5. pidetty palaveri; selvitetty Confirmalle maksutapahtuman tiivisteen laskenta, jonka Confirma korjasi omaan päähänsä. Lisäksi ongelmana yhteyspalvelimen + kassapalvelimen timeout, jossa ongelmana oli Meitan palomuuri. Ongelmana nyt ilmeisesti Confirman laskema paluuviestin virheellinen tiiviste. Finna-verkkomaksu todettu toimivaksi ilman CPU-sertifikaattia.
* [Koha#2306 001+003 kentissä päällekkäisyyksiä](https://github.com/KohaSuomi/Koha/issues/2306); lisätty aputaulu myös TäTi-tuotantoon.
* [koha-plugin-SIPoHTTP#1 99-sanomien käsittely SIP-palvelimen ohi](https://github.com/KohaSuomi/koha-plugin-SIPoHTTP/issues/1);
19.5. sovittu Bibliotheca-testaus (aika tarkentuu).
* [koha-suomi-utility#128 Logrotaten konfiguraatio on virheellinen tuotannoissa](https://github.com/KohaSuomi/koha-suomi-utility/issues/128);
Versiopäivityksessä tuotantoihin on livahtanut testien lokirotaatio, joka poikkeaa tuotannoista. Korjattu tuotantojen rotaatio.
* [Koha#2253 Jaetun kuvailutietovarannon muodostaminen testeille](https://github.com/KohaSuomi/Koha/issues/2253);
TäTi-testille saatiin deduplikoituna ja osakohteet "filtteröitynä" lähes kaikkien testi-Kohien kuvailutietueet (Vaski-testi vielä pois tietokannan suuren koon vuoksi). Tunnistettiin osakohteiden määrät (8205 emotietuetta, 16675 osakohdetta) ja korjattiin TäTi-testillä bugi, jossa hakutuloksesta avautui väärä tietue: syynä puuttuvat/päivittämättömät 999-kentät.

## Viikko 21
Aika: Ma 18.5.2026<br/>
Läsnä: Anneli, Ari, Kodo, Emmi, Johanna, Lari, Pasi

### Vastuuttomat tiketit
* [kaikki tiketit](https://github.com/issues?q=is%3Aopen+is%3Aissue+owner%3AKohaSuomi+archived%3Afalse+sort%3Aupdated-desc+no%3Aassignee+-repo%3AKohaSuomi%2FBugiton+-repo%3AKohaSuomi%2FFinna-kehitysehdotukset)

### Muut asiat
* [Viikon 21 päivitys](https://github.com/orgs/KohaSuomi/projects/4/views/11)

### Viikolla 20 tehty

#### Kodo

* [Koha#2314 Puppe avainrotaatio + pääsy Vaaraan.](https://github.com/KohaSuomi/Koha/issues/2314);
Oikea Broomworks-avain on jo paikallaan pyydetyissä kimpoissa eikä muita Broomworks-avaimia ole, eli ei vaadi toimenpiteitä. Se mitä oikeasti tarvittiin oli uudet API-avaimet, jotka ovat pääkäyttäjien hoidettava asia, joten pyydetty Broomworksia olemaan yhteydessä suoraan kimppojen pääkäyttäjiin.
* [Koha#2235 Vaara: Ceepos kassajärjestelmän muutostyöt](https://github.com/KohaSuomi/Koha/issues/2235);
Vaihdettu Vaaran Koha-konfiguraatiossa maksujen tunneliin viitannut maksujen yhteysosoite ja Ceepos asetettu valmiiksi testattavaksi. Testauksessa raportoitu vielä virhe/ongelma CPU-kassan yhteyden kanssa. Johtuu ilmeisesti siitä ettei uusi yhteysosoite käytä CPU:n myöntämää sertifikaattia, joten sertifikaatti poistettu kokeeksi käytöstä. Testaajia ei kuitenkaan löytynyt, joten sertifikaatti palautettu viikonlopuksi takaisin käyttöön. Uusi yritys maanantaina.
* [Koha#2265 Vaara: Seutukirjaston toimittaja-asiakkuuksien yhdistäminen: fundit/budjetointi ja asiakasnumerot](https://github.com/KohaSuomi/Koha/issues/2265);
12.5. sovittu tästä kokous 19.5. klo 15–16.
* [Koha#2306 001+003 kentissä päällekkäisyyksiä](https://github.com/KohaSuomi/Koha/issues/2306);
Aputaulut lisätty tuotantokantoihin ja raportti päivitetty vastaamaan aputaulun uusia kenttänimiä (001/003 → f001/f003); raportin voi nyt lisätä Kohaan.
* [Koha tiedote #2310 Toukokuun kuukausihuolto 13.5. klo 7-9](https://github.com/KohaSuomi/Koha/discussions/2310);
  * Päivitettiin palvelinnodet ja Koha-kontit. Tästä aiheutui lyhyitä ja hallittuja käyttökatkoja. Samassa yhteydessä vaihdettiin *.koha-suomi.fi -palvelinvarmenne (uudet varmenteet 200 vrk voimassa) sekä tehtiin tietokantapalvelinkaluston huoltotoimia (vikaantuneen muistikamman vaihto), joiden vuoksi tilastoihin/raportteihin tuli katko ja hetkellisesti myös laajempi lyhyt katko (tietokantamainin bootti).
  * Vaskissa havaittiin indeksin palautumisviiveestä johtuva tilapäinen hakuhäiriö, joka on normaalia ja korjaantuu itsekseen kunhan elma saa indeksin palautuksen valmiiksi.
  * Huollon työjärjestys poikkesi tavanomaisesta muistikorjauksen vuoksi, minkä takia tietokantamainin päivitys ja bootti jäi tällä kertaa poikkeuksellisesti viimeiseksi. Yleensä se on heti toisena, kun on varmistuttu, että tietokantareplica toimii ja meillä on käytettävissä vähintään yksi toimiva tietokantapalvelin. Mainin bootti Koha-konttien käynnistyksen jälkeen aiheutti satunnaisia ongelmia joissain kimpoissa. mm. Hellessä näkyi hetken aikaa “Internal Server Error”. Kirkes-kimpasta raportoitiin huollon jälkeen toimintaoireita (hyllyvarauslistan/raportin tila, palautusautomaatin verkkaisuus Tuusulassa, sekä saapumisvalvonnan ongelmia). Myöhemmin tilanne kuittautui normaaliksi. Hyllyvarausraportin ajo käynnistyy huoltopäivinä vasta aamulla (ajo 9.10 → käytännössä toiminta ~9.15), joten hyllyvarausraportin toimimattomuus heti yhdeksältä oli odotettua. Muut satunnaiset “kummittelut” johtuivat tietokantamainin uudelleenkäynnistyksestä, jonka yhteydessä osa Kirkeksen workereistä menetti tietokantayhteyden. Ongelma korjaantui starmanin uudelleenkäynnistyksellä, joka ilmeisesti on hyvä käytäntö aina jos joudutaan käyttämään tietokantamain alhaalla kun Koha-kontit ovat käynnissä.
* [Koha#2253 Jaetun kuvailutietovarannon muodostaminen testeille](https://github.com/KohaSuomi/Koha/issues/2253);
Työt kuvailutietovarannon tietue- ja osakohdeyhdistelyn kanssa jatkuvat.

#### Emmi
* [Kenttien tyhjentäminen luotaessa uusi tietue vanhan pohjalta](https://github.com/KohaSuomi/Koha/issues/1979): Jatkotyöstetty 003-kentän osalta, nyt pop-upissa huomautetaan väärästä arvosta, jos kenttä ei vastaa MARCOrgCode-asetuksen arvoa. Testattu valmiiksi, viedään tuotantoon.
* [Siirto-toiminnossa puutteita kun siirrettävään teokseen kohdistuu varaus](https://github.com/KohaSuomi/Koha/issues/1564): Varauksen tärpäyttäminen kuljetus-työkalulla ei toimi oikein. Yhteisössä sama ongelma. Aloitettu korjauksen tekeminen yhteisön mainiin.  
* [Laskutustyökalu: Tekijätiedottoman tietueen nimekkeen eteen jää laskulla väliviiva ja välilyöntejä](https://github.com/KohaSuomi/koha-plugin-overdue-tool/issues/36): Ehdotettu tekijän ja nimekkeen vaihtamista päikseeen laskutuspohjalla ja näiden erottamista kauttaviivalla. Ratkaisua testattu laskustuspalvelussa.
* [Edit_public_list_contents käyttöoikeuden lisääminen käyttäjille](https://github.com/KohaSuomi/Koha/issues/2308): Käyttäjäoikeus lisätty kaikille sitä pyytäneille kimpoille.
* [Bug 22322 - Self-checkin module should provide for automatic logins (like self-checkout)](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=22322): Koodi viety uudestaan yhteisön mainiin.
* Yhteisöpalaveri 13.5.2026

#### Johanna
* [Add vendor and edi account to test](https://github.com/KohaSuomi/koha-plugin-editx/commit/6a362a9f74f64732f993839f0e42d7e68d6ffbc5) (ks25-v2)
* [Change logging method to error](https://github.com/KohaSuomi/koha-plugin-editx/commit/91528af0a3a0f9b07a746b1afbf8a7410ed48eaf) (ks25-v2)
* [Add Koha head to file](https://github.com/KohaSuomi/koha-plugin-editx/commit/1bca9057b5821a0436265d397a8abe016d861451) (ks25-v2)
* [Fix README](https://github.com/KohaSuomi/koha-plugin-editx/commit/ea5c71ed343e68005432828bd48cda0c62c3b75d) (ks25-v2)
* [Change to inline xml data](https://github.com/KohaSuomi/koha-plugin-editx/commit/26a6ab89ccc619f078bf6bed92ca165a75841032) (ks25-v2)
* [Delete obsolete files](https://github.com/KohaSuomi/koha-plugin-editx/commit/569fca8539a394a78ad55d3c36933f6949b56e4b) (ks25-v2)
* [Remove file paths from expected UI configurations](https://github.com/KohaSuomi/koha-plugin-editx/commit/46febfa42206dede4563f3631d69c2799846e465) (ks25-v2)
* [Add fallback to config fetching](https://github.com/KohaSuomi/koha-plugin-editx/commit/4522479e3c1a1439bed5c4e22b9a0e065ba8bff8) (ks25-v2)
* [Add proper config checking](https://github.com/KohaSuomi/koha-plugin-editx/commit/de11295a961e7284bf615ae0417a76dfc1b1f50d) (ks25-v2)
* [Add logger to Order.pm](https://github.com/KohaSuomi/koha-plugin-editx/commit/5caa151b3eed1085f5a6bd8d1db23afab2566145) (ks25-v2)
* [Add config.t](https://github.com/KohaSuomi/koha-plugin-editx/commit/35cdfc126ef4426aaf85fd982c099066080b2251) (ks25-v2)
* [Improve orderprocessor tests](https://github.com/KohaSuomi/koha-plugin-editx/commit/b42d9ad1846a35b42160ffb18e464349b1c13f3d) (ks25-v2)
* [Remove unnecessary row](https://github.com/KohaSuomi/koha-plugin-editx/commit/65c7062cf1885f605bbbb9168a84862ee4983cc4) (ks25-v2)
* [Add orderprocessor.t](https://github.com/KohaSuomi/koha-plugin-editx/commit/4618fcd062bbd15899595522fadc43fc2003bf7a) (ks25-v2)
* [Fix obsolete parameter](https://github.com/KohaSuomi/koha-plugin-editx/commit/2a25116a3eb15c5992e8a3a1f4f93cdc472facf7) (ks25-v2)
* [Add attendance](https://github.com/KohaSuomi/kohasuomi.github.io/commit/ce322fbd7aedeb69eb18846fc1da438cdbc53851) (master)
* [Remove unnecessary rows](https://github.com/KohaSuomi/koha-plugin-editx/commit/d7a1268d869f9f0015434f697a7efd3604b52305) (ks25-v2)
* [Remove unnecessary rows](https://github.com/KohaSuomi/koha-plugin-editx/commit/44bf4a4db6b80e62a2983ee283ed3d9cb4a4fbb8) (ks25-v2)
* [Change version](https://github.com/KohaSuomi/koha-plugin-editx/commit/4ce363cdef69157c6552e0a785fdecf8e3f35752) (ks25)
* [Add creation for aqbudgets_spend_log table](https://github.com/KohaSuomi/koha-plugin-editx/commit/07cf2fb9d6a9f3f91e7962c09683de94296f6def) (ks25-v2)
* [Check branch and location](https://github.com/KohaSuomi/koha-plugin-editx/commit/998733b7fd3ea8cd0b4f3e4f3007dada0c420787) (ks25-v2)
* [KPODUE-22: Replace buyer_name with one on the database](https://github.com/KohaSuomi/koha-plugin-overdue-tool/commit/29228264250ecc2de9b96115a4531be6ebe45e6c) (ks25)
* [KPODUE-22: Fix surname on Finvoice copy](https://github.com/KohaSuomi/koha-plugin-overdue-tool/commit/7a30011407a03ccd5c41629eae2b3afd634b8e2a) (ks25)
* [KohaSuomi/Koha - Service-check raportit näkymään Kohaan](https://github.com/KohaSuomi/Koha/issues/1720);
Kommentti: Mikä on tämän tilanne, onko edennyt?
* [KohaSuomi/Koha - Käyttöoikeuksia voi asettaa vain tietyille asiakastyypeille](https://github.com/KohaSuomi/Koha/issues/2237);
Vastuutettu: johannaraisa.
Kommentti: Tähän liitttyen, käykää huomenna lisäämässä tarvittaville asiakastyypeille tämä asetus. Se lisätään automaattisesti asiakastyypeille joilla on tyyppinä "Henkilökunta", mutta jos on muita niin säätäkää ne kuntoon. `ClearPermissionsAutomatically`-asetusta ei kannata ainakaan laittaa ennen päälle.
* [KohaSuomi/Koha - LAPPI: Vanhojen lehtitilausten sulkeminen](https://github.com/KohaSuomi/Koha/issues/2305);
Vastuutettu: johannaraisa.
Kommentti: Tämä on nyt tehty.
* [KohaSuomi/Koha - 001+003 kentissä päällekkäisyyksiä](https://github.com/KohaSuomi/Koha/issues/2306);
Kommentti: Korjattu raportti:
* [KohaSuomi/Koha - Kaukolainatoimintoon ruotsinnoksia](https://github.com/KohaSuomi/Koha/issues/2307);
Vastuutettu: johannaraisa.
* [KohaSuomi/Koha - Edit_public_list_contents käyttöoikeuden lisääminen käyttäjille](https://github.com/KohaSuomi/Koha/issues/2308);
* [KohaSuomi/Koha - Vaara: Vanhojen lehtitilausten sulkeminen](https://github.com/KohaSuomi/Koha/issues/2313);
Vastuutettu: johannaraisa.
Kommentti: Nyt on tämä tehty.
* [KohaSuomi/Koha - Tiedonhaun Hakuapuri: YKL-luokituksen käyttö hakuapurina tarvinnee säätöä](https://github.com/KohaSuomi/Koha/issues/2317);
Vastuutettu: johannaraisa.
* [KohaSuomi/Koha - Lappi: Kaukolainamoduuli päälle tuotantokantaan](https://github.com/KohaSuomi/Koha/issues/2323);
Vastuutettu: johannaraisa.
Kommentti: Tämä on nyt tehty

## Viikko 20

Aika: Ma 11.5.2026<br />
Läsnä: Ari, Kodo, Emmi, Johanna, Lari, Pasi

### Vastuuttomat tiketit
* [kaikki tiketit](https://github.com/issues?q=is%3Aopen+is%3Aissue+owner%3AKohaSuomi+archived%3Afalse+sort%3Aupdated-desc+no%3Aassignee+-repo%3AKohaSuomi%2FBugiton+-repo%3AKohaSuomi%2FFinna-kehitysehdotukset)

### Muut asiat
* Asiakasvarmenne vanhenee 7.9.2026. Uuden varmenteen jakeluaikataulu päätettävä.
* [Kvartaalien seuranta](https://github.com/orgs/KohaSuomi/projects?query=is%3Aopen)
  * onko tikettien toteutus alkanut päätetyssä aikataulussa?
  * voiko valmistuneet kvartaalit sulkea?
* [Viikon 20 päivitys](https://github.com/orgs/KohaSuomi/projects/4/views/11)
  * Päivityksen yhteydessä tuotantoihin luodaan [tiketin #2306](https://github.com/KohaSuomi/Koha/issues/2306#issuecomment-4396243679) tarvitsemat aputaulut

### Viikolla 19 tehty

#### Lari

  Tiketit

  * [Hyllyvarausraportin kaikki suodattimet eivät toimi](https://github.com/KohaSuomi/Koha/issues/2276) https://github.com/KohaSuomi/Koha/issues/2276
    [4.5.] Lisäsin hyllyvarauslistaan koodiin aksenttimerkkien pudotuksen suodattaessa. Esim. JÄN käsitellään nyt JAN:ina suodatuksessa. Tästä voi teoriassa syntyä ongelma jos on useampia filtteröitäviä arvoja jotka eroavat vain aksenttimerkkien osalta, tällöin ne kaikki tarttuvat filtteröintituloksiin.  Testattavana testeillä.

  * [Hyllyvarausraportin sarakkeiden tekstikentät eivät toimi tabletilla](https://github.com/KohaSuomi/Koha/issues/2292) https://github.com/KohaSuomi/Koha/issues/2292
    [5.5.] Tein muutoksen testeille meidän hyllyvarauslistaan ja siirsin punastuksen ja varausryhmien näyttämisen mustalla tapahtuvaksi selaimen sijasta taustalla backendissä ennen selainsivun renderöintiä ja poistin niiden laskennan selaimen päästä. Tämä keventää hyllyvarauslistan toimintaa eikä korostuksia tarvitse laskea kuin kerran sivuston latauksessa. Omalla testilläni Android-puhelimella puhtaasti uudessa selainsessiossa Firefox-selaimella eivät tekstikenttäsuodatuskenttiin klikkaamiset enää aiheuta näppäimistön jatkuvaa välkyntää.

    [6.5.] Testasin tätä vielä uudelleen Google Chromessa ja toisella Chrome-pohjaisella selaimella Samsung-puhelimella ja näyttäisi siltä, että ongelma toistuu Chrome-pohjaisissa selaimissa. Firefoxin uusimmalla Android-versiolla en saanut ongelmaa toistettua enää.

  * [Cancellation_reasonin poistaminen maksurivin description-tiedoista vanhentuneen varauksen maksun syntyessä](https://github.com/KohaSuomi/Koha/issues/2293) https://github.com/KohaSuomi/Koha/issues/2293
    [5.5.] Muutos tuotannossa.

  * [Cleanup-database tarvekartoitus](https://github.com/KohaSuomi/Koha/issues/2271) https://github.com/KohaSuomi/Koha/issues/2271
    [7.5.] Testeille on lisätty ajoon yhteisön siivousskriptin vivut, jotka korvaavat meidän yllämainittujen kolmen siivousskriptin ajot.

  * [Vanhat väliaikaisten rajoitteiden viestit tulevat näkyviin uuden rajoitteen yhteydessä](https://github.com/KohaSuomi/Koha/issues/2130) https://github.com/KohaSuomi/Koha/issues/2130
    [7.5.] Testeille on nyt lisätty joka yö ajettava cleanup_database.pl -skriptin vipu --all-restrictions  (purge all expired patrons restrictions) joka poistaa tietokannasta kaikki vanhentuneet rajoitteet.

  * [Kaukolainamoduuli: Valmiiden kaukolainojen poistoajo](https://github.com/KohaSuomi/Koha/issues/2302) https://github.com/KohaSuomi/Koha/issues/2302
    [8.5.] Yhteisötiketti: https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=28740

    [8.5.] Tällä hetkellä tietyllä statuksella olevat kaukolainat voi piilottaa virkailijaliittymästä järjestelmäasetuksella ILLHiddenRequestStatuses (). Tehdään yhteisön kautta siivous mahdolliseksi

  Kommitit

  * KohaSuomi/Koha-25x
    * `460498c` [4.5.] KOHA-2276 Remove diacritics when filtering
    * `e080523` [5.5.] KOHA-2292 Move highlight data to be generated in backend

#### Anneli

* Käännösten tekemistä sekä yhteisön Weblate-palveluun että meidän omiin, uusiin käännöstiedostoihin. Perjantaina oli myös ruotsin käännösten palaveri. Vein viimeisimmät muutokset myös Koha-translation-tietovarantoon.
* Tiistaina oli pääkäyttäjien viikkopalaveri, jossa kävimme läpi mm. viikkopäivityksen sisällön.
* Kommentoin tikettiä [koha-plugin-overdue-tool #36](https://github.com/KohaSuomi/koha-plugin-overdue-tool/issues/36), että Template Toolkit riisuu MARC-välimerkit
* Tein pyynnöstä tiketin [Osakohteiden 942c-kenttä ei päivittynyt Tietuesiirtäjän kautta tuoduille osakohteille #2303](https://github.com/KohaSuomi/Koha/issues/2303) ja ihmettelin ja tutkiskelin ongelmaa.
* Matrix- ja pääkäyttäjien viikkopalaverikeskustelujen pohjalta testailin, poistuuko noudettavissa ja kuljetettavissa oleva varaus, kun lainataan ei-varattava nide asiakkaalle samasta tietueesta. Poistuu. Yhteisössä tähän liittyen tulossa uusi asetus laina- ja maksusääntöihin. Säännössä voi määrittää täyttääkö nidetyyppi saman tietueen toisen niteen varauksen.
* Testasin ja sign offasin bugia, jossa muutettiin [MARC modification templatet tukemaan kiinteämittaisten kenttien muuttamista](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=28915)
* Kyytissä oli osakohdetietue, joka oli haalinut itsellensä ison määrän muita tietueita osakohteekseen. Ongelma johtui siitä, että tietueen 001-kentässä oli iso määrä välilyöntejä tai muita tyhjiä kenttiä, jotka sitten ilmeisesti täsmäsi haalittujen osakohteiden arvoihin. Osakohteet näytetään emon yhteydessä 001+003-kenttien yhdistelmän perusteella. Ongelma korjattiin poistamalla haalineesta tietueesta välilyönnit ja lisäämällä tilalle tietueen biblionumber.
* Tein tikettiä [001+003 kentissä päällekkäisyyksiä #2306](https://github.com/KohaSuomi/Koha/issues/2306) varten raportin ja keskustelin Oulun kuvailijan kanssa, miten tuplia kannattaisi siivota.
* Osallistuin tieteellisten kirjastojen Koha-pääkäyttäjien ja Kansalliskirjaston Koha-kehittäjien yhteiseen kahden viikon välein tapahtuvaan tilannepalaveriin.
* Päivitin [IntranetUserCSS-kirjaston](https://koha-suomi.fi/dokumentaatio/intranetusercss/) version 25.05 mukaiseksi.
* Lisäsin yhteisöön bugin [Bug 42562 - Permission name “Display the debug interface” is unclear and inconsistent with other permission wording](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=42562)

#### Kodo

* [Koha#2253 Jaetun kuvailutietovarannon muodostaminen testeille](https://github.com/KohaSuomi/Koha/issues/2253);
TäTi-testillä yhdistelty kimppojen kuvailutietueita (Vaski vielä ulkona, koska kanta on tässä vaiheessa liian iso). Suunniteltu ja toteutettu deduplikointi 001+003:n perusteella. Osakohteet vaativat 3-vaiheisen tuonnin (aputaulu 001/003/773w, emotietueet deduplikoiden + k_biblionumber_map, sitten osakohteet per tuontierä). Deduplikointi toimii emojen osalta, mutta osakohteiden osalta tarvitaan vielä viilausta.
* [Koha#2253 Jaetun kuvailutietovarannon muodostaminen testeille](https://github.com/KohaSuomi/Koha/issues/2253);
TäTi-testille luotu joukko Kati-raportteja (tuloksia ei vielä tässä vaiheessa kannata tulkita liian pitkälle): biblio_control_fields-raportti (001/003/773w), deduplikointi tietuetuonnin aikana (mitkä bibliot yhdistyivät mihin Kati-tietueeseen), uniikit tietueet, deduplikointitilastot (lähde vs kohde + deduplikaatioprosentti), merge size -tilastot sekä kimppa/kimppa record overlap matrix (tietuepäällekkäisyydet).
* [Koha#2306 001+003 kentissä päällekkäisyyksiä](https://github.com/KohaSuomi/Koha/issues/2306);
Kati-yhdistelyn yhteydessä havaittu kimpan sisäisiä 001+003-duplikaatteja. Annelilla oli tähän raportti, joka etsi duplikaatit MARCXML:stä parsimalla, mutta KaTia varten tehtyjä aputauluja pystyi helposti hyödyntämään raportin nopeutukseen. Aputaulun (biblio_control_fields) luonnin jälkeen raportointi voidaan tehdä kevyemmin ilman MARCXML-parsintaa, eikä tulosjoukon rajoittaminen ole enää tarpeen. Testattu Vaski-testillä ja tarkoitus viedä aputaulu tuotantoihin tiistaipäivityksessä. Build-ongelman vuoksi aputaulun kentät nimetty uudelleen f001/f003.
* [Koha#2236 Ajastetut ajot testeillä](https://github.com/KohaSuomi/Koha/issues/2236);
Testeille toteutettu RunTestCronjobs-järjestelmäasetus (Local Use). Ratkaisu toimii ja on todettu riittäväksi. Tiketti suljettu.
* [Koha#2234 Lappi: Listaus sip-palvelimelle yhteyden saavista automaateista](https://github.com/KohaSuomi/Koha/issues/2234);
Leenan kommentti: toimittaja on käynyt läpi Rovaniemen automaatit ja omatoimet, eikä niistä löytynyt “RO”-tunnusta. Kysyy voisiko kyseessä olla jonkin toisen kimpan automaatti. Vaatii lisätutkimuksia.
* [Koha#1903 Helle, Porvoo: Envisionwaren varausjärjestelmän Cloud 9 käyttöönotto](https://github.com/KohaSuomi/Koha/issues/1903);
Tarkennus: kyseessä on borrowers/status-integraatio, joten ei vaadi Koha-Suomen eikä kirjaston päässä sen kummempia toimenpiteitä.
* [Koha#2235 Vaara: Ceepos kassajärjestelmän muutostyöt](https://github.com/KohaSuomi/Koha/issues/2235);
Meita sai muutostyöt valmiiksi perjantaina hieman ennen puoli neljää. Vaihdetaan yhteysosoite maanantaina aamulla. 
* [Koha#1829 EDItX RSA1 avainten vaihto](https://github.com/KohaSuomi/Koha/issues/1829);
KIPA ei ole vastannut.
* [Koha tiedote #2310 Toukokuun kuukausihuolto 13.5. klo 7-9](https://github.com/KohaSuomi/Koha/discussions/2310); Ajetaan käyttöjärjestelmäpäivitykset nodeille ja Koha-kontteihin (noin 20 min katko/kimppa vuorollaan). Päivitetään *.koha-suomi.fi https-selainvarmenne (voimassaolo jatkossa 200 vrk → tiheämpi uusinta, mutta ei toimenpiteitä kimpoille/kirjastoille), sekä vaihdetaan tilastointi/raportointi-palvelimen vikaantunut muistikampa (katko tilastoihin/raportteihin huoltoikkunassa). Etenemisestä tiedotetaan ketjussa.
* [Koha tiedote #2311 Konesalin verkkoyhteysongelma 5.-6.5. välisenä yönä](https://github.com/KohaSuomi/Koha/discussions/2311);
Konesalin verkkoyhteyksissä häiriö 5.–6.5. yönä noin 22.30–02.45: vaikutuksia mm. verkkokirjaston käyttöön ja mahdollisiin ajastettuihin siirtoihin Kohan ja muiden järjestelmien välillä kyseisellä aikavälillä. Muut ajastukset toimineet normaalisti. Vika paikantuu todennäköisesti konesalin ulkopuolelle ja lisätietoja tiedotetaan ketjussa.
* [koha-suomi-utility#126 Test-ympäristöjen elasticsearch-mappings.yaml](https://github.com/KohaSuomi/koha-suomi-utility/issues/126);
Testeillä koha-conf.xml viittaa utilityn elasticsearch-mappings-test.yaml -tiedostoon, joka oli vanhentunut ja rikkoi haun (local-number-ongelma). Tiedosto päivitetty vastaamaan next/prod-mappingsia. Indeksointi ja haku testattu ja toimii.

#### Johanna
* [Add biblio controller tests](https://github.com/KohaSuomi/koha-plugin-broadcast-biblios/commit/693889fd5075cf5ab4f1f8091bd9d6902891c73c) (master)
* [Add overlay context for categorycode and userid](https://github.com/KohaSuomi/koha-plugin-broadcast-biblios/commit/ac3bab48991aca5e41ca5ffa19ee84c371c1d2c8) (master)
* [Create method to find user with current user id](https://github.com/KohaSuomi/koha-plugin-broadcast-biblios/commit/d96aa7bfbff735ef549d731c57ba3f3e1ab8a734) (master)
* [Fix user syntax](https://github.com/KohaSuomi/koha-plugin-broadcast-biblios/commit/42d42296ae1f03947e9b93ac9fc427c659a500be) (master)
* [Fix finding user id](https://github.com/KohaSuomi/koha-plugin-broadcast-biblios/commit/0278e0d7c0e1667770e201cd0654da63f1293d34) (master)
* [Change to 200 response to get body message](https://github.com/KohaSuomi/koha-plugin-broadcast-biblios/commit/ce295f046243f54434965e914abb98fdea9ac0ab) (master)
* [Match API user with linked_borrowernumber](https://github.com/KohaSuomi/koha-plugin-broadcast-biblios/commit/c91f93ed6a02f15fac2c762dba0b2e558e2ebcf3) (master)
* [Match API user to linked_borrowernumber](https://github.com/KohaSuomi/koha-plugin-broadcast-biblios/commit/846e93d416f8f4ec8ad133722dffc9be79567180) (master)
* [Fix mispell](https://github.com/KohaSuomi/koha-plugin-broadcast-biblios/commit/1c0ce89ebeb5fe88d3ab9b6cbb7b9b43acdbbadb) (master)
* [Add package](https://github.com/KohaSuomi/koha-plugin-broadcast-biblios/commit/64c0c726349ce18d166c268e4728798d15a0ef13) (master)
* [Add missing semicolon](https://github.com/KohaSuomi/koha-plugin-broadcast-biblios/commit/cb217abe9d4726ec6fccbcb30a64f62220dd809f) (master)
* [Fix syntax error](https://github.com/KohaSuomi/koha-plugin-broadcast-biblios/commit/ed47810478babe4b967d5dc3812fa90889d4e7ef) (master)
* [Fix syntax](https://github.com/KohaSuomi/koha-plugin-broadcast-biblios/commit/3208ce320642d6b4142fd3b0dcd54087825b6eff) (master)
* [Update po files](https://github.com/KohaSuomi/Koha-translations/commit/6f6eb4fe58767257dd2c0bd1986afec893253bf8) (ks25-v2)
* [Normalize paths for pot](https://github.com/KohaSuomi/Koha-translations/commit/102528ef7b7b15db38b9e308e44b4f017ec7d669) (ks25-v2)
* [Adjust finding files](https://github.com/KohaSuomi/Koha-translations/commit/7cedcea6263b013ad14b2a47767b97ce98e4b613) (ks25-v2)
* [Fix case sensitive paths](https://github.com/KohaSuomi/Koha-translations/commit/c92c8975fce9e2721ffa90d93e5f0eb228589c29) (ks25-v2)
* [Separate xslt files](https://github.com/KohaSuomi/Koha-translations/commit/418a4e473d933b411a1c58263e4416aeb2dd61fd) (ks25-v2)
* [KOHA-2303: Add linked patron to overlay context](https://github.com/KohaSuomi/koha-plugin-broadcast-biblios/commit/e27e34284d9028494aba3ce90592051c9ff0eab9) (master)
* [Recreate translator](https://github.com/KohaSuomi/Koha-translations/commit/654be42dbbd6883a934cc26497157ebbd436371a) (ks25-v2)
* [Change license reference](https://github.com/KohaSuomi/koha-plugin-broadcast-biblios/commit/e588736445a2eb29eddfaa74e86d630728df5a53) (master)
* [Update README](https://github.com/KohaSuomi/koha-plugin-broadcast-biblios/commit/ee3c3c76025f0665fb9a90ce6d6b8e2f33de8eae) (master)
* [Bug 34460: Add can_have_permissions to patron categories](https://github.com/KohaSuomi/Koha-25x/commit/94df4d3a876604784eaf2b591610db62e99de02b) (ksdev/ks-0310-bug-34460-add-can_have_permissions_to_categories)
* [KohaSuomi/Koha - Käyttöoikeuksia voi asettaa vain tietyille asiakastyypeille](https://github.com/KohaSuomi/Koha/issues/2237);
Vastuutettu: johannaraisa.
Kommentti: Nyt on päivitetty versio testeillä. Tein tuon ensin yhteisöön ja siellä oli koodia mitä meillä ei vielä ole käytössä.
* [KohaSuomi/Koha - Osakohteiden 942c-kenttä ei päivittynyt Tietuesiirtäjän kautta tuoduille osakohteille](https://github.com/KohaSuomi/Koha/issues/2303);
Vastuutettu: johannaraisa.
Kommentti: Lisäsin Tietuesiirtäjään mahdollisuuden käyttää yhdistelysäännössä z39.50 lisäksi asiakastyyppiä tai käyttäjätunnusta.
Kommentti: Tätin testi ei ole kunnossa, joten kokeilin vaihtaa tuon arvon tuotannossa ja toin tuon tietueen uudestaan. Nyt niille osakohteille tuli se CD-arvo ja emollakin on vain yksi 942-kenttä. Tuon toisen tiketin ongelma voi liittyä johonkin muuhun, ehkä siihen miten noita 942-kenttiä Tätissä lisätään. Ehkä se Tätissä voi olla tuo suojattu, mutta paikalliskantaan valuessa pitäisi sallia lisääminen.
* [KohaSuomi/koha-plugin-editx - EditX-sanomien lähetys REST-rajapinnan kautta](https://github.com/KohaSuomi/koha-plugin-editx/issues/6);
Vastuutettu: johannaraisa.
Kommentti: Parannettu käyttöliittymää, kirjoitettu testejä ja testiaineiston luontiskripti.
* [KohaSuomi/koha-suomi-utility - Ympäristöjen symlinkit ajantasalle cronjobs-hakemistossa.](https://github.com/KohaSuomi/koha-suomi-utility/issues/127);
Tiketti avattu.
Vastuutettu: johannaraisa.

#### Emmi

* FinnaMaterialTypes-ajot koskemaan myös jo poistettuja tietueita #68: Ajot testattiin Vaskin testillä, ajojen kestot olivat 11 ja 9 tuntia. Mutta tämän jälkeen huomasin että esim. OUTIssa ja Lumpeessa poistettuja tietueita on huomattavasti enemmän kuin Vaskissa ja ajoissa kestäisi näissä kimpoissa paljon pidempään. Molempiin ajoihin tarvitaan muutos, jossa aineistolajia muutetaan vain niiltä tietueilta joille muutos on tarpeen.
* [FloatRules-säännöt käyttäytyvät kummallisesti kun myös kellutusryhmä on käytössä ko. kirjastolla #2285](https://github.com/KohaSuomi/Koha/issues/2285): OUTIssa ja Hellessä huomattiin, että jos sekä kellutusryhmät että kellutusäännöt ovat käytössä, kellumaton nide pyrkii sijaintikirjastoon eikä kotikirjastoon. Vika paikallistui Palautus-sivuun, josta puuttui koodi kellutussääntöjen tarkistukselle. Jostain syystä tämä yhdessä pois päältä olevan AutomaticItemReturn-asetuksen kanssa sai niteet pyrkimään sijaintikirjastoon. Korjaus on viety testeille testattavaksi.   
* [Laskutustyökalu: Tekijätiedottoman tietueen nimekkeen eteen jää laskulla väliviiva ja välilyöntejä #36](https://github.com/KohaSuomi/koha-plugin-overdue-tool/issues/36): Jos tietueella ei ole tekijää, nykyisessä Finvoice-laskutuspohjassa tietueen nimekkeen etten jää merkit " - ". Yritetty korjata tekemällä pohjaan ehto, jossa merkit jäisivät pois kun biblio.author on tyhjä. Jostain syystä ratkaisu ei toiminut, kokeillaan muuttaa pohjan asettelua niin, ettei ylimääräisiä välilyöntejä synny ainakaan kentän alkuun.
* [Varaustyökalu: Varauksen noutokirjastoksi voi asettaa kirjaston josta varauksen noutaminen ei ole sallittua #79](https://github.com/KohaSuomi/Bugiton/issues/79): Yhteisöstä tuotu korjaus.
* [Kenttien tyhjentäminen luotaessa uusi tietue vanhan pohjalta #1979](https://github.com/KohaSuomi/Koha/issues/1979): Jos tietueen luo kopiona toisesta tietueesta, eikä uudesta tietueesta tyhjennetä kenttiä 001, 003 ja 035, voivat tietueen tiedot päivittyä väärään tietueeseen. Tähän on nyt tehty pop-up, joka hoksauttaa käyttäjää etteivät kentät ole tyhjiä. Vaatii vielä jatkotyöstämistä kentän 003 osalta.
* [Bug 34671 - Collapsing fields in patron form allows saving without mandatory fields](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=34671): Muutostiedostot korjattu, jotta ne sopivat yhteen myös yhteisön mainin koodin kanssa.  
* [Tiketin 1606 toteutuksen vienti yhteisötikettin #1624](https://github.com/KohaSuomi/Koha/issues/1624): Yhteisöstä tuodun lastseen-sarakkeen päivityksen mahdollistavan ominaisuuden yhtydessä meille on tehty muutos, jossa sarake päivitetään myös asiakasta muokatessa. Tämä muutos on nyt viety myös yhteisöön.


## Viikko 19
Aika: Ma 4.5.2026<br />
Läsnä: Emmi, Johanna, Lari, Pasi, Ari, Kodo ja Anneli

### Vastuuttomat tiketit
* [kaikki tiketit](https://github.com/issues?q=is%3Aopen+is%3Aissue+owner%3AKohaSuomi+archived%3Afalse+sort%3Aupdated-desc+no%3Aassignee+-repo%3AKohaSuomi%2FBugiton+-repo%3AKohaSuomi%2FFinna-kehitysehdotukset)

### Muut asiat
* Tähän [tikettiin #1695](https://github.com/KohaSuomi/Koha/issues/1695) on yli vuosi sitten kommentoitu, että katsotaan, miten edistetään sen jälkeen, kun on tehty yhteisöön tiketti. Tikettiä ei ole sen jälkeen katsottu.
* Viikon 19 päivitys

### Viikolla 18 tehty

#### Lari

  Tiketit

  * [cancellation_reason-sarake mukaan varausten vanhenemisajoon](https://github.com/KohaSuomi/Koha/issues/2238) https://github.com/KohaSuomi/Koha/issues/2238

    [27.4.] Vipu ja selite EXPIRED lisätty kaikkiin tuotantoihin.

    [28.4.] Tarkastettu Vaaran tuotannossa ja EXPIRED-tieto näkyy old_reserves.cancellation_reason-sarakkeessa taas.

    [29.4.] Vipu ja EXPIRED-selite lisätty ajastettuihin ajoihin myös testeillä.

  * [Hyllyvarausraportin sarakkeiden tekstikentät eivät toimi tabletilla](https://github.com/KohaSuomi/Koha/issues/2292) https://github.com/KohaSuomi/Koha/issues/2292
    [28.4.] Testasin yhteisön versiota hyllyvarauslistasta ja siinä toistuu sama ilmiö (suoralla osoitteella https://vaara-test.koha-suomi.fi/cgi-bin/koha/circ/pendingreserves.pl).

    [29.4.] Tehty tiketti yhteisöön: https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=42496

  * [Cancellation_reasonin poistaminen maksurivin description-tiedoista vanhentuneen varauksen maksun syntyessä](https://github.com/KohaSuomi/Koha/issues/2293) https://github.com/KohaSuomi/Koha/issues/2293
    [29.4.] Varauksen perumisen syyn lisääminen maksuriville varauksen vanhentuessa on nyt poistettu testeillä.

  * [Varausten noutomuistutus noudattamaan asiakkaan viestiasetuksia ja 'Päivää ennen' valintaa](https://github.com/KohaSuomi/Koha/issues/2178) https://github.com/KohaSuomi/Koha/issues/2178
    [29.4.] Varausten noutomuistutuksien vanha luontiskripti oli päässyt takaisin testeille ja ajettiin samaan aikaan uuden päivää ennen-skriptin kanssa. Otin kaikilta testeiltä vanhan skriptin ajastetun ajon pois.

Kommitit

    * `1975ea0` [29.4.] KOHA-2293 Remove passed cancellation reason from accountline description

#### Johanna

* [Improve error message](https://github.com/KohaSuomi/koha-plugin-visual-label-tool/commit/616dc881549668184cc72b54e1ee728ff8abfe55) (master)
* Bug 34460: Add can_have_permissions to patron categories (ks25/ksdev/ks-0310-bug-34460-add-can_have_permissions_to_categories, ks25dev/ks-0310-bug-34460-add-can_have_permissions_to_categories)
* Bug 34460: Add can_have_permissions to patron categories (Bug-34460)
* Bug 34460: Add can_have_permissions to patron categories
* [Add ks-0310](https://github.com/KohaSuomi/koha-suomi-utility/commit/e2962e3792faa7a40212154cc43720fda4c66efa) (master)
* [KohaSuomi/Koha - Aikakatkaisu ei toimi oikein kaikilla näytöillä](https://github.com/KohaSuomi/Koha/issues/1946);
Vastuutettu: johannaraisa.
Kommentti: Saattaa mennä niin monimutkaiseksi yrittää erotella ne tuolta javascriptillä, en nyt tiedä voiko tuolle tehdä mitään järkevää.
* [KohaSuomi/Koha - Kun tietue luodaan kaukolainamoduulin kautta, ei noudeta FA-kuvailupohjan oletusarvoja](https://github.com/KohaSuomi/Koha/issues/2011);
Vastuutettu: johannaraisa.
Kommentti: Tämä näyttää olevan jo siellä, kun eihän noita muista poistaa ennen sitä kun kopioidaan se next. Siihen prosessiin ehkä tarvii jotain parannusta.
* [KohaSuomi/Koha - Helle: Suomi.fi-viestien käyttöönotto](https://github.com/KohaSuomi/Koha/issues/2150);
Vastuutettu: johannaraisa.
Kommentti: Mikä tämä tilanne on? Testiviestit on lähetetty jo jonkin aikaa sitten Suomi.fin testille, onko tälle jotain aikataulua?
* [KohaSuomi/Koha - Käyttöoikeuksia voi asettaa vain tietyille asiakastyypeille](https://github.com/KohaSuomi/Koha/issues/2237);
Vastuutettu: johannaraisa.
Kommentti: Nyt on testeillä tämä testattavana.
* [KohaSuomi/Koha - Luvitetut tekstiviestien lähettäjänimet palvelimelle](https://github.com/KohaSuomi/Koha/issues/2262);
Vastuutettu: johannaraisa.
Kommentti: Helleen lisätty uusi arvo 28.4.
* [KohaSuomi/koha-plugin-visual-label-tool - Virhekäsittelyt eivät toimi oikein](https://github.com/KohaSuomi/koha-plugin-visual-label-tool/issues/11);
Vastuutettu: johannaraisa.
Kommentti: Lisäsin tuon quoted-sanan siihen alkuun, jos auttaa. Ei noista virheilmoituksista pidä tehdä liian pitkiä, ohjeet on erikseen.
* [KohaSuomi/koha-suomi-utility - Kahden kloonin tuki prod/test-ympäristöille](https://github.com/KohaSuomi/koha-suomi-utility/issues/125);
Tiketti avattu.
Vastuutettu: johannaraisa.

#### Anneli

* Julkaisin jo edellisen viikon perjantaina tulleen Hallituksen tiedotteen: [Koha-Suomen hallituksen tiedote 4/2026 julkaistu](https://github.com/KohaSuomi/Koha/discussions/2287)
* Tutustuin Johannan tekemään [Toimintalokien muodostumisen dokumentaation](https://github.com/KohaSuomi/koha-suomi-utility/issues/88).
* Tein [Viikon 18 päivitys](https://github.com/KohaSuomi/Koha/discussions/2291) -tiedotteen. Lisäsin tänne myöhemmin kommenttina tiedon, että [Tiketti 2011](https://github.com/KohaSuomi/Koha/issues/2011) on päätynyt versionvaihdossa vahingossa tuotantoon.
* Testasin tikettiä [Virhekäsittelyt eivät toimi oikein](https://github.com/KohaSuomi/koha-plugin-visual-label-tool/issues/11)
* Lisäsin Tikettien seuranta -projektiin uudet vaihtoehdot "Koha-Suomen branch" ja "Tarvittavien testien määrä". Lisäsin myöhemmin Tarvittavien testien määrä -tunnisteeseen vaihtoehdon "Kaikki" niitä tapauksia varten, jolloin kaikkien kimppojen pitää testata tiketti. Pääkäyttäjien viikkopalaverissa päätettiin lisätä myös vaihtoehto "Testanneet kimpat", johon pääkäyttäjät voivat kirjata, kun joku heidän kimpasta on testannut jo tiketin. Näin heidän ei tarvitse pitää erillistä kirjausta siitä, mitä heidän kimpassaan on jo testattu ja kimpan muut testaajat voivat keskittyä muihin tiketteihin.
* Testasin [Varausten vienti raportilta erämuokkaukseen epäonnistuu isoilla määrillä #1980](https://github.com/KohaSuomi/Koha/issues/1980) -tikettiä.
* Testasin [Varausten priorisointi: Uusi asetus, johon määritetään, kuinka monta kertaa varaus voidaan ohittaa #2029](https://github.com/KohaSuomi/Koha/issues/2029) -tikettiä.
* Testailin [Tilauskorissa näytetään kaikki sarakkeet, vaikkei käyttäjä olisi valinnut niitä näkyville #2288](https://github.com/KohaSuomi/Koha/issues/2288) pariin kertaan viikon aikana meidän testeillä, tuotannoissa ja yhteisön sandboxeissa. Sain toistettua ongelman tuotannoissa, mutta en testeillä tai sandboxeissa.
* Kävimme matrixissa keskustelua seuraavasta versionvaihdosta, sen aikatauluista ja hallinnoinnista.
* Tiistaina oli pääkäyttäjien [viikkopalaveri](https://koha-suomi.fi/paakayttajat2026#viikko-18)
* Järjestelin Tikettien seuranta -projektissa Testattavat-välilehteä uusiksi, jotta uudet lisätyt vaihtoehdot näkyvät siellä paremmin ja auttavat pääkäyttäjiä näkemään nopealla silmäyksellä, mitä heidän pitäisi vielä testata.
* Tein [Vanhentuneet noutamattomat varaukset -raportti päivitettävä käyttämään old_reserves.cancellation_reason-saraketta #2290](https://github.com/KohaSuomi/Koha/issues/2290) -tiketin ja toteutin sen, kun old_reserves.cancellation_reason-kenttään oli alkanut viikkopäivityksen jälkeen kertymään tietoja. Laitoin raportin testattavaksi kaikille.
* Kävin läpi Versionvaihto-projektin tikettejä ja siirsin sellaisia tikettejä muualle, jotka oli vastuutettu jollekin muulle kuin Koha-Suomen henkilökunnalle. Maanantain viikkopalaverissa sovittiin, että kaikki käyvät omat tiketit läpi ja siirtävät ne muualle pois Versionvaihdosta.
* Testasimme Larin kanssa [Cancellation_reasonin poistaminen maksurivin description-tiedoista vanhentuneen varauksen maksun syntyessä #2293](https://github.com/KohaSuomi/Koha/issues/2293) -tiketin korjausta outi-testillä ja totesimme sen toimivan Merkitsimme tiketin vietäväksi tuotantoon viikolla 19.
* Lisäsin vappu-tervehdyksen Koha-Suomen henkilökunnalta jokaisen kimpan uutisiin.
* Valmistelin Kirjastopäivillä jaettavia pinssejä.
* Lisäsin raporttikirjastoon [Raportti, joka hakee tietueet, joissa 008:ssa on kielikoodina swe ja 040b on tyhjä #2286](https://github.com/KohaSuomi/Koha/issues/2286) -tiketin raportin.
* Etsin tikettiin [Koha antoi virheen 500, kun asiakkaalle koitti lainata toiselle asiakkaalle varatun/laiantun kirjan #2251](https://github.com/KohaSuomi/Koha/issues/2251) tietoja ja korjauksia Bugzillasta. Sieltä löytyi yksi bugitiketti, joka saattaisi liittyä ongelmaan.
* Tutkin tiketin [Turha toisto pois popparista, joka tulee kun varataan toisen kirjaston asiakkaalle #86](https://github.com/KohaSuomi/Koha-translations/issues/86) toistumis-ongelmaa, mutta totesin, että kunnollinen korjaus vaatisi alkuperäisen käännettävän tekstin muuttamista erilaiseksi. Käytännössä pystyn lisäämään yhden pisteen väliin, joka ei juurikaan ongelmaan auta.
* Tieteellisten kirjastojen Slackissa tuli pyyntö, voisiko joku Koha-Suomesta testata heidän korjaustaan tikettiin [SuspendHoldsIntranet have no effect](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=41227). Testasin korjausta sandboxissa ja sign offasin sen.
* Julkaisin [Uutiskirjeen 1/2026](https://github.com/KohaSuomi/Koha/discussions/2301)
* Testailin yhteisön tikettiä [Bug 42411 - "Place hold" displayed when not possible](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=42411) ja totesin, että se kyllä toimii, mutta eri tavalla kuin mitä sivulla jo tapahtuu nidevarausten osalta, kun niitä ei voi tehdä kun asiakkaalla on jo tietuetasoinen varaus. Kysyin, tarvisiko niiden toimia samalla tavalla.

#### Emmi
* [FloatRules-säännöt käyttäytyvät kummallisesti kun myös kellutusryhmä on käytössä ko. kirjastolla #2285](https://github.com/KohaSuomi/Koha/issues/2285): Kellutussääntöjen mukaan kellumattoman aineiston pyrkimistä sijaintikirjastoon yritettiin toisintaa kehittäjän omassa testiympäristössä siinä onnistumatta. OUTI:ssa tilanne saadaan kuitenkin toistumaan edelleen, luultavasti jokin asetus OUTI:ssa aiheuttaa nyt ongelmia. Testataan vielä lisää.
* [Lastu: Hollolan Finvoice-laskutuksen käyttöönotto #2274](https://github.com/KohaSuomi/Koha/issues/2274): 30.4. pidetyssä palaverissa testattiin yhteyden muodostamista uudestaan, yhteys saatiin toimimaan nyt oikein. Ratkaistavaksi jäi vielä tekijätiedottomien tietueiden näkyminen laskulla. Tuotantoon siirtyminen tehdään 29.5.
* [Tilauksen peruutus ei varoita että niteet poistetaan #2050](https://github.com/KohaSuomi/Koha/issues/2050): Yhteisöön tehty ehdotus, jossa tilauksen peruutuksen yhteydessä kerrotaan selvästi, että tilaukseen liityvät niteet poistetaan. Tätä ei kuitenkaan tuoda meille sellaisenaan, vaan käytetään korjauksena erilistä CSS-rimpsua siihen asti kunnes korjaus on julkaistu yhteisössä ja se tulee meille versionvaihdossa. Kyseessä on koodillisesti pieni korjaus ja tällaisten pienten korjausten kertyminen kasvattaa meilä käytössä olevien kehityshaarojen määrää yllättävän nopeasti. Yritetään siis välttää tätä tilanneta vaihtoehtoisilla korjauksilla.
* FinnaMaterialTypes-ajot koskemaan myös jo poistettuja tietueita: Kimppoihin on aikoinaan jätetty ajamatta Finnan aineistolajit poistettuihin tietueisiin. Sekä finnamaterials.pl että finnamaterial-to-itemtype.pl ajoihin on lisätty deleted-vipu ja sen toimintaa on testataan Vaskissa. Jos ajot onnistuvat kuten pitääkin, tehdään ajot tuotantoihin.
* Palvelinten siivous jatkui, vanhentuneita tiedostoja poistettiin kokonaan.
* Kehityshaaralistan siivous; kehityshaarojen nimiä on vaihdettu vastaamaan niiden nykysiä nimiä, uudessa versiossa toiseen kehityshaaraan yhdistetyt haarat on siirretty listalta pois, yhteisöstä tulleiden ominaisuuksien tietoja päivitetty
* Uutiskirjeeseen lisätty kuvaus tämän vuoden versionvaihdosta.
* Pääkäyttäjien viikkopalaveri 28.9.2026
* Yhteisöpalaveri 29.4.2026

#### Pasi
* Yhteisöversion asennus omalle koneelle, yhteisöbugien testausta
* XSLT: yhtenäistetyn nimekkeen näkymiseen hakutuloslistalla https://github.com/KohaSuomi/Koha/issues/2289
* 740-kenttä näkyviin Kuvaukset-välilehdelle https://github.com/KohaSuomi/Koha/issues/2284
* Signumien korjaukseen ohjelmanpätkää, jatkuu https://github.com/KohaSuomi/Koha/issues/2201
* Sanasto kyseli Vaskin KIPAsta, ei lopulta aiheuttanut mitään koska sen tilastot menevät jo sanastolle


## Viikko 18
Aika: Ma 27.4.2026<br />
Läsnä: Anneli, Pasi, Johanna, Ari, Emmi, Lari, Kodo

### Vastuuttomat tiketit

* [kaikki tiketit](https://github.com/issues?q=is%3Aopen+is%3Aissue+owner%3AKohaSuomi+archived%3Afalse+sort%3Aupdated-desc+no%3Aassignee+-repo%3AKohaSuomi%2FBugiton+-repo%3AKohaSuomi%2FFinna-kehitysehdotukset)

### Muut asiat

* [Viikon 18 päivitys](https://github.com/orgs/KohaSuomi/projects/4/views/11) ([Päivitystiedote](https://github.com/KohaSuomi/Koha/discussions/2291))
* Versionvaihto:
  * palautteet pääkäyttäjiltä, nämä voisi olla hyvä käydä porukalla läpi jossain vaiheessa ja katsoa miten prosessia voisi jatkossa parantaa/muuttaa
    * jokainen voi tutustua palautteeseen omalla ajallaan, katsotaan yhdessä tarkemmin läpi, kun seuravaan versionvaihdon aikataulu tarkentuu
  * seuraavan versionvaihdon aikataulua voitasiin alkaa jo suunnitella
    * asiantuntijaryhmälle annettu tehtäväksi kysyä toiveita ajankohdasta
  * [versionvaihto-projektissa](https://github.com/orgs/KohaSuomi/projects/6/views/1) vielä 23 tikettiä, mitä niille tehdään?
    * jokainen käy omat tikettinsä läpi ja sulkee suljettavissa olevat
    * katsotaan tilannetta uudestaan ensi viikolla
* Testien uudelleenluonnin ajankohta?
  * Testien uudelleenluontia ei tehdä nyt keväällä, koska testeillä on menossa KaTi-testejä.
* Smartum-eduissa lyhyt käyttökatko 27.–29.4.2026. Siirtymä Epassiin.
  
### Viikolla 17 tehty

#### Lari

  Tiketit

  * [Toimiiko tilin vanhentumisilmoitusten pakottaminen?](https://github.com/KohaSuomi/Koha/issues/2228) https://github.com/KohaSuomi/Koha/issues/2228

    [22.4.] Eilisessä testissä todettiin, että jos kimpassa on pakotettuna vanhenemisilmoitukset tietyille asiakastyypeille, heille yritetään lähettää ilmoitus "Ensisijainen yhteydenottotapa"-asetuksen valinnan mukaisesti ja jos se ei onnistu, printtiviestinä (jonka voi estää jättämällä printtiviestipohjan tyhjäksi).  Päätettiin näin kehittäjäpalaverissa 22.4.: Kimppoihin, joissa asiakastilin vanhenemisilmoitus on pakotettu, otetaan asiakkaan lisäys/muokkauskaavakkeelle esiin "Ensisijainen yhteydenottotapa" -valinta. Pluginiin https://github.com/KohaSuomi/koha-plugin-intranetjs-set-defaults (IntranetUserJS: Set defaults for Koha fields and checkboxes) lisätään Ensisijainen yhteydenottotapa-oletusarvon pakottaminen emailiksi.

    [23.4.] Testeille on viety Ensisijaisen yhteydenottotapa-asetuksen oletusvalinta pluginiin IntranetUserJS: Set defaults for Koha fields and checkboxes.
    
    [23.4.] Lisäsin vielä elementin piilotuksen lisävaihtoehdoksi. Oman testini mukaan asiakkaan muokkauksessa/uuden asiakkaan luonnissa tuo pakotettu yhteydenottotapavalinta 'email' menee kantaan.

  * [SIP-sanoma 15 aiheuttaa AFError with transaction drop_hold: -virheen, kun varausta yrittää peruuttaa (sanomassa 15-)](https://github.com/KohaSuomi/Koha/issues/2264) https://github.com/KohaSuomi/Koha/issues/2264

    [22.4.] Tietuetason varausten perumiselle lisätty koodia ksdev/ks-0292-on-0043-bug-41672-use-search-instead-of-find -branchiin commitissa https://github.com/KohaSuomi/Koha-25x/commit/98cf8dfe9dfc350dd16537c1833181d89c51a1f6  Muutos on testattavissa testeillä. OUTIn testin SIP-palvelin on käynnistetty uusiksi.

    [23.4.] Testattiin toteutusta outi-testillä ja useammat saman tietueen varaukset aiheuttivat ongelmia, kun kaikki peruuntuivat. Nyt koodia on muutettu niin, että käsitellään vain yksi nidevaraus per sanoma ja jos nidevarausta nidenumerolle ei löydy, kokeillaan perua yksi tietuetason varaus lähetetyn nidenumeron perusteella.  Muutos viety testeille ja outin sip-palvelin on käynnistetty uudelleen.

  * [Kyyti-Finnassa asiakkaiden viestiasetuksia ei voi muuttaa](https://github.com/KohaSuomi/Koha/issues/2277) https://github.com/KohaSuomi/Koha/issues/2277
    [22.4.] Lisään tuotantoon tuon email-vaihtoehdon, kuten muissa tuotantokimpoissa.

    [22.4.] Ajettu:  MariaDB [kyytiprod]> insert into message_transports (message_attribute_id, message_transport_type, is_digest, letter_module, letter_code)     -> values (10, 'email', 0, 'circulation', 'HOLD_REMINDER'); Query OK, 1 row affected (0.004 sec) 

  * [cancellation_reason-sarake mukaan varausten vanhenemisajoon](https://github.com/KohaSuomi/Koha/issues/2238) https://github.com/KohaSuomi/Koha/issues/2238
    [23.4.] Liittyy tikettin https://github.com/KohaSuomi/Koha-25x/issues/132.

    [23.4.] Koodin perusteella yhteisön cancel_expired_holds.pl:ää pitäisi ajaa vivun kanssa. ./cancel_expired_holds.pl --reason="EXPIRED" jotta tuo tieto välittyisi.  Voin muuttaa meidän omaan expire-holds.pl cron-ajoon tuon EXPIRED:in ja ajaa sen. Siinä on valmiiksi tuki tuon syyn välittämiseen. Voisiko joku laittaa varauksen vanhenemaan, niin voidaan testata testillä miten käy.

    [24.4.] Tutkimuksissani ei paljastunut syytä sille, miksi EXPIRED-tietoa ei enää kirjaudu old_reserves-tauluun, mutta selvitimme miten sen saa taas kirjattua. Cron-ajastuksessa pitää käyttää syntaksia --reason EXPIRED (ilman quoteja), joka toimi testeillä crontabista ajettuna. Lisätään tämä vipu croneihin ensi viikon päivityksen yhteydessä. Huomiona sellainen, että maksuriviin kirjautuu cron-muutoksen jälkeen myös tämä EXPIRED-tieto niteen titlen lisäksi. Tämä koodimuutos pitää poistaa, sillä sitä pidettiin tarpeettomana ja on vain jäänyt koodiin roikkumaan (https://github.com/KohaSuomi/Koha-25x/commit/fc49229284460155b2b519952839adf4767c6947).

Kommitit

  * KohaSuomi/Koha-25x
    * `98cf8df` [22.4.] KOHA-2264 Handle bib level hold cancellations with SIP
    * `a8a252a` [23.4.] KOHA-2264 cancel one hold per command, check item level holds first SIP

#### Kodo

* [Koha#2271 Cleanup-database tarvekartoitus](https://github.com/KohaSuomi/Koha/issues/2271);
Tarvitaan kartoitus yhteisö-Kohan cleanup_database.pl-skriptin käyttöönotosta: mitä osia kannattaa ottaa käyttöön, ja voisiko sillä korvata joitakin Koha-Suomi-spesifejä siivousajoja. Liittyy mm. palautusilmoitusten automaattiseen siivoukseen [#2270](https://github.com/KohaSuomi/Koha/issues/2270) (CleanUpDatabaseReturnClaims → cleanup_database.pl-cron) sekä vanhentuneiden väliaikaisten rajoitteiden siivoukseen [#2130](https://github.com/KohaSuomi/Koha/issues/2130) (vanhat rajoiteviestit/expired restrictions).
* [Koha#2270 CleanUpDatabaseReturnClaims-järjestelmäasetukseen liittyvä cleanup_database.pl-cron](https://github.com/KohaSuomi/Koha/issues/2270);
Siivouscroni (cleanup_database.pl) tarvitaan resolved return claimien automaattiseen poistoon. Liitetty samaan kokonaisuuteen kuin vanhentuneiden rajoitteiden siivous (#2130).
* [Koha#2130 Vanhat väliaikaisten rajoitteiden viestit tulevat näkyviin uuden rajoitteen yhteydessä](https://github.com/KohaSuomi/Koha/issues/2130);
Ennen lopullista päätöstä vanhentuneiden rajoitteiden siivouksesta katsotaan #2271:n (cleanup_database tarvekartoitus) yhteydessä mitä tehdään ja millä siivousajolla.
* [Koha#2253 Jaetun kuvailutietovarannon muodostaminen testeille](https://github.com/KohaSuomi/Koha/issues/2253);
Siili-test ja Helle-test saatu jakamaan kuvailutietueet (TäTi-test jakavana kantana), mutta mäppäykset menivät sekaisin (biblionumber-id:t biblioitems/biblio_metadata) toistaiseksi tuntemattomasta syystä → otetaan yhdistely uusiksi. Osakohteiden emolinkit (MARC) pitää myös kirjoittaa uusiksi ennen vientiä kantaan, eli vaatii lisäkoodia eikä valmistu heti.
* [Koha#1903 Helle, Porvoo: Envisionwaren varausjärjestelmän Cloud 9 käyttöönotto](https://github.com/KohaSuomi/Koha/issues/1903);
Interleaf ilmoitti olevansa valmis tuotantoon ja pyysi tunnuksia, mutta kimppojen tunnukset kuuluvat pääkäyttäjille. Varmistettu toimittajalta mitä rajapintaa (borrowers/status vs sipmessages) integraatio oikeasti käyttää, koska viestintä oli ristiriitaista ja tekninen yhteyshenkilö lomalla.
* [Koha#1829 EDItX RSA1 avainten vaihto](https://github.com/KohaSuomi/Koha/issues/1829);
KIPA ei ole vastannut avainten toimittamisesta / vaihdon etenemisestä.
* [koha-suomi-utility#111 Käyttäjätunnusten automaattihallinnan parannukset](https://github.com/KohaSuomi/koha-suomi-utility/issues/111);
Asiantuntijaryhmässä tehtiin tarvittavat päätökset automaattihallinnan parametroinnista jatkossa.
* [koha-suomi-utility#120 Tietoturvaharjoitus 20.4.2026](https://github.com/KohaSuomi/koha-suomi-utility/issues/120);
Osallistuttu Koha-Suomen henkilökunnalle järjestettyyn tietoturvaharjoitukseen, jossa käsiteltiin neljää tietoturvaan ja tietosuojaan liittyvää pohdittavaa tapausta.
* [koha-suomi-utility#121 Tieran DVV/liityntäpalvelin](https://github.com/KohaSuomi/koha-suomi-utility/issues/121);
Tieran kanssa pidetty DVV-liityntäpalvelinpalaveri. Liityntäpalvelin ei ole enää pakollinen VTJ-yhteyksissä 2026 alusta, joka yksinkertaistaa integraatiota. Tiera voi tarjota tarvittaessa vaihtoehtoista (yksinkertaisempaa) API:a. Seuraavaksi selvitettävä käytön (kimpan/kunta) luvitus ja käytännön hallinnointi, koska yli 100 erillisen luvan ylläpito ei ole realistista → DVV:n kanssa jatkoselvitys.
* Läsnä asiantuntijaryhmän kokouksessa 23.4.2026.

#### Johanna
* [Add json and csv export](https://github.com/KohaSuomi/koha-suomi-utility/commit/3b64a80b38624345e0c92f070c81b27b97226e66) (master)
* [Merge branch 'master' of https://github.com/KohaSuomi/koha-suomi-utility](https://github.com/KohaSuomi/koha-suomi-utility/commit/44c813733e5fdc5ac6f64f301d114c7940e2d4da) (master)
* [Add more information about spike user](https://github.com/KohaSuomi/koha-suomi-utility/commit/d9c72ba71895f18139f8ee21d37cf5961cdb5dac) (master)
* [Modify file permissions](https://github.com/KohaSuomi/koha-suomi-utility/commit/92676cd65e9bbcb573a2db5a02247749b1923acc) (master)
* [Create inspect_action_log_spike.pl](https://github.com/KohaSuomi/koha-suomi-utility/commit/c74eb16367fcc4456e6709ad6ba043bea66232a7) (master)
* [Add information for summary](https://github.com/KohaSuomi/koha-suomi-utility/commit/d7f233e263c33baba11322cd65d72f4fd07de5a1) (master)
* [Add limit to rows](https://github.com/KohaSuomi/koha-suomi-utility/commit/40dea643d88623a93d711f07ea4b4eddf03b70c5) (master)
* [Filter user from results](https://github.com/KohaSuomi/koha-suomi-utility/commit/20d3cc3367fd4874e52807133b959f8bb70ec09d) (master)
* [Fix output formatting](https://github.com/KohaSuomi/koha-suomi-utility/commit/999991c9789cdad90764275617060ce87fed0cf2) (master)
* [Add fallback for data print](https://github.com/KohaSuomi/koha-suomi-utility/commit/5df5076e1a34f4e2c5770cb65d50fa6caede75c3) (master)
* [Add fixes to audit script and Finnish readme](https://github.com/KohaSuomi/koha-suomi-utility/commit/5b1b053f7128859c317098a7072c4c89aecf87ea) (master)
* [Create audit scripts and readme](https://github.com/KohaSuomi/koha-suomi-utility/commit/fdb41aaeef74744287e18c83bb903e9f03a2f78c) (master)
* [Merge branch 'master' of https://github.com/KohaSuomi/koha-suomi-utility](https://github.com/KohaSuomi/koha-suomi-utility/commit/fc5be60d491f2b25e9fbe77d57cbbb8dab2c6595) (master)
* [Cleaner summary](https://github.com/KohaSuomi/kohasuomi.github.io/commit/3b8109cd2da1668656a7720aea0a610687c00bf2) (master)
* [Merge branch 'master' of https://github.com/KohaSuomi/kohasuomi.github.io](https://github.com/KohaSuomi/kohasuomi.github.io/commit/8f64be6a58743da8ec6a1bcec0343903c010c483) (master)
* [Fix summary](https://github.com/KohaSuomi/kohasuomi.github.io/commit/6af67f6888ccb45e60fa05fe2f1dc9a270864a73) (master)
* [Update workflow schedule and remove dry run](https://github.com/KohaSuomi/kohasuomi.github.io/commit/4790307f91a585a49da2dbc10be7b1a55217411d) (master)
* [Add final week 16 summary](https://github.com/KohaSuomi/kohasuomi.github.io/commit/e34df4bf8020a7e3c5598681dcd9f6b2a2043f18) (master)
* [KohaSuomi/Koha - Luvitetut tekstiviestien lähettäjänimet palvelimelle](https://github.com/KohaSuomi/Koha/issues/2262);
Vastuutettu: johannaraisa.
Kommentti: Mites Kirkes ja Helle?
* [KohaSuomi/Koha - Vaski: Varissuon noutohyllyjen siirto tuotantoon 21.4.2026](https://github.com/KohaSuomi/Koha/issues/2266);
Vastuutettu: johannaraisa.
Kommentti: Nämä on nyt kopioitu tuotantoon.
* [KohaSuomi/Koha - MARC-virheraporttien linkit antavat "Error 404" OUTIssa ja TäTissä](https://github.com/KohaSuomi/Koha/issues/2269);
* [KohaSuomi/Koha - Vaski: IntranetUserJS päivitys](https://github.com/KohaSuomi/Koha/issues/2278);
Vastuutettu: johannaraisa.
* [KohaSuomi/Koha - Varauksen kuljetustilan peruuttaminen jättää nidekuljetuksen voimaan](https://github.com/KohaSuomi/Koha/issues/672);
Kommentti: Voisikohan tämän hoitaa tietokantatriggerillä? Esim.
* [KohaSuomi/koha-suomi-utility - Automaatio Githubin tikettien sulkemiseen](https://github.com/KohaSuomi/koha-suomi-utility/issues/118);
Vastuutettu: johannaraisa.
Kommentti: Muutin cronin ajo aikaa, nyt se tehdään maanantaisin klo 6. Lisäksi dry_run on nyt vain valinnainen manuaalisessa ajossa, joten ensi maanantaina tiketit sulkeutuu, jos niitä löytyy.
* [KohaSuomi/koha-suomi-utility - Tietoturvaharjoitus 20.4.2026](https://github.com/KohaSuomi/koha-suomi-utility/issues/120);
Tiketti avattu.
Vastuutettu: paxed, johannaraisa, CodoDerDritte, lmstrand, AnneliO, emta001.
* [KohaSuomi/koha-suomi-utility - Elasticsearch tietokontanodeille](https://github.com/KohaSuomi/koha-suomi-utility/issues/124);
Tiketti avattu.
Vastuutettu: johannaraisa, CodoDerDritte.
* [KohaSuomi/koha-suomi-utility - Toimitalokien seuranta](https://github.com/KohaSuomi/koha-suomi-utility/issues/88);
Vastuutettu: johannaraisa, CodoDerDritte, emta001.
Kommentti: Tämä pyörii nyt jokaisessa ympäristössä.

#### Anneli
* Jatkoin Saarenkylän kirjaston poistumattomien vanhentuneiden varausten tutkimista ja testasin, miten käy, jos poistan kirjaston eräpäiväkalenterista kesken noutoajan sille ajalle sijoittuvan kiinniolopäivän ja palautan niteen uudelleen. Varauksen viimeinen noutopäivä siirtyi päivää aiemmaksi. [Lappi: Vanhentuneet varaukset eivät vanhentuneet #2263](https://github.com/KohaSuomi/Koha/issues/2263)
* Vaarassa ihmeteltiin, kun Kohan uutisiin lisätessä Finna-Koha-kirjanmerkin js-koodi katoaa. Kerroin, että se on tarkoituksella niin tietoturvasyistä.
* Siivosin Githubista Koha-Suomen organisaation jäsenistä ulkopuolisiksi yhteistyökumppaneiksi sellaisia henkilöitä, jotka eivät enää toimineet missään kimpassa pääkäyttäjänä.
* Tietoturvaharjoitus maanantaina.
* Tein tiistaina viikon päivityksestä tiedotteen, kun se unohtui tehdä maanantaina.
* Julkaisin kyselyn, jossa haettiin vapaaehtoisia Kirjastopäiville Koha-Suomen messuständille.
* Matrixissa tuli kysely, jossa ihmeteltiin, miten nide voi olla yhtäaikaa noudettavana ja kuljetettavana. Koitin kyselyllä hakea sellaisia, mutta en vielä onnistunut.
* Kyytin [hyllyvarausraportilla](https://github.com/KohaSuomi/Koha/issues/2276) olevan ääkkösongelman testailua. Suodatus ei toimi kokoelmissa, jos kokoelman tunnuksessa on ääkkösiä.
* Hellestä kyseltiin, miten asiakkaan muokkausnäytöltä saa yläreunasta pois turhat Vaihtoehtoinen osoite ja Vaihtoehtoinen yhteystieto -linkit. Ne tulevat järjestelmäasetuksta CollapseFieldsPatronAddForm, joten neuvoin tyhjentämään kyseisen asetuksen.
* Pidimme tiistaina Heikkisen Antin kanssa Kuvailukoulutus 1/2026:n, jossa käytiin läpi kuvailutietueiden muokkausta eräajona ja muokkauspohjia. Osallistujia oli 40 ympäri Suomen ja monelta eri kirjastosektorilta. Koulutuksen tallenne on katsottavissa Koha-Suomen Youtube-kanavalla.
* Monenlaista tikettien ylläpitoa ja huoltoa.
* Keskiviikkona oli taas ruotsin käännöksiin liittyvä palaveri. Saimme valmiiksi messages-js.po-tiedoston ja siirryimme messages.po-tiedostoon. Siellä oli kuitenkin vastassa paljon UNIMARCiin liittyviä käännöksiä, jotka pitänee hypätä jotenkin yli. Käännöksiä jatketaan taas viikolla 18.
* Kävimme matrixissa keskustelua versionvaihdosta ja Emmi kirjaili ylös palautekyselyn ja omien pohdintojemme pohjalta, mitä jatkossa kannattaisi seuraavassa versionvaihdossa huomioida ja parantaa.
* [Siili-testin ylimääräisistä tietuenäyttöjen mukautuksista tiketti](https://github.com/KohaSuomi/Koha/issues/2279)
* Päivitin utility-tietovarantoon koulutustilastot ajantasalle
* Torstaina oli asiantuntijaryhmän kokous. Julkaisin kokousmuistion perjantaina 24.4.42026.
* Testailimme Larin kanssa ongelmaa, että [old_reserves-taulun cancellation_reason-sarakkeeseen ei enää kirjaudu tieto EXPIRED](https://github.com/KohaSuomi/Koha/issues/2238). Tieto on alkanut kirjautumaan 17.12.2024, kun vanhentumisajoon lisättiin ominaisuus, joka lisää niteelle notforloan-arvon. Se on lakannut kirjautumasta viimeisimmässä versionvaihdossa. Perimmäistä syytä, miksi se ei enää kirjaudu ei löytynyt, mutta löytyi tapa, jolla sen saa taas kirjautumaan. Muutos saadaan tuotantoon viikon 18 päivityksessä.
* Taskulan Lari Hypernovasta viesti, että hän oli innoittunut meidän kuvailukoulutuksen katsottuaan tietueiden erämuokkaukseen tuen kiinteämittaisten kenttien yksittäisten [merkkipaikkojen muokkaamiselle](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=28915). Testasin muutosta sandboxissa ja se toimi hienosti muuten, mutta sillä pystyi muokkaamaan vain merkkipaikkoja, jotka olivat yhden merkin pituisia (0-9). Merkkipaikkoja voi olla ainakin 40 saakka. Viestittelin Larille ongelmasta ja kirjasin sen myös tikettiin, koska se oli jo ehditty sign offaamaan toisen henkilön toimesta.
* Lisäsin Järjestelmäasetukset-ohjesivulle tiedon [RunTestCronjobs](https://koha-suomi.fi/dokumentaatio/jarjestelmaasetukset/#runtestcronjobs)-paikallisesta järjestelmäasetuksesta.
* [Tein tiketin Ajastetut ajot -sivun päivityksestä](https://github.com/KohaSuomi/Koha/issues/2283)
* Tein Heikkisen Antin pyynnöstä [raportin](https://github.com/KohaSuomi/Koha/issues/2286), joka hakee tietueet, joissa 008:ssa on kielenä swe, 040b on tyhjä ja 336a=text

#### Emmi
* [Bug 30328 - Add ability to generate barcode with library specific prefix](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=30328): Meillä käytössä olevaa viivakoodin generointia yritetään saada tuotantoon. Tällä viikolla muutokset piti korjata niin, että ne toimivat yhteisön nykyisen main-kehityshaaran kanssa. Tiketti on nyt edennyt Signed off-tilaan (tosin näitä on vasta yksi), yhteisöltä tuli myös pyyntö korjata väärä termi asetuksen kuvauksesta. Termi muutettu.
* [Niteiden muokkaus eräajona - sarakkeiden piilotus toimii väärin](https://github.com/KohaSuomi/Koha/issues/2254): Niteiden erämuokkaus sarakkeen piilotus piilotti sarakkeen viereisen sarakkeen. Yhteisöstä löytyi tähän korjaus, joka on tuotu testattavaksi testeille.
* [Niteiden erämuokkaus: Kaikkien sarakkeiden piilotus toimii väärin](https://github.com/KohaSuomi/Koha/issues/2275): Niteiden erämuokkauksessa sekä eräpoistossa on ollut aiemmassa versiossa ongelmana, etteivät toiminnot "Näytä kaikki sarakkeet" ja "Piilota kaikki sarakkeet" eivät toimi oikein. Piilotukset on toteutettu toimimaan rinnakain, jos toisessa työkalussa tekee piilotuksen, sama asetus toimii myös toisessa työkalussa. Joissain tapauksissa piilotus ei olekaan toiminut toisessa työkalussa, vaikka siellä olisikin valittuna "Piilota kaikki sarakkeet". Nykyisessä versiossa tämä kuitenkin vaikuttaisi toimivan suht hyvin, ainut ongelma jonka havaitsin oli, että käytössä on näennäisesti väärä valinta (sarakkeet näkyvät kuten pitääkin, mutta "Piilota kaikki sarakkeet" on valittu). Tähän tuskin tarvitsee tehdä uusia korjauksia, parannusta tähän saatanee kun työkaluissa siirrytään joskus käyttämään datatablesia.
* [Lastu: Hollolan Finvoice-laskutuksen käyttöönotto](https://github.com/KohaSuomi/Koha/issues/2274): Hollolaan otetaan käyttöön Finvoice-laskutus, jota on valmisteltu toimittamalla testilaskuja Raindancelle. Lähetystä yritettiin testata 22.4. järjestetyssä palaverissa, mutta sekaannuksista johtuen yhteyttä ei saatu toimimaan. Uusi palaveri on sovittu 30.4. jolloin yhteyden muodostusta yritetään uudestaan ja tarkistetaan, että laskut muodostuvat oikein Raindancen päässä.
* [Kausijulkaisun vastaanotossa jo olemassa oleva viivakoodi johtaa Internal server error -virheeseen](https://github.com/KohaSuomi/Koha/issues/1807): Lastussa havaittiin, että jos kausijulkaisun nidettä muokatessa niteelle syötetään jo olemassa oleva viivakoodi, Koha kaatuu 500 virheeseen. Jos saman tekee nidettä lisätessä, näytetään keltainen virheilmotus, jossa lukee "Virhe: Viivakoodi ei ole yksilöivä serialseq 2025 : 1". Sama toistuu yhteisön toteutuksessa. Kehotettu tekemään yhteisöön tiketti, jotta sinne voidaan viedä korjausehdotus.
* [Niteen kuljetustila ja kellutus](https://github.com/KohaSuomi/Koha/issues/973); Tämän yhteydessä huomattu, että kellutusryhmät ja kellutussäännöt eivät toimi yhdessä oikein ainakaan OUTIssa. Myös kuljetuksen muodostumisessa Hellessä oli ongelmia, niteet pyrkivät kotikirjaston sijaan sijaintikirjastoon. Tämä korjaantui kellutussääntöjä korjaamalla. OUTIn ongelmasta tehdään oma tiketti.
* Palvelimille ja tietokantoihin on tehty siivouksia ja turhia tiedostoja ja tietokantatauluja on poistettu.
* Lista Koha-Suomen kehityshaaroista on nyt siivottu. Listalta tiputettiin pois uudessa versiossa tarpeettomaksi todetut kehityshaarat. Vielä pitäisi käydä läpi nykyiset kehityshaarat ja tarkistaa onko ne jo lisätty yhteisön masteriin.
* Käyty läpi versionvaihdosta saatua palautetta ja suunniteltu sen pohjalta muutoksia seuraavia versionvaihtoja ajatellen. Näitä voisi käydä läpi jossain kohtaa isommalla porukalla.
* Uutiskirjeeseen on tarkoitus lisätä uutinen versionvaihdosta. Tämä on vielä työn alla.
* Tietoturvaharjoitus 20.4.2026
* Asiantuntijapalaveri 23.4.2026

#### Pasi
* Koha-yhteisöversion testiympäristön asennus omalle koneelle
* XSLT-bugi, yhteisöversiossakin, mutta liian hankala korjata: https://github.com/KohaSuomi/Koha/issues/2212
* OUTIn signummuutoksen valmistelua, Kassun kanssa
* Lumme signummuutoksen virheellisten signumien korjaamiseen ohjelmanpätkää: https://github.com/KohaSuomi/Koha/issues/2201
* Englanninkieliset välilehtien otsikot yhteisöbugi: https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=42370


## Viikko 17
Aika: Ma 20.4.2026<br />
Läsnä: Pasi, Johanna, Anneli, Emmi, Ari, Kodo, Lari

### Vastuuttomat tiketit
* [kaikki tiketit](https://github.com/issues?q=is%3Aopen+is%3Aissue+owner%3AKohaSuomi+archived%3Afalse+sort%3Aupdated-desc+no%3Aassignee+-repo%3AKohaSuomi%2FBugiton+-repo%3AKohaSuomi%2FFinna-kehitysehdotukset)

### Muut asiat
* Päivystysvuorot viikosta 18 alkaen
* [Viikon 17 päivitys](https://github.com/orgs/KohaSuomi/projects/4/views/11)
* [KohaCon26-ilmoittautuminen](https://kohacon26.bibliothek.kit.edu/registration/) auennut
* Tietoturvaharjoitus 20.4.2026

### Viikolla 16 tehty

#### Lari

  * Raporttien laadintaa/korjailua Lappiin ja Vaaraan
  * Lyngsoe-automaatin varauksen perumistoiminnon tutkimista.

  Tiketit

  * [Bug 39142 - Add debug permission to allow user to toggle JS and CSS customizations on/off](https://github.com/KohaSuomi/Bugiton/issues/57) https://github.com/KohaSuomi/Bugiton/issues/57
    [10.4.] Lisätty tuotantoon versionvaihdossa. Yhteisötiketin tila: Pushed to main for 26.05 Needs documenting.

  * [action_logs ja statistics taulujen pudotus seuraavien arkistointiajojen yhteydessä](https://github.com/KohaSuomi/koha-suomi-utility/issues/87) https://github.com/KohaSuomi/koha-suomi-utility/issues/87
    [15.4.] Action_logs- ja statistics-taulut pudotetaan aina ajon yhteydessä. Käytössä tuotannoissa.

  * [Itsepalvelulainaus: Asiakasnäkymään kirjautuminen ei pysy aktiivisena](https://github.com/KohaSuomi/Koha/issues/1764) https://github.com/KohaSuomi/Koha/issues/1764
    [15.4.] Suljen tiketin, sillä lisäongelmista ei ole raportoitu. Viimeisin muutos: https://github.com/KohaSuomi/Koha-25x/commit/cbd8a7499cc1a5e58efddae04aa40db28c6783c3 ks-0000-KohaSuomi-global-branchissa.

  * [Varauksen noutomuistutusilmoituksille sallittavat viestienvälitystavat](https://github.com/KohaSuomi/Koha/issues/2190) https://github.com/KohaSuomi/Koha/issues/2190
    [15.4.]  > [@lmstrand](https://github.com/lmstrand) Kyyti: varauksen noutomuistutuksen tilan selvittelyä: Testille on ajettu "takes_days"-arvo ykköseksi message_attributes-tauluun ja siksi "päivää ennen"-valinta näkyy. Viestiasetusten muutospyynnöt eivät kuulemma ole mennet läpi Kohaan tuotannossa, ennenkuin elementit on piilotettu Finnassa.

  * [Niteiden muokkaus eräajossa: Signum ei muodostu klikatessa kolmea pistettä.](https://github.com/KohaSuomi/Koha/issues/585) https://github.com/KohaSuomi/Koha/issues/585

    [17.4.] Outissa testillä käytetään loc_084a_mainheading_signum_builder.pl-pluginia, eikä siihen ole tehty tiketin 1759 https://github.com/KohaSuomi/Koha/issues/1759 yhteisen uuden signum_builder_ks.pl muutoksia, jonka takia uudet signumbuilderin ominaisuudet eivät toimineet Outissa.

  * [Finna-aineistotyyppi äänikirja myös Kohan aineistotyypiksi/MTYPE:ksi](https://github.com/KohaSuomi/Koha/issues/750) https://github.com/KohaSuomi/Koha/issues/750
    [16.4.] Sovittiin kehittäjäpalaverissa, että Lappi, Lumme ja Helle ajetaan tuotantoon korjausajot.

    [17.4.] Kaikkiin kimppoihin on suoritettu aineistotyyppien korjausajot.
    
  * [SIP-sanoma 15 aiheuttaa AFError with transaction drop_hold: -virheen, kun varausta yrittää peruuttaa (sanomassa 15-)](https://github.com/KohaSuomi/Koha/issues/2264) https://github.com/KohaSuomi/Koha/issues/2264
    [16.4.] Korjaus lisätty ksdev/ks-0043-K23-15-SIP2-branchiin ja viety testeille. OUTIn SIP-palvelin on käynnistetty uudelleen.

  Kommitit

  * KohaSuomi/Koha-25x
    * `345bd4e` [16.4.] Bug 39204: Added ability to cancel item-level holds via SIP

#### Anneli
* Maanantaina oli Kohan ruotsinkielisten tekstien käännöspalaveri, jossa käymme pienellä ryhmällä läpi puuttuvia ruotsinkielisiä käännöksiä.
* Tiistaina kävimme Heikkisen Antin kanssa läpi 21.4.2026 pidettävän [kuvailukoulutuksen](https://github.com/KohaSuomi/Koha/discussions/2171) materiaalin ja teimme lisäyksiä ja mietimme esimerkkejä koulutusta varten.
* Loin Vaskin Annille uuden sivupohjan Noutohylly-toiminnon käyttöönotto-ohjeita varten.
* Hellestä Kati huomasi, että jos tiedonhaun tuloksissa vaihtaa yläreunasta kirjautumiskirjastoa, tehdään haku uudelleen virheellisellä merkistökoodauksella. Esim. Rämö haetaan muodossa 'rÃ¤mÃ¶', jolloin hakutulos on väärä. Testasin tätä sandboxissa versiossa 25.11 ja ongelma toistui myös siellä, joten pyysin Katia tekemään tiketin suoraan yhteisön Bugzillaan.
* Katsoimme Pasin kanssa Tietuenäyttöjen mukautuksia varten tekoälyn avulla tekemiäni Template Toolkit -koodeja ja sovimme, että Pasi optimoi ne toimimaan paremmin. Sovimme, että testaan muutokset sen jälkeen.
* Keräsin asiantuntijaryhmän ensi viikon kokousta varten aiheet ja lähetin [alustavan esityslistan](https://koha-suomi.fi/asiantuntijaryhma2026#esityslista-42026) kokouksen osallistujille.
* Osallistuin keskiviikkona Koha-Suomen kuvailuryhmän kokoukseen, jonka muistio tulee jonkin ajan kuluttua luettavaksi myös Koha-Suomen verkkosivuille [Muistiot-osioon](https://koha-suomi.fi/kuvailuryhma2026).
  * Kokouksessa tuli esille, että TäTistä tietueita poimittaessa Z39.50-haulla "tippuu" toisinaan 942$c-kenttä ja kuvailija joutuu valitsemaan sen uudelleen. Testailin ongelmaa kokouksen jälkeen, enkä ensin saanut toistettua sitä. Lopulta se onnistui siten, että TäTissä olevalla tietueella oli 942$6-kentässä tietoja, mutta ei 942$c-kentässä. Meillä on Tietueiden yhdistämissäännöissä 942-kentälle sääntö "Suojaa poistamiselta", joka ei suojele kenttää tietojen päivittämiseltä toiseksi. Ongelmatapauksissa TäTissä olevat tiedot korvasivat paikalliset tiedot, jolloin se näytti siltä kuin 942$c-kenttä olisi pudonnut. Testailujen perusteella ehdotin Heikkisen Antille, että muuttaisimme yhdistämissäännöksi 942-kentälle ainakin toistaiseksi "Suojaa", jolloin paikalliskannassa oleva tieto säilyy aina, mutta ei synny tupla-942-kenttiä. Kirjasin ongelmasta [tiketin #2261](https://github.com/KohaSuomi/Koha/issues/2261) ja lisäsin sen pääkäyttäjien viikon 17 esityslistalle, koska käytännössä pääkäyttäjien pitää tämä muutos tehdä.
* Lisäsin aktiivisten branchien listalle pallerot brancheille ksdev/ks-0234-bug-G984-overdue-fines-branchcode ja ksdev/ks-0250-G1642-undelete-records, koska ne on päässyt mukaan versioon 26.05 ja pystymme luopumaan omista versiostamme kyseisissä toiminnoissa.
* Tutkin Lapissa Saarenkylän kirjastossa ilmennyttä ongelmaa, jossa näennäisti noudettavat varaukset eivät olleet vanhentuneet. Tarkempi tutkiminen osoitti kuitenkin, että ongelma liittyi jotenkin eri yhteyksissä näkyviin erilaisiin viimeiseen noutopäivään. Asiakkaan noutoilmoituksessa ja lokeilla oli viimeinen noutopäivä 16.4.2026, kun varauksen väliin laitettavassa infokuitissa oli viimeinen noutopäivä 14.4.2026. Virkailija oli palauttanut niteet uudelleen 15.4.2026, jolloin oli tulostunut uudelleen infokuitti päivämäärälle 14.4.2026. Tässä yhteydessä myös lokille kirjautui, että viimeinen noutopäivä muuttui 16.4.2026 -> 14.4.2026. Tein Lapin testille testivarauksen ja jatkan ihmettelyjä maanantaina. [Lappi: Vanhentuneet varaukset eivät vanhentuneet #2263](https://github.com/KohaSuomi/Koha/issues/2263)
* Kävin läpi tikettejä ja ehdottelin valmiisiin tiketin sulkemista. Osan suljin suoraan, koska niissä oli jo aiemmin tuloksetta ehdotettu sulkemista.
* Kävin läpi testattavana olevat tiketit ja testasin ne, jotka pystyin testaamaan.

#### Johanna

* [Merge branch 'master' of https://github.com/KohaSuomi/kohasuomi.github.io](https://github.com/KohaSuomi/kohasuomi.github.io/commit/66c676bc8c80bc30a5188e3dd6f6c133102f8438) (master)
* [Merge branch 'master' of https://github.com/KohaSuomi/kohasuomi.github.io](https://github.com/KohaSuomi/kohasuomi.github.io/commit/b79c8134682a5a2f8a5e041667cb2548042e67e8) (master)
* [Change cron schedule](https://github.com/KohaSuomi/kohasuomi.github.io/commit/d9da41e1432c05b1ec277615858b487615731660) (master)
* [Fix dry run and remove allowed branches](https://github.com/KohaSuomi/kohasuomi.github.io/commit/944f820b49038207af8dbcf0015809bb8140e35b) (master)
* [Add better logging](https://github.com/KohaSuomi/kohasuomi.github.io/commit/32f1028cf69578113e54ab26244155afd0a0a5c2) (master)
* [Add gh workflow](https://github.com/KohaSuomi/kohasuomi.github.io/commit/94611b28ddd98701053466fc1b8d38a572dcd81d) (master)
* [Fix missing token issue](https://github.com/KohaSuomi/koha-suomi-utility/commit/c9a62d8a91f7a06af5beccde6e82ac5625412522) (master)
* [Add configurable repos to workflow](https://github.com/KohaSuomi/koha-suomi-utility/commit/89b0a184d026f6aa67ee9ea19613cfc5c7c78481) (master)
* [Merge branch 'master' of https://github.com/KohaSuomi/koha-suomi-utility](https://github.com/KohaSuomi/koha-suomi-utility/commit/f1a44d5d82ea1a7a6eded1ac759bcd1613f2fd3b) (master)
* [Add Github Action workflow](https://github.com/KohaSuomi/koha-suomi-utility/commit/be5e73dd6561f4fefd5fd47f870e278c556875cc) (development, master)
* Bug 42395: Fix missing translations on load_patron_holds_table (Bug-42395)
* Bug 42343: Prevent holds JS error when no holds exist (Bug-42343)
* [Update week 16 summary](https://github.com/KohaSuomi/kohasuomi.github.io/commit/e768f3b59ce5a17a6a6ae90a9936efd01b4068b1) (master)
* squash this (Bug-41869)
* Bug 41869: Change place_holds permission to /holds POST and PATCH
* Bug 21004: (follow-up) remove unused modordernotes file (Bug-21004-community)
* Bug 21004: Use modal to add and edit notes on receiving orders/shipments page
* Bug 35722: (follow-up) fix parameters on catalogue detail page (Bug-35722)
* Bug 35722: Create item transfer REST api
* [Merge branch 'development' of https://github.com/KohaSuomi/koha-suomi-utility into development](https://github.com/KohaSuomi/koha-suomi-utility/commit/7c8f9519a8a7365ea50b92686ad0d3281134f8e4) (development, master)
* [Add local git changes to the summary](https://github.com/KohaSuomi/koha-suomi-utility/commit/353b76f4215bd65f9e33c971a16f1ca1d848c894) (development, master)
* Fix LocalHoldsPriotiyMaxHolds (ks25/ksdev/ks-0274-on-0243-KOHA-1563-prioritize-holds, ks25dev/ks-0274-on-0243-KOHA-1563-prioritize-holds)
* [Fix LocalHoldsPriotiyMaxHolds](https://github.com/KohaSuomi/Koha-25x/commit/65115d84b443baf8cef45fa09815367b71ff4ed6) (ksdev/ks-0274-on-0243-KOHA-1563-prioritize-holds)
* [Remove console.log](https://github.com/KohaSuomi/koha-plugin-visual-label-tool/commit/0d5df12418ad16bc3e677a5314077a15808b5b79) (ks25)
* [Update tests](https://github.com/KohaSuomi/koha-plugin-ceepos-integration/commit/b53e74a5a9dbbcf9e34158689e83ea5968cf6492) (master)
* [KohaSuomi/Koha - Uuden niteen tallennus antaa Internal server error](https://github.com/KohaSuomi/Koha/issues/1667);
Tiketti suljettu.
* [KohaSuomi/Koha - Varausten priorisointi: LocalHoldsPriority-järjestelmäasetukseen lisäys, että priorisoidaan vain x ensimmäisen varauksen osalta](https://github.com/KohaSuomi/Koha/issues/2028);
Vastuutettu: johannaraisa.
Kommentti: Tähän on tuotu korjaus testeile.  LocalHoldsPriorityMinItems ja LocalHoldsPriorityHoldsPerItemThreshold rikkoivat käsittelyn, neljä samaan paikkaan vaikuttavaa asetusta saattaa ylikirjoittaa toisensa.
* [KohaSuomi/Koha - Maksujen muodostus hidasta versionvaihdon jälkeen](https://github.com/KohaSuomi/Koha/issues/2233);
Kommentti: Tuossa fines.pl skriptissä on `-m --maxdays: how many days back of overdues to process` vipu. Mietin, että eikös se maksimimäärä maksuja (9€) tule vastaan n. 30 päivässä. Tarvitseeko edes katsella vanhempia myöhässä olevia kuin sen maksimimäärän? Tätä voisi ehkä kokeilla testillä tuolla vivulla. Siihen voi tietenkin laittaa isomman luvun kuin tuo 30, ehkä se mikä on määritelty laskutusrajaksi.
* [KohaSuomi/Koha - Niteiden muokkauksessa muokattava rivi ei pysy enää keltaisena tallennuksen jälkeen](https://github.com/KohaSuomi/Koha/issues/2252);
Vastuutettu: johannaraisa.
Kommentti: Tähän on yhteisössä korjaus, https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=41170
Kommentti: Ei ole vielä tuotu 25.05 versioon, pitää kysyä saisiko 25.05 versioonkin.
* [KohaSuomi/Koha - Luvitetut tekstiviestien lähettäjänimet palvelimelle](https://github.com/KohaSuomi/Koha/issues/2262);
Tiketti avattu.
Vastuutettu: johannaraisa.
* [KohaSuomi/Koha - Vaski: Varissuon noutohyllyjen siirto tuotantoon 21.4.2026](https://github.com/KohaSuomi/Koha/issues/2266);
Vastuutettu: johannaraisa.
* [KohaSuomi/Koha - Tietokannan tietojen siivousautomatiikkaa tietueille](https://github.com/KohaSuomi/Koha/issues/511);
Vastuutettu: johannaraisa.
Kommentti: Juuri katselin, että 26.3. tehdyt muutokset eivät ole tapahtuneet Vaskissa: https://www.kiwi.fi/spaces/Finto/pages/186484570/YSOn+muutokset
* [KohaSuomi/koha-suomi-utility - Automaatio Githubin tikettien sulkemiseen](https://github.com/KohaSuomi/koha-suomi-utility/issues/118);
Tiketti avattu.
Vastuutettu: johannaraisa.
Kommentti: kohasuomi.github.io reposta löytyy Github Action, joka käy läpi organisaation kaikki julkiset repot ja sulkee "Ratkaisu ehdotettu" tilaiset liian vanhat tiketit. https://github.com/KohaSuomi/kohasuomi.github.io/actions/workflows/close-stale-proposed-issues.yml


#### Pasi
* Kirkes: kaukolainamoduulin asetukset koha-conffiin, sekä testille että tuotantoon. https://github.com/KohaSuomi/Koha/issues/2260
* Perustiedot-näytön "Jatkaa julkaisua" (yms, kentät 78x) linkit. https://github.com/KohaSuomi/Koha/issues/532
* Signummuutos, Kirkes: lehtitilausten korjaus. https://github.com/KohaSuomi/Koha/issues/2043
* Signummuutos, Lumme: korjausajon kehittelyä. https://github.com/KohaSuomi/Koha/issues/2201
* Välilehtien nimet englanniksi:  https://github.com/KohaSuomi/Koha/issues/1965

#### Kodo
* [Koha#2253 Jaetun kuvailutietovarannon muodostaminen testeille](https://github.com/KohaSuomi/Koha/issues/2253);
Testikantojen bibliografinen data yhdistetty TäTi-testin biblio*\_k-tauluihin. Seuraavaksi temppisarakkeiden poisto, biblio-taulujen korvaus täti-testillä, kimppojen testien biblio-taulujen pudotus + näkymät testeille, testien niteiden, lainojen ja varausten päivittäminen mäppäystaulun perusteella, indeksointi.
* [Koha#2265 Vaara: Seutukirjaston toimittaja-asiakkuuksien yhdistäminen: fundit/budjetointi ja asiakasnumerot](https://github.com/KohaSuomi/Koha/issues/2265). Joensuun seutukirjastossa halutaan keskittää vastaanotto pääkirjastolle säilyttäen kuitenkin niteiden kotikirjastot. Ajatuksena on vähentää aineistontoimittajakohtaisia asiakkuuksia, jotta tilaukset yhdistyvät samoihin lähetyksiin ja laskuille. Yhtenä vaihtoehtona on, että kuntakohtaisia fundeja hallitaan Joensuun budjetin alla. Kohassa keskeistä on fundnumberin täsmääminen. Aineiston sijoitus määräytyy DeliverToLocation ja DestinationLocation tagien perusteella, joten varmistettava että muutoksen jälkeen EDItX-sanomissa tagit tulevat halutusti. Odottaa jatkotoimenpiteiden selkiytymistä.
* [Koha#2236 Ajastetut ajot testeillä](https://github.com/KohaSuomi/Koha/issues/2236); Huomio vaski-testin fines.pl -ajo kesti n. 10h. Linkitetty maksujen hidastumiseen (#2233) + tuotannon ajoaika tarkistettu, Vaski-tuotannon saman päivän maksuajo on kestänyt 25 minuuttia.
* [Koha#1829 EDItX RSA1 avainten vaihto](https://github.com/KohaSuomi/Koha/issues/1829); Muistutettu Kirjastopalvelua avaimen toimituksesta uudelleen. Tämä taitaa nyt olla viides kerta kun sieltä yritetään saada avainta.
* [koha-suomi-utility#115 BSD-nodejen käyttispäivitykset](https://github.com/KohaSuomi/koha-suomi-utility/issues/115);
Node-ongelma selvitetty; molemmille nodeille käyttispäivitykset, ja Tatu päivitetty FreeBSD 14.4:ään.
* [koha-suomi-utility#116 Patun RAID-kontrollerin firmware](https://github.com/KohaSuomi/koha-suomi-utility/issues/116);
Kartoitettu laitteisto/RAID-ohjain ja tarvittava firmware. Ohjeistettu operaattorille firmware-päivitys Lenovon UpdateXpressillä. Kysymyksessä voi myös olla laitevika, jolloin firmware-päivitys ei ratkaise ongelmaa. Siinä tapauksessa täytyy selvittää saadaanko varaosia ja onko korjaus järkevää.
* [koha-suomi-utility#117 Backup health check on hidastunut tiered backuppeihin siirtymisen jälkeen](https://github.com/KohaSuomi/koha-suomi-utility/issues/117); Datan keräämisen hidastuminen on aiheuttanut nodeille kirjautumiseen huomattavan viiveen. Korjattu lisäämällä välimuistitus. Raportointi rajattu pelkkiin virheisiin. Seurataan ja suljetaan myöhemmin.

## Viikko 16
Aika: Ma 13.4.2026<br />
Läsnä: Ari, Johanna, Anneli, Pasi, Kodo

### Vastuuttomat tiketit
* [kaikki tiketit](https://github.com/issues?q=is%3Aopen+is%3Aissue+owner%3AKohaSuomi+archived%3Afalse+sort%3Aupdated-desc+no%3Aassignee+-repo%3AKohaSuomi%2FBugiton+-repo%3AKohaSuomi%2FFinna-kehitysehdotukset)

### Muut asiat

* Viikon 16 päivitys

### Viikolla 15 tehty

#### Emmi
* [Varausten vienti raportilta erämuokkaukseen epäonnistuu isoilla määrillä](https://github.com/KohaSuomi/Koha/issues/1980)
Yhteisöstä löytyi korjaus, jolla raporteilta on mahdollista viedä 400 kappaletta varauksia varaustyökaluun. Korjaus tuotu testattavaksi testeille.
-> Tätä testattiin testeillä ja lopputulema oli, että tilanne on palannut takaisin versionvaihtoa edeltäneeseen tilanteeseen. Eli varauksia voi viedä 200 kappaletta, isommat määrät aiheuttavat joko Bad Gateway tai Request-URI Too Long virheen. Isompien määrien viemisen toimimaan saaminen vaatisi luultavasti isompaa remonttia Kohan datatables-elementtien ja holds endpointin toimintaan.
* [Vaski: IntranetUserJS päivitys](https://github.com/KohaSuomi/Koha/issues/2245); Päivitys tehty yhdessä Vaskin pääkäyttäjän kanssa.
* [Lastu: Laskut jääneet lähtemättä](https://github.com/KohaSuomi/Koha/issues/2250); Selvitetty onko laskutusajossa tapahtunut meidän päässämme virhettä. Selvisi, että laskut ovat lähteneet meiltä onnistuneesti, mutta ne ovat jääneet lähtemättä vastaanottavalta palvelimelta eteenpäin. Kehotettu olemaan yhtydessä vastaanottajaan. 
* [Tilauksen peruutus ei varoita että niteet poistetaan](https://github.com/KohaSuomi/Koha/issues/2050); Yhteisöön viety ehdotus, jossa tilauksen perumisen yhteydessä ilmoitetaan, että tilaukseen liittyvät niteet poistetaan. Tätä ei ole vielä tuotu meille testattavaksi, odotetaan yhteisön kommentteja asiasta.
* Edellisen yhteydessä huomattu, että tilauksen epäonnistunut poisto voi aiheuttaa tuplaid:n items- ja deleteditems-tauluhin. Havainto raportoitu yhteisöön tiketissä [Bug 42303](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=42303) - Duplicate itemnumber in items and deleteditems table when order cancel fails

#### Lari

  Tiketit

  * [Lappi: Listaus sip-palvelimelle yhteyden saavista automaateista](https://github.com/KohaSuomi/Koha/issues/2234) https://github.com/KohaSuomi/Koha/issues/2234
    [7.4.] Lähetin @LeenaKinnunen Matrixiin tämän päivän ja viime viikon ajalta lokeilta kerätyt tunnukset, joilta on tullut liikennettä.

  * [99-sanomien käsittely SIP-palvelimen ohi](https://github.com/KohaSuomi/Koha-25x/issues/192) https://github.com/KohaSuomi/Koha-25x/issues/192
    [8.4.] Rajapinnassa luotujen SIP-vastausten generoimisen jälkeen on nyt lisätty #remove carriage return/line feed from response ennen kuin muuttujat välitetään XML:n muodostajalle. Muutos testeillä testattavana.

  * [Varaukset-sivulle sivutus](https://github.com/KohaSuomi/Finna-kehitysehdotukset/issues/39) https://github.com/KohaSuomi/Finna-kehitysehdotukset/issues/39
    [9.4.] Koha tukee sivutusta ja api-kyselyjä voi muutenkin optimoida.  esim: GET /api/v1/patrons/123/holds?page=1&per_page=20  vastauksessa Headerinä kokonaismäärä: X-Total-Count: 105 X-Base-Total-Count: 105  Dataa voi myös yhdistellä kyselyjen optimoimiseksi: GET /api/v1/patrons/123/holds?per_page=-1 x-koha-embed: biblio,item,pickup_library. Laitoin Finna-kehittäjälle nämä optimointiehdotukset varausten hakemiseen Kohasta. 

  * [Maksujen muodostus hidasta versionvaihdon jälkeen](https://github.com/KohaSuomi/Koha/issues/2233) https://github.com/KohaSuomi/Koha/issues/2233
    [9.4.] Tiketti yhteisössä: https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=42297

  * [Bug 39142 - Add debug permission to allow user to toggle JS and CSS customizations on/off](https://github.com/KohaSuomi/Bugiton/issues/57) https://github.com/KohaSuomi/Bugiton/issues/57
    [10.4.] Lisätty tuotantoon versionvaihdossa. Yhteisötiketin tila: Pushed to main for 26.05 Needs documenting.

  * AI-työkalujen opiskelua
  * Vaarassa havaitun raporttiesimerkin toiminnan muutoksen tutkintaa. Pyydetty tekemään pääkäyttäjän kautta tiketti.

#### Kodo

* [Kuukausihuollossa tarvittavat päivitykset kaikille palvelinnodeille ja koha-kontainereihin.](https://github.com/KohaSuomi/Koha/discussions/2240) Huollon jälkeen havaittu DB2 muistikamman vioittuminen, josta syystä kaksi muistikampaa pois käytöstä tilasto/raporttipalvelimella.
* [INNODB buffer pool muutos tietokantapalvelimella](https://github.com/KohaSuomi/Koha/issues/2249);
INNODB buffer pool muutos DB2:lla vioittuneen muistikamman vuoksi. Tiketti jätetty odottaa-tilaan muistikamman vaihtoa ja asetuksen palauttamista varten. Seuraavaksi muistikamman vaihto kuukausihuollossa ja asetuksen palautus.
* [Muistioiden generointi ja muistioformaatti](https://github.com/KohaSuomi/Koha/issues/2246);
uuteen muistioformaattiin pyydetty kommentteja pääkäyttäjiltä Matrixissa; lisätty muistio-linkki ja todettu että uusi formaatti käytössä viikosta 14 alkaen. Lisätty muistiodokumentin alkuun huomautus että muistioiden laadinnassa voidaan jatkossa hyödyntää tekoälyä. Seuraavaksi kerätään palaute ja vakiinnutetaan formaatti sekä generointiskriptin-ajo.
* [Yli 20 merkkiset viivakoodit testeillä.](https://github.com/KohaSuomi/Koha/issues/2243);
ylipitkiä tunnuksia sisältävät niteet siirretty testeillä tauluun `items_overlong_barcodes` (määrät vaihtelevat, Vaskissa reilut 1000).
* [Sotuteekin lukituksen poisto](https://github.com/KohaSuomi/Koha/issues/2244); lukitus purettu ja tiketti suljettu.
* [Tilastoviiveen raportointi](https://github.com/KohaSuomi/Koha/issues/2148); todettu toimivaksi ja tiketti suljettu.
* [Tietokantadumppien jakaminen](https://github.com/KohaSuomi/Koha/issues/2081); tarkennettu tason 0 dumpin järjestys (dumpataan viimeisenä, palautetaan ensimmäisenä) ja todettu tuotantoon viedyksi ja toimivaksi; tiketti suljettu.
Seuraavaksi varmistusjärjestelmän ja palautusten dokumentointi, työn alla, mutta tiketöitävä.
* [Ajastetut ajot testeillä](https://github.com/KohaSuomi/Koha/issues/2236); RunTestCronjobs-järjestelmäasetus + testeille mukautetut crontabit otettu käyttöön kaikkien kimppojen testeissä. Ohjeistettu käyttö (Local Use → RunTestCronjobs). Commit [koha-suomi-utility commit 76eb038 (development)](https://github.com/KohaSuomi/koha-suomi-utility/commit/76eb0383978bda90012a28b23c30a4aad7b08b4f).
* [Maksujen muodostus hidasta versionvaihdon jälkeen](https://github.com/KohaSuomi/Koha/issues/2233);
kuvattu syyhypoteesi (uudet joinit/sarakkeet + kuorma puoliltaöin) ja luvattu tuotantotietokantoihin uusi indeksi laskennan nopeuttamiseksi. Paikallisia koodimuutoksia ei tehdä ja verkkokirjaston maksukatkon pidentämistä suositeltu.
Seuraavaksi indeksin lisäys tuotantoon ja vaikutuksen seuranta (maksujen laskennan kesto / kuorma). Lari avannut tiketin maksujen laskennan koodin tehostamisesta yhteisöön.
* [Vaski: Raporttien ajaminen Raportterin kautta epäonnistunut](https://github.com/KohaSuomi/Koha/issues/2232);
esitetty mahdolliseksi syyksi raporttipalvelimen muistiongelma tai muut yölliset “glitchit” (logrotaten jälkeinen starmanin uudelleenkäynnistys). INNODB buffer poolin muutos vakauttanee tilanteen kunnes palvelimen vioittunut muisti on korjattu.
Seuraavaksi seuranta muistikamman vaihdon jälkeen ja virheiden toistumisen tarkkailu.
* [Koha antoi virheen 500, kun asiakkaalle koitti lainata toiselle asiakkaalle varatun/laiantun kirjan](https://github.com/KohaSuomi/Koha/issues/2251); siirretty Koha-tietovarantoon.
Seuraavaksi vastuutus ja korjauksen suunnittelu Koha-tietovarannossa.
* [Niteiden muokkauksessa muokattava rivi ei pysy enää keltaisena tallennuksen jälkeen](https://github.com/KohaSuomi/Koha/issues/2252); siirretty Koha-tietovarantoon (versiopäivitys tehty).
Seuraavaksi vastuutus ja korjauksen suunnittelu Koha-tietovarannossa.
* [Kaukolainapyynnöt - asiakkaan nimen piilotus](https://github.com/KohaSuomi/Koha/issues/2255);
tiputettu “Tehtävä”-status pois. Seuraavaksi sovitaan toteutus ja vastuutus viikkopalaverissa.
* [Tunnusten automaattihallinnan parannukset](https://github.com/KohaSuomi/koha-suomi-utility/issues/111);
suunniteltu tietoturvaan liittyviä parannuksia käyttäjätunnusten automaattiseen käsittelyyyn.
Seuraavaksi tiketti käytetään asiantuntijaryhmässä, jossa päätetään parametroinnista. Sen jälkeen muutoksen toteutus.
* [Testien lokirotaation service-check](https://github.com/KohaSuomi/koha-suomi-utility/issues/112);
poistettu käytöstä ja tiketti suljettu.
* [Cronjobtriggerit](https://github.com/KohaSuomi/koha-suomi-utility/issues/113);
Cronjobtriggerien yhdistämisen suunnittelu ja toimita triggerin kanssa jatkossa.
Seuraavaksi triggerien yhdistäminen ja testien TRIGGER-muuttujien päivitys. Samalla korjataan myös utility#103.
* [Hostkey sähköpostihälyjen poistaminen käytöstä](https://github.com/KohaSuomi/koha-suomi-utility/issues/114);
hostkey-hälytykset poistettu käytöstä (valtaosin epäajantaisia ja tarpeettomia) ja vanhat hälyt siivottu admin-laatikosta; tiketti suljettu.
* [zebradb-konfigeissa roikkuu viittauksia jaettuun /home/koha/koha-dev:iin](https://github.com/KohaSuomi/koha-suomi-utility/issues/108); viittaukset vaihdettava vielä nexteille; linkitetty next-roolin päivitykseen.
Seuraavaksi vaihto nexteille ja varmistus ettei /home/koha/koha-dev -riippuvuuksia jää.
* [/home/koha hakemistossa perl5 modulihakemisto](https://github.com/KohaSuomi/koha-suomi-utility/issues/109);
OAI-testauksessa testeillä virhe `Can't call method "processing_instruction" ... HTTP/OAI/Response.pm line 115`.
Seuraavaksi virheen syyn selvitys (HTTP::OAI / ympäristö / data) ja korjaus; OAI-uusintatesti.
* [Jaetun kuvailutietovarannon muodostaminen testeille](https://github.com/KohaSuomi/Koha/issues/2253);
TäTi-testille yhdistetään testi-Kohien kuvailutietueet yhteen tietokantaan ja jaetaan ne näkyminä kaikkiin testi-installaatioihin (valmistautuminen jaettuun kuvailutietovarantoon).
Seuraavaksi tietueiden alustava yhdistely ja testaukset testi-kannoissa.
* [Pseudonymisoinnissa huomioitavaksi etunimettömät asiakastyypit](https://github.com/KohaSuomi/Koha/issues/2157);
siivottu testeiltä preferred_name -jäämät asiakastyypeiltä `API`, `AUTOM`, `KAUKOLAINA` ja `YHTEISO`.
* [EDItX RSA1 avainten vaihto](https://github.com/KohaSuomi/Koha/issues/1829);
odotetaan edelleen Kirjastopalvelun avaintoimitusta: avain toimitettiin Google Drivessä (vaatii Google-kirjautumisen), pyydetty toimittamaan julkinen avain sähköpostilla.

#### Johanna

* [KPODUE-22: Replace buyer_name with one on the database](https://github.com/KohaSuomi/koha-plugin-overdue-tool/commit/fb81af8) (koha-plugin-overdue-tool - master)
* [Add week flag and improve the output](https://github.com/KohaSuomi/koha-suomi-utility/commit/8f6ec93) (koha-suomi-utility - development, master)
* [Update kohasuomi2026.md](https://github.com/KohaSuomi/kohasuomi.github.io/commit/cc0451f) (kohasuomi.github.io - master)
* [Add custom class to _pages files](https://github.com/KohaSuomi/kohasuomi.github.io/commit/fc7730f) (kohasuomi.github.io - master)
* [Adjust the css for only _pages files](https://github.com/KohaSuomi/kohasuomi.github.io/commit/e58308e) (kohasuomi.github.io - master)
* [Add sticky sidebar](https://github.com/KohaSuomi/kohasuomi.github.io/commit/14c42c0) (kohasuomi.github.io - master)
* [Adjust the width of the page](https://github.com/KohaSuomi/kohasuomi.github.io/commit/54a616e) (kohasuomi.github.io - master)
* [Add custom css for page width](https://github.com/KohaSuomi/kohasuomi.github.io/commit/c047cb7) (kohasuomi.github.io - master)
* [Update kohasuomi2026.md](https://github.com/KohaSuomi/kohasuomi.github.io/commit/8de2f8f) (kohasuomi.github.io - master)
* [Remove single from template](https://github.com/KohaSuomi/kohasuomi.github.io/commit/437d663) (kohasuomi.github.io - master)
* [KohaSuomi/Koha - Vaski: Raporttien ajaminen Raportterin kautta epäonnistunut](https://github.com/KohaSuomi/Koha/issues/2232);
Vastuutettu: johannaraisa.
Kommentti: Kyllä ne Emailerin kutsut näkyy tulevan klo 2 yöllä. Ei tässä voi kuin seurata ja ehkä tuo muistikamman vaihto auttaa asiaa.
Kommentti: Vaskissa plack on käynnistynyt 8.4. uudestaan klo 0.12, joten en usko sen tuohon vaikuttavan.
* [KohaSuomi/Koha - Muistioiden generointi ja muistioformaatti](https://github.com/KohaSuomi/Koha/issues/2246);
Kommentti: Parantelin "github-weekly-summary"-skriptiä, nyt sen pitäisi tehdä nuo oikeassa muodossa kun ajaa note-vivulla. Lisäksi kävin lisäämässä verkkosivulle tyylin joka leventää noiden muistioiden leveyttä. Aika kapea oli tällaisella isolla näytöllä katsella.
* [KohaSuomi/Koha - Pelkillä place_holds + view_borrower_infos_from_any_libraries -käyttöoikeuksilla ei voi tehdä uusia varauksia](https://github.com/KohaSuomi/Koha/issues/2247);
Vastuutettu: johannaraisa.
Kommentti: Puuttuuko käyttäjältä list_borrowers, tuossa etsitään ja listataan asiakkaita, joten se pitäisi olla jos haluaa sellaista tehdä?
* [KohaSuomi/Koha - Tietueiden siirto Melindaan takkuaa](https://github.com/KohaSuomi/Koha/issues/2256);
Vastuutettu: johannaraisa.
Kommentti: Tätä selvitellään Kansalliskirjaston kanssa, vaikuttaa siltä ettei heidän REST käsittele tietueita tarpeeksi nopeasti ja siksi tulee timeout-virhettä.
* [KohaSuomi/koha-plugin-overdue-tool - Sukunimi erottumaan selvästi etunimistä](https://github.com/KohaSuomi/koha-plugin-overdue-tool/issues/22);
Vastuutettu: johannaraisa.
Kommentti: Varmaan nexteillä yhdistelty sellainen versio mihin on jäänyt tuota koodia. Lisäsin nyt testeille version missä pitäis nuo sukunimet näkyä isolla.
* [KohaSuomi/koha-plugin-record-manager - Tee käyttöliittymä](https://github.com/KohaSuomi/koha-plugin-record-manager/issues/1);
Tiketti suljettu.
* [KohaSuomi/koha-plugin-record-manager - Käyttöliittymään sivutus](https://github.com/KohaSuomi/koha-plugin-record-manager/issues/2);
Tiketti avattu.
Vastuutettu: johannaraisa.
* [KohaSuomi/koha-plugin-record-manager - Käyttöliittymässä oleva haku toimimaan APIn kautta.](https://github.com/KohaSuomi/koha-plugin-record-manager/issues/3);
Tiketti avattu.
Vastuutettu: johannaraisa.

#### Pasi
* Signum-muutoksen valmistelua Outiin, testiajo
* Tietuenäytön/hakunäytön muokkausasetusten parantelua


## Viikko 15

Maanantain viikkopalaveria ei pidetty pääsiäisen vuoksi. Vastuuttomat tiketit vastuutetaan ensi viikon palaverissa.

### Viikolla 14 tehty

#### Kodo
* [Ajastetut ajot testeillä](https://github.com/KohaSuomi/Koha/issues/2236);
testicronjobien perussetti listattu (OUTI-test), `update-holds-to-pull`-kuormariski huomioitu, syspref-ohjaus (**RunTestCronjobs**) toteutettu testiajojen määräaikaiseen päälle/pois-kytkentään.
* [Lappi: Omatoimikirjaston käyttökiellon asettaminen asiakkaalle](https://github.com/KohaSuomi/Koha/issues/2239);
estot asetettu.
* [Lappi: Listaus sip-palvelimelle yhteyden saavista automaateista](https://github.com/KohaSuomi/Koha/issues/2234);
kesken. SIP-palvelimelle väärällä RO-tunnuksella yhteyttä ottavat Lapin automaatit. Pyydetty SIP-palvelimelta lista yhteyttä ottavista automaateista rajauksen tekemiseksi.
Seuraavaksi SIP-lista ulos ja tunnusten/salasanojen tarkistus niille automaateille, jotka ottavat yhteyttä väärällä RO-tunnuksella.
* [Vaara: Ceepos kassajärjestelmän muutostyöt](https://github.com/KohaSuomi/Koha/issues/2235);
kesken, vanha IPsec-tunneli purettu, uusi liikennöinti kesken. Koha-päähän tarvitaan ceepos-yhteysosoitteen muutos + tarkistuspalaveri + testaus, eteneminen Meita/CPU:n aikataululla.
Seuraavaksi ceepos-yhteysosoitteen muutos Kohaan + yhteistestaus Meita/CPU:n kanssa (palaveri + testit).
* [/var/etc/hakemiston siivous](https://github.com/KohaSuomi/Koha-25x/issues/169);
siivottu, vanhat tiedostot siirretty `/var/etc/koha/old`-hakemistoon, jatkotoimet (sms_send + koha-conf → utility #105–#108); tiketti avattu takaisin kunnes liittyvät tiketit hoidettu.
Seuraavaksi utility-tikettien #105–#108 läpivienti ja tämän sulkeminen niiden jälkeen.
* [zebradb-konfigeissa roikkuu viittauksia jaettuun /home/koha/koha-dev:iin](https://github.com/KohaSuomi/koha-suomi-utility/issues/108);
viittaukset siivottu, konffit vaihdettu prod- ja test-roolien kontteihin.
* [Vanhat easticsearch-dumpit ja -hakemistot pois](https://github.com/KohaSuomi/koha-suomi-utility/issues/101);
indeksien dumppaus ja synkkaus siirretty versiopäivityksessä Elmalle; vanhat dumpit ja `elasticsearch.ondisk`-hakemistot poistettu tuotannoista ja varmistuksista. (tausta: [Elma tuotantoon](https://github.com/KohaSuomi/koha-suomi-utility/issues/30))
* [sms_send driverin siirto /var/koha/etc:stä tarkoituksenmukaisempaan paikkaan](https://github.com/KohaSuomi/koha-suomi-utility/issues/105);
sms_send todettu YAML-konffiksi (ei driveri) → jätetty etc:iin.
* [/home/koha hakemistossa perl5 modulihakemisto](https://github.com/KohaSuomi/koha-suomi-utility/issues/109);
korjaus tehty testeillä, `koha_perl_deps.pl` OK, OAI testaus vielä tekemättä.
* [MariaDB systemd service unitin korjaus](https://github.com/KohaSuomi/koha-suomi-utility/issues/70);
todettu, ettei palvelu käynnisty aina automaattisesti.
* [Vanhat tietokantadumpit pois](https://github.com/KohaSuomi/koha-suomi-utility/issues/104);
kesken, tiered dumppeihin siirtymisen jälkeen vanhat tietokantadumpit poistettava varmistusjärjestelmästä manuaalisesti, poistossa huomioitava säilytysajat (erityisesti LTS).
Seuraavana poistojen ajosuunnitelma (mitä poistetaan/mistä) + toteutus säilytysaikojen puitteissa + kuittaus tikettiin.
* [next-roolin konttipohja pitää uusia](https://github.com/KohaSuomi/koha-suomi-utility/issues/110);
kesken, next-roolin konttipohja päivitettävä vastaamaan maaliskuu 2026 -versionvaihdon jälkeisiä tuotantoja ennen seuraavaa versiopäivitystä.
Seuraavana erot tuotanto ↔ next -konttipohja kartoitetaan ja konttipohja päivitetään vastaamaan nykyisiä tuotantoja.
* [LimitRequestBody-asetuksen muuttaminen palvelimella](https://github.com/KohaSuomi/koha-suomi-utility/issues/69);
kesken, Apachen `LimitRequestBody` ei rajoittava (apache “unlimited”). Myös HAProxyyn suunnitellut `tune.bufsize`/`tune.maxrewrite`-muutokset päätetty jättää tekemättä, koska ongelma muuttui Koha 3/2026 -versiossa ja epäonnistuu myös pienillä määrillä (vika ei todennäköisesti HAProxyssä).
Seuraavana toisto pienellä aineistolla + lokien keruu (Koha + LB/HAProxy) ja rajaus, onko kyse request-koosta vai sovellus-/backend-ongelmasta.

#### Johanna
* [Fix subroutine warning](https://github.com/KohaSuomi/koha-plugin-broadcast-biblios/commit/40ada99) (koha-plugin-broadcast-biblios - master)
* [Revert "Find active record with 035z"](https://github.com/KohaSuomi/koha-plugin-broadcast-biblios/commit/a962e9c) (koha-plugin-broadcast-biblios - ks25)
* [Fix subroutine warning](https://github.com/KohaSuomi/koha-plugin-broadcast-biblios/commit/625fff6) (koha-plugin-broadcast-biblios - ks25)
* [Revert "Limit 035z from search"](https://github.com/KohaSuomi/koha-plugin-broadcast-biblios/commit/736cb20) (koha-plugin-broadcast-biblios - ks25)
* [Revert "Add system-control-number-cancelled to queryparser"](https://github.com/KohaSuomi/koha-plugin-broadcast-biblios/commit/cc83c81) (koha-plugin-broadcast-biblios - ks25)
* [Rename script](https://github.com/KohaSuomi/koha-plugin-broadcast-biblios/commit/3e8add5) (koha-plugin-broadcast-biblios - master)
* [Merge branch 'ks25' of https://github.com/KohaSuomi/koha-plugin-broadcast-biblios into ks25](https://github.com/KohaSuomi/koha-plugin-broadcast-biblios/commit/0b1ad54) (koha-plugin-broadcast-biblios - ks25)
* [Rename script](https://github.com/KohaSuomi/koha-plugin-broadcast-biblios/commit/e1ebbf3) (koha-plugin-broadcast-biblios - ks25)
* [Rollback for parameter push](https://github.com/KohaSuomi/koha-plugin-report-services/commit/bce6a84) (koha-plugin-report-services - ks25)
* [KOHA-2232: Improve parameter input and error logging](https://github.com/KohaSuomi/koha-plugin-report-services/commit/12e2d3b) (koha-plugin-report-services - master)
* [KOHA-2232: Improve parameter input and error logging](https://github.com/KohaSuomi/koha-plugin-report-services/commit/3b36d8f) (koha-plugin-report-services - ks25)
* [Create github-weekly-summary.pl and README](https://github.com/KohaSuomi/koha-suomi-utility/commit/c6a2a35) (koha-suomi-utility - development, master)
* [Rename format_markdown as format_standard and update README](https://github.com/KohaSuomi/koha-suomi-utility/commit/37ebc86) (koha-suomi-utility - development, master)
* [Create just-for-fun and add educational scripts](https://github.com/KohaSuomi/koha-suomi-utility/commit/d0833af) (koha-suomi-utility - development, master)
* [Rename username variable example for weekly summary](https://github.com/KohaSuomi/koha-suomi-utility/commit/8766a65) (koha-suomi-utility - development, master)
* [Fetch commits across all branches not just default](https://github.com/KohaSuomi/koha-suomi-utility/commit/1cb7d9d) (koha-suomi-utility - development, master)
* [Update kohasuomi2026.md with recent changes](https://github.com/KohaSuomi/kohasuomi.github.io/commit/423bde7) (kohasuomi.github.io - master)
* [Change text in note](https://github.com/KohaSuomi/kohasuomi.github.io/commit/deac7eb) (kohasuomi.github.io - master)
* [Update kohasuomi2026.md with notes](https://github.com/KohaSuomi/kohasuomi.github.io/commit/d927a5d) (kohasuomi.github.io - master)
* [Document updates on Koha system issues and fixes](https://github.com/KohaSuomi/kohasuomi.github.io/commit/649c7b1) (kohasuomi.github.io - master)
* [Fix formatting](https://github.com/KohaSuomi/kohasuomi.github.io/commit/8f3402a) (kohasuomi.github.io - master)
* [Fix punctuation in issue responsibility note](https://github.com/KohaSuomi/kohasuomi.github.io/commit/57b1cea) (kohasuomi.github.io - master)
* [KohaSuomi/Koha - Tietueen Varaukset-välilehdellä englannikielisiä termejä ](https://github.com/KohaSuomi/Koha/issues/1492);
Vastuutettu: johannaraisa.
Kommentti: Tähän on tägit testeillä, mutta taitaa vaatia kielitiedostojen tekemisen.
* [KohaSuomi/Koha - Tietuesiirtäjä lisäilee satunnaisesti ylimääräisiä 942c-kenttiä TäTissä](https://github.com/KohaSuomi/Koha/issues/2229);
Vastuutettu: johannaraisa.
* [KohaSuomi/Koha - Vaski: Raporttien ajaminen Raportterin kautta epäonnistunut](https://github.com/KohaSuomi/Koha/issues/2232);
Vastuutettu: johannaraisa.
Kommentti: Olen parannellut sitä muuttujien ja virheiden käsittelyä, saa ainakin lokittamaan paremmin. Testasin jo testillä, sitä ei oikein pysty muut testaamaan, joten laitan sen tuonne tuotantoon ja katsellaan mitä siellä näkyy.
Kommentti: Toinen mitä mietin, että voisiko olla niin, että se raportti ei palauta mitään, ei siis ole dataa sille päivälle tarjolla ja antaa virheellisesti 500 virheen.
* [KohaSuomi/Koha - Käyttöoikeuksia voi asettaa vain tietyille asiakastyypeille](https://github.com/KohaSuomi/Koha/issues/2237);
Tiketti avattu.
* [KohaSuomi/Koha - Rinnakkaisvaraus - Bug 15516 - Allow to place a hold on first available item from a group of titles](https://github.com/KohaSuomi/Koha/issues/2241);
Vastuutettu: johannaraisa.
Kommentti: Siirsin tämän tiketin Koha-repoon, ei enää liity versiovaihtoon.
* [KohaSuomi/Koha-25x - Vaski: "Print slip and confirm" -painike ei toimi kun varauksen palauttaa ensimmäisen kerran](https://github.com/KohaSuomi/Koha-25x/issues/244);
Vastuutettu: johannaraisa.
Kommentti: Tämä on nyt tuotannossa.
* [KohaSuomi/Koha-25x - Varauksen palautuksesta kaksi erilaista varausmodaalia](https://github.com/KohaSuomi/Koha-25x/issues/245);
Vastuutettu: johannaraisa.
Kommentti: Tässä ei taida olla muuta kuin tuo, että se modaali näkyy englanniksi. Käännösongelmasta taisi olla toinen tiketti, joten voisiko tämän sulkea ja käsitellä asiaa siellä?
* [KohaSuomi/Koha-25x - Tietuesiirtäjä: Muutokset -popparin kenttien tiedot yhdelle riville](https://github.com/KohaSuomi/Koha-25x/issues/247);
Vastuutettu: johannaraisa.
Kommentti: Tämä on tuotannossa.
* [KohaSuomi/koha-plugin-broadcast-biblios - OAI-setin siivousskripti](https://github.com/KohaSuomi/koha-plugin-broadcast-biblios/issues/19);
Vastuutettu: johannaraisa, Anknite-cpu.
Kommentti: Tämä on ajettu Tätissä, vaatii vielä tarkistamisen ettei uusia synny ennen kuin suljen tiketin.
* [KohaSuomi/koha-plugin-report-services - Oma lokitiedosto raportterirajapintaan](https://github.com/KohaSuomi/koha-plugin-report-services/issues/13);
Tiketti suljettu.
* [KohaSuomi/koha-plugin-visual-label-tool - Virhekäsittelyt eivät toimi oikein](https://github.com/KohaSuomi/koha-plugin-visual-label-tool/issues/11);
Vastuutettu: johannaraisa.
Kommentti: Käännösten lisääminen liitännäiseen rikkoi muokkauksessa virheviestien näkymisen. Samalla parantelin virheviestejä, jotta niistä ymmärtäisi paremmin mikä on vikana.


## Viikko 14

Aika: Ma 30.3.2026<br />
Läsnä: Ari, Lari, Johanna, Anneli, Emmi, Pasi, Kodo

### Vastuuttomat tiketit
* [kaikki tiketit](https://github.com/issues?q=is%3Aopen+is%3Aissue+owner%3AKohaSuomi+archived%3Afalse+sort%3Aupdated-desc+no%3Aassignee+-repo%3AKohaSuomi%2FBugiton+-repo%3AKohaSuomi%2FFinna-kehitysehdotukset)

### Muut asiat
* Asioiden kirjaaminen palaverimuistioon on jäänyt retuperälle, kuinka tätä tilannetta voitaisiin parantaa ja missä laajuudessa asioita on hyvä kirjata? Nyt tehtyjen muutosten seuraaminen on hankalaa.
  * Kehittäjät kirjaavat tähän muistioon muiden tiedoksi asiat koko viikon ajalta.
* Päivitys ajetaan maanantai-iltana

### Viikolla 13 tehty

#### Anneli
* Tietuenäyttöjen mukautuksista raportoitiin ongelmia kentän 020q-osalta. Ongelma johtui siitä, että Template Toolkit -sääntö ei huomioinut sitä, että q-osakenttä voi toistua. Laitettu testattavaksi toistot huomioiva versio
* Kuvailusääntöihin on tehty muutos, jossa 800t-osakenttään aletaan kirjaamaan sarjan nimekkeen perään tieto "(teksti : nide)". Tämä rikkoo Sarja-tiedon hakulinkin, koska sarjaa haetaan t-kentän sisällön mukaisesti, esim. Myrskylän retket (teksti : nide). Kaikissa tietueissa ei kuitenkaan ole tuota uuden kuvailusäännön mukaista lisätietoa, joten ne eivät osu hakuun. Koitin ratkoa ongelmaa lisäämällä tietuenäyttöjen mukautus -työkalulla uuden Sarja-otsikon, joka tekee hakulinkin ilman tuota (teksti : nide) -lisäystä. Sain sen toimimaan, mutta huomasin sen jälkeen, että kuvailusääntöjen mukaan 800t-kenttään voidaan lisätä tietoja myös vähän toisessa muodossa, jos kyseessä on erikielisiä teoksia, esim. (teksti: nide : ruotsi). Tämä tieto tarkoittaa, että nykyinen regex ei toimi. Lisäksi ilmeisesti sarjatietoa haetaan myös 490-kentästä niissä tapauksissa, että sarjaan ei liity tekijää, eli silloin ei tehdä ollenkaan 800-kentän kirjausta. Tämä vaatii siis vielä pohdintaa.
* Eräpäivän siirto -työkalussa on ongelmana, että se näyttää esikatselussa uuden eräpäivän vain noin puolelle valituista. Eräpäivä kyllä muuttuu kaikille, vaikka tieto puuttuukin esikatselusta.
* Oulussa oli ongelma maksujen viennissä Ceepos-kassaan. Se epäonnistui välillä. Syyksi paljastui asiakkaan Lainaus-sivulla oleva Huomioi-kentän Maksa kaikki maksut -nappi, joka vei sellaiseen näkymään, jossa maksujen vienti Ceepokseen ei onnistu, koska osoitteessa ei ole mukana yksittäisten maksujen accountline_id:t. Pikakorjauksena kielletty käyttää kyseistä nappia ja Lari tekee kestävämmän korjauksen suoraan Ceepos-liitännäiseen eli piilottaa kyseisen nappulan.
* Lastussa oli lähtenyt asiakkaalle palautuskehotus, jossa ei ollut item-tägin sisälle muodostunut teostietoja. Epäilin ensin, että asiakas on ehtinyt palauttaa niteen siinä välissä, kun viesti on luotu, mutta ei vielä lähetetty. Teokset oli kuitenkin palautettu vasta viestin lähetyksen jälkeen, joten tämä teoria ei pitänyt paikkansa. Tämä saattaa jäädä mysteeriksi, koska muita vastaavia tapauksia ei message_queuesta löytynyt.
* OUTIssa ei ollut lähtenyt MEMBERSHIP_EXPIRY-viestejä. Todennäköinen syy on viestipohjassa ollut Template Toolkit -koodissa ollut virhe.
* Kyytistä ihmeteltiin, että Vanhentuneet varaukset -raportille ei tule enää tuloksia sen jälkeen kun ExpireReservesOnHolidays-järjestelmäasetukseen muutettiin heillä, että varausten ei sallita vanhentua kiinniolopäivinä (esim. viikonloppuisin). Raportti on kuitenkin rakennettu niin, että varaus on poistettu seuraavana päivänä sen expirationdatesta. Muuten siihen tulee mukaan muitakin kuin vanhentumisskriptin poistamia.
* Tein palautekyselyn pääkäyttäjille versionvaihdon sujumisesta. Mikä meni hyvin/huonosti, mitä voisi parantaa jne.
* Lumpeissa löytyi vielä neljä yli 20 merkkistä viivakoodia, jotka aiheuttivat Perustiedot-näytöllä virheilmoituksen. Nämä ohjeistettiin korjaamaan käsin.
* Vaarassa käyttäjällä ei näkynyt Perustiedot-näytöllä Tuo/Vie-nappi, ongelma korjaantui selaimen välimuistin tyhjennyksellä.
* TäTissä huomasin sellaisen ongelman, että jos IntranetUserJS: Generate PIN codes -liitännäinen on aktivoitu, mutta sinne ei ole määritetty mitään asiakastyyppejä, niin kaikille generoituu nelinumeroinen pin-koodi. Kävin epäaktivoimassa liitännäisen, koska sitä ei TäTissä tarvita.
* Suljin signum-muutokseen liittyviä tikettejä ja jätin auki lähinnä OUTIn muutokseen liittyvät. Ne tehdään sitten, kun OUTIssa on saatu vietyä päätökseen projektia varten tarvittavat muutokset.
* Kyytissä ja OUTIssa on tullut käyttäjiltä ilmoituksia, että he ovat saaneet Virhe 500 -ilmoituksen, kun ovat lainanneet toiselle asiakkaalle jo lainassa olevia niteitä ja valinneet valinnan "Muista istunnolle", että lainaesto ohitetaan. Testasimme tätä Pirkko-Liisan kanssa sekä testeillä että tuotannossa superlibraian-oikeuksilla, perusvirkailijaoikeuksilla sekä minimioikeuksisilla tunnuksilla emmekä saaneet toistettua virheilmoitusta. Ehdotin ongelman johtuvan välimuistiongelmasta ja että käyttäjät voisivat tyhjentää selaimen välimuistinsa ja yrittää uudelleen. [Tiketti Koha-25x #254](https://github.com/KohaSuomi/Koha-25x/issues/254)

#### Johanna
* [Bug 23269: Add missing translations](https://github.com/KohaSuomi/Koha-25x/commit/d8e8ae4) (Koha-25x - ksdev/ks-0274-on-0243-KOHA-1563-prioritize-holds)
* [Bug 39140: Add missing pickup library check](https://github.com/KohaSuomi/Koha-25x/commit/3d24e77) (Koha-25x - ksdev/ks-0274-on-0243-KOHA-1563-prioritize-holds)
* [Merge branch 'master' of https://github.com/KohaSuomi/koha-plugin-broadcast-biblios](https://github.com/KohaSuomi/koha-plugin-broadcast-biblios/commit/9718c6f) (koha-plugin-broadcast-biblios - master)
* [Fix col class](https://github.com/KohaSuomi/koha-plugin-broadcast-biblios/commit/274f68a) (koha-plugin-broadcast-biblios - master)
* [Remove file](https://github.com/KohaSuomi/koha-plugin-broadcast-biblios/commit/4c67cde) (koha-plugin-broadcast-biblios - master)
* [KOHA-2221: Fetch messages again when cancelling](https://github.com/KohaSuomi/koha-plugin-print-pdf-notices/commit/8a659dc) (koha-plugin-print-pdf-notices - master)
* [KPVLT-11: Improve error message](https://github.com/KohaSuomi/koha-plugin-visual-label-tool/commit/6de3a2c) (koha-plugin-visual-label-tool - master)
* [Fix fetching itemnumber for dropdown](https://github.com/KohaSuomi/koha-plugin-visual-label-tool/commit/7975de9) (koha-plugin-visual-label-tool - ks25, master)
* [KPVLT-11: Fix error handling and improve messages](https://github.com/KohaSuomi/koha-plugin-visual-label-tool/commit/1dbbddd) (koha-plugin-visual-label-tool - master)
* [Remove console.log](https://github.com/KohaSuomi/koha-plugin-visual-label-tool/commit/a0dca1e) (koha-plugin-visual-label-tool - master)
* [Add entry for ksdev/ks-0306-bug-40739-transfersblockcirc](https://github.com/KohaSuomi/koha-suomi-utility/commit/1097b4e) (koha-suomi-utility - master)
* [KohaSuomi/Koha - Siili: middle_name eli toinen nimi -kenttien tyhjennys](https://github.com/KohaSuomi/Koha/issues/2177);
Vastuutettu: johannaraisa, Anknite-cpu.
Kommentti: Nyt on tehty
* [KohaSuomi/Koha - Tarratulostuksessa ei saa luokkaa kirjaimella alkavasta signumista](https://github.com/KohaSuomi/Koha/issues/2197);
Vastuutettu: johannaraisa, Anknite-cpu.
* [KohaSuomi/Koha - Palautuksessa ei voi palauttaa useita kuljetettavia niteitä peräkkäin](https://github.com/KohaSuomi/Koha/issues/2200);
Vastuutettu: johannaraisa.
Kommentti: Tämä on nyt testeillä.
* [KohaSuomi/Koha - OUTI: Maksu ei siirtynyt Ceeposiin ja Koha antoi virheilmoituksen "Missing from configuration"](https://github.com/KohaSuomi/Koha/issues/2208);
Kommentti: Minkätyyppistä maksua tässä ollaan maksamassa? Vaikuttaa siltä ettei se payment_type ole oikein.
* [KohaSuomi/Koha - Lappi: Suomi.fi -viestien käyttöönotto](https://github.com/KohaSuomi/Koha/issues/2214);
Vastuutettu: johannaraisa.
* [KohaSuomi/Koha - Lappi: Testikantaan päälle kaukolainamoduuli](https://github.com/KohaSuomi/Koha/issues/2216);
Vastuutettu: johannaraisa.
Kommentti: Nyt on laitettu nämä testille.
* [KohaSuomi/Koha - Tulosta ilmoituksia -liitännäisessä peruuta-painiketta painaessa sivu ei päivity automaattisesti](https://github.com/KohaSuomi/Koha/issues/2221);
Vastuutettu: johannaraisa.
Kommentti: Testeillä on tähän korjaus, lataa sivu ctrl+F5:llä.
* [KohaSuomi/Koha-25x - Vaski: "Print slip and confirm" -painike ei toimi kun varauksen palauttaa ensimmäisen kerran](https://github.com/KohaSuomi/Koha-25x/issues/244);
Vastuutettu: johannaraisa.
Kommentti: Tämä on nyt testeillä testattavana.
Kommentti: Tähän löysin jo syyn, napin if-lauseesta puuttui kirjastopisteen tarkistus.
* [KohaSuomi/Koha-25x - Varauksen palautuksesta kaksi erilaista varausmodaalia](https://github.com/KohaSuomi/Koha-25x/issues/245);
Vastuutettu: johannaraisa.
Kommentti: Tuolle hold-found-modal-modaalille käännökset tehdään sillä uudella tavalla mitä käytetään myös asiakashakusivulla.
Kommentti: Vaskissa sekin näyttää olevan nyt englanniksi. Näyttävät laajentavan tuota tapaa tehdä käännöksiä, en tiedä auttaisiko tässä jos käynnistää plackin uudestaan.
* [KohaSuomi/Koha-25x - Tietuesiirtäjä: Muutokset -popparin kenttien tiedot yhdelle riville](https://github.com/KohaSuomi/Koha-25x/issues/247);
Vastuutettu: johannaraisa.
Kommentti: Tämä on testeillä, OUTIssa ei näyttänyt olevan tietueita listassa jossa tuo olisi näkynyt. Vaskilla kävin katsomassa ja näytti tälle,
Kommentti: Olen näköjään tämän jo neljä kuukautta sitten korjannut, mutta enää ei päde edes tuollainen määritelmä.
* [KohaSuomi/Koha-25x - Noutohyllyjen tuonti nextiltä testille](https://github.com/KohaSuomi/Koha-25x/issues/252);
Vastuutettu: johannaraisa.
Kommentti: Nyt on Vaskille kopioitu hyllyt nextiltä.
* [KohaSuomi/koha-plugin-visual-label-tool - Virhekäsittelyt eivät toimi oikein](https://github.com/KohaSuomi/koha-plugin-visual-label-tool/issues/11);
Tiketti avattu.
Vastuutettu: johannaraisa.
* [KohaSuomi/koha-suomi-utility - Tätin SRU server (z3950_responder.pl) ei käynnistynyt](https://github.com/KohaSuomi/koha-suomi-utility/issues/100);
Tiketti avattu.


#### Emmi
* Kirkesiin ajettu cn_sort-kenttien korjaus [Kirkes: tietokannassa virheellisiä cn_sort-kenttiä](https://github.com/KohaSuomi/Koha/issues/2024)
* Testeille tehty muutoksia indeksointijonon kokoon ja muutos dokumentoitu
* Laskutustyökaluun lisätty testi-vipu, jolla voi generoida testilaskuja palvelimelle. Laskut generoituvat erilliseen test-hakemistoon ja ne merkitään tietokantaan failed-tilaan. Lisäksi niille tule oma failure_code:nsa. [Laskutusliitännäinen: Test-vipu run_finvoices.pl ajoon](https://github.com/KohaSuomi/koha-plugin-overdue-tool/issues/35)
* Varaustyökaluun ei pysty tällä hetkellä viemään raportilla kuin alle 50 varausta. Ongelma näyttäisi poistuneen yhteisön versiossa 25.05.05, mutta korjaavaa committia ei ole vielä löytynyt. [Varausten vienti raportilta erämuokkaukseen epäonnistuu isoilla määrillä](https://github.com/KohaSuomi/Koha/issues/1980)

#### Lari

  Tiketit

  * [Yksityisoikeudellisten maksujen poistoajo ei päällä?](https://github.com/KohaSuomi/Koha/issues/2223) https://github.com/KohaSuomi/Koha/issues/2223
    [30.3.] Nämä ajot ovat olleet poikki kaikissa kimpoissa versionvaihdosta lähtien johtuen siitä, että ajastetun ajon $NEWTRIG-skripti puuttuu tuotannoista, eikä ajot siksi ole menneet läpi.

    [30.3.] Nyt kaikkin tuotantoihin on korjattu ajastettu ajo. Ajautuu siis ensi yöstä taas päivittäin ja missatut maksutkin tulevat käsiteltyä.

  * [Hyllyvarausraportille näppäintoiminto pudotusvalikkoihin](https://github.com/KohaSuomi/Koha/issues/2210) https://github.com/KohaSuomi/Koha/issues/2210
    [30.3.] Poistin holds-to-pull-skriptistä "zero-width space"-lisäykset jotta näppäinkomennot tarttuvat suodatusarvoihin ja tein mm. Hyllyssä- ja Noutopaikassa-sarakkeille kustomoidut filtterit. Testattavana testeillä.

    [30.3.] Lisäsin saman kustomoidun filtteröinnin käyttöön näille muillekin sarakkeille, millä on pudotusvalikko ja missä voi olla useampi arvo valittavana. Testattavana testeillä.

  * [Varauksen noutomuistutusilmoituksille sallittavat viestienvälitystavat](https://github.com/KohaSuomi/Koha/issues/2190) https://github.com/KohaSuomi/Koha/issues/2190
    [31.3.] Sovittiin kehittäjäpalsussa että siivotaan ei-halutut viestivalinnat pois asiakkailta tietokannasta ennemmin kuin muutetaan skriptin toimintaa (vipu tiettyjen toimitustapojen pakottamiseksi), jotta skripti toimii käyttöliittymässä näkyvien(/piilotettujen) valintojen mukaisesti. Ei maksa mittee.

  * [OUTI: Maksu ei siirtynyt Ceeposiin ja Koha antoi virheilmoituksen "Missing from configuration"](https://github.com/KohaSuomi/Koha/issues/2208) https://github.com/KohaSuomi/Koha/issues/2208
    [31.3.] Toimimaton nappi on piilotettu Lainausnäkymästä. Testattavana testeillä.

  * [Maksujen muodostus hidasta versionvaihdon jälkeen](https://github.com/KohaSuomi/Koha/issues/2233) https://github.com/KohaSuomi/Koha/issues/2233
    [1.4.] Tutkimusteni mukaan accountlines-tauluun on tullut versionvaihdossa uusi sarake old_issue_id ja issues/old_issues-tauluun checkin_library joilla voi olla merkitystä. Reserves-taulussa uutena deleted_biblionumber.

  * [Vaskille käyttöön versiopäivityksen yhteydessä varauksen noutomuistutuksen muutokset](https://github.com/KohaSuomi/Koha/issues/2198) https://github.com/KohaSuomi/Koha/issues/2198
    [1.4.] Ajettu days_in_advance NULL -> 1.

  * [Helle, asiakkaalle muodostunut Varauksen noutomuistutus voimassa olevasta lähiaikoina vanhenevasta varauksesta](https://github.com/KohaSuomi/Koha/issues/2227) https://github.com/KohaSuomi/Koha/issues/2227
    [1.4.] Lisäsin testeille noutomuistutusten luontiskriptiin ehdon, että vain varaukset, joiden tila on W"odottaa" käsitellään. https://github.com/KohaSuomi/Koha-25x/commit/bb3d199fc06dfeb9aa293498546327d525c198e2  Muutos viety testeille.

    [1.4.] Testaus:  Tee asiakkaalle kaksi varausta, jotka vanhenevat x päivän päästä ja tärppäytä toinen niistä. Varmista, että vanehenemispäivä on edelleen x päivän päästä. Tarkista, että noutomuistutus, joka muodostuu asiakkaalle valittuna ajankohtana sisältää vain tärpänneen varauksen.

  * [Self service-pluginin repositorion korvaaminen Koha-Suomen versiolla.](https://github.com/KohaSuomi/Koha/issues/1847) https://github.com/KohaSuomi/Koha/issues/1847
    [2.4.] Plugin on poistettu käytöstä.

  * [Lumme: uusien maksutyyppien lisäys mitätöintiajoon](https://github.com/KohaSuomi/Koha/issues/2143) https://github.com/KohaSuomi/Koha/issues/2143
    [2.4.] Maksutyypit on lisätty entisten lisäksi maksujen mitätöintiajoon. Ajautuvat joka päivä, joten huomenna poistuvat kaikki 3v ja sitä vanhemmat, joiden kuuluu poistua.

  * [SIP2-autentikointi lokittuu virheellisesti verkkokirjastossa tapahtuvaksi](https://github.com/KohaSuomi/Koha/issues/2079) https://github.com/KohaSuomi/Koha/issues/2079
    [2.4.] Muutos on tuotannoissa.

  * [EDItX Koodiin jääneen debuglokituksen poisto](https://github.com/KohaSuomi/koha-plugin-editx/issues/11) https://github.com/KohaSuomi/koha-plugin-editx/issues/11
    [2.4.] Tämä muutos koski EDItX-pluginia eikä SIPoHTTP:ta kuten tiketissä virheellisesti mainittiin. Korjaus on paikallaan tuotannoissa ja testeillä (ja nexteillä).

  Kommitit

  * KohaSuomi/Koha-25x
    * `6276f0d` [30.3.] KOHA-2210 Use custom filter plugin in template for filter typing and exact matches
    * `8c28b94` [30.3.] KOHA-2210 Use custom list filter for all dropdown columns
    * `bb3d199` [31.3.] Only deal with reserves with waiting status

  * KohaSuomi/koha-plugin-ceepos-integration
    * `fa7053e` [31.3.] KOHA-2208 hide paycollect button in circulation.pl that doesn't work with Ceepos

#### Kodo
* Koha versiopäivityksen yliheitto + ajot;
yliheitto ja ajot ajettu sunnuntain 2026-03-22 – maanantain 2026-03-23 välisenä yönä.
* [FacetSortingLocale-järjestelmäasetuksesta puuttuu kielivaihtoehdot](https://github.com/KohaSuomi/Koha-25x/issues/246);
tilanne kuvattu: ongelma ei ilmene testeillä; TäTi ja Siili ok; muissa kimpoissa kielivaihtoehdot näkyvät/puuttuvat vaihtelevasti. Kokeellinen korjaus tehty, mutta tulos laiha.
* [Lainaus ja palautus -sivujen sivuvalikossa väärä linkki](https://github.com/KohaSuomi/Koha-25x/issues/249);
linkki korjattu kiireellisenä tuotantoihin; pysyvämpi korjaus tehty ja tulossa buildissa tuotantoon; tiketti jätetty auki odottamaan tuotantoon päätymistä.
Seuraavana varmistus viikkopäivityksen jälkeen, että pysyvä korjaus on tuotannossa, ja tiketin sulku.
* [EDItX-plugin - koha-plugin-editx](https://github.com/KohaSuomi/Koha-25x/issues/83);
hankinta tuotti `HANK_`-alkuisia viivakoodeja kimpoissa joissa halutaan automaattigeneroitu viivakoodi, korjaus tehty EDItX-pluginille ja testattu toimivaksi.
Commitoitu ja pushattu, ei vaadi muita toimenpiteitä, seuranta mahdollisten uusien havaintojen varalta.
* [Vanhentuneiden varausten peruuttaminen (crontab)](https://github.com/KohaSuomi/Koha-25x/issues/204);
tilanne todettu tarkistettavaksi ensi viikolla, vanha cronjob deprekoitu ja turha, mutta ei toiminnallista haittaa.
Seuraavana crontab-rivien läpikäynti kimpoittain ja päätös vanhan rivin poistosta / uuden rivin varmistus.
* [99-sanomien käsittely SIP-palvelimen ohi](https://github.com/KohaSuomi/Koha-25x/issues/192);
Bibliothecan automaattien yhteensopivuusongelma (97 resend / checksum/sequence -epäily, mahdollinen rivinvaihto/carriage return -ero)
Korjauksen testauksesta sovittu Bibliothecan kanssa.
Seuraavana testaus Bibliothecan automaatilla, jotta korjaus voidaan validoida ennen uudelleenkäyttöönottoa.
* Runsaasti erilaisia SIP-tunnusongelmia monissa kimpoissa.
Tunnuksia putoillut kyydistä versiopäivityksessä, korjailtu sitä mukaa kun tulee vastaan.
Seuraavana tarkistettava kaikkien kimppojen sip-konfiguraatioiden oikeellisuus

## Viikko 13

Versionvaihdon vuoksi normaaliin viikkopalaveri aikaan pidettiin versionvaihdon tilannekatsaus.
  
## Viikko 12

Aika: Ma 16.3.2026<br />
Läsnä: Lari, Anneli, Johanna, Aleksi, Pasi, Ari, Kodo, Emmi

* Vastuuttomat tiketit
  * [ei-Koha25x-tiketit](https://github.com/issues?q=is%3Aopen%20is%3Aissue%20owner%3AKohaSuomi%20archived%3Afalse%20sort%3Aupdated-desc%20no%3Aassignee%20-repo%3AKohaSuomi%2FBugiton%20-repo%3AKohaSuomi%2FFinna-kehitysehdotukset%20-repo%3AKohaSuomi%2FKoha-25x)
  * [kaikki tiketit](https://github.com/issues?q=is%3Aopen+is%3Aissue+owner%3AKohaSuomi+archived%3Afalse+sort%3Aupdated-desc+no%3Aassignee+-repo%3AKohaSuomi%2FBugiton+-repo%3AKohaSuomi%2FFinna-kehitysehdotukset)

## Viikko 11

Aika: Ma 9.3.2026<br />
Läsnä: Ari, Emmi, Johanna, Aleksi, Lari, Kodo, Pasi

* Päivystysvuorot viikosta 12 alkaen
* Vastuuttomat tiketit
  * [ei-Koha25x-tiketit](https://github.com/issues?q=is%3Aopen%20is%3Aissue%20owner%3AKohaSuomi%20archived%3Afalse%20sort%3Aupdated-desc%20no%3Aassignee%20-repo%3AKohaSuomi%2FBugiton%20-repo%3AKohaSuomi%2FFinna-kehitysehdotukset%20-repo%3AKohaSuomi%2FKoha-25x)
  * [kaikki tiketit](https://github.com/issues?q=is%3Aopen+is%3Aissue+owner%3AKohaSuomi+archived%3Afalse+sort%3Aupdated-desc+no%3Aassignee+-repo%3AKohaSuomi%2FBugiton+-repo%3AKohaSuomi%2FFinna-kehitysehdotukset)
* Versionvaihdon tilannekatsaus, testien versionvaihtoon viikko

## Viikko 10

Aika: Ma 2.3.2026<br />
Läsnä: Ari, Emmi, Johanna, Aleksi, Lari, Anneli, Kodo

* Vastuuttomat tiketit
  * [ei-Koha25x-tiketit](https://github.com/issues?q=is%3Aopen%20is%3Aissue%20owner%3AKohaSuomi%20archived%3Afalse%20sort%3Aupdated-desc%20no%3Aassignee%20-repo%3AKohaSuomi%2FBugiton%20-repo%3AKohaSuomi%2FFinna-kehitysehdotukset%20-repo%3AKohaSuomi%2FKoha-25x)
  * [kaikki tiketit](https://github.com/issues?q=is%3Aopen+is%3Aissue+owner%3AKohaSuomi+archived%3Afalse+sort%3Aupdated-desc+no%3Aassignee+-repo%3AKohaSuomi%2FBugiton+-repo%3AKohaSuomi%2FFinna-kehitysehdotukset)


## Viikko 9

Aika: Ma 23.2.2026<br />
Läsnä: Anneli, Ari, Lari, Kodo, Emmi

* Vastuuttomat tiketit
  * [ei-Koha25x-tiketit](https://github.com/issues?q=is%3Aopen%20is%3Aissue%20owner%3AKohaSuomi%20archived%3Afalse%20sort%3Aupdated-desc%20no%3Aassignee%20-repo%3AKohaSuomi%2FBugiton%20-repo%3AKohaSuomi%2FFinna-kehitysehdotukset%20-repo%3AKohaSuomi%2FKoha-25x)
  * [kaikki tiketit](https://github.com/issues?q=is%3Aopen+is%3Aissue+owner%3AKohaSuomi+archived%3Afalse+sort%3Aupdated-desc+no%3Aassignee+-repo%3AKohaSuomi%2FBugiton+-repo%3AKohaSuomi%2FFinna-kehitysehdotukset)

## Viikko 8

Aika: Ma 16.2.2026<br />
Läsnä: Ari, Emmi, Johanna, Kodo, Anneli, Lari, Pasi

* Päivystysvuorot vko 9 eteenpäin
* Vastuuttomat tiketit
  * [ei-Koha25x-tiketit](https://github.com/issues?q=is%3Aopen%20is%3Aissue%20owner%3AKohaSuomi%20archived%3Afalse%20sort%3Aupdated-desc%20no%3Aassignee%20-repo%3AKohaSuomi%2FBugiton%20-repo%3AKohaSuomi%2FFinna-kehitysehdotukset%20-repo%3AKohaSuomi%2FKoha-25x)
  * [kaikki tiketit](https://github.com/issues?q=is%3Aopen+is%3Aissue+owner%3AKohaSuomi+archived%3Afalse+sort%3Aupdated-desc+no%3Aassignee+-repo%3AKohaSuomi%2FBugiton+-repo%3AKohaSuomi%2FFinna-kehitysehdotukset)
* Versionvaihdon tilannekatsaus, kun versionvaihtoon reilu kuukausi.
  * [Auki olevat tiketit](https://github.com/KohaSuomi/Koha-25x/issues)
  * [Avoimet tiloittain](https://github.com/orgs/KohaSuomi/projects/6/views/2)

## Viikko 7

Aika: Ma 9.2.2026<br />
Läsnä: Ari, Pasi, Lari, Emmi, Johanna, Kodo

* Vko 7 päivitys
  * Koha-tietoturvapaikka, tuotantoon tiistaina 10.2. aamulla.
* Vastuuttomat tiketit
  * [ei-Koha25x-tiketit](https://github.com/issues?q=is%3Aopen%20is%3Aissue%20owner%3AKohaSuomi%20archived%3Afalse%20sort%3Aupdated-desc%20no%3Aassignee%20-repo%3AKohaSuomi%2FBugiton%20-repo%3AKohaSuomi%2FFinna-kehitysehdotukset%20-repo%3AKohaSuomi%2FKoha-25x)
  * [kaikki tiketit](https://github.com/issues?q=is%3Aopen+is%3Aissue+owner%3AKohaSuomi+archived%3Afalse+sort%3Aupdated-desc+no%3Aassignee+-repo%3AKohaSuomi%2FBugiton+-repo%3AKohaSuomi%2FFinna-kehitysehdotukset)
* IntranetUserJS-rimpsujen päivitykset
  * Pääkäyttäjät tekee varsinaisen muutoksen, Koha-Suomen päivystäjä laskee uuden tarkisteen.
  * Tehdään ohjeistus (Emmi), päivitetään principio (Kodo)
* Meitä kiinnostavien yhteisö-tikettien koostaminen esim. Bugiton-tietovarantoon.
  * Avataan tiketti bugittomaan ja siihen linkki bugzillaan.
* OUTIn signum-kuvio
  * Käytetään asiantuntijaryhmässä, saataisiinko yhtenäinen käytäntö
  * Otettanee plugin matkaan tilapäisesti, työ on Outille maksullista

## Viikko 6

Aika: Ma 2.2.2026<br />
Läsnä: Ari, Anneli, Lari, Johanna, Kodo, Pasi

* Vastuuttomat tiketit
  * [ei-Koha25x-tiketit](https://github.com/issues?q=is%3Aopen%20is%3Aissue%20owner%3AKohaSuomi%20archived%3Afalse%20sort%3Aupdated-desc%20no%3Aassignee%20-repo%3AKohaSuomi%2FBugiton%20-repo%3AKohaSuomi%2FFinna-kehitysehdotukset%20-repo%3AKohaSuomi%2FKoha-25x)
  * [kaikki tiketit](https://github.com/issues?q=is%3Aopen+is%3Aissue+owner%3AKohaSuomi+archived%3Afalse+sort%3Aupdated-desc+no%3Aassignee+-repo%3AKohaSuomi%2FBugiton+-repo%3AKohaSuomi%2FFinna-kehitysehdotukset)

## Viikko 5

Aika: Ma 26.1.2026<br />
Läsnä: Ari, Anneli, Kodo, Emmi, Johanna, Lari, Pasi

* Vastuuttomat tiketit
  * [ei-Koha25x-tiketit](https://github.com/issues?q=is%3Aopen%20is%3Aissue%20owner%3AKohaSuomi%20archived%3Afalse%20sort%3Aupdated-desc%20no%3Aassignee%20-repo%3AKohaSuomi%2FBugiton%20-repo%3AKohaSuomi%2FFinna-kehitysehdotukset%20-repo%3AKohaSuomi%2FKoha-25x)
  * [kaikki tiketit](https://github.com/issues?q=is%3Aopen+is%3Aissue+owner%3AKohaSuomi+archived%3Afalse+sort%3Aupdated-desc+no%3Aassignee+-repo%3AKohaSuomi%2FBugiton+-repo%3AKohaSuomi%2FFinna-kehitysehdotukset)
* Rajapintojen salasanojen/tokenien kierrättäminen ulkoisissa palveluissa.
  * Pyydetään pääkäyttäjiä miettimään mitkä mahdolliset palvelut, ja uusimaan niiden salasanat säännöllisesti. 


## Viikko 4

Aika: Ma 19.1.2026<br />
Läsnä: Johanna, Pasi, Kodo, Ari, Lari ja Emmi

* Vastuuttomat tiketit
  * [ei-Koha25x-tiketit](https://github.com/issues?q=is%3Aopen%20is%3Aissue%20owner%3AKohaSuomi%20archived%3Afalse%20sort%3Aupdated-desc%20no%3Aassignee%20-repo%3AKohaSuomi%2FBugiton%20-repo%3AKohaSuomi%2FFinna-kehitysehdotukset%20-repo%3AKohaSuomi%2FKoha-25x)
  * [kaikki tiketit](https://github.com/issues?q=is%3Aopen+is%3Aissue+owner%3AKohaSuomi+archived%3Afalse+sort%3Aupdated-desc+no%3Aassignee+-repo%3AKohaSuomi%2FBugiton+-repo%3AKohaSuomi%2FFinna-kehitysehdotukset)
* Versionvaihdon tilannekatsaus, kun laajemmat testaukset ovat olleet käynnissä viikon.
  * [Auki olevat tiketit](https://github.com/KohaSuomi/Koha-25x/issues)
  * [Avoimet tiloittain](https://github.com/orgs/KohaSuomi/projects/6/views/2)

## Viikko 3

Aika: Ma 12.1.2026<br />
Läsnä: Pasi, Anneli, Emmi, Ari, Lari, Johanna, Kodo

* Vastuuttomat tiketit
  * [ei-Koha25x-tiketit](https://github.com/issues?q=is%3Aopen%20is%3Aissue%20owner%3AKohaSuomi%20archived%3Afalse%20sort%3Aupdated-desc%20no%3Aassignee%20-repo%3AKohaSuomi%2FBugiton%20-repo%3AKohaSuomi%2FFinna-kehitysehdotukset%20-repo%3AKohaSuomi%2FKoha-25x)
  * [kaikki tiketit](https://github.com/issues?q=is%3Aopen+is%3Aissue+owner%3AKohaSuomi+archived%3Afalse+sort%3Aupdated-desc+no%3Aassignee+-repo%3AKohaSuomi%2FBugiton+-repo%3AKohaSuomi%2FFinna-kehitysehdotukset)
