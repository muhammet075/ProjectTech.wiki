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

