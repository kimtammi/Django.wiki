# Tietokantapalvelin

Tietokantapalvelimena toimii **PostrgreSQL 17**, joka asennetaan **Debian**-jakelun repositiossa. Seuraavissa ohjeisssa asennukset tehdään `root` -tunnuksella. Jos asennuksia tehdään omalla tunnuksella  komentojen alkuun lisätään `sudo`-komento. Tavallinen käyttäjä voi siirtyä `root`-käyttäjäksi komennolla `su -l`Tai`sudo su`. Kun käyttäjä on lisätty sudoers-ryhmään käyttäjän on kirjauduttava ulos ja takaisin, jotta sudo-komenennot toimii oikein. 

Asennuas suoritetaan komennolla `apt-get install postgresql postgresql-contrib`. 

Asennuksessa on olennaista oikea merkkilajin ja aakkostuksen saaminen käyttöön. Suomalaiset asetukset ovat seuraavat:

* Merkkilaji: UTF-8
* Aakostus: Fi-Fi
* Aikavyöhyke: Helsinki

Asennuksen onnistumisen voi tarkistaa komennolla `systemctl status postrsql`. 

Kun palvelin on asennettu käyttöjärjestelmään on lisätty `postgres`-käyttäjätunnus. Se on tietokantapalvelimen käyttäjätunnus. Asennuksessa tunnukselle ei ole määritelty salasanaa. Se määritellään komennolla `passwd postgres. Ohjelma kysyy salasanan, joksi annettiin `Q2werty7. 

Tunnuksen tominnan voi testata vaihtamalla käyttäjätunnuksesksi `postgres`ja käyttää **psql**. Käyttäjätunnus vaihdetaan komennoolla `su postgres`.
 Testaamisenn voi tehdä avaamalla konsoli komennolla `psql` ja listaamalla tietokannat komennolla `\l. Tietokantalistan saa suljettua komennolla `\q` SQL-konsolista voi poistua komenolla `exit`

```
                                                      List of databases
   Name    |   Owner   | Encoding | Locale Provider |   Collate   |    Ctype    | Locale | ICU Rules |   Access privileges   
-----------+-----------+----------+-----------------+-------------+-------------+--------+-----------+-----------------------
 postgres  | postgres  | UTF8     | libc            | fi_FI.UTF-8 | fi_FI.UTF-8 |        |           | 
 template0 | postgres  | UTF8     | libc            | fi_FI.UTF-8 | fi_FI.UTF-8 |        |           | =c/postgres          +
           |           |          |                 |             |             |        |           | postgres=CTc/postgres
 template1 | postgres  | UTF8     | libc            | fi_FI.UTF-8 | fi_FI.UTF-8 |        |           | =c/postgres          +
           |           |          |                 |             |             |        |           | postgres=CTc/postgres
 varasto   | stockuser | UTF8     | libc            | fi_FI.UTF-8 | fi_FI.UTF-8 |        |           | 
(4 rows)

``` 
Tulosteessa näkyvät hallintatietokanta `postgres` sekä mallitietokannat, joiden aakkostusasetukset (collate) on suomalaisen standardin mukaiset. Viimeisessä sarakkeessa näkyvät käyttöoikeudet.

## Django-tietokannan luominen
Django-sovellusta varten luodaan tietokanta `varasto` ja sovellusta varten käyttäjärooli `stockuser`. Luonti tapahtuu seuraavilla komennoilla:
```
CREATE USER stockuser WITH PASSWORD 'Q2werty7';
CREATE DATABASE varasto;
ALTER DATABASE varasto OWNER TO stockuser;
GRANT ALL PRIVILEGES ON DATABASE varasto TO postgres;
```