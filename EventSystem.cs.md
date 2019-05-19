# EventSystem.cs
[Vissza](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki)
## Leírás
Esemény kezelést megvalósító Script.
## GameListener
Belső osztály, ami tartalmazza az eseménymegfigyelőt, és egy egyedi kulcsot, ami az eseményt kontrollálja
## Attribútumok
### Publikus
* A játékban éppen jelen lévő EventSystem-re referencia(static EventSystem)
### Privát
* A játékban éppen jelen lévő EventSystem-re referencia(static EventSystem)
* Lista a különböző eddig feliratkozott esemény típusok tárolására.(Dictionary<System.Type, List<GameListener>>)
## Függvények
### Publikus
* `void RegisterListener<T>(System.Action<T> listener, ref Guid guid) where T : EventInfo` Egy új, vagy meglévő esemény hozzáadása az események listájára.
* `UnregisterListener<T>(Guid guid) where T : EventInfo` Egy meglévő esemény kivétele az események listájából.
* `UnregisterListener(Guid guid)` Egy meglévő esemény kivétele az események listájából.
* `FireEvent(EventInfo eventInfo)` A listában lévő adott típusú események kiküldése.
### Privát
* `OnEnable()` A játékban éppen jelen lévő EventSystem-re referencia beállítása.


