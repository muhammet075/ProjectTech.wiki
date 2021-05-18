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

Voorbeeld veranderd:
```javascript

var auto = "Mercedes";

function autoDisplayen() {
   console.log(auto);
};

auto = "Volkswagen";

autoDisplayen();
```


Hierboven een ander voorbeeld, de closures zorgt ervoor dat de laatste variabele auto in de functie laat zien, dus het houdt de variabele auto = "Volkswagen". aan en in de console staat dus "Volkswagen".


***


Ander voorbeeld:
```javascript
// Code van https://developer.mozilla.org/
function makeAdder(x) {
  return function(y) {
    return x + y;
  };
}

var add5 = makeAdder(5);
var add10 = makeAdder(10);

console.log(add5(2));  // 7
console.log(add10(2)); // 12
```
Hierboven is er een functie makeAdder met een argument x wat doorgegeven wordt. Het geeft dus een nieuwe functie terug. De functie die het terug geeft met de argumeny y, laat dus de som zien van x en de y.

Alles uit de functie kan dus gebruikt worden in de zelfde functie, dat houdt in dat bijvoorbeeld variabels uit de functie zelf in de functie gebruikt kan worden. Het heeft dus toegang tot alles eigenlijk.


### Bronnen:
* Closures - JavaScript | MDN. (2021, 27 april). Developer.Mozilla.Org. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures
* JavaScript Function Closures. (z.d.). W3Schools. https://www.w3schools.com/js/js_function_closures.asp