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

![image](https://github.com/Brent123456/project/assets/147054201/52620238-7229-401c-a055-b082d36b9651)


## docker build: Bouwt een Docker-image vanuit een Dockerfile.

![image](https://github.com/Brent123456/project/assets/147054201/bf55ecb4-ac1e-4a0d-99a4-e2edb31c90e1)


## docker ps: Geeft een lijst van alle actieve Docker-containers.

![image](https://github.com/Brent123456/project/assets/147054201/2f206980-d39e-47bd-a33d-cb19a9152608)


## docker images: Geeft een lijst van alle Docker-images op uw systeem.

![image](https://github.com/Brent123456/project/assets/147054201/e4cb96d3-d770-40e1-9b2c-fe9f08109bc8)

# Dockerfile

Een Dockerfile is een script met instructies voor het bouwen van een Docker-image. Hier is een voorbeeld van een eenvoudige Dockerfile die een image bouwt met een eenvoudige webserver:

![image](https://github.com/Brent123456/project/assets/147054201/be87a4ac-9c66-4d1b-94c9-45dd42e5fe9c)

# Docker Compose

Docker Compose is een hulpmiddel voor het definiëren en uitvoeren van meerdere Docker-containers. Een voorbeeld van een eenvoudig docker-compose.yml-bestand voor het opzetten van een omgeving met meerdere services:

![image](https://github.com/Brent123456/project/assets/147054201/b2476666-1347-447a-9850-efa86166710f)


