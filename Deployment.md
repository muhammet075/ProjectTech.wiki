
# Wat is deployment

Mijn feature is klaar, alleen het werkt lokaal dus op mijn eigen laptop. Ik wil dat andere mensen ook mijn werk kunnen zien. Hierdoor moet ik mijn NodeJS server deployen. Dat betekent dat ik mijn systeempje openbaar moet gaan laten krijgen zodat ook andere mensen erop kunnen. Met een Cloud Application Platform zoals Heroku kan je je lokale servers laten draaien op een cloud omgeving waardoor iedereen er bij kan.


# Deployment

Na dat ik klaar was met mijn feature, heb ik het gedeployed op Heroku. Ik vind Heroku makkelijker dan Digital Ocean om mijn feature daar op te laten zetten en draaien. 

[Mijn feature op Heroku](https://gamebuddy-projecttech.herokuapp.com/)

Op de website van Heroku had ik een account aangemaakt en vervolgens een nieuwe app gemaakt. Ik had regio Europa gekozen en de app heb ik gamebuddy genoemd. Vervolgens heb ik Github gekozen als deployment method, en dat ging vrij makkelijk. Ik moest inloggen met mijn Github account en alles werd automatisch gedeployed.

Daarna moest ik in de Config Vars, variabelen aanmaken die ik in mijn .env bestand heb zitten. Daarna heb ik een Procfile bestand aangemaakt en gepusht naar mijn Github Repository. Ik heb op Heroku ook ingesteld dat als ik iets push, dat het automatisch ook op Heroku wordt gepust. In de Procfile bestand bevindt zich de start commando van mijn feature. Ook moest ik ```process.env.PORT``` toevoegen bij de Port van mijn app zodat het opstart op Heroku.
<br/>

<img src="https://i.morioh.com/2020/04/28/51847824ff51.jpg" alt="Heroku" width="700px"/><br/>
(Bron: https://i.morioh.com/2020/04/28/51847824ff51.jpg)
<br/>

## Bronnen:
* How to Deploy Node App to Heroku from GitHub - FREE in 2021. (2021, 1 januari). [Video]. YouTube. https://www.youtube.com/watch?v=gPOa0LvIwHQ&t=782s