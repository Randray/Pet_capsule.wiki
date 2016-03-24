### Testitapaus ID  : TCID0002

  * Testitapauksen suunnittelija: Joona Karusalmi
  * Testitapauksen hyväksyjä: PetCapsule (Narsuman)
  * Luontipvm : 24.03.2016

### Päivityshistoria

* versio 1.1 - 22.03.2016 - Tarhytti - pohjaan tehty kosmeettisia muutoksia
* versio 1.0 - 24.12.2015 - Tarhytti - testitapaus hyväksytty
* versio 0.1 - 26.06.2015 - Narsuman - testitapaus luotu

### Testin kuvaus

esim: Tarkista että kirjautumiseen kuluva aika ei ylitä 3 sekunnin rajaa alle palvelun ollessa kuormitettu alle 80 % 

### Testin tavoite

Testin tavoitteena on testata ruoanjako-ominaisuuden toimivuus ja löytää mahdolliset virheet.

### Linkit

  * Vaatimus: [REQID10202]()
  * Käyttötapaus: [Etäruokinta](https://github.com/Randray/Pet_capsule/wiki/JK-Use-Case-4-Et%C3%A4ruokinta)
  * Ominaisuus: [Ruoanjakaja](https://github.com/Randray/Pet_capsule/wiki/JK-Ruoanjakaja-%28Ominaisuus%29)

### Alkutilanne (Pre-state): 

PetCapsule asennettu, tunnukset luotu, kirjauduttu, yhteys PetCapsuleen luotu

### Testiaskeleet (Test Steps)

Testaa ruoanjakajan eri toiminnot: ajastettu ruokinta, välitön ruokinta, "Säiliö tyhjä" -valon toiminta
1. Aseta ruokinta-ajat.
2. Valvo ruoanjakajan toimintaa
3. Kokeile eri ajoilla
4. Paina "Ruoki"-nappia PetCapsule-sovelluksessa
5. Valvo ruoanjakajan toimintaa
6. Testaa "Säiliö tyhjä" -merkkivalon toiminta painamalla ruokintanappia, kun ruokasäiliö on tyhjä.
7. Testaa merkkivalon toiminta ajastetulla ruokinnalla.

### Huomioitava testin aikana

 * *Huomioi:* 

### Testin lopputilanne (End-State)

- Ruoanjakaja toimi odotusten mukaisesti
- Ruoanjakaja asetti ruoan tarjolle asetettujen ruokinta-aikojen mukaisesti
- Merkkivalo toimi oikein

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Ruoanjakaja toimi
FAIL Ruoanjakaja ei toiminut