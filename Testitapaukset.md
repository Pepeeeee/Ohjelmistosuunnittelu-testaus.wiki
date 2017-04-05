
### Testitapaus 1 
Sisään Kirjautuminen JAMK tunnuksilla 
* Perustuu REQ006


| Testi | Tulos |
|:-:|:-:|
| Käyttäjä painaa log in kirjoittamatta mitään | käyttäjää pyydetään antamaan nimi ja salasana |
| Käyttäjä painaa log in kirjoittamalla vain nimen | Käyttäjää pyydetään edelleen antamaan salis |
| Käyttäjä kirjoittaa väärän salasanan | Salasana on väärä! T.järjestelmä |
| Käyttäjä antaa olemattoman tunnuksen | Tunnusta ei ole olemassa, Käytä JAMK tunnuksia T.järjestelmä |
| Käyttäjä kirjoittaa oikean nimen ja salasanan | Käyttäjä ohjataan sisään sivuille |
| Käyttäjä painaa "log out"  | käyttäjä ohjataan ulos | 

### Testitapaus 2
Tiedoston lataaminen 
* Perustuu REQ001

| Testi | Tulos |
|:-:|:-:|
| Käyttäjä painaa upload valitsematta tiedostoa | Käyttäjälle ilmoitetaan että valitse tiedosto |
| Käyttäjä painaa upload tiedostoon joka ei ole 'word' tiedosto | Käyttäjälle ilmoitetaan valitse oikea tiedosto |
| Käyttäjä uploadaa tyhjän word tiedoston | OK! |
| Käyttäjä uploadaa oikean tiedoston oikeassa muodossa | OK! |


### Testitapaus 3
Mahdollista jatkaa arviointia / lomakkeen täyttöä myöhemmin
* Perustuu  REQ004 

| Testi | Tulos |
|:-:|:-:|
| Arvioija unohtaa tallentaa arviointinsa | Ohjelma muistuttaa että tallenna |
| Arvioija ei laita arviointi kenttään mitään | Ohjelma sanoo että laita nyt edes jotakin |
| Arvioija laittaa sekavaa tekstiä | OK! |
| Arvioija haluaa tallentaa arviointinsa, muttei halua lähettää sitä vielä opiskelijalle | Tallentaa sen keskeneräisenä |

