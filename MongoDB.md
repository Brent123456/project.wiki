# Stap 1: Installatie van Docker en Docker Compose

## 1.1 Docker installeren

   Voordat je begint, moet Docker op je systeem geïnstalleerd zijn. Volg de installatie-instructies voor jouw besturingssysteem:

   • **Ubuntu:**

         sudo apt update 
         sudo apt install docker.io
         sudo systemctl start docker
         udo systemctl enable docker 


   •**macOS:** Download en installeer Docker Desktop van de officiële website.

   •**Windows:** Download en installeer Docker Desktop van de officiële website.

## 1.2 Docker Compose installeren

   Docker Compose kan samen met Docker Desktop worden geïnstalleerd op macOS en Windows. Voor Linux kun je de volgende stappen volgen:

   •**Linux:**


        sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose 
        sudo chmod +x /usr/local/bin/docker-compose 
# Stap 2: Creëren van een Docker Compose-bestand

  Maak een bestand met de naam '**docker-compose.yml**' in je projectdirectory en voeg de volgende configuratie toe:


      version: '3.8' 
       services: 
        mongo:
           image: mongo:latest 
           container_name: mongo 
           ports: 
             - "27017:27017" 
           volumes: 
             - mongo-data:/data/db 

        volumes: 
         mongo-data: 


# Stap 3: MongoDB starten met Docker Compose

   Voer het volgende commando uit in de directory waar je **'docker-compose.yml'** is opgeslagen:

         docker-compose up -d 



   Dit commando downloadt de MongoDB Docker-afbeelding (indien nog niet gedownload), 
   maakt een container en start deze in de achtergrond.


# Stap 4: Bevestigen dat MongoDB werkt


   Je kunt controleren of de MongoDB-container draait door het volgende commando uit te voeren:

      docker ps 


   Dit zou een lijst moeten tonen van draaiende containers, inclusief de '**mongo**' container.


# Stap 5: Toegang krijgen tot MongoDB

Je kunt toegang krijgen tot de MongoDB-shell binnen de container met het volgende commando:
sh
Code kopiëren
docker exec -it mongo mongo 
Stap 6: Documentatie toevoegen aan de Wiki
Documenteer de bovenstaande stappen in je project-Wiki. Hier is een voorbeeld van hoe je de documentatie kunt structureren:
________________________________________
MongoDB opzetten en beheren met Docker Compose
Installatie
Docker Installeren
Ubuntu:
sh
Code kopiëren
sudo apt update sudo apt install docker.io sudo systemctl start docker sudo systemctl enable docker 
macOS:
•	Download en installeer Docker Desktop van de officiële website.
Windows:
•	Download en installeer Docker Desktop van de officiële website.
Docker Compose Installeren
Linux:
sh
Code kopiëren
sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose sudo chmod +x /usr/local/bin/docker-compose 
Docker Compose Configuratie
Maak een bestand genaamd docker-compose.yml met de volgende inhoud:
yaml
Code kopiëren
version: '3.8' services: mongo: image: mongo:latest container_name: mongo ports: - "27017:27017" volumes: - mongo-data:/data/db volumes: mongo-data: 
MongoDB Container starten
Gebruik het volgende commando om de MongoDB-container te starten:
sh
Code kopiëren
docker-compose up -d 
Controleren of MongoDB draait
Controleer de draaiende containers met:
sh
Code kopiëren
docker ps 
Toegang krijgen tot de MongoDB Shell
Verbind met de MongoDB-shell in de container:
sh
Code kopiëren
docker exec -it mongo mongo 

