# Päivämäärävalitsin

QtDesignerissa on **Date Edit** elementti (`QDataEdit`), johon voidaan syöttää päivämääriä. Elementin lisäominaisuuksista ei saada muutettua kalenterikontrolliksi valitsemalla **calendarPopup**-valinta

![päivämäärä ja kellon aika](https://i.imgur.com/YUYMdUl.png)

Kellonajat voidaan valita **Time Edit** elementillä (`QTimeEdit`)

Kontorollista valittu päivämäärät ja kellonajat voidaan lukea seuraavasti:

```python
# OHJELMOIDUT SIGNAALIT
        # ---------------------
        
        # Kun päivämäärävalitsinta on päivitetty kutsutaan slottia
        self.ui.dateEdit.dateChanged.connect(self.getDate)
        
          	
    # OHJELMOIDUT SLOTIT
    # ------------------

    # Päivämäärävalitsimen metodi
    def getDate(self):
        pythonDate = self.ui.dateEdit.date().toPython() # Python päivä 2025-03-06
        osDefaultDate = self.ui.dateEdit.date().toString() # Käyttöjärjestelmän oletusmuoto Thu Mar 6 2025
```