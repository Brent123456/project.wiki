# Docker Tutorial
## Inleiding tot Docker
Docker is een open-source platform dat wordt gebruikt om applicaties te ontwikkelen, te verpakken en uit te voeren in containers. Containers zijn lichtgewicht en draagbaar, waardoor applicaties consistent kunnen worden uitgevoerd in verschillende omgevingen, zoals ontwikkelingsmachines, testomgevingen en productieomgevingen.

## Belangrijkste concepten van Docker
Containers: Een container is een uitvoerbare eenheid waarin een toepassing samen met de bijbehorende runtime, bibliotheken en afhankelijkheden is verpakt.

### Images: 
Een image is een lichtgewicht, stand-alone, uitvoerbare softwarepakket dat alles bevat wat nodig is om een ​​bepaalde applicatie uit te voeren, inclusief de code, runtime, bibliotheken, omgevingsvariabelen en configuratiebestanden.

Hier is ook nog een screenshot van wanneer je ziet als je een image hebt aangemaakt op docker
![image](https://github.com/Brent123456/project/assets/147054201/71403fb3-95e0-485c-b28f-3242eb51482d)


### Dockerfile: 
Een Dockerfile is een tekstbestand met instructies voor het bouwen van Docker-images. Het definieert de omgeving waarin de container zal worden uitgevoerd.

### Docker Hub: 
Docker Hub is een cloudgebaseerde service voor het delen van Docker-images. Het biedt een gecentraliseerde bron voor het vinden en delen van containerimages.

## Installatie-instructies
### Installatie op Windows
Ga naar de Docker Hub-website en download Docker Desktop voor Windows.
Dubbelklik op het gedownloade installatiebestand en volg de instructies op het scherm om Docker Desktop te installeren.
Na de installatie start u Docker Desktop en volgt u de instructies om het Docker-systeem te initialiseren.
### Installatie op macOS
Ga naar de Docker Hub-website en download Docker Desktop voor macOS.
Dubbelklik op het gedownloade installatiebestand en sleep Docker naar de map Toepassingen.
Open Docker vanuit de map Toepassingen en volg de instructies om Docker te starten en het Docker-systeem te initialiseren.
### Installatie op Linux
Voor Linux distributies, raadpleeg de officiële Docker-documentatie voor Linux.

## Bronnen voor hulp
Docker-documentatie
Docker-forums
[Stack Overflow](https://stackoverflow.com/questions/tagged/docker)

## Basiscommando's
Hier zijn enkele basis Docker-commando's en hun functies:

* docker run: Hiermee kunt u een container uitvoeren op basis van een image.
* docker build: Hiermee kunt u een Docker-image bouwen vanuit een Dockerfile.
* docker ps: Toont een lijst van actieve containers.
* docker images: Toont een lijst van beschikbare images op uw systeem.

## Hoe te gebruiken
* Om een container uit te voeren: docker run <image-naam>
* Om een image te bouwen: docker build -t <image-naam> .
* Om actieve containers te bekijken: docker ps
* Om beschikbare images te bekijken: docker images

## Dockerfile
Een Dockerfile is een tekstbestand dat de stappen definieert die nodig zijn om een Docker-image te bouwen. Hier is een voorbeeld Dockerfile:

Dockerfile

     FROM node:14

     # Stel de werkdirectory in
     WORKDIR /app

     # Kopieer package.json en package-lock.json naar de werkdirectory
     COPY package*.json ./

     # Installeer afhankelijkheden
     RUN npm install

     # Kopieer de rest van de applicatie
     COPY . .

     # Blootstellen van poort 3000
     EXPOSE 3000

     # Start de applicatie
     CMD ["npm", "start"]

Om dit Dockerfile te gebruiken, plaatst u het in de map van uw project en voert u het docker build commando uit.

## Docker Compose
Docker Compose is een tool voor het definiëren en uitvoeren van multi-container Docker-applicaties. Hier is een voorbeeld van een docker-compose.yml-bestand:

yaml

    version: '3'
     services:
      web:
       image: nginx:latest
        ports:
         - "8080:80"
       db:
         image: mysql:5.7
         environment:
          MYSQL_ROOT_PASSWORD: example

Dit docker-compose.yml-bestand definieert twee services: een webserver met Nginx en een MySQL-database. Het bestand kan worden uitgevoerd met het docker-compose up commando.