# Context

Context in JavaScript is gerelateerd aan objecten en methods. Het verwijst naar het object waarbij een functie hoort. Het woord 'this' wordt gebruikt voor het object waar de functie bij hoort. 

Bijvoorbeeld bij een functie, 'this.carName' wordt dan verwezen naar de eigenschap 'carName' dat hoort dus bij het object waar de functie bij hoort.

Voorbeeld:
```javascript
var auto = {
 kleur: "wit",
 functie: function() {
 console.log(this.kleur)
 }
}

auto.functie();
```

Hierboven bij het voorbeeldje, This verwijst dus naar het object waar het functie bij hoort.


## Call methode

Als je een functie wilt aanroepen, en je wilt deze functie een specifiek object meegeven om 'this' toe te wijzen kun je dit doen met een call.

```javascript
var sayName = () ={
 console.log(‘My name is ’ + this.name);
});
var Muhammet = {
name: ‘Muhammet’, 
age: 22
};
```

Als we de call de opdracht geven om sayName functie uit te voeren wordt dat zo gedaan in de onderstaande voorbeeld:

```javascript
sayName.call(Muhammet);
```

## Apply methode

De apply methode lijkt op de call methode maar het verschil is dat je met de apply methode ook verzameling van argumenten kunt doorgeven. Bij apply gebruik je dus argumenten in die je in een array stopt. Hieronder een voorbeeld wordt lang1, lang2, lang3 vervangen met eigenschappen uit de array:

```javascript
var sayName = function(lang1, lang2, lang3) {
 console.log(‘I know ’ + lang1 + ‘ , ’+  lang2 + ‘ and  ’+ lang3‘.’);
};
var languages = [‘JavaScript’, ‘Ruby’, ‘Python’]
sayName.apply(languages)
```
In de console staat nu 'I know Javascript, Ruby and Phython'.

## Bronnen: 
* Cunningham, L. (2020, 12 november). Understanding Context in JS - The Startup. Medium. https://medium.com/swlh/understanding-context-in-js-eceb5ef1fa75
* this - JavaScript | MDN. (2021, 5 mei). MDN. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this
* What is the difference between scope and context in JavaScript. (2021, 10 februari). Kevin Chisholm - Blog. https://blog.kevinchisholm.com/javascript/difference-between-scope-and-context/#:%7E:text=Context%20is%20related%20to%20objects,to%20which%20a%20function%20belongs.


