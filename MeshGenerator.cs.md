# MeshGenerator.cs
[Vissza](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki)
## Leírás
## Osztályok
* [Node](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki/MeshGenerator_Node)
* [ControlNode](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki/MeshGenerator_ControlNode)
* [Square](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki/MeshGenerator_Square)
* [SquareGrid](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki/MeshGenerator_SquareGrid)
## Attribútumok
### Publikus
* Négyzetrács referencia(SquareGrid)
## Függvények
### Publikus
* `GenerateMesh(int[,] map, float squareSize)`  -----------------
* `TriangulateSquare(Square square)` Egy megadott négyzet konfigurációs pontja alapján egy Mesh-t létrehozunk megadott számú pontból.
* `MeshFromPoints(params Node[] points)`
