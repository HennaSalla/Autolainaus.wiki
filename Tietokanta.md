# Käsitemalli

Tietokannan käsitemalli (ER-kaavio) on seuraava:

![Autolainauksen käsitemalli](https://github.com/HennaSalla/Autolainaus/blob/dev-admin/docs/pictures/AutolainausArchitect.png.png?raw=true)

Tietokanta koostuu kahdesta pääkäsitteestä `lainaaja` ja `auto`. Välittävänä käsitteenä toimii `lainaus` joka yhdistää käsitteet toisiinsa 1-moneen telaatiolla. Käsitemallia luetaan sanallisesti: "Yhdellä lainaajalla on monta lainausta ja autolla on monta lainausta". Lainaustapahtumassa `lainaus` voi olla kerrallaan vain yksi `lainaaja` ja yksi `auto`.

# Tietokannan hallintajärjestelmä

Sovelluksen tietokannaksi on ennalta valittu **PostgreSQL**, joka on valmiiksi asennettuna työasemissa. Hallinta tapahtuu **PG-Admin**-ohjelman avulla.

> 💡 opekoneeseen on asennettu myös PostgreSQL versio 17. Se käyttää porttia 5433 ja salasana on se tuttu vakiosalasana

```
Installation Directory: C:\Program Files\PostgreSQL\17
Server Installation Directory: C:\Program Files\PostgreSQL\17
Data Directory: C:\Program Files\PostgreSQL\17\data
Database Port: 5433
Database Superuser: postgres
Operating System Account: NT AUTHORITY\NetworkService
Database Service: postgresql-x64-17
Command Line Tools Installation Directory: C:\Program Files\PostgreSQL\17
pgAdmin4 Installation Directory: C:\Program Files\PostgreSQL\17\pgAdmin 4
Stack Builder Installation Directory: C:\Program Files\PostgreSQL\17
Installation Log: C:\Users\MikaVainio\AppData\Local\Temp\install-postgresql.log
```
> 💡 Jos SQL Power Arcitect -ohjelma hukkaa tietokanta-ajureita, poista `pl.ini`-tiedosto ja käynnistä ohjelma uudelleen. Tiedosto on käyttäjän profiilipolussa esim. `C:\Users\adm.STARSOFT\pl.ini`. Polku löytyy ohjelman valikosta: `File - User Preference - General`

# Moduuli tietokannan käsittelyyn

Autolainaussovellusta varten on tehty moduuli `dbOperations.py`, joka mahdollistaa sovelluksen vaatimien tietokantaoperaatoreiden tekemisen. Varsinainen tietokantayhteys määritellään olionmuodostimessa ja luokka sisältää metodit **CRUD**-operaatioihin (Create, Read, Update, Delete). Konstruktori-metodi on seuraava:

```python
```

## Tiedon lisääminen

Tiedon lisääminen tapahtuu `addToTable`-metodin avulla. Metodi on tehty seuraavalla tavalla:

```python
```