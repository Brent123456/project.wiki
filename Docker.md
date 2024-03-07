# Inleiding tot Docker

Docker is een open-sourceplatform voor het bouwen, verpakken en uitvoeren van toepassingen in containers. Containers zijn lichtgewicht en kunnen overal worden uitgevoerd, waardoor ze ideaal zijn voor het implementeren van toepassingen in de cloud, on-premises en in containers.

# Belangrijkste concepten van Docker

## Containers: 

Lichtgewicht, zelfstandige, uitvoerbare software-omgevingen die de toepassing en de bijbehorende afhankelijkheden bevatten.

## Images: 

Angepaste bestandenysteemlaag die de basis vormt voor het maken van containers. Images bevatten de software, de runtime, de bibliotheken en de configuratiebestanden die nodig zijn voor de toepassing.

## Dockerfile: 

Een script met instructies voor het bouwen van een Docker-image.

## Docker Hub: Een online opslagplaats voor het delen en beheren van Docker-images.

# Installatie-instructies
Om Docker te installeren, volg de officiële installatie-instructies voor uw besturingssysteem:

[Windows](https://docs.docker.com/docker-for-windows/install/)
[macOS](https://docs.docker.com/docker-for-mac/install/)
[Linux](https://docs.docker.com/engine/install/)
Als u problemen ondervindt bij het installatieproces, raadpleeg dan de [Docker-documentatie](https://docs.docker.com/) voor hulp.

# Basiscommando's

## docker run: Voert een Docker-container uit.
docker run -d -p 80:80 --name my-webserver my-webserver-image

## docker build: Bouwt een Docker-image vanuit een Dockerfile.

docker build -t my-webserver-image .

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
![image](https://github.com/Brent123456/project/assets/147054201/be613ce3-7f0a-4e7d-b819-5d6d9ed316c5)

