# ObjectArray.cs
[Vissza](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki)
## Leírás
Egy adott objektumot lemásol és létrehoz maga mellé megadott pozícióba megadott darabszámú másolatot.
## Attribútumok
### Publikus
* publicObjektum amit le akarunk másolni(GameObject)
* Darabszám amennyi másolatot akarunk(int)
* Távolság két objektum között(float)
* Horizontálisan vagy vertikálisan akarjuk a másolatokat lehelyezni(bool)

### Privát
* Másolt objektumok eltárolása(List<GameObject>)
* Objektum x pozíciója(float)
* Objektum y pozíciója(float)

## Függvények
### Protected
* `Awake` Változók inicializálása
* `Start` Megadott darabszámú objektum létrehozása, az adott pozícióval mindig eltolva horizontálisan vagy vertikálisan.