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
### Privát
* Csúcsok pozíciójának listája(List<Vector3>)
* Háromszögek listája(List<int>)
## Függvények
### Publikus
* `GenerateMesh(int[,] map, float squareSize)`  -----------------
* `TriangulateSquare(Square square)` Egy megadott négyzet konfigurációs pontja alapján egy Mesh-t létrehozunk megadott számú pontból.
* `MeshFromPoints(params Node[] points)` 
* `AssignVertices(Node[] points)` Ha nincs beállítva egy ponton(**Node**) vertexIndex, akkor beállítjuk a csúcsok pozíció listájának számával, majd hozzáadjuk a pontot ehhez a listához.
* `CreateTriangle(Node a, Node b, Node c)` Három megadott pont vertexIndex-eit hozzáadjuk a háromszög listához, mint a háromszög 3 pontja.
