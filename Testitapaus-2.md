### Testitapaus 2

  * Testitapauksen suunnittelija: Petri Penttinen
  * Testitapauksen hyväksyjä: Petri Penttinen
  * Luontipvm : 04.04.2017

### Päivityshistoria

* versio 0.1 - 04.04.2017 - Pepe- testitapaus luotu

### Tiedoston uploadaaminen.

Opinnäytetyön lataaminen palveluun.

### Lähde testille

Perustuu [Ominaisuus 2](https://github.com/Pepeeeee/Ohjelmistosuunnittelu-testaus/wiki/Ominaisuus-2)

* Järjestelmään voi ladata word-Tiedoston.

### Alkutilanne (Pre-state): 

* Sovellus auki.

### Testiaskeleet (Test Steps)


| Askel | odotettu tulos |
|:-:|:-:|
| 1. Käyttäjä painaa upload valitsematta tiedostoa | Käyttäjälle ilmoitetaan että valitse tiedosto |
| 2. Käyttäjä valitsee mielestään oikean tiedoston. | se menee valinta kohtaan |
| 3. Järjestelmä tarkistaa että tiedosto on validi eli word-tiedosto. | ilmoittaa käyttäjälle |
|4. Järjestelmä ilmoittaa käyttäjälle että tiedoston on nyt ladattu palvelimelle arvosteltavaksi. | Käyttäjä on tyytyväinen |

 
 
 
### Huomioitava testin aikana

* Huomioi 1:  Käyttäjä painaa upload tiedostoon joka ei ole 'word' tiedosto --> Käyttäjälle ilmoitetaan valitse oikea tiedosto

* Huomioi 2: Käyttäjä voi ladata tyhjän tiedoston.
### Testin lopputilanne (End-State)

ONT on nyt ladattu nettiin.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Jos käyttäjä onnistuu valitsemaan oikean tiedoston.
* FAIL: Jos ei lataa mitään tai yrittää ladata väärää tiedostoa.