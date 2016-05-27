# Notes concernant les données BAN
## Notes sur le chargement initial de la BAN
Ordre de chargement:
* 01 - COG (INSEE)
* 02 - FANTOIR (DGFiP)
* 03 - Codes Postaux (La Poste)
* 04 - housenumbers (cadastre), avec housenumber:cia
* 05 - positions (cadastre)
* 06 - positions (IGN), avec housenumber:ign, limité aux adresses "A la plaque" avec 10m maximum d'écart avec le cadastre (étape 05)
* 07 - housenumbers (IGN) absents du cadastre (étape 04)
* 08 - positions (IGN) des housenumbers absents du cadastre (étape 07)


## Notes sur les rapprochements
