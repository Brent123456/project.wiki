# Inleiding Docker
Docker is een platform dat wordt gebruikt voor het bouwen, verzenden en uitvoeren van applicaties in zogenaamde containers. Deze containers zijn lichtgewicht, draagbare en zelfstandige omgevingen die alle benodigde software, bibliotheken en configuraties bevatten om een applicatie uit te voeren. Docker biedt een gestandaardiseerde manier om applicaties te verpakken, te distribueren en te beheren, waardoor het gemakkelijker wordt om softwareontwikkeling en implementatie te stroomlijnen.

# Belangrijkste concepten van Docker

## Containers:

Containers zijn geïsoleerde uitvoeringsomgevingen die alle benodigde componenten van een applicatie bevatten, zoals code, runtime, systeembibliotheken en configuraties. Ze zijn draagbaar en consistent, waardoor applicaties probleemloos kunnen worden uitgevoerd op verschillende omgevingen, van ontwikkeling tot productie.

## Images:
 
Een image is een read-only sjabloon met instructies voor het maken van een container. Het bevat alle benodigde bestanden, bibliotheken en configuraties om een specifieke applicatie of service uit te voeren. Images kunnen worden gebouwd vanuit een Dockerfile of kunnen worden gedownload van Docker Hub.

## Dockerfile:
 
Een Dockerfile is een tekstbestand dat een set instructies bevat voor het bouwen van een Docker-image. Het bevat commando's zoals het selecteren van een basissysteemimage, het installeren van softwarepakketten, het kopiëren van bestanden en het instellen van omgevingsvariabelen. Met Dockerfiles kunnen ontwikkelaars een consistente en reproduceerbare omgeving definiëren voor het bouwen van hun applicaties.

## Docker Hub: 

Docker Hub is een cloudgebaseerd registry-serviceplatform dat wordt gebruikt voor het opslaan, delen en beheren van Docker-images. Het bevat een enorme verzameling openbare images die door de gemeenschap zijn gemaakt en gedeeld. Ontwikkelaars kunnen ook hun eigen private repositories maken op Docker Hub om hun eigen images op te slaan en te delen binnen hun organisatie.

# Installatie-instructies
Om Docker te installeren, volg de officiële installatie-instructies voor uw besturingssysteem:

## Windows:

Ga naar de officiële Docker-website: [Docker for Windows.](https://docs.docker.com/desktop/install/windows-install/)
Download het installatiebestand voor Docker Desktop voor Windows.
Voer het installatieprogramma uit en volg de instructies op het scherm.
Start Docker Desktop nadat de installatie is voltooid.

## Hulpbronnen:

Docker-documentatie: Docker Desktop for Windows.
Docker-communityforums:Docker [Desktop for Windows forum.](https://forums.docker.com/c/docker-desktop-for-windows/48)

## macOS:

Ga naar de officiële Docker-website: Docker for Mac.
Download het installatiebestand voor Docker Desktop voor Mac.
Sleep Docker naar de map Toepassingen in Finder.
Dubbelklik op Docker.app om de installatie te voltooien.

## Hulpbronnen:

Docker-documentatie: Docker Desktop for Mac.
Docker-communityforums:Docker Desktop for Mac forum.

## Linux:

Voor Linux-gebruikers kunnen de installatiestappen variëren afhankelijk van de distributie. Hier zijn de algemene stappen:
Ga naar de officiële Docker-website: Docker for Linux.
Selecteer de documentatie voor jouw specifieke Linux-distributie (bijv. Ubuntu, CentOS, Debian).
Volg de instructies voor het installeren van Docker Engine op jouw Linux-distributie.

## Hulpbronnen:

Docker-documentatie: Docker Engine.
Docker-communityforums: Docker Engine forum.
Voor alle besturingssystemen geldt dat als je problemen ondervindt tijdens het installatieproces, je de officiële Docker-documentatie moet raadplegen en ook de Docker-communityforums kunt bezoeken om hulp te vragen van medegebruikers en experts.

# Basiscommando's

## docker run: Voert een Docker-container uit.

      docker run -d -p 80:80 --name my-webserver my-webserver-image


## docker build: Bouwt een Docker-image vanuit een Dockerfile.

      docker build -t my-webserver-image.


## docker ps: Geeft een lijst van alle actieve Docker-containers.

      docker ps

## docker images: Geeft een lijst van alle Docker-images op uw systeem.

      docker images


# Dockerfile

Een Dockerfile is een script met instructies voor het bouwen van een Docker-image. Hier is een voorbeeld van een eenvoudige Dockerfile die een image bouwt met een eenvoudige webserver:

      FROM node:14
      WORKDIR /app
      COPY package*.json ./
      RUN npm install
      COPY . .
      EXPOSE 80
      CMD ["node", "app.js"]

# Docker Compose

Docker Compose is een hulpmiddel voor het definiëren en uitvoeren van meerdere Docker-containers. Een voorbeeld van een eenvoudig docker-compose.yml-bestand voor het opzetten van een omgeving met meerdere services:

      version: '3'
       services:
       web:
       build: .
       ports:
      - "80:80"
     database:
      image: "postgres:13"
      environment:
      - POSTGRES_USER=myuser
      - POSTGRES_PASSWORD=mypassword
      - POSTGRES_DB=mydatabase


