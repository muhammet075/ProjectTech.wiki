# Database structure

Voor de app heb ik MongoDB als database gebruikt. Via MongoDB Atlas kan ik de records in de database zien. Vanaf MongoDB Atlas beheer ik de database. 

Ik heb een cluster aangemaakt met de regio 'AZURE Netherlands (westeurope)'. Omdat de regio in Nederland zich bevindt is de connectie ook sneller en dat is belangrijk voor de app. Vervolgens heb ik onder het tabje 'collections' een database aangemaakt genaamd 'gamebuddy'. 

In de database heb ik een collection aangemaakt genaamd 'gebruikers'. In die collection worden de gegevens van de oproepen opgeslagen die de gebruikers van de app invullen wanneer zij zich willen aanmelden. 

Opgeslagen records:
* ID - (uniek)
* Naam
* Leeftijd
* Email - (uniek)
* Telefoon
* Console
* Bio
* Game 1
* Game 2
* Game 3
* Game 4
* Profielfoto bestandsnaam<br/>

Structuur:
```

Database: gamebuddy > Collection: gebruikers:

* _id: ObjectId
* naam: String
* leeftijd: Int
* email: String
* telefoon: Int
* console: String
* bio: String
* game1: String
* game2: String
* game3: String
* game4: String
* img: String
```


Hieronder staat een schema voor de gebruikers voor in de database<br/>
<img src="https://i.ibb.co/2nXpL7p/Schermafbeelding-2021-05-18-om-00-42-55.png" alt="Code screenshot" width="400px"/><br/>
<br/>

Hieronder wordt de gegevens uit de database gehaald en wordt het met EJS getoond<br/>
<img src="https://i.ibb.co/M2dG1Lg/Schermafbeelding-2021-05-18-om-00-49-00.png" alt="Code screenshot" width="400px"/>



