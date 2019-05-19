# Projectile.cs
[Vissza](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki)
## Leírás
Egy lövedék reprezentálása.
## Attribútumok
### Publikus
* Használó(string)
* Sebzés(float)
### Privát
* Irány(Vector2)
* Élettartam(float)
* Maximum élettartam(float)
* Referencia a Rigidbody2D-re(Rigidbody2D)
* Referencia az ős Transform-jára(Transform)
## Függvények
### Publikus
* `setDirection(Vector2 m)` A lövedék irányának és forgatásának beállítása.
### Privát
* `Start()` Változók inicializálása.
* `Update()` Élettartam beállítása. Ha az élettartam eléri a maximumot, akkor megsemmisül az objektum.
* `FixedUpdate()` Objektum mozgatása.
* `OnTriggerEnter2D(Collider2D other)` A lövedék és az összeütközött objektum **tag**-jei alapján megsebzi az összeütközött objektumot, vagy nem csinál semmit. Végül megsemmisül a lövedék.

