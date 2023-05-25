# Handleiding configureren en opzetten van de game.

## Benodigheden:

* **(VEREIST)** WinRar - https://www.win-rar.com/postdownload.html?&L=0 

### Rest API:
* **(VEREIST)** Java 17 - https://www.oracle.com/java/technologies/javase/jdk17-archive-downloads.html (Kies degene voor uw besturings systeem)
* **(VEREIST)** XAMPP - https://www.apachefriends.org/download.html (Kies degene voor uw besturings systeem)
* **(VEREIST)** ServerHandler - https://github.com/thomasberrens/Gemeente-Amsterdam-API/releases/tag/v1.0.0 (Kies "Server.rar")

### Game:
* Unity Hub - https://unity.com/download (Kies degene voor uw besturings systeem) (Enkel nodig als je de game zelf nog wilt aanpassen/builden)
* Unity 2022.2.6f1 - https://unity.com/releases/editor/whats-new/2022.2.6 (Kies degene voor uw besturings systeem) (Enkel nodig als je de game zelf nog wilt aanpassen/builden)
* Game Source - https://github.com/thomasberrens/Gemeente-Amsterdam/releases/tag/v1.0.0 (Kies "Source Code.zip") (Enkel nodig als je de game zelf nog wilt aanpassen/builden)
* **(VEREIST)** WebGL Build - https://github.com/thomasberrens/Gemeente-Amsterdam/releases/tag/v1.0.0 (Kies "SecurityAmsterdam.rar")

### Website:
* Node.js - https://nodejs.org/en/download (Kies degene voor uw besturings systeem) (Enkel nodig als u de website zelf wilt aanpassen/builden)
* Website Source - https://github.com/thomasberrens/Gemeente-Amsterdam-Website/releases/tag/v1.0.0 (Kies "Source Code.zip") (Enkel nodig als je de website zelf nog wilt aanpassen/builden)
* **(VEREIST)** Servez - https://github.com/greggman/servez/releases/tag/v1.11.0 (Kies degene voor uw besturings systeem)
* **(VEREIST)** Website Build - https://github.com/thomasberrens/Gemeente-Amsterdam-Website/releases/tag/v1.0.0 (Kies "Website.rar")

Het is mogelijk om andere services (zoals Microsoft Azure) te gebruiken om de Rest API / Website te deployen, zolang de website maar HTTPS ondersteund.



## Hoe te installeren?

### Video Tutorial:
https://www.youtube.com/watch?v=ry7CNVKwcgQ

## Configuraties.

### Server
In het mapje van de server kunt u de volgende bestanden vinden: ![files](https://i.gyazo.com/44236900539b56d1870d5adad4b898d0.png). 

Zodra u het mapje "config" opent ziet u het volgende: ![config](https://i.gyazo.com/d9f1f0d36fe1de564c586ba2e28efe8c.png)

de "application.properties" is een tekst bestandje waar configuraties in staat, u kunt het openen met verschillende tekst-editors zoals WordPad Kladblok en NotePad++.

Zodra u application.properties opent ziet u dit:
![settings](https://i.gyazo.com/b7fa3e619843185531f4765e2c8ac28b.png)

Hierin kunt u verschillende configuraties aanpassen, het belangrijkste is "spring.datasource.url", "spring.datasource.username", "spring.datasource.password", "admin.email", "admin.password" en "server.port"

### spring.datasource.url

Dit staat voor de link naar de database en de link is met deze syntax opgebouwd: {sqldriver}:{sqlType}://{databaseUrl}/{database}

In dit geval is het: jdbc:mariadb://localhost:3306/amsterdam_api_local.

jdbc staat voor de SQL Driver die gebruikt word, ik raad het aan om altijd jdbc te gebruiken. MariaDB word gebruikt als database (een versie gebaseerd op MySQL). De database url (in dit geval) is localhost:3306, U kunt dit zorgeloos veranderen zolang de url maar verwijst naar de host van de database. Als laatst ziet u "amsterdam_api_local", dit is de naam van de database waar alle data in word opgeslagen. Dit kunt u ook zorgeloos veranderen, maar de database moet wel bestaan als u de server opstart!

### spring.datasource.username
Dit staat voor de naam die nodig is om in te loggen op de database.

### spring.datasource.password
Dit staat voor het wachtwoord die nodig is om in te loggen op de database.

### admin.email
Dit is het email waarmee u kunt inloggen op de website.

### admin.password
Dit is het wachtwoord waarmee u kunt inloggen op de website.

### server.port
Dit is het poort waarop de server draait. Let op! Het poort moet toegankelijk & vrij zijn op het netwerk.

## Handleiding opzetten van interactable scenarios
https://www.youtube.com/watch?v=eaw-L90CeT4

## Handleiding opzetten van website
https://www.youtube.com/watch?v=kmDnwBTbO7k



