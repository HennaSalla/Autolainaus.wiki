# Käsitemalli

Tietokannan käsitemalli (ER-kaavio) on seuraava:

![Autolainauksen käsitemalli](https://github.com/HennaSalla/Autolainaus/blob/development/docs/pictures/AutolainausArchitect.png)

Tietokanta koostuu kahdesta pääkäsitteestä `lainaaja` ja `auto`. Välittävänä käsitteenä toimii `lainaus` joka yhdistää käsitteet toisiinsa 1-moneen telaatiolla. Käsitemallia luetaan sanallisesti: "Yhdellä lainaajalla on monta lainausta ja autolla on monta lainausta". Lainaustapahtumassa `lainaus` voi olla kerrallaan vain yksi `lainaaja` ja yksi `auto`.