# EnemySpawner.cs
[Vissza](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki)
## Leírás
Script, amely egy adott objektum körül ellenséges egységeket idéz le. Ha elpusztul, akkor a leidézett egységek is elpusztulnak.
## Attribútumok
### Publikus
* Leidézhető egységek típusai(Mobs[])
* Maximum leidézhető ellenségek száma(int)
* Leidézhetőség maximális távolsága az objektumtól(float)
* A leidéző életereje(float)
### Privát
* Eddig leidézett és életben maradt egységek száma(int)
* Életben lévő egységek listája(List<Mobs>)
* Az idéző forgási sebessége(float)
* Az egységeket összefó és tároló objektum referenciája(GameObject)
## Függvények
### Publikus
* `TakeDamage(float f, string killer)` Az idéző életerejét csökkenti az adott értékkel. Ha Életereje eléri a 0-t, akkor minden leidézett egységet elpusztít, majd egy **SpawnerDeathEventInfo** eseményt hoz létre, és küld el. Ezután elpusztítja saját magát
### Privát
* `Awake()` Változók inicializálása
* `Start()` **SpawnRandomEnemies** nevű **Coroutine **indítása
* `IEnumerator SpawnRandomEnemies()` Ha kevesebb mint 10 leidézett egysége van az idézőnek, akkor véletlenszerűen leidéz egy fajta ellenséges egységet, egy véletlenszerű pozícióba maga körül. Tíz másodperc múlva megismétli önmagát.
* `Update()` Megadott sebességgel forog az objektum.
