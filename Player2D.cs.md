# Player2D.cs
[Vissza](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki)
## Leírás
Egy játékost reprezentál, aki egy hőst irányít és **input**-okra reagál.
## Attribútumok
### Publikus
* Referencia a játékoshoz tartozó hősre(Hero)
* Mozgási sebesség(float)
* Játékos azonosító ID(int)
* Referencia az input-hoz tartozó .eventSystemhez(UnityEngine.EventSystems.EventSystem)

### Privát
* Referencia az eventSystem-hez tartozó EventSystemProvider-re(MyEventSystemProvider)
* Az inventory bekapcsolódásának állapota(bool)
* Irány, amit az input határoz meg(Vector2)
* Referencia az első inventory Slot-ra(GameObject)

## Függvények
### Privát
* `Awake()` **GameObject **változó inicializálása.
* `Start()` Egyéb változók inicializálása, **EventSystem** első kiválasztott objektumának(**Slot**) beállítása.
* `Update()` **Inventory input**ok kezelése(aktiválása). Ha az **inventory** nem aktív, akkor a **alap támadás input, spell1 input, használat input** működik. **Használat input**-nál ha a hős **teleport** mellett van akkor egy **TeleportEventInfo**-et indít el az **EventSystem**-nél, ha pedig zsákok mellett van, akkor egy **ItemPickupEventInfo**-t indít el az **EventSystem**-nél. Ezen felül lekéri a horizontális és vertikális **input**ot, majd beállítja saját változója értékének. Ha pedig aktív, akkor beállítja a legutóbbi kiválasztott **objektumot **az éppen kiválasztott **objektum**nak. 
* `FixedUpdate()` Ha nem aktív az **inventory**, akkor mozgatja a hőst a beállított irányba.
