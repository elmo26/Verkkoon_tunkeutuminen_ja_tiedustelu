# h7 Analyysi

Signaalianalyysitehtävä on tehty kali linux -virtuaalikoneella. Host os linux mint ja hypervisorina kvm. Virtuaalikoneella 4 prosessoria, 8gb ramia ja 80gb levytilaa.

## x) Luntti

### Tee tiivistelmä, "cheatsheet" kurssin alueesta. "Is it actionable?" Laita mukaan tiedot, joilla pystyt käytännössä tekemään verkkoliikenteen analyysia, manipulointia ja purkamista. 

### Sähkömagneettinen spektri

Kaikki langaton tiedonsiirto niin wlan-verkoista kaukosäätimiin ja radiolähetyksiin perustuu radioaaltoihin. Eri taajuudet voi asettaa sähkömagneettiselle spektrille: mitä korkeampi taajuus, sitä isompi tiedonsiirtokyky. Toisaalta, mitä pienempi taajuus, sitä pidempi aallonpituus ja parempi läpäisykyky. Antennin koko myöskin kasvaa mitä pienemmille taajuuksille mennään.

Yleisiä taajuuksia ovat esim wifi-verkot 2,4 ja 5 GHz, sekä 433 MHz, missä useat langattomat laitteet operoi.

### Yleisiä komentoja

Linuksin verkkokortit

* Verkkokortin nimen alku perustuu sen tyyppiin. `lo` = loopback adapteri (localhost), `wl` = WLAN (WiFi) ja en =  Wired Ethernet.
* Esimerkkejä: `lo` = loopback adapteri, `ensp1s0` = langallinen Ethernet verkkokortti, `wlp4s0` = wifi (langaton) verkkokortti.
* Kuinka tarkastaa interfacet : `ip a`

Wireshark - käyttäjän lisäys
* Sudo adduser "user" wireshark

Verkkoyhteyden testaus
* ping -c 8.8.8.8


#### Verkkoliikenteen sieppaus & analyysi


Langattoman liikenteen sieppaus toimii samalla tavalla oli sitten kyseessä wifi-liikenteen sieppaus tai muun radioliikenteen sieppaus, sillä radioaallot liikkuu ilmassa. Esimerkiksi 433MHz alueella toimivia radiosignaaleita vaikka kaukosäätimistä voi siepata `sdr-rtl` tai vastaavilla langattoman liikenteen vastaanottimilla. Wlan-liikennettä voi puolestaan siepata siihen tarkoitetuilla wifi-antenneilla.

Työkalut: `tcpdump` tai `wireshark` Wiresharkilla voi analysoida monenlaista liikennettä, mukaanlukien verkkoliikennettä.

tcpdump: `tcpdump -D` : listaa interfacet, `tcpdump -i interface -w file.pcap` : mikä interface, mihin tiedostoon tallennetaan, `tcpdump -r fle.pcap` : lue tiedostosta.

Wiresharkissa voi filtteröidä liikennettä protokollan, ip osoitteen, mac-osoitteen tms perusteella. Esimerkiksi: `ip.addr == osoite` ja `http.request` 

#### Langaton wlan-liikenne

sieppaamiseen ja murtamiseen voi käyttää `aircrack-ng suite` -ohjelmistoja.
`airmon-ng start/stop interface` : aloittaa/lopettaa verkkokortin monitor-tilan.
`airdump-ng -w file interface`: sieppaa liikennettä annetusta interfacesta (joka on asetettu monitor-tilaan), tallentaa tiedostoon.
`aircrack-ng -w wordlist file.pcap` : voidaan yrittää korkata verkon salaus annetusta tiedostosta hyödyntämällä sanalistaa.

Radioliikenteen sieppaus ja analysointi: rtl_433 on ohjelma tarkoitettu tiettyjen taajuuksien signaalien analysointiin ja tunnistamiseen (mm 433MHz). rtl_433 osaa tunnistaa monia protokollia automaattisesti. `URH` eli universal radio hacker -ohjelmalla voi mm. nauhoittaa, demoduloida, purkaa ja analysoida erilaisia signaaleita ja protokollia.

#### Radiosignaalien analyysi

URHia käyttäessä näytteiden tutkimiseen, tarkista että sample rate on oikein asetettu ja että autodetect parameters-toiminto kuvaa raakabittejä ajassa oikein. Katso toistuuko raakabiteissä jokin kaava.

