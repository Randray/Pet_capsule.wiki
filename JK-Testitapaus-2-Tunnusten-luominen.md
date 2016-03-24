### Testitapaus ID  : TCID0003

  * Testitapauksen suunnittelija: Joona Karusalmi
  * Testitapauksen hyväksyjä: PetCapsule (Narsuman)
  * Luontipvm : 24.03.2016

### Päivityshistoria

* versio 1.1 - 22.03.2016 - Tarhytti - pohjaan tehty kosmeettisia muutoksia
* versio 1.0 - 24.12.2015 - Tarhytti - testitapaus hyväksytty
* versio 0.1 - 26.06.2015 - Narsuman - testitapaus luotu

### Testin kuvaus

Testataan, että PetCapsule-tietokantaan voidaan yhdistää, tehdä tunnukset ja luoda tietoa.

### Testin tavoite

Tavoitteena on luoda asiakastunnukset ja luoda niiden kautta tietoa lemmikistä.

### Linkit

  * Vaatimus: [REQID10202]()
  * Käyttötapaus: [Tunnusten luominen](https://github.com/Randray/Pet_capsule/wiki/JK-Use-Case-2-Tunnusten-luominen)
  * Ominaisuus: [Tietokantaan yhdistäminen](https://github.com/Randray/Pet_capsule/wiki/JK-Tietokantaan-yhdist%C3%A4minen-%28Ominaisuus%29)

### Alkutilanne (Pre-state): 

Palvelu saavutettavissa, Kuormitusgeneraattori asennettu, kirjautumistunnus luotu, ajanmittaus mahdollista

### Testiaskeleet (Test Steps)

esim
Toista seuraavat testiaskeleet palvelun kuormitusasteilla 30%, 50% ja 80%
 1. Aseta palvelun kuormitus
 2. Mittaa kirjaantumiseen kuluva aika
 3. Kirjaudu ulos palvelusta

### Huomioitava testin aikana

esim
 * *Huomioi:* esim. Kirjautumisen aikana näyttö ei välky
 * *Huomioi:* esim. Lokalisaatio ja kellon aika ovat samat kuin käyttäjän aiemin valitsemat.
 * *Huomioi:* esim. Tervetuloviesti ilmestyy välittömästi (alle 1s)

### Testin lopputilanne (End-State)

esim.
 - Jokainen kirjaantuminen onnistui

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Kirjaantumiseen kului aikaa =< 3 sekuntia
FAIL Kirjaantumiseen kului aikaa  > 3 sekuntia