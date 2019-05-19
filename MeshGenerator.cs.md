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
* Referencia a falak MeshFilter-jére(MeshFilter)
* Referencia a barlang MeshFilter-jére(MeshFilter)
* 2D módban vagyunk-e(bool)
### Privát
* Csúcsok pozíciójának listája(List<Vector3>)
* Háromszögek listája(List<int>)
* Egy szótár az adott sarokhoz tartozó háromszög listájának(Dictionary<int,List<Tringale>>)
* Körvonalak listája(List<List<int>>)
* Megnézett sarkok(HashSet<int>)

## Függvények
### Publikus
* `GenerateMesh(int[,] map, float squareSize)` Megtisztítjuk a szótárat és a körvonalak listáját és a megnézett sarkokat. Változók inicializálása, a négyzetekből háromszögekké alakító funkció meghívása minden négyzetrácslista elemre. Egy új **Mesh**-t hozunk létre amit beállítunk a barlang **Mesh**-jére. Végül létrehozzuk a falak **Mesh**-ét. Ha 2D módban vagynuk akkor 2D **Collider** eket hozunk létre, másik esetben pedig létrehozzuk a falakat.
* `TriangulateSquare(Square square)` Egy megadott négyzet konfigurációs pontja alapján egy Mesh-t létrehozunk megadott számú pontból.
* `MeshFromPoints(params Node[] points)` A pontok számától függően legalább nulla, maximálisan 4 háromszöget készítünk a megfelelő pontok segítségével.
* `AssignVertices(Node[] points)` Ha nincs beállítva egy ponton(**Node**) vertexIndex, akkor beállítjuk a csúcsok pozíció listájának számával, majd hozzáadjuk a pontot ehhez a listához.
* `CreateTriangle(Node a, Node b, Node c)` Három megadott pont vertexIndex-eit hozzáadjuk a háromszög listához, mint a háromszög 3 pontja. Ezután hozzáadjuk mind a három pontot a sarok-háromszög szótárhoz.
* `AddTriangleToDictionary(int vertexIndexKey, Triangle triangle)` Ha a szótár tartalmazza a megadott sarkot, akkor a szótárban a megadott sarokhoz hozzáadja a megadott háromszöget. Különben létrehozunk egy új háromszög listát az adott sarokhoz, majd ezután adjuk hozzá a sarokhoz a háromszöget.
* `IsOutlineEdge(int vertexA, int vertexB)` Két megadott sarokból megtudja hogy azok körvonal sarkok-e.
* `GetConnectedOutlineVertex(int vertexIndex)` Egy adott vertexIndex-hez tartozó háromszög listában megnézi, hogy van e két háromszög között kapcsolódó körvonal sarok.
* `CalculateMeshOutlines()` Megnézi az összes sarkot a pályán, megnézi hogy egy körvonal sarok-e, és ha körvonal sarok, akkor folyamatosan továbbmegy a következő sarokra ami szintén körvonal sarok, amíg el nem éri saját magát. Ezután hozzáadja a körvonalak listájához.
* `FollowOutline(int vertexIndex, int outlineIndex)` Követi a körvonalat.
* `CreateWallMesh()` Új mesh létrehozása, új lsita a fal háromszögeknek, új lista a fal sarkaknak, új változó a falmagasság beállítására. Létrehozzuk a fal **Mesh**-eket a sarkok és a körvonalak segítségével a megadott magasságra állítva. Ezután létrehozunk egy **MeshCollider* objektumot, ami a falak **Collider**-e ként szolgál. Beállítjuk a **Collider Mesh**-ét a létrehozott Mesh-nek.
* `Generate2DColliders()` Létrehozunk egy **EdgeCollider2D[]* objektumot. Ha volt eddig beállítva **Collider** akkor megsemmisítjük. Ezután a körvonalak sarokpontjain végigmegyünk és hozzáadjuk őket az **EdgeCollider**-hez.
