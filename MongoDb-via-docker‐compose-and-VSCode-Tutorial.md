# Wat is MongoDB?
### MongoDB is een populaire open-source NoSQL-database die gegevens opslaat in JSON-achtige documenten in plaats van traditionele rijen en kolommen.

# Belangrijkste Kenmerken

* Documentgeoriënteerd: Gegevens worden opgeslagen in flexibele, JSON-achtige documenten.
* Flexibel Schema: Verschillende documenten in een collectie kunnen verschillende velden hebben.
* Hoge Prestaties: Ontworpen voor snelle lees- en schrijfoperaties.
* Indexering: Biedt verschillende indexen voor verbeterde zoekprestaties.
# Waarom MongoDB Gebruiken?
* Flexibiliteit: Eenvoudig gegevensmodellen wijzigen zonder database-architectuur te herstructureren.
* Schaalbaarheid: Geschikt voor toepassingen met grote gegevensverwerkingseisen.
* Hoge Prestaties: Ideaal voor real-time toepassingen.
* Snelle Ontwikkeling: Ondersteunt agile ontwikkelmethodologieën.
* Breed Toepasbaar: Gebruikt in contentbeheer, mobiele apps, IoT en real-time analyses.

# Installatie

* ## Stap 1: Download en installeer Docker
Ga naar de Docker-website: [docker.com](docker.com) en download Docker.
Volg de instructies om Docker te installeren.

* ## Stap 2: Maak een map voor je MongoDb project
Maak een nieuwe map op je computer waar je je MongoDb-bestand wilt opslaan.
![mongodbmap](https://github.com/KeanutLS/project/assets/114578445/3e48f9ab-0ca9-4dd2-820e-422f38f4c973)
* ## Stap 3: Maak een bestand genaamd docker-compose.yml
Open je teksteditor (in dit geval Visual Studio Code).
Kopieer en plak de volgende code in het bestand:
version: "3.1"

```services:
  mongo:
    image: mongo
    container_name: mongodb
    restart: always
    ports:
      - 27017:27017
    environment:
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD: password
    volumes:
      - mongo-data:/data/db

volumes:
  mongo-data:
```

Vergeet zeker je wachtwoord en gebruikersnaam niet te veranderen!

* ## Stap 4: Start je Mongo container
Open een terminal of opdrachtprompt.
Navigeer naar de map waarin je docker-compose.yml bestand staat.

Voer het volgende commando uit:

`docker-compose up -d
`
* ## Stap 5: download de extensie in Visual Studio Code

download de MongoDB for VS Code extensie

![mongo extension](https://github.com/KeanutLS/project/assets/114578445/d901e9b3-00ad-4aee-85be-f66fef1ae05b)

* ## Stap 6: inloggen via de extension
nadat je de extensie start staat die aan de zijkant van je scherm samen met ander extensie, open deze extensie en klik op add connection,  dan krijg je dit scherm:

![image](https://github.com/KeanutLS/project/assets/114578445/18b5bd32-92c8-49ca-8ef4-d111ed907afa)

klik nu op Open form in de Advanced Connection Settings

voer nu je gegevens in in het authentication tab.
![image](https://github.com/KeanutLS/project/assets/114578445/689116ad-e066-4e94-923c-4591dd389fcd)

* ## Stap 7: maak je database

nu je ingelogt hebt, kan je via javascript je eigen database beheren, klik op Create New Playground
![image](https://github.com/KeanutLS/project/assets/114578445/686fefd3-7308-434d-a696-6497b589b10a)

Hier zie je de MongoDb template zelf, je kan de documentatie vinden op [// https://www.mongodb.com/docs/mongodb-vscode/playgrounds/](// https://www.mongodb.com/docs/mongodb-vscode/playgrounds/)

# Einde turial
