## Docker basics

Hier geef ik je een kleine uitleg over de basis van docker, een krachtig platform voor het ontwikkelen van applicaties

## Wat is docker?

Docker is een soort digitale container  voor je software. In deze container stop je niet alleen de app zelf, maar ook alles wat die app nodig heeft om te werken. Dit omvat dingen zoals de programmeertaal waarin de app is geschreven, hulpprogramma's die de app gebruikt en alle kleine aanpassingen die de app nodig heeft om te draaien.

## Waarom zou je dit gebruiken?
 1. het is eennvoudig te implementeren
 2. Je kan snel ontwikkelen
 3. Je applicaties kunnen worden gescaled door containers toe te voegen
 4. Het is consistent

## Installatie

Docker is makkelijk te installeren, ga zeker eens naar de docker documentatie voor meer informatie hierover.

## Basics

Images: Docker-images zijn sjablonen voor containers. Ze bevatten alle benodigde bestanden en configuraties om een applicatie uit te voeren.

Containers: Docker-containers zijn instanties van Docker-images. Ze zijn uitvoerbaar en bevatten de runtime, het bestandssysteem en alle benodigde bibliotheken om een applicatie te laten werken.

## Commands

Docker heeft verschillende commando's, maar nu gaan we het over de basis hebben:

`docker create [name]`   Dit maakt een container.

`docker run [name]`   Dit runt een container.

`docker start [name]` Dit start een container op.

`docker stop [name]` Dit stopt een container

`docker ps` Dit geeft alle containers dit aant het runnen zijn weer.

`docker rm [name]` Dit verwijderd een container.

`docker build -f [dockerfile path]` Dit maakt een image van een dockerfile.

`docker commit [name] [image name]` Dit maakt een image van een container.

`docker image pull [image name]` Dit neemt een image van dockerhub

`docker login` Nadat je dit command uitvoert moet je je gegevens van je dockerhub invoeren. (Dit is nodig om een image naar je dockerhub te sturen.)

`docker image push [image name]`   Dit pusht een image naar je dockerhub.


### Dit waren een paar basic commando's om te starten met docker, kijk zeker nog naar de documentatie voor meer informatie.



