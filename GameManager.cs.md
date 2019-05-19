# GameManager.cs
[Vissza](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki)
## Leírás
A játék menedzseléséért, Hősök játékosokhoz való rendeléséért, kamerák és UI beállításáért felelős Script.
## Attribútumok
### Publikus
* Referencia az ItemManager-re(ItemManager)
* Referencia a QuestManager-re(QuestManager)
* Referenciák a játékosokra(Player2D[])
* Referenciák a hősökre(Hero[])
* Referenciák a hősök inventory-jára(Inventory[])
* Referenciák a UIInventory objektumokra(GameObject[])
* Referenciák a Slot tartó objektumokra(GameObject[])
* Referencia a fő kamera kontrollerre(CameraControll)
* Referencia az eseménykezelőkre(UnityEngine.EventSystems.EventSystem[])
* Referencia a procedurális barlang objektumra(GameObject)
* Referencia a procedurális barlangban levő teleporter objektumra(GameObject)
* A procedurális barlangban lévő hősök száma(int)
### Privát
* A procedurális barlangban levő teleportálandó helyek listája(List<Vector2>)
* A procedurális barlangban levő kiválasztott hely(Vector2)
* Referencia az UIManger-re(UIManager)
* Játékosok száma(int)
* TeleportEventInfo eseményhez szükséges Guid(Guid)
## Függvények
### Publikus
* **TeleportPlayerToFixedPosition(string nameOfHero, Vector2 to)** A megadott névvel megegyező nevű hős elteleportálása egy megadott helyre.
### Privát
* `Awake()`Referencia változók inicializálása.
* `Start()` Változók inicializálása, Hősök és játékosok összekapcsolása, hősök kamera komponenseinek kikapcsolása, inventory objektumok összekapcsolása a UIInventory és Slot tartó objektumokkal. TeleportEventInfo eseményre való feliratkozás.
* `BindHeroesToPlayers()` Végigmegy a **MenuData**-ból származó információk segítségével a jelenlévő játékosokon, és hozzájuk kapcsolja a megadott hősöket.
* `SetHeroes(int i, int heronumber)` A megadott számú játékoshoz beállítja a megadott számú hőst. Beállítja a játékos objektum gyerekének a hőst, aktívvá teszi, majd a távolodó kamera célpontjaihoz beállítja a hőst.
* `UnsetHeroes()` Deaktiválja a hősök és játékosok objektumait.
* `TeleportPlayerToNewPlace(TeleportEventInfo tei)` **TeleportEventInfo** eseményre reagál. Megnézi hogy az adott **TeleportEventInfo** objektumban a teleport neve megegyezik-e egy megadott hely nevével. Ha a teleport neve _Cave_-vel egyenlő akkor elteleportálja az adott játékos hősét egy barlangba.
* `TeleportHeroToCave(int id)` Ha a procedurális barlangban már van hős, akkor az adott számú játékos hősét is beteleportálja egy adott helyre. Ha nincs benne hős akkor legenerálódik egy új barlang, ahol megkapja a teleportálható helyeket. Ezek közül véletlenszerűen ki lesz választva egy hely, és be lesz állítva ez a pozíció az adott helyre. Ezután szintén beteleportálja a hőst az adott helyre.




