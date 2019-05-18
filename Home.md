Üdvözöllek a 2D-RPG wikin!

# 2D RPG
## Alapkoncepció
Az önálló laboromnak egy 2D felülnézetes RPG, egy középkori fantasy világban, melyben 3 hős segítségével kell végigvinni a történetet.
## Pálya
### Leírás
A játékban éppen most 2 különböző pályarész található, amit sokféleképpen lehet bővíteni.
1. Előre összerakott pályák, amelyek előre meg vannak tervezve. Ezeknek az pályáknak és elemeinek a pozíciója és kinézete nem változik meg új játék kezdetével, vagy az idő múlásával.
2. Procedurálisan generált barlangok is megtalálhatók, melyek minden egyes alkalommal újra vannak generálva.
### Scriptek
* ObjectArray.cs
* MapGenerator.cs
* MeshGenerator.cs
## Karakter
### Leírás
A játékban a játékos és a hős karakterek el vannak különítve egymástól. Az elején ki lehet választani a játékosok számát(1-3), majd mindegyik játékos bír magához egy hőst választani. Mindegyik játékos egyszerre egy hőst irányíthat. A játékoshoz egy hős szorosan hozzá van kapcsolódva. Az irányítás nem a hőshöz van kötve, hanem a játékoshoz, a játékoshoz tartozik az input, ami kivált egy eseményt a saját hősénél.
A játékban két karakter található, egy **Mage**(Varázsló) és egy **Ranger**(Íjász). A karakterek száma tetszőlegesen bővíthető. 
Mindegyik hősnek külön szintje van. A szerzett tapasztalati pontok szétosztódnak az éppen jelenlévő hősök között.

Minden hőshöz tartozik saját inventory, amelyen belül a felvett itemeit tárolja el. Ezen kívül minden hős fel bír magára venni egy sisakot, egy mellvértet, egy fegyvert, egy cipőt és egy kesztyűt, amelyek a hősök stat-jait növelik.
### Scriptek
* Hero.cs
* Mage.cs
* Ranger.cs
* Player.cs
* Inventory.cs
* Slot.cs
* 



