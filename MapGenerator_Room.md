# Room.cs
[Vissza](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki/MapGenerator.cs)
## Leírás
Egy barlangban lévő régiót/szobát reprezentál.
## Attribútumok
### Publikus
* Csempék listája(List<Coord>)
* Sarok csempék listája(List<Coord>)
* Összekapcsolható szobák(List<Room>)
* Szoba mérete(int)
* Elérhető-e a fő szobából(bool)
* Fő szoba-e(bool)
## Függvények
### Publikus
* `Room()` Üres konstruktor.
* `Room(List<Coord> roomTiles, int[,] map)` Konstruktor ami inicializálja a a változókat.
* `SetAccessibleFromMainRoom()` Ha egy szoba elérhető a fő szobából, akkor beállítja a változóját.
* `static ConnectRooms(Room roomA, Room roomB)` Összekapcsol két szobát. 
* `IsConnected(Room otherRoom)` Össze van-e kötve ez a szoba egy adott szobával.
* `CompareTo(Room otherRoom)` Összehasonlítja a szoba méretét egy adott szoba méretével.
