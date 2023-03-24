### Code conventions:
- DRY (Don't Repeat Yourself):
- KISS (Keep It Simple, Stupid):
- Open Closed Principal:
- Single Responsibility:
- Tentaire Operator: wanneer u een variabele heeft waarvan de waarde wordt bepaald door een 1-voorwaarde if else-verklaring, overweeg dan om een ​​ternaire operator te gebruiken: ![TentaireOperator](https://i.gyazo.com/da4426cbef1b89f44641021d37016404.png)
- Variabels zijn altijd private tenzij een andere class de variabel moet kunnen gebruiken, in dat geval moeten er properties voor de variabel gemaakt worden.
- Een functie is alleen “public” als een andere class de functie moet kunnen gebruiken.
- Inheritance: Gebruik inheritance wanneer 2 classes dezelfde functies / variabelen nodig hebben of wanneer een bepaalde functionaliteit uitbreidbaar moet zijn. Voorbeeld:
```mermaid
classDiagram

Animal --|> Mammal : Inherits
Animal --|> Reptile : Inherits
Mammal --|> Dog : Inherits
Reptile --|> Snake : Inherits

class Animal {
    +String Name
    +int Age
    +void Eat()
    +void Sleep()
}

class Mammal {
    +bool HasFur
    +void GiveBirth()
}

class Reptile {
    +bool HasScales
    +void LayEggs()
}

class Dog {
    +String Breed
    +void Bark()
}

class Snake {
    +bool IsVenomous
    +void Slither()
}
```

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
- Het gebruik van attributen: Bij het gebruik van een variables waar je meerdere attributen hebt zoals: [SerializableField, Tooltip, HideInInspector] kan je deze op één line zetten. 
![Attributes](https://i.gyazo.com/4f2b6f42e20562aadca9910111bc056e.png)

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