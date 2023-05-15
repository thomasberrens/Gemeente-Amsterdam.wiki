### Code conventions Gemeente-Amsterdam repository:
- DRY (Don't Repeat Yourself). Code moet herhaalbaar geschreven worden.
- KISS (Keep It Simple, Stupid). Maak je code niet te ingewikkeld.
- Open Closed Principal. Code zou open moeten zijn voor uitbreiding, maar gesloten voor verandering. 
- Single Responsibility: Dit houdt in dat een klasse of functie slechts één duidelijke verantwoordelijkheid zou moeten hebben binnen een applicatie of systeem. Dit maakt het makkelijker om code te begrijpen, aan te passen en te onderhouden.
- Tentaire Operator: wanneer u een variabele heeft waarvan de waarde wordt bepaald door een 1-voorwaarde if else-verklaring, overweeg dan om een ​​ternaire operator te gebruiken: ![TentaireOperator](https://i.gyazo.com/da4426cbef1b89f44641021d37016404.png)
- Variabels zijn altijd private tenzij een andere class de variabel moet kunnen gebruiken, in dat geval moeten er properties voor de variabel gemaakt worden.
- Een functie is alleen “public” als een andere class de functie moet kunnen gebruiken.
- Commenten is niet verplicht maar wel aangeraden voor complexere code (bijvoorbeeld rekensommen)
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

### Code name conventions Gemeente-Amsterdam repository:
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
- Het gebruik van attributen: Bij het gebruik van een variables waar je meerdere attributen hebt zoals: [SerializableField, Tooltip, HideInInspector] kan je deze op één line zetten. 
![Attributes](https://i.gyazo.com/4f2b6f42e20562aadca9910111bc056e.png)

## Code conventions Gemeente-Amsterdam-API
- DRY (Don't Repeat Yourself). Code moet herhaalbaar geschreven worden.
- KISS (Keep It Simple, Stupid). Maak je code niet te ingewikkeld.
- Open Closed Principal. Code zou open moeten zijn voor uitbreiding, maar gesloten voor verandering. 
- Single Responsibility: Dit houdt in dat een klasse of functie slechts één duidelijke verantwoordelijkheid zou moeten hebben binnen een applicatie of systeem. Dit maakt het makkelijker om code te begrijpen, aan te passen en te onderhouden.
- Variabels zijn altijd private tenzij een andere class de variabel moet kunnen gebruiken, in dat geval maak je "Getter / Setter" functies voor de variabel.
- Een functie is alleen “public” als een andere class de functie moet kunnen gebruiken. Een functie mag ook public zijn als het voor een zogeheten "Controller" class is.
- Commenten is niet verplicht maar wel aangeraden voor complexere code (bijvoorbeeld rekensommen)

## Code name conventions Gemeente-Amsterdam-API
- Class namen zijn PascalCase ![PascalCase](https://i.gyazo.com/894a35c0e3e6601344ba89723a702c43.png)
- Variabelen zijn altijd camelCase ![camelCase](https://i.gyazo.com/e3522865d17f81907f328572776288eb.png)
- Functie namen zijn altijd camelCase ![camelCase](https://i.gyazo.com/fdd91639373fcb80c99cd03070f358ef.png)
- Functie parameters/argumenten zijn altijd camelCase ![camelCase](https://i.gyazo.com/53be6dbf443ce6c6433ea83c66f5d93e.png)

## Code conventions Gemeente-Amsterdam-Website
- DRY (Don't Repeat Yourself). Code moet herhaalbaar geschreven worden.
- KISS (Keep It Simple, Stupid). Maak je code niet te ingewikkeld.
- Open Closed Principal. Code zou open moeten zijn voor uitbreiding, maar gesloten voor verandering. 
- Single Responsibility: Dit houdt in dat een klasse of functie slechts één duidelijke verantwoordelijkheid zou moeten hebben binnen een applicatie of systeem. Dit maakt het makkelijker om code te begrijpen, aan te passen en te onderhouden.
- Er hoeft niet gelet te worden op access modifiers van private/public functies/variabelen.
- Classes moeten geprogrammeerd worden in "TypeScript" (geen JavaScript)
- Er mag geen gebruik worden gemaakt van het "Any" datatype.
- Commenten is niet verplicht maar wel aangeraden voor complexere code (bijvoorbeeld rekensommen)


## Code name conventions Gemeente-Amsterdam-Website
- Class namen zijn PascalCase ![PascalCase](https://i.gyazo.com/0884e01c61596c27de09e5ed7d741a89.png)
- Variabelen zijn altijd camelCase ![camelCase](https://i.gyazo.com/5bbb0196fd890119914808eedf3a9f59.png)
- Functie namen zijn altijd camelCase ![camelCase](https://i.gyazo.com/4d9a804ac8563c89ecb9fe9c229cdd5b.png)
- Functie parameters/argumenten zijn altijd camelCase ![camelCase](https://i.gyazo.com/2406cdd7ff7ac4353d426e6abbe97506.png)