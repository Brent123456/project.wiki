# Drupal CMS Tutorial

## Inleiding tot Drupal
Drupal is een krachtig open-source content management systeem (CMS) dat wordt gebruikt voor het bouwen van verschillende soorten websites, variërend van persoonlijke blogs tot grote bedrijfsportals. Gekozen vanwege zijn flexibiliteit, schaalbaarheid.

## Belangrijkste concepten van Drupal
###  **Editors**: 
Drupal biedt een gebruiksvriendelijke editor waarmee inhoudsbeheerders gemakkelijk inhoud kunnen maken en bewerken zonder dat ze technische kennis nodig hebben.

### **Achterliggende programmeertaal**: 
Drupal is gebaseerd op PHP en maakt gebruik van een relationele database (vaak MySQL of PostgreSQL) voor het opslaan van inhoud en configuratiegegevens.

Populaire websites die Drupal gebruiken: Enkele bekende websites die Drupal gebruiken zijn The Economist, NASA, Tesla, en Harvard University.

## Opstart-instructies via Docker

### **Stap 1:** Installeer Docker
Volg de installatie-instructies voor Docker zoals eerder beschreven in de Docker-tutorial.

### **Stap 2:** Docker image voor Drupal
Om Drupal via Docker te draaien, kunnen we gebruik maken van de officiële Drupal Docker image. Voer het volgende commando uit in de terminal:

bash

     docker run --name my-drupal -p 8080:80 -d drupal

Dit commando draait een Docker-container genaamd "my-drupal" op poort 8080 van uw lokale machine.

### **Stap 3:** Toegang tot Drupal

Open uw webbrowser en ga naar 'http://localhost:8080' om de Drupal-installatiepagina te bekijken. Volg de instructies op het scherm om Drupal te installeren en te configureren.

## **Tip**: 
veel van de CMS Docker images voorzien een docker-compose configuratie waarmee je alles in 1 keer opstart.

## Hulpbronnen voor problemen
* Drupal-documentatie
* [Drupal Stack Exchange](https://drupal.stackexchange.com/)
*  Drupal Forum

## cv pagina met Drupal

### Stappen om mijn cv pagina te maken

1. **Installatie van Drupal via Docker**: Zoals eerder beschreven, installeer Drupal met behulp van Docker.

2. **Configuratie van Drupal**: Volg de installatiewizard om Drupal te configureren. Maak een databaseverbinding en stel de basisconfiguraties in.

3. **Selecteer een thema**: Kies een geschikt thema voor jouw cv-website. Je kunt kiezen uit de beschikbare thema's of een aangepast thema maken.

4. **Inhoud toevoegen**: Maak inhoudstypen aan voor je cv-onderdelen, zoals ervaring, opleiding, vaardigheden, enzovoort. Voeg vervolgens de bijbehorende 
   inhoud toe.

5. **Opmaak en styling**: Gebruik de ingebouwde WYSIWYG-editor om de inhoud op te maken en pas de styling aan volgens jouw voorkeuren.

6. **Toevoegen van modules**: Installeer eventueel extra modules die nodig zijn voor extra functionaliteit, zoals een contactformulier of sociale media- 
   integratie.

## Screenshot

**Hier is een Screenshot van Mijn cv-pagina met Drupal**:

### Eindresultaat: 


![Schermafbeelding 2024-03-21 104425](https://github.com/Brent123456/project/assets/147054201/fe6fe4e6-1d3b-43de-9474-4aeb031078c6)






