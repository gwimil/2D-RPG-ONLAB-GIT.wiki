# CameraControll
[Vissza](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki)
## Leírás
Távolodó Kamera működéséért felelős Script.
## Attribútumok
### Publikus
* Hozzávetőleges idő a kamerának az újrafókuszáláshoz(float)
* Hely a legalsó és legfölső célpont és a képernyő széle között(float)
* Kamera kívánt mérete(float)
* Minden célpont amit a kamerának számításba kell vennie(Transform[])

### Privát
* Kamera referencia(Camera)
*  Referencia sebesség az ortografikus méret sima csillapítására(floot)
* Referencia sebesség a pozíció sima csillapítására(Vector2)
* A pozíció, amerre a kamera mozogni fog(Vector2)

## Függvények
* `Awake` Változók inicializálása.
* `FixedUpdate` Ha a kamera aktív akkor fusson a többi függvény.
* `Move` Átlagos pozíció megtalálása és kamera mozgatása.
* `FindAvaragePosition` Az összes célpont beleszámításával meghatározza a függvény, a célpontok átlagos pozícióját.
* `Zoom` A kívánt kamera méret megtalálása, majd beállítása.
* `FindRequiredSize` Célpontok pozíciója és a kamera pozíciója alapján a kívánt kamera méret megtalálása, majd visszatér azzal, ha az minimum méret felett van.
* `SetStartPositionAndSize` Átlagos pozíció meghatározása, kamera pozíció beállítása, majd a kívánt kameraméret beállítása.

 
