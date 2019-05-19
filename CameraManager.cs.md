# CameraManager.cs
[Vissza](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki)
## Leírás
Osztott kamera megvalósítása. Felelős a két kamera közötti váltásért. Egy hősnél mindig Távolódó kamera módban van.
## Attribútumok
### Publikus
* Referencia az UIManager-re(UIManager)
* Referencia a játékosokra(Player2D[])
* Referencia a középső képre(RawImage)
* Referencia a bal oldali képre(RawImage)
* Referencia a jobb oldali képre(RawImage)
* Szükséges méret az osztott kamerára való váltáshoz(float)
* Szükséges méret a magától táguló kamerára való váltáshoz(float)
### Privát
* Referencia a fő kamerára(Camera)
* Referencia a CameraControll-ra(CameraControll)
* Fő kamera van-e használatban(bool)
* Játékosok száma(int)
* Játékosok pozíciója megváltozott-e(bool)
* Első játékos előző x pozíciója(float)
* Második játékos előző x pozíciója(float)
* Harmadik játékos előző x pozíciója(float)
* Első játékos x pozíciója(float)
* Második játékos x pozíciója(float)
* Harmadik játékos X pozíciója(float)
* Most indult-e el a játék(bool)
## Függvények
### Privát
* `Awake()` Változók inicializálása.
* `Update()` Ha most indult el a játék, akkor az előző x pozíciókat beállítja a mostani pozíciókra. Ha valamelyik hős előző x pozíciója kisebb vagy nagyobb egy másik hős x pozíciójánál, de a mostani pozíciójuknak a viszonya éppen fordítva van, akkor megváltozott az előző pozíció.
* `FixedUpdate()` Ha megváltozott az előző pozíció vagy elosztott fő kamerát használunk és a táguló kamera mérete elérte a megadott méretet, akkor átvált osztott kamerára. Osztott kamerára váltáskor Megnézi a hősök mostani x pozíciójukat és beállítja hogy a legkisebb x pozíciójú hős kamerája legyen bal oldalt, a legnagyobb x pozíciójú hős kamerája jobb oldalt, a harmadik hősé pedig középen. Két hősnél csak jobb és bal oldalra van állítva, egy hősnél nem válthat ilyen kamera módra. Ha osztott kamera módban vagyunk és elérünk egy adott kamera méretet akkor vissza váltunk táguló kamerára.