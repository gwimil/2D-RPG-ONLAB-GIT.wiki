# Square
[Vissza](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki/MeshGenerator.cs)
## Leírás
Egy négyzetet reprezentál.
## Attribútumok
### Publikus
* Jobb felső sarokban lévő pont(ControlNode)
* Jobb alsó sarokban lévő pont(ControlNode)
* Bal felső sarokban lévő pont(ControlNode)
* Bal alsó sarokban lévő pont(ControlNode)
* Felül lévő köztes pont(Node)
* Alul lévő köztes pont(Node)
* Bal oldalt lévő köztes pont(Node)
* Jobb oldalt lévő köztes pont(Node)
* Konfiguráció, eltárolja melyik sarkokban van fal(int)
## Függvények
### Publikus
* `Square(ControlNode _topLeft, ControlNode _topRight, ControlNode _bottomRight, ControlNode _bottomLeft)` Konstruktor, ami beállítja a sarokban lévő változókat, majd a sarokban lévő pontok segítségével beállítja a köztes pontokat. Beállítja a konfigurációt a sarokban lévő pontok segítségével. (bal alsó: 1, bal felső: 8, jobb alsó: 2, jobb felső 4)