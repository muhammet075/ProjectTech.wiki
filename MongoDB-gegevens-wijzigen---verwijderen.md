Na dat ik gegevens had opgeslagen en gedisplayd had wilde ik ervoor zorgen dat gebruikers de hun eigen gegevens kunnen wijzigen en verwijderen. Omdat ik dus geen login en registeer systeem had gemaakt liep ik een beetje vast op dit gebied. Hoe moet ik dit oplossen?

Daarna kwam ik met het idee dat als je je gegevens wilt wijzigen of verwijderen dat je eerst je e-mail moet invullen in het formulier om bij de juiste record te komen in de database wat verwijderd of gewijzigd gaat worden. Ik heb hier onderzoek naar gedaan.

## Wijzigen

Bij de dashboard pagina had ik rechtsboven in een wijzig en verwijder icoontje gemaakt. Als je daar op klikt opent er een popup met een formulier om te wijzigen en verwijderen. Bij de verwijder formulier is er alleen 1 veld met e-mail. Op de documentatie website van MongoDB heb ik een methode gevonden hoe je bij de juiste records komt. Met de methode `findOne` kan je bij de juiste records komen van de record die je mee geeft. Bijvoorbeeld email. Je pakt de email op die de gebruiker bij de formulier invult, zoals: `req.body.wijzigemail`. Daarna maak je van de gegevens wat gewijzigd gaat worden een nieuwe variable, waar de gegevens opgehaald worden. Daarna gebruik je de commando `.overwrite` om de records te wijzigen. Daarna met `.save` wordt het opgeslagen in de database. Ik heb de email property ook `unique: true` gegeven zodat de emails uniek zijn en niet meerdere mensen met de zelfde emails kunnen aanmelden, dat kan errors veroorzaken of dat meerdere profielen tegelijk worden veranderd wat niet de bedoeling is.

Voorbeeld:
```javascript

app.post("/wijzigen"), async (req, res) => {
  try {
    const doc = await gebruiker.findOne({ email: req.body.wijzigemail });
      doc.overwrite({     
        naam: req.body.wijzignaam,
        leeftijd: req.body.wijzigleeftijd,
        email: req.body.wijzigemail
      });

    //de updates worden opgeslagen
    await doc.save();
    res.redirect("/zoeken");

  //bij een error wordt de gebruiker doorverwezen naar de error pagina
  } catch(err) {
     console.log(err);
     res.redirect("/error");
  }
})
```

## Verwijderen

Dit proces lijkt veel op het wijzigen proces, hier heb ik ook een formulier gemaakt maar met 1 veld, de e-mail veld. Met `.deleteMany` worden alle records verwijderd van de gebruiker. Ik stuur de email op met `email: req.body.verwijderemail` en dan wordt de e-mail gezocht en wordt alle records met `.deleteMany` verwijderd.


## Bronnen:
* db.collection.findOne() — MongoDB Manual. (z.d.). MongoDB. https://docs.mongodb.com/manual/reference/method/db.collection.findOne/
* Mongoose v5.12.10: Documents. (z.d.). Mongoose. https://mongoosejs.com/docs/documents.html#overwriting