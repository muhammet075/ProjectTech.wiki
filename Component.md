Voor het front-end gedeelte van mijn feature heb ik ook een korte script geschreven. De script zorgt ervoor dat als een gebruiker op de filter knop klikt, dat de div met de formulier voor de filter eigenschap een display block krijgt. Rechtsboven in de div bevindt zich een sluit knop. Als een gebruiker daar op klikt, dan krijgt de div een display none. 


```javascript
//Knop variabels
var filterKnop = document.querySelector("#filter");
var filterForm = document.querySelector("#filteren");
var filterSluit = document.querySelector("#filterensluiten");

//functies aanroepen
filterKnop.addEventListener("click", openFilter);
filterSluit.addEventListener("click", sluitFilter);

//CSS display block
function openFilter(){
    filterForm.style.display = "block";
};

//CSS display none
function sluitFilter(){
    filterForm.style.display = "none";
};
```
