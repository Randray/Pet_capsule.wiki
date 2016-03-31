# Ruoanjakaja (Ominaisuus)

* Ominaisuuden vastuuhenkilö: Joona Karusalmi
* Status: Ehdotus

### Kuvaus

PetCapsule-lemmikkihäkin ruoanjakajaominaisuus. Kyseisen ominaisuuden avulla lemmikkiä voidaan ruokkia, vaikka omistaja olisikin poissa kotoa. Ominaisuus voidaan asettaa ruokkimaan lemmikkiä tietyin väliajoin tai PetCapsule-applikaation kautta käskemällä, esimerkiksi videopuhelun yhteydessä. 


### Käyttötapaukset (Use Cases)

Näitä käyttötapauksia voidaan tarvittaessa käyttää hyväksyntätesteinä tai pohjana niille.

* [Etäruokinta](https://github.com/Randray/Pet_capsule/wiki/JK-Use-Case-4-Et%C3%A4ruokinta)

### Alustavat käyttäjätarinat (User Stories)

* Jarno Purnu haluaa, että hän voi ruokkia lemmikkejään milloin vain ollessaan poissa kotoa, sillä hänen lemmikkinsä kuolisivat ilman ruokaa.
* Simo Selin haluaa pystyä ruokkimaan eläimiään kaukaa, etteivät hänen lemmikkinsä kärsi nälästä.
* Maija Laatikka haluaa helpottaa hotellissa olevien eläinten hoitoa automatisoidulla ruoanjakojärjestelmällä PetCapsuleissa.
* Lassi Lapsekas haluaa ilahduttaa Töpsön päivää antamalla sille ruokaa.
* Kalervo Pulsu haluaa ruoanjakajalaitteen, jotta hän voisi lepuuttaa kolottavia luitaan useammin.


### Käyttöliittymänäkymä/mock

![](http://i.imgur.com/v0Cc4dZ.png)
[Koko mockup](https://www.fluidui.com/editor/live/preview/p_ONtX8t4fZTuPp9RSFPKy8czzFTn5T2o6.1458224299935)


### Ominaisuuteen liittyvät toiminnalliset vaatimukset

* Käyttäjä voi painaa nappia ruokkiakseen lemmikkiään milloin haluaa
* Käyttäjä voi asettaa ajastetun ruokinta-aikataulun
* Ruokinta-ajastimen täytyy toimia asetetun aikataulun mukaan
* Halutessaan käyttäjä saa ilmoituksen, jos ruokakuppi pääsee tyhjenemään

### Ominaisuuteen liittyvät rajaukset

* Ruokasäiliötä täytyy täyttää


### Testauksessa huomioitavaa:

* Eri ruokakoostumukset esim. kuivamuona, märkämuona

### Testitapaus 
[Testitapaus](https://github.com/Randray/Pet_capsule/wiki/JK-Testitapaus-1-Ruoanjakaja)