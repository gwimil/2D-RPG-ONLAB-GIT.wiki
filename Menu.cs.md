# Menu.cs
[Vissza](https://github.com/gwimil/2D-RPG-ONLAB-GIT/wiki)
## Leírás
A játék megkezdése előtti menüért, a játékosok és hősök kiválasztásáért felelős. Ez az osztály az alap namescape-ben van.
## Attribútumok
### Publikus
* Játék gomb(Button)
* Beállítások gomb(Button)
* Kilépés gomb(Button)
* Vissza gomb(Button)
* Egy játékos gomb(Button)
* Két játékos gomb(Button)
* Három játékos gomb(Button)
* Válassz hőst felirat(Text)
* Menü háttér(Image)
* Referencia a Warrior hősre(GameObject)
* Referencia a Ranger hősre(GameObject)
* Referencia a Mage hősre(GameObject)
### Privát
* Warrior hős gomb(Button)
* Ranger hős gomb(Button)
* Mage hős gomb(Button)
* Hős választó játékos száma(int)
* Referencia az az eseménykezelő által először kiválasztott objektumra(GameObject)
## Függvények
### Privát
* `Start()` Megfelelő gombok aktiválása, a gombok **listener**-jeinek megadása, az eseménykezelő első kiválasztott objektumának beállítása.
* `Update()` Az eseménykezelő beállítja a legutóbb kiválasztott objektumot a éppen kiválasztott objektumnak.
* `ClickOnPlay()` A megfelelő gombok objektumát bekapcsolja, kikapcsolja.
* `ClickOnSettings()` A megfelelő gombok objektumát bekapcsolja, kikapcsolja.
* `ClickOnQuit()` Kilép az applikációból.
* `turnMainMenu(bool b)` A megfelelő gombok objektumát bekapcsolja, kikapcsolja.
* `ClickOnBack()` A megfelelő gombok objektumát bekapcsolja, kikapcsolja.
* `ClickOnPlayer1Number()` Beállítja a játékosok számát egyre a **MenuData**-ban. Ezután továbblép a hősválasztásra.
* `ClickOnPlayer2Number()` Beállítja a játékosok számát kettőre a **MenuData**-ban. Ezután továbblép a hősválasztásra.
* `ClickOnPlayer3Number()` Beállítja a játékosok számát háromra a **MenuData**-ban. Ezután továbblép a hősválasztásra.
* `PlayersSelected()` Első játékos választ hőst, ezt kiírja a képernyőre. A megfelelő gombok objektumát bekapcsolja, kikapcsolja.
* `AddMage()` Hozzáadja a megfelelő játékoshoz a **Mage** hőst a **MenuData**-ban. Ezután leellenőrzi mennyi játékos választott hőst eddig.
* `AddRanger()` Hozzáadja a megfelelő játékoshoz a **Ranger** hőst a **MenuData**-ban. Ezután leellenőrzi mennyi játékos választott hőst eddig.
* `AddWarrior()` Hozzáadja a megfelelő játékoshoz a **Warrior** hőst a **MenuData**-ban. Ezután leellenőrzi mennyi játékos választott hőst eddig.
* `CheckToStartGame()` Ha a megfelelő számú játékos választott hőst, akkor elindítja a **MainScene**-t, amivel elkezdődik a játék. Ellenkező esetben a következő játékos választ hőst.
