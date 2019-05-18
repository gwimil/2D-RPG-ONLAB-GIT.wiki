# ObjectArray.cs
## Leírás
Egy adott objektumot lemásol és létrehoz maga mellé megadott pozícióba megadott darabszámú másolatot.
## Attribútumok
* `public GameObject m_SelfObject;` Objektum amit le akarunk másolni.
* `public int m_NumberOfObjects;` Darabszám amennyi másolatot akarunk.
* `public float m_Distance;` Távolság két objektum között
* `public bool m_Horizontal;` Horizontálisan vagy vertikálisan akarjuk a másolatokat lehelyezni.
* `private List<GameObject> listOfObjects;` Másolt objektumok eltárolása.
* `private float positionX;` Objektum x pozíciója.
* `private float positionY;` Objektum y pozíciója.


## Függvények
* `Awake` Változók inicializálása
* `Start` Megadott darabszámú objektum létrehozása, az adott pozícióval mindig eltolva horizontálisan vagy vertikálisan.