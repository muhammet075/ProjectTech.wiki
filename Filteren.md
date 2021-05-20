## Filteren

Na dat alles opgeslagen en gedisplayd, verwijderd en gewijzigd kon worden wilde ik ook een fitler functie. Hiervoor heb ik ook research gedaan. Ik ben eruit gekomen dat dat met querys kan gefixt worden. Ik heb ervoor gekozen om een filter mogelijkheid te maken tussen de type consoles. Bijvoorbeeld PlayStation, PC, Xbox etc.

Eerst heb ik een filter popup gemaakt met HTML/CSS, met een formulier erin met 1 veld voor de console. In de input field select heb ik alle console mogelijkheden gezet waar de gebruikers zich bij aanmelden. Ik maakte een filter variabel van `req.body.consolefilter` en met dat maakte ik querys om te sturen naar mongo en te zoeken in de database. Eerst maakte ik een lege query voor dat als de optie 'Alles' is aangevingt, dus dan moet je alle records krijgen. Dat stopte ik in de if statement. Bij de else statement heb ik die filter variabel in de query gezet, dus dan wordt in de database alleen op die soort console gezocht. Als het gevonden is heb ik met `.lean`, de querry omgezet in objecten om het te displayen. Daarna heb ik die gegevens met `res.render` gestuurd naar de dashboard pagina.

Voorbeeld:
```javascript
const consoleFilter = req.body.consolefilter
  let query = {
       //leeg 
  }

if (consoleFilter === "Alle") {
    query = {
       //leeg
     }
  } else {
      query = {
      console: consoleFilter
  }
}

const gebruikers = await gebruiker.find(query).lean()

res.render("zoeken", {
    gebruikersLijst: gebruikers,
    consoleFilter
})
```



## Bronnen: 
* Query Documents — MongoDB Manual. (z.d.). MongoDB. https://docs.mongodb.com/manual/tutorial/query-documents/
* Mongoose v5.12.10: Mongoose Tutorials: Faster Mongoose Queries With Lean. (z.d.). Mongoose. https://mongoosejs.com/docs/tutorials/lean.html
* Couto, J. R. (2020, 21 oktober). How to Find & Filter MongoDB Array Elements Using $elemMatch. Studio 3T. https://studio3t.com/knowledge-base/articles/filter-elements-from-mongodb-arrays/