# QuestManager.cs
[Vissza](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki)
## Leírás
A küldetések menedzselését végzi.
## Attribútumok
### Publikus
* Az éppen jelen lévő küldetés referenciája(static Quest)
* Az elérhető küldetések listája(List<Quest>)
* Küldetésekhez szükséges ellenséges egységek listája(Mobs[])
* Küldetésből szerezhető tárgyak listája(Items[])
### Privát
* QuestDoneEventInfo event feliratkozásához hoz szükséges Guid(Guid)
## Függvények
### Privát
* `Start()` Első küldetés inicializálása és létrehozása objektumként. Feliratkozás a **QuestDoneEventInfo** event-re
* `QuestDone(QuestDoneEventInfo qd)` Ha egy küldetés végrehajtódott, akkor a következő küldetés inicializálódik és létrehozódik objektumként.