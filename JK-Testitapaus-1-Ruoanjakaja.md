### Testitapaus ID  : TCID0002

  * Testitapauksen suunnittelija: Joona Karusalmi
  * Testitapauksen hyväksyjä: PetCapsule (Narsuman)
  * Luontipvm : 24.03.2016

### Päivityshistoria

* versio 0.2 - 31.03.2016 - Joona Karusalmi - testitapauksen täydennöksiä
* versio 0.1 - 24.03.2016 - Joona Karusalmi - testitapaus luotu

### Testin kuvaus

Testataan PetCapsulen ruoanjakolaitetta.

### Testin tavoite

Testin tavoitteena on testata ruoanjako-ominaisuuden toimivuus ja löytää mahdolliset virheet.

### Linkit

  * Vaatimus: [YVA0006](https://github.com/Randray/Pet_capsule/wiki#yleiset-vaatimukset)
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
6. Toista 5-10 kertaa
7. Testaa "Säiliö tyhjä" -merkkivalon toiminta painamalla ruokintanappia, kun ruokasäiliö on tyhjä.
8. Testaa merkkivalon toiminta ajastetulla ruokinnalla.

### Testin lopputilanne (End-State)

- Ruoanjakaja toimi odotusten mukaisesti
- Ruoanjakaja asetti ruoan tarjolle asetettujen ruokinta-aikojen mukaisesti
- Merkkivalo toimi oikein

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Ruoanjakaja toimi