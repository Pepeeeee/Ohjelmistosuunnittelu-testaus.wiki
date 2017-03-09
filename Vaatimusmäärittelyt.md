# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina]()
* [Sidosryhmät ja profiilikuvaukset]()
* [Sidosryhmäkuva]()
* [Asiakaspolku]()
* [Yleinen käyttötapaus]()
* [Yleiset toiminnalliset vaatimukset]()
* [Yleiset ei-toiminnalliset vaatimukset]()
* [Palvelu MockUp]()
* [Tärkeimmät ominaisuudet]()
* [Julkaisun suunnitelma]()
* [Palvelun/ohjelmiston arkkitehtuuri]()
* [Testaus ja laadunvarmistus]()
* [Lähteet]()

## Johdatus

Ohjelmistosuunnittelu ja -testaus kurssille tehty tuotteen Vaatimusmäärittelyt.


### Palvelukuvaus

Tämä palvelu mahdollistaa opinnäytetyön nopean, kivuttoman ja helpon tarkastuksen ja mahdollistaa oppilaalle (asiakkaalle) hyvä ja parannellun kokemuksen ONT:n palautuksesta. Ennen se on ollut hidasta ja hirveää paperisotaa, mutta tämän ohjelman avulla ONT:n palautus ja tarkistus on helppoa ja hauskaa oppilaalle ja opettajalle.

### Vaatimusmäärittelytyön tilaaja

Karo Saharinen.

### Vaatimusmäärittelyn toimittaja

Petri Penttinen.

## Asiakastarina

 * Oppilas X: Kirjaudun palveluun omilla tunnuksillani. Ensimmäisellä kerralla uploadaan työni tähän palveluun. Ilmoitan 1.Ohjaajalle että versio 0.01 on valmiina luettevaksi ja kommentoitavaksi. 

Kirjaudun 2. kerran palveluun, opinnäytetyöni alapuolella olevalla kommenttipalstalla on paljon asiaa 1. Ohjaajalta. 
 Jatkan ONT:n hiomista. (tätä jatkuun niin pitkään kuin on tarves versioon 1.0 asti.)

Kun painan että versio 1.0 on valmis, voin alkaa saamaan arvioja.Teen itsearvioinnnin. Kun olen saanut kaikki 5 (1.ohj, 2.ohj, tilaaja, vertainen, itsearviointi) arvioinnit voin palauttaa opinnäytetyön VALMIINA.

Kirjautumiskerta V1.0 palautuksen jälkeen: Näen että olen saanut kaikilta muilta arvioinnit eli nyt minulla on yhteensä 5. arviointia, ja niiden laskettu keskiarvo. Sitten vain tulostan työn ja lähden väittelemään siitä. 

* 1. Ohjaaja: Kirjaudun palveluun, siellä odottaa kaikkien minulle määrättyjen oppilaiden opinnäytetyöt. Yhdessä on keltainen valo mikä tarkoittaa että se on ladattu sinne ja se on 'valmis tarkastettavaksi.' Luen koko tekstin ja kirjoitan samalla kommentteja kommenttipalstaan. Ilmoitan oppilaalle että kommentit on tehty ja voit alkaa tekemään 0.02 versiota.(tätä jatkuu aina versioon 1.00 asti.)

Ilmoitan 2. Ohjaajalle että työ on melkein valmis. Teen ONT arvioinnin.

* .2. Ohjaaja: Olen saanut viestin että työ on melkein valmis joten katsonpas miltä se näyttää ja lisään omia kommentteja jos tarves ja teen arvioinnin jos ei ollut kommentoitavaa.

* Tilaaja: Kirjaudun palveluun, olen keskustellut oppilaan kanssa että mitä hänen pitäisi tehdä ja hän on kuulemma tehnyt työtä käskettyä. Pystyn lukemaan version 0.01 ONT:stä ja pystyn kommentoimaan mikä siinä on vielä puutteellista. Pystyn tekemään arvioinnin jos en kommentoi mitään negatiivistä.

* Vertainen: Kirjaudun palveluun. Siellä on kaverin opinnäytetyö V0.99 ja pystyn tekemään arviointini. Teen arvioinnin ja kirjaudun ulos.



## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)

