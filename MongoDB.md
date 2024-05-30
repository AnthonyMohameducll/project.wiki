MongoDB Documentatie
Deze documentatie is gebaseerd op de cursus die ik heb gevolgd bij Codecademy over MongoDB.

Starten
MongoDB Shell, ook bekend als mongosh, is een interactieve JavaScript-shell voor MongoDB. Het biedt een commandoregelinterface om met MongoDB-instanties te communiceren. Om mongosh te gebruiken, volg je de volgende stappen:

Installeer MongoDB: Download en installeer MongoDB vanaf de [officiële MongoDB-website](https://www.mongodb.com/try/download/community).
Start de MongoDB-server: Voer het mongod-commando uit in je terminal om de MongoDB-server te starten.
Open MongoDB Shell: Open een nieuwe terminalvenster en typ mongosh om de MongoDB Shell te starten.
Commando's
Databases Weergeven
Om alle beschikbare databases op de MongoDB-server weer te geven, gebruik je het show dbs-commando.

shell
Code kopiëren
show dbs
Een Database Gebruiken
Om naar een specifieke database te schakelen, gebruik je het use <db>-commando. Vervang <db> door de naam van de database die je wilt gebruiken.

shell
Code kopiëren
use mijnDatabase
Gegevens Opvragen
Om gegevens uit een MongoDB-collectie te lezen, moet je de database opvragen. De meest voorkomende manier om gegevens in MongoDB op te vragen, is door de .find()-methode te gebruiken. Hier zijn enkele voorbeelden:

Alle Documenten in een Collectie Vinden

javascript
Code kopiëren
db.listingsAndReviews.find()
Documenten met Specifieke Criteria Vinden

Documenten waar de borough "Brooklyn" is:
javascript
Code kopiëren
db.listingsAndReviews.find({borough: "Brooklyn"})
Documenten waar de borough "Brooklyn" en de cuisine "Caribbean" is:
javascript
Code kopiëren

`db.listingsAndReviews.find({borough: "Brooklyn", cuisine: "Caribbean"})`
Documenten met de postcode "11231":
javascript
Code kopiëren

`db.listingsAndReviews.find({zipcode: "11231"})`
Documenten met Ingebedde Velden Vinden

Documenten waar de postcode van het adres "11231" is:
javascript
Code kopiëren
db.listingsAndReviews.find({"address.zipcode": "11231"})
Documenten Vinden met een ID Groter dan een Specifieke Waarde

Documenten waar de restaurant_id groter is dan "50000000":
javascript
Code kopiëren
`db.listingsAndReviews.find({restaurant_id: { $gt: "50000000" }})`
Documenten Vinden die een Specifieke Letter Bevatten

Documenten waar de straat van het adres de letter "C" bevat:
javascript
Code kopiëren
`db.listingsAndReviews.find({ "address.street": { $lte: "C" }})`
Documenten Sorteren

Documenten waar de cuisine "Spanish" is, gesorteerd op naam in oplopende volgorde:
javascript
Code kopiëren
db.listingsAndReviews.find({cuisine: "Spanish"}).sort({name: 1})
Documenten waar de borough "Queens" is, gesorteerd op postcode van het adres in aflopende volgorde:
javascript
Code kopiëren
db.listingsAndReviews.find({borough: "Queens"}).sort({"address.zipcode": -1})
Specifieke Velden Projecteren

Documenten waar de borough "Bronx" is, en alleen de naam en cuisine velden weergeven:
javascript
Code kopiëren
db.listingsAndReviews.find({borough: "Bronx"}, {name: 1, cuisine: 1})
Optionele Commando's
Alle restaurants in de borough "Queens" die "Japanese" cuisine serveren, gesorteerd in omgekeerde alfabetische volgorde op naam:

javascript
Code kopiëren
db.listingsAndReviews.find({borough: "Queens", cuisine: "Japanese"}).sort({name: -1})
Tel het aantal restaurants in de borough "Manhattan" die je favoriete cuisine serveren, beperkt tot vijf resultaten:

javascript
Code kopiëren
db.listingsAndReviews.find({borough: "Manhattan", cuisine: "JeFavorieteCuisine"}).limit(5).count()
Vind alle restaurants in de borough "Bronx" die een van de volgende cuisines serveren: "Juice, Smoothies, Fruit Salads", "Spanish", of "Pizza":

javascript
Code kopiëren
db.listingsAndReviews.find({borough: "Bronx", cuisine: { $in: ["Juice, Smoothies, Fruit Salads", "Spanish", "Pizza"] }})
Met deze commando's kun je efficiënt communiceren met en gegevens opvragen uit je MongoDB-databases.
 admin, config, and local