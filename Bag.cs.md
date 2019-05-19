# Bag.cs
[Vissza](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki)
## Leírás
Egy zsákot reprezentál, amiben tárgyak vannak.
## Attribútumok
### Publikus
* Tárgyak listája, amiket a zsák tartalmaz(List<Items>)
* 
* A kép ami megjelenik ha egy hős a zsák mellett van(Image)
* Referencia a tárgy Menedzserre(ItemManager)
### Privát
* Referencia egy hősre(Hero)
* A közelben lévő hősök száma(int)
* ItemPickupEventInfo eseményhez szükséges Guid(Guid)
* A közelben lévő hősök listája(List<Hero>)
## Függvények
### Privát
* `Awake()` Referencia változók inicializálása
* `Start()` Tárgyak lekérése a tárgy menedzserből, változók inicializálása, ItemPickupEventInfo eseményre feliratkozás.
* `OnItemPickedUp(ItemPickedUpEventInfo)` ItemPickupEventInfo esemény bekövetkeztekor ez a függvény hívódik meg. Az átadott ItemPickupEventInfo-ban megnézi melyik hős küldte az eseményt, majd annak a hősnek odaadja a tárgyait.
* `GiveItemToHero(string heroName)` Megnézi, hogy az objektum körül lévő hősök közül melyiknem a neve egyezik meg az megadott névvel. Ha valamelyiknek megegyezik akkor neki adja a tárgyait. 
* `onTriggerEnter2D(Collider2D collision)` Akkor hívódik meg ha összeütközik egy másik objektummal. Ha az összeütközött objektum egy hős, akkor a hősök számát megnöveli, hősnél beállítja hogy zsák közelében van, majd megjeleníti a tárgy képét amit tartalmaz.
* `OnTriggerExit2D(Collider2D collision)` Ha egy hős távozik el az összeütközésből, akkor a hősök számát csökkenti, hősnél beállítja hogy a zsák nincs a közelében, el tüntetni a tárgy képét amit tartalmaz.


