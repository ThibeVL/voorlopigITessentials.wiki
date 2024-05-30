# Instructies om een Docker Image te Maken en te Publiceren naar GitHub
### Voorbereidingen:

Installeer de nieuwste versie van Docker Desktop.
Installeer een Git-client.
(Voorbeeldfoto: 
![image](https://github.com/ThibeVL/voorlopigITessentials/assets/114235459/106b46c2-7738-4211-b516-1dc167818b4e)
)

Zorg voor een IDE of teksteditor (bijv. Visual Studio Code).

Maak eerst een folder op jouw gekozen locatie aan, doe hier git bash op. (Rechtermuisknop op de map en dan git bash kiezen)

### Haal het voorbeeldproject op
Voer het git commando uit:
`git clone https://github.com/docker/getting-started-app.git`

Navigeer naar de file:
`cd getting-started-app`


Je zou de volgende volgorde moeten zien:
 getting-started-app/
 package.json
 README.md
 spec/
 src/
 yarn.lock

Voer in jouw git bash het volgende uit:
![image](https://github.com/ThibeVL/voorlopigITessentials/assets/114235459/c1ae4ffd-d570-43c5-a42b-6b6fffcb5b35)
`touch dockerfile` : Dit maakt een nieuw bestand aan in het project.

In jouw Visual Studio Code of andere teksteditor, kan je nu naar deze file gaan en het volgende erin steken:
```FROM node:18-alpine
WORKDIR /app
COPY . .
RUN yarn install --production
CMD ["node", "src/index.js"]
EXPOSE 3000
```

In je git bash menu ga je weer een commando moeten uitvoeren, namelijk: 
`docker build -t getting-started `



Voer dan een nieuw commando uit, in de git bash namelijk:
`docker run -dp 127.0.0.1:3000:3000 getting-started`







