## Vereisten

- Node, versie 4 of hoger
- een MySQL/MariaDB database (met eventueel PHPMyAdmin)

## Installatie

Eerst moeten we het project clonen en de dependencies installeren:
``` bash
# project clonen
$ git clone https://github.com/saxionroosters/api

# directory veranderen
$ cd api

# dependencies installeren
$ npm install
```

Hierna maken we een tekstbestand met de naam ```.env``` aan in de root van het project om de database-configuratie op te slaan. In dit bestand moeten de volgende environment variabelen staan (pas deze aan naar de waarden van je eigen server):
```
DB_PORT=3306
DB_HOST=localhost
DB_NAME=database
DB_USER=root
DB_PASSWORD=password
```

***

**Ga verder met [stap 2: Database setup](https://github.com/saxionroosters/docs/wiki/Setup-%232:-Database)**