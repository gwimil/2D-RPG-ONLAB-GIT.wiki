# CameraControll
## Leírás
Távolodó Kamera működéséért felelős Script.
## Attribútumok
* `public float m_DampTime = 0.2f;` Hozzávetőleges idő a kamerának az újrafókuszáláshoz
* `public float m_ScreenEdgeBuffer = 4f;` Helya legalsó és legfölső célpont és a képernyő széle között
* `[HideInInspector] public float requiredSize;` Kamera kívánt mérete
* `[HideInInspector] public Transform[] m_Targets;` Minden célpont amit a kamerának számításba kell vennie.
* `private Camera m_Camera; ` Kamera referencia
* `private float m_ZoomSpeed; ` Referencia sebesség az ortografikus méret sima csillapítására.
* `private Vector2 m_MoveVelocity;` Referencia sebesség a pozíció sima csillapítására.
* `private Vector2 m_DesiredPosition;` A pozíció, amerre a kamera mozogni fog. 

## Függvények
* `Awake` Változók inicializálása
* `FixedUpdate` Ha a kamera aktív akkor fusson a többi függvény.
* `Move` Átlagos pozíció megtalálása és kamera mozgatása.
* `FindAvaragePosition` Az összes célpont beleszámításával meghatározza a függvény, a célpontok átlagos pozícióját.
* `Zoom` A kívánt kamera méret megtalálása, majd beállítása.
* `FindRequiredSize` Célpontok pozíciója és a kamera pozíciója alapján a kívánt kamera méret megtalálása, majd visszatér azzal, ha az minimum méret felett van.
* `SetStartPositionAndSize` Átlagos pozíció meghatározása, kamera pozíció beállítása, majd a kívánt kameraméret beállítása.

 
