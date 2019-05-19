# MapGenerator.cs
[Vissza](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki)
## Leírás
Procedurális barlang generálása Sejtautomata modell segítségével.
## Struktúrák
* 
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
* `GenerateMap()` Barlang mátrix inicializálása, barlang mátrix véletlenszerű feltöltése, barlang mátrix simítása, barlang mátrix feldolgozása. Új határt tartalmazó barlang mátrix létrehozása, majd átadása egy új **MeshGenerator** objektumnak.
* `RandomFillMap()` A barlangmátrixot feltölti vagy megadott mag alapján, vagy véletlenül generált mag alapján. A barlangmátrix szélei mindig egy-es értéket kapnak(fal), a többinek az értéke a megadott százalékos értéktől függ.
* `SmoothMap()` Ha egy adott hely mellett egy megadott értéknél több fal/üres hely van, akkor az adott hely fal/üres hely lesz.
* `GetSurroundingWallCount(int gridX, int gridY)` Összeszámolja hogy egy adott hely mellett mennyi fal van.

