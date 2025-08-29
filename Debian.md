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

<img width="411" height="459" alt="image" src="https://github.com/user-attachments/assets/784d5a63-45ef-4232-a2cf-0e9de66c7532" />

Valitse verkko (1) ja sieltä kiinteä verkko (2) ja siirry asetuksiin (2).

IP-osoite: 192.168.196.100/24
Reititin: 192.168.196.2 (VMWare NAT-verkon reititin)
DNS-palvelin: 192.168.196.2 (VMWare NAT-verkon DNS)
IPv6 poistettu käytöstä
💡 Oikea tietokone eli VMWare Host käyttää IP-osoitetta 192.168.196.1 liikennöidessään NAT-verkkoon.

## Alkutoimet pääkäyttäjänä
Debian-koneen käyttäminen edellyttää pääkäyttöoikeuksia. Kun koneeseen on kirjauduttu ensimmäisen käyttäjän tunnuksella, käyttöoikeudet eivät riitä sovellusten tai asennuspakettien lisäämiseen. Komennolla `su -l` ja antamalla `root`-tunnuksen salasana. Monissa ohjeissa asennukset tehdään tavallisena käyttäjänä, joka käyttää pääkäyttäjän oikeuksia. Tällöin asennuskomennot alkavat komenolla `sudo` (super user do).

### Sudoers-ryhmä
Ensimmäisen käyttäjän kimt lisääminen Sudoers-ryhmään tehdään komennolla: usermod -aG sudo kimt. Toinen vaihtoehto on sudo adduser mikav. Lisäyksen jälkeen kone on käynnistettävä uudelleen, jotta muutos astuu voimaan.