# <%= EJS %> - https://ejs.co/

Voor de app heb ik de templating engine EJS (Embedded JavaScipt Templating) gebruikt. EJS is een makkelijke templating engine, want je definieert HTML in de EJS syntaxis, bijvoorbeeld <%= EJS %>.

Bijvoorbeeld, je hebt een array, en je wilt de gegevens van uit de array met HTML laten weergeven. Je stuurt de gegevens van de array mee met de express en met EJS kan het dan laten zien met HTML. Bijvoorbeeld de array heet autos, en in de array zit een object genaamd mercedes.

Je stuurt de array genaamd autos met express mee naar de pagina waar je het wilt laten zien, en op de pagina in de HTML zet je dan bijvoorbeeld <%= autos.mercedes %>. Dan verschijnt er 'Mercedes' op de pagina.

# Installatie en gebruik

1. Download EJS
```
  npm install ejs
```

2. Gebruik EJS
```
app.set("view engine", "ejs");
```



