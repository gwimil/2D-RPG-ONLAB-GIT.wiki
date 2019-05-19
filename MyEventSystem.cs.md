# MyEventSystem.cs
[Vissza](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki)
## Leírás
Egyedi eseménykezelő, amivel egyszerre több eseménykezelő lehet a játékban, amik egymástól függetlenül működnek. Itt minden játékosnak saját eseménykezelője van. Az EventSystem osztályból származik le.
## Függvények
### Protected
* `OnEnable()` Meghívja az ős osztály **OnEnable** függvényét.
* `Update()` Létrehoz egy új eseménykezelőt, amit beállít az éppen futó eseménykezelőre. A jelenlegi eseménykezelőjét beállítja saját magára. Meghívja az ős osztály **Update** függvényét, majd a jelenlegi eseménykezelőjét beállítja a létrehozott eseménykezelőjére.