## Wat zijn closures?

Een closure is een combinatie van functies die aan elkaar gekoppeld zijn. De functies verwijzen naar de omgeving er omheen. Dat houdt in dat een closure je de toegang geeft voor een functie binnen een andere scope. 

Bij veel programmeer talen is niet niet mogelijk maar binnen JavaScript is dit dankzij met closures wel mogelijk. Bij elke functie in JavaScript worden closures gemaakt. Bij de andere programmeer talen is het dus niet mogelijk om variabels buiten de functie, in de functie zelf te gebruiken.

Voorbeeld:
```javascript
var auto = "Mercedes";

function autoDisplayen() {
	console.log(auto);
};

autoDisplayen();
```
Hierboven komt dan in de console "Mercedes" te staan.

Ander voorbeeld:
```javascript

var auto = "Mercedes";

function autoDisplayen() {
	console.log(auto);
};

auto = "Volkswagen";

autoDisplayen();
```


Hierboven een ander voorbeeld, de closures zorgt ervoor dat de laatste variabele auto in de functie laat zien, dus het houdt de variabele auto = "Volkswagen". aan en in de console staat dus "Volkswagen".



### Bronnen:
* Closures - JavaScript | MDN. (2021, 27 april). Developer.Mozilla.Org. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures
* bron