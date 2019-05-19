Üdvözöllek a 2D-RPG wikin!

# 2D RPG
## Alapkoncepció
Az önálló laboromnak egy 2D felülnézetes RPG, egy középkori fantasy világban, melyben 3 hős segítségével kell végigvinni a történetet.
## Pálya
### Leírás
A játékban éppen most 2 különböző pályarész található, amit sokféleképpen lehet bővíteni.
1. Előre összerakott pályák, amelyek előre meg vannak tervezve. Ezeknek az pályáknak és elemeinek a pozíciója és kinézete nem változik meg új játék kezdetével, vagy az idő múlásával.
2. Procedurálisan generált barlangok is megtalálhatók, melyek minden egyes alkalommal újra vannak generálva.
### Scriptek
* [ObjectArray.cs](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki/ObjectArray.cs)
* [MapGenerator.cs](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki/MapGenerator.cs)
* MeshGenerator.cs
## Karakter
### Leírás
A játékban a játékos és a hős karakterek el vannak különítve egymástól. Az elején ki lehet választani a játékosok számát(1-3), majd mindegyik játékos bír magához egy hőst választani. Mindegyik játékos egyszerre egy hőst irányíthat. A játékoshoz egy hős szorosan hozzá van kapcsolódva. Az irányítás nem a hőshöz van kötve, hanem a játékoshoz, a játékoshoz tartozik az input, ami kivált egy eseményt a saját hősénél.
A játékban két karakter található, egy **Mage**(Varázsló) és egy **Ranger**(Íjász). A karakterek száma tetszőlegesen bővíthető. 
Mindegyik hősnek külön szintje van. A szerzett tapasztalati pontok szétosztódnak az éppen jelenlévő hősök között.
### Inventory és tárgyak
Minden hőshöz tartozik saját _inventory_, amelyen belül a felvett _item_-eit tárolja el. Ezen kívül minden hős fel bír magára venni egy sisakot, egy mellvértet, egy fegyvert, egy cipőt és egy kesztyűt, amelyek a hősök _stat_-jait növelik.
A játékban különböző tárgyak találhatók meg, potion-ök, felvehető tárgyak, és egyéb tárgyak.
1. A _potion_-ök felhasználásával egy játékos ideiglenesen erősítést, vagy netán gyengítést 
kaphat.
2. Felvehető tárgyakat, a hős fel bírja magára venni.
3. Egyéb tárgyak lehetnek küldetéshez szükségesek, később majd eladni is el lehet őket.

Ezeken kívül található egy **ItemManager.cs**, amiben az összes tárgy megtalálható.
### Képességek
Mindegyik hősnek saját fegyverei és képességei vannak. A hős szintjének növelésével elérhető lesznek további képességek. Ha egy képességet használata elér egy bizonyos mennyiséget, akkor az erősebb lesz. Mindegyik képesség _mana_-ba kerül és csak bizonyos időközönként lehet használni újra.
A **Ranger** alapból egy nyilat bír kilőni, de ha eléri a kettes szintet, akkor _unlock_-olódik az 1-es számú _spell_-je, amivel 5 irányba tud kilőni nyilat egyszerre.
A **Mage** egy kis szélességű lövedéket tud használni, majd második szinten egy nagyobb szélességű tűzcsóvát, ami többet sebez.
### Scriptek
* [Hero.cs](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki/Hero.cs)
* [Mage.cs](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki/Mage.cs)
* [Ranger.cs](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki/Ranger.cs)
* [Player2D.cs](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki/Player2D.cs)
* [inventory.cs](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki/Inventory.cs)
* [Slot.cs](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki/Slot.cs)
* [Items.cs](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki/Items.cs)
* [Equippable.cs](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki/Equippable.cs)
* Potions.cs
* [ItemManager.cs](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki/ItemManager.cs)
* [Projectiles.cs](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki/Projectile.cs)
## Küldetések
### Leírás
A hősök küldetéseket teljesíthetnek, amelyeket egymás után teljesíthetnek.
Küldetések lehetnek például:
1. Ölj meg X db ellenséges egységet
2. Szedj össze X db tárgyat
### Scriptek
* [QuestManager.cs](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki/QuestManager.cs)
* [Quest.cs](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki/Quest.cs)
* [KillNumberOfEnemiesQuest.cs](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki/KillNumberOfEnemiesQuest.cs)
* [EventInfo.cs](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki/EventInfo.cs)
* [EventSystem.cs](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki/EventSystem.cs)
## Ellenségek
### Leírás
A játékban ellenséges egységek találhatók. Ezek az ellenséges egységek vagy alapból megtalálhatók, vagy egy _spawner_ segítségével jöhetnek létre.
Ellenségek fajtái éppen:
1. Passzív egységek, amelyek nem támadnak rád, még ha megtámadod őket akkor sem.
2. Ellenséges egységek, amelyek megtámadnak, hogyha látókörükbe kerülsz.
3. _Spawner_-ek amelyek valamilyen egységet hoznak létre maguk köré. Ha megsemmisül, akkor a létrehozott egységei is megsemmisülnek.

