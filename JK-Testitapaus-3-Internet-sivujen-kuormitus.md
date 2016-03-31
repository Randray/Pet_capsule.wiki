### Testitapaus ID  : TCID0004

  * Testitapauksen suunnittelija: Joona Karusalmi
  * Testitapauksen hyväksyjä: PetCapsule Oy Narsuman
  * Luontipvm : 31.03.2016

### Päivityshistoria

* versio 0.1 - 31.03.2016 - Joona Karusalmi - testitapaus luotu

### Testin kuvaus

Tarkistetaan, että PetCapsule-nettisivuille voi kirjautua kuormituksen ollessa alle 80%

### Testin tavoite

Testataan, että palveluun voidaan kirjautua, kun kuormitus on alle 80%. Yli 80% tapauksessa käyttäjä ohjataan odottamaan hieman, että palvelu on vähemmän tukossa.

### Linkit

  * Vaatimus: [REQID10202]() Asiakkaan kirjautumispyyntö palveluun saa kestää normaalisti korkeintaan (3) sekuntia   
  * Käyttötapaus: [UC12345]()
  * Ominaisuus: [XXXXX]()

### Alkutilanne (Pre-state): 

esim: Palvelu saavutettavissa, Kuormitusgeneraattori asennettu, kirjautumistunnus luotu, ajanmittaus mahdollista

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