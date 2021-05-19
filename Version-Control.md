# Version Control

Tijdens het maken van mijn Feature gebruike ik Visual Studio Code 2 als text editor. In die text editor zit al een ingebouwde version control voor Github. In plaats van met command line acties kan je met Visual Studio Code 2 de commandos in de text editor zelf uitvoeren.

<img src="https://i.ibb.co/g3dQ3pj/Schermafbeelding-2021-05-19-om-03-56-17.png" alt="Visual Studio code" width="300px">

Eerst pullde ik mijn repository naar Visual Studio Code. Ik haal dus de laatste versie van mijn repository op. Na dat ik aan mijn deature gewerkt heb, en ik het wilde pushen maakte ik eerst een commit aan. In de commit vertel je kort wat je hebt aangepast. Vervolgens pushte ik het naar Github.

Ik pusthe regelmatig naar Github, ongeveer na 1 a 2 uurtjes werk. Dit deed ik om zo veel mogelijk de laatste versie van mijn feature op Github te zetten, stel ik werk verder en de app werkt niet meer dan kan ik de meest recente versie van mijn feature via Github terug pullen.


***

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

## Bronnen:
* Start using Git on the command line | GitLab. (z.d.). Gitlab. https://docs.gitlab.com/ee/gitlab-basics/start-using-git.html