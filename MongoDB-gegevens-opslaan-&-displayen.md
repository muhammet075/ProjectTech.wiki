Ik heb research gedaan hoe ik gegevens uit mijn HTML formulier in mijn mongo database kan opslaan. Na dat ik mijn database gekoppeld had en variabelen in de .env bestand had gemaakt was ik bezig met een aanmeld formulier te maken. Maar ik wist niet precies hoe ik die gegevens vanuit dat formulier kon opslaan in de database. Dus ben ik op onderzoek gegaan.

## Opslaan

Eerst had ik een schema nodig voor de formulier. Op de website Mongoosejs.com heb ik de documentatie gevolgd en gelezen. Ik had een schema gemaakt met de records en de datatypes had ik gedefinieerd. Bijvoorbeeld bij naam is de type een string. Voor elke veld in mijn formulier had ik dus verwerkt in de schema.

Voorbeeld:
```javascript
const gebruikerSchema = new mongoose.Schema({
    naam: {
      type: String,
    },
    leeftijd: {
      type: Number,
    },
    telefoon: {
      type: Number,
    }
});
```

Na dat ik de schema had gemaakt, had ik een nieuwe variabel gemaakt waar die schema in de database en dan in welke tabel het gaat komen. Vervolgens moest ik bij de route van mijn aanmeld pagina de velden definiëren. Bijvoorbeeld, `naam: req.body.naam` dan krijg je de naam die je hebt ingevuld bij de formulier als je op de submit knop klikt. Na dat ik alle velden had gedefinieerd en als de aanmelding opgeslagen wordt, heb ik een if else statement geschreven. Als er een error tevoorschijn kwam, dan ging ik de error console loggen en met de `res.redirect` methode verwees ik de gebruiker naar de error pagina. Bij else werd de gebruiker naar de dashboard pagina verwezen.

Nu het opgeslagen werd, moest ik laten displayen bij de dashboard pagina. Ik heb ook EJS gebruikt daarvoor. De dashboard pagina met url '/zoeken/ geef ik de gebruikerslijst (de schema) mee met de variabel gebruiker. Vervolgens met een methode gebruiker.find worden alle gebruikers in de database tabel gebruikers gevonden en wordt het naar die route gestuurd.

Voorbeeld:
```javascript
app.get("/zoeken", (req, res) => {
  gebruiker.find({}, function(err, gebruikers) {
      res.render("zoeken", {
          gebruikersLijst: gebruikers
      })
  })
})
```

## Displayen

Vervolgens met EJS, heb ik met een forEach alle gebruikers uit de tabel gebruiker gehaald en gedsiplayd in vorm van een card. Tussen de foreach heb ik met HTML een card gemaakt, en in de card komt dan de naam enz. in te staan. Ook heb ik onderzoek gedaan hoe ik dus met EJS de gegevens kan displayen.

Voorbeeld:
```javascript
<%gebruikersLijst.forEach(gebruiker => {%>
   <div class="card">
       <h2><%= gebruiker.naam %></h2>
       <p><%= gebruiker.leeftijd %></p>
   </div>
<%})%>
```

 
## Bronnen:
* Mongoose v5.12.10: Schemas. (z.d.). Mongoose. https://mongoosejs.com/docs/guide.html
* Array.prototype.forEach() - JavaScript | MDN. (2021, 5 mei). MDN. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/forEach
* Sev, C. (2021, 11 mei). How To Use EJS to Template Your Node Application. DigitalOcean. https://www.digitalocean.com/community/tutorials/how-to-use-ejs-to-template-your-node-application