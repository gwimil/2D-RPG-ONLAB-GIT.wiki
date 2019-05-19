# ControlNode
[Vissza](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki/MeshGenerator.cs)
## Leírás
Egy négyszög sarkát reprezentálja.
A [Node](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki/MeshGenerator_Node.cs) osztályból származik le.
## Attribútum
### Publikus
* Aktív-e(bool)
* Felette lévő Node(Node)
* Jobbra lévő Node(Node)
## Függvények
### Publikus
* `public ControlNode(Vector3 _pos, bool _active, float squareSize) : base(_pos)` Konstruktor, ami beállítja a pozíciót, aktív-e, majd kiszámolja és létrehozza a felette és jobbra lévő Node-ot.