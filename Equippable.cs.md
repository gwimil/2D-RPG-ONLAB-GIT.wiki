# Equippable.cs
[Vissza](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki)
## Leírás
Egy felvehető tárgyat reprezentál.
Az [Items.cs](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki/Items.cs) osztályból származik le.
## Attribútumok
### Publikus
* Minőség(float)
* Plusz HP(float)
* plusz Mana(float)
* Plusz Védelem(float)
* Plusz Varászellenállás(float)
* Plusz sebzés(float)
## Függvények
### Publikus
* `UpdateStatsWithItem(Hero h, bool add)` Egy adott hős statjaihoz vagy növeli vagy csökkenti a saját változói értékével.