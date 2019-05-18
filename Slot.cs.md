# Slot.cs
[Vissza](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki)
## Leírás
Az **inventory**-ban egy helyet reprezentál.
## Attribútumok
### Publikus
* A tárgy amit tartalmaz(Items)
* A hely azonosítója(int)
### Privát
* A hely képe/ikon-ja(Sprite)
* A helyen lévő tárgyak száma(string)
## Függvények
### Publikus
* `AddItemToSlot(Items item, bool b = true)` Ehhez a helyhez egy adott tárgyat hozzáad, beállítja nevét, számát és az hely-**objektum**-nak a szám feliratát. Ha a hős felvette magára ezt a tárgyat, akkor nem fog kiíródni semmilyen szám felirat.
* `RemoveItemFromSlot(bool b = true)` Eltávolít egy tárgyat erről a helyről. Ha csak egy tárgy volt ezen a helyen akkor teljesen el lesz távolítva, különben csak a szám csökken egyel. Ha a hős magáról vette le ezt a tárgyat, akkor teljesen el lesz távolítva.
* `RemoveAllItemsFromSlot(bool b = true)` Teljesen eltávolít egy tárgyat erről a helyről.
* `AddToEmptyEqupmentSlot(Slot s)` Ha felvesz a hős egy tárgyat egy üres helyre, akkor hívódik meg. Hozzáad egy tárgyat ehhez az adott helyhet, majd eltávolítja a tárgyat erről a helyről
* `void SumItemsQuantities(Items item)` Akkor hívódik ez meg, ha már van egy tárgy ezen a helyen. Ilyenkor összeadódik a két tárgy száma.
### Privát
* `Start()` Inicializálja a változókat.
