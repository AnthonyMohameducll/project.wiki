# alle belangrijke commando's
* docker run: Start een nieuwe container van een image.
* docker build: Bouwt een nieuwe image van een Dockerfile.
* docker ps: Toont een lijst van lopende (en met -a alle) containers.
* docker images: Toont een lijst van alle lokaal opgeslagen images.


# docker run
Het docker run commando wordt gebruikt om een nieuwe container te starten op basis van een opgegeven image. Wanneer je dit commando uitvoert, doet Docker het volgende:

Downloadt de image als deze nog niet lokaal aanwezig is.
Creëert een nieuwe container op basis van deze image.
Start de container.
Voert het standaard commando uit dat is gespecificeerd in de image (meestal gedefinieerd in de Dockerfile).

## commando
`docker run [OPTIONS] IMAGE [COMMAND] [ARG...]`

IMAGE: De naam van de image die gebruikt wordt om de container te starten.
COMMAND: Optioneel. Een commando dat je wilt uitvoeren in de container.
ARG...: Optioneel. Argumenten voor het commando.

## conclusie
Met het docker run commando kun je dus heel flexibel containers starten, configureren en beheren, afhankelijk van je specifieke behoeften en toepassingen.

# docker build
Het docker build commando wordt gebruikt om een Docker image te maken van een Dockerfile. Een Dockerfile bevat een reeks instructies die beschrijven hoe een image moet worden gebouwd. Het docker build commando leest deze instructies en bouwt op basis daarvan de image.

## commando
`docker build [OPTIONS] PATH | URL | -`

PATH: Het pad naar de directory met de Dockerfile en eventuele benodigde bestanden. Dit kan een lokaal pad zijn of een URL.
URL: Een URL naar een Git repository die een Dockerfile bevat.
-: Lees de Dockerfile van de standaardinvoer (stdin).
## process
Tijdens het build proces doorloopt Docker elke instructie in de Dockerfile en voert deze uit, waarbij elke stap resulteert in een nieuwe laag in de image. Het eindresultaat is een image die bestaat uit een reeks lagen, elk vertegenwoordigd door een specifieke stap in de Dockerfile.

Met het docker build commando kun je eenvoudig aangepaste Docker images maken die je kunt gebruiken om containers te draaien die precies zijn geconfigureerd zoals jij dat wilt.

# docker ps
Het docker ps commando wordt gebruikt om een lijst van actieve containers te tonen. Dit commando geeft informatie over de containers die momenteel draaien, zoals de container ID, image, status, en andere relevante details.

## commando
`docker ps [OPTIONS]`

Zonder opties: Dit toont alleen de actieve (lopende) containers.

## Typische Output
De uitvoer van docker ps bevat meestal de volgende kolommen:

CONTAINER ID: Unieke identifier van de container.
1. > IMAGE: De Docker image waarop de container is gebaseerd.
1. > COMMAND: Het commando dat in de container wordt uitgevoerd.
1. > CREATED: Hoe lang geleden de container is gemaakt.
1. > STATUS: De huidige status van de container (bijv. Up (tijd) of Exited (code)).
1. > PORTS: De poortkoppelingen tussen de host en de container.
1. > NAMES: De naam van de container.
1. > Voorbeeld van standaarduitvoer:


et het docker ps commando kun je dus eenvoudig de status en details van je containers beheren en monitoren, wat essentieel is voor het effectief gebruik van Docker in een ontwikkel- of productiesetting.

# docker images
Het docker images commando wordt gebruikt om een lijst van alle lokaal opgeslagen Docker images weer te geven. Dit commando geeft informatie over de images die op het lokale systeem beschikbaar zijn, zoals de repository naam, tags, image ID, en grootte.

## commando

`docker images [OPTIONS] [REPOSITORY[:TAG]]`

Zonder opties: Dit toont alle lokaal beschikbare images.


## Typische Output
De uitvoer van docker images bevat meestal de volgende kolommen:

* > REPOSITORY: De naam van de repository waarin de image is opgeslagen.
* > TAG: De tag van de image (meestal een versie nummer zoals latest).
* > IMAGE ID: Unieke identifier van de image.
* > CREATED: Hoe lang geleden de image is gemaakt.
* > SIZE: De grootte van de image.

Met het docker images commando kun je eenvoudig zien welke images lokaal beschikbaar zijn, inclusief details zoals hun grootte en hoe lang geleden ze zijn gemaakt. Dit is essentieel voor het beheren van je Docker omgeving en het efficiënt gebruiken van opslagruimte door overtollige images te identificeren en te verwijderen.

compose  en  extra fotos





