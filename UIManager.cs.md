# UIManager.cs
[Vissza](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki)
## Leírás
A hősökhöz tartozó UI pozíciójáért felelős Script. Fix pozíciókra állítja az UI-okat.
## Attribútumok
### Publikus
* Referencia a Mage hősre(Hero)
* Referencia a Mage hős inventory objektumának RectTransform-jára(RectTransform)
* Referencia a Mage hős HP slider objektumának RectTransform-jára(RectTransform)
* Referencia a Mage hős Mana Slider objektumának RectTransform-jára(RectTransform)
* Referencia a Mage hős alap támadás ikon objektumának RectTransform-jára(RectTransform)
* Referencia a Mage hős spell1 támadás ikon objektumának RectTransform-jára(RectTransform)
* Referencia a Mage hős spell2 támadás ikon objektumának RectTransform-jára(RectTransform)
* Referencia a Mage hősre(Hero)
* Referencia a Ranger hős inventory objektumának RectTransform-jára(RectTransform)
* Referencia a Ranger hős HP slider objektumának RectTransform-jára(RectTransform)
* Referencia a Ranger hős Mana Slider objektumának RectTransform-jára(RectTransform)
* Referencia a Ranger hős alap támadás ikon objektumának RectTransform-jára(RectTransform)
* Referencia a Ranger hős spell1 támadás ikon objektumának RectTransform-jára(RectTransform)
* Referencia a Ranger hős spell2 támadás ikon objektumának RectTransform-jára(RectTransform)
* Referencia a Warrior hősre(Hero)
* Referencia a Warrior hős inventory objektumának RectTransform-jára(RectTransform)
* Referencia a Warrior hős HP slider objektumának RectTransform-jára(RectTransform)
* Referencia a Warrior hős Mana Slider objektumának RectTransform-jára(RectTransform)
* Referencia a Warrior hős alap támadás ikon objektumának RectTransform-jára(RectTransform)
* Referencia a Warrior hős spell1 támadás ikon objektumának RectTransform-jára(RectTransform)
* Referencia a Warrior hős spell2 támadás ikon objektumának RectTransform-jára(RectTransform)
* Változtatni kell-e az UI-t(bool)
### Privát
* Egy átmeneti inventory RectTransform(RectTransform)
* Egy átmeneti HP sliderRectTransform(RectTransform)
* Egy átmeneti Mana sliderRectTransform(RectTransform)
* Egy átmeneti alap támadás ikon RectTransform(RectTransform)
* Egy átmeneti spell1 támadás ikon RectTransform(RectTransform)
* Egy átmeneti spell2 támadás ikon RectTransform(RectTransform)
* Egy átmeneti Mage hős inventory objektum RectTransform(RectTransform)
* Egy átmeneti Mage hős HP slider objektum RectTransform(RectTransform)
* Egy átmeneti Mage hős Mana Slider objektum RectTransform(RectTransform)
* Egy átmeneti Mage hős alap támadás ikon objektum RectTransform(RectTransform)
* Egy átmeneti Mage hős spell1 támadás ikon objektum RectTransform(RectTransform)
* Egy átmeneti Mage hős spell2 támadás ikon objektum RectTransform(RectTransform)
* Egy átmeneti Ranger hős inventory objektum RectTransform(RectTransform)
* Egy átmeneti Ranger hős HP slider objektum RectTransform(RectTransform)
* Egy átmeneti Ranger hős Mana Slider objektum RectTransform(RectTransform)
* Egy átmeneti Ranger hős alap támadás ikon objektum RectTransform(RectTransform)
* Egy átmeneti Ranger hős spell1 támadás ikon objektum RectTransform(RectTransform)
* Egy átmeneti Ranger hős spell2 támadás ikon objektum RectTransform(RectTransform)
* Egy átmeneti Warrior hős inventory objektum RectTransform(RectTransform)
* Egy átmeneti Warrior hős HP slider objektum RectTransform(RectTransform)
* Egy átmeneti Warrior hős Mana Slider objektum RectTransform(RectTransform)
* Egy átmeneti Warrior hős alap támadás ikon objektum RectTransform(RectTransform)
* Egy átmeneti Warrior hős spell1 támadás ikon objektum RectTransform(RectTransform)
* Egy átmeneti Warrior hős spell2 támadás ikon objektum RectTransform(RectTransform)
* Egy segítő objektum ami beállítja az átmeneti RectTransform-okat(GameObject)
## Függvények
### Privát
* `Awake()` Változók inicializálása. A hősök átmeneti objektum **RectTransform**-jainak inicializálása a hősök objektum **RectTransform**-jaival. Átmeneti **RectTransform**-ok beállítása egy objektum segítségével.
*  `OnGUI()` Beállítja az UI-okat a megfelelő helyere, ha az UI-okat változtatni kell.
* `SetUIToPlayerPosition()` Összehasonlítja a jelenlévő hősök x pozícióját. Amelyik hős x pozíciója a legkisebb, annak minden UI része (**RectTransform**) a képernyő bal oldalán lesz, a legnagyobb x pozíciójú hősnek pedig a képernyő jobb oldalán. Ha három hős van jelen akkor az utolsó hősnek a **RectTransform**-ja középen lesz.


