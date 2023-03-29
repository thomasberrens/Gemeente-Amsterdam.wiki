### User story conventions:
- Als een user story “geblocked” wordt door een andere user story / subtask word dat in de beschrijving aangegeven als “BLOCKED BY: {user story}”.
- Iedere user story heeft een UID (Unique Identifier), de UID word gebruikt om TODOs aan te geven.
- Iedere user story word aangegeven als “US - {UID}: As a player, …”, “As a developer, …”.

Voorbeeld user story:
US - 1: As a player, I want to be presented with a variety of cybersecurity scenarios, so that I can learn about different types of hacking.

### TO-DO conventions:
- Een TODO word aangegeven als {UID}.

### Trello Workflow
- Als je aan een nieuwe to-do wilt werken, maak je er een gebaseerd op een bestaande userstory.
- Zodra je een to-do hebt gemaakt gebaseerd op een userstory, dan zet je de to-do op "Doing" door hem naar die tab te slepen.
- Als je de issue af hebt verplaats je hem van "Doing" naar "Ready To Review". Hier gaat een andere artists of developer die je werkt na checked.
- Als die issue dan nog niet compleet is of er moeten nog een aantal dingen worden aangepast verplaats je de to-do weer naar "Doing". Daarna verplaats je de to-do weer naar "Ready To Review" net zolang tot het goed is.
- Pas als alles geïmplementeerd is in develop met art dan verplaats je de to-do naar "Done".

### Art opleveren
- De art moet via github opgeleverd worden in de feature branch waarvan de art behoort. 
- Assets moeten opgeleverd worden in .png file (Portable Network Graphics).
- De standaard resolutie om aan te houden is 1920 x 1080.
- Animaties moeten opgeleverd worden als mp4 of als het kleine animaties zijn 2D sprite animation.

### Benaming assets
- Characters worden aangegeven met de prefix: CH_{naam}.
- Backgrounds worden aangegeven met de prefix: BG_{naam}.
- Textures worden aangegeven met de prefix: T_{naam}.
- Materials worden aangegeven met de prefix: M_{naam}.
- Animation Clips worden aangegeven met de prefix: A_{naam}.
- UI elements worden aangegeven met de prefix: UI_{naam}.
- Audio Files worden aangegeven met de prefix: AU_{naam}.
- Video Files worden aangegeven met de prefix: V_{naam}.

### File Sharing
- We gebruiken GitHub voor onze version controle om onze code te delen en om art op te leveren.
- De styleguides, moodboards, schetsen, persona, mechanic sheets, one-page en mockup hebben we in onze discord om makkelijk te kunnen kiezen welke art style we gaan kiezen. De artists leveren dit ook op in teams bij het inleverdocument.
- We hebben meerdere google drive documenten waar iedereen bij kan, deze staan ook in onze discord maar uitgewerkt staan ze op deze wiki.

### Implementeren
- Iedere developer kan features implementeren in de develop branch, maar er moet er maar een tegelijkertijd in develop implementeren.
- De art van artists kan ook door elke developer geïmplementeerd worden. In samenwerking met de artists word goed afgesteld of alles klopt.