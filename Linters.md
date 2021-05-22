# Wat zijn Linters?
Met Linters kan je de kwaliteit van de code verbeteren. Linters zoals JSLint of JSHint kunnen potentiële bugs detecteren, evenals code die moeilijk te onderhouden is. Omdat linters geautomatiseerde tools zijn, is er geen handmatig werk nodig als ze eenmaal zijn ingesteld. Hierdoor is het makkelijk te gebruiken.

# Voordelen van Linters
Linters kunnen dus de kwaliteit van je code verbeteren. Je hebt nu waarschijnlijk al een beeld van wat Linters kunnen doen. Maar wat zijn in meer praktische termen de voordelen die dit type tool kan bieden? Hier zijn een paar:

* Minder fouten bij het schrijven van code
* Leesbare, onderhoudbare en meer consistente code
* Minder discussies over codestijl en esthetische keuzes tijdens codebeoordelingen
* Objectieve meting van codekwaliteit
* Veiligere en performantere code

Voorbeeld van een Linter:<br/>
![ESlint](https://i.stack.imgur.com/34Jc6.png)<br/>
Bron: https://i.stack.imgur.com/34Jc6.png<br/>

Onder het woord 'components' staat er een rode lijn. Als je daar overheen gaat met je muis, dan komt er een tekst vakje van ESLint. Daar staat dan in waarom er een lijn onder staat. In dit geval kan niks worden geïmporteerd uit de components map.<br/>


## Mijn Feature
Tegen het einde aan van mijn A1, heb ik geen Linters gebruikt. Ik heb me er niet in verdiept en ik vond het wel 'goed' zo. De laatste week had ik wel ESLint geïnstalleerd. ESLint support ook ES6. ESLint zorgt ook ervoor dat je weet wat je fouten zijn en geeft je aan hoe je dit het beste kan oplossen. In de .eslintrc bestand kan je rules aanmaken en daarmee kan je aangeven waar ESlint wel en niet op moet gaan letten en je waarschuwen met feedback. 

### ESLint installeren

Installeer ESLint:<br/>
```
npm install eslint --save-dev
```
<br/>

Maak een configuratie bestand aan:<br/>

```
./node_modules/.bin/eslint --init
```
<br/>

Start ESLint zo op:<br/>
```
./node_modules/.bin/eslint jouwbestand.js
```
<br/>


## Bronnen: 
* Getting Started with ESLint. (z.d.). ESLint - Pluggable JavaScript Linter. https://eslint.org/docs/user-guide/getting-started
* Zeunert, M. (2015, 3 november). What are JavaScript linters? JavaScript Code Readability. https://www.codereadability.com/what-are-javascript-linters/
* T. (2020, 23 september). What Is a Linter? Here’s a Definition and Quick-Start Guide. AI-Driven E2E Automation with Code-like Flexibility for Your Most Resilient Tests. https://www.testim.io/blog/what-is-a-linter-heres-a-definition-and-quick-start-guide/
* npm: eslint. (2021, 22 mei). Npm. https://www.npmjs.com/package/eslint