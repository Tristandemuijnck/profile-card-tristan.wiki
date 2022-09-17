# Wiki visitekaartje Tristan

## Intro
Deze wiki bevat info over het werkproces van het visitekaartje project.

## Analyseren
Voor het project visitekaartje is het de bedoeling dat er een visitekaartje wordt gemaakt met HTML, CSS en waar mogelijk JavaScript. In dit project is het aan mij de taak om mijzelf voor te stellen door middel van een website. Ik verwacht dit project goed af te kunnen afronden door mijn eerdere ervaring met HTML, CSS en JavaScript.

## Ontwerpen
Voor het ontwerpen had ik al een idee wat ik wilde doen wat betreft de website. Ik ben geboren in Amsterdam en het leek mij leuk om dit te verwerken in mijn visitekaartje. Dit heb ik gedaan door middel van het gebruiken van de drie kruizen van Amsterdam als homepage. 

### Schets 1
De volgende image betreft een breakdown schets van de eerste versie van de website met CSS pseudo-code van mijn visitekaartje.

<img src="https://user-images.githubusercontent.com/43402897/188665213-9d7c833f-1ed7-4c84-a988-809a970857e7.jpeg" width="300">

In deze schets maak ik gebruik van meerdere soorten CSS selectoren en properties.

Zo maak ik gebruik van de `<div>` selector en de `<p>` selector.

De `<div>` selector gebruik ik voor het maken van een container. In deze container kan ik de rest van de elementen plaatsen. Door het gebruik van een `<div>` kan ik alle elementen die zich in de `<div>` container bevinden snel verplaatsen of aanpassen met behulp van CSS.
De aangegeven `<div>` bevat de inhoud van een van de vier kanten van het kruis.

De `<p>` selector gebruik ik voor het maken van een paragraaf. In deze paragraaf kan ik 
tekst neerzetten. Zo gebruik ik de aangegeven `<p>` voor het maken van een paragraaf voor de info over mij.

Ook maak ik gebruik van een aantal properties. 
Denk bijvoorbeeld aan: 
* De width property die voor de breedte van een element zorgt.
* De background property die er voor kan zorgen dat er een image, een simpele kleur of gradient als achtergrond verschijnt.
* De font-family property, waarmee je het lettertype van tekst kan bepalen.

***
### Schets 2

De volgende image bevat 8 verschillende uitwerken van dezelfde website. Hier heb ik gelet op het toepassen van de juist technieken om hiërarchie te creëren.

<img src="https://user-images.githubusercontent.com/43402897/189118514-a70a91ce-c004-4426-9594-c4a8757dd5e8.jpg" width="300">

Uitleg hierarchie:

Schets 1. De drie kruizen staan in het midden van de site. Daarnaast is er sprake van contrast met de achtergrond. Zodra er over een kruis wordt gehovered, wordt het betreffende kruis belicht van beide kanten door spotlights. Het middelste kruis bevat ook een stukje tekst waar staat "meer", hiermee wordt aangegeven dat er meer informatie schuilt achter het kruis.

Schets 2. De site is onderverdeeld in 3 horizontale stukken. Als er op een kruis geklikt wordt draait deze 180 graden om met behulp van een flip animatie. Hier wordt ook weer gebruik gemaakt van contrast door het aangeklikte stukje van de website een andere kleur te geven dan de achtergrond van de rest van de website.

Schets 3. De naam wordt door middel van grootte, witruimte en positie op het scherm (midden) het eerste wat gezien wordt op de website. Daarna komen de verschillende pages met info, studie en hobby's. Deze aparte knoppen voor de verschillende pages krijgen een achtergrond, waardoor er contrast ontstaat met de achtergrond.

Schets 4. De inhoud van de website wordt in een venster in het midden van de website weergegeven. Hier wordt gebruik gemaakt van witruimte en een centrale positionering. Daarnaast wordt er gebruik gemaakt van spotlights aan beide kanten van een kruis als hier overheen wordt gehovered.

Schets 5. Het kruis staat in het midden van het scherm, is groot afgebeeld en wordt belicht door middel van spotlights aan de boven- en onderkant van het scherm. Daarnaast is er ook contrast aanwezig tussen het kruis en de achtergrond.