Ezen ellenfelek mindegyike megtámadható, és elpusztítható. 
Különböző egységeknek különböző támadásai és sebzéseik vannak. Az ellenséges egységek, ha meglátnak egy hőst akkor egyből az ő irányukba kezdenek el mozogni, majd ha elég közel értek elkezdenek **támadni**.
Ellenfelek megjelenhetnek bármilyen pályarészen.
Ha egy ellenséges egység megsemmisül, akkor egy **zsákot** dob maga után, ami egy **tárgyat** tartalmaz. Ezt a tárgyat egy hős felveheti, ami után a zsák eltűnik.
### Scriptek
* [Mobs.cs](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki)
* [Non_AgressiveEnemy.cs](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki/Non_AgressiveEnemy.cs)
* [AgressiveMageEnemy.cs](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki/AgressiveMageEnemy.cs)
* [EnemySpawner.cs](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki/EnemySpawner.cs)
* [Bag.cs](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki/Bag.cs)

## UI és Megjelenés
### Kamera
Kétféle kameratípus található a játékban.
1. **Magától táguló kamera**, amelynél egyre nagyobb területet láthatunk be, minél messzebb vannak egymástól a játékosok.
2. **Osztott kamera,** amely szétválik, így mindegyik hőst külön kamera fogja nézni.

Ezek a kamerák felváltva fognak működni, ha egy bizonyos távolság kialakul két hős között, akkor az **osztott kamera** lép érvényességbe. Ha egy bizonyos távolságon belül van két hős akkor a **táguló kamera** lép érvényességbe
### UI
Több különböző UI elem van a játéknak:
1. Inventory UI
2. HP
3. Mana
4. Képesség

Mindegyik hős külön rendelkezik mind a négy típusú UI elemmel. Egy hőshöz tartozó UI elemek szorosan kapcsolódnak egymáshoz és a kamerához.
A hőshöz tartozó **UI elemek** mindig a képernyő azon az oldalán jelenik meg, amelyiken éppen a hős tartózkodik. Ezt a hősök egymáshoz lévő viszonya határozza meg. Ha az egyik hős x koordinátája eddig kissebb volt egy másikénál, de utána nagyobb lesz, akkor az UI megváltozik. A legkisebb x koordinátájú hős UI-a van bal oldalt, a legnagyobb x koordinátájú hős UI-a van jobb oldalt. Ez mind a két kamera módon ugyanúgy működnek.
Az **Inventory UI**-ban a játékosok a mozgást befolyásoló billentyűzet gombokkal bírnak mozogni, egérre nincsen szükség.
### Menű
A menüben lehet kiválasztani a játékosok számát, és a hozzájuk tartozó hősöket. 
Itt a mozgást befolyásoló billentyűzet gombokkal lehet mozogni, egérre nincsen szükség.
### Scriptek
* [CameraControll.cs](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki/CameraControll.cs)
* [CameraManager.cs](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki/CameraManager.cs)
* [UIManager.cs](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki/UIManager.cs)
* [Menu.cs](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki/Menu.cs)
* [MyButton.cs](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki/MyButton.cs)
* [MyEventSystem.cs](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki/MyEventSystem.cs)
* [MyEventSystemProvider.cs](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki/MyEventSystemProvider.cs)
## Egyéb
### Teleportáló
Egy objektum amibe, ha egy hős belemegy, egy másik objektum pozíciójára fog érkezni.
* [SimpleTeleporter.cs](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki/SimpleTeleporter.cs)
Teleport Script, ami vagy egy megadott helyre, vagy egy véletlenszerű helyre teleportál.
* [TeleportTrigger.cs](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki/TeleportTrigger.cs)
Teleportáló, ami elteleportál egy játékost vagy egy fix pozícióra vagy a teleportálandó objektumhoz. A teleportálás történhet valamilyen inputra, vagy egyből.

### JátékMenedzser
* [GameManager.cs](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki/GameManager.cs)
A Játék menedzseléésért felelős Script.

### Egyéb Scriptek
* [Spinner.cs](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki/Spinner.cs) Objektumok forgatása.
* [MenuData.cs](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki/MetaData.cs) Statikus adatok.
## Megjegyzések
### NameSpace
A legtöbb Script, az _EventCallbacks_ namespace-ben található.





