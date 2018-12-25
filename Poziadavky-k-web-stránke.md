# Požiadavky na web-stránku
## Dostupné aktivity na web-stránke
1. Prihlásenie a registrácia užívateľa
2. rozdiel medzi prihláseným a neprihláseným používateľom bude, že prihlásený používateľ bude môcť pridávať recepty a editovať svoje vlastné recepty. Neprihlásený používateľ bude môcť len prezerať stránku s obmedzenou funkcionalitou na nej.
3. Prihlásený používateľ má možnosť uchovávať si vlastnú chladničku(súbor ingrediencií) a zisťovať aké recepty môže navariť z daných ingrediencií. K ingredienciám musí zadávať aj množstvá aby sa dalo zistiť aké jedlá môže navariť. 
4. Recepty sa pre prihláseného používateľa dajú zisťovať nasledovnými spôsobmi:

  4.1. Recept sa vyhľadáva podľa názvu.

  4.2. Recept sa vyhľadáva podľa ingrediencií v používateľovej chladničke.

  4.3. Recept sa vyhľadáva podľa suroviny.

5. Nepríhlásený používateľ môže zisťovať recepty len podľa bodov 4.1. a 4.3.
6. Pridávanie receptov bude možné viacerými typmi.

  6.1. Pridávanie receptu s jedným IngredientList a jedným postupom.

  6.2. Pridávanie receptu s viacerými IngredientList-ami ktoré budú mať zmysluplné rozdelenie, napr. IL na omáčky, IL na 
       hlavné jedlo a IL na prílohu. Ku každej tejto sekcii bude existovať samotný postup a globálny postup na zmiešanie 
       dokopy a dotvorenie hlavného jedla. Ku každému receptu bude aj popiska o množstve porcií pre dané množstvo. 

7. Každý recept bude mať aj autora, ktorý recept pridal.
## Databáza
* v mysql databáze by som uchovával informácie o stave surovín v domácnosti a údaje o používateľovi
* rozmýšľal som aj o uchovaní dát všetkých jedál v mysql databáze, inak povedané ingrediencie, jedla s URI a anglickým znením
* podľa všetkého nakoniec budem používať ONTOTEXT triple store, kde bude celá moja databáza.