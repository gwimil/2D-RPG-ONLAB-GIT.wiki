# EventInfo.cs
[Vissza](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki)
## Leírás
EventInfo típusú osztályokat tartalmaz. Események feliratkozásáhozo, küldéséhez, és fogadásához szükséges információkat tartalmaznak. Mindegyik osztály publikus és csak publikus attribútumaik vannak.
## EventInfo
* Esemény leírás(string)
## ItemPickupEventInfo
* Hős neve(string)
## SpawnerDeathEventInfo
* Az megölő hős(string)
* A spawner szintje(int)
## MobDeathEventInfo
* Az ellenséges egység típusa(Mobs)
## TeleportEventInfo
* Teleport neve(string)
* Játékos akit teleportálni kell(Player2D)
## QuestDoneEventInfo
* Egység neve(string)
* Küldetés azonosítója(int)

