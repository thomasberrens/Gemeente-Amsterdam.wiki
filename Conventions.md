### Code conventions:

- Variabels zijn altijd private tenzij een andere class de variabel moet kunnen gebruiken, in dat geval moeten er properties voor de variabel gemaakt worden.

- Een functie is alleen “public” als een andere class de functie moet kunnen gebruiken.



### Code name conventions:
- Class namen zijn PascalCase.
![PascalCase](https://i.gyazo.com/894a35c0e3e6601344ba89723a702c43.png)
- “public” variabels geven we aan in PascalCase en worden aangestuurd door een C# property (get/set).
![PascalCase](https://i.gyazo.com/530c604fbb87f0d89a373592debbb28d.png)
- “private” variabels zijn camelCase.![camelCase](https://i.gyazo.com/e3522865d17f81907f328572776288eb.png)
- Functie parameters/argumenten/variabels worden aangegeven met camelCase.
![camelCase](https://i.gyazo.com/159f7a5a6f03119d9f277ac10e6b9b63.png)
- Functie namen zijn PascalCase.
![PascalCase](https://i.gyazo.com/f28cd28f44257dcab156124fe6cc63d5.png)
- Vermijd “ambiguous” class namen zoals  “Data”, “Impl”, “I” (word wel is gebruikt om een interface aan te geven). Streef naar namen die concreet kunnen aangeven waar de class voor functioneert.
- Commenten is niet verplicht maar wel aangeraden voor complexere code (bijvoorbeeld rekensommen)

### User story conventions:
- Iedere user story word aangegeven als “As a player, …”, “As a developer, …”
- Iedere user story heeft een criteria van wat de user story moet bevatten (je mag dit ook zien als subtasks)
- Een user story heeft een label die de prioriteit aangeeft.
- Als een user story “geblocked” wordt door een andere user story / subtask word dat in de beschrijving aangegeven als “BLOCKED BY: {user story}”
- Iedere user story heeft een “Author” nodig in de beschrijving (degene die de userstory heeft aangemaakt of zal oppakken)

### Git conventions:
- Een branch wordt aangegeven als “feature/userStoryName{-extension}”. {-extension} is optioneel en de {, } moet worden weggehaald.
- Als er aan een user story gewerkt gaat worden wordt er een branch voor aangemaakt.
- Branches worden gemerged met de main branch als het voldoet aan de "[Definition of Done](https://github.com/thomasberrens/Gemeente-Amsterdam/wiki/Definition-Of-Done#definition-of-done)"
- Iedere branch wordt gechecked dmv een pull request voordat het naar de main branch gaat, de pull request wordt altijd gedaan door een andere developer.