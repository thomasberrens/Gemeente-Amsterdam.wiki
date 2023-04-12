Hier komt het technisch ontwerp voor grote technische uitdagingen, hier werken we deze concepten technisch uit.


# Interactable scenarios.
```mermaid
flowchart TB
A[Start Game] --> B(Start Next Scenario)
B --> C(Start Cutscene)
C --> D{Should Display Dialogue?}
D -- Yes --> E(Show Dialogue)
D -- No  --> F(Reset Scene and Start Next Scenario)
E --> G(User Selects a Choice)
G --> H{Has Follow-up Scenario?}
H -- Yes --> I(Start Follow-up Scenario)
H -- No  --> F
F --> J{Are There Any Scenarios Left?}
J -- Yes --> B
J -- No  --> K(End of Game)
K --> L(Switch to End Scene)
```