rtl_433-komennoissa `rtl_433 -r sample`: lue tiedostosta, `rtl_433 -r -A sample`: lue tiedostosta, pulssianalyysi. `rtl_433 -x <optiot> -r sample`: flex dekooderi, tiedosto.

#### NFC ja RFID

NFC tiedonsiirto perustuu komento-vastaus pariin : Command APDU (C-APDU) ja Response APDU (R-APDU). Esim. lukijalaite lähettää kortille (C-APDU) ja kortti vastaa (R-APRDU).

C-APDU:
````
Header:
CLA 1 tavu: Komentoluokka (esim. salattu)
INS 1 tavu: Käskykoodi (esim. READ)
P1 1 tavu: parametri 1
P2 1 tavu: parametri 2
Body:
Lc 0-3 tavua: Data-kentän tavujen määrä (lenght)
Data: kortille lähetettävä hyötykuorma
Le 0-3: odotetun vastausdatan maksimipituus
````

R-ADPU
````
Body:
Data: kortin palauttama hyötykuorma
Trailer:
SW1: suorituksen tilan pääkoodi
SW2 suorituksen tilan tarkenne

````

## a) Analysoi signaali

### Analysoi signaali. Etsi verkosta, tuota tai nauhoita esimerkkisignaali. Analysoi se valitsemallasi työkalulla. 

Päätin etsiä githubista jonkin sopivan näytteen ja analysoida sen `rtl_433`-ohjelmalla. Löysin näytteen nimeltä "keychain-1M38R-alarmoff.cu8" [rtl_433_tests](https://github.com/merbanan/rtl_433_tests/tree/master)-repositoriosta. Kansion readme-tiedoston (Zuckschwerdt 2019) perusteella kyseessä on "Simplisafe Home Security" nimisen firman sensoreista näytteitä. Nappasin näytteen itselleni komennolla `wget https://github.com/merbanan/rtl_433_tests/blob/master/tests/simplisafe/keychain-1M38R-alarmoff.cu8`.

Kokeilin ensin ajamalla vain `rtl_433 -r keychain-1M38R-alarmoff.cu8`, mutta en saanut mitään vastausta. Tämän jälkeen ajoin `rtl_433 -r keychain-1M38R-alarmoff.cu8 -A`, minkä jälkeen näin tuloksia. On luultavasti siis niin, että rtl_433 ei tunnistanut käytössä olevaa protokollaa automaattisesti, eikä siksi osannut dekoodata sitä, sillä ensimmäinen komento ei saanut mitään tulostetta.

<img width="826" height="770" alt="kuva" src="https://github.com/user-attachments/assets/0244dc79-56ea-4854-b820-91270470e006" />

kuva 1. rtl_433

Kuten kuvasta näkyy "detected OOK package" rtl_433 tunnisti liikenteen tyypin on-off keyingiksi, missä radioaaltoa joko lähetetään tai ei. rtl_433 myöskin sanoi guessing modulation: Pulse width modulation with fixed period.

Ohjelma myöskin sanoi lopussa, että "use a flex decoder with -X 'n=name,m=OOK_PWM,s=48,l=304,r=104,g=0,t=102,y=0', joten kokeilin näitä parametreja, mutta en saanut mitään fiksua ulos.

Palasin kyseisen github-repon kansioon missä näyte oli, ja katsoin readme-tiedostosta (Zuckschwerdt 2019) että kyseiset tuotteet käyttää `PIWM`-modulaatiota, joten `rtl_433` ilmeisesti tunnisti modulaation väärin.

Kokeilin vielä manuaalisesti eri sample rateja , mutta en saanut parempaa tulosta kuin aiemmin.






## Lähteet

Karvinen, T 2026. Haaga-Helia ammattikorkeakoulu Verkkoon tunkeutuminen ja tiedustelu -luento 1.12.2026.

Siimes, E 2026. Verkkoon tunkeutuminen ja tiedustelu -kurssin aiemmat tehtävät.

tcpdump manpages 2026. Luettu 6.12.2026. Luettavissa: https://www.tcpdump.org/manpages/tcpdump.1.html

Zuckschwerdt, R 2019. Simplisafe Home Security Luettu 6.12.2026. Luettavissa: https://github.com/merbanan/rtl_433_tests/blob/master/tests/simplisafe/readme.md
