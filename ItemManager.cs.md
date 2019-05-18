# ItemManager.cs
[Vissza](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki)
## Leírás
A tárgyak menedzselésére és tárolására létrehozott Script.
## Attribútumok
### Publikus
* Felvehető tárgyak listája(List<Items>)
* Potik listája(List<Items>)
* Sima tárgyak listája(List<Items>)
## Függvények
### Publikus
* `DropItemsFromEnemies(int numberOfItems = -1)` Ha van megadva szám, akkor annyi tárgyat fog visszaadni **random** módon kiválasztva. Ha nincs megadva szám akkor egy, kettő, három vagy négy tárgyat ad vissza véletlenszerűen kiválasztva.
* `GiveItem(int i)` Megadott sorszámú tárgyat ad vissza.
### Privát
* `Start()` Beállítja mindegyik listának a tárgyait különbözőre.
