# Käyttöjärjestelmä
 
Koneeseen asennettiin Debian 13.0.0 Linux Debian.org:n viralliselta [Lataussivulta](https://www.debian.org/distrib/), josta valittiin `netinst.iso` -levykuva. Asennusta varten tehtiin VMWare-virtuaalikone, jolla seuraavat asetukset.

<img width="428" height="430" alt="image" src="https://github.com/user-attachments/assets/32997b3c-ef57-4035-87eb-df5ffbdd2e0b" />

Käyttöjärjestelmän asennuksessa käytettiin seuraavia asetuksia.

* Maa-asetus: Suomi
* Näppäimistö asetus: Suomi
* Sijainta: Suomi
* koneen nimi: Debian
* Verkon nimi: django.intra
* Root tunnus: `root`
* Root-tunnuksen salasana: `Q2werty7`
* Ensimmäinen käyttäjä: `Kim Tammi`
* Ensimmäinen käyttäjä tunnus: `kimt`
* Ensimmäisen käyttäjän salasana: Q2werty7
* Levyosiointi: Koko levy ja luodaan LVM asetukset, levyä ei salata. -> sda tiedostojärjestelmä ext4

Asennuksessa lisätään automaattisesti òpen-vm-tools`virtuaalikoneeseen. 

## Kiinteät IP-asetukset

* Ip-osoite: 192.168.196.100 (VMWare NAT-verkon reititin)
* Reititin: 192.168.196.2 (VMWare NAT-verkon DNS)
* DNS-palvelin: 