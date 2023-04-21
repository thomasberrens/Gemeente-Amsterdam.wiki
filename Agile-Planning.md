# Trello

We gebruiken [Trello](https://trello.com/b/I5btxegt/gemeente-amsterdam) als Agile Planning tool. Hier hebben we userstories en tasks.
Hoe we dit gebruiken zal hieronder beschreven worden.

### User story conventions:
- Iedere user story heeft een UID (Unique Identifier), de UID word gebruikt om TODOs aan te geven.
- Iedere user story word aangegeven als “US - {UID}: As a player, …”, “As a developer, …”.

Voorbeeld user story:
- US - 1: As a player, I want to be presented with a variety of cybersecurity scenarios, so that I can learn about different types of hacking.

### TO-DO conventions:
- Een TODO is een concreet omschrijving van wat er gedaan moet worden voor een userstory.
- Een TODO word aangegeven met {UID}.{TODO nummer}: omschrijving. De UID is de UID van de userstory, de TODO nummer begint bij 1 en bouwt op afhankelijk van de aantal TODOs die er zijn voor de userstory.
- Als een developer of artist aan de TODO werkt voegt diegene zichzelf toe als "Lid" aan de TODO.
- Er mogen "sub-tasks" aangemaakt worden voor TODOs, deze worden aangegeven met {UID}.{TODO nummer}.{sub-task nummer}. Sub-tasks dienen als een onderliggende TODO van een bestaande TODO.

Voorbeeld TO-DO:
- 1.1: Create a "Piggybacking" scenario.
- 1.2: Create a "Phishing mail" scenario.

Voorbeeld sub-task:
- 1.1.1: Create a UI for the piggybacking scenario.
- 1.2.1: Create a scriptable object for the phishing mail scenario.

### Trello Workflow
- Als je aan een userstory gaat werken, maak je er een TODO voor aan mits die nog niet bestaat.
- Zodra je aan een TODO werkt sleep je het naar de "In Progress" lijst.
- Als de TODO klaar is om gechecked te worden door een andere developer of artist word de TODO naar "To be reviewed" verplaatst.
- Als een TODO binnen de "To be reviewed" lijst is **afgekeurd** word de developer / artist hier van op de hoogte gesteld. De TODO word ook weer terug verplaatst naar de "In Progress" lijst.
- Als een TODO binnen de "To be reviewed" lijst is **goedgekeurd** dan word de developer / artist hier van op de hoogte gesteld. Het werk moet dan opgeleverd worden op GitHub of op een ander platform afhankelijk van de TODO, als dat gedaan is word de TODO verplaatst naar de "Done" lijst..