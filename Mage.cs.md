# Mage.cs
[Vissza](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki)
## Leírás
**Mage** hős támadásai és tapasztalati pont szerzése.
A [Hero.cs](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki/Hero.cs) osztályból származik le.
## Attribútumok
### Publikus
* Referencia az alap támadás Projectile-ra(Projectile)
* Referencia a spell1 támadás Projectile-ra(Projectile)
## Függvények
### Publikus
* `Attack()` Alap támadás használata, **Projectile** létrehozása, majd a hős normalizált mozgásának segítségével a lövedék irányának kiszámítása. Töltési idő és sebzés beállítása.
* `UseSkill(int i)` Megfelelő spell használata. Első spellnél **Projectile** létrehozása, majd a hős normalizált mozgásának segítségével a lövedék irányának kiszámítása. Töltési idő és sebzés beállítása.
* `GetExp(int exp)` Tapasztalai pont beállítása. Ha a tapasztalati pont száma túllépi a szükséges tapasztalai pontok számát, akkor a hős statjai megnövekedtnek, **HP**-ja és **Mana**-ja maximum értékkel lesz egyenlő.