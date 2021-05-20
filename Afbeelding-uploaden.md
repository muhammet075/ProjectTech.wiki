## Afbeelding uploaden

Ik heb research gedaan hoe ik bij de profielen die de gebruikers aanmaken ook een afbeelding geupload kan worden. Op YouTube had ik een goede tutorial video gevonden waarbij de npm pakket 'multer' mee wordt gebruikt. De tutorial heb ik gevolgd en mij is het ook gelukt om bij de aanmeldt proces een profielfoto te uploaden.

Met multer geef je de locatie aan waar de geuploadde afbeeldingen worden opgeslagen. Bij mij is dat in "./public/uploads". 
```javascript
const storage = multer.diskStorage({
  destination: function (request, file, callback){
    callback(null, "./public/uploads");
  },
```

Daarna heb ik ervoor gezorgd dat afbeeldingen bij hun titel ook de huidige datum krijgen, stel iemand upload een afbeelding met dezelfde titel, dat kan dan een error veroorzaken.
```javascript
//afbeeldingen krijgen naast de oorspronkelijke naam ook de huidige datum
  filename: function (request, file, callback){
    callback(null, Date.now() + file.originalname);
  },
});
```

Ook moet je bij de route aangeven dat er een afbeelding geupload kan worden:
```javascript
app.post("/aanmelden", upload.single("image"), async (req, res) => {
```

## Bronnen:
* SomTea Codes. (2020, 22 september). CRUD with Node JS, Express and Mongo Db 7: Upload images and Files with Multer [Video]. YouTube. https://www.youtube.com/watch?v=sUUgbcHm_3c