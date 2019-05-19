# SquareGrid
[Vissza](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki/MeshGenerator.cs)
## Leírás
Négyzetekből álló mátrixot reprezentál.
## Atribútumok
### Publikus
* Négyzetek mátrixa(Square[,])
## Függvények
### Publikus
* `SquareGrid(int[,] map, float squareSize)` Konstruktor, ami megkapja a barlangmátrixot. Létrehoz  annyi négyzet sarok pontot, amekkora a barlangmátrix. Beállítja a négyzet sarok pontokat egymástól megadott távolságra, barlangmátrix alapján beállítja az aktív sarkokat. Ezután a négyzetek mátrixát beállítja a megfelelő sarokpontok mátrixának segítségével. 
