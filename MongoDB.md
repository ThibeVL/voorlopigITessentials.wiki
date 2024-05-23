# Opstart van MongoDB

Je hebt al in de voorgaande tutorial gezien hoe je een docker project opstart, om MingoDB te gebruiken heb je docker nodig.
Dus ga start dit al op.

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
