# Ejercicio 01 – Load Balancer con Docker y Nginx

## Descripción

Se implementó un balanceador de carga utilizando Nginx como proxy reverso y Docker Compose para levantar la infraestructura.

El balanceador distribuye las solicitudes entre dos servidores web usando el algoritmo Round Robin.

## Infraestructura

Cliente → LoadBalancer (Nginx) → Server1 / Server2

Cada servidor muestra un mensaje distinto:

* "Hola mundo desde server 1"
* "Hola mundo desde server 2"

## Comando para ejecutar

docker compose up

## URL del balanceador

http://localhost:8080

## Funcionamiento

Al recargar la página, el balanceador distribuye las peticiones entre ambos servidores alternadamente, demostrando el uso del algoritmo Round Robin.
