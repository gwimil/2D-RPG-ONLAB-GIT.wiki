# Triangle
[Vissza](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki/MeshGenerator.cs)
##Leírás
Egy háromszöget reprezentál.
## Attribútumok
### Publikus
* Első vertexIndex(int)
* Második vertexIndex(int)
* Harmadik vertexIndex(int)
* Sarkok(int[])
##Függvények
### Publikus
* `Triangle(int a, int b, int c)` Konstruktor, inicializálja az változókat az adott értékekkel.
* `this[int i]` Visszaadja a megadott sorszámú sarkot.
* `Contains(int vertexIndex)`Tartalmazza-e a megadott sarkot.