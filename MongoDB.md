# inleiding
## Wat is NoSQL?
NoSQL is een term die een breed scala aan databases beschrijft die zijn ontworpen om verschillende gegevensmodellen te ondersteunen dan de traditionele relationele databases (RDBMS). NoSQL-databases zijn meestal schema-vrij, flexibel en ontworpen om schaalbaarheid en hoge prestaties te bieden bij het omgaan met grote hoeveelheden gestructureerde, semi-gestructureerde en ongestructureerde gegevens. 

### Enkele kenmerken van NoSQL-databases zijn:

* **Flexibele Schema's:** Geen vooraf gedefinieerde schema's, waardoor ontwikkelaars dynamisch gegevensmodellen kunnen aanpassen zonder downtime.

* **Horizontale Schaling:** Eenvoudig schaalbaar over meerdere servers.

* **Hoge Prestaties:** Geoptimaliseerd voor lees- en schrijfbewerkingen met lage latentie.

* **Gevarieerde Gegevensmodellen:** Ondersteuning voor documentgeoriënteerde, kolomgebaseerde, grafgeoriënteerde en sleutel-waarde (key-value) opslag.

## Wat is MongoDB?
MongoDB is een populaire open-source NoSQL-database die zich richt op het documentgeoriënteerde gegevensmodel. Het werd oorspronkelijk ontwikkeld door 10gen (nu MongoDB Inc.) en werd voor het eerst uitgebracht in 2009. MongoDB maakt gebruik van een JSON-achtige formaat genaamd BSON (Binary JSON) voor de opslag en uitwisseling van gegevens.

### Belangrijkste Kenmerken van MongoDB:

* **Documentgeoriënteerd:** Gegevens worden opgeslagen in flexibele, JSON-achtige documenten, wat betekent dat de structuur van gegevens in een enkel document kan variëren.

* **Horizontale Schaling:** Ondersteunt sharding, een methode om gegevens te verdelen over meerdere machines om schaalbaarheid en prestaties te verbeteren.

* **Rijke Querytaal:** Biedt een krachtige query- en aggregatietaal waarmee complexe gegevensmanipulatie mogelijk is.

* **Indexering:** Ondersteunt diverse indexeringstechnieken voor snellere zoekopdrachten.

* **Replika Sets:** Zorgt voor hoge beschikbaarheid en failover door middel van automatische replicatie van gegevens over meerdere servers.

## Toepassingen van MongoDB en NoSQL

### NoSQL-databases zoals MongoDB worden vaak gebruikt in situaties waar traditionele relationele databases niet optimaal zijn, zoals:

* Big Data en Real-time Analytics: Voor het verwerken van grote hoeveelheden gegevens in real-time, zoals klikstreams, sensorgegevens en logbestanden.
* Content Management Systemen: Voor het beheren van ongestructureerde en semi-gestructureerde inhoud zoals artikelen, blogposts en multimedia-inhoud.
* Mobiele en Webapplicaties: Voor het leveren van dynamische en gepersonaliseerde gebruikerservaringen die snel moeten reageren op gebruikersinteracties.
* Internet of Things (IoT): Voor het verzamelen, opslaan en analyseren van gegevens afkomstig van verbonden apparaten.

## Installeer MongoDB: 
Het opzetten van een MongoDB-database via Docker Compose kan inderdaad eenvoudig worden gedaan. Hier is een stapsgewijs plan om dit te bereiken:

### Stap 1: Installeren van Docker en Docker Compose
Voordat je begint, zorg ervoor dat Docker en Docker Compose geïnstalleerd zijn op je systeem. Je kunt de installatie-instructies vinden op de officiële websites van Docker en Docker Compose.

### Stap 2: Maak een projectdirectory
Maak een nieuwe directory voor je project waarin je de Docker Compose configuratiebestanden zult plaatsen.


