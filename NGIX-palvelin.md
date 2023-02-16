# NGInx-palvelin
Web-palvetuita ja niiden kuormituksen tasausta varten järjestelmään listtiin NGIX-palvelin. Se toimii sekä web-palvelimena että välityspalvelimena (reverse proxy) kahteen muuhun www-palvelimeen.

![NGINX-välityspalvelin](https://github.com/MiikaSallinen/Jtuki/blob/main/docs/pictures/Ngix_konfiguraatio.png)

Organisaation ulkopuolelle näkyväksi web-palvelimeksi määriutellään NGINX-palvelin. Palomuurisäännöt mahdollistavat liikenteen koneen **http** ja **https** portteihin. Palvelimelle voidaan sijoittaa yksinkertaisia staattisia www-sivuja. Dynaamiset esim. tietokantaa käyttävät www-sivut on sijoitettu kahdelle identtiselle palvelimelle. NGINX-palvelin jakaa liikenteen tasan näiden kahden palvelimen välillä, jolloin kumpikaan dynaamisista www-palvelimista ei tukehdu internetistä tuleviin sivupyyntöihin. Suoraa liikennettä internetistä näihin kahteen palvelimeen ei sallita. Tässä ratkaisussa NGINX-palvelin toimii ns. reverse proxy -palvelimena.