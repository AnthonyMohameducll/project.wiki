# Docker Documentation
Welkom bij de Docker-documentatie! Deze gids is ontworpen om je te helpen de fundamentele concepten van Docker te begrijpen, installatie-instructies te bieden en essentiële Docker-commando's uit te leggen. Docker is een platform dat speciaal is ontworpen om het eenvoudiger te maken om applicaties te creëren, te implementeren en uit te voeren door middel van containers.

Containers bieden een gestandaardiseerde eenheid van software die code, runtime, systeemtools, systeeminstellingen en bibliotheken omvat. Dit zorgt ervoor dat jouw applicaties consistent en betrouwbaar draaien, ongeacht de omgeving waarin ze worden uitgevoerd.

In deze documentatie vind je gedetailleerde informatie over:

* Het installeren van Docker op verschillende besturingssystemen.
* Het gebruik van Dockerfiles voor het bouwen van afbeeldingen.
* Het beheren van Docker-afbeeldingen en containers.
* Het gebruik van Docker Compose voor het beheren van multi-container applicaties.

## Table of Contents
1. [Installation Instructions](https://github.com/AnthonyMohameducll/project/wiki/Docker-Documentation/_edit#installation-instructions)
2. [Key Concepts](https://github.com/AnthonyMohameducll/project/wiki/Docker-Documentation/_edit#key-concepts)
* [Dockerfile](https://github.com/AnthonyMohameducll/project/wiki/Docker-Documentation/_edit#dockerfile)
* [Docker Image](https://github.com/AnthonyMohameducll/project/wiki/Docker-Documentation/_edit#docker-image)
* [Docker Container](https://github.com/AnthonyMohameducll/project/wiki/Docker-Documentation/_edit#docker-container)
* [Docker Compose](https://github.com/AnthonyMohameducll/project/wiki/Docker-Documentation/_edit#docker-compose)
3. [Important Commands](https://github.com/AnthonyMohameducll/project/wiki/Docker-Documentation/_edit#important-commands)
* [docker build](https://github.com/AnthonyMohameducll/project/wiki/Docker-Documentation/_edit#docker-build)
* [docker run](https://github.com/AnthonyMohameducll/project/wiki/Docker-Documentation/_edit#docker-run)
* [docker ps](https://github.com/AnthonyMohameducll/project/wiki/Docker-Documentation/_edit#docker-ps)
* [docker stop](https://github.com/AnthonyMohameducll/project/wiki/Docker-Documentation/_edit#docker-stop)
* [docker rm](https://github.com/AnthonyMohameducll/project/wiki/Docker-Documentation/_edit#docker-rm)
* [docker rmi](https://github.com/AnthonyMohameducll/project/wiki/Docker-Documentation/_edit#docker-rmi)
* [docker-compose up](https://github.com/AnthonyMohameducll/project/wiki/Docker-Documentation/_edit#docker-compose-up)
* [docker-compose down](https://github.com/AnthonyMohameducll/project/wiki/Docker-Documentation/_edit#docker-compose-down)

## Installation Instructions
### Docker Installation
om te weten hoe je  docker intalleert ga naar:
[instalation](https://github.com/AnthonyMohameducll/project/wiki/Installatie%E2%80%90instructies:)

## Key Concepts
### Dockerfile
A Dockerfile is a text document that contains all the commands a user could call on the command line to assemble an image. Using a Dockerfile is the best way to create a Docker image.

Example Dockerfile:

![Screenshot 2024-06-09 114136](https://github.com/AnthonyMohameducll/project/assets/113981169/d1998add-30fb-4d3f-ba13-ce7d46d72931)

### Docker Image
A Docker image is a lightweight, standalone, executable package that includes everything needed to run a piece of software, including the code, a runtime, libraries, environment variables, and configuration files.

### Docker Container
Een container is een standaard software-eenheid die code en al zijn afhankelijkheden bundelt, zodat de applicatie snel en betrouwbaar van de ene computeromgeving naar de andere draait. Een Docker-containerimage is een lichtgewicht, zelfstandig, uitvoerbaar softwarepakket dat alles bevat wat nodig is om een ​​applicatie uit te voeren: code, runtime, systeemtools, systeembibliotheken en instellingen.

**Belangrijke kenmerken van Docker Containers:**

* ** Isolatie:** Containers draaien geïsoleerd van elkaar en van het host-systeem, wat zorgt voor consistentie en voorkomt conflicten tussen verschillende softwarecomponenten.

* **Portabiliteit:** Containers kunnen gemakkelijk worden verplaatst tussen verschillende omgevingen, zoals ontwikkel-, test- en productieomgevingen, zonder dat er veranderingen aan de code nodig zijn.

* **Efficiëntie:** Containers delen de kernel van het host-besturingssysteem en draaien processen die minder resources gebruiken dan traditionele virtuele machines.

* **Snelheid:** Containers kunnen snel worden gestart en gestopt, wat zorgt voor een snellere ontwikkel- en implementatiecyclus.

* ** Consistentie:** Omdat alle benodigde componenten binnen de container aanwezig zijn, draait de applicatie op dezelfde manier, ongeacht de omgeving.

Docker containers maken het eenvoudiger voor ontwikkelaars en systeembeheerders om applicaties te bouwen, te testen en te implementeren in elke omgeving, met als doel de betrouwbaarheid en schaalbaarheid van softwaretoepassingen te verbeteren.

voorbeelden van container:
![Screenshot 2024-06-09 163838](https://github.com/AnthonyMohameducll/project/assets/113981169/c48764ae-7a04-4bcc-9c66-76b7e7be187f)

### Docker Compose
Docker Compose is een tool voor het definiëren en uitvoeren van applicaties met meerdere containers. Het is de sleutel tot het ontsluiten van een gestroomlijnde en efficiënte ontwikkelings- en implementatie-ervaring.

Compose vereenvoudigt de controle over uw gehele applicatiestack, waardoor u eenvoudig services, netwerken en volumes kunt beheren in één begrijpelijk YAML-configuratiebestand. Vervolgens maakt en start u met één enkele opdracht alle services vanuit uw configuratiebestand.

Compose werkt in alle omgevingen; productie, staging, ontwikkeling, testen en CI-workflows. Het heeft ook opdrachten voor het beheren van de hele levenscyclus van uw applicatie:

* Services starten, stoppen en opnieuw opbouwen
* Bekijk de status van actieve services
* Stream de loguitvoer van actieve services
* Voer een eenmalige opdracht uit op een service

Example docker-compose.yml:

![Screenshot 2024-06-09 165023](https://github.com/AnthonyMohameducll/project/assets/113981169/eb8bc41a-1a45-4d05-8bd4-b1fb8a9ba006)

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

![Screenshot 2024-06-09 170302](https://github.com/AnthonyMohameducll/project/assets/113981169/a3fae818-7cb0-480b-8af9-048bdfa62b4b)


het docker ps commando kun je dus eenvoudig de status en details van je containers beheren en monitoren, wat essentieel is voor het effectief gebruik van Docker in een ontwikkel- of productiesetting.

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

![Screenshot 2024-06-09 170327](https://github.com/AnthonyMohameducll/project/assets/113981169/51dc3403-80ce-46b1-9888-2d9e626f8d2a)

Met het docker images commando kun je eenvoudig zien welke images lokaal beschikbaar zijn, inclusief details zoals hun grootte en hoe lang geleden ze zijn gemaakt. Dit is essentieel voor het beheren van je Docker omgeving en het efficiënt gebruiken van opslagruimte door overtollige images te identificeren en te verwijderen.







