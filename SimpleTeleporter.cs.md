# SimplerTeleporter.cs
[Vissza](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki)
## Leírás
Egy adott pozícióra vagy egy másik teleport-ra való teleportálás.
## Attribútumok
### Publikus
* Referencia a GameManager-re(GameManager)
* Pozíció ahova teleportálja a hőst(Vector2)
* Van-e teleport ahova lehet teleportálni(bool)
* Referencia egy másik teleportra(GameObject)
## Függvények
### Privát 
* `OnTriggerEnter2D(Collider2D collision)` Akkor hívódik meg ha ütközött egy objektummal. Ha az objektum egy hős, akkor vagy egy fix pozícióra, vagy egy másik teleport-ra teleportálja a hőst.
