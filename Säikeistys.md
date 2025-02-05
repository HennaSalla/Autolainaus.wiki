# Säikeistys

Monimutkaiset ja prosessori-intensiiviset toiminnot voivat aiheuttaa käyttöliittymän jäätymisen. Sen estämiseksi sovellus voi käyttää **säikeitä (thread)**. **Moniajoa (Multitasking9** tukevat käyttöjärjestelmät kuten MacOS, Windows ja Linux mahdollistavat ohjelman eri toimintojen sijoittamiseen erillisiksi säikeiksi. Moniajossa prosessori suorittaa hetken jokaista säiettä vuorollaan. Ohjelmistokehittäjä voi tarvittaessa määritellä kuinka usein prosessoriaikaa hänen koodaamansa säie saa. Käyttöjärjestelmä kuitenkin muuttaa ohjelmoijan määrittämiä asetuksia tarpeen mukaan. Esim. Windows koneessa aktiivisen ikkunan säie saa prosessoriaikaa useammin kuin muut säikeet (foreground boost).

Koodista, joka estää käyttöliitymän käyttämisen käytrtään usein termiä **blocking code** ja sellaisesta koodista, jonka suorittaminen ei estä pääohjelman suoritusta tai käyttöliittymää toimimasta termiä **non-blocking code**. Helpoin tapa hallita koodia on säkeistäminen (multihreading). Kaikki ohjelmointikielet eivät kuitenkaan tue säikeistystä. Esim. JavaScript ei tue sitä, ja siinä joudutaan toteuttamaan non-blocking code käyttämällä erilaisia asynkronisia funktiorakenteita. Yleensä ne tekevät koodista vaikeasti luettavaa. Pythonissa on suora tuki. Lisäksi **QtCore** tarjoaa omat säikeistysvälineet graafisiin sovelluksiin.

Windows-maailmassa käytettävät käsitteet

* **Prosessi (process)** on ohjelman tekemä muistivaraus koneen keskusmuistissa, sitä ei suoriteta.
* Säie on ohjelman osa jonka **prosessoriydin (core)** suorittaa.
* Jokaisella ohjelmalla on vähintään yksi säie ns. **pääsäie (thread 0)**, vaikkei ohjelmointikielessä olisikiaan säikeistyksen tukea.
* Jos pääsäikeessä tapahtuu virhe, koko ohjelma kaatuu.
* Pääsäie voi käynnistää **alisäikeitä (subthread)**, joiden virheet eivät kaada pääsäiettä.
* Alasäikeitä luodaan yleensä tiedotonkäsittelyä, video- ja sudiovirtaa (stream) varten.
* **Prioriteetti (priority)** määrittelee kuinka usein käyttöjärjestelmä antaa säikeelle prosessoriaikaa. Ohjelmoija määrittelee säikeen ns.**perusprioriteetin (base priority)**, jota käyttöjärjestelmä nostaa tai laskee tarpeen mukaan. Useimmissa tilanteissa prioriteetti jätetään määrittelemättä, jolloin se on **normaali (normal)**.