# Inleiding
### Wat is Docker?
Docker is een applicatie die het mogelijk maakt voor developers om applicaties in containers: te bouwen, door te sturen en uit te voeren.
### Waarom wordt het gebruikt?
De containers zijn relatief kleine eenheden die software en hun dependencies verpakken.
Dit zorgt er voor dat de applicaties kunnen uitgevoerd worden in verschillende environments/op verschillende besturingssystemen.
### Belangrijke concepten
* Containers: Een container is een software eenheid die code en de bijbehorende dependencies bundelt in 1 pakketje. Een container bevat dus alles wat nodig is om een bepaalde software uit te voeren, in eender welke environment. Een container gebruikt een image als soort van blauwdruk voor de applicatie. Er kunnen meerdere containers aangemaakt worden volgens 1 image. Deze opereren los van elkaar.
* Images: Een image is de blauwdruk welke definieert hoe de applicatie zal aangemaakt en uitgevoerd zal worden. 
* Dockerfile: Zie titel => Dockerfile
* Docker Hub: Zie titel => Docker Hub

# Installatie instructies
### Step-by-step
1. Ga naar https://www.docker.com/products/docker-desktop/
2. Click op de het pijltje naast de download knop en selecteer je besturingssysteem
3. Wacht tot de download klaar is en voer dan het bestand uit
4. Volg de installatie instructies en herstart je computer
### Hulpbronnen
Indien er problemen oplopen tijdens het installatie proces vindt je uitgebreide hulp per besturingssysteem  op de volgende link: 
https://docs.docker.com/get-docker/


# Basis commando's
* docker run: Maak een container aan en voert deze uit (Gebaseerd op een Docker Image)\
**syntax**: `docker run <image_name>`

* docker ps: Geeft een lijst van alle containers die actief zijn\
**syntax**: `docker ps\`
Opties: docker ps -a Geeft een lijst van alle containers. Dus inclusief niet actieve containers

* docker stop: Stopt een bepaalde container in uitvoering\
**syntax**: `docker stop <container_id> **_of_** docker stop <container_naam>`

* docker start: Voert een bepaalde container uit\
**syntax**: `docker start <container_id> **_of_** docker start <container_naam>`

* docker restart: Herstart een bepaalde container\
**syntax**: `docker restart <container_id> **_of_** docker restart <container_naam>`

* docker rm: Verwijder 1 of meerdere containers (die niet uitgevoerd worden)\
**syntax**: `docker rm <container_id **_of_** container_naam>`

* docker rmi: Verwijder 1 of meerdere Docker Images\
**syntax**: `docker rmi <image_id **_of_** image_naam>`

* docker pull: Krijg een Docker Image vanuit een registry (bv. Docker Hub)\
**syntax**: `docker pull <image_naam>`

* docker build: Maak een Docker Image aan de hand van een Dockerfile\
**syntax**: `docker build -t <image_naam> <path_naar_dockerfile>`


# Docker File
### Wat is een Dockerfile?
Een Dockerfile is een bestand dat instructies bevat voor het bouwen van een Docker Image. 
De Dockerfile definieert de environment en configuratie die nodig zal zijn voor het succesvol uitvoeren van je applicatie in een Docker Container.
Het bestand specificieert bv. de dependencies die moeten geïnstalleerd worden, environment variabelen, commando's die uitgevoerd moeten worden, ...
### Voorbeeld
![dockerFile](https://github.com/TizianLange/IT-Landscape/assets/161643724/b3b63ae8-10e2-428e-baa0-f6ffb92657a7)


# Docker Compose
### Wat is Docker Compose?
Docker Compose is een hulpmiddel voor het uitvoeren van applicaties die meerdere Docker Containers gebruiken.
Alle noodzakelijke configuraties worden in 1 YAML bestand geplaatst: 'docker-compose.yml'
=>
* Docker Compose voegt automatisch een standaard netwerk toe voor je systemen, zodat deze onderling kunnen communiceren.
* Je kan specificeren uit welke containers je applicatie bestaat (Gepaard met hun dependencies etc.)

### Voorbeeld
![dockerCompose](https://github.com/TizianLange/IT-Landscape/assets/161643724/c218ea1a-3d6a-4ac6-9a00-5ec4843215b7)
