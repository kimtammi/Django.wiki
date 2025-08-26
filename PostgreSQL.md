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