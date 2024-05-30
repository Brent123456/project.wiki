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

**Stappen om een nieuwe pagina aan te maken in Drupal**

# Stap 1: Inhoud toevoegen

 Klik links boven op "Inhoud":

![image](https://github.com/Brent123456/project/assets/147054201/d083cfb2-6b1a-4770-84c8-fb5164e1806e)

Dit brengt je naar de inhoudsbeheerpagina.

Klik op "Inhoud toevoegen":

![image](https://github.com/Brent123456/project/assets/147054201/39d9dc73-7278-402b-aee2-50f0e620c1da)


Je ziet een lijst met verschillende inhoudstypen die je kunt aanmaken.
Selecteer "Eenvoudige pagina":

![image](https://github.com/Brent123456/project/assets/147054201/9d9b07ec-e1b6-4607-b0ac-48fa260aeae8)

Dit opent een formulier waarin je de details van je nieuwe pagina kunt invoeren.

# Stap 2: Vul de details van de pagina in

![image](https://github.com/Brent123456/project/assets/147054201/52dd2536-165f-4a80-84bd-7d8e75212ba1)

Vul hier de inhoud van je pagina in. Dit kan tekst zijn, zoals je professionele samenvatting, werkervaring, opleiding, vaardigheden, enzovoort.
Gebruik de WYSIWYG-editor om de tekst op te maken (vetgedrukt, cursief, lijsten, koppelingen, enz.).

# Stap 3: Pagina opslaan
Klik op "Opslaan":
Dit slaat de nieuwe pagina op en maakt deze beschikbaar op je website.

## Screenshot

**Hier is een Screenshot van Mijn cv-pagina met Drupal**:

### Eindresultaat: 


![Schermafbeelding 2024-03-21 104425](https://github.com/Brent123456/project/assets/147054201/fe6fe4e6-1d3b-43de-9474-4aeb031078c6)






