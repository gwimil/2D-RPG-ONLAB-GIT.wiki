# CameraControll

## Attribútumok
* `public float m_DampTime = 0.2f;` Hozzávetőleges idő a kamerának az újrafókuszáláshoz
* `public float m_ScreenEdgeBuffer = 4f;` Helya legalsó és legfölső célpont és a képernyő széle között
* `[HideInInspector] public float requiredSize;` Kamera kívánt mérete
* `[HideInInspector] public Transform[] m_Targets;` Minden célpont amit a kamerának számításba kell vennie.
* `private Camera m_Camera; ` Kamera referencia
* `private float m_ZoomSpeed; ` Referencia sebesség az ortografikus méret sima csillapítására.
* `private Vector2 m_MoveVelocity;` Referencia sebesség a pozíció sima csillapítására.
* `private Vector2 m_DesiredPosition;` A pozíció, amerre a kamera mozogni fog. 
 
