## Toteutetut kehitysehdotukset


* *Faseteilla pitää voida rajata ja tarkassa haussa hakea myös Kohan hyllypaikan (location)*. Suluissa Kohan items-taulun sarakkeiden nimet. 
  * HYLLYPAIKKA TOTEUTETTU FASETTINA (2.39.0) 18.11.2018

* *Asiakas voi saada korvaavan salasanan unohtuneen tilalle järjestelmään tallennetun sähköpostiosoitteen kautta*.
  * Kohan REST API:ssa on tuki unohtuneen salasanan vaihdolle. Tekninen dokumentaatio: https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=19133/
  * KORJATTU (2.40.0) 18.12.2018

* *Kommentointi nimimerkillä*
  * Nyt näkyy sähköpostiosoitteen alku (ja nimenomaan Finnan-tilin sähköpostiosoite), mikä ei ole tietosuojan mukaista.
  * KORJATTU (2.46.0) 6.6.2019

* *Julkisiin listoihin tekijäksi nimimerkki.*
  * Sähköpostiosoitteen alku ei ole kovin tietoturvallinen.
  * KORJATTU (2.38.0) 25.10.2018

* *Tarkassa haussa aineistotyyppi-valikossa eri aineistotyyppien pää- ja alakategoriat eivät eroa toisistaan visuaalisesti tarpeeksi hyvin*.
  * KORJATTU jossain versiossa, en löydä versiopäivityksistä milloin on tehty.

* *Nimekevaraus merkkaa kaikki saatavilla niteet varatuiksi Finnassa. _UUSI KEHITYSEHDOTUS 8.10.2019*_
  * Tuo on ongelmana varsinkin amkeissa kurssikirjojen suhteen, kun kaikki kappaleet näkyvät varattuina, vaikka oikeasti hyllyssä olisi kymmeniä vapaita, joita opiskelijat eivät tajua hakea.
  * Ehdotamme, että logiikka muutettaisiin niin, että saatavana olevat niteet eivät näy varattuna. Edelleen näkyisi, että varauksia on, mutta ne eivät vaikuttaisi saatavuustietoon. Tätä nykyistä mallia on nyt reilu vuosi kokeiltu ja se on monelta osin ongelmallinen. Ehdotettu mallikaan ei ole ongelmaton, mutta saattaisi olla vähemmän ongelmallinen.
  * Tiketti: https://tiketti.koha-suomi.fi/issues/4059
  * Korjattu
  * Siirretty toteutuneisiin kehitysehdotuksiin 25.8.2021

