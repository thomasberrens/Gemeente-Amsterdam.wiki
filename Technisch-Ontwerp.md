Hier komt het technisch ontwerp voor grote technische uitdagingen, hier werken we deze concepten technisch uit.


## Interactable scenarios.
In onze eerste sprint review hebben we voor elk scenario een nieuwe Unity-scène gemaakt, zowel voor de cutscene als voor de dialoog van het scenario. Al snel merkten we dat dit veel tijd kostte en niet voldeed aan het DRY-principe (Do Not Repeat Yourself). Daarom hebben we besloten om gebruik te maken van "ScriptableObjects". Door ScriptableObjects te gebruiken, kunnen we eenvoudig scenario's opbouwen en uitbreiden zonder dat er veel technische kennis nodig is. Dit maakt het ook gemakkelijker voor de klant om het project uit te breiden zonder diepgaande technische expertise.

Voorbeeld van zo'n Scriptable Object:

![InteractableScenario](https://i.gyazo.com/754007dc72bb18e7f5ded46af4f3e8bc.png)

```mermaid
flowchart TB
A[Start Game] --> B(Start Next Scenario)
B --> C(Start Cutscene)
C --> D{Should Display Dialogue?}
D -- Yes --> E(Instantiate prefabs)
D -- No  --> F(Reset Scene)
E --> G(Show Dialogue)
G --> H(User Selects a Choice)
H --> I(Add score to player based on the choice)
I --> J{Has Follow-up Scenario?}
J -- Yes --> K(Start Follow-up Scenario)
J -- No  --> F
F --> L{Are There Any Scenarios Left?}
L -- Yes --> B
L -- No  --> M(End of Game)
M --> N(Switch to End Scene)
```

## De score van de speler
Om de speler te laten weten hoe goed/slecht de speler zijn keuzes waren besloten we om een score te geven aan iedere keuze die gemaakt kan worden, als de speler op een keuze klikt word de score aan zijn "current score" toegevoegd. Aan het einde van de game word de maximale haalbare score uitgerekend d.m.v een algoritme die ieder scenario & keuze afgaat.

Dit is de code van dat algoritme, u kunt het ook vinden in de "ScoreManager" class binnen de "ScoreSystem" folder:
![algoritme](https://i.gyazo.com/73fcdef196f27aa09ab9743607ceedd3.png)
![highestScoreFunction](https://i.gyazo.com/b9c5ac98d67518b94143548ea8a546f4.png)

We willen de score relatief uitrekenen (van 0 tot 10), dit is de formule om dat te doen:
![relativeScore](https://i.gyazo.com/1e1ed93906e6a98991433bf81ec96826.png)


## Keuzes van gebruikers opslaan.

De klant had als feedback dat ze de keuzes die spelers hebben gemaakt wouden inzien, hierdoor concludeerden we de volgende dingen:
- Er moet een soortvan "player identifier" zodat we de gemaakte keuzes kunnen terugkoppelen aan een speler.
- Er moet een database komen om de speler zijn keuzes op te slaan.
- Er moet een platform (wij kozen voor een website) komen om de keuzes van spelers terug te zien.
- Er moet een REST Api komen dat de gemaakte keuzes van een speler kan opslaan & ophalen.
- Administrators moeten gebruikers kunnen aanmaken dat vervolgens een identifier genereerd, dat moet de speler vervolgens invullen in de game als een soortvan authenticatie. De gemaakte keuzes worden dan gekoppeld aan die identifier.

### Hoe de game met de REST API samenwerkt.
```mermaid
flowchart TB
    A[Player Starts Game] --> B[Player Fills in PlayerIdentifier]
    B --> C{Requests authentication \n with  the rest api \n using the player identifier}
    C -- Succesfull --> D[REST API generates game identifier]
    D --> E[REST API sets game identifier as the response]
    E --> F[Game registers the game identifier from the response]
    F --> G{Player Makes a Choice}
    G -- Choice Data & Game Identifier --> H[Send data to REST API]
    H --> I[Register Choice Data for Game Identifier]
    I --> G
```

## Website
``` mermaid
flowchart TB
 A[User visits website] --> B[User clicks on play game button]
 B --> D[User gets redirected \n to the web page of the game]
 D --> X[WebGL loads the game]
 X --> Y[User can play the game]
 A --> C[User clicks on login button]
 C --> E[User fills in email & password]
 E --> F[User clicks on login]
 F --> G[Website makes a login request \n to the REST API with the given \n email & password]
 G --> H[REST API encrypts given password]
 H --> I{REST API checks if \n given email matches with the \n encrypted password \n in the database}
 I -- true --> J[REST API creates a authentication token]
 J --> K[REST API sets the authentication token  \n as the response of the login request]
 K --> L[Website registers the authentication token]
 L --> M[User gets redirected to the dashboard panel]
```
### Framework
Voor de website gebruiken we het "VueJS" framework aangezien VueJS het mogelijk maakt om snel websites te maken op een gemakkelijke manier.

### CSS
We gebruiken "TailwindCSS" als extra CSS zodat wegemakkelijk & snel uitgebreide CSS kunnen maken voor de website. 

### Dashboard panel
```mermaid
flowchart TB
    A[Admin accesses dashboard panel] --> B[Website sends a request \n to get all the players from \n the REST API]
    B --> C[REST API collects \nall the players \nfrom the database]
    C --> D[REST API sets all \n the collected players \n as response]
    D --> E[The collected players \n are displayed on the dashboard]
    E --> F{Admin clicks on a player}
    F --> G[Admin will be redirected to \n a page based on the player]
    G --> H[Admin views a history of \n games played by the player]
```

## REST Api

### Framework
Voor de REST Api maken we gebruik van "Spring Boot", dat is een framework wat het heel gemakkelijk maakt om data binnen te halen & op te slaan in de database. Voorderest maakt Spring Boot het ook heel makkelijk om naar http(s) requests te verwerken (ook wel endpoints genoemd) Spring Boot gebruikt Java dus in die taal is de REST Api ook geschreven.

### Database
Als database maken we gebruik van "MariaDB", MariaDB is een versie van MySQL maar dan met backwards compatibality en een paar extra features; ook word MariaDB standaard meegeleverd bij het Spring Boot framework
