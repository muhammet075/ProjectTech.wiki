# Wat is een Scope?

Een scope beheert de beschikbaarheid van een variabel. Een scope verwijst naar de huidige context van een code.

In JavaScript zijn er twee verschillende scopes:

* Local Scope
* Global Scope


## Local Scope
Variabelen in een local scope zijn dus alleen toegankelijk binnen in de functie.

Voorbeeld:
```javascript
// de code hier kan niet de variabel autoNaam gebruiken

function mijnFunctie() {

  var autoNaam = "Mercedes";

  // de code hier kan wel de variabel autoNaam gebruiken 
};

```


## Global Scope

Variabelen in een global scope zijn overal toegankelijk, omdat het opgeslagen is over de hele document (root) dus is het overal te gebruiken. 

Voorbeeld:
```javascript
 var autoNaam = "Mercedes";
// de code hier kan de variabel autoNaam gebruiken

function mijnFunctie() {
  // de code hier kan ook de variabel autoNaam gebruiken 
};

```

Nog een voorbeeld:
```javascript
var voetbalTeam = "Ajax";

    function veranderTeam() {
            voetbalTeam = "Galatasaray";
        };

    function teamDisplay() {
            console.log(voetbalTeam);
        };

    console.log(voetbalTeam); // Laat Ajax zien in de console
    
    veranderTeam(); // Team naam wordt veranderd
    teamDisplay(); // Laat Galatasaray zien in de console

```


## Bronnen:
* JavaScript Scope. (z.d.-b). W3Schools. https://www.w3schools.com/js/js_scope.asp
* Ahmed, H. (2019, 8 juli). Understanding Scope in JavaScript. Scotch. https://scotch.io/tutorials/understanding-scope-in-javascript