Schets 6. Dit is de mobiele versie van schets 1. Hier wordt ook gebruik gemaakt van contrast, belichting als er over het kruis wordt gehovered en een klein stukje tekst die aangeeft dat er meer info te vinden is.

Schets 7. In deze schets zijn het drie stukken die een gelijke plek hebben in de hierarchie. Hier wordt gebruik gemaakt van grootte van de tekst, witruimte tussen de verschillende opties en kleur/contrast door het gebruik van verschillende kleuren bij elke aparte optie.

Schets 8. Hier is het belangrijkste element de naam in het midden. Deze wordt groot afgebeeld, heeft witruimte om zich heen en er wordt een centrale positionering gebruikt. Daarna komen de aparte stukjes die leiden naar de rest van de informatie. Deze stukjes hebben een klein stukje tekst naast zich staan waarmee wordt aangegeven dat er meer informatie te vinden is na het klikken op een stukje. 


***
### Schets 3

De volgende image bevat een schets van de eerste versie van de website.

<img src="https://user-images.githubusercontent.com/43402897/189119365-e6e9fa80-3961-4ae4-b6e8-24634ed93ff6.jpg" width="300">

### Schets 4

De volgende images bevatten een schets/breakdownschets van de tweede versie van de website. Hier is zijn de 3 verschillende schermen te zien.

<img src="https://user-images.githubusercontent.com/43402897/190875834-f8f41969-f836-4d94-816e-e957bfd20b82.png" width="500">
<img src="https://user-images.githubusercontent.com/43402897/190875858-45a64ad4-72ec-4fb1-9ada-90fce3ad754e.png" width="500">

<img src="https://user-images.githubusercontent.com/43402897/190875967-e057549b-8e3a-4249-b086-2b0f3c10070c.png" width="500">
<img src="https://user-images.githubusercontent.com/43402897/190875975-e81ab088-a9d5-4a53-8fa3-330dab3d04de.png" width="500">

<img src="https://user-images.githubusercontent.com/43402897/190875982-cc9cb223-6452-4b84-9881-a2d75c354f27.png" width="500">
<img src="https://user-images.githubusercontent.com/43402897/190875995-326a1920-5507-48ba-b4c8-54db048ac91e.png" width="500">

## Realiseren

Tijdens de realisatie fase begon ik met het opzetten van een goede filestructuur en het instellen van mijn code editor (VS Code). Daarnaast heb ik alle github zaken geregeld. Denk hierbij aan forken, repository page instellen en testen of de code editor goed is gelinkt door middel van commits te pushen.

Ik ben begonnen met een compleet leeg html document i.p.v. gebruik te maken van de aangeleverde template. Hier ben ik begonnen met het maken van een aantal `<div` elementen en heb ik een aantal CSS properties toegevoegd aan de verschillende `<div>` elementen. Daarna ben ik begonnen met het maken van een kruis en het centreren van dit kruis met behulp van `flexbox`. Vervolgens ben ik begonnen met het toevoegen van CSS voor een on hover event. Dit houdt in dat zodra er over een kruis wordt gehovered, de achtergrond kleur veranderd en dat het kruis van kleur veranderd. Ten slotte ben ik begonnen met JavaScript om ervoor te zorgen dat zodra er geklikt wordt op een kruis, het kruis 180 graden draait en info laat zien en van kleur veranderd.

## Integreren

De integratie van dit project doe ik via GitHub. Dit doe ik door middel van het gebruik van commits om wijzigingen toe te passen aan eerdere versies. Daarna push ik de commits naar GitHub zodat de wijzigingen daar doorgevoerd kunnen worden. Vervolgens host GitHub een page voor dit project, waardoor het project meteen online te vinden is via een link.

https://tristan.student.fdnd.nl/

## Testen

Het testen van de website gebeurde zowel tijdens het realiseren als na het realiseren. Zo heb ik een klasgenoot (Siem) gevraagd of hij mijn site kan openen op zijn laptop om te kijken of deze hier ook goed werkt. Hierdoor ben ik erachter gekomen dat er nog enkele fouten zitten in de responsiveness van de site. Dit kan ik zo verbeteren tijdens de realisatie fase.
