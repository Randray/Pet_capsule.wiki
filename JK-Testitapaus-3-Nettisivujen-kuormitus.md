### Testitapaus ID  : TCID0004

  * Testitapauksen suunnittelija: Joona Karusalmi
  * Testitapauksen hyväksyjä: PetCapsule Oy Narsuman
  * Luontipvm : 31.03.2016

### Päivityshistoria

* versio 0.1 - 31.03.2016 - Joona Karusalmi - testitapaus luotu

### Testin kuvaus

Tarkistetaan, että PetCapsule-nettisivuille voi kirjautua kuormituksen ollessa alle 80%

### Testin tavoite

Testataan, että palveluun voidaan kirjautua, kun kuormitus on alle 80%. Palveluun ei voi kirjautua, kun kuormitus on 80% tai enemmän.

### Linkit

  * Vaatimus: [VAL0205](https://github.com/Randray/Pet_capsule/wiki#tunnistetut-laadulliset-ei-toiminnalliset-vaatimukset)   
  * Käyttötapaus: [Tunnusten luominen](https://github.com/Randray/Pet_capsule/wiki/JK-Use-Case-2-Tunnusten-luominen)
  * Ominaisuus: [Tietokantaan yhdistäminen](https://github.com/Randray/Pet_capsule/wiki/JK-Tietokantaan-yhdist%C3%A4minen-%28Ominaisuus%29)

### Alkutilanne (Pre-state): 

esim: Palvelu saavutettavissa, Kuormitusgeneraattori asennettu, kirjautumistunnus luotu, ajanmittaus mahdollista

### Testiaskeleet (Test Steps)

| Testiaskel | Odotettu tulos |
|:-----:|:-----:|
| Kirjaudutaan palveluun kuormituksen ollessa alle 80% | Kirjautuminen onnistuu |
| Kirjaudutaan palveluun kuormituksen ollessa 80% | Kirjautuminen epäonnistuu |
| Kirjaudutaan palveluun kuormituksen ollessa yli 80% | Kirjautuminen epäonnistuu |


### Huomioitava testin aikana

 * *Huomioi:* Kirjautuessa asiakas ohjeistetaan odottamaan jonkin aikaa, kun kuormitus on 80% tai enemmän

### Testin lopputilanne (End-State)

 - Kirjautuminen onnistui kuormituksen ollessa alle 80%
 - Kirjautuminen epäonnistui kuormituksen ollessa 80%
 - Kirjautuminen epäonnistui kuormituksen ollessa yli 80%

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Kirjautuminen onnistui kuormitustason ollessa alle 80%