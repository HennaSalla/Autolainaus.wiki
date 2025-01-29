# Resurssitiedostot

Kuvat ja kuvakkeet kannattaa tallentaa erilliseen resurssitiedostoon, jolloin sovelluksen muuttaminen `exe`-tiedostoksi **PyInstaller**-ohjelmalla yksinkertaisuu. QtDesigner sisältää **Resource Browser** nimisen työkalun, jonka avulla resurssitiedosto luodaan:

![Resource Browser](https://i.imgur.com/5gQZ8Cg.png)

Esimerkissä on `user.py` ohjelman liityvä kansio `uiPictures` ja siinä olevista kuvista luotu resurssitiedosto. Klikaamalla kiintoavian kuvaa saadaan näkyviin työkalu, jolla resurssitiedosto luodaan:

![uiPictures](https://i.imgur.com/scGOAHT.png)

Luodaan uusi resurssitiedosto (1), jonak jälkeen luodaan virallinen alakansio eri tyypisille resurseille (2). Tämän jälkeen lisätään varsinaiset kuvatiedostot (3).

Resurssitiedosto kannattaa sijoittaa projektin juurihakemistoon. Kuville voi määritellä oman kansion (`uiPictures`), jolloin juureen jäävä tiedosto määrä pysyy järkevänä. `Prefix / Path` on resurssitiedoston virtuaalinen kansio joka mahdolistaa erillisten resursien ryhmittelyn.  Kuvassa se on `Pictures`. Työkalu luo projektin juureen tiedoston `userUiResources_rc.py`-tiedoston.

Tämän jälkeen resurssitedostosta voi valita kuvia ja kuvakkeita käyttöliitymän elementeille: 

![resurssitiedosto näkymä](https://i.imgur.com/XW7WGLs.png) 