![Screenshot 2024-06-09 184545](https://github.com/AnthonyMohameducll/project/assets/113981169/56445c42-3db0-4011-8838-7aeea30085e4)

mkdir my-mongo-project
cd my-mongo-project
Stap 3: Maak een docker-compose.yml bestand
In je projectdirectory, maak een bestand genaamd docker-compose.yml en open dit in je favoriete teksteditor. Voeg de volgende configuratie toe:

![Screenshot 2024-06-09 184733](https://github.com/AnthonyMohameducll/project/assets/113981169/604b2205-863b-40c6-801f-bad85b9ba8bd)


**Uitleg van de docker-compose.yml:**

version: Specificeert de versie van de Docker Compose.

services: Definieert de services die Docker Compose zal opzetten.

mongo: De naam van de service.

image: De Docker image die gebruikt zal worden (in dit geval de laatste MongoDB image).

container_name: De naam van de container.

ports: Forward de poort 27017 van de container naar de host.

environment: Omgevingsvariabelen voor de MongoDB-initialisatie, zoals de root gebruikersnaam en wachtwoord.

volumes: Mount een volume om de data persistent te houden.

volumes: Definieert een named volume om de data op te slaan buiten de container.


Stap 4: Start de MongoDB-service
Om de MongoDB-service te starten, gebruik je het volgende commando in je projectdirectory:



`docker-compose up -d`

Het -d flag zorgt ervoor dat de containers in de achtergrond draaien.

![Screenshot 2024-06-09 184912](https://github.com/AnthonyMohameducll/project/assets/113981169/8dc9f154-b0c3-4f5b-b149-b4ced91d1615)


### Stap 5: Verifieer dat de MongoDB-service draait
Je kunt controleren of de MongoDB-container draait met het volgende commando:



`docker ps`

Je zou een lijst moeten zien met draaiende containers, waaronder de MongoDB-container.

![Screenshot 2024-06-09 184944](https://github.com/AnthonyMohameducll/project/assets/113981169/87190e55-f96b-490a-994f-f8a60a7844e1)

### Stap 6: Verbinden met MongoDB
Nu kun je verbinden met je MongoDB-database. Dit kan vanuit een applicatie of met een tool zoals mongo shell, MongoDB Compass of een andere MongoDB client.

Gebruik bijvoorbeeld mongo shell:


`mongo --host localhost --port 27017 -u root -p example`

Optioneel: Stoppen en verwijderen van de MongoDB-container
Om de MongoDB-container te stoppen, gebruik je:

`docker compose down`


### Conclusie
Met deze stappen heb je een MongoDB-database opgezet via Docker Compose. Deze setup maakt het eenvoudig om MongoDB-containers te beheren en biedt een flexibele en herhaalbare manier om een database-omgeving te creëren.

# Handleiding: Back-up maken van je MongoDB-database met Docker
Het maken van een back-up van je MongoDB-database is cruciaal om je data veilig te houden. Met Docker en Docker Compose kan dit eenvoudig worden uitgevoerd. Hieronder volgt een stapsgewijze handleiding:

Stap 1: Maak een back-up directory
Maak een directory aan op je host waar de back-up bestanden worden opgeslagen.



![Screenshot 2024-06-09 191350](https://github.com/AnthonyMohameducll/project/assets/113981169/4614229b-5cf3-43e5-8ed0-337eabce239e)

bash
Code kopiëren
mkdir -p ~/mongo-backups
![Screenshot 2024-06-09 191239](https://github.com/AnthonyMohameducll/project/assets/113981169/755a507c-eac4-46ea-baf4-44825352197b)
Stap 2: Gebruik het mongodump commando
Het mongodump commando wordt gebruikt om een back-up te maken van de MongoDB-database. Dit commando kan worden uitgevoerd in een Docker-container die toegang heeft tot de MongoDB-service.

Voer het volgende commando uit om een back-up te maken:


`docker exec -t mongodb mongodump --out /data/db-backup --username root --password example --authenticationDatabase admin`
![Screenshot 2024-06-09 191312](https://github.com/AnthonyMohameducll/project/assets/113981169/04d8ffef-b5ef-40f8-8d63-6579439b13cf)
Uitleg van het commando:

docker exec -t mongodb: Voert een commando uit in de draaiende MongoDB-container genaamd mongodb.
mongodump --out /data/db-backup: Maakt een dump van de database en slaat deze op in de /data/db-backup directory binnen de container.
--username root --password example: Gebruikt de opgegeven gebruikersnaam en wachtwoord voor authenticatie.
--authenticationDatabase admin: Geeft aan welke database moet worden gebruikt voor authenticatie (meestal admin).
Stap 3: Kopieer de back-up naar de host
Gebruik het docker cp commando om de back-up bestanden van de container naar je host over te brengen:

`docker cp mongodb:/data/db-backup ~/mongo-backups`
![Screenshot 2024-06-09 191335](https://github.com/AnthonyMohameducll/project/assets/113981169/115876e4-3ce0-4ea8-bbd4-aa2845d8b85a)
Uitleg van het commando:

docker cp mongodb:/data/db-backup ~/mongo-backups: Kopieert de /data/db-backup directory uit de mongodb container naar de ~/mongo-backups directory op je host.
Stap 4: Verifieer de back-up
Controleer of de back-up bestanden correct zijn gekopieerd naar je host:


`ls ~/mongo-backups/db-backup`

![Screenshot 2024-06-09 191335](https://github.com/AnthonyMohameducll/project/assets/113981169/1935b180-0bbf-4f8d-ad27-24ab87a1af78)

Je zou de back-up bestanden moeten zien in de db-backup directory.

Met deze stappen heb je geleerd hoe je een back-up kunt maken van je MongoDB-database die draait in een Docker-container. Dit proces zorgt ervoor dat je belangrijke data veilig wordt opgeslagen en kan worden hersteld in geval van verlies of corruptie.

Met deze handleiding ben je in staat om eenvoudig en effectief back-ups te maken van je MongoDB-database, waardoor je data beter beschermd is tegen onverwachte problemen.
# belangrijke commando's
Databases Weergeven
Om alle beschikbare databases op de MongoDB-server weer te geven, gebruik je het show dbs-commando.
`show dbs`

Een Database Gebruiken
Om naar een specifieke database te schakelen, gebruik je het use <db>-commando. Vervang <db> door de naam van de database die je wilt gebruiken.
`use mijnDatabase`

Gegevens Opvragen
Om gegevens uit een MongoDB-collectie te lezen, moet je de database opvragen. De meest voorkomende manier om gegevens in MongoDB op te vragen, is door de .find()-methode te gebruiken. Hier zijn enkele voorbeelden:



`db.listingsAndReviews.find()`
### Documeten met Specifieke Criteria Vinden

Documenten waar de borough "Brooklyn" is:


db.listingsAndReviews.find({borough: "Brooklyn"})
Documenten waar de borough "Brooklyn" en de cuisine "Caribbean" is:



`db.listingsAndReviews.find({borough: "Brooklyn", cuisine: "Caribbean"})`
Documenten met de postcode "11231":

`db.listingsAndReviews.find({zipcode: "11231"})`
Documenten met Ingebedde Velden Vinden

Documenten waar de postcode van het adres "11231" is:
`db.listingsAndReviews.find({"address.zipcode": "11231"})`


Documenten waar de restaurant_id groter is dan "50000000":
`db.listingsAndReviews.find({restaurant_id: { $gt: "50000000" }})`


Documenten waar de straat van het adres de letter "C" bevat:
`db.listingsAndReviews.find({ "address.street": { $lte: "C" }})`

### Documenten Sorteren

Documenten waar de cuisine "Spanish" is, gesorteerd op naam in oplopende volgorde:

 `db.listingsAndReviews.find({cuisine: "Spanish"}).sort({name: 1})`
Documenten waar de borough "Queens" is, gesorteerd op postcode van het adres in aflopende volgorde:

`db.listingsAndReviews.find({borough: "Queens"}).sort({"address.zipcode": -1})`
Specifieke Velden Projecteren

Documenten waar de borough "Bronx" is, en alleen de naam en cuisine velden weergeven:

`db.listingsAndReviews.find({borough: "Bronx"}, {name: 1, cuisine: 1})`
Optionele Commando's

Met deze commando's kun je efficiënt communiceren met en gegevens opvragen uit je MongoDB-databases.