* *Lapset/aikuiset-kohderyhmäfasetti*
  * On monissa tilanteissa hyödyllistä, että saadaan rajattua aineistoa aikuisten- ja lasten aineistoon. On välttämätöntä, että rajaus tehdään hyllypaikan (osaston) mukaan. Kukin kirjasto toimittaa tiedot Kansalliskirjastolle, mitkä hyllypaikat ovat aikuisten ja mitkä lasten hyllypaikkoja.
  * Esim. Vaski-Finnassa
  * ![finna_kohderyhma](https://github.com/KohaSuomi/Finna-kehitysehdotukset/assets/33121325/4409c541-e98e-4eb0-809e-23f35d2f1da1)
  * Kimpat voivat ilmoittaa Finna-tukeen, että ominaisuus haluataan käyttöön ja mitkä hyllypaikat haluavat millekin fasetille. Vaara pilotoi. #
  * Mikähän on Vaaran pilotoinnin tilanne? Vaski-Finnassa toiminnallisuus edelleen olemassa.
  * Korjattu
  * Siirretty toteutuneisiin kehitysehdotuksiin 25.8.2021

* *Varauksen keskeyttäminen määräajaksi.* 
  * Kohassa toiminnallisuus on olemassa. Varausta keskeytettäessä voidaan määritellä, koska varaus vapautuu. Vapautuminen tapahtuu tällöin automaattisesti.
  * Tukeeko Kohan rajapinta? #
  * Tehty kehitysehdotus Finnan kehitysehdotusjärjestelmään https://jira.kansalliskirjasto.fi/browse/ALLI-6526
  * <pre>suspend_until kenttä holds PUT rajapinnassa</pre>
  * Toteutettu 24.8.2021 Finna-päivityksessä
  * Siirretty toteutuneisiin kehitysehdotuksiin 25.8.2021

* *Kielikoodi zxx (ei kielellistä sisältöä) vaihtoehdoksi kielikoodi-fasetteihin. _UUSI KEHITYSEHDOTUS 8.10.2019_*
  * Helpottaisi mm. lauluttoman/sanoja sisältämättömän musiikin hakemista.
  * Kirjastoverkkopäivillä Ere Maijala tarkisti, että kielikoodi on kyllä Finnassa, mutta se ei jostain syystä näy. Kansalliskirjasto selvittää. #
  * *Korjattu*
  * Siirretty toteutuneisiin kehitysehdotuksiin 25.8.2021

* *Pin-koodin vaihtaminen Finnassa pidemmiksi*
  * Nyt Finnassa ei voi vaihtaa pin-koodia pidemmäksi.
  * Kummassa päässä ongelma? #
  * Finnan Koha-ajuri-sivulla kerrotaan, että maksimipituuden oletus on neljä merkkiä. Sen voinee säätää kimppakohtaisesti? https://www.kiwi.fi/display/Finna/Koha-ajurin+asetukset#Koha-ajurinasetukset-PIN-koodinvaihto
  * Pidemmän pin-koodin voi sallia Finnan asetuksissa/Koha-ajurissa, mutta sen jälkeen omatoimikirjautuminen ei toimi, koska ne hyväksyy vain 4-numeroisen pinin. (25.8.2021)
  * Siirretty toteutuneisiin kehitysehdotuksiin 25.8.2021

* *Varauksen aloituspäivämäärän muuttaminen varausta tehdessä (viivästetty varaus)*. Kohassa toiminnallisuus on olemassa.
  * Tukeeko Kohan rajapinta? #
  * Toteutettu 24.8.2021 Finna-päivityksessä, ei vielä testattu. Pitää ottaa erikseen käyttöön.
  * Siirretty toteutuneisiin kehitysehdotuksiin 3.9.2021

* *Tähtien jättö ilman kommentointia*
  * 8.10.2021 Kansalliskirjasto selvittää, oisiko mahdollista.
  * Toteutunut Finnan versiossa 2.86.0 tammikuussa 2023

* *Teoksen alanimeke näkyviin laina- ja varaustietoihin. _UUSI KEHITYSEHDOTUS 8.10.2019_*
  * Voisiko lainoihin saada näkyville myös teoksen alanimekkeen? Siitä olisi hyötyä varsinkin niissä tapauksissa, että teokset on luetteloitu ikään kuin sarjan nimen mukaan ja alanimekkeenä on osan nimi. Esim. Siri Kolun Me Rosvolat : karkkikumous. Meillä asiakas oli palauttanut väärän teoksen, kun lainoissa ei näkynyt alanimekkeen karkkikumousta.

  * ![alanimeke](https://github.com/KohaSuomi/Finna-kehitysehdotukset/assets/33121325/7dd13ee8-a734-4ffa-93bd-f0e7fa739d6a)
  * Kansalliskirjastolla työn alla #
  * *Edelleen kesken 19.8.2021*
  * Alanimeke näkyy sekä lainoissa että varauksissa tammikuussa 2023. Korjautunut jossain vaiheessa.

* *Omissa tiedoissa voisi näkyä osioiden otsikoissa, kuinka monta lainaa ja paljonko maksuja*
  * Siis tähän tyyliin kuten Kohan verkkokirjastossa:
  * ![finna_kohaopac](https://github.com/KohaSuomi/Finna-kehitysehdotukset/assets/33121325/4dbdec53-2ade-4090-84ea-08275eeef3d0)
  * Lainojen ja maksujen osalta tämä on toteutunut (havainto 11.8.2020).
  * ![omatili](https://github.com/KohaSuomi/Finna-kehitysehdotukset/assets/33121325/e30acfd1-34ad-457f-9892-40a37bcf4460)
  * Ratkaistu, saisiko varauksetkin?
  * 8.10.2021: Kansalliskirjasto laittaa selvitykseen, saadaanko rajapinnan kautta tieto varausten määrästä.
  * Myös varausten määrä näkyy tammikuussa 2023. Korjautunut jossain vaiheessa.

* Kohassa asiakkaille tallennetut viestit (messages) näkymään asiakkaalle myös Finnassa esim. Omat tiedot –välilehdellä.
  * Viesti-toimintoa käytetään erilaisiin tiedotteisiin kuten ”kortti jäänyt kirjastoon” ja ”sähköpostiosoite väärä”.
  * Tästä tiedusteltu ja vastattu, että onnistuu, jos se on Kohan rajapinnasta saatavilla.
  * https://jira.kansalliskirjasto.fi/browse/ALLI-5495
  * Viestit ja nyt jo näkyvät huomautukset pitää myös saada huomattavasti paremmin esille Finnassa.
    !finna_viestit.png!
  * Tämä on menossa eteenpäin. Varmistettava, että REST-rajapinnasta saadaan kaikki tarvittava tieto lähetettyä. #
  * 8.10.2021 Toimii uudemmassa Kohan RESTissä. Testataan uudemmassa versiossa.
  * Huomautus 20.10.2023: Tämä toimii tuotannossa.

* Ilmoitus kirjastokortin vanhenemisesta. _UUSI KEHITYSEHDOTUS 15.5.2019_
  * +Kuvaus Kohassa:+ Asiakkuuden saa vanhenemaan määräajoin ja tästä vanhentumisesta saa lähtemään ennakkoilmoituksen (lähinnä sähköpostina) asiakkaalle.      Kohan verkkokirjastoon tulee ilmoitus kirjastokortin vanhenemisesta. Ensin ennakkoilmoitus ja sitten toisenlainen ilmoitus, että tili on vanhentunut. Järjestelmäasetus (NotifyBorrowerDeparture,) määrittää, kuinka paljon ennakkoon ilmoitus tulee näkyviin.
  * Vastaava toiminto pitäisi saada myös Finnaan. Kirjautumisen jälkeen tulisi selkeä ilmoitus kirjastokortin lähestyvästä vanhenemisesta. Jo vanhentunut kirjastokortti näkyykin Finnassa. Tämä kehitysehdotus on esitetty myös erillisessä Kohan viestit Finnaan -dokumentissa.
  * Esimerkki Kohan verkkokirjastosta:
    !korttivanhentuu.png!
  * Tiketti: https://tiketti.koha-suomi.fi/issues/4220
  * *Tilanne ennallaan 19.8.2021*
  * 8.10.2021 Toiminee uudemman REST-rajapinnan kanssa. Testattava uudessa versiossa.
  * Huomautus 2.11.2023: Toimii nykyisessä versiossa.

