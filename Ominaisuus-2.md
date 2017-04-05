### Kuvaus

Opinnäytetyön lataaminen nettiin. 

### Use Case
![Usecase](https://raw.githubusercontent.com/Pepeeeee/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/master/images/USECEISSI1.png)

###Laatija	Petri Pentinen

  * 30.3.2017 / V1.0
  * Prosessi	Tiedoston Uploadaaminen palveluun
  
	
### Käyttäjäroolit	Kuvataan käyttötapauksen käyttäjäroolit	Roolin oikeudet

  * rooli 1	Vain opiskelija voi uploadata oman opinnäytetyönsä palveluun.
  
### Esitiedot/ehdot	

  * Opiskelija on kirjautunut palveluun omilla tunnuksillaan. Valitsee omalta tietokoneeltaan Opinnäytetyönsä ja uploadaa sen palveluun.

### Käyttötapauksen kuvaus

  * 1	Opiskelija valitsee tiedostonsa ja uploadaa sen palveluun
  * 2	Esim. Järjestelmä tarkistaa että tiedosto on oikeassa muodossa (word)
  * 3	Järjestelmä hyväksyy tiedoston.

### Poikkeukset
 
   Jos tiedosto ei ole wordillä tehty, palvelu ilmoittaa siitä eikä hyväksy väärää tiedostoa.n. 

Oletusarvoisesti käyttötapauksen suoritus keskeytyy poikkeukseen. Jos ei, siitä on mainittava.


### Käyttötiheys

Esim. Muutoksia voidaan tehdä pari päivittäin tai viikoittain, riippuen oppilaan aktiivisuudesta.

### Testit
| Testi | Tulos |
|:-:|:-:|
| Käyttäjä painaa upload valitsematta tiedostoa | Käyttäjälle ilmoitetaan että valitse tiedosto |
| Käyttäjä painaa upload tiedostoon joka ei ole 'word' tiedosto | Käyttäjälle ilmoitetaan valitse oikea tiedosto |
| Käyttäjä uploadaa tyhjän word tiedoston | OK! |
| Käyttäjä uploadaa oikean tiedoston oikeassa muodossa | OK! |

