# MongoDB Tutorial



##  Inleiding tot MongoDB

MongoDB is een populaire open-source NoSQL-database die gebruik maakt van een document-georiënteerd datamodel. In plaats van tabellen en rijen, zoals in relationele databases, maakt MongoDB gebruik van JSON-achtige documenten met dynamische schema's. Dit maakt het bijzonder geschikt voor toepassingen die snel moeten schalen en grote hoeveelheden ongestructureerde data verwerken.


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




## Deze configuratie doet het volgende:

  *  version: '3.8': Specificeert de versie van het Docker Compose-bestandsformaat.
  *  services: Definieert de services die deel uitmaken van je applicatie. In dit geval is er één service genaamd mongo.
  *  image: mongo:latest: Gebruikt de laatste versie van de officiële MongoDB Docker-afbeelding.
  *  container_name: mongo: Geeft de container een specifieke naam, mongo.
  *  ports: - "27017:27017": Maakt de MongoDB-server beschikbaar op poort 27017.
  *  volumes: - mongo-data:/data/db: Maakt een named volume aan genaamd mongo-data en mount dit op /data/db in de container om data persistent op te slaan.

hier ook een screen dat het aangemaakt is de container

![image](https://github.com/Brent123456/project/assets/147054201/9bc2e2d1-f7ab-47de-a84d-bf5eb0c96010)


en dan ook zie je hier de image ervan

![image](https://github.com/Brent123456/project/assets/147054201/a2006184-b81f-492a-9b5d-b32349c7a946)

# Stap 3: MongoDB starten met Docker Compose

   Voer het volgende commando uit in de directory waar je **'docker-compose.yml'** is opgeslagen:

         docker-compose up -d 



   Dit commando doet het volgende:

   * Downloadt de MongoDB Docker-afbeelding (indien nog niet gedownload).
   * Maakt een container genaamd mongo en start deze in de achtergrond.

# Stap 4: Bevestigen dat MongoDB werkt


   Je kunt controleren of de MongoDB-container draait door het volgende commando uit te voeren:

      docker ps 


   Dit zou een lijst moeten tonen van draaiende containers, inclusief de '**mongo**' container.


# Stap 5: Toegang krijgen tot MongoDB

Je kunt toegang krijgen tot de MongoDB-shell binnen de container met het volgende commando:

        docker exec -it mongo mongo 



# Stap 6: Basisoperaties in MongoDB

  Hier zijn enkele basisoperaties die je kunt uitvoeren in MongoDB nadat je toegang hebt gekregen tot de shell:

## 6.1 Weergeven van databases

Om een lijst van alle databases te zien, gebruik je het commando:

       show dbs

## 6.2 Aanmaken van een database

   Je kunt een nieuwe database aanmaken door de database te selecteren. MongoDB maakt de database aan wanneer je er data in opslaat:

       use mydatabase

## 6.3 Aanmaken van een collectie

Om een nieuwe collectie in de database te maken:

     db.createCollection("mycollection")

## 6.4 Invoegen van documenten

  Om een document in een collectie in te voegen:

       db.mycollection.insertOne({ name: "John", age: 30, city: "New York" })

## 6.5 Vinden van documenten

  Om alle documenten in een collectie te vinden:

       db.mycollection.find()

## 6.6 Updaten van documenten

   Om een document in een collectie bij te werken:

         db.mycollection.updateOne({ name: "John" }, { $set: { age: 31 } })


## 6.7 Verwijderen van documenten

   Om een document uit een collectie te verwijderen:

        db.mycollection.deleteOne({ name: "John" })

