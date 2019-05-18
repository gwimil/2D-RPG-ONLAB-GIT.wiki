# Inventory.cs
[Vissza](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki)
## Leírás
Egy hős **inventory**-ját reprezentáló Script.
## Attribútumok
### Publikus
* Változó, ami eltárolja hogy az inventory aktív-e(bool)
* Referencia az inventory objektumra(GameObject)
* Referencia az inventory-ban lévő slotokra(GameObject[])
* Referencia a Slot tartóra(GameObject)
### Privát
* Slotok számának eltárolása(int)
## Függvények
### Publikus
* `GetSlot(int i)` Visszadja a megadott sorszámú **Slot**-ot.
* `GetBestItemByTag(string tag)` Megadott szöveg alapján végigmegy az összes **Slot**-on és ha talál olyan tárgyat a **Slot**-jaiban, ami megfelel a megadott szövegnek, akkor visszaadja annak a **Slot**-nak a számát.
* `IsInventoryFull(Items item)` Végigmegy az összes **Slot**-on. Visszaadja hogy van-e üres `Slot`, vagy hogy van-e olyan **Slot**, aminek a tárgya megegyezik egy megadott tárgyal.
* `AddItem(Items item)` Végigmegy az összes **Slot**-on. Ha van üres `Slot`, vagy olyan **Slot**, aminek a tárgya megegyezik egy megadott tárgyal, akkor hozzáadja a tárgyat ahhoz a **Slot**-hoz.
### Privát
* `Start()` Változók inicializálása, **Slot**-ok számának lekérdezése, **Slot**-ok beállítása a **Slot tároló** segítségével.
* `Update()` Ha aktív az **inventory**, akkor megfelelő **input**-ra rendeződnek a tárgyak a tárgyak azonosítójuk szerint.