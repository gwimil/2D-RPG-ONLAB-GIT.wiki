# MapGenerator.cs
[Vissza](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki)
## Leírás
Procedurális barlang generálása Sejtautomata modell segítségével.
## Osztályok
* [Room](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki/MapGenerator_Room)
## Struktúrák
* [Coord](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki/MapGenerator_Coord)
## Attribútumok
### Publikus
* Szélesség(int)
* Magasság(int)
* Határnak a szélessége a barlang körül(int)
* Mag a véletlenszerű generáláshoz(string)
* Használjunk e véletlenszerű magot(bool)
* Hány százaléka legyen fal a barlangnak az első generálás során(int, Range(0,100))
### Privát
* Barlangot reprezentáló mátrix, ahol 0 ott üres hely van, ahol 1 ott fal(int[,])
## Függvények
### Publikus
* `Start()` Procedurális barlang legenerálása.
* `GenerateMap()` Barlang mátrix inicializálása, barlang mátrix véletlenszerű feltöltése, barlang mátrix simítása, barlang mátrix feldolgozása. A barlangmátrix területén ha van kis valamilyen kis területnyi fal vagy üres hely, akkor azokat eltünteni. Új határt tartalmazó barlang mátrix létrehozása, majd átadása egy új **MeshGenerator** objektumnak.
* `RandomFillMap()` A barlangmátrixot feltölti vagy megadott mag alapján, vagy véletlenül generált mag alapján. A barlangmátrix szélei mindig egy-es értéket kapnak(fal), a többinek az értéke a megadott százalékos értéktől függ.
* `SmoothMap()` Ha egy adott hely mellett egy megadott értéknél több fal/üres hely van, akkor az adott hely fal/üres hely lesz.
* `GetSurroundingWallCount(int gridX, int gridY)` Összeszámolja hogy egy adott hely mellett mennyi fal van.
* `List<Coord> GetReagionTiles(int startX, int startY)` Visszaad egy régiónyi csempét, amelyek egymás mellett vannak, és nincs közöttük fal. Új lista a csempék eltárolásához és új mátrix ahol eltároljuk megnéztünk-e egy adott csempét. Ezután végigmegyünk a barlangmátrixon amíg nem ütközünk falba.
* `IsInMapRange(int x, int y)` Visszaadja, hogy a két koordináta barlangmátrixban területén van-e.
* `GetRegions(int tileType)` Egy adott csempetípus alapján visszaadja az összes olyan területet, ami ilyen csempetípustból van.
* `ProcessMap()` Megkeresi a fal- vagy üres területeket/régiókat. Ha egy terület kevesebb csempéből áll, mint egy adott érték, akkor eltünteti azt a területet. Ha a terület eddig fal volt akkor üres terület lesz, ha eddig üres volt akkor fal lesz. A szobákat rendezzük méret szerint csökkenő sorrendbe, majd a legnagyobb szobát fő szobának beállítjuk.
* `ConnectClosestRooms(List<Room> allRooms, bool forceAccessibilityFromMainRoom = false)` 
Létrehoz két új szoba listát. Szétszedi azokat a szobákat amelyek elérhetők a fő szobából és amelyek nem elérhetők, vagy mindkét listába belerakja az összes szobát. Végigmegy mindkét listán, megkeresi a két egymáshoz legközelebb álló szobát és ha van ilyen akkor összeköti egymással, majd ha nincs mindegyik szoba összekötve, akkor meghívja magát. Bármilyen szoba ami nincs kapcsolóva a fő szobához, erőltetve lesznek hogy keressenek kapcsolatot.
* `GetLine(Coord from, Coord to)` Adott két pont segítségével visszaadunk egy olyan pontokból álló listát, amelyek vonalat alkotnak. Ezeket a cserepek pozíciója segítségével kapjuk meg.
* `CreatePassage(Room roomA, Room roomB, Coord tileA, Coord tileB)` Összekapcsolja a két adott szobát egymással, majd eltárol egy vonal listát, amit a két adott cserpé-ből számol ki. Ezután a lista összes pontján egy körben eltünteni a falakat.
* `DrawCircle(Coord c, int r)` Egy adott ponttól egy adott távolságban lévő barlangmátrix pontokat nullára, üres helyer állítja.