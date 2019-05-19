# Mobs.cs
[Vissza](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki)
## Leírás
Egy ellenséges egységet reprezentál.
## Attribútumok
### Publikus
* Támadás töltési ideje(float)
* Mozgási sebesség(float)
* Az egységet megölő hős neve(string)
* Referencia a zsákra, amit az egység halálakor dob(Bag)
* Van-e aurája az egységnek(bool)
* Egység szintje(int)
* Egység tapasztalati pontja, amit dobhat(int)
* Az egység maximális HP-ja(float)
* Az egység HP-ja(float)
* Az egység páncélja(float)
* Az egység varázsellenállása(float)
### Protected
* Támadási töltöttség ideje(float)
* Referencia az egység Rigidbody2D-jére(Rigidbody2D)
* Az egység kezdő pozíciója(Vector3)
### Privát
* Az egység alapszíne(Color)
* Referencia az egység SpriteRenderer-jéhez(SpriteRenderer)
* Timer, ami az éppen eltelt időt menti el(float)
* Az eltelt idő előző másodpercének elmentése(int)
## Függvények
### Publikus
* `TakeDamage(float dmg, string killer)` Az egység életereje kevesebb lesz az adott értékkel. Az objektum egy kis időre piros lesz, majd visszatér eredeti színére. Megnézi meghalt-e az egység. Beállítja az utolsó támadó nevét az adott értékre.
* `abstract ManageMovement();` Mozgás menedzselése.
* `abstract Movement(Vector2 Dir);` Mozgás adott irányba.
* `abstract Attack(Vector2 Dir);` Támadás adott irányba.
* `Die()` Zsák inicializálása, és létrehozása. Új MobDeathEventInfo esemény létrehozása és küldése. Egység objektum elpuszítása.
### Privát 
* `Awake()` Referencia változók inicializálása.
* `Start()` Változók inicializálása.
* `Update()` Timer megadása, másodpercek számítása. Másodpercenként a támadás töltési idejének növelése.
* `FixedUpdate()` A mozgás menedzselése ekkor történik.
* `CheckIfDeath()` Ha az életereje eléri a 0-t, akkor meghal.

