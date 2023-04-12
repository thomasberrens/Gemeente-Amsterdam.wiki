Hier komt het technisch ontwerp voor grote technische uitdagingen, hier werken we deze concepten technisch uit.


# Interactable scenarios.

graph TD
A[Start Game] --> B(First Scenario Loaded)
B --> C(Start Cutscene)
C --> D{Should Display Dialogue?}
D -- Yes -->|True| E(Show Dialogue)
D -- No  -->|False| F(Start Next Scenario)
E --> G(User Selects a Choice)
G --> H{Has Follow-up Scenario?}
H -- Yes -->|True| I(Start Follow-up Scenario)
H -- No  -->|False| F
F --> J{Are There Any Scenarios Left?}
J -- Yes -->|True| B
J -- No  -->|False| K(End of Game)
K --> L(Switch to End Scene)