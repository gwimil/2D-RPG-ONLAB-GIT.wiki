# AgressiveMageEnemy.cs
[Vissza](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki)
## Leírás
Egy olyan varázsló egységet reprezentál, ami megtámadja a hősöket.
## Attribútumok
### Publikus
* Referencia egy lövedékre, amit ez az egység használ(Projectile)
## Függvények
### Publikus
* `ManageMovement()` Mozgás menedzselése. Ha valamelyik hős egy bizonyos távolságon belülre érkezik az egységhez, akkor elkezd felé közeledni. Ha elér egy másik bizonyos távolságot, akkor megtámadja a legközelebbi hőst.
### Protected
* `Movement(Vector2 Dir)` Egy adott irányba mozog az egység.
* `Attack(Vector2 Dir)` Egy lövedéket hoz létre és egy adott irányba(mozgás iránya) beállítja és elforgatja. A sebzést az egység szintjétől függően állítja be, majd a támadás töltöttségét lenullázza.