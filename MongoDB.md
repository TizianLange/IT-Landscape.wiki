## Wat is MongoDb?
MongoDB is een open-source NoSQL database. MongoDB staat bekend voor zijn schaalbaarheid en flexibiliteit. Het verschil met traditionele relationele databases is dat MongoDB data bewaard in flexibele JSON-like documenten. Dit maakt het eenvoudiger om niet gestructureerde en half gestructureerde data te beheren. MongoDB is gemaakt om grote volumes data te beheren. Nog een voordeel dat MongoDB aanbiedt is dat het developers een meer natuurlijke en efficiënte manier aanbiedt om met de data te werken.  

##  Stappenplan voor opstarten van een MongoDB

## Normaal:

###  Starten van DB
1. `docker pull mongo` : Met dit commando kan je de vereiste image vanuit de Docker Hub naar je computer downloaden.
2. `docker run --name mongoDb -p 27017:27017 -d mongo` : Met dit commando maak je een container aan volgens de MongoDB image en activeer je deze ook meteen
   * `--name` : Met deze optie voeg je een naam aan de container toe
   * `-d`: Deze optie zorgt er voor dat the container in de achtergrond loopt (detached mode)
   * `mongo` : Deze optie geeft aan welke image er gebruikt moet worden
   * `-p 27017:27017` : Deze optie mapped de port van de container (default=27017) aan de port van de locale machine 
3. `docker ps` : Gebruik dit commando om na te gaan of de MongoDB container actief is

### Verbinden met DB
Je kan verbinden met de DB door gebruik te maken van de MongoDB shell met volgend commando
`docker exec -it mongoDb mongo`


### Afsluiten van DB
1. `docker stop mongoDb` : Hiermee stop je de mongoDb container
2. `docker rm mongoDb`: Hiermee verwijder je de container

## Met Docker Compose:

1. `mkdir mongoDb-project` : Maak een folder aan voor het project
2. `cd mongoDb-project` : Ga naar deze folder
3. `touch docker-compose.yml` : Maak een leeg docker-compose.yml bestand aan
4. Pas het docker-compose.yml bestand aan en voeg volgende lijnen code toe

```yaml
 version: '3.8' 

 services:
   mongo:
    image: mongo:latest
     container_name: mongoDb
     ports:
       - "27017:27017"
     environment:
       MONGO_INITDB_ROOT_USERNAME: admin
       MONGO_INITDB_ROOT_PASSWORD: password
```


### Uitleg:
* `version` : Bepaalt de versie van Docker Compose
* `services` : Bepaalt welke services uitgevoerd worden
* `mongo` : De naam van een service
* `image` : Bepaalt welke Docker image zal gebruikt worden. In dit geval zal het dus mongo zijn
* `container_name` : Bepaalt de naam van de container. In dit geval dus mongoDb
* `ports` : Deze optie mapped de port van de container (default=27017) aan de port van de locale machine (Zoals -p in het docker run commando)
* `environment` : Bepaalt environment variabelen voor MongoDB

5. `docker-compose up -d` : Hiermee start je de mongoDB service
6. `docker-compose ps` : Hiermee kan je controleren of de container actief is
7. `docker exec -it mongoDb mongo -u admin -p password` : Hiermee kan je verbinden met de DB door gebruik te maken van de MongoDB shell (-u & -p om de log-in credentials mee te geven)

## Afsluiten van DB
`docker-compose down `








