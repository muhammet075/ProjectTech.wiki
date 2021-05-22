# Coding Standards

Hoe schrijf je nette code? Waar moet je op letten om nette code te schrijven? Op een blog van Alex Devero heb ik onderzoek gedaan hoe je het beste nette code kan schrijven. 

1. Make code readable for people.<br/>
Maak de code leesbaar voor andere mensen. Dit kan je doen door whitespaces, spaties te gebruiken.
<br/>

2. Use meaningful names for variables, functions and methods.<br/>
Geef variabelen, functies en methodes een geschikte en passende naam. Bijvoorbeeld:
```javascript
const voorNaam = "Muhammet";
const achterNaam = "Komur";
```
<br/>

3. Let one function or method perform only one task.<br/>
Laat functies en methodes maar 1 taak hebben. Bijvoorbeeld:
```javascript
// Voorbeeld 1: aftrekken
function aftrekken(x, y) {
    return x - y;
};

// Voorbeeld 2: vermenigvuldiging
function vermenigvuldiging(x, y) {
    return x * y;
};
```
<br/>

4. Use comments for clarification.<br/>
Voeg commentaar toe aan je code, hierdoor begrijpen mensen het makkelijker. Bijvoorbeeld:
```javascript
//Als er geklikt wordt op de knop, dan wordt showData uitgevoerd
button.addEventListener("click", showData);
```
<br/>

5. Be consistent.<br/>
Blijf consistent. Als je specifieke codes of stijlen leuk vindt, moet je er ook aan houden en deze overal gebruiken. Bijvoorbeeld gebruik je ';'? Gebruik deze overal. Gebruik je camelCasing? Gebruik dan dit overal.
<br/>

6. Review your code regularly.<br/>
Als je klaar bent met je schone, nette code dan moet je ervoor zorgen dat het zo schoon en net blijft. Schone en nette code vereist onderhoud. Als je iets schrijft, moet je het regelmatig herzien, opschonen en proberen het te verbeteren. als we onze oude code niet herzien en bijwerken, zal deze snel verouderd raken, waardoor het weer slordig gaat staan.
<br/>

## Tips van mij zelf:
* Gebruik 1 taal voor je variabelen, Engels of Nederlands.
* Gebruik '' of "".
* Gebruik overal ; of gebruik het niet.
* Let op de spaties, witregels, enters enz.
* Gebruik camelCasing, dat leest makkelijker vooral als je meerdere woorden hebt in een functie.
* Gebruik een code cleaner, bijvoorbeeld voor HTML: https://html-cleaner.com/js/

## Bronnen:
* Devero, A. (2017, 28 november). 6 Simple Tips on How to Start Writing Clean Code. Alex Devero Blog. https://blog.alexdevero.com/6-simple-tips-writing-clean-code/
* JavaScript Cleaner - Free Online JS Beautifyer. (z.d.). HTML, CSS, JavaScript Cleaner. https://html-cleaner.com/js/


