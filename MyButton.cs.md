# MyButton.cs
[Vissza](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki)
## Leírás
Játékosokhoz tartozó gombok eseménykezelői. Mindegyik játékoshoz külön gombok tartoznak, amiket használni tudnak.
A Button osztályból származik le.
## Attribútumok
### Publikus
* Az adott gombhoz tartozó eseménykezelő referenciája(EventSystem)
## Függvények
###Publikus
* `OnPointerDown(PointerEventData eventData)` Az eseménykezelő beállítja kiválasztott objektumnak a kapott PointerEventDatat-t.
* `Select()` Ha kiválasztjuk ezt a gombot akkor fut le. Ha nincs kiválasztva az eseménykezelőnél objektum akkor kiválasztja ezt az objektumot.
### Protected
* `Awake()` Ősosztály **Awake** metódusát hívja meg. Inicializálja az eseménykezelőt a **MyEventSystemProvider** komponensének eseménykezelőjével.