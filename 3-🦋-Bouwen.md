
# JavaScript Introductie
Na het verkennen van HTML en CSS, alhoewel er nog veel te leren valt, maak ik nu kennis met de basisprincipe JavaScript. Hierbij ga ik ontdekken hoe JavaScript de functionaliteit van een website kan verbeteren en interactie met de gebruiker mogelijk maakt. Tijdens deze sprint is het belangrijk om deze 3 termen te kennen: `Queryselectors`, `Classlist` & `AddEventListener`. Hierbij hebben we een aantal bronnen gekregen om kennis op te doen. Ik heb gekozen om de video te bekijken van CSS-Tricks, want zo kan ik het beter begrijpen. Hieronder staan mijn aantekeningen van de video en uiteindelijk de opgedane kennis toe te passen in mijn eigen project. 

### Aantekeningen

`var` is een variabele die gebruikt kan worden in JS document. je kan ook `const` of `let` gebruiken. Zo ziet het eruit: 
``` JavaScript
 var button; 
```

Deze variabele kan een waarde/ naam krijgen of gerefereerd worden naar een HTML element, class of ID. Om deze referentie te maken, gebruik je de `document.querySelector`

Uiteindelijk krijg je dan:

``` JavaScript
var button = document.querySelector("button");

```

Om te controleren of de variabele goed is gerefereerd, kan je gebruik maken van 
``` JavaScript

console.log()

```

In de video werd er uitgelegd dat als er in de HTML geen class wordt aangegeven, maar wel in de CSS, dit in JavaScript toegevoegd kan worden door:
`classList.add'

Hier is het voorbeeld dat werd gegeven:


**HTML**
``` HTML
<div> 
  I'm an element
</div>

```

**CSS**

``` CSS
div {
border: 2px solid gray;
padding: 2rem;
margin: 1rem;
}

div.yay {
background: pink;
}

```

**JS**

``` JavaScript

element.classList.add("yay");

```

Om een functie aan deze button te geven, zoals een 'click' functie, zorgt ervoor dat een bepaalde element een actie uitvoert. Dit doe je met `addEventListener`. 

Dan krijg je dit:

``` JavaScript

button.addEventListener("click", function() {
element.classList.toggle("yay");
});

```


# Bouwfase
 