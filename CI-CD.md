# Instructies om een Docker Image te Maken en te Publiceren naar GitHub

### Voorbereidingen:

1. **Installeer Docker Desktop:** Zorg ervoor dat je de nieuwste versie van Docker Desktop hebt geïnstalleerd.
2. **Installeer een Git-client:** Bijvoorbeeld Git Bash.
3. **Installeer een teksteditor:** Zoals Visual Studio Code.

![Docker Installatie](https://github.com/ThibeVL/voorlopigITessentials/assets/114235459/106b46c2-7738-4211-b516-1dc167818b4e)

Maak een nieuwe map op je gekozen locatie. Open Git Bash in deze map (rechtermuisknop en selecteer Git Bash Here).

### Haal het Voorbeeldproject op

Voer het volgende commando uit om het project te klonen:
```sh
git clone https://github.com/docker/getting-started-app.git
```

Navigeer naar de file:
```sh
cd getting-started-app```


Je zou de volgende volgorde moeten zien:
 ```getting-started-app/
 package.json
 README.md
 spec/
 src/
 yarn.lock```

## Aanmaken en opzetten van het project

Voer in jouw git bash het volgende uit:
![image](https://github.com/ThibeVL/voorlopigITessentials/assets/114235459/c1ae4ffd-d570-43c5-a42b-6b6fffcb5b35)
```sh touch dockerfile``` : Dit maakt een nieuw bestand aan in het project. In je huidige locatie.

In jouw Visual Studio Code of andere teksteditor, kan je nu naar deze file gaan en het volgende erin steken:
```FROM node:18-alpine
WORKDIR /app
COPY . .
RUN yarn install --production
CMD ["node", "src/index.js"]
EXPOSE 3000
```

In je git bash menu ga je weer een commando moeten uitvoeren, namelijk: 
```sh
docker build -t getting-started ```

dit vertelt Docker om een nieuwe image te bouwen met de tag getting-started vanuit de huidige directory (.).

Voer dan een nieuw commando uit, in de git bash namelijk:
```sh
docker run -dp 127.0.0.1:3000:3000 getting-started```

dit start de container in gedetacheerde modus (-d), met poort 3000 van de container gebonden aan poort 3000 op je lokale machine (-p 127.0.0.1:3000:3000), en gebruikt de getting-started image.


### Browsen naar jouw project

Ga naar http://localhost:3000 in je webbrowser om te controleren of de applicatie draait.

Controleer Docker Desktop om te zien of de container actief is.

Door deze stappen te volgen, creëer je een basis Docker image en start je deze in een container. Dit proces helpt je bij het opzetten van een CI/CD pipeline om automatisch een Docker image te maken en te publiceren naar je GitHub Image Repository.


