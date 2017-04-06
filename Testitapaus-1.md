### Testitapaus 1

  * Testitapauksen suunnittelija: Petri Penttinen
  * Testitapauksen hyväksyjä: Petri Penttinen
  * Luontipvm : 26.03.2017

### Päivityshistoria

* versio 0.1 - 26.03.2017 - Pepe- testitapaus luotu

### Sisäänkirjautuminen JAMK tunnuksilla

Että Sisäänkirjautuminen onnistuu vain JAMK tunnuksilla.

### Lähde testille

REQ006

* Järjestelmään voi kirjautua JAMK:in tunnuksilla

### Alkutilanne (Pre-state): 

* Sovellus auki.

### Testiaskeleet (Test Steps)


Askel ja odotettu tulos

|Testiaskel | Odotettu tulos|
|:-:|:-:|
| 1.Käyttäjä painaa 'Kirjaudu' Nappia | Aukeaa kirjautumis-sivu |
| 2. Käyttäjä Kirjoittaa käyttäjätunnuksen | Järjestelmä tunnistaa sen  validiksi |
| 3. Käyttäjä kirjoittaa salasanan | Järjestelmä tunnistaa sen validiksi ja päästää käyttäjän sisälle |
 
 
 
### Huomioitava testin aikana

* Huomioi 1: Kirjautuminen ei saa kestää pitempään kuin 5s
* Huomioi 2: Kirjautuneen nimen tulee näkyä tervetuloviestissä.

### Testin lopputilanne (End-State)

Sovellus auki mutta tälläkertaa käyttäjä on kirjautuneena sisään.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Tarvitsee tunnukset.
* FAIL: Jos ei ole tunnnuksia.