# Wat is Hoisting?

JavaScript Declarations are Hoisted  - W3Schools, dat betekent dat in JavaScript functies en variabels hoisted zijn. Dat betekent dat declaraties naar het begin van een scope verplaatst worden. Bijvoorbeeld als je een variabel of functie wilt aanroepen wat nog niet gedeclareerd is dan werkt dat niet. 

Dat houdt in dat in JavaScript functies en variabels hoisted zijn. Hoisting is een gedrag waarbij declaraties naar het begin gaan van een scope. Hoisting zorgt ervoor hoe en wanner je functies of variabels kan aanroepen en hoe het gedeclareerd moeten worden. 

Als je normaal programmeert, dan declareer je een variabel eerst om deze bijvoorbeeld in een functie te gebruiken. Met hoisting kan dit dus ook andersom. Dit context is dus een global scope. 

Twee voorbeelden met de zelfde uitkomst:

```javascript
function mijnFunctie(){
   var bericht = "Hoi";
   console.log(bericht);
};

mijnFunctie();
//in de console staat "Hoi"

```

```javascript
mijnFunctie();

function mijnFunctie(){
   var bericht = "Hoi";
   console.log(bericht);
};

//in de console staat nu "Hoi"
```

## Ander voorbeeld:
```javascript

console.log(naam); // undefined
var naam = "Muhammet";

```
Het voorbeeld hierboven werkt niet. Omdat het van volgorde wordt uitgevoerd.



## Bronnen:
* JavaScript Hoisting. (z.d.). W3Schools. https://www.w3schools.com/js/js_hoisting.asp
* Wakio, M. (2021, 25 april). Understanding Hoisting in JavaScript. DigitalOcean. https://www.digitalocean.com/community/tutorials/understanding-hoisting-in-javascript
