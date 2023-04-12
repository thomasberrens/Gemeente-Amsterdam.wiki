Hier komt het technisch ontwerp voor grote technische uitdagingen, hier werken we deze concepten technisch uit.


# Interactable scenarios.
In onze eerste sprint review hebben we voor elk scenario een nieuwe Unity-scène gemaakt, zowel voor de cutscene als voor de dialoog van het scenario. Al snel merkten we dat dit veel tijd kostte en niet voldeed aan het DRY-principe (Do Not Repeat Yourself). Daarom hebben we besloten om gebruik te maken van "ScriptableObjects". Door ScriptableObjects te gebruiken, kunnen we eenvoudig scenario's opbouwen en uitbreiden zonder dat er veel technische kennis nodig is. Dit maakt het ook gemakkelijker voor de klant om het project uit te breiden zonder diepgaande technische expertise.

```mermaid
flowchart TB
A[Start Game] --> B(Start Next Scenario)
B --> C(Start Cutscene)
C --> D{Should Display Dialogue?}
D -- Yes --> E(Show Dialogue)
D -- No  --> F(Reset Scene)
E --> G(User Selects a Choice)
G --> H{Has Follow-up Scenario?}
H -- Yes --> I(Start Follow-up Scenario)
H -- No  --> F
F --> J{Are There Any Scenarios Left?}
J -- Yes --> B
J -- No  --> K(End of Game)
K --> L(Switch to End Scene)
```