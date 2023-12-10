
# JavaScript Introductie
Na het verkennen van HTML en CSS, alhoewel er nog veel te leren valt, maak ik nu kennis met de basisprincipe JavaScript. Hierbij ga ik ontdekken hoe JavaScript de functionaliteit van een website kan verbeteren en interactie met de gebruiker mogelijk maakt. Tijdens deze sprint is het belangrijk om deze 3 termen te kennen: `Queryselectors`, `Classlist` & `AddEventListener`. Hieronder staat hoe ik dit heb aangepakt om het te begrijpen en uiteindelijk toe te passen in mijn eigen project. 

### Uitleg

`QuerySelector`: Hiermee kan je HTML elementen selecteren op basis van classes, ID en andere attributen. Dit doe je door: 
```JavaScript
const element = document.querySelector('.voorbeeld');
```



`Classlist`: Hiermee kan je classes toevoegen, verwijderen, wijzigen of controleren dat het nog aanwezig is. Voorbeeld:

```JavaScript

element.classList.add('nieuweKlasse');

element.classList.remove('oudeKlasse');

if (element.classList.contains('specifiekeKlasse')) {

}
```



`AddEventListener`: Een bepaalde functie te geven wanneer er een gebeurtenis plaatsvindt op het HTML-element.

``` JavaScript
button.addEventListener('click', function() {
    console.log('De knop is geklikt!');
});

```

# Bouwfase
 