![vertainen](https://i.imgur.com/SZQCTtS.png) 

  * Maissi Tuomainen
  * Maissi on 20 vuotias tieto- ja viestintätekniikan opiskelija. 
  * Hän valmistuu vuoden päästä JAMK:sta Tietoturvaguruksi.
  * Hän pitää opiskelusta ja Paavo Nelimarkan tunneista. Hän lukee kirjoja ja kirjoittaa fan fictionia 
    Paavosta vapaa-ajallaan.

  * Arvo: Ujo, Ahkera.


### Ryhmä/segmentti:

Opinnäytetyöntarkastussysteemin käyttäjä.

### Välineet ja vehkeet:

Koulussa käytössä monipuoliset tietotekniset välineet. Kotona huono ja hidas läppäri.

![1. Ohj](https://i.imgur.com/27kewxO.png)
#1. Ohj
  * Kati Uotinen
  * Kati on 35 vuotias tieto- ja viestintätekniikan opettaja. 
  * Hän on opettanut JAMK:ssa jo viisi vuotta ja on turhautunut opinnäytetöiden hankalaan tarkastukseen koska hänellä ei ole aikaa.
  * Hän pitää kaikista mahdollisista netflix sarjoista ja viettää suurimman osan perjantai-illoista baareissa.

  * Arvo: Lauleskelija, Sohvaperuna.


### Ryhmä/segmentti:

Opinnäytetyöntarkastussysteemin ensisijainen käyttäjä.

### Välineet ja vehkeet:

Koulussa käytössä monipuoliset tietotekniset välineet. Kotona hän ei töitä tee koska koulussakaan ei saa nukkua.

![Opinnäytetyövastaava](https://i.imgur.com/ZCrPBJu.png)

* Sisi 'Koulutusvastaava' Lisko
* Hän on 64-vuotias JAMK opettaja, häärii pääasiassa oppilaiden opinnäytetöiden kanssa.
* Kukaan ei tiedä milloin hän aloitti työt JAMK:lla koska hän on vanhin opettaja mitä meillä on.
* Ei pidä teknologiasta. Hän ennusti maailmanlopun vuodelle 2012 ja kannatti teoriaa jonka mukaan interenet loppuu maailmasta.

### Ryhmä/segmentti:

Lähinnä pyörii taustalla ja auttelee oppilaan alkuun opinnäyte työssään, mahdollisesti käyttää tuotettamme.

### Välineet ja vehkeet:

Koulussa käytössä monipuoliset tietotekniset välineet. Kotona hänen teknisin laite on helmitaulu.

![Tilaaja](https://github.com/Pepeeeee/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/images/Untitled%20Diagram.png?raw=true)

#1. Tilaaja
  * Jorma Pitkänen
  * Kati on 51 vuotias rahanahne bisneshai. 
  * Hän tienasi miljoona-omaisuutensa 70 luvulla pyörittämällä suurehkoa 'deittipalvelua'.
  * Hän on työnarkomaani. Perhettä ei ole eikä tule, aikoo kuolla yksin.

  * Arvo: Menestyjä ja bisnesguru. Nero, ei muuten olisi pyytänyt minulta tätä tuotetta.


### Ryhmä/segmentti:

Opinnäytetyön tilaaja, eli aihe on todella lähellä hänen sydäntään koska se tuo hänelle miljoonia.

### Välineet ja vehkeet:

Työpaikalla, kotona ja kesämökillä uusimmat ja parhaimmat vehkeet mitä rahalla saa.



## Sidosryhmäkuva (Stakeholder map)

Opinnäytetyöntarkastussysteemin on suunniteltu ensisijaisesti seuraaville käyttäjille:
1.ONT-ohjaajalle, 2.ONT-ohjaajalle, Tilaajalle, vertaiselle ja tietenkin itsearvioinnin tekevälle opiskelijalle
(kuvattu ''MINÄ'' nimimerkillä). Mukaan on myös huomioitu mahdollinen haitantekijä.

![](https://i.imgur.com/iCAzKOZ.png)


## Asiakaspolku (Customer Journey)

![](https://i.imgur.com/d94SmjH.png)


## Tuotteen yleisiä vaatimuksia ja rajoituksia (General Requirements and restrictions)




## Yleiset käyttötapaukset (General Use Cases)

## KÄYTTÖTAPAUKSEN NIMI esim. Asiakastietojen muutos

Yleiskuvaus	Kuvataan lyhyesti mikä on käyttötapauksen tarkoitus/ tehtävä. 
Esim. Käyttäjä lisää, muuttaa tai poistaa tietoja



###Laatija	Kirjataan laatijan nimi.

  * Päiväys / Versio	Kirjataan laatimispäivä ja versio.
  * Prosessi	Kuvataan mihin prosessiin käyttötapaus kuuluu.
  * Esim. Asiakastietojen käsittelyprosessi.
	
### Käyttäjäroolit	Kuvataan käyttötapauksen käyttäjäroolit	Roolin oikeudet

  * rooli 1	esim. käsittelijä	Luku- ja kirjoitusoikeudet
  * rooli 2	esim. toinen järjestelmä	Luku- ja kirjoitusoikeudet
  * rooli 3	esim. pääkäyttäjä	Kaikki oikeudet

### Esitiedot/ehdot	

  * Kuvataan käyttötapauksen esiehdot, kuten esim. mitä järjestelmä tietää, mitä tietoja järjestelmä tarvitsee, mitä pitää olla tehtynä, mitä käyttötapaus olettaa, missä tilassa järjestelmä on, jotta käyttötapaus voidaan suorittaa. 	
  * Esim. Käsittelijä on kirjautunut järjestelmään omilla tunnuksillaan. Käsittelijä on syöttänyt asiakasnumeron järjestelmään. Järjestelmä on hakenut asiakkaan tiedot asiakastietokannasta ja avannut ne käsittelijälle.

### Käyttötapauksen kuvaus

  * 1	Esim. Käsittelijä syöttää ja tallentaa asiakkaan uudet osoitetiedot järjestelmään.
  * 2	Esim. Järjestelmä tarkistaa osoitetietojen oikeellisuuden (muodollinen tarkistus).
  * 3	Esim.Järjestelmä hakee yleisrekisterijärjestelmästä (esim VTJ) asiakkaan osoitetiedot. Järjestelmä vertailee osoitetietoja.
(P1)
  * 4	Esim. Järjestelmä tallentaa hyväksytyt osoitetiedot kantaan ja ilmoittaa käyttäjälle tietojen tallennuksen onnistumisesta.
  * 5	

### Poikkeukset
 
   * P1	

Esim. P1 Järjestelmä ilmoittaa käyttäjälle, että tiedoissa on eroja. Järjestelmä näyttää käyttäjän syöttämät ja yleisrekisterijärjestelmästä saadut tiedot rinnakkain käsittelijän ruudulla.
HUOM! Poikkeukset numeroidaan ja kukin sijoitetaan omaan ”lokeroon” ”, jotta niihin voidaan viitata tekstikuvauksesta.(Esim. P1) 
Poikkeukseen kirjoitetaan vain poikkeus, ei tilannetta/käsittelysääntöä, joka johtaa poikkeukseen, ne on kirjoitettu tekstikuvaukseen tai tarvittaessa käsittelysääntöön. 

Oletusarvoisesti käyttötapauksen suoritus keskeytyy poikkeukseen. Jos ei, siitä on mainittava.

  * P2	
	
### Lopputulos	

Kuvataan mikä on käyttötapauksen lopputulos. Esim. Asiakkaan tietoja on päivitetty. Tiedot on tallennettu tietokantaan. Asiakkaalle on lähetetty vahvistus tietojen päivittämisestä.
Muut vaatimukset v1	Kuvataan mitä muita vaatimuksia käyttötapaukselle asetetaan toiminnallisten vaatimusten lisäksi.
Esim. Asiakastietojen haku perustietorekisteristä ei saa kestää yli 25sek.
v2	
v3	

### Käyttötiheys	Kuvataan, kuinka usein käyttötapausta suoritetaan..

Esim. Muutoksia tehdään n.100/päivässä

### Muuta	Kuvataan muita käyttötapaukseen liittyviä oleellisia tietoja, kuten avoimia asioita, viittauksia käytettäviin koodistoihin jne.



# Lähde

Tämä wiki-dokumentin runko pohjautuu [Julkisenhallinnon suosituksiin](http://www.jhs-suositukset.fi/web/guest/jhs/recommendations/173)

Kiitokset alkuperäisen tekijöille!


## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)
Tietokone jossa netti

## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)
Pitää osata lukea

### Suorituskyky? (Performance)
Riippuen ONT:n koosta


### Luotettavuus?

salasanan takana


### Tietoturva?
salasanan takana

### Käytettävyys

Heleppo


## Palvelu MockUp-prototyyppi

[KYLLÅ LÖYTYY](https://www.fluidui.com/editor/live/livePreview/cF9MWnFyUW1Bb3F6ekgyVU8xd2ZFdGRUaUZOZzdPVEwzeg==)


## Tärkeimmät tunnistetut ominaisuudet (Features)






# Palvelun/ohjelmiston arkkitehtuuri 

![tämäköhän](http://i.imgur.com/9Yp2sxR.png)

### Yleinen sijoittelunäkymä (Deployment diagram )




# Arkkitehtuuriin/teknologiaan liityvät vaatimukset

### Ylläpito (Maintenance)

Standalone

### Yleinen tietokantakuvaus (Database ER-diagram)

ER-kaavio



# Testauksen vaatimukset (Testing requirements)

### Testattavuus



# Tunnistetut riskit ja testikohteet

  * Riski -> Testaustarve
  * Vaatimus -> Testaustarve



### Dokumentit, standardit ja lähteet


*Lähteet*

No vittu omasta päästäni