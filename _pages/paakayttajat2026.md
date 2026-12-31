---
layout: single
permalink: /paakayttajat2026
header:
  overlay_color: '#5e616c'
  overlay_image: /assets/images/cropped-pexels-photo-113850.jpeg
toc: true
title: 'Koha-Suomen pääkäyttäjäryhmän muistiot 2026'
---

Koha-Suomen pääkäyttäjäryhmä kokoontuu kerran viikossa. Ylimmäisenä on aina uusin muistio.

## Viikko 53

Aika: Ti 29.12.2026 klo 9.15<br />
Läsnä: Piia Semenoff ja Pirkko-Liisa Lauhikari (OUTI), Erika Miettinen (Kirkes)

**Yhteiset**
* [Versionvaihdon uusien ominaisuuksien](https://github.com/KohaSuomi/Koha-26x/wiki/Uutta-versiossa-26.xx) läpikäynti ja tallennus
* 

[Palaa muistion alkuun](https://koha-suomi.fi/paakayttajat2026#viikko-53) - [Palaa sivun alkuun](/paakayttajat2026)

## Viikko 52

Aika: Ti 22.12.2026 klo 9.15<br />
Läsnä: Leena Kinnunen ja Pia Kusmin (Lappi), Anni Mäki-Mantila (Vaski), Lauri Hänninen (Lastu), Elina Uotila (Kirkes), Reetta Pihlaja (Siilinjärvi), Katariina Pohto ja Pirkko-Liisa Lauhikari (OUTI)

**Yhteiset**
* [Versionvaihdon uusien ominaisuuksien](https://github.com/KohaSuomi/Koha-26x/wiki/Uutta-versiossa-26.xx) läpikäynti ja tallennus / siirtynyt tulevaisuuteen
* [Versionvaihdon tiedote 1](https://github.com/KohaSuomi/Koha/discussions/2615)

**Lappi**
* Kittilässä otettu käyttöön Aikalockerin ulkoautomaatti (varausten nouto ja palautus)
* Käyttäjätunnusten läpikäyntiä
* Muuten normaalia ylläpitoa

**Vaski**
* Huomattu, että silloin kun varausten vanhanemisaikaa pidennettiin kolmesta viiteen vuoteen, on tietokantaan jäänyt varauksia joissa patron_expiration_date-kentässä on edelleen vanha, kolmen vuoden mukaan laskettu vanhenemispäivä. Vaski tekee tukipyynnön, jos päivämäärät saataisiin päivitettyä vastaamaan expirationdate-kenttää.

**Siilinjärvi**
* Ei mainittavaa

**Lastu**
* Rauhallista joulua, ei mainittavaa

**Kirkes**
* Tietohallinnon suunnalta tullut toivetta ip-osoiterajauksesta Kohan käyttöön. Laite- ja käyttäjäkohtainen käyttäjävarmenne kuitenkin rajaa pääsyn juuri oikeille ihmisille paljon paremmin kuin pelkkä ip-osoiterajaus. 
  
[Palaa muistion alkuun](https://koha-suomi.fi/paakayttajat2026#viikko-52) - [Palaa sivun alkuun](/paakayttajat2026)

## Viikko 51

Aika: Ti 15.12.2026 klo 9.15<br />
Läsnä: Reetta Pihlaja (Siilinjärvi), Leena Kinnunen, Maria Joona ja Pia Kusmin (Lappi), Hanna Ikonen (Lumme), Erika Miettinen ja Elina Uotila (Kirkes), Kati Sillgren (Helle), Anneli Österman ja Emmi Takkinen (Koha-Suomi), Auli Rantasalo (Vaara)

**Yhteiset**
* [Mukavaan joulunaikaa ja kiitos kuluneesta vuodesta!](https://github.com/KohaSuomi/Koha/discussions/2609)
* [Viikon 51 päivitys](https://github.com/KohaSuomi/Koha/discussions/2608)
* Päivystäjät ilmoittavat pääkäyttäjien kanavalla jatkossa maanantaisin, ketkä ovat sillä viikolla päivystäjinä. Viesti kiinnitetään kanavalle, joten se löytyy kiinnitetyistä viesteistä. Jos viikolla kiinnitetään useampi viesti, näkyy viimeisein kiinnitys kanavan yläreunassa. Vanhemmat näkyvät, kun katsoo kaikki kiinnitetyt viestit.
* Pohdittavaksi: [Bug 42112 - Add option when changing a patron's category: allow choosing what to do for the expiry date and messaging preferences #152](https://github.com/KohaSuomi/Koha-26x/issues/152)
  * Onko tarvetta tuoda muutos meille?
  * Perimmäinen kysymys taitaa olla, halutaanko painaa Peruuta vai Vahvista?
  * Päätös: tuodaan muutos testattavaksi
* [Versionvaihdon uusien ominaisuuksien](https://github.com/KohaSuomi/Koha-26x/wiki/Uutta-versiossa-26.xx) läpikäynti ja tallennus
  * osa wikistä jäi vielä käymättä läpi, joten läpikäyntiä jatketaan vielä seuraavalla viikolla ti 22.12.2026 viikkopalaverissa.

[Palaa muistion alkuun](https://koha-suomi.fi/paakayttajat2026#viikko-51) - [Palaa sivun alkuun](/paakayttajat2026)

## Viikko 50

Aika: Ti 8.12.2026 klo 9.15<br />
Läsnä: Leena Kinnunen, Pia Kusmin, Maria Joona ja Mauri Aittaniemi (Lappi), Kati Sillgren (Helle), Hanna Ikonen (Lumme), Erika Miettinen ja Elina Uotila (Kirkes), Auli Rantasalo (Vaara), Pirkko-Liisa Lauhikari, Katariina Pohto ja Piia Semenoff (OUTI), Reetta Pihlaja (Siilinjärvi)

**Yhteiset**
* [Salasanan vaihtokehotus kaikille](https://github.com/KohaSuomi/Koha/discussions/2595)
* [Uusia CSS-piilotuksia kaukolainojen viestityypeille](https://koha-suomi.fi/dokumentaatio/intranetusercss/#piilota-kaukolaina-viestityypit-asiakaslomakkeelta-ja-viestiasetuksista). Viestitystapojen poisto tietokannasta piilottaa tiedot Finnasta, mutta Kohan virkailijaliittymässä viestityyppien kohdalle tulee viivat. Jos koko rivin haluaa pois näkyvistä, pitää ne piilottaa CSS:llä.
* Oletusvaraussääntö ja damaged-tilat. [Damaged-tilan näkyminen verkkokirjastossa #36](https://github.com/KohaSuomi/Finna-kehitysehdotukset/issues/36) on priorisoitu sijalle 2, mutta meillä näyttäisi olevan nyt toinen ratkaisu Finnan saatavuusnäkyvyyteen oletusvaraussäännön kautta. Laitoimme Finna-kehitysehdotuksen jäihin, kunnes asia käsitellään uudestaan. Ehkä damaged-arvo halutaankin mieluummin näkyvän ei-saatavilla. Vaskista laitettiin viestiä Finna-tukeen.
* [Versionvaihdon uusien ominaisuuksien](https://github.com/KohaSuomi/Koha-26x/wiki/Uutta-versiossa-26.xx) läpikäynti ja tallennus

[Palaa muistion alkuun](https://koha-suomi.fi/paakayttajat2026#viikko-50) - [Palaa sivun alkuun](/paakayttajat2026)

## Viikko 49

Aika: Ti 1.12.2026 klo 9.15<br />
Läsnä: Piia Semenoff ja Pirkko-Liisa Lauhikari (OUTI), Anneli Österman (Koha-Suomi), Kati Sillgren (Helle), Hanna Ikonen (Lumme), Reetta Pihlaja (Siilinjärvi), Erika Miettinen ja Elina Uotila (Kirkes), Janne Seppänen ja Lauri Hänninen (Lastu), Auli Rantasalo (Vaara), Tuomas Kunttu ja Roosa Väisänen (Kyyti)

**Yhteiset**
* [Konsoliin virheilmoitus cookiesta](https://github.com/KohaSuomi/Koha-26x/issues/140)
  * Tästä pitäisi jonkun kirjastolaisen olla yhteydessä Storiaan, ongelman kuvaus löytyy tiketistä. Viestin voi laittaa cc:llä Koha-Suomen tukisähköpostiin, jolloin joku kehittäjistä voi tarvittaessa olla vielä teknisenä tukena.  
* Versionvaihto
  * Onko ongelma vai ei: [Käsittele varausryhmänä -valinta näkyy myös nidevarausta tehdessä](https://github.com/KohaSuomi/Koha-26x/issues/148)
  * [IntranetUserCSS](https://github.com/KohaSuomi/Koha-26x/wiki/IntranetUserCSS):t käyty läpi. Wikiin on kirjattuna vain muuttuneet ja tarpeettomat rimpsut.
  * JS-rimpsujen osalta käykää omanne läpi ja jos niissä on ongelmia, huhuilkaa Versionvaihto-kanavalla, kenen tekemä se on ja kuka voisi sen korjata. Korjatun rimpsun voisi sitten laittaa [IntranetUserJS-kirjastoon](https://koha-suomi.fi/dokumentaatio/intranetuserjs/).

Lähtö Lapista (muutetaan tästä lähtien kiertäväksi aloitus, ensi kerralla OUTI, sitten Siili jne)

**OUTI**
* Varausjonojen priorisointitestaus vaatii uuden ohjeistuksen, kun noudettavana oleva varaus pitää siirtää noudettavaksi toiseen kirjastoon.
* Normi ylläpitoa ja tukitöitä.

**Lumme**
* Normaalia ylläpitoa.

**Siilinjärvi**
* Ei mainittavaa, sähköpostiviestien osaltakin on ilmeisesti palattu normaaliin.

**Kirkes**
* Normaalia ylläpitoa ja testailua.

**Lastu**
* Kehitetty tarkan haun tulossivulle toiminto, joka luo “Näytä niteet”-napin. Valitsemalla hakutuloksista tietueita checkboxilla ja klikkaamalla luotua nappia avautuu valittujen tietueiden nidelistaus Kohan nidehakuun. Toimii vasta 26.05-versiossa, lisätty IntranetUserJS-kirjastoon: [IntranetUserJS](https://koha-suomi.fi/dokumentaatio/intranetuserjs/#lis%C3%A4%C3%A4-tarkan-haun-hakutulokset-sivulle-nappi-jolla-tehd%C3%A4%C3%A4n-nidehaku-valituista-tietueista)
* Muuten normaalia ylläpitoa, käyty läpi omassa ylläpidossa olevat CSS:t ja JS:t versionvaihtoa varten.

**Vaara**
* Normaalia ylläpitoa

**Kyyti**
* Jos haluaa esim. esineissä näkymään kuvia, niin onko Kohassa mitään paikkaa kuvatiedostoille? - Ei ole, pitää olla jossain ulkoisessa järjestelmässä
* Kohan itsepalvelulainauksessa ei ole toiminnallisuutta saada palautuskuittia. Onko mahdollista saada? - Muilla kirjastoilla ei ole tarvetta tälle. Jos oikein tarpeellinen, niin tehdään kehitysehdotus, niin mietitään sitten toteutusta. 

[Palaa muistion alkuun](https://koha-suomi.fi/paakayttajat2026#viikko-49) - [Palaa sivun alkuun](/paakayttajat2026)

## Viikko 48

Aika: Ti 24.11.2026 klo 9.15<br />
Läsnä: Anni Mäki-Mantila (Vaski), Anneli Österman ja Emmi Takkinen (Koha-Suomi), Kati Sillgren (Helle), Maria Joona ja Pia Kusmin (Lappi), Erika Miettinen ja Elina Uotila (Kirkes), Hanna Ikonen (Lumme), Janne Seppänen ja Lauri Hänninen (Lastu), Roosa Väisänen ja Tuomas Kunttu (Kyyti), Auli Rantasalo (Vaara), Reetta Pihlaja (Siilinjärvi), Pirkko-Liisa Lauhikari, Katariina Pohto ja Piia Semenoff (OUTI)

**Yhteiset**
* Versionvaihto
  * [Paperisia noutoilmoituksia ei muodostu enää entiseen tapaan](https://github.com/KohaSuomi/Koha-26x/issues/142)
    * Muutos johtuu yhteisössä tehdystä muutoksesta, jossa asiakkaalle ei enää muodostu fallbackinä kirjettä, jos noutoilmoitukselle ei ole valittuna viestitystapaa (sms, email)
    * Muutos vaikuttaa myös Tulosta ilmoituksia -liitännäiseen, eli silläkään ei saa tulostettua varausten noutoilmoituksia, koska ilmoitukset eivät enää muodostu.
    * Koha-Suomi ehdottaa tilanteen korjaukseksi Suomi.fi Viestien käyttöönottoa kaikissa kimpoissa ennen versionvaihtoa.
  * [Kaikkien asiakastietojen haun esto](https://github.com/KohaSuomi/Koha-26x/issues/32)
    * Meidän toimesta tehty yhteisön tiketti on suljettu duplikaattina. Sen sijaan yhteisöstä löytyy tiketti [Bug 41048](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=41048) - Add ability to disallow empty patron searches via staff interface. Kuljetetaanko tässä versiossa vielä meidän korjausta vai testaanko yhteisön korjausta?
    * Yhteisön toiminto ei täysin estä tyhjää hakua, vaan haku onnistuu myös silloin, jos valitsee tyypin (asiakastyypin) tai kirjaston ja tekee haun.
  * Uusien ominaisuuksien -wikin läpikäynti 8.12.2026 viikkopalaverissa. Loput wikin osiot käydään läpi 15.12.2026 viikkopalaverissa. Esittelyt tallennetaan, joten ne pystyy katsomaan jälkikäteenkin, jos ei pääse mukaan.

Etelästä pohjoiseen

**Vaski**
* Joulukuun alkupuolella otetaan vielä kolmannessa Turun kirjastossa käyttöön uusi varaustennoutosysteemin. Kyseessä ensimmäinen omatoimikirjasto.

**Lappi**
* Lapin oma Kohan käyttäjäryhmä kokoontui viime viikolla ja siellä tehtyjä päätöksiä aletaan toteuttamaan.
* Versionvaihtoon valmistautumista.
* Normaalia ylläpitoa.

**Kirkes**
* Koulukirjastoista kyselty mahdollisuutta käyttää itsepalvelulainausta tabletilla. Suomessa ei ole käytetty, Elina voi tutkia asiaa. 
* Muuten normaalia ylläpitoa.

**Lumme**
* Laskuttaja toivonut, että noutomuistutusmaksussa asiakkaan Maksut-välilehdellä kävisi ilmi, että mitä niteitä maksu koskee. Jonkinlaista muistikuvaa oli, että asiasta olisi keskusteltu joskus. Yritetään etsiä asiaan liittyvää mahdollista tikettiä.

**Lastu**
* Normaalia ylläpitoa ja nextin läpikäymistä.

**Kyyti**
* laskutuslistan järjestys: ei näytä olevan eräpäivä, asiakkaan nimi eikä borrowernumber. Kouvolan laskuttaja toivoi, että olisi eräpäiväjärjestyksessä. Muista kimpoista ei tullut kannatusta, joten ei etene kehitysehdotukseksi.
* Tiedustelin, onkohan Oulun tai Hellen koulujen itsepalvelulainauksessa kosketusnäyttö vai tavallinen näyttö+hiiri. Oulussa on kosketusnäyttöjä.
* Suomi.fi-viestien aikataulu tuntuu kireältä, jos pitää saada ennen versiovaihtoa tehtyä. Kouvolan tietohallinto kysyi mahdollisuutta pitää palaveria jonkun toisen kunnan kanssa joka on jo viestit hoitanut.

**Vaara**
* kahden asiakkaan maksut eivät olleet siirtyneet Kohaan, Paytrailissa näkyivät, onneksi tapauksia ei enempää
* muuten normaalia ylläpitoa

**Siilinjärvi**
* Suomi.fi-käyttöönotto ei ole edennyt kunnassa, yritetään taas kysellä sen perään
* Paperisten noutoilmoitusten lakkaaminen ei kuitenkaan ole ylitsepääsemätön este, niitä on ollut vain vähän, ja henkilökuntaa ja asiakkaita tiedottomalla ne vähätkin saadaan aika hyvin loppumaan. Henkilökuntaa on jo muistuteltu asiasta.
* Muuten ei mitään erikoista.

**OUTI**
* Normi ylläpitoa ja tukitöitä.


[Palaa muistion alkuun](https://koha-suomi.fi/paakayttajat2026#viikko-48) - [Palaa sivun alkuun](/paakayttajat2026)

## Viikko 47

Aika: Ti 17.11.2026 klo 9.15<br />
Läsnä: Leena Kinnunen ja Pia Kusmin (Lappi), Hanna Ikonen (Lumme), Kati Sillgren (Helle), Anneli Österman, Pasi Kallinen ja Lari Strand (Koha-Suomi), Piia Semenoff ja Pirkko-Liisa Lauhikari (OUTI), Janne Seppänen ja Lauri Hänninen (Lastu), Auli Rantasalo (Vaara), Elina Uotila ja Erika Miettinen (Kirkes), Roosa Väisänen ja Tuomas Kunttu (Kyyti)

**Yhteiset**
* Versionvaihto
  * [Uudet käyttäjäoikeudet](https://github.com/KohaSuomi/Koha-26x/issues/137): Miten toimitaan uusien view_checkout_history ja view_holds_history -käyttäjäoikeuksian kanssa, kun ne asetetaan päivityksessä automaattisesti kaikille, joilla on edit_borrowers-oikeus?
    * Jotta laina- ja varaushistoria näkyisi, pitää päällä olla intranetreadinghistory ja IntranetReadingHistoryHolds-asetukset. Pelkät käyttäjäoikeudet eivät tuo historiatietoja näkyville.
    * Onko jollain kimpalla aikomus laittaa lainahistorian näkyminen päälle ja sallia sen näyttäminen käyttäjäoikeudella esim. kotipalvelua tekeville? (Ennen Koha-aikaa osalla tämä oli mahdollista)
    * Olisiko turvallisinta, jos kenellekään ei aseteta noita kahta käyttäjäoikeutta?
    * Päätökset kirjattiin tiketiin.
* [Asiantuntijaryhmän kokous 10/2026](https://koha-suomi.fi/asiantuntijaryhma2026#esityslista-102026) - muistio vielä kesken tämän kokouksen aikaan

Pohjoisesta etelään

**Lappi**
* Siivottu pois vanhoja viestipohjia
* Normaalia ylläpitoa

**Lumme**
* Normaalia ylläpitoa.

**OUTI**
* Normaalia ylläpitoa.

**Lastu**
* Tullut toive, että aktiivisten varausten näyttäminen koskisi perustiedot-sivun lisäksi myös muita tietueen alasivuja, erityisesti niteet-sivua. Puhuttiin, että voisi tehdä versionvaihdon yhteydessä mikäli ehtii. Tehty tiketti: https://github.com/KohaSuomi/Koha-26x/issues/143
* Muuten normaalia ylläpitoa

**Vaara**
* On ollut asiakkaan vanhan varauksen selvittelyä
* Normaalia ylläpitoa

**Kirkes**
 * Lanuilta tullut toive satukasseista, jossa voisi hyödyntää nidepaketteja. Tutkitaan siis nidepakettien käyttöönottomahdollisuutta Kirkes-kimpassa.
 * [Yhteisön tiketti](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=41660) järjestelmäasetusten UpdateNotForLoanStatusOnCheckin/UpdateNotForLoanStatusOnCheckout tekemien tilamuutosten lokittamisesta on edennyt needs signoff -tilaan. Elina testaa jossain vaiheessa.

 **Kyyti**
 * Normaalia ylläpitoa.


[Palaa muistion alkuun](https://koha-suomi.fi/paakayttajat2026#viikko-47) - [Palaa sivun alkuun](/paakayttajat2026)

## Viikko 46

Aika: Ti 10.11.2026 klo 9.15<br />
Läsnä: Leena Kinnunen ja Pia Kusmin (Lappi), Iina Niemi (Vaski), Anneli Österman ja Lari Strand (Koha-Suomi), Lotta Juvonen ja Kati Sillgren (Helle), Piia Semenoff ja Pirkko-Liisa Lauhikari (OUTI), Reetta Pihlaja (Siilinjärvi), Janne Seppänen ja Lauri Hänninen (Lastu), Hanna Ikonen (Lumme), Erika Miettinen ja Elina Uotila (Kirkes) Hanna Hyttinen ja Auli Rantsalo (Vaara), Roosa Väisänen (Kyyti)

**Yhteiset**
* [Viikon 46 päivitys](https://github.com/KohaSuomi/Koha/discussions/2571)
* [Uutta versiossa 26.xx](https://github.com/KohaSuomi/Koha-26x/wiki/Uutta-versiossa-26.xx) -wiki suunnilleen "valmis"
  * sovitaan uusien ominaisuuksien, järjestelmäasetusten, käyttäjäoikeuksien yms läpikäynti myöhemmin.
    
 Etelästä pohjoiseen

**Vaski**
* Normaalia ylläpitoa

**OUTI**
* Normaalia ylläpitoa ja versiovaihtotestailua
  
**Lappi**
* Suomi.fi-viestien kuittipohjat työn alla
* Lapinkirjasto.finna.fi:n uudistus alkamassa (Leena ja Pia myös Finnan pääkäyttäjiä)
* Normaalia ylläpitoa

**Siilinjärvi**
* Ei mainittavaa

**Lastu**
* Selvitelty tapausta jossa asiakkaalla oli ollut lainassa neljä nidettä jo kahden vuoden ajan ilman, että ne olivat näkyneet laskutustyökalussa. Tehty tiketti: https://github.com/KohaSuomi/Koha/issues/2573
* Testailtu uuden SIP-rajapinnan ja hallintapaneelin toimivuutta, pyydettiin olisiko mahdollista pyöräyttää tuotannossa olevat automaatit myös nextille, jotta voidaan tutustua ennakkoon miten niiden asetukset konvertoituvat tuonne hallintapaneeliin. Tiketti tästä: https://github.com/KohaSuomi/Koha-26x/issues/133

**Lumme**
* Normaalia ylläpitoa.

**Kirkes**
* Sanaston käyttötilastoraportin työstöä. Raportin yksityiskohdat ovat vielä työn alla, mutta ainakin siihen pitää saada kaikki kirjoittajat ja kääntäjät näkyville eikä vain päätekijää.
* Ei muuta mainittavaa. 

**Vaara**
* Outokummun kirjasto meni kiinni hyllyremontin takia ja siirsimme Kohassa aineistot ei lainattavaan tilaan sekä kaikki varaukset keskeytettiin. Kuljetustilaan ehtineet varaukset peruttiin ja varmistettiin kyseisten varausten paikka jonon kärjessä.
* Kotipalvelu omatoimiasiakas asiakastyypille on tehty tuotanoon omat laina- ja maksusäännöt.
* Hanna jää lomalle ja on poissa 12.11-8.12. Vaaran pääkäyttäjistä Auli ja Irina päivystävät.

**Kyyti**
* Normaalia ylläpitoa.


[Palaa muistion alkuun](https://koha-suomi.fi/paakayttajat2026#viikko-46) - [Palaa sivun alkuun](/paakayttajat2026)

## Viikko 45

Aika: Ti 3.11.2026 klo 9.15<br />
Läsnä: Leena Kinnunen ja Pia Kusmin (Lappi), Kati Sillgren (Helle), Anni Mäki-Mantila (Vaski), Katariina Pohto, Piia Semenoff ja Pirkko-Liisa Lauhikari (OUTI), Reetta Pihlaja (Siilinjärvi; kokouksen alkuosa), Anneli Österman ja Emmi Takkinen (Koha-Suomi), Tuomas Kunttu ja Roosa Väisänen (Kyyti), Erika Miettinen ja Elina Uotila (Kirkes), Hanna Hyttinen (Vaara), Janne Seppänen ja Lauri Hänninen (Lastu)

**Yhteiset**
* [Viikon 45 päivitys](https://github.com/KohaSuomi/Koha/discussions/2567)
  * [Uusi aineistotyyppi Palapeli](https://github.com/KohaSuomi/Koha/issues/2543). Lisätty seuranta, johon lisätty rasti niille kimpoille, joiden arveltu tehneen kaikki tarvittavat määritykset, myös jälkikäteen mainitun OKM-liitännäiseen tarvittavan määrityksen. Tarkistetaan loput kokouksen aikana.
    * Sovitaan myös muutosajojen ajankohdat.
    * Onko tarvetta tietueiden (manuaalisille) korjauksille ennen muutosajoja?
* [Kohan ohje suomeksi päivitys versioon 26.05](https://github.com/KohaSuomi/Koha-26x/issues/130)
  * sovitaan päivitysvastuut ja -aikataulu
* [Uutiskirje 2/2026](https://github.com/KohaSuomi/Koha/discussions/2568)
* Sovittiin uusi ILL_STATUS_ALIAS-arvo UNAVAILABLE / Ei saatavilla

Pohjoisesta etelään

**Lappi**
* Normaalia ylläpitoa

**Vaski**
* Normaalia ylläpitoa

**OUTI**
* Varausten priorisoinnin toinen kokeilujakso katkaistaan viikon jälkeen, koska ongelmat verkkokirjastossa jatkuvat. Pudotimme LocalHoldsPriorityMaxHolds-asetuksen 20 --> 10 jo aloituspäivänä, mutta ajan kuluessa latausajat vielä kasvoivat niin, että suosituin varaus antoi vain aikakatkaisua. Testaamme parannuksia saatavuuslaskentaan.
* Keskustelua Finnan kirjastokortti-osiosta.
* OUTIssa toivottiin uutta auktorisoitua arvoa kaukolainolle, jolla voi määritellä perutun kaukolainapyynnön, jota ei tilata asiakkaalle siitä syystä, että esim. tietuetta ei ole olemassa tai nidettä ei saa mistään. Muokataanko CANCELLED-arvoa vai tehdäänkö uusi?
  * tehdään uusi arvo UNAVAILABLE: Ei saatavilla ja lisätään se kaukolainauksen käyttöönotto-ohjeeseen
 
**Siilinjärvi**
* Ei mainittavaa

**Kyyti**
* Eilen on otettu käyttöön Broomworkin Hankintakanava. Ensimmäiset tilaukset on tehty ja ovat tulleet onnistuneesti Kohaan.

**Kirkes**
* Sähköpostilla oli tullut viesti EditX-tilaussanoman käsittelyn ongelmista, mutta aamulla tarkastaessa kaikki viestit olivat OK-tilassa, eli käsittely oli saatu suoritettua loppuun ennen kuin pääkäyttäjät ehtivät tutkia asiaa.  
* Muuten normaalia ylläpitoa.

**Vaara**
* Varausten saapumisilmoitusten tekstiviesti lähetyksissä on ollut jälleen ongelmaa, osa asiakkaista on saanut viestin uudestaan ja osa ei ole saanut viestejä ollenkaan. Kohassa viestit näkyvät lähteneen oikein, joten asiasta otettiin uudelleen yhteyttä palvelun tarjoajaan ja vika on jälleen Link Mobilityssä.
* Vaarassa ollaan muuttamassa käyttökieltoa koskemaan koko organisaatiota yksittäisen toimipisteen sijaan esimerkiksi omatoimen käyttö olisi estettävä kaikissa alueen toimipisteissä eikä vain siinä josta käyttökielto on saatu. Samalla käyttökielto tulisi myös estämään aineistojen lainaamisen alueen kirjastoista määritetyksi ajaksi. Testaamme Kohan virkailijaliittymässä määritettävää lainauskieltoa.

**Lastu**
* Normaalia ylläpitoa
  
[Palaa muistion alkuun](https://koha-suomi.fi/paakayttajat2026#viikko-45) - [Palaa sivun alkuun](/paakayttajat2026)

## Viikko 44

Aika: Ti 27.10.2026 klo 9.15<br />
Läsnä: Katariina Pohto, Piia Semenoff ja Pirkko-Liisa Lauhikari (OUTI), Hanna Hyttinen (Vaara), Maria Joona ja Pia Kusmin (Lappi), Lotta Juvonen ja Kati Sillgren (Helle), Hanna Ikonen (Lumme), Reetta Pihlaja (Siilinjärvi), Tuomas Kunttu ja Roosa Väisänen (Kyyti), Erika Miettinen ja Elina Uotila (Kirkes), Janne Seppänen ja Lauri Hänninen (Lastu), Anneli Österman ja Johanna Räisä (Koha-Suomi)

**Yhteiset**
* [Viikon 44 päivitys](https://github.com/KohaSuomi/Koha/discussions/2541)
  * Viimeinen viikkopäivitys tuotantoon tehdään ensi viikolla, joten jos vielä on jotain testattavia, jotka haluatte tuotantoon ennen sen jäädytystä, niin nyt on viimeiset hetket testailla niitä.
* Nextit ovat nyt käytettävissä, kannattaa huomioida, että kaikkia Koha-Suomen toimintoja ei ole vielä tuotu eli kaikki ei vielä toimi
  * liitännäiset on asennettu, mutta ne eivät välttämättä toimi oikein, koska niitäkään ei ole vielä tuoto versioon 26
  * Varausten prioriteetit ovat priorisoinnin jäljiltä tietokannassa muuta kuin mitä käyttöliittymä väittää niiden olevan. Eli uusi tehty varaus voi mennä varausjonon kärkeen, koska olemassa olevan varauksen prioritetti saattaa olla oikeasti esim. 127, eikä 1 kuten käyttöliittymä väittää sen olevan. Tämä on tuttu "ongelma" vuosien varrelta testeiltä ja nexteiltä.
* [Asiantuntijaryhmän muistio 9/2026](https://koha-suomi.fi/asiantuntijaryhma2026#muistio-92026) (kokouksen aikaan vielä julkaisematon)
  * [Uusi aineistotyyppi Palapeli](https://github.com/KohaSuomi/Koha/issues/2543)
* Jitsin kokoushuoneiden maksimiaika nykyään 1 tunti 35 minuuttia. Sen jälkeen osallistuja heitetään muutamien sekuntien jälkeen ulos, eikä samaan huoneeseen pääse liittymään samantien uudelleen. Jos näin käy, niin lisätkää huoneen nimen perään numero 2, jolloin syntyy uusi huone.

Etelästä pohjoiseen

**OUTI**
* Oulun ulkopuolisilla kimpan kunnilla on ollut kompastuskivenä ensi vuoden lasten ja nuorten ostoskorien määritykset hankintaportaaliin ja aineistotoimittajien verkkokauppoihin nyt kun OUTIssa on lapsilla ja nuorilla omat hyllypaikat. Etukäteisohjeistuksista huolimatta korien määritykset ovat olleet monien kuntien ostoskoreissa väärin. Määrityksiä on korjattu ja virheeseen päätyneitä tilauksia lähetetty uudestaan Kohaan. Nyt näyttää, että virheeseen päätyneitä sanomia ei ole enää tullut.
* Asiakaspalvelusta tuli ihmettelyä, kun Kohan tai selaimen välilehden jumitilanteessa tallentuneet varaukset olivat tallentuneet varausjonon ensimmäiseksi. Tiketti: https://github.com/KohaSuomi/Koha/issues/2544
* Varausten priorisoinnin toinen kokeilujakso aloitetaan tänään.

**Vaara**
* Asiakkaille lähtevissä varausten noutoilmoitus tekstiviesteissä oli häiriötä muutamana päivänä. 16 ja 17.10 asiakkaille ei lähtenyt varausten noutoilmoituksia tekstiviestitse ollenkaan, kun taas 20.10 asiakkaille lähtevästä yhdestä noudettavasta varauksesta tuli pahimmillaan 5 samaa viestiä. Vika johtui Link Mobilitystä.
* Normaalia ylläpitoa.

**Lappi**
* Normaalia ylläpitoa

**Lumme**
* Ei mainittavaa.

**Siilinjärvi**
* Tekoälyavustajan hankinta etenee.
* Jälkikäteen tarkistettu LinkMobilityltä, että epäonnistuneet tekstiviestit 20.10. on lähetetty uudelleen, vaikka Koha näyttää ne edelleen failed-tilassa.

**Kyyti**
* Kyyti-Nextin Finnan saatavuustiedot eivät toimi. - Lari katsoo jossain vaiheessa.
* Ensi vuonna Kouvolaan tuleva Tavarakirjasto ei toimi kaupungin tiloissa eikä verkossa. Rajaako tämä lainaustapavaihtoehtoja: Kohan itsepalvelulainaus tai lainausautomaatti? - Ei pitäisi rajata, ei ole ip-vaatimuksia.

**Kirkes**
* Keravalta kysytty mahdollisuutta pilotoida [Sanaston käyttötilastoja](https://github.com/KohaSuomi/Koha/issues/2083). Lähdetään viemään asiaa eteenpäin Sanaston kanssa.
* Kirkes-johtoryhmä kiinnostunut selvittämään, kuinka paljon niteitä palautuu eri kirjastoihin kuin mistä ne on lainattu. Elinalla raportti työlistalla, mutta jos vastaavaa on tutkittu muualla, muidenkin raportit kiinnostavat.
* Lastun mainitsema toisen muistutuksen muokkaaminen laskumaiseksi herättänyt kiinnostusta, ja mielellämme kuulemme käyttökokemuksia.
* Konversiossa on muodostunut asiakkaille paljon rajoitteita, joissa ei ole muuta selitettä kuin "lainaus estetty". Tutkitaan asiaa tarkemmin.   

**Lastu**
* Normaalia ylläpitoa.

[Palaa muistion alkuun](https://koha-suomi.fi/paakayttajat2026#viikko-44) - [Palaa sivun alkuun](/paakayttajat2026)

## Viikko 43

Aika: Ti 20.10.2026 klo 9.15<br />
Läsnä: Auli Rantasalo (Vaara) Iina Niemi (Vaski), Katariina Pohto, Piia Semenoff ja Pirkko-Liisa Lauhikari (OUTI), Erika Miettinen (Kirkes), Maria Joona ja Pia Kusmin (Lappi), Anneli Österman ja Pasi Kallinen (Koha-Suomi), Kati Sillgren (Helle), Roosa Väisänen (Kyyti)

**Yhteiset**
* [Viikon 43 päivitys](https://github.com/KohaSuomi/Koha/discussions/2534)
* next-kantojen siirto versioon 26.05 on aloitettu. Kaikkia kantoja ei voida tehdä kerralla, vaan tietokannat jaetaan kahteen erään.
* Keskusteltiin, että kimpoissa voi halutessa ottaa käyttöön uuden kadonnut/LOST-arvon noutamattomille varauksille, jos ne on kadonnut varausten noutohyllystä. Nämä haluttiin erottaa avohyllyistä kadonneista niteistä.
  * Arvon kuvaukseksi voi laittaa esim. "Kadonnut noutamaton varaus".
  * Arvon tunnus riippuu siitä, mitä LOST-arvoja kimpassa on jo ennestään käytössä ja mikä on seuraava vapaa arvo.

Pohjoisesta etelään

**Vaara**
* normaalia ylläpitoa

**Vaski**
* normaalia ylläpitoa

**OUTI**
* OUTIsta tehdään kehitysehdotustiketti Kohan itsepalvelutoimintoon, että ohjelma antaisi huomautuksen palautustilanteessa, jos nide ei saa jäädä palautuskirjastoon, vaan se pitää laittaa kuljetukseen esim. kotikirjastoon tai teoksesta on varaus toisessa kirjastossa. https://github.com/KohaSuomi/Koha/issues/2536

**Kirkes**
 * Ei erityistä huomioitavaa.

**Lappi**
* Normaalia ylläpitoa, hiljaista on ollut.

**Kyyti**
* Normaalia ylläpitoa.

[Palaa muistion alkuun](https://koha-suomi.fi/paakayttajat2026#viikko-43) - [Palaa sivun alkuun](/paakayttajat2026)

## Viikko 42

Aika: Ti 13.10.2026 klo 9.15<br />
Läsnä: Janne Seppänen (Lastu), Pia Kusmin (Lappi), Elina Uotila ja Erika Miettinen (Kirkes), Anni Mäki-Mantila (Vaski), Hanna Ikonen (Lumme), Anneli Österman ja Emmi Takkinen (Koha-Suomi), Reetta Pihlaja (Siilinjärvi), Kati Sillgren (Helle), Tuomas Kunttu ja Roosa Väisänen (Kyyti), Katariina Pohto, Piia Semenoff ja Pirkko-Liisa Lauhikari (OUTI), Hanna Hyttinen ja Auli Rantasalo (Vaara)

**Yhteiset**
* [Viikon 42 päivitys](https://github.com/KohaSuomi/Koha/discussions/2526)
* [Lokakuun huoltotiedote](https://github.com/KohaSuomi/Koha/discussions/2524)
* Hyllytarkenne
  * Voidaanko hyllytarkenne eriyttää omaksi sarakkeekseen Kokoelmat-taulussa?
  * Päätös: voidaan eriyttää
* Vahvalla tunnistautumisella asiakkaaksi rekisteröitymisen työryhmä. Onko kaikki halukkaat ilmoittautuneet?

Etelästä pohjoiseen

**Vaski**
* Satakirjastoista Pertti Karjalainen työvaihdossa Turussa tämän viikon, tutustuu Kohaan ja pääkäyttäjien työskentelyyn.
* Kyseltiin, onko kannatusta kehitysehdotukselle, jossa tietue-sivulle lisättäisiin tieto aktiviisten varausten määrästä. Muut kimpat kannattivat, Mikko teki tiketin https://github.com/KohaSuomi/Koha/issues/2527.

**Lastu**
* Viety kolme uutta raporttia raporttikirjastoon:
  * [Kaukolainojen tarkastusraportti](https://koha-suomi.fi/dokumentaatio/raporttikirjasto/#kaukolainojen-tarkastusraportti)
  * [Varausten lokitietojen tarkastelutyökalu](https://koha-suomi.fi/dokumentaatio/raporttikirjasto/#varausten-lokitietojen-tarkasteluty%C3%B6kalu)
  * [Listan paikalla olevat niteet sijaintikirjaston mukaan](https://koha-suomi.fi/dokumentaatio/raporttikirjasto/#listan-paikalla-olevat-niteet-sijaintikirjaston-mukaan)
 
**Lappi**
* Tieto- ja kaunoluokka fasetit lisätty vihdoin.
* Damaged-arvojen siivousta.
* Muutoin normaalia ylläpitoa.

**Kirkes**
 * Aikakauslehtien parissa työskentelevältä tullut kysymys lehtinumeroiden näkymisestä tiedonhaussa. Kirkes-Kohassa esim. Vauhdin maailma -lehtitietueella lehdet ovat järjestyneet niin, että ylimpänä ovat Keravan kaikki vuonna 2026 saapuneet numerot ja sen jälkeen Tuusulan kaikki numerot. Lehtinumeroiden pitäisi järjestyä niin, että ylimpänä olisivat kaikkien kirjastojen numerot hankinnan käsittelypäivän mukaan numerojärjestyksessä. Lehdet järjestyvät niteen "Julkaistu" -sarakkeen päivämäärän mukaan, joka kuitenkin esimerkiksi Vauhdin maailman niteillä Erikan tutkimusten perusteella vaikutti oikealta. Jos lehden numeroa muuttaa sen sijaan, että lisäisi numeron "Ohita numeroita"-toiminnolla, voi tällä olla vaikutusta myös tulevien lehtien numerointiin. Tutkitaan vielä asiaa.
* Virkailija kysynyt, voisiko Koha hyllyvarausta palautettaessa huomauttaa, jos nide on jo noutokirjastossaan hyllyssä. Asia on ollut keskustelun aiheena jo aiemmin ja on todettu, että sitä ei lähdetä edistämään. Varausten priorisointi voisi olla tärkeämpi kehittämisen kohde.

**Lumme**
* Normaalia ylläpitoa.

**Siilinjärvi**
* Saatu tarjous verkkokirjaston tekoälyavustajan käyttöönotosta, neuvottelut ensi viikolla.
* Ei muuta mainittavaa.

**Kyyti**
* Mistä näkee edellisen lainaajan, kun old_issues-taulussa oli Anonyymi Tilastoasiakas? - Statistics-taulusta.
* Kyselin OKM-pluginin [tiketistä 26](https://github.com/KohaSuomi/koha-plugin-OKM-stats/issues/26). Ehtiikö se valmiiksi ennen tuotannon jäädytystä? Se kuitenkin vaikuttaa jo kuluvan vuoden tilastoihin niissä kimpoissa, joissa kaukolainaosio on ollut tämän vuoden jo käytössä. Tarvittaisi toinen testaaja. Kirkes ilmoittautui.

**OUTI**
* Kuntiin on annettu tehtäväksi korjata Kassun tekemän raportin avulla virheelliset signumit, jotka eivät tarttuneet signumien muutosajoon, joka tehtiin OUTIssa kesäkuun alussa.
* Onkohan nykyisen asiakasvarmenteen voimassaoloaika vielä selvinnyt? Oulussa suunnitellaan varmenteen automaattista asennusta käyttäjille Istekin toimesta.
* Uusi varausten priorisoinnin testijakso 27.10. alkaen. Jakson kesto 4 viikkoa, mutta voidaan keskeyttää aikaisemmin jos vaikuttaa vielä liikaa verkkokirjaston toimintaan.

**Vaara**
*Normaalia ylläpitoa
*Vaarassa oli tullut kysymystä hyllyvarauslistan tarkemmasta suodatuksesta koskien tiettyjä toimipisteitä ja hyllypaikkoja, tämän hetkinen suodatus ei kerro suoraan niteen tarkkaa hyllypaikkaa jos nidettä on saatavissa useissa kirjastoissa eri hyllypaikoilla. Vaarassa mietittiin nide huomautuksen mahdollista käyttöä koskien pääkirjaston varaston niteitä, jotta ne olisi helpompi suodattaa näkyviin.

[Palaa muistion alkuun](https://koha-suomi.fi/paakayttajat2026#viikko-42) - [Palaa sivun alkuun](/paakayttajat2026)

## Viikko 41

Aika: Ti 6.10.2026 klo 9.15<br />
Läsnä: Leena Kinnunen, Pia Kusmin ja Maria Joona (Lappi), Kassu Pohto, Piia Semenoff ja Pirkko-Liisa Lauhikari (OUTI), Reetta Pihlaja (Siilinjärvi), Hanna Ikonen (Lumme), Anneli Österman ja Johanna Räisä (Koha-Suomi), Tuomas Kunttu ja Roosa Väisänen (Kyyti), Erika Miettinen ja Elina Uotila (Kirkes), Kati Sillgren (Helle), Hanna Hyttinen (Vaara), Janne Seppänen (Lastu)

**Yhteiset**
* [Viikon 41 päivitys](https://github.com/KohaSuomi/Koha/discussions/2518)
* [Yhteiset testitietokannat työn alla](https://github.com/KohaSuomi/Koha/issues/2505)
* Koha-seminaarin pe 18.9.2026 diasarjat ja linkit tallenteisiin on nyt lisätty Koha-Suomen verkkosivuille: Ohjeita -> Koulutukset -> Seminaarit ja klinikat -> Koha-seminaari 18.9.2026. [Tässä myös suora linkki](https://koha-suomi.fi/dokumentaatio/koulutukset/#koha-seminaari-1892026). 

Pohjoisesta etelään

**Lappi** 
* Lapin kirjaston yhteisrekisterinpitäjyyssopimus työn alla, työtä vetää Rovaniemen tietohallinto ja tietosuojavastaava. 
* Paytrailin maksu ei ole siirtynyt Kohaan, selvitettävä miten Rovaniemellä toimitaan maksun suhteen. 
* Muuten normaalia ylläpitoa

**OUTI**
* Käyttäjältä tuli ihmettelyä, kun saksalaisesta s-kirjainmerkistä ß:stä signum-liitännäinen muodostaa kaksi tavallista s:ää, jolloin pääsanaan tulee neljä kirjainta pääsanasta, esim. tekijästä Neßhöver, Nanna. Tiketti: https://github.com/KohaSuomi/Koha/issues/2519

**Siilinjärvi**
* Ei mainittavaa
* Odotetaan kiinnostuneena Kyytin kokemuksia Hankintakanavasta

**Lumme**
* Suomi.fi-viestit otettiin tuotannossa käyttöön tänään.
* Normaalia ylläpitoa.

**Kirkes**
* Normaalia ylläpitoa.

**Vaara**
* Normaalia ylläpitoa.

**Lastu**
* Pohdittu uuden kirjastoyksikön perustamista Lahteen kirjastoauton varastolle ja tiedusteltiin käytäntöjä muualta, jotta nähtäisiin reaaliajassa mitkä niteet ovat oikeasti kirjastoauton kyydissä
* Muuten normaalia ylläpitoa


[Palaa muistion alkuun](https://koha-suomi.fi/paakayttajat2026#viikko-41) - [Palaa sivun alkuun](/paakayttajat2026)

## Viikko 40

Aika: Ti 29.9.2026 klo 9.15<br />
Läsnä: Iina Niemi (Vaski), Reetta Pihlaja (Siilinjärvi), Hanna Ikonen (Lumme), Maria Joona, Leena Kinnunen ja Pia Kusmin (Lappi), Lotta Juvonen, Kati Sillgren (Helle), Erika Miettinen ja Elina Uotila (Kirkes), Anneli Österman, Pasi Kallinen ja Lari Strand (Koha-Suomi), Katariina Pohto, Piia Semenoff ja Pirkko-Liisa Lauhikari (OUTI), Tuomas Kunttu ja Roosa Väisänen (Kyyti), Lauri Hänninen (Lastu), Hanna Hyttinen (Vaara)

**Yhteiset**
* [Viikon 40 päivitys](https://github.com/KohaSuomi/Koha/discussions/2510)
* String freeze eli tuotannon jäädytys aloitetaan marraskuussa.
  * Viimeinen tuotannon päivitys ennen versionvaihtoa tehdään viikolla 45 eli 3.11.2026.
  * Jos testattavissa on korjauksia/ominaisuuksia, jotka halutaan tuotantoon ennen versionvaihtoa, pitää ne testata ennen jäädytyksen alkua. Eli kannattaa nyt katsella testattavia sillä silmällä ja käyttää aikaa tarvittavien korjausten/muutosten testaamiseen.

Etelästä pohjoiseen

**Vaski**
* Normaalia ylläpitoa

**Siilinjärvi**
* Ei mitään uutta

**Lumme**
* Uusille harjoittelijoille tehty tunnuksia.
* Palvelunestohyökkäyksen jälkimainingeissa oli tullut tapaus, jossa asiakkaalle oli palautuksen jälkeen mennyt sama kirja uudelleen lainaan ja hänen maksukertymänsä ei täsmännyt yhdessä Kohan ja hänen saamansa palautusmuistutuksen kanssa. Asiaa tutkitaan ja tehdään asiasta tarvittaessa tiketti.

**OUTI**
* Asiakkailta tullut Haukiputaan kirjastoon palautetta, etteivät ole saaneet varausten noutoilmoituksia tekstiviestinä. Ainakin 16.9. illalla on tullut palautetta, että tekstiviesti ei ole mennyt perille, vaikka Kohassa näkyi, että viesti on lähetenyt Kohasta. Viikolla 39 Haukiputaan kirjastossa on ainakin 3 asiakasta sanonut, ettei ole saanut tekstiviestiä. Yksi asiakas, jolle ei viesti ole mennyt, on borrowernumber=73999. Kohassa oleva epäonnistuneiden tekstiviestien raportti ei näyttänyt tavallista enempää tuloksia. Muista kirjastoista ei ole tullut palautetta viestiongelmista. 
* Puolivälinkankaan kirjasto avattu ma 28.9.2026. Ei vaatinut Koha-tuelta suuria työponnistuksia.
* OUTIssa oltaisiin kiinnostuneita ottamaan käyttöön PIN-koodin muodostamiseen liittyvä JS-rimpsu, joka estää helposti arvattavat PIN-koodit ja määrityksistä, joka mahdollistaisi pidemmän kuin neljä numeroa pitkän olevan PIN-koodin. Kysytään määrityksiä suoraan Vaskista.

**Lappi**
* Ei mitään erityistä, normaalia ylläpitoa.

**Kirkes**
* Ei mainittavaa. 

**Kyyti**
* Emottomat osakohteet siivottu pois

**Lastu**
* Nidehaun jaettavan linkin ongelmat, esim. tilat ja räätälöidyt hakuehdot rikkoutuvat. Testataan tulevassa testiversiossa ja tiketöidään viimeistään sitten mikäli edelleen rikki.

**Vaara**
* Tuotantoon lisätty asiakasviestin ilmoitusasetukset taulukkoon boldaukset riveille, jotka haluttiin helpommin huomattaviksi.
* Normaalia ylläpitoa


[Palaa muistion alkuun](https://koha-suomi.fi/paakayttajat2026#viikko-40) - [Palaa sivun alkuun](/paakayttajat2026)

## Viikko 39

Aika: Ti 22.9.2026 klo 9.15<br />
Läsnä: Erika Miettinen (Kirkes), Maria Joona ja Pia Kusmin (Lappi), Anneli Österman ja Emmi Takkinen (Koha-Suomi), Pirkko-Liisa Lauhikari, Katariina Pohto ja Piia Semenoff (OUTI), Janne Seppänen (Lastu), Lotta Juvonen, Kati Sillgren (Helle), Hanna Ikonen (Lumme), Hanna Hyttinen ja Auli Rantasalo (Vaara), Reetta Pihlaja (Siilinjärvi)

**Yhteiset**
* [Viikon 39 päivitys](https://github.com/KohaSuomi/Koha/discussions/2500)
* [Palautekysely Koha-seminaarista](https://github.com/KohaSuomi/Koha/discussions/2501)
* [Tiedote palvelunestohyökkäyksestä](https://github.com/KohaSuomi/Koha/discussions/2502)
* [Asiantuntijaryhmän muistio 8/2026](https://koha-suomi.fi/asiantuntijaryhma2026#muistio-82026)

Pohjoisesta etelään

**Kirkes**
 * Esitetty toivomus sessiokohtaisesta lainauskuitista, eli että "Tänään lainatut" - ja "Kaikki lainat" -kuittien sijasta asiakkaalle saisi tulostettua kuitin, jossa on kyseisen lainauskerran lainat. Tällainen olisi kätevä esimerkiksi useamman kerran päivässä asioiville ryhmille ja asiakkaille, jotka ovat saattaneet uusia lainojaan aiemmin samana päivänä. Tähän liittyen löytyi tiketti Bugzillasta: https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=34210

**Lappi**
* Normaalia ylläpitoa

**Lastu**
* Tehtiin kehitysehdotus, että Kohassa voitaisiin määrittää verkkokirjastoon välitettävät asiakkaan viestiasetukset. Tämä helpottaisi tilannetta varsinkin Finna.fi-näkymän kanssa, mutta myös kimppojen omissa verkkokirjastoissa. Tiketti: https://github.com/KohaSuomi/Koha/issues/2504

**Lumme**
* Viime viikolla käytetyn varalainauksen jäljiltä oli todennäköisesti Kohaan mennyt lainaan vanhoja lainoja, joissa eräpäivä oli mennyt neljä vuotta taaksepäin.
* Kaukolainamoduuli olisi tarkoitus ottaa käyttöön syksyn aikana ja tätä aletaan pikkuhiljaa valmistelemaan.

**Vaara**
* Vaarassa huomattiin, että verkkokirjaston uutuuslistalle on noussut vanhoja niteitä jotka on hankittu pitkä aika sitten. Tämä ongelma koski vain tietueita joilla yksi nide ja kyseisten niteiden tilassa oli tapahtunut joku muutos.
* Pääkirjastolla huomattiin, että joiltakin uudemmilta asiakaspalvelupisteen koneilta puuttui varalainausjärjestelmä, mutta nyt ohjelmat on asennettu myös puuttuville koneille.

**Siilinjärvi**
* Edellisviikon palvelunestohyökkäykestä selvittiin ilmeisesti vähällä ja asiakaspalautetta on tullut tuskin lainkaan.
* Muuten tavallista.

**OUTI**
* OUTI kartoittaa kaikkien kimppojen damaged-arvot. Yritämme edistää damaged-tilassa olevien niteiden näkymistä saatavana verkkokirjastossa. [Damaged-tilojen näkyminen verkkokirjastossa
 #36](https://github.com/KohaSuomi/Finna-kehitysehdotukset/issues/36)
* Asiakas oli ottanut yhteyttä oudon varauksen noutoilmoituksen vuoksi. Ko. asiakas oli saanut päälle noutoilmoitusten koosteviestin. Tutkimme asiaa, ja löytyi 3 muuta asiakasta, joilla se oli myös päällä. Koosteet oli laitettu päälle APIn kautta, oletamme että Finna.fi:n puolella verkkokirjaston sijaan. Toivoimme näiden asetusten piilottamista Finnasta, mutta Lastun kehitysehdotus hoitaisi ongelman myös.


[Palaa muistion alkuun](https://koha-suomi.fi/paakayttajat2026#viikko-39) - [Palaa sivun alkuun](/paakayttajat2026)

## Viikko 38

Aika: Ti 15.9.2026 klo 9.15<br />
Läsnä: Anneli Österman (Koha-Suomi), Iina Niemi (Vaski), Katariina Pohto, Piia Semenoff ja Pirkko-Liisa Lauhikari (OUTI), Lotta Juvonen, Kati Sillgren (Helle), Elina Uotila ja Erika Miettinen (Kirkes), Hanna Ikonen (Lumme), Reetta Pihlaja (Siilinjärvi), Tuomas Kunttu (Kyyti), Janne Seppänen (Lastu), Hanna Hyttinen ja Auli Rantasalo (Vaara)

**Yhteiset**
* [Viikon 38 päivitys](https://github.com/KohaSuomi/Koha/discussions/2493)
* [Hankintadata-raportista](https://github.com/KohaSuomi/Koha/issues/2483) rajataan pois koulu- ja erikoiskirjastot. Käyttekö kommentoimassa tikettiin, minkälaisilla ehdoilla nämä kirjastot saadaan rajattua pois teidän kimpassa.
* [Hallituksen tiedotteessa 6/2026](https://koha-suomi.fi/hallituksentiedotteet2026#koha-suomen-hallituksen-tiedote-62026) vahvistettu asiantuntijaryhmän kokoonpano

Etelästä pohjoiseen

**Vaski**
* Ei mainittavaa

**OUTI**
* Maanantaina 14.9. tuli OUTIssa parilta käyttäjältä tieto, että Koha oli jumittanut pitemmän aikaa noin klo 10.15. Toisella käyttäjällä oli ollut niteiden erämuokkaus kesken. Kyse ei ilmeisesti ollut restartista, sillä "Odota hetki" -tekstiä ei ollut tullut, eikä spinneri ollut pyörinyt.
* Koha-käyttäjätunnusten oikeuksien tarkistusprosessia aloiteltu. Käytämme siihen Annelin tekemää rapsaa, johon on määritelty OUTIn käyttäjäoikeusryhmiin sisältyvät oikeudet. Tiketti: https://github.com/KohaSuomi/Koha/issues/2467. Raportti nopeuttaa työtä huomattavasti.
* Oulussa ollaan selvitetty keskitettyä asiakasvarmenteen asennusta Oulun käyttäjille. Käytännössä asennus tapahtuisi siten, että asennusskripti pyörähtäisi koneella silloin, kun käyttäjä kirjautuu koneelle. Varmenne asennetaan aina kullekin koneelle kirjatuvalle käyttäjälle hänen omaan profiiliinsa. Asennusskripti myös poistaisi vanhan varmenteen käyttäjän varmennesäilöstä. Keskitetty asennus on ollut käytössä jo useamman vuoden Oulun koulukirjastojen opettajien koneille.
* Finna-työpajan osallistumislinkki lähetetään etäosallistujille tänään.
* Työn alla lisätä kaukolainaniteille Korvaushinta-kenttä laskutustilanteita varten.
* Tiketti: https://github.com/KohaSuomi/Koha/issues/2302. Kaukolainojen poistoajo testatusta vaille valmis. Tikettiin voisi merkitä mikä olisi hyvä ajankohta ajaa valmiiden kaukolainojen poisto. Samassa tiketissä myös kysymys tilastoista.
  * Tehdään kaukolainojen tilastoista oma tiketti (Kokouksen jälkeen tehty tiketti: https://github.com/KohaSuomi/Koha/issues/2497)
* Finnan etusivulla Uutuudet toiminto: Voiko tehdä Githupiin tästä bugi-tiketin?
  * Ei tehdä Githubiin, koska sinne kerätään vain Finna-kehitysehdotuksia. Piia pyytää Finna-toimistoa tekemään asiasta oman tiketin.
  * Testataan tuleeko vanha tietue Uutuus-listalle vain silloin, kun tietueen ainoalta niteeltä on lähtenyt Kadonnut -merkintä pois. Uutuus-listalle ei tullut sellaista vanhaa tietuetta, jonka yhtä nidettä oli muokattu ja sillä oli useampi nide. 

**Kirkes**
 * Elina osallistuu Koha-seminaariin paikan päällä.

**Lumme**
* Suomi.fi-viestien käyttöönotto testattu ja viestit on tarkoitus ottaa käyttöön lokakuun alussa.
* Normaalia ylläpitoa.

**Siilinjärvi**
* Ei mainittavaa

**Lastu**
* Laskuttajilta tullut toive kolmannen palautuskehotuksen ottamisesta käyttöön, eli yksi lisää ennen laskutusta. Tästä kuultu hyviä kokemuksia muualta Suomesta ja laskutukseen päätyvä aineisto on vähentynyt kun kolmas palautuskehotus muotoillaan laskun näköiseksi. Todettiin että kolmas palautuskehotus vaatisi muutoksia Kohan laskutustyökaluun, ja keskustelun pohjalta koitamme ensin muokata kahta olemassa olevaa palautuskehotusta niin, että esim. laskutettavan aineiston korvaushinnat olisivat mukana jo toisessa palautuskehotuksessa.

**Vaara**
* Normaalia ylläpitoa
* Kassa toimii nyt normaalisti, kassan toiminta korjautui kun palveluntarjoaja lisäsi puuttuvat koodit järjestelmään 
* Vaarassa on ollut viime viikolla hidastelua ja lyhyitä katkoja Kohassa.
* Hanna osallistuu Koha-seminaariin paikan päällä.

[Palaa muistion alkuun](https://koha-suomi.fi/paakayttajat2026#viikko-38) - [Palaa sivun alkuun](/paakayttajat2026)

## Viikko 37

Aika: Ti 8.9.2026 klo 9.15<br />
Läsnä: Leena Kinnunen, Pia Kusmin ja Maria Joona (Lappi), Anni Mäki-Mantila (Vaski), Kati Sillgren (Helle), Hanna Ikonen (Lumme), Janne Seppänen (Lastu), Anneli Österman ja Pasi Kallinen (Koha-Suomi), Katariina Pohto ja Piia Semenoff (OUTI), Elina Uotila (Kirkes), Tuomas Kunttu ja Roosa Väisänen (Kyyti), Hanna Hyttinen ja Auli Rantasalo (Vaara)

**Yhteiset**
* [Syyskuun kuukausihuolto 9.9. klo 7-9](https://github.com/KohaSuomi/Koha/discussions/2475)
* [Viikon 37 päivitys](https://github.com/KohaSuomi/Koha/discussions/2485)
* Uusi raportti Kohti yhteistä metatietoa – kuvailun tulevaisuus rakennetaan yhdessä -hankkeen pyytämän hankintadata-raportin sivutuotoksena:
  * [Aineistotyypittömät tietueet, jotka eivät ole kaukolainoja](https://github.com/KohaSuomi/Koha/issues/2483#issuecomment-5540127154)
  * Voisiko kaikissa kimpoissa tarkistaa pikaisesti, ettei teillä ole aineistotyypittömiä tietueita ja korjata tyypittömät ensitilassa?
  * Tämä auttaa saamaan kannoista oikeampia tietoja [hankintadata-raporttia](https://github.com/KohaSuomi/Koha/issues/2483) / hanketta varten.
* Uusi raportti: [Emottomat osakohteet](https://koha-suomi.fi/dokumentaatio/raporttikirjasto/#emottomat-osakohteet)
  * Liittyy [tikettiin #1739](https://github.com/KohaSuomi/Koha/issues/1739)

Pohjoisesta etelään

**Lappi**
* Aineistotyypittömät tietueet (ei kaukolainoja) korjattu 
* Tarkistettu ja suljettu tikettejä
* Muuten rauhallista

**OUTI**
* Tiketti https://github.com/KohaSuomi/Koha/issues/2302 Kehitysehdotus: Valmiiden kaukolainojen poistoajo on ajoa vaille valmis. Koska kaukolainoista on hyvä ottaa tilastoja talteen, niin voitteko kommentoida tikettiin milloin ajo olisi kimppanne osalta hyvä tehdä, jotta mahdollinen tilastotieto ei katoa ajossa. Ja onko kimpoissa tarvetta saada kaukolainoista tilastoja kirjaston käyttöön ja, jos on, minkälaisia.

**Vaski**
* Havaittu, että noudettavissa oleva varaus täyttyy toisella niteellä automaattisesti lainauksessa ja noutohyllyssä oleva nide muuttuu saatavana-tilaan. Muissa kimpoissa huomattu tätä jo aiemmin. Lastu yrittänyt taklata vanhentuneiden erääntyneiden varausten raportilla, mutta ei ole saatu toimimaan. Todettiin ongelman olevan suht satunnainen ja pienempi paha kuin se, että varaus jäisi voimaan ja asiakkaalle tulisi noutamattoman varauksen maksu.

**Helle**
* Aineistotyypittömät tietueet korjattu (unohdin mainita tämän palaverissa).

**Lumme**
* Suomi.fi-viestien lähtemistä testattu, testaus jatkuu vielä.
* Normaalia ylläpitoa.

**Lastu**
* Normaalia ylläpitoa ja raporttien tekoa

**Kirkes**
* Normaalia ylläpitoa.
* Keravalle tehty uudet automaattitunnukset.

**Vaara**
* Kassan maksujen siirtymisessä ollut ongelmaa, asiasta tehty tiketti https://github.com/KohaSuomi/Koha/issues/2478
* Normaalia ylläpitoa

[Palaa muistion alkuun](https://koha-suomi.fi/paakayttajat2026#viikko-37) - [Palaa sivun alkuun](/paakayttajat2026)

## Viikko 36

Aika: Ti 1.9.2026 klo 9.15<br />
Läsnä: Anni Mäki-Mantila (Vaski), Lotta Juvonen, Kati Sillgren (Helle), Maria Joona (Lappi), Hanna Ikonen (Lumme), Elina Uotila (Kirkes), Reetta Pihlaja (Siilinjärvi), Anneli Österman ja Emmi Takkinen (Koha-Suomi), Kassu Pohto ja Pirkko-Liisa Lauhikari (OUTI), Janne Seppänen ja Lauri Hänninen (Lastu), Tuomas Kunttu (Kyyti), Hanna Hyttinen (Vaara)

**Yhteiset**
* [Viikon 36 päivitys](https://github.com/KohaSuomi/Koha/discussions/2471)
* [biblio_control_fields-taulun päivitysväliksi](https://github.com/KohaSuomi/Koha/issues/2431) on muutettu 15 minuuttia Kuvailuryhmän kokouksessa tulleen ehdotuksen mukaisesti
* Aikaisempi asiakasvarmenne vanhenee ensi viikolla. Kannattanee muistutella viimeisiäkin vaihtamaan käyttöön uusi varmenne.
* [Tämä viikko aikaa ilmoittautua mukaan Koha-seminaariin](https://github.com/KohaSuomi/Koha/discussions/2454)

Etelästä pohjoiseen

**Vaski**
* Kysyttiin olisiko kiinnostusta kehitysehdotukselle siitä, että sähköpostiin tulisi heräte kun tekstiviesti epäonnistuu (tietyin speksein). Kodo visioinut mahdollista cron-toteutusta tiketissä https://github.com/KohaSuomi/Koha/issues/2370. Kiinnostusta oli, joten Vaski tekee kehitysehdotustiketin asianatuntijaryhmän käsiteltäväksi.

**Lappi**
* Normaalia ylläpitoa.

**Lumme**
* Suomi.fi-viestit pyritään ottamaan käyttöön syksyn aikana, testailua aloitellaan.
* Normaalia ylläpitoa.

**Kirkes**
* Kimpassa kiinnostusta myös ulkotiloihin tuleviin varausten noutoautomaatteihin, joita suunnitellaan ainakin Kotkaan ja Lappiin. Elina ilmoittautunut mukaan mahdolliseen työryhmään, joka miettii vaatimuksia aineistojen säilyttämiselle ulkotiloissa.

**Siilinjärvi**
* Uusi Peanuts Groupin kuntasovellus tullut sovelluskauppoihin ladattavaksi 21.8.
* Muuten tavallista.

**OUTI**
* Normaalia ylläpitoa ja tukitöitä.

**Lastu**
* Normaalia ylläpitoa

**Vaara**
* Vaarassa on tullut palautetta asiakkaan viestiasetusten järjestyksestä ja totesimme että jos laatikoiden järjestystä ei ole mahdollista muuttaa, meille riittäisi se että tärkeät viestiasetuksen vaihtoehdot korostettaisiin joko lihavoimalla tai erilaisella taustavärillä. Tein asiasta tiketin https://github.com/KohaSuomi/Koha/issues/2473
* Normaalia ylläpitoa

[Palaa muistion alkuun](https://koha-suomi.fi/paakayttajat2026#viikko-36) - [Palaa sivun alkuun](/paakayttajat2026)


## Viikko 35

Aika: Ti 25.8.2026 klo 9.15<br />
Läsnä: Iina Niemi (Vaski), Hanna Ikonen (Lumme), Kati Sillgren (Helle), Elina Uotila (Kirkes), Janne Seppänen ja Lauri Hänninen (Lastu), Piia Semenoff ja Pirkko-Liisa Lauhikari (OUTI), Anneli Österman ja Pasi Kallinen (Koha-Suomi), Auli Rantasalo (Vaara)

**Yhteiset**
* [Viikon 35 päivitys](https://github.com/KohaSuomi/Koha/discussions/2462)
* [Asiantuntijaryhmän kokous 7/2026](https://github.com/KohaSuomi/Koha/discussions/2460)
  * Uudet yhteiset asiakastyypit
    * [Asiakastyypit-dokumentaatio](https://koha-suomi.fi/dokumentaatio/asetukset/#5-asiakastyypit)
    * KPOMATOIMI : Kotipalvelu, omatoimi sallittu
      * Jos tämän ottaa käyttöön, niin kannattanee lisätä saman laina- ja maksusäännöt kuin KOTIPALVEL-asiakastyypille
    * HAKEMUS : Vahva tunnistautuja
      * Tälle kannattanee lisätä laina- ja maksusääntöihin sellaiset säännöt, että tällä asiakastyypillä ei voi lainata tai tehdä varauksia. Tämä on väliaikainen asiakastyyppi, joka vaihdetaan "oikeaan", kun asiakas käy hakemassa kirjastokortin.
  * Epäonnistuneille taustatöille päätettiin säilytysaika ja se on jatkossa sama kuin taustatöillä muutenkin eli 30 päivää.
    * Kannattaa muistuttaa käyttäjiä, että on tärkeää käydä katsomassa esimerkiksi niteiden poiston jälkeen, että taustatyö valmistuu, jotta niteitä ei jää roikkumaan tietokantaan sen vuoksi, että taustatyö epäonnistuu ja niteet eivät poistukaan.
    * Jos käyttäjät muistavat käydä tarkistamassa työn onnistumisen, kiirii myös tieto mahdollisista ongelmista nopeammin pääkäyttäjille.
* [Koha-seminaarin ohjelma julkaistu ja ilmoittautuminen aukaistu](https://github.com/KohaSuomi/Koha/discussions/2454). Viimeinen ilmoittautumispäivä 6.9.2026. Tervetuloa Ouluun! :)

Pohjoisesta etelään

**Vaski**
* Ei mitään mainittavaa

**Lumme**
* AO-kentän tyhjänä lähtemisen syy on saatu selvitettyä ja korjattua.
* Ei muuta mainittavaa.

**Helle**
* Ehdotus Vahva tunnistautuja -asiakastyypin asiakastiedon Kohassa käsittelyyn:
Koha ilmoittamaan asiakastietoa tallentaessa asiakastyypin muutostarpeen, kun asiakastyyppinä on Vahva tunnistautuja. 
Ehdotus nyt tiketissä [Vahvalla tunnistautumisella asiakkaaksi rekisteröityminen](https://github.com/KohaSuomi/Koha/issues/2418)

**Kirkes**
* Mäntsälässä pohdittu lukudiplomisovelluksen tekemistä. Suunnitteilla json-muotoinen raportti nidetunnuksista ja biblionumbereista, jota sovellus käyttäisi toimiakseen. Todettiin että mitään estettä tällaisen toteuttamiselle ei ole, jos tekijä haluaa sovellusta ja raporttia itse ylläpitää. 

**Lastu**
* Kaukolainamoduuliin kaivattu mahdollisuutta hakea tilauksia lähettävän kirjaston mukaan, pohdittiin tarvetta tehdä tiketti yhteisöön. Lopulta päädyttiin kokeilemaan tämän toteuttamista raportin avulla.

**OUTI**
* Oulun kaupunginkirjastolle kaukolainan uusintapyynnöille ja tilauksille tehtiin automaattiset kuittausviestit.Määrittelimme Power Automatessa mihin tietoihin kaukolainapyynnössä ja -uusintapyynnössä automatio nappaa kiinni, minkä tiedon perusteella kuittausviesti lähtee asiakkkaalle ja minkälaisen viestin asiakas saa.Muille OUTI-kunnille olen lupautunut tekemään tarvittaessa ohjee, jos kirjastoissa kiinnostaa laittaa samanlainen kuittausviestiautomaatio päälle.
* Muutoin normaalia ylläpitoa.

**Vaara**
* Ei mitään mainittavaa

[Palaa muistion alkuun](https://koha-suomi.fi/paakayttajat2026#viikko-35) - [Palaa sivun alkuun](/paakayttajat2026)

## Viikko 34

Aika: Ti 18.8.2026 klo 9.15<br />
Läsnä: Anneli Österman ja Lari Strand (Koha-Suomi), Janne Seppänen ja Lauri Hänninen (Lastu), Pirkko-Liisa Lauhikari ja Piia Semenoff (OUTI), Maria Joona ja Pia Kusmin (Lappi), Elina Uotila ja Erika Miettinen (Kirkes), Reetta Pihlaja (Siilinjärvi), Vilgot Strömsholm, Kati Sillgren (Helle), Roosa Väisänen ja Tuomas Kunttu (Kyyti), Hanna Ikonen (Lumme), Auli Rantasalo (Vaara)

**Yhteiset**
* [Viikon 34 päivitys](https://github.com/KohaSuomi/Koha/discussions/2456)
* Olisiko seuraavia vapaaehtoisia ottamaan käyttöön uuden hyllyvarausskriptin? [Tiketti #2259](https://github.com/KohaSuomi/Koha/issues/2259#issuecomment-5316285339)
  * Skripti otettiin käyttöön Vaskissa ja Kyytissä.

Etelästä pohjoiseen

**Lastu**
* Normaalia ylläpitoa

**OUTI**
* Viime viikolla Oulun Finvoice-laskutusajosta oli laskuttajille tullut ilmoitus, että laskujen siirtoajo oli päättynyt virheeseen. Laskut olivat lähteneet Kohasta, mutta Oukan sftp-palvelimella oli ollut joku häiriö, eikä siirrot olleet menneet läpi. Oulun Digiltä siirto tehtiin manuaalisesti ja vastasen varalle siirtomääritykseen lisättiin asetus, että virhetilanteissa ajo ajetaan uudellaan viiden minuutin kuluttua.
* Koha-seminaarin Finna-työpajaan osallistuvat myös Serafia Kari ja Erkki Tolonen Kansalliskirjastosta.

**Lappi**
* Uusi varmenne laitettu jakoon viime viikolla.
* Normaalia ylläpitoa.

**Kirkes**
 * Varmenteen asentaminen keskitetysti on onnistunut Järvenpäässä.
 * Normaalia ylläpitoa

**Siilinjärvi**
* Varmenteen jakelu sujunut hyvin.
* Uusi kuntasovellusversio saatu testaukseen kommentoitavaksi.

**Kyyti**
* Kyytissä tullut henkilökunnalta toive, että asiakkaalle lähtisi Kohasta automaattisesti viesti, jossa kehotettaisiin tarkistamaan omat yhteystiedot siinä vaiheessa, kun lapsiasiakas päivitetään henkilöasiakkaaksi lapsen täyttäessä 15-vuotta. Ominaisuus koettiin tarpeelliseksi myös muutamassa muussa kimpassa. Kävi ilmi, että asiasta oli tehty aikaisemmin kehitysehdotus: https://github.com/KohaSuomi/Koha/issues/1573. Asiantuntijaryhmän kokouksessa 12.2.2025 tehty päätös, ettei toteuteta Kohaan vaan tehdään Finna-kehitysehdotus: https://github.com/KohaSuomi/Finna-kehitysehdotukset/issues/44. Finna-kehitysehdotuksen mukaan sisäänkirjautuneelle asiakkaalle näytettäisiin kerran vuodessa ilmoitus, joka kehottaa asiakasta tarkistamaan yhteystietonsa. Ilmoituksessa näytettäisiin nykyiset yhteystiedot, jotka asiakas joko muuttaa ja tallentaa tai vaihtoehtoisesti kuittaa tietojen olevan ok. Tulevassa Koha-seminaarissa 17.-18.9.2026 tarkoitus järjestää Finna-työpaja, jossa kyseistä Finna-kehitysehdotusta mahdollisesti edistetään.
* Varmenteen vaihto sujunut hyvin.

**Lumme**
* Varmenne laitettu jakoon henkilökunnalle.
* Ei muuta mainittavaa.

**Vaara**
* Ei mitään mainittavaa

[Palaa muistion alkuun](https://koha-suomi.fi/paakayttajat2026#viikko-34) - [Palaa sivun alkuun](/paakayttajat2026)

## Viikko 33

Aika: Ti 11.8.2026 klo 9.15<br />
Läsnä: Anneli Österman (Koha-Suomi), Maria Joona ja Pia Kusmin (Lappi), Erika Miettinen ja Elina Uotila (Kirkes), Pirkko-Liisa Lauhikari ja Piia Semenoff (OUTI), Reetta Pihlaja (Siilinjärvi), Janne Seppänen (Lastu), Hanna Hyttinen (Vaara), Tuomas Kunttu (Kyyti)

**Yhteiset**
* [Viikon 33 päivitys](https://github.com/KohaSuomi/Koha/discussions/2451)
* [Kuukausihuolto 12.8.2026](https://github.com/KohaSuomi/Koha/discussions/2447)
* Kuinka edetään [tiketin 2415](https://github.com/KohaSuomi/Koha/issues/2415) kanssa? Käykö kellonajan korjaava triggeri toistaiseksi, kunnes saadaan yhteisön kautta korjaus varsinaiseen virheeseen?
  * Triggeri voidaan ottaa käyttöön.

Pohjoisesta etelään

**Lappi**
* Normaalia ylläpitoa

**Kirkes**
* Järvenpään kirjaston sulkuaika meni hyvin. 
* Varmennetta laitettu jakoon.

**OUTI**
* Uusi asiakasvarmenne laitettu käyttäjille asennettavaksi.
  * Tullut tiedoksi yksi ongelmatilanne, kun käyttäjä oli asentanut uuden varmenteen ja yrittänyt kirjautua Kohaan, käyttäjä oli saanut ilmoituksen ”Pääsy tähän palveluun on rajattu. Tarvitset Koha-Suomen asiakasvarmenteen…”. Koneen buutti oli auttanut.
* Finna-tuesta tuli tiedoksi, että Finnoissa on havaittu poikkeuksellisen isoja käyntimääriä heinäkuussa ja jatkunut myös elokuun puolella.
  * OUTIssa oli viime vuoden heinäkuuhun verrattuna yli satatuhatta käyntiä enempi. Suurin osa ulkomailta tulleita käyntejä.
* Kansalliskirjasto tutkii miksi Finnan Uutuudet -hakutulokseen tulee myös vanhoja teoksia. Jostain syystä first_indexed -kentän tieto päivittyy, kun nidettä muokataan (esim. OUTIssa löysin Uutuudet -listalta tietueita, joilla niteiden joko Kadonnut-tila oli purkautunut tai Huomautus virkailijalle -kenttään oli lisätty tekstiä). First_indexed -kentän ei tulisi päivittyä, sillä se muodostuu silloin, kun tietue tulee ensimmäisen kerran Finnaan.
 
**Siilinjärvi**
* Kesä on sujunut hyvin, ei mitään erityistä mainittavaa.
* Varmenne lähtee jakoon.

**Lastu**
* Varmenne laitettu viime viikolla jakoon.
* Kaukolainoja tekeviltä tullut kehitystoive kaukolainapyynnön muokkausmahdollisuudesta pyynnön lähettämisen jälkeen, tehty tästä tiketit [yhteisöön](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=43276) ja [Bugiton-repoon](https://github.com/KohaSuomi/Bugiton/issues/95)

**Vaara**
* Varmenne laitettu jakoon viime viikolla
* Viinijärven kirjaston avaamisen osalta tehdään vielä tarvittavat asiat Kohaan keskiviikkona 12.8 (aineisto takaisin saatavaksi, varausten aktivointi, kirjasto takaisin noutopaikaksi)
* Suunnitelmissa saada kirjaston raportit osaksi kaupungin tietovarantoa, jotta niiden päivittyminen tapahtuisi automaattisesti. Käsin päivitettäviä raportteja päivitetään kuitenkin niin pitkään kun siirtymä uuteen raporttiin on varma ja valmis. Selvitämme vielä muilta hyviä käytänteitä asiaan liittyen.
* Vaarassa on keskusteltu myös kirjastokorttihakemuksesta.

**Kyyti**
* Varmenteet laitettu jakoon viime viikolla
* Kyyti-alueen henkilökunnan Koha-tunnukset tarkistettu
* Viime viikolla mainitut asiat ovat työn alla.

[Palaa muistion alkuun](https://koha-suomi.fi/paakayttajat2026#viikko-33) - [Palaa sivun alkuun](/paakayttajat2026)

## Viikko 32

Aika: Ti 4.8.2026 klo 9.15<br />
Läsnä: Kodo Korkalo (Koha-Suomi), Janne Seppänen (Lastu), Lari Strand (Koha-Suomi), Piia Semenoff (OUTI), Pirkko-Liisa Lauhikari (OUTI), Tuomas Kunttu (Kyyti), Elina Uotila (Kirkes), Erika Miettinen (Kirkes), Hanna Hyttinen (Vaara), Maria Joona (Lappi), Roosa Kyllönen (Vaski), Vilgot Strömsholm (Helle)

**Yhteiset**
* [Viikon 32 päivitys](https://github.com/KohaSuomi/Koha/discussions/2445)
* Asiakasvarmenteen jakelu: Pääkäyttäjät ilmoittavat Larille Matrixissa kenelle varmenne kussakin kimpassa toimitetaan. Luodaan varmenne siten että vanheneminen sattuu arkipäivälle.
* Voisiko Koha-seminaarissa järjestää Finna-tapaamisen. Etäosallistumismahdollisuus niille jotka eivät pääse seminaariin paikalle Ouluun.

Etelästä pohjoiseen

**Helle**

**Vaski**

**Kirkes**
* Ei mainittavaa. 

**Kyyti**
* Kaukopalveluosion käyttöönotossa pari asiaa:
	* Kaukolainaksi tulleiden kirjojen yli 20-merkkiset viivakoodit ovat ongelma, Koha ei niitä hyväksy. Miten ratkaistaan? Kodon mukaan muutetaan Kohaa hyväksymään ne.
	* Voisiko kaukolainan saapumisilmoitus ja ei saatavilla -ilmoitus noudattaa varausten saapumisilmoitusta? Ideaa ei vastustettu, joten teen tiketin, jossa asiaa voi vielä kommentoida
* Saako varausten saapumisilmoitustekstiviestiin määritettyä esim. nimekkeelle maksimipituuden? Saa, ainakin Lastussa toteutettu. Janne lähetti koodin.
  
**Lastu**
* Havaittu että joiltakin raporteilta jää pois niteitä joiden pitäisi niihin kuitenkin tulla. Paikallistettu ongelma todennäköisesti branchtransfers-tauluun, jossa kuljetettavan varauksen saapuessa noudettavaksi sellaiseen pisteeseen jossa nide voi kellua, kuljetusta ei merkitä saapuneeksi vaan perutuksi. Lisätty havainnot [viime kuussa viikkopäivityksessä tuotantoon tulleeseen tikettiin](https://github.com/KohaSuomi/Koha/issues/2285), jossa ongelma on mahdollisesti syntynyt.

**Vaara**
* Normaalia ylläpitoa, tunnusten tekemistä
* Valmistaudutaan Viinijärven kirjaston avaamiseen


**OUTI**
* Finnan Uutuudet-haun tulokseen on huomattu tulevan myös vanhaa aineistoa. Kansalliskirjaston mukaan aineisto tulee hakutulokseen first-indexed -kentän tiedon mukaan. First_indexed -kenttä sisältää tiedon siitä, milloin tietue on ensimmäistä kertaa tullut Finnaan. OUTIn Uutuudet-haun tulokseen tulee tällä hetkellä myös vanhat, juuri muokatut tietueet, joiden first_indexed-kentän pvm on päivittynyt muokkauksen mukaisesti. Ehkä first_indexed -kentässä on bugi, jatkamme selvittelyä Finna-tuen kanssa.
* Puolivälinkankaan kirjasto avautuu näillä näkymin elokuussa. Meille ei ole vielä tullut pyyntöä tehdä avaamistoimenpiteitä, joten niitä odotellaan.
* Normaalia ylläpitoa ja kirjastojen kesäsulkujen purkamista. 

**Lappi**
* Normaalia ylläpitoa

[Palaa muistion alkuun](https://koha-suomi.fi/paakayttajat2026#viikko-32) - [Palaa sivun alkuun](/paakayttajat2026)

## Viikko 31

Aika: Ti 28.7.2026 klo 9.15<br />
Läsnä: Johanna Räisä (Koha-Suomi), Janne Seppänen (Lastu), Elina Uotila ja Erika Miettinen (Kirkes), Lotta Juvonen ja Vilgot Strömsholm (Helle), Tuomas Kunttu ja Roosa Väisänen (Kyyti), Katariina Pohto ja Piia Semenoff (OUTI), Hanna Hyttinen (Vaara)

**Yhteiset**
* Tällä viikolla ei tehty päivitystä.

Pohjoisesta etelään.

**Lastu**
* Normaalia ylläpitoa

**Kirkes**
 * Elina kirjoittanut Matrixiin lainaustauluissa satunnaisesti näkyvistä sarakkeista, joiden pitäisi olla piilotettuna. Samaa ilmennyt versionvaihdon jälkeen myös Lastussa, ja asiasta on olemassa tiketti: [#2288](https://github.com/KohaSuomi/Koha/issues/2288).

**OUTI**
 * Varausjonon priorisointikokeilu on työllistänyt.
 * Muutoin rauhallista

**Vaara**
* Normaalia ylläpitoa

[Palaa muistion alkuun](https://koha-suomi.fi/paakayttajat2026#viikko-31) - [Palaa sivun alkuun](/paakayttajat2026)

## Viikko 30

Aika: Ti 21.7.2026 klo 9.15<br />
Läsnä: Erika Miettinen (Kirkes), Emmi Takkinen (Koha-Suomi), Katariina Pohto ja Piia Semenoff (OUTI), Reetta Pihlaja (Siilinjärvi), Lauri Hänninen (Lastu), Hanna Hyttinen (Vaara), Lotta Juvonen (Helle)

**Yhteiset**
* Tällä viikolla ei tehty päivitystä.

Etelästä pohjoiseen

**Kirkes**
 * Järvenpään kirjasto suljetaan 24.7.-3.8. väliseksi ajaksi, mietitty Kohaan tarvittavia muutoksia.

**Lastu**
* Virkailija onnistunut maksun poistossa tuplana.

**OUTI**
* Itsepalvelutoiminnossa ollut ongelma ei korjaantunut ja liittyikin varmenteen puuttumiseen. OUTIssa varmenne ei ole käytössä itsepalvelulaitteilla, mutta jostain syystä ongelmaa oli raportoitu kuitenkin vain muutamasta paikasta.
* Verkkokirjastossa varaamisen estyminen yksityisoikeudellisten maksujen vuoksi ei ehkä olisi tarvinutkaan korjausta, vaan toimii niin kuin pitääkin. [Myös asiakkaan yksityisoikeudelliset maksut estävät varaamisen verkkokirjastossa #2365](https://github.com/KohaSuomi/Koha/issues/2365)
* Varausjonon priorisointi -projekti: [Varausten priorisointi #1563](https://github.com/KohaSuomi/Koha/issues/1563)
  * Käynnistyi ke 15.7.2026 klo 8:30.
  * Käynnistimme LocalHoldsPriorityFulfillmentSkip-asetuksen ohituslaskentaa varten, mutta huomasimme pian, että ohituksia syntyi aivan liikaa, ja poistimme asetuksen.
  * Jouduimme asettamaan rajoituksen LocalHoldsPriorityItemControl=20 pe 17.7.2026 klo 14:30.
    * Kohassa jumitusta 16.7. -- syy ei ole varmistunut.
    * Verkkokirjastossa varatuimpien teosten saatavuustiedot eivät latautuneet, rajoituksen lisääminen priorisointiin auttoi.
* Tutkimme Finnan StatusRankings-asetuksia, josko saisimme sieltäkin apua verkkokirjaston hitauteen.
* Kaukolainan infokuitin muokkaukset on otettu käyttöön OUTIssa ja nyt kuitille tulostuu automaattisesti teoksen nimi, tekijä, noutokirjasto-lyhenne sekä kaukolainan hinta.
* Haukiputaan kirjastossa oli Kohaan kirjautumisongelmia tietyllä koneella. Ongelmaan auttoi Firefoxin palauttaminen oletusarvoille.
* Vaalan kirjastosa oli kiinnitetty huomiota siihen, että tilausten vastaanotossa oli niteille tallentunut erilaisia veroprosentteja. Ei ole saatu selville onko kyse kriittisestä tiedosta vai onko kyseessä kosminen tieto. Palaverissa kallistuimme kosmiseen häiriöön, mutta varmistamme vielä asian Oulun hankinnasta, kunhan palailevat lomalta.

**Siilinjärvi**
* Virkailija ihmetellyt oudon näköistä taulukkoa asiakkaan lainat -sivulla, sisältö ja toiminnot olleet kuitenkin ok. Diagnoosi: kenties tilapäinen bitti poikittain -tapaus, uudelleen kirjautuminen Kohaan auttoi.
* Lisäys 11.8.: [Tiketti #2288](https://github.com/KohaSuomi/Koha/issues/2288)

**Vaara**
* Viinijärvelle on tulossa uusia automaatteja joille tarvitaan tunnukset. Tiketti tehdään tämän viikon aikana
* Vaarassa huomattu, että olisi tarve uudelle asiakastyypille kotipalveluasiakas omatoimi, joka otettaisiin silloin käyttöön, kun tilanteesta johtuen muutetaan henkilöasiakas omatoimi -asiakas kotipalveluasiakkaaksi. Asiakastyyppi lisätään kesän aikana ja sille tehdään omat laina ja maksusäännöt. Kokouksen aikana puhuttiin yhteisestä lyhenteestä ja että asiasta tehdään tiketti, jotta ollaan selvillä onko uusi asiakastyyppi huomioitava myös joissakin ajoissa.
* Vaarassa on myös mietitty mahdollisuutta muuttaa kirjautumissivun tekstin paikkaa nykyistä alemmas, jossa muistutetaan oikean toimipisteen määrittämisestä kirjauduttaessa.

[Palaa muistion alkuun](https://koha-suomi.fi/paakayttajat2026#viikko-30) - [Palaa sivun alkuun](/paakayttajat2026)

## Viikko 29

Aika: Ti 14.7.2026 klo 9.15<br />
Läsnä: Emmi Takkinen ja Pasi Kallinen (Koha-Suomi), Erika Miettinen (Kirkes), Leena Kinnunen ja Maria Joona (Lappi), Anni Mäki-Mantila (Vaski), Katariina Pohto ja Piia Semenoff (OUTI), Kati Sillgren (Helle), Lauri Hänninen (Lastu), Reetta Pihlaja (Siilinjärvi), Hanna Hyttinen (Vaara)

**Yhteiset**
* [Viikon 29 päivitys](https://github.com/KohaSuomi/Koha/discussions/2422)

Pohjoisesta etelään

**Lappi**
* Tilin vanhentumisilmoitusten säädöt tehty, seurataan toimiiko
* Failed-tilaiset taustatyöt loppuneet, viimeisimmässä 20 osakohdetta kadotti yhteyden emoon.
* Tehty kirjastoille vuoden 2027 hankintatilit
* Kohan kaukolainapalikan viimeistely

**Vaski**
* Ei mitään erityistä.

**OUTI**
* Viikkopäivityksessä ollutta korjausta itsepalvelutoimintoon päästään kokeilemaan käytännössä vasta kesälomien jälkeen.
* Noutomuistutukseen liittyvät ongelmat on korjattu. OUTI otti käyttöön myös 0-vaihtoehdon days_in_advance-asetukseen. Joillekin asiakkaille on todennäköisesti tallentunut noutomuistutus päälle vahingossa asiakastietojen muokkausten yhteydessä.
* Varausjonon priorisointi käynnistyy. Asiakastiedotteita on lähtenyt, ja monipuolista palautetta tullut.
* OUTI-kirjastoille laitetaan ma 20.7.2026 päälle muokattu kaukolainan infokuitti. Kuitille tulostuu automaattisesti eräpäivä, nimeke, tekijä, kaukolainan hinta sekä noutokirjaston lyhenne. Tähän asti nämä tiedot on kirjoitettu kuitille käsin, mutta käsin täydennettäväksi tiedoksi jää muokkauksen jälkeen vain kaukolainanumero sekä ilmoitustapa. https://github.com/KohaSuomi/Koha/issues/2125
* Jos asiakkaalle ei ole valittu kaukolainan noutoilmoituksen lähetystapaa, niin asiakkaalle ei lähde kaukolainasta noutoilmoitusta. Koha antaa tuollin keltaisella pohjalla olevan testin: "Pyydettyä ilmoitusta ei laitettu viestijonoon email, SMS". OUTIssa on tiettävästi ainakin yhden kaukolainan noutoilmoituksen lähetys epäonnistunut eikä asiakas siitä syystä hakenut kaukolainaan. Voisiko tekstin muuttaa kuvaavammaksi esim. "tarkista asiakkaan viestiasetukset, viestiä ei voitu lähettää".
  * Piia tekee kehitysehdotuksen 
  
**Lastu**
* Normaalia ylläpitoa.
  
**Helle**
* Porvoon pääkirjaston lajitteleva palautusautomaatti poistettu käytöstä.
* Lisätty 740-kentän näkyvyys [740-kenttä näkyviin Kuvaukset-välilehdelle](https://github.com/KohaSuomi/Koha/issues/2284)
* Asiakaskoneiden varausjärjestelmä Cloud 9 otetaan Porvoossa käyttöön 12.-13.8.2026 [Envisionwaren varausjärjestelmän Cloud 9 käyttöönotto](https://github.com/KohaSuomi/Koha/issues/1903)

**Siilinjärvi**
* Ei mainittavaa

**Vaara**
* Normaalia ylläpitoa.

[Palaa muistion alkuun](https://koha-suomi.fi/paakayttajat2026#viikko-29) - [Palaa sivun alkuun](/paakayttajat2026)

## Viikko 28

Aika: Ti 7.7.2026 klo 9.15<br />
Läsnä: Leena Kinnunen ja Pia Kusmin (Lappi), Lotta Juvonen, Kati Sillgren (Helle), Hanna Ikonen (Lumme), Katariina Pohto ja Piia Semenoff (OUTI), Reetta Pihlaja (Siilinjärvi), Anneli Österman ja Lari Strand (Koha-Suomi), Janne Seppänen ja Lauri Hänninen (Lastu), Roosa Väisänen (Kyyti), Hanna Hyttinen ja Auli Rantsalo (Vaara), Erika Miettinen (Kirkes)

**Yhteiset**
* [Viikon 28 päivitys](https://github.com/KohaSuomi/Koha/discussions/2412)
* Tiketin [740-kenttä näkyviin Kuvaukset-välilehdelle #2284](https://github.com/KohaSuomi/Koha/issues/2284) lisäykset voi tehdä tuotantoon
  * rimpsut dokumentoitu [Tietuenäyttöjen mukautukset](https://koha-suomi.fi/dokumentaatio/tietuenaytot/) -sivulle

Etelästä pohjoiseen

**Lappi**
* Siirtokokoelmat ja oikeudet siirtokokoelmiin käyttäjiltä poistettu
* IntranetUserJS-säännöt siivottu kaksoiskappaleista tuotanto ja testi, korjataan myös next.

**Lumme**
* Normaalia ylläpitoa
* Finnan viestintään toivottu tarkennusta, kun Finna itse laittaa tiedon käyttäjätilin vanhenemisesta. Nykyisessä viestissä ei käy ilmi, että mitä tiliä vanhenemisviesti koskee. Tästä laitettu postia Kansalliskirjastolle.

**OUTI**
* Koskelan kirjasto on suljettu 1.7. ja sen osalta on tehty toimenpiteitä Kohassa ja Finnassa.
* OUTIn noutomuistutuksen 0-viestiasetuksiin tarvitaan ajo, jossa poistetaan email-täpät asiakkailta, joilla ei ole days_in_advance-arvoa. Palaverissa selvisi, että ajon valmistelu on hyvällä mallilla.
* Varausjonon priorisointi on tarkoitus laittaa päälle keskiviikkona 15.7.

**Siilinjärvi**
* Ei mainittavaa, kesähommia vain.

**Lastu**
* Kyseltiin onko tiketissä https://github.com/KohaSuomi/Finna-kehitysehdotukset/issues/28 mahdollisesti tapahtunut mitään edistystä Finnan puolella, mutta ei ollut.
* Varauksen noutomuistutus otetaan käyttöön Lastussa keskiviikkona 8.7.
* Noutomuistutusta valmistellessa huomattu, että vaikka Lastun Finnasta on toimimattomia asioita piilotettu, kaikki näkyvät Finna.fin puolella ja asiakkaat saattavat niitä valita.
* Saatu palaute, että käsin kirjoitettu eräpäivä aiheuttaa sen, että laina eräytyy eräpäivänä klo 00:00 eikä 23:59. Vanha bugi on siis tehnyt paluun, tästä tiketti: https://github.com/KohaSuomi/Koha/issues/2415

**Kyyti**
* Kyytissä oli tullut kysymys hyllyvarausraportilla  näkyvistä tiedoista. Varauksen noutopaikkana oli näkynyt Haminan pääkirjasto, mutta varauksen palautuksessa nide olikin lähtenyt kuljetukseen Kotkan pääkirjastoon. Huomattiin, että Haminaan lähtevä varaus astuu voimaan vasta tulevaisuudessa,joten nide nappasi kiinni varausjonossa toisena olevaan varaukseen. Hyllyvarausraportilla näkyy kuitenkin ensimmäisellä sijalla olevan varauksen noutopaikkatieto, vaikka varaus ei ole vielä voimassa. Seuraava varaus -sarakkeessa näkyy oikein seuraavana poimittavissa olevan varauksen tieto. Tästä kommentoitu tikettiin: https://github.com/KohaSuomi/Koha/issues/2259

**Vaara**
* Laina- ja maksusääntöjen tarkennuksia tehty asiakastyypin perusteella, sillä lehtien nidevarus ei onnistunut tällä asiakastyypillä verkkokirjastossa. Tämä tarkennus tehty tuotantoon ja testille, nextin osalta vielä kesken.
* Viikolla ilmeni ongelma varausjonossa, sillä 2 uutta varausta eivät menneetkään jonon loppuun vaan ilmestyivät jonon kärkeen ilman nostoja. Teimme tästä tiketin: https://github.com/KohaSuomi/Koha/issues/2410

**Kirkes**
 * Ei erityistä huomioitavaa.

[Palaa muistion alkuun](https://koha-suomi.fi/paakayttajat2026#viikko-28) - [Palaa sivun alkuun](/paakayttajat2026)

## Viikko 27

Aika: Ti 30.6.2026 klo 9.15<br />
Läsnä: Anneli Österman ja Emmi Takkinen (Koha-Suomi), Janne Seppänen ja Lauri Hänninen (Lastu), Leena Kinnunen ja Pia Kusmin (Lappi), Reetta Pihlaja (Siilinjärvi), Hanna Hyttinen ja Auli Rantasalo (Vaara), Katariina Pohto ja Pirkko-Liisa Lauhikari (OUTI), Lotta Juvonen ja Kati Sillgren (Helle), Erika Miettinen (Kirkes), Anni Mäki-Mantila (Vaski), Roosa Väisänen (Kyyti)

**Yhteiset**
* [Viikon 27 päivitys](https://github.com/KohaSuomi/Koha/discussions/2400)
* [Tietueiden poisto-ongelma](https://github.com/KohaSuomi/Koha/issues/2395) johtunee (tämän hetkisen teorian mukaan) biblio_control_fields -aputaulun päivittämisestä 5 minuutin välein.
  * [Niteettömät nimekkeet](https://koha-suomi.fi/dokumentaatio/raporttikirjasto/#niteett%C3%B6m%C3%A4t-nimekkeet-versio-2) -raportti, jolla voi hakea tietueet, joilla ei ole niteitä. Mukaan ei tule osakohteet.
  * Poisto-ongelmaiset tietueet on palautettu aina takaisin aktiiviseen kokoelmaan, joten ne kannattaa poistaa tarvittaessa uudelleen.

Pohjoisesta etelään

**Lastu**
* Enimmäkseen normaalia ylläpitoa

**Lappi**
* Normaalia ylläpitoa

**Siilinjärvi**
* Kuntasovelluksen toimittaja vaihtuu, uusi toimittaja lupaili nopeaa käyttöönottoa jo elokuulle.
* Eipä muuta erikoista.

**Vaski**
* Havaittu ongelma palautussivun kuljetusmodaalin pikanäppäimissä. Jos nide on ensin laitettu kuljetukseen ja sitten siihen tärppää varaus, Kohan palautuksessa aukeaa kaksi päällekkäistä modaalia (päällimmäisenä varausmodaali, jonka alla kuljetusmodaali). Pikanäppäinten käyttö kohdistui piilossa olevaan kuljetusmodaaliin. [Mikko sääti koodia ja Vaskille laitettiin aamulla uusi koodi IntranetUserJS-asetukseen.](https://github.com/KohaSuomi/Koha/issues/1741#issuecomment-4831614270)
* Keskusteltiin, että ylipäätään hölmö toiminnallisuus avata kaksi modaalia päällekkäin. Vaski voisi tehdä tästä tiketin. Vaski tiketöimässä myös sen, että kuljetus merkitään nyt perille saapuneeksi, kun varauksen vahvistaa (varauksen vahvistus kuittaa siis kuljetuksen "valmiiksi" mutta ei merkitse sitä peruutetuksi vaan näyttää tietokannassa siltä, kuin olisi saapunut perille kohdekirjastoonsa).

**Vaara**
* Normaalia ylläpitoa, tunnuksia tehty kesätyöntekijöille.
* Asiakkuuksien yhdistämiseen liittyviä testitilauksia portaalista on saatu onnistuneesti vastaanotettua. Jatketaan testausta.
* Kaupunkisovellusta varten on aktivoitu aikaisemmat testi asiakaan tunnukset, jotta sovelluksentoimittaja voi testata lainojen ja varausten näkymistä.

**OUTI**
* Kesäsulkutiedot kirjastojen nimissä aiheuttaa päänvaivaa esim. infotarroissa, jos tarroihin halutaan tulostuvan kotikirjastotieto. Sulkutieto tarroille ei pitäisi tulostua. OUTIssa vaihdoimme tarroille tulostumaan kotikirjaston Koha-tunnisteen.
* Muutamissa itsepalvelulainauksen käyttöpaikoissa ei toimi Valmis-painike, kun asiakas haluaa lopettaa lainaustoiminnon. Tiketti: https://github.com/KohaSuomi/Koha/issues/2405
* Varausjonon priorisointia testataan OUTI:n tuotannossa heinäkuun puolestavälistä kuun loppuun ilman erityisiä rajoituksia. Priorisointi tapahtuu kirjaston ja kirjastoryhmän mukaan. Ensimmäisen testijakson jälkeen teemme toisen testin seuraavilla rajoituksilla: LocalHoldsPriorityMaxHolds: 20, LocalHoldsPriorityFulfillmentSkips: 3. https://github.com/KohaSuomi/Koha/issues/1563

**Kirkes**
 * Tänä aamuna Tuusulassa ihmetelty varattujen niteiden palautuksen päätymistä "Virhe 500" -ilmoitukseen, mikä oli ilmeisesti seurausta Kohan viikkopäivityksen muutoksista Vaskin varaushyllyihin. Tilanne on nyt kehittäjien toimien myötä korjaantunut.

**Kyyti**
* Kotkassa tutkittu RFID-haravan toimimattomuutta. Kaksi käytössä olevaa RFID-haravaa toimivat toisen haravaläppärin kanssa, mutta toiseen haravaläppäriin ei saanut yhdistettyä kumpaakaan haravaa. Ongelma löytyi Windowsin/langattoman verkon adapterin asetuksista. IP-osoite määritykset olivat jostain syystä nollautuneet. ICT asetti ne uudelleen ja nyt molemmat RFID-haravat toimivat taas kummankin haravaläppärin kanssa.

[Palaa muistion alkuun](https://koha-suomi.fi/paakayttajat2026#viikko-27) - [Palaa sivun alkuun](/paakayttajat2026)

## Viikko 26

Aika: Ti 23.6.2026 klo 9.15<br />
Läsnä: Leena Kinnunen ja Pia Kusmin (Lappi), Janne Seppänen (Lastu), Anneli Österman (Koha-Suomi), Katariina Pohto ja Pirkko-Liisa Lauhikari (OUTI), Erika Miettinen (Kirkes), Hanna Ikonen (Lumme), Reetta Pihlaja (Siilinjärvi), Kati Sillgren (Helle), Hanna Hyttinen ja Auli Rantasalo (Vaara), Roosa Väisänen (Kyyti)

**Yhteiset**
* [Viikon 26 päivitys](https://github.com/KohaSuomi/Koha/discussions/2390)
* Huom: Fill other holds on record - sarakkeen arvona näkyy oletuksena Ei olemassa oleville säännöille, vaikka sitä ei ole niille määritetty laina- ja maksusääntöihin. Tämä on käyttöliittymäharha ja tieto ei ole tallennettuna tietokantaan. Kannattaa tarvittaessa (jos haluaa sen toimivan) poistaa sääntö ja luoda se uudelleen, jolloin myös sääntö tallentuu tietokantaan.

Etelästä pohjoiseen

**Lappi**
* Epäonnistuneita taustatöitä (Niteiden poisto eräajona) alkanut ilmestyä 12.6. lähtien normaalia enemmän. Tehdään tiketti
* 003-kentän siivousta tehty. ESINE-pohjassa kenttä ei ole pakollinen, lisätään pakollisuus
* Muutetaan Saamelaismuseon peruskokoelman tunnus SMPE -> SAMI (Sámi). Vanhalla tunnuksella olevien muutos tarvittaessa massana. 
* Kaikkiin automaatteihin, josta vielä puuttunut, on lisätty instituutiotieto AO

**Lastu**
* Asiakas maksanut verkkomaksun kahteen kertaan pankin viiveestä johtuen, saatiin raportilla kiinni ja palautettua asiakkaalle.
* Muuten normaalia ylläpitoa

**OUTI**
* Verkkokirjastossa otettu käyttöön Sarjan osat -välilehti.
* Käytössä olevat API-avaimen vaihdettu uusiin (valutus, Finna, Puppe).
* Varausten noutomuistutukset otettu käyttöön 22.6.2026. Otetaan toistaiseksi käyttöön omat käännökset verkkokirjaston viestiasetuksissa.

**Kirkes**
 * Elina lomalla 21.7. asti, Erika toimii Kirkes-pääkäyttäjänä sen aikaa

**Lumme**
* Epäonnistuneita taustatöitä niteiden poistosta eräajona alkanut ilmestyä myös Lumpeisiin 12.6. lähtien.
* Normaalia ylläpitoa.

**Siilinjärvi**
* Kuntasovellus ei ole toiminut nyt yli kuukauteen. Sovellustoimittaja on luultavasti vaihtumassa.

**Vaara**
* Normaalia ylläpitoa
* Asiakkuuksien yhdistämisen testaamisen liittyvä ensimmäinen testitilaus on vastaanotettu onnistuneesti, testaamista jatketaan.
* Pikalainan liittyvän säännön poistamista ja uudelleen tekemistä. Asetuksen laittaminen uudelleen sai toiminnon toimimaan.
* Kaupunkisovelluksen kirjasto osuuden toimimattomuutta on alettu selvittää sovellustoimittajan puolelta.

**Kyyti**
* Myös Kyytiin alkanut ilmestyä epäonnistuneita taustatöitä niteiden eräpoistosta 16.6. lähtien.

[Palaa muistion alkuun](https://koha-suomi.fi/paakayttajat2026#viikko-26) - [Palaa sivun alkuun](/paakayttajat2026)

## Viikko 25

Aika: Ti 16.6.2026 klo 9.15<br />
Läsnä: Leena Kinnunen ja Pia Kusmin (Lappi), Anneli Österman ja Pasi Kallinen (Koha-Suomi), Anni Mäki-Mantila (Vaski), Pirkko-Liisa Lauhikari (OUTI), Kati Sillgren (Helle), Hanna Ikonen (Lumme), Lauri Hänninen (Lastu), Elina Uotila (Kirkes), Hanna Hyttinen ja Auli Rantasalo (Vaara), Roosa Väisänen (Kyyti)

**Yhteiset**
* [Viikon 25 päivitys](https://github.com/KohaSuomi/Koha/discussions/2378)
* Kaukolainamoduulia käyttävät tai käyttöönottoa suunnittelevat: [003-kentän lisääminen FA-kuvailupohjaan](https://github.com/KohaSuomi/Koha/issues/2375)
* [Bug 40426 - Custom patron messages should have access to interlibrary loans information #2125](https://github.com/KohaSuomi/Koha/issues/2125)
  * ILL_SLIPille saisi osan kaukolainan tiedoista automaattisesti, tiketissä yhdenlainen ehdotus. Onko se yhtään käyttökelpoinen?
* Raportteja:
  * [Tietueet, joissa on tyhjä 003-kenttä](https://github.com/KohaSuomi/Koha/issues/2372)
  * [Tietueet, joissa on 001- tai 003-kentissä alussa tai lopussa ylimääräisiä välilyöntejä](https://github.com/KohaSuomi/Koha/issues/2373)
  * biblio_control_fields -aputaulu päivittyy tuotannoissa 5 minuutin välein, eli 001+003-kenttien korjaukset pitäisi näkyä raporteilla viimeistään 5 minuutin kuluttua korjauksesta.
  * [BTJ:n osakohdetuplat](https://github.com/KohaSuomi/Koha/issues/2380)

Pohjoisesta etelään

**Lappi**
* Käyttöoikeuksien mallipohjat otettu käyttöön
* Vuoden alussa Rovaniemen myöhästymismaksujen katto muuttui. Tieto korjattiin tuotantoon, mutta ei nextille, joten versionvaihdossa palautui vanha maksukatto. Kehittäjä korjasi virheelliset maksut (maksullinen tiketti). 
* Muuten normaalia ylläpitoa

**Vaski**
* Noutohyllyt otettu viime viikolla Turun pääkirjastossa käyttöön ja palaute enimmäkseen positiivista. Tärppäytystauon ja kiinniolon vuoksi käsittelyä odottavia varauksia kuitenkin edelleen paljon, ruuhkan purkamiseen menee aikaa.
* Kysyttiin tiketin https://github.com/KohaSuomi/Koha/issues/2040 edistämisen perään. Anneli lupasi ottaa esille KS palaverissa ja kannusti myös muita kimppoja tutustumaan tikettiin, jos tulee mieleen jotain huomioitavaa.

**OUTI**
* Määritelty väliaikaisesti kaikkiin kuvailupohjiin, että viivakoodin pituus voi olla maksimissaan 20 merkkiä. Tiketti: https://github.com/KohaSuomi/Koha/issues/2369
* Jos asiakkaalla on yksityisoikeudellisia maksuja, jotka eivät vaikuta lainauskieltoon, asiakas ei pysty tekemään varauksia verkkokirjastossa, tulee ilmoitus: "Hold cannot be placed. Reason: debt_limit". Lainojen uusiminen onnistuu. Tiketti: https://github.com/KohaSuomi/Koha/issues/2365
*  Otettiin viikolla 24 käyttöön verkkomaksujen esto klo 23:55 – 00:30.
*  Oulun it-tiimiltä tuli tieto, että hankintaportaalin sertifikaatti on vanhentunut 15.6.2026 klo 11:25. Koskee kaikkia kimppoja. Woiman Mikko Lampikoskelle laitettu tieto asiasta.
*  Varauksen noutomuistutukset on suunnitteilla ottaa käyttöön viikolla 26. Tehdään tiketti.

**Lumme**
* Varausten noutomuistutukset otettu käyttöön.
* Automaattien AO-kenttien korjailut jatkuvat.
* Normaalia ylläpitoa.

**Lastu**
* Normaalia ylläpitoa mm. kesätyöntekijöiden tunnuksia
* Valmistellaan varauksien noutomuistutuksen käyttöönottoa

**Kirkes**
* Kirkes-Finnaan otetaan tällä viikolla käyttöön verkkomaksujen esto klo 23:55-00:30.

**Vaara**
* Normaalia ylläpitoa
* Muutamissa toimipisteissä on ollut ongelmaa maksujen siirtymisessä Kohan ja kassan välillä, yhteys on toiminut osan päivästä aina normaalisti. Seuraamme tilannetta.

**Kyyti**
* Normaalia ylläpitoa

[Palaa muistion alkuun](https://koha-suomi.fi/paakayttajat2026#viikko-25) - [Palaa sivun alkuun](/paakayttajat2026)

## Viikko 24

Aika: Ti 9.6.2026 klo 9.15<br />
Läsnä: Hanna Ikonen (Lumme), Iina Niemi (Vaski), Janne Seppänen ja Lauri Hänninen (Lastu), Kati Sillgren (Helle), Tuomas Kunttu (Kyyti), Anneli Österman ja Kodo Korkalo (Koha-Suomi), Leena Kinnunen, Pia Kusmin ja Maria Joona (Lappi), Katariina Pohto ja Pirkko-Liisa Lauhikari (OUTI), Erika Miettinen ja Elina Uotila (Kirkes), Hanna Hyttinen (Vaara)

**Yhteiset**
* [Viikon 24 päivitys](https://github.com/KohaSuomi/Koha/discussions/2357)
* [Kesäkuun huoltokatko](https://github.com/KohaSuomi/Koha/discussions/2356) ke 10.6.2026
* Kirjastopäivien ammattimessuilla kävi kivasti väkeä tutustumassa Kohaan Koha-Suomen ständillä.

Etelästä pohjoiseen

**Lumme**
* Varausten noutomuistutukset otetaan käyttöön pe 12.6.
* Normaalia ylläpitoa.

**Vaski**
* Finvoice-lähetystiedostossa kenttien merkkimäärät on rajoitettu, esim kirjaston nimessä 35 merkkiin. Tähän ratkaisuna voisi olla katkaisu. Voisi katkaista esim ensimmäisestä sulkumerkistä, tämä poistaisi myös sen hassuuden että sulkutieto näkyy laskulla. Toissijaisena katkaisutapana tuo merkkimäärä. Vaski tekee kehitysehdotuksen.
* Uusi varaustennoutosysteemi otettu tänään käyttöön Turun pääkirjastolla.

**Lastu**
* Normaalia ylläpitoa

**Kyyti**
* En saanut Kyytin testillä kaukolainoihin muodostumaan nimeketietueita. Voisiko johtuja jaetun kuvailutietovarannon kokeiluista? Tiketti [2361](https://github.com/KohaSuomi/Koha/issues/2361)

**Lappi**
* Vaidettu hakutulosnäkymä takaisin laajaan tehdyn kyselyn perusteella.
* 21.5. tilaustietojen virheellisten EAN/ISBN-koodien vuoksi tulleet tupla-triplatietueet korjattu
* Normaalia ylläpitoa

**OUTI**
* Signumien siivousajo ajettu 8.-9.6. välisenä yönä. Otettu käyttöön Koha-Suomen uusi signum-liitännäinen, päivitetyt tarrapohjat ja lajittelevissa palautusautomaateissa sort_bin-määrityksiin perustuvat lajittelut. Hyvältä näyttää.
* Oulun laskuttajalta tuli tieto, että kun laskutusliitännäisen avaa selainistunnolla ensimmäisen kerran ja lataa työkalun sivun, tulee koko näytön laajuinen värikäs virheilmoitus, jossa ilmoitetaan, että tapahtui virhe ja luonti onnistui. Liittynee välimuistiin, joka OUTIssa on ohjeistettu tyhjentämään aina kun selain suljetaan tai Firefoxin versioon. Tiketti: https://github.com/KohaSuomi/koha-plugin-overdue-tool/issues/38
* Asiakkaalta oli tullut toive, että verkkokirjaston kirjautumissivulle ja asiakkaan omissa tiedoissa olevalle Vaihda PIN-koodi -sivulle saisi valittavaksi toiminnon, jolla hetkellisesti saisi näkyville, minkä PIN-koodin käyttäjä on kirjoittanut kenttään. Tästä on OUTIn oma Finna-tuki laittanut kehitysehdotuspyynnön Kansalliskirjastolle.
* OUTIssa on säännöllisesti tarkistettu Koha-käyttäjätunnusten oikeudet. Työ on manuaalisesti tehtynä erittäin hidasta ja työlästä. Pyritään saamaan käyttäjäkohtaiset oikeudet jollain raportilla suoraan tietokannasta ymmärrettävään muotoon. Tämäkin helpottaisi työtä jo merkittävästi.

**Kirkes**

* Yhdessä kirjastossa on ollut halukkuutta muuttaa omatoimikirjaston käyttö sallituksi vain erillisen lomakkeen allekirjoittaneille. Tämä vaatisi erilliset asiakastyypit ja aika lailla työtä, koska muutos koskisi jatkossa kaikkia kimpan omatoimikirjastoja. Keskustellaan vielä kimpan sisällä.

**Vaara**
* Verkkokirjaston yöllistä maksukatkoa pidennetty, sillä huomattiin että nykyinen käytössä ollut aika oli liian lyhyt nykyiselle Kohan maksuajolle.
* Normaalia ylläpitoa

[Palaa muistion alkuun](https://koha-suomi.fi/paakayttajat2026#viikko-24) - [Palaa sivun alkuun](/paakayttajat2026)

## Viikko 23

Aika: Ti 2.6.2026 klo 9.15<br />
Läsnä: Piia Semenoff ja Pirkko-Liisa Lauhikari (OUTI), Iina Niemi (Vaski), Anneli Österman, Pasi Kallinen ja Lari Strand (Koha-Suomi), Leena Kinnunen, Pia Kusmin ja Maria Joona (Lappi), Kati Sillgren (Helle), Erika Miettinen ja Elina Uotila (Kirkes), Janne Seppänen ja Lauri Hänninen (Lastu), Hanna Ikonen (Lumme), Tuomas Kunttu (Kyyti), Hanna Hyttinen ja Auli Rantasalo (Vaara)

**Yhteiset**
* [Viikon 23 päivitys](https://github.com/KohaSuomi/Koha/discussions/2347)
* Keskusteltiin [tiketistä #2187](https://github.com/KohaSuomi/Koha/issues/2187) ja ehdotuksesta, että henkilöasiakkaille, joiden huollettavaa on laskutettu, mutta huoltajasuhde poistuu lapsen täyttäessä tietyn iän lisättäisiin tietty asiakasmääre. Sen avulla sitten määritettäisiin, että nämä henkilöasiakkaat eivät poistu vuosittaisessa epäaktiivisten asiakkaiden poistoajoissa. Päätettiin, että varataan hetki aikaa kimpoissa pohtia asiaa ja palataan asiaan viikon 25 palaverissa.

Pohjoisesta etelään

**OUTI**
* Signumien siivousajo on päätetty tehtäväksi 8.-9.6. välisenä yönä. Kimpassa on nyt testattu päivitettyjä tarrapohjia ja ne näyttäisivät ainakin testillä olevan halutun näköisiltä.
* Tukipostia on tullut paljon. Kesällä kokonaan kiinni olevien kirjastojen toimenpiteet Kohassa työllistävät. Kimpassa on useampi kirjasto, jotka ovat remontin vuoksi kiinni tai menevät kiinni, ja nämä ovat vaatineet Kohaan toimenpiteitä.
* Oulussa Koskelan ja Myllyojan kirjastot suljetaan kuluvan vuoden aikana. Myllyojan kirjaston korvaajaksi 2027 alkupuolella avataan uusi Jääkärinkankaan kirjasto. Tuessa olemme miettineet ja  listanneet toimenpiteitä, mitä kirjastojen lakkautukset ja uuden kirjaston perustaminen vaativat Kohassa.
* Keskustakirjasto Saaren Lyngsoen palautusautomaatilla oli vahingossa täpätty virkailijaluukun näytöllä olevasta kalenterista päivämääräksi 12.1.2026, jolloin lainassa olleille niteille muodostui palautuspäiväksi 12.1.2026 vaikka oikeasti niitä oli palautettu 24.3. versionvaihdon jälkeen. Tämä tuli ilmi, kun palautettuja laskutettuja niteitä ei löytynyt kuluvalta viikolta "Palautetut laskutetut niteet"-raportilta, kun niiden palautuspäivämääräksi oli muodostunut 12.1. vaikka sen olisi pitänyt olla 24.5.2026.

**Vaski**
* Kiirettä pitelee tukipostin ja muutosprojektien kanssa. Turun pääkirjasto kiinni 6.6.-8.6. varaushyllymuutoksen takia. 

**Lappi**
* Sinetän kirjasto remontissa. Aineistojen varastoinnissa tehtiin inventaario ja n. 10% aineistosta hukassa.
* Lappi selvittää, onko Koha-Suomen ohje Omatoimilaitteet ja sähkökatkot ajantasalla
* Kohan dokumentaatioon toivotaan ohjeita järjestelmäasetusten suosituksiin niissä asetuksissa, joissa on esim. mahdollista jumittaa Koha, kuten niteiden massamuutos ja -poisto.
* Puolivuosittainen käyttäjätunnusten tarkistus (vain voimassaolo, ei oikeuksia)

**Kirkes**
* Kaukolainamoduulin käyttö on alkanut, ja muissa kimpoissa tehdyt raportit kiinnostavat. Lisäksi tehdään omia tarpeen mukaan.
* Ei muuta mainittavaa.

**Lastu**

* Hollola siirtynyt tuotantoon Raindance-integraation kanssa ilman ongelmia
* Muutettu ReservesMaxPickUpDelay-asetukseen 5 päivää, varaukset saavat tämän myötä jatkossa pääsääntöisesti 5-7 päivää noutoaikaa.

**Lumme**
* Normaalia ylläpitoa.

**Vaara**
* Normaalia ylläpitopa.

[Palaa muistion alkuun](https://koha-suomi.fi/paakayttajat2026#viikko-23) - [Palaa sivun alkuun](/paakayttajat2026)

## Viikko 22

Aika: Ti 26.5.2026 klo 9.15<br />
Läsnä: Leena Kinnunen, Pia Kusmin ja Maria Joona (Lappi), Anneli Österman ja Emmi Takkinen (Koha-Suomi), Elina Uotila ja Erika Miettinen (Kirkes), Pirkko-Liisa Lauhikari ja Piia Semenoff (OUTI), Reetta Pihlaja (Siilinjärvi), Hanna Ikonen (Lumme), Lotta Juvonen, Kati Sillgren (Helle), Tuomas Kunttu (Kyyti), Janne Seppänen ja Lauri Hänninen (Lastu), Hanna Hyttinen ja Auli Rantasalo (Vaara)

**Yhteiset**
* [Viikon 22 päivitys](https://github.com/KohaSuomi/Koha/discussions/2341)
* [Asiantuntijaryhmän muistio 5/2026](https://github.com/KohaSuomi/Koha/discussions/2333)
* Kirjastopäivät:
  * Koha-Suomen henkilökuntaa osallistuu kirjastopäivien ammattimessuille 3.-4.6.2026, oma messuosasto numero 4
  * Lari ja Pasi päivystää Koha-hommissa, muut messuilla
* Luovutaan käytännöstä merkitä Koha-tietovarannon wikiin kesälomat ja laitetaan vain Matrixissa/Elementissä nimen yhteyteen tieto lomallaolosta.
* Kun seuraavan kerran luodaan testit uudelleen, otetaan redusoinnissa mukaan 20 000 - 50 000 tietuetta entisen muutaman tuhannen sijaan. Tämä toivottavasti helpottaa versionvaihdon testailuja. Seuraavaa testien uusinta-ajankohtaa ei ole vielä päätetty, koska testeillä on menossa yhteisen kuvailutietovarannon luonti.
* Yhteisön versio 26.05 pitäisi ilmestyä tänään 26.5.2026.


Etelästä pohjoiseen

**Lappi**
* EditX-sanomissa vääriä koodeja EAN- ja ISBN-kentissä, aiheuttaa tuplia. Virheelliset koodit vaikuttivat siihen, että tilaukset eivät menneet toimittajalle. 
* Lapin kirjaston valmiussuunnitelma hyväksytty, sisältää myös lyhyesti varautumisen pidempiin Koha-katkoihin.

**Kirkes**
 * Kohan ohje suomeksi -osuudet Kirkesin osalta läpikäyty, Elina ei ole vielä kommentoinut tikettiä.
 * Erikalle tullut kirjastoauton henkilökunnalta kysymys asetuksesta, jolla saa näkyviin viimeistä edelliset, muutamat asiakkaat. Asiakaslista ei ole autolaisten palautteen mukaan Koha-versionvaihdon jälkeen toiminut toivotusti, ja etenkin viime viikolla on ilmennyt ongelmaa, jossa virkailijan istunnon ensimmäinen asiakas jää asiakaslistalle, eikä asiakaslista päivity sitä mukaa, kun asiakkaita tulee. Erika varmistaa, ilmeneekö ongelma yhdellä vai useammalla välilehdellä Kohaa käytettäessä.

**OUTI**
* Viikko 21 meni lähes kokonaan lasten ja nuorten aineistojen niteiden siirtoprojektissa omille hyllypaikoille. Siirrettiin noin 645 000 nidettä Lapset- tai Nuoret-hyllypaikalle. Seuraavaksi työnalla on käytössä olevien tarrapohjien päivitys ja testaus. Sen jälkeen voidaan ajaa OUTIssakin signumien siivousajo ja ottaa käyttöön uusi signum-liitännäinen. Siivousajoa on alustavasti suunniteltu kesäkuun toiselle viikolle.
* Oulun kuvailusta tuli ihmettelyä, että yhden musiikkiaineiston osakohdetietueen aineistotyyppi on Celia ja sillä on nide. Muuta järjellistä selitystä tapaukselle ei löydetty kuin, että kirjastossa oli muokattu osakohteen tietuetta ja muutettu aineistotyypiksi Celia-äänikirja ja tietueelle oli tallennettu nide.
* Oulun kolme laskutettua ja palautettua lainaa eivät tule raportille ”Palautetut, laskutetut niteet”, syytä ei ole vielä saatu selvitettyä.
* Helmet-kirjastoista on tullut pyyntö liittyen EditX-rajapintaan. Heitä kiinnostaisi Kohan EditX:n tilaus- ja vastaanottoviestit, kun siirtyvät uuteen Ciero-kirjastojärjestelmän, jolloin heillä on hankintapuolella edessä tilaus- ja vastaanottosanomien viestintämuodon vaihtaminen editfactista EditX:ään. Sovittiin, että kehittäjät ottavat suoraan tietokannasta kopiot tilaussanomista. Vastaanottosanomista ei jää kopioita Kohaan.

**Siilinjärvi**
* Kuntasovellus ei ole näyttänyt asiakkaan lainoja ja varauksia viikkoon. Hion Digital paikallisti ongelman Finnan rajapinnan uuteen Cloudflare-suojaukseen, mutta ensimmäinen korjausyritys ei vielä tuottanut tulosta.

**Lumme**
* Kohan ohje päivitetty meidän osalta Ceeposta lukuunottamatta.
* Tyhjiä AD-kenttiä lähettäneiden ja siten asiakkaiden tilien lukkiutumisia aiheuttaneiden automaattien ongelma selvisi. Kyseessä oli kaksi palautusautomaattia, joissa oli mahdollisuus saada palautuskuitti sähköpostiin. Tähän käytettiin patron information request-sanomaa, jotta asiakkaan sähköpostiosoite saadaan selville. Laite lähetti requestin ilman pin-koodia, minkä vuoksi tästä on aiheutunut kirjautumisyritysten kasvamista ja tilien lukkiutumisia. Tiketti #2336.

**Helle**
* Otettu käyttöön uusi Hyllypaikka T - Teinit/Tonåringar.
* Otettu käyttöön Tarkka haku -toimintoon Hakuapuri.
* Raportterin käyttöönotto käynnistetty Porvoon IT-tuen kanssa. Aloituspalaverissa oli kehittäjistä mukana Johanna Räisä.

**Kyyti**
* Roosa jäänyt lomalle. Pääkäyttäjät lomat ovat peräkkäin, joten päivystys toimii läpi kesän.
* Kohan ohjeet päivitetty Kyytin osalta
* Kouvolan kirjasto on otettu mukaan kierrätysteemaiseen EU-hankkeeseen, jossa mukana mm. XAMK ja paikallinen kierrätyskeskusta pyörittävä säätiö. Kirjaston rooli on pyörittää tavaralainausta. Tämä edellyttää tavaroiden kuvailua Kohaan. Mietinnässä miten tämä toteutetaan. Tavaralainaus ja niiden huolto tapahtuu kierrätyskeskuksen tiloissa.
* Kyyti ottaa syksyllä käyttöön Broomworks oy:n hankintaportaalin.

**Lastu**
* Ahtialan kirjaston muuton valmistelua, muuten normaalia ylläpitoa

** Kassan yhteys saatu toimimaan ja maksut siirtyvät nyt normaalisti Kohan ja kassan välillä.
** Normaalia ylläpitoa

[Palaa muistion alkuun](https://koha-suomi.fi/paakayttajat2026#viikko-22) - [Palaa sivun alkuun](/paakayttajat2026)

## Viikko 21

Aika: Ti 19.5.2026 klo 9.15<br />
Läsnä: Anneli Österman ja Pasi Kallinen (Koha-Suomi), Tuomas Kunttu (Kyyti), Hanna Ikonen (Lumme), Erika Miettinen ja Elina Uotila (Kirkes), Pirkko-Liisa Lauhikari, Katariina Pohto ja Piia Semenoff (OUTI), Maria Joona, Leena Kinnunen ja Pia Kusmin (Lappi), Hanna Hyttinen (Vaara), Kati Sillgren (Helle), Janne Seppänen ja Lauri Hänninen (Lastu)

**Yhteiset**:
* [Viikon 21 päivitys](https://github.com/KohaSuomi/Koha/discussions/2325)
* [Varoitus liian pitkistä viivakoodeista](https://github.com/KohaSuomi/Koha/issues/2324)
  * voiko skeeman muuttaa 20 merkkiin?
  * miten käy kaukolainojen viivakoodeille, jotka saattavat olla yli 20 merkkiä pitkiä?
  * voisko yhteisössä muuttaa API niin, että se tarkastaisi käytössä olevasta skeemasta kentän pituuden, eikä noudattaisi yhteisön merkkirajoitusta?
* [Testattaviin](https://github.com/orgs/KohaSuomi/projects/4/views/8) voisi aina merkitä Testanneet kimpat -kohtaan oman kimpan nimen, kun olette testanneet. Tämä helpottaa Koha-Suomea seuraamaan, kuinka monta testausta on tullut.
  * Toiminnossa on ollut jotain omituisuutta ja tuntuu kuin osa merkinnöistä katoaisi "itsekseen". Tarkistattehan, että ette ainakaan vahingossa poista toisten merkintöjä ja kirjoitatte oman merkintänne muiden merkintöjen perään.
* Onko muokattuun [Vanhentuneet hyllyvaraukset -raporttiin](https://github.com/KohaSuomi/Koha/issues/2290) tullut kommentteja käyttäjiltä?

Pohjoisesta etelään

**Kyyti**
* Kouvola päättänyt ottaa Kohan kaukolainaosion käyttöön ensi vuodenvaihteessa.

**Lumme**
* Normaalia ylläpitoa.
* Kohan ohje pyritään saamaan meidän osalta valmiiksi deadlineen mennessä.

**Kirkes**
* Kerava ottaa käyttöön Toshiba MyPC asiakaskoneiden varausohjelman kesäkuun alusta. Integraatio on toteutettu ja henkilökuntaa koulutetaan parhaillaan.

**OUTI**
* Aloitettu lasten ja nuorten aineistojen hyllypaikkasiirrot omille hyllypaikoille. Niteet siirretään joko signumissa olevan sijaintipaikkalyhenteen mukaan Lapset tai Nuoret hyllypaikoille tai jos signumissa ei ole hyllypaikkatietoa, siirrot tehdään YKL-lisäluokan asiasanan mukaan. Elokuvissa ja konsolipeleissä käytetään myös ikärajoja. Kirjastoilla on tosi monenlaisia tietoja signumeissa. Työ on erittäin hidasta. Osa Oulun ulkopuolisista kirjastoista pähkäilevät lajittelevien palautusautomaattien sort_bin-määritysten kanssa.
* Kesällä kiinni menevien kirjastojen sulkutoimenpiteet ovat taas alkaneet. Kiinni olevilta kirjastoilta on Oulussa ylitetty kalentereista kaksi ensimmäistä viikkoa. Kirjastoille tehdään omat noutoilmoitukset, joissa kerrotaan missä kirjastossa varaukset on noudettavissa kiinniolon aikana.
* Pari Oulun kirjasota meni yllättäen kiinni viime viikolla päiväksi, joka aiheutti lisätyötä.
* Kaikkea muuta normaalia tukityötä.

**Lappi**
* Normaalia ylläpitoa

**Vaara**
* Varauksen noutomuistutus otettu käyttöön
* Kassan toimintaa testattu, ongelma ei vielä ratkennut. Selvittely jatkuu.
* Normaalia ylläpitoa

**Lastu**
* [Genre/muoto-asiasanassa olevat sulkumerkit rikkovat hakulausekkeen](https://github.com/KohaSuomi/Koha/issues/2316), tämä korjaantui muutoksella `QueryRegexEscapeOptions` ja `UseICUStyleQuotes` järjestelmäasetuksiin
* Ahtialan kirjaston muuton valmistelua, muuten normaalia ylläpitoa

[Palaa muistion alkuun](https://koha-suomi.fi/paakayttajat2026#viikko-21) - [Palaa sivun alkuun](/paakayttajat2026)

## Viikko 20

Aika: Ti 12.5.2026 klo 9.15<br />
Läsnä: Johanna Räisä (Koha-Suomi), Maria Joona ja Pia Kusmin (Lappi), Erika Miettinen ja Elina Uotila (Kirkes), Hanna Ikonen (Lumme), Piia Semenoff ja Pirkko-Liisa Lauhikari (OUTI), Lotta Juvonen (Helle), Reetta Pihlaja (Siilinjärvi), Kati Sillgren (Helle), Tuomas Kunttu (Kyyti), Hanna Hyttinen ja Auli Rantsalo (Vaara), Janne Seppänen ja Lauri Hänninen (Lastu)

**Yhteiset**:
* [Viikon 20 päivitys](https://github.com/KohaSuomi/Koha/discussions/2315)
* Testeille on lisätty uusi järjestelmäasetus [RunTestCronjobs](https://koha-suomi.fi/dokumentaatio/jarjestelmaasetukset/#runtestcronjobs), jolla pitää pääkäyttäjien itse käydä laittamassa ajastetut ajot päälle tarvittaessa. Tarkemmat tiedot oheisessa dokumentaatiossa.
* [Toukokuun kuukausihuolto](https://github.com/KohaSuomi/Koha/discussions/2310)
* Uusi raportti [001+003-tuplat](https://github.com/KohaSuomi/Koha/issues/2306)
  * raportin tarvitsema aputaulu luodaan tuotantoihin viikkopäivityksen yhteydessä. Sitä ennen raportti ei toimi (kuin vaski-testillä, johon aputaulu on luotu).
* [Tilauksen peruutus ei varoita että niteet poistetaan #2050](https://github.com/KohaSuomi/Koha/issues/2050)
  * Uusi CSS-rimpsu, jonka voi lisätä, jos haluaa varoittaa käyttäjiä niteiden poistumisesta.
* Muistutus: Kohan ohje suomeksi -ohjeen päivityksen versioon 25.05 on sovittu deadlineksi toukokuun 2026 loppu.
* [IntranetUserCSS-kirjasto](https://koha-suomi.fi/dokumentaatio/intranetusercss/) päivitetty versioon 25.05

Etelästä pohjoiseen

**Lappi**
* Vuoden 2025 lehtitilaukset suljettu
* Normaalia ylläpitoa

**Kirkes**
* Ei mainittavaa

**Lumme**
* Tuli ilmi tapaus, jossa Varkauden automaatti oli laittanut tyhjiä PIN-koodikyselyjä. Tämän johdosta asiakkaille oli tullut virheellisiä kirjautumisyrityksiä ja tilejä mennyt lukkoon. Automaattitoimittajaa on informoitu korjaamaan asia.
* Ke 13.5. Lumme-kirjastojen yhteinen koulutuspäivä.

**OUTI**
* Verkkokirjasto-Finnassa on käytetään hyllypaikkojen fasetissa sanaa Osasto. OUTI selvittää voiko halutessaan fasetin termin muuttaa kimppakohtaisesti.
* OUTIssa maksut eivät siirtyneet Kohasta Ceeposiin eivätkä toisin päin. CPU ja Digi selvittivät ongelmaa ja yhteys saatiin palautettua palomuurin avauksella. Emme tiedä mistä ongelma johtui.
* OUTIn Koha-tuki virkistyspäivällä ke 13.5., joten silloin ei olla koneen äärellä. Koha-tuki seuraavan kerran normaalisti linjoilla pe 15.5.

**Siilinjärvi**
* Ei mainittavaa. Koha-ohje työn alla.

**Helle**
* YKL-luokitus ei toimi tiedonhaun Hakuapurissa. Tiketti [Tiedonhaun Hakuapuri: YKL-luokituksen käyttö hakuapurina tarvinnee säätöä](https://github.com/KohaSuomi/Koha/issues/2317)
* Saisiko käyttöön ominaisuuden [Koha muistuttamaan tilauksen poistotarpeesta, kun tietueen hankinnassa oleva nide poistetaan](https://github.com/KohaSuomi/Koha/issues/2318)

**Vaara**
*Normaalia ylläpitoa

[Palaa muistion alkuun](https://koha-suomi.fi/paakayttajat2026#viikko-20) - [Palaa sivun alkuun](/paakayttajat2026)

## Viikko 19

Aika: Ti 5.5.2026 klo 9.15<br />
Läsnä: Anneli Österman ja Pasi Kallinen (Koha-Suomi), Piia Semenoff ja Pirkko-Liisa Lauhikari (OUTI), Maria Joona ja Pia Kusmin (Lappi), Tuomas Kunttu ja Roosa Väisänen (Kyyti), Hanna Ikonen (Lumme), Reetta Pihlaja (Siilinjärvi), Anni Mäki-Mantila (Vaski), Kati Sillgren (Helle), Erika Miettinen ja Elina Uotila (Kirkes), Hanna Hyttinen ja Auli Rantasalo (Vaara), Janne Seppänen (Lastu)

**Yhteiset**
* [Viikon 19 päivitys](https://github.com/KohaSuomi/Koha/discussions/2304)
* Uusia ja muokattuja raportteja:
  *  [008=swe, 040b=tyhjä ja 336a=text](https://koha-suomi.fi/dokumentaatio/raporttikirjasto/#tietueet-joissa-008ssa-on-kielikoodina-swe-ja-040b-on-tyhj%C3%A4-sek%C3%A4-336a-on-text)
  *  Vanhentuneet noutamattomat varaukset -raportti muokattu hakemaan varaukset cancellation_reason-tiedon perusteella. Kaipaa vielä testailuja [tikettiin #2290](https://github.com/KohaSuomi/Koha/issues/2290).
* Testejä ei tehdä toistaiseksi uusiksi, koska testeillä on työnalla [Jaetun kuvailutietovarannon muodostaminen](https://github.com/KohaSuomi/Koha/issues/2253)

Pohjoisesta etelään

**OUTI**
* Oulun kaupungin Teamseihin tulee käyttöön 11.5.2026 kaksivaiheinen tunnistautuminen joko esim. Authenticator-sovelluksella tai sähköpostiin lähetettävällä koodilla.

**Lappi**
* Normaalia ylläpitoa

**Kyyti**
* Kyyti-Finnan viestiasetusten muuttaminen saatiin vihdoin korjattua 22.4. Versiopäivityksestä lähtien eli kuukauden verran oli poissa käytöstä. Tiketti [2277](https://github.com/KohaSuomi/Koha/issues/2277)

**Lumme**
* Uusiin pikalainoihin oli Kohassa jostain syystä tullut lainauksen yhteydessä ilmoitus lyhennetystä laina-ajasta ja 14pv laina-aika 10pv laina-ajan sijaan. Ongelma ei toistunut tällä viikolla.
* Normaalia ylläpitoa.

**Siilinjärvi**
* Eipä mainittavaa.

**Vaski**
* Mietitty mihin omiin liitännäisiin KaTi-tietokanta tulee vaikuttamaan ja oltiin jääty pohtimaan Pupen tilannetta. Anneli tarkisti, että työryhmällä on kuitenkin myös Puppe ylhäällä eli asia ok.
* Sovittiin, että edit_public_list_contents-käyttöoikeuden lisäämisestä halutuille käyttäjille tehdään tiketti (Vaski tekee).
* Saatu kysely PressReaderin rajapintaan liittyen (kyselyssä tiedustellaan yleisten kirjastojen kantaa kilpailutusta varten). Muille samanlaista kyselyä ei ollut tullut, joten jaettiin se vielä Matrixissa jos jollakulla tulisi siihen mieleen jotakin kommentoitavaa.

**Helle**
* Versionvaihto toi mukanaan Kaukolaina-toimintoon uusia välilehtiä. Välilehtien nimissä mm. ruotsinnos-puutteita. 
[Kaukolainatoimintoon ruotsinnoksia](https://github.com/KohaSuomi/Koha/issues/2307)

**Kirkes**
* Telia on tiedustellut, halutaanko tekstiviestien KIRKES-lähettäjätunnus luvittamisen lisäksi suojata. Suojaaminen voisi olla järkevää, koska se estäisi mahdolliset väärinkäytökset tai sen, että jokin muukin toimija luvittaisi saman lähettäjätunnuksen. Elina selvittelee asiaa.

**Vaara**
* Normaalia ylläpitoa.
* Kasan yhteys ei ole vielä toiminut, mutta ollaan yhteyksissä toiseen osapuoleen, jotta voidaan aloittaa testaus.

[Palaa muistion alkuun](https://koha-suomi.fi/paakayttajat2026#viikko-19) - [Palaa sivun alkuun](/paakayttajat2026)

## Viikko 18

Aika: Ti 28.4.2026 klo 9.15<br />
Läsnä: Elina Uotila ja Erika Miettinen (Kirkes), Iina Niemi (Vaski), Anneli Österman, Emmi Takkinen ja Lari Strand (Koha-Suomi), Reetta Pihlaja (Siilinjärvi), Maria Joona, Leena Kinnunen ja Pia Kusmin (Lappi), Hanna Hyttinen ja Auli Rantasalo (Vaara), Hanna Ikonen (Lumme), Lotta Juvonen (Helle), Katariina Pohto ja Piia Semenoff (OUTI), Janne Seppänen ja Lauri Hänninen (Lastu)

**Yhteiset**
* [Viikon 18 päivitys](https://github.com/KohaSuomi/Koha/discussions/2291)
* [Kaukolainan "Maksettu hinta"-kenttä ei hyväksy pelkkää numeroa 0](https://github.com/KohaSuomi/Koha/issues/2138#issuecomment-4265833916) - mielipiteitä siitä, miten edetään?
  * Ei ole tarvetta tehdä mitään. Tiketti suljettiin.
* Tikettien seuranta -projektiin uusia valittavia vaihtoehtoja
  * Testattavat-välilehdelle lisätty mahdollisuus suodattaa vasemmasta reunasta testaajan mukaan. Tämä toivottavasti auttaa silloin, kun etsitte pääkäyttäjien testattavaksi merkittyjä tikettejä.
    * <img width="676" height="388" alt="kuva" src="https://github.com/user-attachments/assets/9acec360-d191-4d11-a4b8-3df94046afde" />
  * Tiketille valittaviin vaihtoehtoihin / ominaisuuksin on lisätty vaihtoehdot "Tarvittavien testausten määrä" ja "Koha-Suomen branch" (Koha-Suomen henkilökunta täyttää nämä). Vaihtoehtojen keskinäistä järjestystä myös hieman säädetty ja turhia vaihtoehtoja poistettu.
    * <img width="372" height="645" alt="kuva" src="https://github.com/user-attachments/assets/3ee98b21-d422-49e0-9e63-0750c1960235" />
  * Palaverin aikana ideoitiin myös uusi vaihtoehto "Testanneet kimpat", johon voi käydä kirjoittamassa oman kimpan nimen, kun joku omasta kimpasta on jo testannut.
    * <img width="1625" height="941" alt="kuva" src="https://github.com/user-attachments/assets/f98a3bd1-eeaf-4099-a954-a252d89a519b" />
* Ottakaa seurantaan [jaetun kuvailutietovarannon tiketti](https://github.com/KohaSuomi/Koha/issues/2253), jotta pysytte perillä, miten asia etenee. Testit voivat mennä pois käytöstä lyhyelläkin varoitusajalla.
* [Versionvaihdossa automaattisesti tulleen list_borrowers-oikeuden poistaminen tietyiltä käyttäjiltä](https://github.com/KohaSuomi/Koha/issues/2192) kaipaisi kommentteja, kuinka asian kanssa edetään (vai tarvitseeko edetä mitenkään). /Emmi

Etelästä pohjoiseen

**Kirkes**
 * Elina ollut IT-palveluihin yhteydessä tekstiviestin lähettäjän luvitus -asiasta, tarkoitus olisi rekisteröidä viestien lähettäjäksi "kirkes".
 * Erika kopioinut Kohan ohjeesta noutoilmoituspohjan Kirkes-Kohaan, koska meillä ei ole ollut pohjassa ennen items.barcode-kenttää. Tarkoitus oli saada nidetunnus näkymään tekstareissa, jotta viestit yksilöityisivät. Se ei kuitenkaan ole onnistunut. Tutkitaan seuraavaksi Lastusta saatua viestipohjaa.
 * Keskusteltiin tavoista saada lukukirjapaketti lainattavaksi yhdelle koodille, jolloin jokaista paketin nidettä ei tarvitsisi käsitellä erikseen lainatessa ja palautettaessa.

**Vaski**
* Ei kummempaa raportoitavaa

**Siilinjärvi**
* Ei mainittavaa, paitsi Siili-testin kirjautumissivuksi oli salaperäisesti vaihtunut jotain outoa, se on jo korjattu ennalleen.

**Lappi**
* Normaalia ylläpitoa.
* Kysymys: Olisiko mahdollista saada ominaisuus, jossa käyttäjän voi itse valita, onko hakutuloksessa suppea vai laaja näkymä? Larin mukaan teknisesti toteutettavissa. Pitää tehdä tiketti yhteisöön.

**Vaara**
* Siirrettiin noutomuistutusten käyttöönotto toukokuun puoliväliin.
* Valmistautumista Viinijärven kirjaston muuton tuleviin vaiheisiin, tällä viikolla varausten jäädyttäminen.
* Normaalia ylläpitoa.

**Lumme**
* Ei mainittavaa.

**OUTI**
* Oulun elokuvakeskuksen kirjaston aineistoa voi taas varata muutaman vuoden tauon jälkeen. Viime viikolla muokattiin sen aineisto varattavaksi.
* Lasten ja nuorten hyllypaikkamuutoksen ja signum-muutoksen valmistelua. Viikolla 21 tehdään OUTI-kirjastojen hyllypaikka-ajot ja toukokuun lopulla/kesäkuun alussa Pasi tekee signum-ajot.
* Elokuvakeskuksella on käytössä eri luokitusjärjestelmä (Classification Scheme for Literature on Film & Television) jonka vuoksi itemcallnumber ja cn_sort-kentät poikkeavat muista OUTIn kokoelmista. Tämä huomioidaan signum-ajossa.
* Oulussa Webkake on saatu tyhjennettyä tilauksista ja suunnitelmissa on irtisanoa se toukokuun lopussa.

[Palaa muistion alkuun](https://koha-suomi.fi/paakayttajat2026#viikko-18) - [Palaa sivun alkuun](/paakayttajat2026)

## Viikko 17

Aika: Ti 21.4.2026 klo 9.15<br />
Läsnä: Anneli Österman, Johanna Räisä, Lari Starnd (Koha-Suomi), Leena Kinnunen, Pia Kusmin ja Maria Joona (Lappi), Elina Uotila (Kirkes), Kati Sillgren (Helle), Päivi Knuutinen, Auli Rantasalo ja Hanna Hyttinen (Vaara), Pirkko-Liisa Lauhikari (OUTI), Janne Seppänen ja Lauri Hänninen (Lastu), Reetta Pihlaja (Siilinjärvi)

**Ihania eläkepäiviä Päiville!**
<img width="500" height="800" alt="kortti" src="https://github.com/user-attachments/assets/d2674e8b-8ace-47c2-af1f-60358e97e707" />
Kiitos kuluneista työvuosistasi ja uurastuksestasi Kohan ylläpidon ja <br />kehityksen eteen! Nauti ansaituista eläkepäivistä mukavien asioiden äärellä!

**Yhteiset**
* Olisiko jollain kiinnostusta tulla pääkäyttäjien edustajaksi kuvailuryhmään Päivin jäädessä eläkkeelle?
  * Vastuut: kertoa asioista pääkäyttäjien kannalta, TäTissä raporttien tekoa ja pientä ylläpitoa
  * Leena tiedustelee alustavasti, olisiko Mauri kiinnostunut
* [Viikon 17 päivitys](https://github.com/KohaSuomi/Koha/discussions/2272)
* Ehdotus: Jos pyydetään laittamaan tiketti suoraan Bugzillaan, niin pitäisikö niistä tehdä tiketti myös Bugiton-tietovarantoon?
  * Ei mielellään kuitenkaan Koha-tietovarantoon, koska siellä ne häiritsevät meidän omaa kehitystyön seuraamista.
  * Päätös: Lisätään Bugittomaan
* [Muutos 942-kentän yhdistämissääntöön](https://github.com/KohaSuomi/Koha/issues/2261)
  * Käykää kaikki kommentoimassa tikettiin, kun olette tehneet muutokset omassa kimpassanne.
* Johannan tiketti [tekstiviestien lähettäjänimistä](https://github.com/KohaSuomi/Koha/issues/2262) - merkitkää tikettiin, minkälaisen nimen kimppanne on luvittanut.
* [Tiketti #962](https://github.com/KohaSuomi/Koha/issues/962) - toteutuksesta puuttuu vielä toivottu Ikäraja-fasetti. Onko sille vielä tarvetta vai voiko tiketin sulkea?
* Johanna tehnyt [Github-automaation](https://github.com/KohaSuomi/koha-suomi-utility/issues/118), joka sulkee tiketit, jotka ovat Ratkaisu ehdotettu -tilassa, eikä niissä ole kommenttia yli 30 päivään. Ajetaan maanantaisin.
* [Finnamaterials-ajojen muutoslokitaulujen tyhjennys tietokannoista #2267](https://github.com/KohaSuomi/Koha/issues/2267)
* Kirjastolaisia Koha-Suomen ständille kertomaan Kohasta Kirjastopäivien ammattimessuille?
  * Yhden ihmisen ständivuoro maksimissaan tunti
  * Ei tarvitse olla koko ajan kirjastolaisia ständillä
  * Tarkoituksena olisi tarvittaessa kertoa Kohasta ja sen käytöstä käyttäjän kannalta
  * Mukaan ständille voi ilmoittautua [tällä lomakkeella](https://forms.gle/yYuiJ4QAnkRtk95w6) joko kaikki yhdellä ilmoituksella tai henkilöt itse
 
**Lappi**
* Varaushyllystä poimittu vanhentuneita varauksia, ja näille tulostui palauttaessa viimeisen noutopäivän noutokuitti. Syynä oli mahdollisesti ko. kirjaston eräpäiväkalenterin muutos varausten noutoajan ajalta. Asiakkaalle lähtevissä kuiteissa on viimeiset noutopäivät ovat kuitenkin erit.
* Muuten normaalia ylläpitoa

**Kirkes**
* Kaukolainamoduulin testailu aloitettu.
* Kohan uutiskirjeen 1/2026 deadline on ensi viikon keskiviikkona 29.4. [Linkki Google docs -pohjaan](https://docs.google.com/document/d/1-W46CdTUVsuFPlVt6feS2z_POwyVq3_LF2ublqKSvTQ/edit?usp=sharing).

**Vaara**
* Uuden palautusautomaatin lajittelu näyttää tässävaiheessa menevän oikein viimeisimpien tehtyjen muutosten ansiosta.
* Päivi jää nyt lomille ja sen jälkeen eläkkeelle pääkäyttäjän tehtävästä. Päiviltä vielä kiitokset kaikille!
* Normaalia ylläpitoa.

**OUTI**
* Kempeleen kirjastossa on menossa peruskorjaus, jota tehdään vaiheittain. Kokoelmaa on muutettu Muuttolaatikossa-tilaan sitä mukaan kuin remontti on edistynyt.
* Kimpan kunnille on laitettu ensi-infoa palautusautomaateille tarvittavista lajittelumuutoksista, kun signumeista poistuu hyllypaikkalyhenteet ja lajittelut pitää jatkossa tehdä sort_bin-määrityksillä.
* Oulun kuvailusta tuli tieto, ettei MARC-virheraporttien linkit toimi, antavat virhettä ”Error 404”. Versiopäivityksessä hakemistoja ei ollut siirretty uuteen versioon. Asia korjattu.

**Lastu**
* Henkilökunnalta tullut palautetta, että [Niteet, jotka odottaa uudelleenpalautusta varauksen vuoksi](https://koha-suomi.fi/dokumentaatio/raporttikirjasto/#niteet-jotka-odottaa-uudelleenpalautusta-varauksen-vuoksi)-raportilta puuttuisi osa uudelleenpalautusta vaativista niteistä, ja niitä on löytynyt hyllystä. Vaikuttaisi siltä, että ongelma oli raportin viimeisellä rivillä `and itemnumber not in (select itemnumber from branchtransfers where datearrived is not null)`, sillä tämän poistamalla tuloksia saatiin raportille enemmän. Testaillaan poistaa tuo rivi raportilta.
* Palautetta tullut myös siitä, että jos kuljetettavan varauksen peruu, jää niteen kuljetustila kuitenkin voimaan. Tästä on [vanha tiketti olemassa](https://github.com/KohaSuomi/Koha/issues/2261), käyty myös kommentoimassa tätä ongelmaa ratkovaa yhteisön tikettiä, että tähän saataisiin korjaus.

**Siilinjärvi**
* Ei raportoitavaa.

Pohjoisesta etelään

[Palaa muistion alkuun](https://koha-suomi.fi/paakayttajat2026#viikko-17) - [Palaa sivun alkuun](/paakayttajat2026)

## Viikko 16

Aika: Ti 14.4.2026 klo 9.15<br />
Läsnä: Iina Niemi (Vaski), Katariina Pohto, Piia Semenoff ja Pirkko-Liisa Lauhikari (OUTI), Päivi Knuutinen, Auli Rantasalo, Hanna Hyttinen (Vaara), Anneli Österman ja Pasi Kallinen (Koha-Suomi), Elina Uotila (Kirkes), Kati Sillgren (Helle), Janne Seppänen ja Lauri Hänninen (Lastu), Tuomas Kunttu (Kyyti), Leena Kinnunen, Pia Kusmin ja Maria Joona (Lappi)

**Yhteiset**
* [Viikon 16 päivitys](https://github.com/KohaSuomi/Koha/discussions/2258)
* [Kohan ohje suomeksi päivitys versioon 25.05](https://github.com/KohaSuomi/Koha/issues/2037) - määräaika 29.5.2026
* [Kuvailukoulutus 1/2026](https://github.com/KohaSuomi/Koha/discussions/2171) ensi viikolla ti 21.4.2026 klo 13

Etelästä pohjoiseen

**Vaski**
* Palvelupäällikkö Asko Autio siirtymässä muihin tehtäviin 1.5. alkaen.

**OUTI**
* OUTIssa ja Lastussa on ilmennyt, että tietueiden siirto Tietuesiirtäjällä Melindaan ei aina ole onnistunut. Ilmeisesti Melindan REST ei käsittele tietueita tarpeeksi nopeasti ja siksi ehtii tulla timeout. Ongelmaa selvitetään Kansalliskirjaston kanssa. Tiketti: https://github.com/KohaSuomi/Koha/issues/2256
* Kimpan kunnista on pyydetty listausta Lasten ja nuorten -hyllypaikalla olevien niteiden sijaintipaikkalyhenteistä, joita ovat käyttäneet signumeissa. Sijaintipaikkalyhenteiden perustella pystymme siirtämään suurimman osan niteistä joko Lasten tai Nuorten hyllypaikoille. Kirjastot, joiden niteiden signumeissa on pelkästään Kohan hyllypaikkatieto LN, siirrot ajetaan YKL-lisäluokan mukaan.
* Pasi on tehnyt myös OUTIssa signum muutoksen testiajon ja tällä hetkellä muutokseen tarttuu 97,5 % OUTIn niteistä.

**Vaara**
*  Kuvailun ohjeet päivitetty.
*  Tehty valmisteluita Viinijärven kiinnioloon.
*  Normaalia ylläpitoa.

**Kirkes**
* Ei ihmeitä, kaukolainamoduulin käyttöönottoa valmistellaan.

**Helle**
* Porvoon kirjastojen kellutussäänöt poikkeuksineen määritelty floatrules-asetukseen. Aiemmin käytössä olleet Porvoon kellutusryhmät poistettu käytöstä.

**Lastu**
* Weasel Software pitänyt esittelyn Kelluttimesta myös Lahdelle, jäädään pohtimaan hyötyjä investointiin nähden
* Ahtialan kirjasto menee toukokuun lopussa kiinni ja avaa uudessa Myllypohjan monitoimitalossa elokuussa, valmisteltu sulkua

**Kyyti**
* Henkilökunnalta tuli ilmoitus, että kun teoksen niteeseen oleva aktiivinen nidevaraus on ensimmäisenä varausjonossa, näkyy hyllyvarauslistalla aina nidevarauksen noutokirjasto, vaikka nidevarattu nide olisi lainassa/kuljetuksessa/kadonnut jne. Tästä on tehty tiketti: https://github.com/KohaSuomi/Koha/issues/2259

**Lappi**
* Niteiden erämuokkausella oli muutettu yhden lehtitietueen niteiden kotikirjasto samaksi. Ratkaistiin muuttamalla jokaisen niteen kotikirjastot oikeiksi kussakin kirjastossa. 
* Muuten normaalia ylläpitoa

[Palaa muistion alkuun](https://koha-suomi.fi/paakayttajat2026#viikko-16) - [Palaa sivun alkuun](/paakayttajat2026)

## Viikko 15

Aika: Ti 7.4.2026 klo 9.15<br />
Läsnä: Emmi Takkinen ja Lari Strand (Koha-Suomi), Katariina Pohto, Piia Semenoff ja Pirkko-Liisa Lauhikari (OUTI), Päivi Knuutinen, Hanna Hyttinen (Vaara), Erika Miettinen (Kirkes), Kati SIllgren (Helle), Reetta Pihlaja (Siilinjärvi), Tuomas Kunttu ja Roosa Väisänen (Kyyti), Janne Seppänen ja Lauri Hänninen (Lastu)

**Yhteiset**
* [Tietuenäyttöjen mukautuksista](https://koha-suomi.fi/dokumentaatio/tietuenaytot/) luotu samantyyppinen "kirjasto" kuin IntranetUserCSS:lle ja IntranetUserJS:lle. Linkki uuteen kirjastoon löytyy Koha-Suomen verkkosivuilta Ohjeet-osiosta [Järjestelmäasetukset-sivulta](https://koha-suomi.fi/dokumentaatio/jarjestelmaasetukset/).

Pohjoisesta etelään

**OUTI**
* OUTIssa on tehty päätös, että lasten ja nuorten aineistot erotellaan omille hyllypaikoille. Katsottu vähän aikatauluja ja tavoitteena olisi saada homma hoidettu kesän alkupuolelle mennessä niin, että Pasi voisi ajaa sitten signumien korjausajot ja OUTIssakin otettaisiin käyttöön uusi signum-liitännäinen.
* OUTIn kellutuspoikkeukset on määritelty nyt floatrules-järjestelmäasetukseen ja saatu toimimaan. Vaati, että kellutusryhmät poistettiin kirjastoilta, joille poikkeukset määriteltiin.
* Alettu suunnittelemaan taas kesällä kokonaan kiinni menevien kirjastojen tarvittavia sulkutoimenpiteitä.
* Asiakaspalvelusta tuli ihmettelyä, miksiköhän asiakkaan muutamille maksuille, jotka oli luotu vuonna 2021 ja 2022 oli maksujen Tapahtumat-välilehdelle maksun Päivitetty-päivämääräkenttään päivittynyt versopäivityksen aloituspäivä 22.3.2026 klo 21.15. 

**Vaara**
* Normaalia ylläpitoa.

**Kirkes**
* Ensi viikolla Kirkes-kirjastojen kaukolainoja hoitavien kesken palaveri kaukolainamoduulin käyttöönotosta.
* Tuusulan pääkirjastolla yksi lainausautomaatti ei saa yhteyttä Kohaan, kyseessä ilmeisesti verkko-ongelma.
* Selvitelty sähköpostiviesteihin liittyvää kummallisuutta.

**Siilinjärvi**
* Signum-muutos ja ylipitkien viivakoodien korjaus on tehty onnistuneesti. Myös versionvaihto sujui melkoisen hyvin.
* Pääkirjasto siirtyy 1.9. alkaen säästösyistä yhteen vuoroon eli aukioloajat lyhenevät merkittävästi.

**Lastu**
* Normaalia ylläpitoa

[Palaa muistion alkuun](https://koha-suomi.fi/paakayttajat2026#viikko-15) - [Palaa sivun alkuun](/paakayttajat2026)

## Viikko 14

Aika: Ti 31.3.2026 klo 9.15<br />
Läsnä: Anneli Österman ja Pasi Kallinen (Koha-Suomi), Leena Kinnunen, Pia Kusmin ja Maria Joona (Lappi), Katariina Pohto, Pirkko-Liisa Lauhikari  ja Piia Semenoff (OUTI), Päivi Knuutinen, Auli Rantasalo, Irina Halminen, Hanna Hyttinen (Vaara), Hanna Ikonen (Lumme), Iina Niemi (Vaski), Erika Miettinen ja Elina Uotila (Kirkes), Tuomas Kunttu ja Roosa Väisänen (Kyyti), Kati Sillgren (Helle)

**Yhteiset**
* [Viikon 14 päivitys](https://github.com/KohaSuomi/Koha/discussions/2226)
* [Uutiskirjeen 1/2026](https://docs.google.com/document/d/1-W46CdTUVsuFPlVt6feS2z_POwyVq3_LF2ublqKSvTQ/edit?usp=sharing) deadline 29.4. Linkki myös pääkäyttäjien huoneessa Elinan laittamana.
* [020q-kentän rimpsu vaihdettava](https://github.com/KohaSuomi/Koha/issues/2219)
  * käykää kaikki vaihtamassa uudempi TT-rimpsu kimpoissa Tietuenäyttöjen mukautukset -työkaluun, jotta 020q-kentän toistumat näkyy ARRAY-tekstin sijaan.
* [800t-kentän kuvailusääntömuutos](https://github.com/KohaSuomi/Koha/issues/2218)
  * Tämä lähinnä tiedoksi tässä vaiheessa
* Koha-seminaarin ajankohta on 17.-18.9.2026 ja paikkana Oulu. Pistäkäähän valmiiksi ajankohta kalenteriin.
* Ari on toivonut, että kirjastoista saataisiin perus-Koha-käyttäjiä esittelemään Kohaa Kirjastopäiville Koha-Suomen ständille kesäkuussa.
  * Anneli selvittää, miten organisoidaan, ketkä pääsevät tulemaan ja miten aikataulutetaan vuorot.

Etelästä pohjoiseen

**Lappi**
* Versionvaihdossa ei juuri ilmennyt ongelmia: muutamat säädöt eivät siirtyneet nextiltä tai indeksoinnin hitaudesta aiheutuneita "virheitä". 
* Muutamalle jouduttu lisäämään vendor_manage-oikeus. 
* Signum-muutos versionvaihdon kanssa samoihin aikoihin, jonkin verran kysymyksiä
* Yksi automaatti ottaa/otti yhteyttä palvelimeen nimellä RO, jota meillä ei ole Kohassa (asia joka korjattiin marraskuussa 2025).

**OUTI**
* OUTIssa asiakkaan maksu ei siirtynyt Ceeposiin ja Koha antoi virheilmoituksen "Missing from configuration". Virheilmoituksen syyksi selvisi Lainaus-näytöllä olevan "Maksa kaikki maksut" -napin käyttö maksutilanteessa. Asiakkaan tiedot-näkymässä samainen nappi on piilotettu, koska se ei toimi Ceepos-maksuissa. Tiketti: https://github.com/KohaSuomi/Koha/issues/2208 
* Eräpäivien siirto eräajona -työkalussa ei kaikille hakutuloksen lainoille muodostu Uusi eräpäivä-sarakkeeseen uutta eräpäivää. Kaikille hakutuloksen lainoille kuitenkin muuttuu eräajossa eräpäivä vaikka sarakkeessa ei ko. pvm ole näkyvissä. OUTI tekee tästä tiketin.
* OUTIssa Oulun kaikki automaatit ja omatoimet menettivät yhteyden Kohaan vajaaksi 10 minuutiksi 30.3. OUTIn automaateista oli lokitus tuolloin jostain syystä pois päältä, joten yhteyshärö jäi mysteeriksi.
* OUTIssa on ollut suoraan Kohaan liittymättömiä teknisiä ongelmia, kuten itsepalvelulainauksen 'valmis'-napin toimimattomuus 3 eri toimipisteessä. Myäs verkkokirjastossa kirjastomaksujen maksaminen ei ole onnistunut nimenomaan kirjaston omilla asiakaspäätteillä (tämä ei välttämättä ole tullut versionvaihdon yhteydessä). Näitä selvitellään kaupungin ICT-palveluissa.

**Vaara**
* Monta asiaa yhtä aikaa: signummuutos, uuden palautusautomaatin lajitteluongelmat, tableteilla hyllyvarausten valikko-ongelma näytöllä hyppivän näppäimistön kanssa jne. Isoin ongelma on Kohan ja Ceepos-kassan ongelma. Vaarassa liikenne kassan ja Kohan välillä on kulkenut vanhaa palautusautomaattia varten rakennetun tunnelin kautta. Kun tunneli tuli automaatinvaihdon takia tarpeettomaksi, se poistettiin käytöstä. Vaara-kirjastojen tietoliikennettä hoitaa Meita, jolle tunnelin tulevasta poistosta on ilmoitettu jo viime vuoden puolella, mutta asialle ei ole tehty mitään. Meita ei toimi samalla tavalla kuin muut palveluntarjoajat, heille ei tietoturvasyistä kelpaa Koha-Suomen ratkaisu. En tiedä, kauanko kestää tämän ongelman ratkaiseminen. Siihen saakka joudutaan käsin kuittaaman kassasta Kohan maksut, mikä helposti aiheuttaa virhetilanteita.

**Lumme**
* Lyngsoen automaatit ja tarrapohjat vaativat edelleen viilausta versionvaihdon ja signum-muutoksen jälkeen. Aletaan olla tässä kuitenkin voiton puolella.
* Kuvailijoille annettu lisäoikeuksia, jotta ovat päässeet vastaanottomaan uusia niteitä.

**Vaski**
* Pohdimme parannusehdotuksia saatavuustietonäkymään käyttäjiltä tulleiden palautteiden pohjalta. Palaamme asiaan kun on jotain konkreettista esiteltävää.

**Kirkes**
* Versionvaihto meni meidän kokemuksemme mukaan hyvin. Joitakin huomioita on tullut henkilökunnalta, mutta lähinnä ulkoasusta ja sellaisista ominaisuuksista, jotka ovat olleet olemassa jo ennen versionvaihtoa.
* Muutamalle on myös meillä jouduttu lisäämään vendor_manage-oikeus.

**Helle**
* Signum-muutosajo valmistunut 19.3.2026.
* Versionvaihdossa otettu käyttöön tapa näyttää tietueen Perustiedot-näytöllä nidetiedot sijaintikirjaston mukaan (muutos asetukseen SeiparateHoldingsBranch).
* Versionvaihdon jälkeen Varauksen noutomuistutus -asiakasviesti lähtee myös voimassa olevasta vanhenevasta varauksesta. Tiketti [Helle, asiakkaalle muodostunut Varauksen noutomuistutus voimassa olevasta lähiaikoina vanhenevasta varauksesta](https://github.com/KohaSuomi/Koha/issues/2227)

[Palaa muistion alkuun](https://koha-suomi.fi/paakayttajat2026#viikko-14) - [Palaa sivun alkuun](/paakayttajat2026)

## Viikko 13

Aika: Ti 24.3.2026 klo 9.15<br />
Läsnä: Susanna Sandell (Vaski), Päivi Knuutinen ja Hanna Hyttinen (Vaara), Tuomas Kunttu ja Roosa Väisänen (Kyyti)


**Yhteiset**
* Miten meni versionvaihto?

Pohjoisesta etelään

[Palaa muistion alkuun](https://koha-suomi.fi/paakayttajat2026#viikko-13) - [Palaa sivun alkuun](/paakayttajat2026)

## Viikko 12

Aika: Ti 17.3.2026 klo 9.15<br />
Läsnä: Anneli Österman, Emmi Takkinen ja Pasi Kallinen (Koha-Suomi), Päivi Knuutinen, Auli Rantasalo, Irina Halminen, Hanna Hyttinen (Vaara), Katariina Pohto, Pirkko-Liisa Lauhikari ja Piia Semenoff (OUTI), Tuomas Kunttu ja Roosa Väisänen (Kyyti), Maria Joona ja Pia Kusmin (Lappi), Elina Uotila (Kirkes), Lotta Juvonen, Kati Sillgren (Helle)

**Yhteiset**
* Testiversionvaihto tehtiin maanantaina. Emmi ja Kodo antavat luvan testata, kun kaikki on valmista.
  * Kannattaa käydä testeillä läpi [Pääkäyttäjien muistilista](https://github.com/KohaSuomi/Koha-25x/wiki/Muistilista-p%C3%A4%C3%A4k%C3%A4ytt%C3%A4jille) sillä silmällä, että onhan siellä kaikki tarpeellinen.
* Asiakasviestinnän käynnistys versionvaihdon jälkeen: lisätkää tiketti, missä kerrotaan, milloin teidän kimpassa halutaan käynnistettäväksi viestien lähetys
* Pidetään versionvaihdon tilannekatsaus ma 23.3.2026 klo 12

Etelästä pohjoiseen

**Vaara**
* Signummuutos tehty viime viikolla, sujui hyvin. Vielä korjattavaa Vaaran luokissa, joissa oli genretunnuksia.
* Palautusautomaatti asennettu Joensuun pääkirjastoon torstaina, vielä säätöä lajittelun kanssa.

**OUTI**
* Asiakas ei ollut päässyt kirjautumaan Oulussa omatoimikirjastoon, mutta lainaaminen oli onnistunut. Ilmeni, että Oulussa omatoimikirjautumislaitteilla on asetuksiin tallennettu kirjastokorttien merkkimääräksi 11 ja asiakkaan kortissa oli merkkejä 10. Kyseessä oli vanha kortti, joita OUTIssa on vielä liikkeellä aktiivisilla asiakkailla noin 250 kpl ja kaiken kaikkiaan niitä on asiakkailla noin 400 korttia. Oulun oviautomaatteissa on nyt tämä otettu huomioon.
* Tiketti https://github.com/KohaSuomi/Koha/issues/2186. Oulussa on ollut samanlainen tilanne aiemmin, jossa Monetra on sallinut erikoismerkit omassa järjestelmässään. Selvitääme, jos Raahen tilanne ratkeaisi samalla tavalla. 

**Kyyti**
* Tullut esiin muutama tapaus, joissa lehtien _uusin numero, ei lainattavissa_ -tila ei ole poistunut seuraavan numeron saapuessa, kuten pitäisi (asetus makePreviousSerialAvailable). Yksi syy voi olla väliin manuaalisesti lisättävät b-numerot yms. Kyse ei vaikuta olevan merkittävästä ongelmasta.

**Lappi**
* Uusi kokoelma lisätty signum-muutokseen liittyen.
* Ei muuta erityistä.

**Kirkes**
* Signum-ajo tehty onnistuneesti edellisenä yönä, ja kaikki vaikuttaa sen suhteen hyvältä. Virheellisille cn_sort-kentille tehdään ajo myöhemmin, [tiketti 2024](https://github.com/KohaSuomi/Koha/issues/2024). 

[Palaa muistion alkuun](https://koha-suomi.fi/paakayttajat2026#viikko-13) - [Palaa sivun alkuun](/paakayttajat2026)

## Viikko 11

Aika: Ti 10.3.2026 klo 9.15<br />
Läsnä: Pasi Kallinen (Koha-Suomi), Päivi Knuutinen, Auli Rantasalo, Hanna Hyttinen (Vaara), Leena Kinnunen, Maria Joona ja Pia Kusmin (Lappi), Katariina Pohto ja Piia Semenoff (OUTI), Hanna Ikonen (Lumme), Janne Seppänen ja Lauri Hänninen (Lastu), Erika Miettinen ja Elina Uotila (Kirkes), Tuomas Kunttu ja Roosa Väisänen (Kyyti)

Pohjoisesta etelään

**Vaara**
* signummuutosta odotellaan, torstaina tulee uusi palautusautomaatti, jonka asetukset on uusien signumeiden mukaiset
* muuten normaalia ylläpitoa

**Lappi** 
* Niteiden massamuutoksia, signum-muutoksia, yksi kirjasto menee kiinni remontin vuoksi, joten siihen liittyviä toimia. 
* Muuten normaalia ylläpitoa.  

**OUTI**
* OUTIn verkkokirjasto-Finnassa lainahistorian lataaminen ei onnistunut ja muokkasimme latausmäärää saaden sen toimimaan. Nyt OUTIn Finnassa latausmäärä on 250 ja sillä saa isommankin lainahistorian ladattua.
* OUTIn Finna-Pre-nextillä ja tuotannossa muokattu Omat tiedot- sivulla viestiasetusten näkymää ja Muuta viestiasetuksia-lomaketta.
* Normaalia ylläpitoa ja versionvaihto-hommia.

**Lumme**
* Ei mainittavaa.

**Lastu**
* Normaalia ylläpitoa

**Kirkes**
* Varauksen noutomuistutuksen uutta toteutusta [tiketissä #2178](https://github.com/KohaSuomi/Koha/issues/2178) on testailtu, ja se otettaisiin mielellään käyttöön heti versionvaihdon jälkeen, jos kaikki on vain kunnossa siihen mennessä. Elina on kysynyt Finna-toimistosta, voiko noutomuistuksen ja eräpäivämuistutuksen kielikäännökset eriyttää, vai pitääkö niihin muokata tekstit, jotka käyvät kumpaankin. 

[Palaa muistion alkuun](https://koha-suomi.fi/paakayttajat2026#viikko-9) - [Palaa sivun alkuun](/paakayttajat2026)


## Viikko 10

Aika: Ti 3.3.2026 klo 9.15<br />
Läsnä: Anneli Österman (Koha-Suomi), Päivi Knuutinen, Auli Rantasalo, Hanna Hyttinen (Vaara), Iina Niemi (Vaski), Kati Sillgren (Helle), Pia Kusmin (Lappi), Hanna Ikonen (Lumme), Pirkko-Liisa Lauhikari, Katariina Pohto ja Piia Semenoff (OUTI), Reetta Pihlaja (Siilinjärvi), Janne Seppänen ja Lauri Hänninen (Lastu), Erika Miettinen ja Elina Uotila (Kirkes), Tuomas Kunttu ja Roosa Väisänen (Kyyti)

**Yhteiset**
* Koha-Suomella aloittanut maanantaina harjoittelija Aleksi Mikkelissä. Harjoittelu kestää kolme viikkoa.

Etelästä pohjoiseen

**Vaski**
* Ei mainittavaa

**Vaara**
* ei erikoisempaa

**Lappi**
* Ei mitään erityistä.

**Lumme**
* Ei mainittavaa.

**OUTI**
* Finna-nextillä asiakastietojen päivitystestauksessa huomattiin, että kun sähköpostiosoite ei ollut validi (redusoiduilla asiakkalla .none-loppuisia), Finna ei päivittänyt tietoa, mutta se kuitenkin ilmoitti "Käyttäjäprofiilisi on päivitetty". Sama ilmoitus tulee tuotanto-Finnassa eli kentässä on ilmeisesti joku tarkistus. OUTIsta laitetaan palautetta virheellisestä ilmoituksesta Finna-tukeen.
* Samassa yhteydessä huomattiin, kun Finnaan kirjautuu normi virkailijatunnuksella, kaikkia päivitettäviä tietoja pystyy päivittämään. Superlibraria-tunnuksella pystyi päivittämään kaikkia muita tietoja, mutta ei Numero tekstiviestille- eikä Sähköposti-kentän tietoja, tulee ilmoitus "Updating of patron information failed". Pääsääntönä voisi pitää, että kaikki virkailijatunnuksen yhteystietoihin liittyvät päivitykset tehdään Kohaan. OUTIsta kysytään Finna-tuelta, voisiko kirjautumisen virkailijatunnuksella estää Finnaan.

**Siilinjärvi**
* Ei mainittavaa
* Paitsi kiitos kommentoinnista tiketissä [#128](https://github.com/KohaSuomi/Koha-25x/issues/128) kun mietin, miten preferred_name-kentän käyttöönoton jälkeen saa asiakasviesteihin oikeanlaisen tervehdyksen, myös yhteisölainaajille.

**Lastu**
* Havaittu, että asiakkaan maksujen Tapahtumat-sivulla Kuitti-toiminnossa sähköpostilla saa erittelyn maksuista, mutta tulosteeseen sama TT-koodinpätkä ei tee erittelyä. Ei tehty tikettiä, koska tulostusvaihtoehto on meillä piilotettu.

**Kirkes**
* Tuusulassa pohdittu, mistä OKM-tilastojen kaukolainausluvut tulevat. Niihin lasketaan lainat, jotka on annettu asiakastyyppiä KAUKOLAINA oleville kirjastoille. 

**Kyyti**
* Ei erityistä.

[Palaa muistion alkuun](https://koha-suomi.fi/paakayttajat2026#viikko-9) - [Palaa sivun alkuun](/paakayttajat2026)

## Viikko 9

Aika: Ti 24.2.2026 klo 9.15<br />
Läsnä: Anneli Österman ja Emmi Takkinen (Koha-Suomi), Hanna Hyttinen ja Auli Rantasalo (Vaara), Leena Kinnunen, Maria Joona ja Pia Kusmin (Lappi), Kati Sillgren (Helle), Hanna Ikonen (Lumme), Katariina Pohto ja Pirkko-Liisa Lauhikari (OUTI), Erika Miettinen ja Elina Uotila (Kirkes), Reetta Pihlaja (Siilinjärvi), Janne Seppänen ja Lauri Hänninen (Lastu), Mikko Liimatainen (Vaski)

**Yhteiset**
* [Keskiviikkona 25.2.2026 klo 13](https://github.com/KohaSuomi/Koha/discussions/2085) uuden version esittely henkilökunnalle

Pohjoisesta etelään

**Vaara**
* ei mainittavaa

**Lappi**
* Hankintaportaalin koulutus, portaalin uusi versio asennettu maanantaina
* Signum-muutoksia ja Sodankylän muuttoon liittyviä töitä
* Muuten normaalia ylläpitoa

**Lumme**
* Ei mainittavaa.

**OUTI**
* Normaalia tukitöitä.

**Kirkes**
* Nextiä testailevalta tullut Erikalle kysymys, onko testeille jotain deadlinea. Testit olisi hyvä saada valmiiksi 16.3. mennessä.

**Siilinjärvi**
* Ei mainittavaa, joitain tikettejä saatu sentään testattua.

**Lastu**
* Hollolassa ollaan ottamassa käyttöön integraatiota Kohasta Raindanceen.
* Muuten normaalia ylläpitoa

**Vaski**
* Milloin signummuutosten aikataulut selviävät? Aloitetaan Siilistä tai Vaarasta, kun Pasi palaa lomalta.
* Käytetäänkö muissa kimpoissa perustiedot sivun välilehtiä jaettuna koti- vai havaintokirjaston mukaan, vai ilman välilehtijakoa? Kaikissa kimpoissa käytössä välilehtijako.
* Vaskissa suunniteltu yhteen välilehteen siirtymistä.

[Palaa muistion alkuun](https://koha-suomi.fi/paakayttajat2026#viikko-9) - [Palaa sivun alkuun](/paakayttajat2026)

## Viikko 8

Aika: Ti 17.2.2026 klo 9.15<br />
Läsnä: Anneli Österman ja Pasi Kallinen (Koha-Suomi), Leena Kinnunen ja Pia Kusmin (Lappi), Erika Miettinen ja Elina Uotila (Kirkes), Päivi Knuutinen, Auli Rantasalo, Irina Halminen, Hanna Hyttinen (Vaara), Lotta Juvonen, Kati Sillgren (Helle), Katariina Pohto, Piia Semenoff ja Pirkko-Liisa Lauhikari (OUTI), Hanna Ikonen (Lumme), Reetta Pihlaja (Siilinjärvi), Roosa Väisänen (Kyyti), Janne Seppänen ja Lauri Hänninen (Lastu), Mikko Liimatainen (Vaski)

**Yhteiset**
* Versionvaihto: [Testattavien tilannekatsaus](https://github.com/orgs/KohaSuomi/projects/6/views/3)
* Uusi ohje: [IntranetUserJS‐asetukseen lisääminen ja muokkaaminen](https://github.com/KohaSuomi/Koha/wiki/IntranetUserJS%E2%80%90asetukseen-lis%C3%A4%C3%A4minen-ja-muokkaaminen)

Etelästä pohjoiseen

**Lappi**
* Työn alla käyttäjätunnusten mallipohjat, tehdään asiakastunnuksen ja kahden kevyttunnuksen pohjat, muille oikeuksille joko suppeat pohjat tai lisätään käsin.
* Muuten normaalia ylläpitoa ja signum-muutoksia

**Kirkes**
* Sotu-siilon siivousajo näyttää Kirkesin osalta maltilliselta, joten meidän puolesta ajon voi tehdä. Kommentoitu [tikettiin](https://github.com/KohaSuomi/Koha/issues/1689).

**Vaara**
* Signummuutosten ja uuden palautusautomaatin asetusten kanssa työskentelyä sekä normaalia ylläpitoa ja testausta.

**OUTI**
* OUTIssa henkilökunnan testaukset nextillä alkaneet. Ainakaan vielä ei ole ilmennyt mitään isompia ongelmia, ainoastaan muutamalla testaajalla tuli ongelma, kun he vaihtoivat käyttäjätunnuksen tilin tiedoissa kotikirjastoa, Koha nakkasi käyttäjän ulos ja vanhensi koko tilin (https://github.com/KohaSuomi/Koha-25x/issues/215). Ongelma korjattu ja nyt kirjaston vaihtaminen omista tiedoista toimii.

**Lumme**
* Perusylläpito pitänyt kiireisenä.
* Sulkuajan viestintää aletaan valmistelemaan.

**Siilinjärvi**
* Ei mainittavaa

**Kyyti**
* Perusylläpitoa
* Asiakkaan henkilötunnuksen tallentamisessa Kohaan oli ollut ongelmaa. Varmistettu, että Kohaan voi syöttää vain suomalaisessa muodossa olevia henkilötunnuksia.

**Lastu**
* Tekstiviesteissä havaittu ongelmaa, jos asiakkaalle saapuu noudettavaksi lyhyen ajan sisään useampi saman päänimekkeen nide. Koha tulkitsee nämä noutoilmoitukset kaksoiskappaleiksi, eikä lähetä niistä kuin yhden. Tämä ratkaistu lisäämällä viestiin niteen viivakoodi ja typistämällä pitkät nimekkeet ja varaustunnukset, jotta viestin sisältö mahtuu yhteen tekstiviestiin.

**Vaski**
* Kohan tehty toiminto jää sivulle talteen ja voidaan suorittaa vahingossa uudelleen. Kirjastoautossa palautettu nide, joka tärppäsi kuljetettavaksi varaukseen. Varauksen kuljetustila peruttiin. Nide palautettiin uudelleen, jolloin tärppäsi varaukseen uudelleen. Varaussivu ladattiin päivittämällä sivu joko selaimen napista tai F5:llä, jolloin varauksen kuljetustila peruttiin uudelleen. Myös lainauksessa voidaan lähettää lainaus uudelleen, mutta se ei mene läpi, koska lainaa ei voi uusia samana päivänä kun se on lainattu.
* Asiakkaan lainat-taulussa ei näy varaukset, jos uusintakerrat täynnä. Tähän voisi rakentaa skriptin, joka lisää tietueen varaustilanteen näkyviin, jotta aktiivisia varauksia sisältäviä lainoja ei uusittaisi ohittamalla uusintarajoitukset.

[Palaa muistion alkuun](https://koha-suomi.fi/paakayttajat2026#viikko-8) - [Palaa sivun alkuun](/paakayttajat2026)

## Viikko 7

Aika: Ti 10.2.2026 klo 9.15<br />
Läsnä: Anneli Österman (Koha-Suomi), Erika Miettinen ja Elina Uotila (Kirkes), Maria Joona ja Pia Kusmin (Lappi), Päivi Knuutinen, Irina Halminen, Auli Rantasalo, Hanna Hyttinen (Vaara), Iina Niemi (Vaski), Katariina Pohto, Piia Semenoff ja Pirkko-Liisa Lauhikari (OUTI), Hanna Ikonen (Lumme), Kati Sillgren (Helle), Janne Seppänen ja Lauri Hänninen (Lastu)

**Yhteiset**
* [Viikon 7 päivitys](https://github.com/KohaSuomi/Koha/discussions/2162)
* [Helmikuun kuukausihuolto](https://github.com/KohaSuomi/Koha/discussions/2159)
* [Kuinka edetään preferred_name-ajon kanssa?](https://github.com/KohaSuomi/Koha-25x/issues/128)

Pohjoisesta etelään

**Kirkes**
* Signum-muutosajoon tarvittavat valmistelut ovat yhden automaatin lajittelua vaille valmiita.
* Kirkesin versioon Lisää käyttöoikeuksia -valikko Aseta virkailijaoikeuksia -sivulle JS-rimpsusta on lisätty Nextille uudessa versiossa tulevat käyttöoikeudet.

**Lappi**
* Rovaniemen kaupunki suunnittelee tietovarantosiirtoja. Suunnittelukokous on pidetty Koha-Suomen (Kodo) kanssa viime viikolla.
* Signum-muutokseen liittyviä töitä tehdään edelleen.
* Käyttöoikeuksien mallipohjat on myös työn alla.

**Vaara**
* Tehty korjauksia signumeihin signummuutosta ja uuden palautusautomaatin takia. Toivottavasti signummuutos saadaan Vaaraan tehtyä viikolla 11, sillä uusi automaatti asennetaan 12.3.2026
* Irina kysyi muiden kimppojen käytännöstä, annetaanko lyhytaikaisille tilapäisille (esim. tettiläinen) omaa tunnusta Kohaan. Missään kimpassa ei ole tällaista käytäntöä.

**Vaski**
* Normaalia ylläpitoa

**OUTI**
* Kaukolainaniteillä voi olla yli 20 merkkiä pitkiä nidetunnuksia, jotka ovat ongelmallisia Koha-versiossa 25.05. (https://github.com/KohaSuomi/Koha-25x/issues/3). OUTIssa hoidetaan nämä tapaukset ohjeistuksella.
* OUTIssa on aloitettu henkilökunnan kolme viikkoa kestävä uuden version testausjakso.

**Lumme**
* Laina- ja maksusäännöt saatu vihdoin valmiiksi Nextille ja niiden parempi testaus voi alkaa. Vaati oletettua enemmän aikaa, sillä muutoksia tuli paljon eri asiakastyypeille.
* Lehtien vastaanottajalta oli tullut vastaanotossa lehdelle vahingossa pelkkiä 0-numeroita sisältävä viivakoodi. Asiakas oli tullut ihmettelemään, kun hänen lainattua automaatilla hänen varsinaisen lainan jälkeen oli tullut listalle lehti, jota hän ei ollut lainannut. Lehti löytyi varastosta omalta paikaltaan, joten automaatti lienee lainauksen yhteydessä jotenkin sekoittanut lehden viivakoodin lainaustilanteen yhteyteen. Viivakoodin muutos auttoi asiaan.

**Helle**
* Kehittäjä Emmi mahdollistanut kaukolaina-nidetyypin punafonttisuuden asiakkaan lainatiedoissa [Helle: yhden IntranetUserJS-rimpsun lisääminen](https://github.com/KohaSuomi/Koha/issues/2158#issuecomment-3858456993)
* Palaverissa sovittu Helle-ehdotuksen tiketöinnistä [Kaukolainapyynnöt-listauksesta asiakkaan nimi piiloon](https://github.com/KohaSuomi/Koha/issues/2163)

**Lastu**
* Kimpasta tullut kyselyjä voiko yhteydettömän tilan lainausta käyttää versionvaihdon aikana. Tätä ei muissa kimpoissa tehdä, joten ei meilläkään.
* Pohdittu asiakastietueiden mukana kulkeneiden lankapuhelinnumeroiden siivousta ja kentän piilotusta käyttöliittymästä, kun loputkin lankapuhelinverkot ajetaan alas.

[Palaa muistion alkuun](https://koha-suomi.fi/paakayttajat2026#viikko-7) - [Palaa sivun alkuun](/paakayttajat2026)

## Viikko 6

Aika: Ti 3.2.2026 klo 9.15<br />
Läsnä: Anneli Österman ja Lari Strand (Koha-Suomi), Leena Kinnunen, Maria Joona ja Pia Kusmin (Lappi), Päivi Knuutinen, Irina Halminen, Hanna Hyttinen (Vaara), Elina Uotila ja Erika Miettinen (Kirkes), Hanna Ikonen (Lumme), Katariina Pohto, Piia Semenoff ja Pirkko-Liisa Lauhikari (OUTI), Reetta Pihlaja (Siilinjärvi), Anni Mäki-Mantila (Vaski), Lotta Juvonen ja Kati Sillgren (Helle), Janne Seppänen ja Lauri Hänninen (Lastu)

**Yhteiset**
* Versionvaihto:
  * [Onko kaikilla preferred_name-kenttä näkyvissä Finnassa](https://github.com/KohaSuomi/Koha-25x/issues/160)? Voiko tiketin sulkea?
  * [Uusien käyttäjäoikeuksien create_public_lists ja use_public_lists lisääminen versiopäivityksessä #205](https://github.com/KohaSuomi/Koha-25x/issues/205)
  * [Varaushyllyjen varaamis- ja lukitustoimintojen intuitiivisuus #198](https://github.com/KohaSuomi/Koha-25x/issues/198) - Mielipiteitä?
  * [Testattava: 25711 Move ExpireReservesMaxPickUpDelayCharge to the circulation rules #166](https://github.com/KohaSuomi/Koha-25x/issues/166) - Helle, Kyyti, Lumme, puuttuu vielä kuittaus, että säännöt tehty ja toimivat tarkoituksenmukaiseksi. Lainasäännöt kopioidaan nexteiltä tuotantoon versionvaihdossa.
* Matrixin siivous: Onko pääkäyttäjien huoneessa mukana henkilöitä, jotka eivät ole (enää) pääkäyttäjiä? Voiko heidät poistaa?
  * Sovittiin, että kaikki kimpat tarkistavat sekä Matrixin jäsenet että superlibrarians-ryhmän Githubissa ja ilmoittavat Annelille poistettavat käyttäjät.
* [Kaukolainamoduulin testaaminen](https://github.com/KohaSuomi/Koha/issues/1703) -tiketti jo kiinni, koska käyttöönotto on jo käytännössä tehty?
  * Kyllä, suljetaan. Jatkossa uusista ehdotuksista ja ongelmista erilliset tiketit.

Etelästä pohjoiseen

**Lappi**
* Uutena pääkäyttäjänä aloittanut Mauri Aittaniemi Rovaniemeltä.
* Kaukopalvelumoduuli saatu testaukseen nextille
* Asiakkaalle muodostunut hyvitys maksutyypillä "liikamaksun hyvitys", ie. Overpayment refund.

**OUTI**
* Piia tekee kaukopalvelumoduulin kehitysehdotuksen Bugzillaan ja Githubbiin. Toiveena on, että kun kaukolaina lainataan, niin kaukolainatilauksen tilaksi päivittyy "Kaukolaina lainattu asiakkaalle". Samassa tiketissä  ehdotetaan myös kaukolainan palautuksessa vastaavaa tilauksen tilan päivittymistä.
* OUTIssa signumeiden korjausajo tehdään vasta versiopäivityksen jälkeen, kun kimpassa on saatu päätettyä, erotetaanko lasten ja nuorten aineisto toisistaan. Uusi signum-liitännäinen otetaan käyttöön versiopäivityksen yhteydessä.
* OUTIn kokoelmatyöryhmä pohtii, otettaisiinko uutuusaineistoille käyttöön lyhyempi laina-aika tietyksi ajaksi. Muutamissa kimpoissa tämä on käytössä. Kiitos taas vastauksista, joita on tullut, kun kysyttiin kimpoilta lyhyemmän laina-ajan käytänteistä ja kokemuksista.
* OUTIssa on muutamalla kunnilla koulukirjastojen kokoelmat kunnan pääkirjaston alla. Yhdestä kunnasta on kaipailtu apua OKM-tilastoihin ja koulukirjaston tilastojen erottamisesta kokonaistuloksista.

**Vaara**
* normaalia ylläpitoa
* herätettiin keskustelu virkailijan kirjautumiskirjastosta, olisiko se mahdollista saada valittavaksi joka kerta, ettei tapahdu lainojen ja palautusten rekisteröitymistä väärään kirjastoon

**Kirkes**
* Elina kerännyt jo listaa henkilöistä, jotka voi poistaa Matrixista, ja toimittaa sen Annelille.
* Elina lisännyt nextille Kirkes-kirjastojen laina- ja maksusääntöjä, enää Tuusulan kirjastoauto puuttuu.
* Kirkes-kirjastojen henkilökunnalta tulee aika ajoin pyyntöjä siitä, saisiko pitkien, Aurora-aikaisten, numeromuotoisten varaustunnusten noutokuitteihin välilyönnin. Tähän on vaihtoehtona maksullinen muutosajo, mutta välilyönnin voisi ehkä saada kuittiin myös Template Toolkitillä. Tutkitaan.
* Erika linkannut Matrixiin 30.1. pidetyn Suomi.fi-viestitukiklinikan materiaalit. Tilastoista:  https://kehittajille.suomi.fi/ajankohtaista/suomi-fi-palveluiden-raportit-jatkossa-vain-kirjautuneelle-kayttajalle ja esitysmateriaali: https://cdn.verkkopalvelu.suomi.fi/files/30.1.2026%20Suomi.fi-viestien%20tukiklinikka%20-%20Kirkes-kirjastojen%20s%C3%A4hk%C3%B6iset%20viestit-19f9fb80fbfd3743559fb9de8fb8e666.pdf

**Lumme**
* Normaalia ylläpitoa.
* Laina- ja maksusääntöjä esitestailtu Nextillä, todettu alustavasti toimivaksi. Vaatii vielä laajempaa testailua.
* Tehty kehitysehdotus laina- ja maksusääntöjen kopioinnista, tiketti #2155.

**Siilinjärvi**
* Tarkistettu että LinkMobilityn omaan päivitykseen liittyvä IP-osoitteiden tarkistuspyyntö ei aiheuta toimenpiteitä, Koha-viestit eivät käytä IP-osoitteita.
* Palataan API-avainten uusintoihin versiopäivityksen jälkeen.
* Matrix- ja GitHub-jäsenyydet Siilin osalta ok.

**Vaski**
* Melko paljon saatu tehtyä versiopäivityksen testailua ja valmistelua.
* Kysellään automaattitoimittajalta lajittelusääntömuutosten tekemisestä signum-muutokseen liittyen.

**Helle**
* Hellen 83 asiakastiedossa on arvo käytöstä poistetussa kentässä phonepro. Arvojen massapoisto Kohan työkalulla ei onnistu. Kun phonepro-arvon laittaa käyttöön (asetus borrowerunwantedfield), näkyy kenttä asiakastiedon muokkauksessa ja asiakkaan tiedoissa. Kenttä ei näy eikä ole muokattavissa työkalussa Asiakkaiden muokkaus eräajona.
* Hankintaportaalin kautta muodostuneissa tietueissa saattaa edelleen olla kentässä 084a luokka-arvon alussa virheellisesti kirjain. Ainakin näitä kirjaimia esiintyy luokka-arvon alussa: K tai L tai T.

**Lastu**
* Finnasta tulee ilmoituksia käyttäjätilin vanhentumisesta asiakkaille, joilla on ollut ennen järjestelmänvaihtoa käytössä useampi kuin yksi kirjastokortti ja jotka ovat käyttäneet kirjautumiseen aiemmin muuta korttia kuin vaihdon jälkeen. Kohassa korttien vaihdossa tätä ei enää ilmene, eli on vain tämän kevään ongelma (Finna-käyttäjätilit vanhenevat 18kk käyttämättömyyden jälkeen)
* Matrix ja GitHub Lastun osalta ok

[Palaa muistion alkuun](https://koha-suomi.fi/paakayttajat2026#viikko-6) - [Palaa sivun alkuun](/paakayttajat2026)

## Viikko 5

Aika: Ti 27.1.2026 klo 9.15<br />
Läsnä: Elina Uotila ja Erika Miettinen (Kirkes), Pirkko-Liisa Lauhikari ja Piia Semenoff (OUTI); Reetta Pihlaja (Siilinjärvi), Hanna Ikonen (Lumme), Leena Kinnunen (Lappi), Lotta Juvonen ja Kati Sillgren (Helle), Anneli Österman, Pasi Kallinen ja Johanna Räisä (Koha-Suomi), Irina Halminen (Vaara, klo 9.45 saakka), Auli Rantasalo (Vaara, klo 10 saakka), Hanna Hyttinen (Vaara), Roosa Väisänen (Kyyti), Mikko Liimatainen (Vaski)

**Yhteiset**
* Onko käytössä ulkoisia palveluita, joihin olisi tarpeen vaihtaa salasana? Esim. tekstiviestipalvelut, posti? / Johanna
* Talteen ja tiedoksi: [DVV:n PowerBI-raportti Suomi.fi viesteistä](https://app.powerbi.com/view?r=eyJrIjoiNWM5NWQ1Y2YtNjliZS00NDQ4LTk5YzItYWJjZjFmNWNmYzkxIiwidCI6ImFhMjE1NzcyLTgzYmYtNDc4OC04MDY1LTUyNDU2ZmEyNjAyNyIsImMiOjh9)
  * Täältä voi esim. tutkia, minkä tyyppisinä viestit on mennyt käyttäjille (paperi/sähköinen).
  * Linkki lakkaa toimimasta jossain vaiheessa.
* Versionvaihto:
  * [Nexteiltä kopioitavat tiedot](https://github.com/KohaSuomi/Koha-25x/wiki/Versionvaihdon-muistiinpanot-kehitt%C3%A4jille#nexteilt%C3%A4-kopioitavat-tiedot) - käydään läpi ja tarkistetaan, onko kaikki listatut tarpeen ja puuttuuko jotain.
  * [Niteet, jotka ovat paikalla noutokirjastossa piiloon muiden hyllyvarauslistalta](https://github.com/KohaSuomi/Koha/issues/1262#issuecomment-3798749609) - Taulujen asetuksissa uusi vaihtoehto, jolla saa käyttäjäkohtaisesti talteen haun ja suodatuksen tilan ja muistamaan asetukset sivua vaihdettaessa.

Pohjoisesta etelään

**Kirkes**
 * Elina tehnyt testauksia ja muokkauksia nextillä.
 * Erika esittelee Kirkes-kirjastojen Suomi.fi-viestiprosessia Suomi.fi-tukiklinikalla pe 30.1. klo 8.30-9.15. https://kehittajille.suomi.fi/tapahtumat/kirkes-kirjastojen-sahkoiset-viestit-suomi-fi Myös Johanna on Kohan puolelta mukana. Klinikan alussa esitellään sivusto, josta raportit esim. sähköisten ja paperiviestien jakautumisesta jatkossa löytyvät. Materiaali laitetaan Koha-pääkäyttäjille jakoon klinikan jälkeen.
 * Tuusulan kirjastoautossa ollut joitain kummallisia varausten viimeisiä noutopäiviä, vaikka laina- ja maksusääntöihin tms. ei ole tehty muutoksia. Selvitellään lisää ja palataan asiaan, jos selitystä ei löydy.

**OUTI**
* Pääkäyttäjät käyvät tänään läpi uuden version järjestelmäasetukset, kuinka ne halutaan kimpassa olevan ja mitä uutta versioon on tulossa. Katsotaan, pitkääkö joistain asioista ehdä kimpassa erillinen päätös.

**Siilinjärvi**
* Meillä on jäänyt aikanaan päivittämättä luettelointipohjiin kenttä 952$y Kohan aineistolaji -> Kohan nidetyyppi. Nyt päivitetty, joten niteen muokkauslomakkeellakin otsikko näkyy oikein.

**Lumme**
* Nextin työstöä valmiiksi. Tarkoituksena testailla laina- ja maksusääntöjä.
* Kuvailijat käyvät edelleen läpi Celia-muutoksia.

**Lappi**
* Virheelliset postinumerot -rapsalle oli tullut ulkomainen postinumero. Löytyi vanha tieto, että virheelliset postinumerot estävät e-kirjeiden lähetyksen, mutta onko tilanne edelleen tämä?
* Silmäilty avoimia tikettejä joissa Lappi mukana: tiketin 750 vaihe oli epäselvä, selvitetään tilanne.

**Helle**
* Johanna lisännyt Kaukolaina-toimintoon liittyvät kaksi IntranetUserJS-rimpsua liittyen lisäkenttiin ja käännöksiin.
[Helle, IntranetUserJS-rimpsu käyttöön: "Lisää uusi kaukolainapyyntö-lomakkeelle automaattisesti kaksi lisäkenttää"](https://github.com/KohaSuomi/Koha/issues/2144)
* Lisätty Koha-yhteisön Bugzillaan tiketti Kaukolaina-toimintoon tarvittavasta Eräpäivä-kentästä
[Add new field to ILL request]( https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=41712)

**Kyyti**
* Selvitetty mahdollisuutta ottaa eräpäivän mukaan järjestykseen lajiteltu lainakuitti käyttöön.

**Vaski**
* Asiakkaan tietosuojaa verkkokirjastossa pyritään vahvistamaan.


[Palaa muistion alkuun](https://koha-suomi.fi/paakayttajat2026#viikko-5) - [Palaa sivun alkuun](/paakayttajat2026)


## Viikko 4

Aika: Ti 20.1.2026 klo 9.15<br />
Läsnä: Anneli Österman ja Kodo Korkalo (Koha-Suomi), Päivi Knuutinen, Auli Rantasalo, Hanna Hyttinen (Vaara), Maria Joona ja Pia Kusmin (Lappi), Anni Mäki-Mantila (Vaski), Kati Sillgren (Helle), Janne Seppänen ja Lauri Hänninen (Lastu), Elina Uotila (Kirkes), Tuomas Kunttu ja Roosa Väisänen (Kyyti), Piia Semenoff ja Pirkko-Liisa Lauhikari (OUTI), Hanna Ikonen (Lumme), Reetta Pihlaja (Siilinjärvi)

**Yhteiset**
* [Uuden delete_bibliographic_records-oikeuden asettaminen käyttäjille](https://github.com/KohaSuomi/Koha-25x/issues/195)
  * Käykää kaikki kommentoimassa, miten haluatte oikeuden omassa kimpassa.
* Versionvaihto
  * [Käykää kaikki tekemässä sorting rule -sääntö](https://github.com/KohaSuomi/Koha-25x/issues/18)
* [Käykää merkkaamassa, koska teidän kimppaan haluatte, että tehdään 0000-00-00-korjausajo tuotannossa](https://github.com/KohaSuomi/Koha/issues/1957)

Etelästä pohjoiseen.

**Vaara**
* Perjantaina tuli Joensuun johtajalle tieto yhdestä Vaara-kirjastosta, että heidän sähköpostiinsa oli tullut Paytraililta viesti maksusta 11,50 euroa. Tätä ihmeteltiin, kunnes katsoin Paytrailin maksutaulukosta kyseisen summan kohdalta, mistä maksusta on kysymys. Osoittautui, että nykyään seutukirjaston asiakkaana oleva henkilö oli maksanut mainitun summan eikä asiakkaan tiedoissa ollut sähköpostiosoitetta ollenkaan. Ryhdyin tutkimaan lokitietoja ja sieltä selvisi, että asiakas oli ollut toisen Vaara-kirjaston kotipalveluasiakas aikaisemmin ja sen vuoksi asiakkaan tiedoissa oli ko. kirjaston sähköpostiosoite. Asiakkaalta oli poistettu tiedoista tämä kirjaston sähköpostiosoite vuonna 2023. Ihmettelin asiaa Paytrailille, joka vastasi, että "selvittää tarkemmin asiointipalvelun teknisentuen kanssa" eli käytännössä Finna-tuen kanssa. Sieltä selvisi, että Finna käyttää ensisijaisesti omaan asiakasrekisteriinsä tallennettua sähköpostiosoitetta. Tätähän me emme pysty mitenkään näkemään asiakkaan tiedoista Kohassa. Pyysin Finna-tukea poistamaan asiakkaan sähköpostiosoitteen, koska hänellä ei Kohassa ole mitään sähköpostiosoitetta.
Tämä Finnan oma sähköpostikenttä aiheuttaa kyllä ongelmia.

**Lappi**
* Versionvaihtoon ja signum-muutokseen liittyviä töitä
* Lapin Koha-käyttäjäryhmä kokoontui viime perjantaina

**Vaski**
* PIN-koodin tallentamiseen lisätty tarkistus verkkokirjastossa ja Kohassa. Kyseltiin olisiko kiinnostusta yhteiselle kehitysehdotukselle Kohan osalta, mutta kiinnostusta ei ilmennyt joten mennään omalla js-koodilla.
* Hankinta ihmetellyt tilausten siirron yhteydessä sitä, että osittain saapuneet tilaukset ovat kokonaisuudessaan siirtyneet uuden budjettivuoden alle. Todettu, ettei oikein voi toimia toisin, koska hankinnan tili määritellään koko tilaukselle eikä tilauksen niteille erikseen.

**Helle**
* Porvoon kirjastoautosta ilmoittivat, että perjantaina 16.1.2026 noin klo 17.30 Koha oli lakannut toimimasta. Muihin järjestelmiin ja nettiin oli päässyt normaalisti. Porvoon kirjastoautossa on aiemmin ollut usein perjantaisin huomattavaa Kohan hidastelua klo 17.00 jälkeen.

**Lastu**
* Automaatin testauksia jatkettu, SIP-palvelimen päässä tehty regex toimii ja asiakkaan AF-kentässä välittyvä viesti on siistimpi.
* Kaukolainan "Maksettu hinta"-kentässä ongelmaa numeron 0 tallentamisessa, tiketti tehty: https://github.com/KohaSuomi/Koha/issues/2138

**Kirkes**
* Signum-muutoksen valmistelut lähes valmiita, vielä yhdessä kirjastossa tarkistettava automaattien lajittelusääntöjen tilanne.

**Kyyti**
* Perustietonäkymässä näkyy sarjatieto kentästä 800 ja sen kuvailusäännöt ovat muuttuneen siten, että sarjalinkin haku ei enää löydä sarjan vanhoja eri tavalla kuvailtuja osia. 490-kentässä sarja on kirjattu vanhalla tavalla ja jos se näkyisi perustietonäkymässä ja sarjan nimi olisi linkki löytyisi myös sarjan vanhat osat. Finnassa näkyy linkkeinä sekä 800 että 490.
Anneli arveli, että tietuenäyttöjen mukautuksessa voisi kokeilla 490-kentän laittamista näkyville, mutta saako sen linkiksi, ei ole tietoa. Toinen vaihtoehto olisi laittaa kehitysehdotusta yhteisöön.
* Kouvolalla on tahtotila saada PowerBI:n kokoelmaraportit päivittymään raportterirajapinnan kautta palvelimelle. Kysyin toimintatapaa. Sovitaan palaveri Kodon ja palvelinta hallinnoivan tahon kanssa.

**OUTI**
* Oulun aineistojen kellutuspoikkeuksien testausta FloatRules-järjestelmäasetukseen tallennettujen määritysten mukaisesti, ettei tietyt nidetyypit ja hyllypaikat kelluisi Oulussa, vaan pyrkisivät kotikirjastoon. Hyllypaikkasääntö ei toimi vielä.

**Lumme**
* Viime viikon perjantain pienen käyttökatkon syyksi paljastui Plack-ongelma. Ongelma saatiin korjattua nopeasti.
* Otettiin käyttöön asetus kausijulkaisuille, joka muuttaa edelliset numerot automaattisesti Saatavana-tilaan.

**Siilinjärvi**
* [Aineistotyyppimuutos äänikirjoille](https://github.com/KohaSuomi/Koha/issues/750) ajettu, vielä jäi jotain korjattavaa jälkikäteenkin.
* Muuten ei mitään erikoista.

[Palaa muistion alkuun](https://koha-suomi.fi/paakayttajat2026#viikko-4) - [Palaa sivun alkuun](/paakayttajat2026)

## Viikko 3

Aika: Ti 13.1.2026 klo 9.15<br />
Läsnä: Anneli Österman, Lari Strand ja Emmi Takkinen (Koha-Suomi), Leena Kinnunen, Pia Kusmin ja Maria Joona (Lappi), Janne Seppänen ja Lauri Hänninen (Lastu), Tuomas Kunttu ja Roosa Väisänen (Kyyti), Päivi Knuutinen, Auli Rantasalo, Irina Halminen, Hanna Hyttinen (Vaara), Katariina Pohto, Piia Semenoff ja Pirkko-Liisa Lauhikari (OUTI), Iina Niemi (Vaski), Hanna Ikonen (Lumme), Kati Sillgren (Helle), Reetta Pihlaja (Siilinjärvi)

**Yhteiset**
* [Tammikuun huoltokatko 14.1.2026](https://github.com/KohaSuomi/Koha/discussions/2121)
* Signumiin luokka ja pääsana - aikataulutusta?
  * Saa tehdä: Lastu, Siili, Vaara ja Kyyti
  * Tarkistetaan tilanne muiden osalta yllä olevien jälkeen
* [Mahdollisia ongelmia](https://github.com/KohaSuomi/Koha-25x/wiki/Mahdollisia-ongelmia) -listaus

Pohjoisesta etelään

**Lappi**
* Tarkistettiin Koha-Suomi - nimen oikea muoto : Koha-Suomi.
* Sodankylän remontti alkamassa maaliskuussa. 
* Signum-muutoksiin liittyen korjattu laskutuspohjia

**Lastu**
* Lyngsoen automaatin toimintaa testattu nextia vasten, kaikki perustoiminnot toimivat oikein. Jatketaan tiketeissä olevien testailuja.
* Uusi järjestelmäasetus SIP2AddOpacMessagesToScreenMessage toimii ja SIP-sanoman AF-kentässä välittyy asiakkaalle lisätty verkkokirjastossa näkyvä viesti. AF-kentän alussa on kuitenkin paljon turhaa, jota kenties on mahdollista suodattaa pois viestistä regexin avulla SIP-palvelimen päässä:
```
AFGreetings from Koha. Huomautus verkkokirjastossa Messages for you: 31.12.2024: Asiakasviesti poistettu tietokannan anonymisoinnissa
```
**Kyyti**
* On alettu edistää SMS Sender ID:n rekisteröintiä ja käyttöönottoa
https://www.traficom.fi/fi/ajankohtaista/organisaatioiden-nimissa-lahetettavia-huijausviesteja-torjutaan-uusilla-keinoilla
* Kouvolassa laskutettu aineisto ei enää aiheuta lainauskieltoa. Tähän päädyttiin kaupunginlakimiehen lausunnon jälkeen. Laskutetut niteet myös poistetaan lainasta ja kirjastojärjestelmästä, kun lasku lähtee.

**Vaara**
* tilastoja ja testausta sekä normaalia ylläpitoa

**OUTI**
* 12.1.2026 ajettu Oulun aineistojen kotikirjastomuutos Oulun keskustakirjasto Saareen, koska pääkirjaston remontin ajan kotikirjastona oli Ruskon kirjavarasto. Ajossa muutettiin kotikirjasto 705 699 niteelle (https://github.com/KohaSuomi/Koha/issues/2114). Varasto- ja lehtiaineistojen kotikirjastomuutokset Koha-tuessa tehdään itse.

**Vaski**
* Vaskissa yritetään keksiä miten saisimme pakotettua kaikille asiakkaille PIN-koodin vaihdon, jotta pääsisimme tietoturvan kannalta riskialttiilta 1234-tyyppisistä salasanoista eroon. Pohdittavana on, miten pakottaa salansan vaihto ja miten informoida tästä asiakkaita.

**Lumme**
* Celia- ja signum-muutosten jatkotyöstöä.
* Alustavasti Mikkelin pääkirjastoon on tulossa LVIS-remontti vuonna 2027 ja kirjasto muuttaa tilapäisiin tiloihin muutamaksi vuodeksi.

**Helle**
* Webkaken API-tunnus poistettu.
* Piilotettu CSS:llä Kaukolaina-toiminnon Kauolainapyynnöt-sivulta Haku-laatikko. (Haun käyttö jumittanut Kohan ainakin OUTI-kimpassa.)

**Siilinjärvi**
* Ei mainittavaa

[Palaa muistion alkuun](https://koha-suomi.fi/paakayttajat2026#viikko-3) - [Palaa sivun alkuun](/paakayttajat2026)

## Viikko 2

Aika: **Keskiviikkona** 7.1.2026 klo 9.15<br />
Läsnä: Anneli Österman, Pasi Kallinen, Johanna Räisä (Koha-Suomi), Erika Miettinen (Kirkes), Anni Mäki-Mantila (Vaski), Katariina Pohto ja Piia Semenoff (OUTI), Leena Kinnunen ja Maria Joona (Lappi), Kati Sillgren (Helle), Janne Seppänen ja Lauri Hänninen (Lastu)

**Yhteiset**
* OKM-tilastot, onko ongelmia?
  * Ei havaittu ainakaan vielä ongelmia. Jos ilmenee vielä, niin selvitellään niitä sitten, kun Emmi palailee lomilta.
* LinkMobilylta tullut tieto, että he ohjeistavat, kuinka pitää toimia lähettäjänimen luvittamisessa. Älkää tehkö sitä ennen mitään. Lakimuutos tulee voimaan 4.5.2026.
  * DNA, Telia ja Arena: kannattaa kysyä operaattorilta ohjeistuksia


Etelästä pohjoiseen

**Vaski**
* Ei erityistä raportoitavaa, mutta suomi.fi-viestit otetaan käyttöön tänään kirjepostin osalta.

**Kirkes**
 * Ei erityistä raportoitavaa. Elina lomalla tämän viikon ja Erika lomalla 12.-25.1.

**OUTI**
* Kotikirjastomuutos Oulun aineistolle tehdään ensi viikolla.
* Perjantaina 2.1.2026 Koha jumitteli kovasti. Syylliseksi paikallistettiin kaukolainamoduulin suodatuskenttä. Pikaisella testauksella ongelmaa ei vaikuttanut olevan enää Nextillä. Kenttä piilotettiin CSS:llä:
```
/* Kaukolainoista Haku-kentän piilotus */
body#illrequests.ill div#ill-requests_filter.dataTables_filter { display: none; }
```
**Lappi**
* Noora Suvanto lopettanut Lapin pääkäyttäjänä vuoden loppuun Pellon kunnan säästösyistä. Pääkäyttäjähaku aukeaa lähiaikoina.
* Normaalia ylläpitoa, nextin asetusten tallennusta.

**Lastu**
* Suljetun Launeen kirjaston kokoelman erämuutos toimi tuotannossa oikein, eli ongelma koski vain testiä.
* Muuten normaalia ylläpitoa

[Palaa muistion alkuun](https://koha-suomi.fi/paakayttajat2026#viikko-2) - [Palaa sivun alkuun](/paakayttajat2026)
