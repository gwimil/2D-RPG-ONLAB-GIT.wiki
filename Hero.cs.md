# Hero.cs
[Vissza](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki)
## Leírás
A hős mozgásához, és alapvető funkcióihoz szükséges Script
## Attribútumok
### Publikus
El vannak tárolva attribútumonként a:
* Kamera referenciája(Camera)
* Az alap támadás képe(Image)
* Az első spell képe(Image)
* A második spell képe(Image)
* Az alap támadás töltöttségi idejének szövege(Text)
* Az első spell töltöttségi idejének szövege(Text)
* A második spell töltöttségi idejének szövege(Text)
* Az első spell töltöttségi ideje(float)
* Az első spell mana költsége(float)
* A második spell töltöttségi ideje(float)
* a második spell mana költsége(float)
* Az alap támadás töltötöttségi ideje(float)
* HP mutató slider(Slider)
* Mana mutató slider(Slider)
* HP töltöttség képe(Image)
* Mana töltöttség Képe(Image)
* Mellvért, Sisak, Lábbeli, Kesztyű és fegyver Slot referenciája(Slot)
* Statok szöveges változatának eltárolása(Text)
* Referencia az első inventory Slot-ra(GameObject)
* Referencia az inventory-ra(Inventory)
* Hős szintje(int)
* Hős maximum HP-ja(float)
* Hős maximum Mana-ja(float)
* Hős alap sebzése(float)
* Hős alap armor-ja(float)
* Hős alap magicresist-je(float)
* Hős alap HP regen-je(float)
* Hős alap Mana regen-je(float)
* Hős sprite-jai(Sprite[])
* Hős mennyi zsák mellett van éppen(int)
* Hős teleporton van-e(bool)
* Teleportnak a neve(string)

### Protected
* Első spell maradék töltöttségi ideje(float)
* Második spell maradék töltöttségi ideje(float)
* Alap támadás maradék töltöttségi ideje(float)
* Hős normalizált mozgása(Vector2)
* Teljes HP töltöttség színe(Color)
* 0 HP töltöttség színe(Color)
* Teljes Mana töltöttség színe(Color)
* 0 Mana töltöttség színe(Color)
* Referencia a Rigidbody2D-re(Rigidbody2D)
* Hős szerzett tapasztalati pontja(int)
* Szükséges tapasztalati pontok száma a következő szinthez(int)
* Hős Hp-ja(float)
* Hős Mana-ja(float)
### Privát
* Timer, ami az éppen eltelt időt menti el(float)
* Az eltelt idő előző másodpercének elmentése(int)
* Guid, ami egység meghalásának event-jének feliratkozásához szükséges.(Guid)
* Guid, ami spawner meghalásának event-jének feliratkozásához szükséges.(Guid)
* Referencia a spriteRenderer-re(SpriteRenderer)
## Függvények

### Publikus
* `Move(Vector2 position)` Mozgatja a hős objektumot a kapott pozícióra, majd a mozgás iránya szerint beállítja a megfelelő **Sprite**-ot az objektumnak.
* `CollideWithBag(bool b)` Ha egy zsák közelébe ér akkor egyel növeli a közelben lévő zsákok számát, ha eltávolodik akkor csökkenti.
* `TakeDamage(float amount)` Hős **HP**-jának lecsökkentése, majd **UI **beállítása. Ha kevesebb mint 0 **HP**-ja marad a hősnek, akkor meghal.
* `abstract Attack();` Hős alap **támadása**.
* `abstract UseSkill(int i);` Hős bizonyos **képességének** használata.
* `GetExp(int exp);` Hős adott mennyiségű tapasztalati pontot kap
* `AddItemToInventory(Items i)` Hős **inventory**-jába egy adott tárgy felvétele.

### Protected
* `Start()` Attribútumok **inicializálása**, **event**-ekre való feliratkozás.
* `Update()` Hős _z_ koordinátájánal 0-ra állítása. Alaptámadások töltöttségi idejének beállítása. Másodpercenként a regenerációkat és spellek töltöttségi idejének beállítása, majd UI frissítése, másodpercek beállítása.
* `setSpellTextOnCD(Text cText, float cooldownMax, float cooldownATM)` Egy adott spell ikonjának töltöttségi idejét beállítja egy adott szövegre.
* `SetHealthUI()` UI elemek (**Slider**, **HP** és **Mana**) beállítása.
* `SetStats()` Statok szövegének beállítása.

### Privát 
* `SetOnClicks()` Beállítja a hős **inventory**-jában lévő **Slot**-oknak az `onClickListener`-jüket, ami meghívja az `UseItem` függvényt. Beállítja a hősre felvehető tárgyak **Slot**-jainak az `onClickListener`-jüket, ami meghívja az `UnEquipItem` függvényt.
* `UnEquipItem(Slot slot)` Ha van hely az inventoryban, akkor belerakja az adott **Slot** tárgyát az **inventory**-ba.
* `UseItem(int i)` Az tárgy **tag** attribútumától függően vagy felveszi a tárgyat, vagy elhasznál egy **Poti**t. Ezután beállítja a hős statjait.
* `EquipItemByLocation(int locationInInventory, Slot slotToEquiep)` Az **inventory** egy adott pozíciójából egy adott slot-ba felvesz egy itemet, ha érvényes a  pozíció. Ezután beállítja a hős statjait.
* `EnemyKilled(MobDeathEventInfo mdei)` Függvény, ami meghívódik, ha egy **MobDeathEventInfo** esemény hajtódik végbe. Ha az adott hős ölte meg az egységet, akkor tapasztalati pontot kap.
* ` EnemyKilled(SpawnerDeathEventInfo udei)` Függvény, ami meghívódik, ha egy **SpawnerDeathEventInfo ** esemény hajtódik végbe. Ha az adott hős ölte meg a **spawner**-t, akkor tapasztalati pontot kap.















