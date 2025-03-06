# Päivämäärävalitsin

QtDesignerissa on **Date Edit** elementti (`QDataEdit`), johon voidaan syöttää päivämääriä. Elementin lisäominaisuuksista ei saada muutettua kalenterikontrolliksi valitsemalla **calendarPopup**-valinta

![päivämäärä ja kellon aika](https://i.imgur.com/YUYMdUl.png)

Kellonajat voidaan valita **Time Edit** elementillä (`QTimeEdit`)

Kontorollista valittu päivämäärät ja kellonajat voidaan lukea seuraavasti:

```python
        # OHJELMOIDUT SIGNAALIT
        # ---------------------
        self.ui.dateEdit.dateChanged.connect(self.getDate) # Päivämäärä
        self.ui.timeEdit.timeChanged.connect(self.getTime) # Kellonaika

    # OHJELMOIDUT SLOTIT
    # ------------------
    #Päivämäärävalitsimen metodi
    def getDate(self):
        date = self.ui.dateEdit.date().toPython() # -> objektina 2025-03-24
        self.ui.dateLabel.setText(str(date)) # Muutetaan merkkijonoksi ja päivitetään indikaattori

    # Kellonaikavalitsimen metodi
    def getTime(self):
        time = self.ui.timeEdit.time().toPython() # -> objektina 10:05:32
        self.ui.timeLabel.setText(str(time)) # Muutetaan merkkijonoksi ja päivitetään indikaattori
```