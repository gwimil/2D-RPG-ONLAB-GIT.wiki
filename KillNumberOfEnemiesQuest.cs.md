# KillNumberOfEnemiesQuest.cs
[Vissza](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki)
## Leírás
Egy olyan küldetést reprezentál, ahol egy adott ellenségből egy adott mennyiséget meg kell ölni.
A [Quest.cs](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki/Quest.cs) osztályból származik le.
## Attribútumok
### Publikus
* Ellenség típusa, amit meg kell ölni(Mobs)
* Ellenség száma, amennyit meg kell ölni(int)
* Tárgy, amit a küldetés befejeztével megkap egy hős(Items)
### Privát
* Éppen megölt ellenségek száma(int)
* Ellenség neve(string)
* MobDeathEventInfo event feliratkozásához hoz szükséges Guid(Guid)
## Függvények
### Privát
* `Start()` Változók inicializálása, feliratkozás a MobDeathEventInfo event-re.
* `OnUnitDied(MobDeathEventInfo obj)` MobDeathEventInfo esemény végbemenésekor hívódik meg ez a függvény. Létrehoz majd elküld egy új QuestDoneEventInfo eseményt. Ezután leiratkozik a MobDeathEventInfo  eseményről.
