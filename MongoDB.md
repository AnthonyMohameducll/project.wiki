# inleiding
## Wat is NoSQL?
NoSQL is een term die een breed scala aan databases beschrijft die zijn ontworpen om verschillende gegevensmodellen te ondersteunen dan de traditionele relationele databases (RDBMS). NoSQL-databases zijn meestal schema-vrij, flexibel en ontworpen om schaalbaarheid en hoge prestaties te bieden bij het omgaan met grote hoeveelheden gestructureerde, semi-gestructureerde en ongestructureerde gegevens. Enkele kenmerken van NoSQL-databases zijn:

Flexibele Schema's: Geen vooraf gedefinieerde schema's, waardoor ontwikkelaars dynamisch gegevensmodellen kunnen aanpassen zonder downtime.
Horizontale Schaling: Eenvoudig schaalbaar over meerdere servers.
Hoge Prestaties: Geoptimaliseerd voor lees- en schrijfbewerkingen met lage latentie.
Gevarieerde Gegevensmodellen: Ondersteuning voor documentgeoriënteerde, kolomgebaseerde, grafgeoriënteerde en sleutel-waarde (key-value) opslag.

## Wat is MongoDB?
MongoDB is een populaire open-source NoSQL-database die zich richt op het documentgeoriënteerde gegevensmodel. Het werd oorspronkelijk ontwikkeld door 10gen (nu MongoDB Inc.) en werd voor het eerst uitgebracht in 2009. MongoDB maakt gebruik van een JSON-achtige formaat genaamd BSON (Binary JSON) voor de opslag en uitwisseling van gegevens.

### Belangrijkste Kenmerken van MongoDB:

Documentgeoriënteerd: Gegevens worden opgeslagen in flexibele, JSON-achtige documenten, wat betekent dat de structuur van gegevens in een enkel document kan variëren.
Horizontale Schaling: Ondersteunt sharding, een methode om gegevens te verdelen over meerdere machines om schaalbaarheid en prestaties te verbeteren.
Rijke Querytaal: Biedt een krachtige query- en aggregatietaal waarmee complexe gegevensmanipulatie mogelijk is.
Indexering: Ondersteunt diverse indexeringstechnieken voor snellere zoekopdrachten.
Replika Sets: Zorgt voor hoge beschikbaarheid en failover door middel van automatische replicatie van gegevens over meerdere servers.
Toepassingen van MongoDB en NoSQL
NoSQL-databases zoals MongoDB worden vaak gebruikt in situaties waar traditionele relationele databases niet optimaal zijn, zoals:

Big Data en Real-time Analytics: Voor het verwerken van grote hoeveelheden gegevens in real-time, zoals klikstreams, sensorgegevens en logbestanden.
Content Management Systemen: Voor het beheren van ongestructureerde en semi-gestructureerde inhoud zoals artikelen, blogposts en multimedia-inhoud.
Mobiele en Webapplicaties: Voor het leveren van dynamische en gepersonaliseerde gebruikerservaringen die snel moeten reageren op gebruikersinteracties.
Internet of Things (IoT): Voor het verzamelen, opslaan en analyseren van gegevens afkomstig van verbonden apparaten.

## Installeer MongoDB: 
Download en installeer MongoDB vanaf de [officiële MongoDB-website](https://www.mongodb.com/try/download/community).
Start de MongoDB-server: Voer het mongod-commando uit in je terminal om de MongoDB-server te starten.
Open MongoDB Shell: Open een nieuwe terminalvenster en typ mongosh om de MongoDB Shell te starten.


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
javascript
Code kopiëren
db.listingsAndReviews.find({borough: "Brooklyn"})
Documenten waar de borough "Brooklyn" en de cuisine "Caribbean" is:
javascript
Code kopiëren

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
