# Wat is een mongo database

Wat is MongoDB?
MongoDB is een soort database die gebruikt wordt om gegevens op te slaan. In plaats van gegevens op te slaan in tabellen zoals een traditionele database (bijvoorbeeld zoals in Excel), slaat MongoDB gegevens op in een meer flexibele manier, vergelijkbaar met een lijst of een document. Hier zijn enkele belangrijke punten over MongoDB.

* Document-gebaseerd: In MongoDB worden gegevens opgeslagen in documenten die lijken op JSON (een manier om gegevens te organiseren met sleutel-waarde paren). Stel je een document voor als een lijst met informatie over een persoon, zoals naam, leeftijd en adres.

* Flexibiliteit: MongoDB is heel flexibel omdat elk document anders kan zijn. Dit betekent dat je verschillende soorten informatie kunt opslaan zonder je zorgen te maken over een vast schema. Je kunt bijvoorbeeld een document hebben met de naam en leeftijd van een persoon, en een ander document met naam, leeftijd en telefoonnummer.

* Schaalbaarheid: MongoDB kan gemakkelijk worden uitgebreid als je meer gegevens hebt. Dit betekent dat je de database kunt verdelen over meerdere computers om ervoor te zorgen dat je veel gegevens kunt opslaan en snel kunt verwerken.

* Indexering: MongoDB kan snel informatie vinden door gebruik te maken van indexen. Dit is vergelijkbaar met een index achterin een boek, waarmee je snel de pagina kunt vinden waar iets staat.

* Query-taal: Met MongoDB kun je krachtige zoekopdrachten uitvoeren om precies de gegevens te vinden die je nodig hebt. Je kunt bijvoorbeeld zoeken naar alle personen die ouder zijn dan 18 jaar.

Gebruik: MongoDB wordt veel gebruikt voor moderne applicaties zoals websites en apps die veel gegevens moeten opslaan en snel moeten kunnen veranderen.

In het kort, MongoDB is een moderne en flexibele manier om veel verschillende soorten gegevens op te slaan en snel te vinden, waardoor het ideaal is voor veel toepassingen in de huidige technologie.


# Opstart van MongoDB

Je hebt al in de voorgaande tutorial gezien hoe je een docker project opstart, om MingoDB te gebruiken heb je docker nodig.
Dus start dit al op (De desktop versie).

# Vervolgens:

## Stap 2: Maak een docker-compose.yml Bestand
* Maak een nieuw directory voor je project (bijvoorbeeld mongodb_project) en navigeer ernaartoe in je terminal of command prompt.
* Maak een bestand genaamd docker-compose.yml in dit directory. Dit bestand definieert de services, netwerken en volumes die je nodig hebt voor je project.


Hoe ziet zo een file eruit?
Wel hier is een voorbeeld:

```yaml
version: '3.1'

services:
  mongodb:
    image: mongo:latest
    environment:
      MONGO_INITDB_ROOT_USERNAME: mijnGebruiker
      MONGO_INITDB_ROOT_PASSWORD: mijnWachtwoord
    ports:
      - "27017:27017"
    volumes:
      - mongodb_data:/data/db

volumes:
  mongodb_data:


```

Uitleg over de eigenschappen:
`image: mongo:latest` haalt de meest recente versie van MongoDB uit de Docker Hub.
`environment` sectie definieert de root gebruikersnaam en wachtwoord die je zult gebruiken om toegang te krijgen tot je MongoDB instance.
`ports` geeft aan dat de MongoDB poort (27017) op je container wordt doorgestuurd naar dezelfde poort op je host machine.
`volumes` maakt een persistent volume voor je MongoDB data, zodat je gegevens behouden blijven, zelfs nadat de container is gestopt of verwijderd.

# Opstarten van het project met docker

Open een terminal of promt en navigeer naar de directory waar de docker.yml bestand zich bevindt

Voer vervolgens deze commando uit: `docker-compose up -d`
Dit gaat jouw containers op de achtergrond uitvoeren.

Om dit na te kijken of het wel allemaal werkt doe je dit commando:
`docker-compose ps`

# Interactie met de mongo database

Je voert dit commando uit:
`docker exec -it <container_id_of_naam> mongo -u mijnGebruiker -p`

Vervang <container_id_of_naam> met de daadwerkelijke ID of naam van je MongoDB container. Je kunt deze vinden door docker ps uit te voeren.

Je hebt nu een werkende MongoDB database draaiende in een Docker container, beheerd door Docker Compose.

Dit was het onderdeel MongoDB








![image](https://github.com/ThibeVL/voorlopigITessentials/assets/114235459/39b46951-ca29-4527-ab08-cd18704379d6)
