# Django-sovelluksen tuotantoympäristö Debianille
Django-sovelluksen tuotantoympäristö poikeaa sovelluskehityksen aikaisesta ympäristöstä, jossa ei ole riittävää suojausta vihamielistä käyttäjää ajatellen. Seuraavass kuvassa on periaatekaavio tuotantoympäristössä käytettävistä palvelimista ja palveluista:

![alt](https://github.com/TiViOpetus/Django-Debian/raw/main/docs/Pictures/periaatekaavio.png)

**NGINX** on web-palvelu, joka toimii edustapalvelimena ja näkyy sekä internet-käyttäjille että lähiverkon ja langattoman lähiverkon verkon käyttäjille. Django-sovelluksen tietokantana on **PostgreSQL**-tietokantapalvelu, jossa säilytetään sovelluksen muuttuvia tietoja. **Gunicorn** on web-palvelu, joka luo yhteyden Django-sovellukseen. Käyttäjät muodostavat yhteyden NGINX-palvelimeen, joka ohjaa liikenteen Gunicorn:lle. Tarvittaessa edustapalvelimella voidaan ottaa käyttöön HTTPS-protokolla, jolloin liikenne työasemien ja palvelimen välillä saadaan salattua. Gunicorn-Django-PostgreSQL-liikenne voidaan jätää salaamatta, koska se tapahtuu ainoastaan koneen sisäisenä liikenteenä.

## NGINX
NGINX (engine X) on web- ja välityspalvelin (reverse proxy), jolla voidaan suojata varsinaisia web-palvelimia hyökkäyksiltä  tai tehdä kuormituksen tasausta. [esimerkki NGINX-palvelimen käyttämisestä edustuspalvelimena] (https://github.com/TiViOpetus/Jtuki/wiki/NGINX-palvelin) 

## Gunicorn
Gunicor (Green Unicor) on **WSGI**-palvelin (web server Gateway inteface), jonka tejtävänä on ottaa selaimen tai edustuspalvelimen sillä lähettämä HTTP- tai HTTPS-sanomat ja muuntaa ne Django-sovelluksen ymmärtämikisi funkstioksi. Dajngo luo tätä tarklitusta vartyen tiedoston, joka sisältää tarvittavat funktiot. Palvelinta ei kannata käyttää suoraan tuotanto palvelimena, koska siinä ei ole riittävää suojusta. 

## Django
Django on python-pohjainen kehitysympäristö web-sovellusten tekemiseen. Django-sovellusta voi aja ilman erillistä web-palvelinta. Sovelluskehitysvaiheessa palvelin käynnistetään komennolla `python manage.py runserver`. Sovelluskehityspalvelinta ei saa käyttää tuotantotarkoituksiin, se on vain testaamista ja debuggaamista varten.

## PostgreSQL
PostgreSQL on relaaatio- ja tapahtumakäsittelytietokantapalvelin, joka tukee useita eri ohjelmointikieliä. Se toimii useiden eri sovellusten tietovarastona ja siihen on saatavilla monia laajennuksia, kuten **PostGIS**, joka on yleisin paikkatietojen käsitteleyyn kaytetty työkalu.

| VO IP | VO portti | Läh. IP | Läh. Portti | Muunnettu VO IP | Muunnettu VO Portti | Muunnettu läh IP | Muunnettu läh Portti | 
|---|---|---|---|---|---|---|---|
52.85.49.38 | 447 | 192.168.253.216 | 51887 | 52.85.49.38 | 447 | 86.38.83.138 | 60000
52.85.49.38 | 447 | 192.168.253.100 | 4201 | 52.85.49.38 | 447 | 86.38.83.138 | 60001

Taulukossa opettajan kone ja toinen kone ovat muodostaneet yhteyden iltalehden sivuille. Iltalehden palvelin lähettää vastauksen NAT-Palvelimen julkiseen Ip-osoitteeseen  `86.38.83.138`. Kun vastauspaketti tulee taulukosta voidaan lukea alkuperäisen lähettäjän IP-osoite ja porttinumero, johon NAT-palvelin sitten lähettää iltalehdele saamansa viestin. 

Menetelmästä käytetään yleisesti nimitystä dynaaminen NAT. Joskus organisaatio haluaa palvelimen sisäverkkoon jolloin se on saavutettavissa ns. staattisen NAT:n avulla. Menetelmästä käytetään myös nimitystä port forwarding.  


(.venv) mikav@debian:~/varasto$ gunicorn order_from_stock.wsgi:application
[2025-09-02 11:20:23 +0300] [83136] [INFO] Starting gunicorn 23.0.0
[2025-09-02 11:20:23 +0300] [83136] [INFO] Listening at: http://127.0.0.1:8000 (83136)
[2025-09-02 11:20:23 +0300] [83136] [INFO] Using worker: sync
[2025-09-02 11:20:23 +0300] [83137] [INFO] Booting worker with pid: 83137