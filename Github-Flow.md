Deze gitflow geld voor zowel de artists als developers.

## GitFlow "Gemeente-Amsterdam" repository:

Dit is de repository voor het unity project.

- Een branch wordt aangegeven als “feature/userStoryName{-extension}”. {-extension} is optioneel en de {, } moet worden weggehaald.
- Als er aan een to-do van een user story gewerkt gaat worden wordt er een branch voor aangemaakt.
- Zodra er art in Unity geimplementeerd moet worden, word er samen gewerkt met een developer om de art het best te implementeren.
- Branches worden gemerged met de develop branch als het voldoet aan de "[Definition of Done](https://github.com/thomasberrens/Gemeente-Amsterdam/wiki/Definition-Of-Done#definition-of-done)".
- Elke sprint word er een versie gepushed vanaf develop naar master, dus daar komen alleen volledige versies op.
- Iedere branch wordt gechecked door middel van een pull request voordat die naar de develop branch gaat, de pull request wordt altijd gedaan door een andere developer.
- Zodra er een main versie gepushed word vanaf develop naar master (dus na elke sprint), worden de oude feature branches verwijderd, mits hij helemaal af is en geimplementeerd. Dit zorgt voor minder branches dus meer overzichtelijkheid. 
- Als er meerdere branches bij elkaar moeten komen voor implementatie (b.v art of andere functionaliteiten) word er een "implementation" branch aangemaakt, als alles bij elkaar is gekomen & geimplementeerd word er een pull request gemaakt richting de "develop" branch. De naam van de implementation moet aan het volgende formaat voldoen: "implementation/{description}". Een voorbeeld van een description kan zijn: UI, Art, Scenes etc. etc.

## GitFlow "Gemeente-Amsterdam-API" repository:

- Een branch wordt aangegeven als “feature/userStoryName{-extension}”. {-extension} is optioneel en de {, } moet worden weggehaald.
- Als er aan een to-do van een user story gewerkt gaat worden wordt er een branch voor aangemaakt.
- Branches worden gemerged met de master branch als de branch getest is & voldoet aan de code conventions voor de [Gemeente-Amsterdam-API](https://github.com/thomasberrens/Gemeente-Amsterdam/wiki/Code-Conventions#code-conventions-gemeente-amsterdam-api).
- Branches worden gemerged via een pull-request, pull-requests worden door Thomas Berrens nagekeken & gemerged (ook als Thomas Berrens zelf aan de branch heeft gewerkt aangezien Thomas de enige developer is met kennis van Java / Spring.)
- Kleine hotfixes mogen direct naar master worden gepushed, hotfixes zijn meestal weinig tot geen code aanpassingen. Dit mag omdat de pull-requests worden gedaan door een enkele developer.

## GitFlow "Gemeente-Amsterdam-Website"

- Een branch wordt aangegeven als “feature/userStoryName{-extension}”. {-extension} is optioneel en de {, } moet worden weggehaald.
- Als er aan een to-do van een user story gewerkt gaat worden wordt er een branch voor aangemaakt.
- Branches worden gemerged met de master branch als de branch getest is & voldoet aan de code conventions voor de [Gemeente-Amsterdam-Website](https://github.com/thomasberrens/Gemeente-Amsterdam/wiki/Code-Conventions#code-conventions-gemeente-amsterdam-website).
- Branches worden gemerged via een pull-request, pull-requests worden door Thomas Berrens nagekeken & gemerged (ook als Thomas Berrens zelf aan de branch heeft gewerkt aangezien Thomas de enige developer is met kennis van Vue / Typescript.)
- Kleine hotfixes mogen direct naar master worden gepushed, hotfixes zijn meestal weinig tot geen code aanpassingen. Dit mag omdat de pull-requests worden gedaan door een enkele developer.

