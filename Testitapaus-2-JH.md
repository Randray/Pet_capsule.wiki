### Testitapaus ID  : TCID003

  * Testitapauksen suunnittelija: Jyri Heinilä(Randray)
  * Testitapauksen hyväksyjä: Pet-capsule(NarsuMan)
  * Luontipvm : 24.03.2016



### Testin kuvaus

Toimiinko videopuhelun aloitaminen ja lopettaminen.

### Testin tavoite

Testin tavoitteena on tarkastella toimiinko videopuhelu.

### Linkit

  * Vaatimus [YVA0008](https://github.com/Randray/Pet_capsule/wiki#yleiset-vaatimukset)
  * Käyttötapaus: [Use case 2](https://github.com/Randray/Pet_capsule/wiki/JH-Use-Case2)
  * Käyttötapaus: [Use case 3](https://github.com/Randray/Pet_capsule/wiki/JH-Use-Case3)
  * Ominaisuus: [Videopuhelu](https://github.com/Randray/Pet_capsule/wiki/Videopuhelu-%28Ominaisuus%29)

### Alkutilanne: 
Eläin on häkissä. Pet-capsule on asennettu verkkoon. Puhelin sovellus on asennettu. 

### Testiaskeleet 

 1. Avaa videopuhelun Pet-capsule app:stä.
 2. Katsoo alkaa videopuhelu.
 3. Lopettaa videopuhelun

### Huomioitava testin aikana
* Huom: Pet-capsule sovellus ei saa kaatua videopuhelun alkaessa.
* Huom: Pet-capsule sovellus ei saa kaatua videopuhelun loppuessa.
* Huom: Pet-capsule sovellus ei saa sulkeutua videopuhelun alkaessa.
* Huom: Pet-capsule sovellus ei saa sulkeutua videopuhelun loppuessa.
* Huom: Puhelimen nettiyhteis täyttyy olla tarpeeksi nopea ettei videopuhelussa tule lagia.

### Testin lopputilanne 

Videopuhelu onnistui

### Testin "tuomio"/tulos:

* PASS Jos videopuhelun aloittaminen ja lopettaminen sujuvat moitteettoomasti
* FAIL Jos videopuhelun aloittaminen tai lopettaminen ei suju moiteettomasti