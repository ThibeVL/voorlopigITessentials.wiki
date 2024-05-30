# **Inleiding tot Docker**

Docker is een tool die het makkelijker maakt om apps te maken, te draaien en te delen door ze in containers te verpakken. Denk aan containers als super flexibele, lichtgewicht doosjes voor je software. Docker wordt gebruikt omdat het je helpt om je app overal te laten werken, net zo makkelijk op je laptop als op een grote server, zonder dat je problemen krijgt omdat de omgeving anders is.

## **Belangrijkste Concepten**

Containers: Dit zijn geïsoleerde plekjes waar je app kan draaien met alles wat het nodig heeft. Het is net als een mini-computer binnen je computer.
Images: De blauwdrukken voor containers. Ze zeggen hoe een container eruit moet zien en welke software erop moet.
Dockerfile: Een receptenboekje voor Docker om te vertellen hoe je image gebouwd moet worden. Je schrijft hierin stap voor stap wat er moet gebeuren.
Docker Hub: Een soort app-winkel voor Docker images. Je kunt hier images vinden die anderen hebben gemaakt of je eigen images delen.
Installatie

## **BASIS INSTALLATIE, beneden op pagina de volledige uitleg!**

Om Docker te installeren, volg je gewoon de stappen op de officiële Docker website voor jouw besturingssysteem (Windows, macOS, Linux). Als je vastloopt, zijn er veel tutorials en forums online waar je hulp kunt krijgen.

1. Bezoek de docker website
2. Kies jouw juiste besturingssyteem 
3. Begin met het volgen van de stappen

Zie link [Docker install](https://docs.docker.com/engine/install/)

### **Basiscommando's**

* `docker run`: Start een container.
* `docker build`: Maakt een image aan van je Dockerfile.
* `docker ps:` Laat zien welke containers op dit moment draaien.
* `docker images`: Laat zien welke images je hebt.

## **Dockerfile**

Een Dockerfile vertelt Docker hoe je app moet worden gebouwd. Een simpel voorbeeld is een webserver starten. Hierin staat bijvoorbeeld welke basisimage je wilt gebruiken en welke commando's er moeten worden uitgevoerd.

## **Docker Compose**

Docker Compose helpt je om met één commando meerdere containers te starten en te beheren. Je beschrijft in een docker-compose.yml bestand hoe je omgeving eruitziet, bijvoorbeeld een webserver samen met een database.


## **VOORBEELD COMPOSER:**
```yaml
 version: '3'
 services:
   web:
     image: mijnwebapp:latest
     ports:
       - "5000:5000"
     depends_on:
       - db
   db:
     image: postgres:latest
     environment:
       POSTGRES_PASSWORD: mijnwachtwoord

```

Port: Kies zelf de port voor jouw website dit betekent localhost:5000 is nu van toepassing om hier naar toe te browsen.
Het depends on db, dus is afhankelijk van de database die db noemt, als je eronder kijkt zie je de database. Je kan hier je wachtwoord makkelijk invullen.


### **Andere voorbeeld commando's**

Start een container van de mijnwebapp image:
`docker run mijnwebapp`

Maakt een Docker image genaamd mijnwebapp van de Dockerfile in de huidige directory:
`docker build -t mijnwebapp .`

Laat alle draaiende containers zien. Gebruik docker ps -a om alle containers te zien, ook de gestopte:
`docker ps`

Laat alle Docker images zien die op je machine staan.
`docker images`





## **DE INSTALLATIE OP DE DRIE SOFTWARE SYSTEMEN**

## **Installatie op Windows**
Bezoek de Docker Website:
Ga naar de [Docker install](https://docs.docker.com/engine/install/) pagina.

Download Docker Desktop:
Klik op de knop om Docker Desktop voor Windows te downloaden.

Installeer Docker Desktop:

Dubbelklik op het gedownloade bestand om het installatieproces te starten.
Volg de installatie-instructies. Tijdens de installatie kan je gevraagd worden om WSL 2 (Windows Subsystem for Linux) te installeren als het nog niet is geïnstalleerd. Dit is vereist voor Docker Desktop.
Start Docker Desktop:
Na de installatie, start Docker Desktop en wacht tot het Docker symbool in je systeemvak aangeeft dat Docker draait.

### **Installatie op macOS**
Bezoek de Docker Website:
Ga naar de [Docker install](https://docs.docker.com/engine/install/) pagina.

Download Docker Desktop:
Klik op de knop om Docker Desktop voor macOS te downloaden.

Installeer Docker Desktop:

Open het gedownloade .dmg bestand.
Sleep het Docker icoon naar de Applications map.
Start Docker Desktop:
Ga naar je Applications map en start Docker. Wacht tot het Docker symbool in je menubalk aangeeft dat Docker draait.



### **Installatie Linux**

Dit is wat complexer, dit is afhankelijk de linux distributie

Dit is voornamelijk met commando's

En belangrijk hiervoor zijn de packages:

* sudo apt-get install
* ca-certificates
* curl
* gnupg
* lsb-release
