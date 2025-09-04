# Välityspalvelin
NGINX on web-palvelin ja välityspalvelin, jonka tehtävänä on suojata python-pohjaista **Gunicorn**-palvelinta hyökkäyksiltä ja mahdollistaa sivujen toiminta ilman Gunicorniin asennettavaa HTTPS-varmennetta.

## Asennus

Palvelin asennetaan Debianin repositiossa komennolla `apt-get install nginx`. Asennuksen jälkeen palvelimen tilan voi tarkistaa klomennolla`systemctl status nginx`. Pälvelimen pitäisi näkyä paikallisessa koneessa selaimella URL-osoitteessa  `http://localhost`tai `http://127.0.0.1`.

## Staattiset WWW-sivut
Staattiset sivut tallennentaan oletuksena hakemistoon `/var/www/html`. Palvelimen oletuskonfiguraatio löytyy hakemistosta `/etc/nginx/sites-enabled` nimellä `default`.