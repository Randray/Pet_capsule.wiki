### Testitapaus ID  : TCID0003

  * Testitapauksen suunnittelija: Joona Karusalmi
  * Testitapauksen hyväksyjä: PetCapsule (Narsuman)
  * Luontipvm : 24.03.2016

### Päivityshistoria

* versio 0.2 - 31.03.2016 - Joona Karusalmi - täydennöksiä testitapaukseen
* versio 0.1 - 24.03.2016 - Joona Karusalmi - testitapaus luotu

### Testin kuvaus

Testataan, että PetCapsule-tietokantaan voidaan tehdä tunnukset.

### Testin tavoite

Tavoitteena on luoda asiakastunnukset.

### Linkit

  * Vaatimus: [VAT0001](https://github.com/Randray/Pet_capsule/wiki#tunnistetut-toiminnnalliset-vaatimukset)
  * Käyttötapaus: [Tunnusten luominen](https://github.com/Randray/Pet_capsule/wiki/JK-Use-Case-2-Tunnusten-luominen)
  * Ominaisuus: [Tietokantaan yhdistäminen](https://github.com/Randray/Pet_capsule/wiki/JK-Tietokantaan-yhdist%C3%A4minen-%28Ominaisuus%29)

### Alkutilanne (Pre-state): 

Yhteys palveluun kunnossa

### Testiaskeleet (Test Steps)

| Testiaskel | Odotettu tulos |
|:-----:|:-----:|
| Luodaan tunnukset | Tunnusten luonti onnistuu |
| Kirjaudutaan luoduille tunnuksille | Kirjautuminen onnistuu |

### Huomioitava testin aikana

 * *Huomioi:* Kirjautumisen tulee onnistua tunnusten luonnin jälkeen

### Testin lopputilanne (End-State)

 - Tunnusten luonti onnistui
 - Kirjautuminen onnistui

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Tunnusten luonti onnistui ja kirjautuminen onnistui
FAIL Kirjaantumiseen kului aikaa  > 3 sekuntia