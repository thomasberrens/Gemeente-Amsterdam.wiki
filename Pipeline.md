### User story conventions:
- Als een user story “geblocked” wordt door een andere user story / subtask word dat in de beschrijving aangegeven als “BLOCKED BY: {user story}”.
- Iedere user story heeft een UID (Unique Identifier), de UID word gebruikt om TODOs aan te geven.
- Iedere user story word aangegeven als “US - {UID}: As a player, …”, “As a developer, …”.

Voorbeeld user story:
- US - 1: As a player, I want to be presented with a variety of cybersecurity scenarios, so that I can learn about different types of hacking.

### TO-DO conventions:
- Een TODO is een concreet omschrijving van wat er gedaan moet worden voor een userstory.
- Een TODO word aangegeven met {UID}.{TODO nummer}: omschrijving. De UID is de UID van de userstory, de TODO nummer begint bij 1 en bouwt op afhankelijk van de aantal TODOs die er zijn voor de userstory.
- Als een developer of artist aan de TODO werkt voegt diegene zichzelf toe als "Lid" aan de TODO.

Voorbeeld TO-DO:
- 1.1: Create a "Piggybacking" scenario.
- 1.2: Create a "Phishing mail" scenario.

### Trello Workflow
- Als je aan een userstory gaat werken, maak je er een TODO voor aan mits die nog niet bestaat.
- Zodra je aan een TODO werkt sleep je het naar de "In Progress" lijst.
- Als de TODO klaar is om gechecked te worden door een andere developer of artist word de TODO naar "To be reviewed" verplaatst.
- Als een TODO binnen de "To be reviewed" lijst is **afgekeurd** word de developer / artist hier van op de hoogte gesteld. De TODO word ook weer terug verplaatst naar de "In Progress" lijst.
- Als een TODO binnen de "To be reviewed" lijst is **goedgekeurd** dan word de developer / artist hier van op de hoogte gesteld. Het werk moet dan opgeleverd worden op GitHub of op een ander platform afhankelijk van de TODO, als dat gedaan is word de TODO verplaatst naar de "Done" lijst.

### Art opleveren
- De art moet via github opgeleverd worden in de feature branch waarvan de art behoort. 
- Assets moeten opgeleverd worden in .png file (Portable Network Graphics).
- De standaard resolutie om aan te houden is 1920 x 1080.
- Animaties moeten opgeleverd worden als mp4 of als het kleine animaties zijn 2D sprite animation.

### Asset name conventions
- Characters worden aangegeven met de prefix: CH_{naam}.
- Backgrounds worden aangegeven met de prefix: BG_{naam}.
- Textures worden aangegeven met de prefix: T_{naam}.
- Sprites worden aangegeven met de prefix: W_{naam}.
- Materials worden aangegeven met de prefix: M_{naam}.
- Animation Clips worden aangegeven met de prefix: A_{naam}.
- UI elements worden aangegeven met de prefix: UI_{naam}.
- Audio Files worden aangegeven met de prefix: AU_{naam}.
- Video Files worden aangegeven met de prefix: V_{naam}.
- Visual Sheets worden aangegeven met de prefix: VS_{naam}.

### File Sharing
- We gebruiken GitHub voor onze version control om onze code te delen en om art op te leveren.
- De styleguides, moodboards, schetsen, persona, mechanic sheets, one-page en mockup hebben we in onze discord om makkelijk te kunnen kiezen welke art style we gaan kiezen. De artists leveren dit ook op in teams bij het inleverdocument.
- We hebben meerdere google drive documenten waar iedereen bij kan, deze staan ook in onze discord maar uitgewerkt staan ze op deze wiki.

### Implementeren
- Iedere developer mag "feature" branches mergen naar de "develop" branch zolang de developer niet zelf de "eigenaar" is van de feature branch. Voordat de feature branch word gemerged naar develop moet er een pull request gemaakt zijn en gekeurd worden op code conventions / asset name conventions.
- De art van artists kan ook door elke developer geïmplementeerd worden. In samenwerking met de artists word goed afgesteld of alles klopt.

### Feature Sheets
- Je maakt voor grote features of voor ingewikkelde features een feature sheet en deze zet je in de [README](https://github.com/thomasberrens/Gemeente-Amsterdam/blob/master/README.md).
- Feature sheets worden gemaakt naar aanleiding van een template, zodat we een universele style hebben voor elke featuresheet.
- Onder aan de feature sheet noteer je de naam (of namen) van de mensen die aan die feature hebben gewerkt.
- Onder aan de feature sheet noteer je ook de naam van de feature waarover de feature sheet is gemaakt.