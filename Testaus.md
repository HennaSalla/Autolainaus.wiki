# Sovelluksen testaaminen

Testit on sijoitettu omaan kansioon `tests`. Silloin, kun testit sijaitsevat muualla kuin juuri kansiossa, testikansioon luodaan `__init__.py`-tiedosto, jotta Python-tulkki löytää tiedostot. Projektissa käytetään testaamiseen **pytest**-kirjaston työkaluja. Testausympäristö on määriteltävä ennen testien kirjoittamista. Jos määritystä ei kysytä auttomaattisesti, annetaan komento `ctrl + shift + p` ja syötetään hakuikkunaan `Python: Configure Tests`. Testauskirjastoksi valitaan `Pytest` ja testaushakemistoksi `tests`-kansio. Joskus saatetaan joutua asentamaan testauskirjasto uudelleen. Se tapahtuu komenolla `pip install pytest`.

## Testien kirjoittaminen

Testiä varten luodaan Python-tiedosto. Esim. kun testataan moduulin `cipher.py` toimintoja luodaan tiedosto `test_cipher.py`. Testitiedostojen nimen pitää alkaa `test_`-alkuliiteellä (prefix). Yksikkötestit (unit test) ovat funkitoita, joiden nimi alkaa myös `test_`-alkuliiteellä. Seuraavassa esimerkissä on `chipper.py`-moduulin testejä:

```pythot
# CIPHER.PY -MODUULIN YKSIKKÖTESTIT
# =================================

import pytest # Järjestelmätason virheiden testaus
from lendingModules import cipher # Testattavan moduulin lataus

# Tehdään testaamista varten salakirjoitettu teksti
plainText = b'Selkokieliteksti'
key = b'oqjptt7iNxAnpF4DnKyVmcSv9mu3feeVChxBHZijMsI='
chipherEngine = cipher.createChipher(key)
cryptoText = cipher.encrypt(chipherEngine, plainText)

# Testataan, että salakirjoitettu teksti muuttuu takaisin selkokieliseksi
def test_decrypt():
    assert cipher.decrypt(chipherEngine, cryptoText, True) == plainText 
```