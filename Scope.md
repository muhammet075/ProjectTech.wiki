# Wat is een Scope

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


***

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

