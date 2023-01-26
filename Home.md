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

Käyttöjärjestelmänä on _Windows Server 2022 Standard_

| Asetus | Arvo |
|---|---|
Device name |	JTAD1
Processor |	Intel(R) Core(TM) i5-9500 CPU @ 3.00GHz   3.00 GHz  (4 processors)
Installed RAM |	4,00 GB
Device ID |	218211F6-E347-4415-9230-F2810133F766
Product ID |	00454-10000-00001-AA205
System type |	64-bit operating system, x64-based processor

### Asennetut roolit

Kone on metsän ensimmäinen kotrolleri. Siinä on seuraavat roolit

1. Active Directory Domain Services
2. Domain Name Services

ADDS:n asetukset ovat seuraavat:

```powershell
#
# Windows PowerShell script for AD DS Deployment
#

Import-Module ADDSDeployment
Install-ADDSForest `
-CreateDnsDelegation:$false `
-DatabasePath "C:\Windows\NTDS" `
-DomainMode "WinThreshold" `
-DomainName "systemmaintenance.intra" `
-DomainNetbiosName "SYSTEMMAINTENAN" `
-ForestMode "WinThreshold" `
-InstallDns:$true `
-LogPath "C:\Windows\NTDS" `
-NoRebootOnCompletion:$false `
-SysvolPath "C:\Windows\SYSVOL" `
-Force:$true
```
AD:n palautuksen salasana: **Q2werty**

AD-asennus luo myös DNS-palvelimen siihen lisätään **forwarder**-asetukset luokan DNS-palvelimiin.
Forwarder-palvelimina toimivat Rasekon sisäiset DNS-palvelimet:

Manuaalisesti rekisteröidyt osoitteet:

| DNS-nimi | IP-osoite |
|---|---|
jtad1 | 192.168.192.10
jtad2 | 192.168.192.11
linuxtesti | 192.168.192.60
postgresql | 192.168.192.50

#PostgreSQL-tietokantapalvelin
**ADMINWS**-koneeseen on asennettu PostgreSQL 15 **ED6**-jakeluna. Palvelimeen tehtiin seuraavat asetukset:

* Datahakemisto: `C:\Program Files\PostgreSQL\15\data`
* Windows-palvelutunnus postgresql
* Pääkäyttäjä postgres
* Salasana Q2werty
* TCP-portti 5432
* PGBouncer-portti 6432
* PGagentti
* PostGIS-laajennus
* Ajurit: JDBC, ODBC 64 b sekä .net

Palvelua varten DNS-palvelimelle luotiin aliastietue `postgresql.sysmaintenance.intra`

Palvelimeen sallitaan liikenne kaikista verkon `192.168.192.0/24` osoitteista. Windows-palomuuriin on tehty sääntö, joka sallii liikenteen TCP-porttiin 5432 kaikista IP-osoitteista.

Yhteyksien sallimiseksi `pg_hba.conf`

```
UseRootHint        : True
Timeout(s)         : 3
EnableReordering   : True
IPAddress          : {10.66.0.2, 10.66.0.3}
ReorderedIPAddress : {10.66.0.2, 10.66.0.3}
```

## JTAD2

Järjestelmän toinen hakemistopalvelin on nimeltään _jtad2.sysmaintenance.intra_ ja sillä on kiinteä ip-osoite `192.168.192.11`.

Laiteasetukset ilmenevät seuraavasta taulukosta:

| Asetus | Arvo |
|---|---|
Keskusmuisti | 4 GB
Ytimet | 4
Levytila | 60 GB
Verkkokortti | Host only (WMNet 2)

Käyttöjärjestelmänä on _Windows Server 2019 Standard_