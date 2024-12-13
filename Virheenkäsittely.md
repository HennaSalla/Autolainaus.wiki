# Virhetilanteiden generointi ja käsittely

Sovelluksen **PostgreSQL**-tietokannan hallintajärjestelmä generoi virheilmoitukset vääristä tietotyypeistä, puuttuvista pakollisista tiedoista tai viite-eheys sääntöjen rikkomuksista. Ne pitää saada pääohjelman `administrative.py` käyttöön. Tämä edellyttää virhetilanteiden generointia kaikissa kirjastoissa ja moduuleissa joita pääohjelma käyttää. Seuraavassa kaaviossa on kuvattu koko ketju:

![Virheenkäsittely kaavio](https://github.com/HennaSalla/Autolainaus/blob/dev-admin/docs/pictures/virheenk%C3%A4sittely.drawio.png)

`dbOperations.py`-moduulissa on määriteltävä virhetilanne (raise error), jotta virhetieto välttyy pääohjelmalle `administrative.py`. Siellä ei enää saa käyttää `raise`-komentoa, koska se johtaisi ajonaikaiseen virheeseen. Pääohjelma reagoi virheeseen luomalla `msgBox`-olion.

Sama tilanne pätee myös kaikkiin muihin moduuleihin, joita sovellus käyttää. Jos niissä on generoitu virheilmoituksia, ne pitää muistaa välittää `raise`-komenolla pääohjelmalle käsiteltäväksi.

Koodikatkelmassa on `dbOperations.py`-moduulin koodi, joka välittää virheen pääohjelmalle. Se perii yleisen sisään rakennetun `Exception`-luokan sekä `psycopg2`-kirjastossa määritellyn `Error`

```python
        # Jos tapahtuu virhe, välitetään se luokaa käytävälle ohjelmalle
        except (Exception, psycopg2.Error) as e:
            raise e
```