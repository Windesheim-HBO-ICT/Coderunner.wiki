# Beschrijving

De Dockerfile voor de Code Runner is geschreven met de intentie zo klein en efficiënt mogelijk te zijn. Om dit te bereiken is 

## Code Runner API

De API voor de Code Runner is eenvoudig te bouwen, de GO applicatie kan direct naar een binary executable gebouwd worden doormiddel van het commando `go build .` Om dit te kunnen doen is als basis de Golang-alpine image gebruikt.

## Docker CLI bouwen

Omdat de Code Runner communiceert met de Docker engine van de host is de [Docker CLI](https://github.com/docker/cli) nodig om deze verbinding te gebruiken. Gelukkig is de Docker CLI eenvoudig te bouwen in de Golang container omdat deze ook geschreven is in GO. Om de CLI te bouwen is er een build script te vinden in de Docker CLI GitHub repo.

## Uiteindelijke container

Nadat zowel de Code Runner API als de Docker CLI gebouwd zijn alleen maar de producten hiervan nodig om een werkende Docker image te maken. Dus is de uiteindelijke Docker image een scratch image waarin alleen maar de Code Runner executable en de Docker CLI aanwezig zijn.