# TeleportTrigger.cs
[Vissza](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki)
## Leírás
Teleportáló, ami elteleportál egy játékost vagy egy fix pozícióra vagy a teleportálandó objektumhoz. A teleportálás történhet valamilyen inputra, vagy egyből.
## Attribútumok
### Publikus
* Referencia a GameManager-re(GameManager)
* Pozíció ahova teleportáljon(Vector2)
* Teleport használati szöveg(Text)
* Várjon-e a teleport valamilyen válaszra(bool)
* Az objektum/hely neve ahova teleportáljon(string)
### Privát
* Hősök száma a teleporton(int)
## Függvények
### Privát
* `OnTriggerEnter2D(Collider2D collision)` Akkor fut le, ha egy objektum ütközik egy másik objektummal. Ha ez az objektum egy hős, akkor vagy egy fix pozícióra teleportálódik, vagy beállítja a hősnek hogy éppen teleport mellett van, és beállítja a nevét is a teleportnak. Növeli egyel a hősök számát. A használati szöveg megjelenik.
* `OnTriggerExit2D(Collider2D collision)` Ha egy hős objektum hagyja el az ütközést, akkor beállítja hogy a hős nincs teleport mellett, és kitörli a teleport nevét a hősnél. Csökkenti egyel hősök számát. Ha nincs egy hős sem a teleport mellett, akkor a használati szöveg eltűnik.