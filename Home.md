# Järjestelmätuen ympäristö

Palvelimet on toteutettu virtualisoituna **VMWare**-alustalle. Sen rakenne on seuraava:

![JTVerkko](https://user-images.githubusercontent.com/122879656/212892302-adb6ffa7-7a20-4608-b21e-577a1c7befab.png)

## JTAD1

Järjestelmän ensimmäinen hakemistopalvelin on nimeltään _jtad1.sysmaintenance.intra_ ja sillä on kiinteä ip-osoite `192.168.192.10`.

Laiteasetukset ilmenevät seuraavasta taulukosta:

| Asetus | Arvo |
|---|---|
Keskusmuisti | 4 GB
Ytimet | 4
Levytila | 60 GB
Verkkokortti | Host only (WMNet 2)

## JTAD2

Järjestelmän toinen hakemistopalvelin on nimeltään _jtad2.sysmaintenance.intra_ ja sillä on kiinteä ip-osoite `192.168.192.11`.

Laiteasetukset ilmenevät seuraavasta taulukosta:

| Asetus | Arvo |
|---|---|
Keskusmuisti | 4 GB
Ytimet | 4
Levytila | 60 GB
Verkkokortti | Host only (WMNet 2)