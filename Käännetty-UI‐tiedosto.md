# Python-kielelle käännetty UI-tiedosto

QTDesigner tuottaa **XML** (eXtensible Markup Language) tiedostoja, joissa on ohjeet käyttöliittymän piirtämiseen. Ohjelmointikielet eivät kuitenkaan osaa suoraan käyttää niitä. PySide-projektissa yleensä tehdään erillinen Python-tiedosto, jossa XML-ohjeet ovat suoraan Python-muodossa. UI-tiedosto voidaan muuttaa joko komenolla `Pyside-uic uitiedosto.ui -o pythontiedosto.py` tai asettamalla Visula Studio Codeen **Qt for Python**-laajennus, joka suorittaa konversion automaattisesti aina kuin UI-tiedosto tallennetaan Qt Designer-ohjelmassa. Laajennus luo UI-tiedostosta `_ui.py`-loppuisen tiedoston. Projektissa kannataakin nimetä tiedostot esim. seuraavasti: UI-tiedosto `mainWindow.ui`, käänetty käyttöliittymätiedosto `mainWindow_ui.py` ja varsinaisen ohjelmiston `mainWindow.py`. Tällä tavoin tiedostojen nimet liittävät toisiinsa kuuluvat tiedosto yhteen.

## Varsinaisen sovelluksen ja käyttöliitymän yhdistäminen

Jos alkuperäistä käyttöliitymää `mainWindow.ui` muokataan, kaikki käänettyn käyttöliitymään `mainWindow_ui.py` tehdyt muutokset menetetään. Tästä syystä kaikki oma koodi pitäisi kirjoittaa varsinaiseen ohjelmatiedostoon `mainWindow.py`- Seuraavassa esimerkissä on mallinne, jonka avulla voi yhdistää käyttöliitymän varsinaiseen ohjelmatiedostoon.

```python
# PYSIDE6-MALLINE SOVELLUKSEN PÄÄIKKUNAN LUOMISEEN
# KÄÄNNETYSTÄ KÄYTTÖLIITTYMÄTIEDOSTOSTA (mainWindow_ui.py)
# ========================================================

# KIRJASTOJEN JA MODUULIEN LATAUKSET
# ----------------------------------
import os # Polkumääritykset
import sys # Käynnistysargumentit

from PySide6 import QtWidgets # Qt-vimpaimet
from mainWindow_ui import Ui_MainWindow # Käännetyn käyttöliittymän luokka

# Määritellään luokka, joka perii QMainWindow- ja Ui_MainWindow-luokan
class MainWindow(QtWidgets.QMainWindow, Ui_MainWindow):
    """A class for creating main window for the application"""
    
    # Määritellään olionmuodostin ja kutsutaan yliluokkien muodostimia
    def __init__(self):
        super().__init__()

        # Luodaan käyttöliittymä konvertoidun tiedoston perusteella MainWindow:n ui-ominaisuudeksi. Tämä suojaa lopun MainWindow-olion ylikirjoitukselta, kun ui-tiedostoa päivitetään
        self.ui = Ui_MainWindow()

        # Kutsutaan käyttöliittymän muodostusmetodia setupUi
        self.ui.setupUi(self)
```

Ohjelman alussa ladataan tarvittavat kirjastot ja moduulit, joiden joukossa on käänetty käyttöliitymä `mainWindow_ui.py`. Sen jälkeen määritellään luokka `MainWindow`, joka perii kahden eri luokan ominaisuudet ja metodit: `QMainWindow`on PySide:n luokka, joka pitää sisällään pääohjelman vaatimat toiminnot. `Ui_MainWindow`-luokka kuuluu käänettyyn käyttöliitymään ja tuo kaikki käyttöliitymän elementit pääohjelmaan.

Varsinainen käyttöliitymä luodaan `MainWindow`-luokan olioihin ominaisuutena `self.ui = Ui_Mainwindow()` komenolla, jossa kutsutaan käänetyn käyttöliittymän konstruktorimetodia. Käyttöliitymä ei kuitenkaan ole suoraan käytettävissä, vaan se aktivoidaan metodilla `self.ui.setupUi(self)`