### Testitapaus ID  : TCID001 

  * Testitapauksen suunnittelija: Jyri Heinilä
  * Testitapauksen hyväksyjä: Pet-capsule(Narsuman)
  * Luontipvm : 24.03.2016



### Testin kuvaus

Tarkistettaan toimiiko Nightvison call eri valotilainteissa

### Testin tavoite

Testin tavoitteena on testata kuinka hyvin Nightvison call toimii erillaisissa valo olosuhteissa eli kuinka se toimiin kun on hämärää, pimeää, valoisaa, huoneen valossa jne.


### Linkit

  * Vaatimus [YVA0007](https://github.com/Randray/Pet_capsule/wiki#yleiset-vaatimukset)
  * Käyttötapaus: [Use case 1](https://github.com/Randray/Pet_capsule/wiki/JH-Use-Case1)
  * Ominaisuus: [Nightvision call ](https://github.com/Randray/Pet_capsule/wiki/Nightvision-call(Ominaisuus))

### Alkutilanne:

* Videopuhelu on käynnissä.


### Testiaskeleet:

Toista seuraavat testiaskeleet pimeässä, hämärässä, valoisalla ja huoneen valossa. 

| Testiaskel | Odotettu tulos |
|:-----:|:-----:|
| Painetaan Nightvision-call nappia | Nightvision call alkaa |
| Katsotaan kuvan laatu | Kuvasta pitää saada selvää |
| Katsotaan näkyykö puhelussa mitään | Puhelusta pitää näkyä | 

### Huomioitava testin aikana
* Huom: Videopuhelu ei saa katketa toiminon aikana.


### Testin lopputilanne:

- Jokainen Nightvision call onnistui mutta valoisalla ja huoneen valossa puhelussa ei näkynyt mitään

### Testin "tuomio"/tulos:

* PASS Jos jokainen puhelu onnistuu.
* FAIL Jos joku puhelu epäonnistuu.