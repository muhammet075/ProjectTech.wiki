# Wat is Version Control?

Als er een app ontwikkeld wordt, werken verschillende developers samen met allerlei verschillende bestanden en in andere mappen. Het is dus lastig om met alle developers in 1 document samen te werken, dat gaat dus niet. Hierdoor is er versiebeheer ontstaan. De belangrijkste versiebeheersysteem is Git.

Met versiebeheer wordt de laatste versie van de app gedeeld met alle gebruikers en developers. De developers kunnen dan aan de hand van de laatste versie zelf nog veranderingen brengen aan de app. Git is de versiebeheersysteem die hier op Github wordt gebruikt. 

Op Github kunnen mensen hun apps / software delen met de rest van de wereld. Hier kunnen mensen dan het project (repository) zien. Mensen kunnen ook een project gaan klonen en zelf lokaal aan werken.

Bestanden op Git kunnen commited/toegewijd, modified/veranderd en staged (voorbereiding voor commit) zijn. 

<img src="https://miro.medium.com/max/3200/1*2QHqhirz3VbOCjfEwFbVXA.png" alt="Git" width="500px"/>

# Mijn feature

Tijdens het maken van mijn Feature gebruike ik Visual Studio Code 2 als text editor. In die text editor zit al een ingebouwde version control voor Github. In plaats van met command line acties kan je met Visual Studio Code 2 de commandos in de text editor zelf uitvoeren.

<img src="https://i.ibb.co/g3dQ3pj/Schermafbeelding-2021-05-19-om-03-56-17.png" alt="Visual Studio code" width="300px">

Eerst pullde ik mijn repository naar Visual Studio Code. Ik haal dus de laatste versie van mijn repository op. Na dat ik aan mijn deature gewerkt heb, en ik het wilde pushen maakte ik eerst een commit aan. In de commit vertel je kort wat je hebt aangepast. Vervolgens pushte ik het naar Github.

Ik pusthe regelmatig naar Github, ongeveer na 1 a 2 uurtjes werk. Dit deed ik om zo veel mogelijk de laatste versie van mijn feature op Github te zetten, stel ik werk verder en de app werkt niet meer dan kan ik de meest recente versie van mijn feature via Github terug pullen.


## Command lines

Hieronder zie je op volgorde de proces met command lines voor version control voor op Github, zonder visual studio code dus vanuit je terminal.

1. Navigeer naar de root van je app:
```
cd <de map van je app>
```
<br/>

2. De gewijzigde en nieuwe bestanden toevoegen aan in de huidige directory:
```
git add . 
```
<br/>

3. Laten zien welke veranderingen zijn staged, welke niet, en welke bestanden niet worden bijgehouden door Git:
```
git status
```
<br/>


4. Licht je wijzigingen kort toe:
```
git commit -m <vertel hier wat je wijzigingen zijn>
```
<br/>


5. Push het naar Github:
```
git push
```
<br/>

Overige belangrijke Git command lines zijn:
* `git clone` - een repository naar je lokale omgeving klonen* 
* `git pull` - de laatste versie opvragen
* `git init` - een nieuwe repository maken
* `git rm` - verwijderd de bestanden van je directory


## Bronnen:
* Start using Git on the command line | GitLab. (z.d.). Gitlab. https://docs.gitlab.com/ee/gitlab-basics/start-using-git.html
* How does Git work? (z.d.). [Illustratie]. https://medium.com/. https://medium.com/@sahoosunilkumar/how-does-git-works-5cc8444ea383
* Kappagantula, S. (2021, 13 mei). Top 20 Git Commands With Examples. Dzone.Com. https://dzone.com/articles/top-20-git-commands-with-examples