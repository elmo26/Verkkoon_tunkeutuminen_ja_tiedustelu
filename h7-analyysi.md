# h7 Analyysi

Molemmat signaalianalyysitehtävät on tehty kali linux -virtuaalikoneella. Host os linux mint ja hypervisorina kvm. Virtuaalikoneella 4 prosessoria, 8gb ramia ja 80gb levytilaa.

## x) Luntti

### Tee tiivistelmä, "cheatsheet" kurssin alueesta. "Is it actionable?" Laita mukaan tiedot, joilla pystyt käytännössä tekemään verkkoliikenteen analyysia, manipulointia ja purkamista. 

### Sähkömagneettinen spektri

Kaikki langaton tiedonsiirto niin wlan-verkoista kaukosäätimiin ja radiolähetyksiin perustuu radioaaltoihin. Eri taajuudet voi asettaa sähkömagneettiselle spektrille: mitä korkeampi taajuus, sitä isompi tiedonsiirtokyky. Toisaalta, mitä pienempi taajuus, sitä pidempi aallonpituus ja parempi läpäisykyky. Antennin koko myöskin kasvaa mitä pienemmille taajuuksille mennään.

Yleisiä taajuuksia ovat esim wifi-verkot 2,4 ja 5 GHz, sekä 433 MHz, missä useat langattomat laitteet operoi.

### Liikenteen sieppaus & analyysi

Langattoman liikenteen sieppaus toimii samalla tavalla oli sitten kyseessä wifi-liikenteen sieppaus tai muun radioliikenteen sieppaus, sillä radioaallot liikkuu ilmassa. Esimerkiksi 433MHz alueella toimivia radiosignaaleita vaikka kaukosäätimistä voi siepata `sdr-rtl` tai vastaavilla langattoman liikenteen vastaanottimilla. Wlan-liikennettä voi puolestaan siepata siihen tarkoitetuilla wifi-antenneilla.

#### Verkkoliikenteen sieppaus

voi käyttää `tcpdump` tai `wireshark` ohjelmia. 

tcpdump: `tcpdump -D` : listaa interfacet, `tcpdump -i interface -w file.pcap` : mikä interface, mihin tiedostoon tallennetaan, `tcpdump -r fle.pcap` : lue tiedostosta.

Wiresharkissa voi filtteröidä liikennettä protokollan, ip osoitteen, mac-osoitteen tms perusteella. Esimerkiksi: `ip.addr == osoite` ja `http.request` 

#### Langaton wlan-liikenne

sieppaamiseen ja murtamiseen voi käyttää `aircrack-ng suite` -ohjelmistoja.
`airmon-ng start/stop interface` : aloittaa/lopettaa verkkokortin monitor-tilan.
`airdump-ng -w file interface`: sieppaa liikennettä annetusta interfacesta, tallentaa tiedostoon.
`aircrack-ng -w wordlist file.pcap` : voidaan yrittää korkata verkon salaus annetusta tiedostosta.

Radioliikenteen sieppaus ja analysointi: rtl_433 on ohjelma tarkoitettu tiettyjen taajuuksien signaalien analysointiin ja tunnistamiseen (mm 433MHz). rtl_433 osaa tunnistaa monia protokollia automaattisesti. `URH` eli universal radio hacker -ohjelmalla voi mm. nauhoittaa, demoduloida, purkaa ja analysoida erilaisia signaaleita ja protokollia.

#### Radiosignaalien analyysi URH:lla

Tarkista että sample rate on oikein asetettu ja että autodetect parameters-toiminto kuvaa raakabittejä ajassa oikein. Katso toistuuko raakabiteissä jokin kaava.



## a) Analysoi signaali

### Analysoi signaali. Etsi verkosta, tuota tai nauhoita esimerkkisignaali. Analysoi se valitsemallasi työkalulla. 

Päätin etsiä githubista jonkin sopivan näytteen ja analysoida sen `rtl_433`-ohjelmalla. Löysin näytteen nimeltä "keychain-1M38R-alarmoff.cu8" [rtl_433_tests](https://github.com/merbanan/rtl_433_tests/tree/master)-repositoriosta. Nappasin näytteen itselleni komennolla `wget https://github.com/merbanan/rtl_433_tests/blob/master/tests/simplisafe/keychain-1M38R-alarmoff.cu8`.



## b) Vapaaehtoinen bonus

### Analysoi jokin signaalin urh-sovelluksella. Pyri myös tunnistamaan eri kenttien (bittien) merkitys, esimerkiksi laitteen ID tai päälle ja pois.

Olin tunnilla nauhoittanut näytteen painemalla nexa-kaukosäätimen eri nappeja. Avasin näytteen suoraan urh-ohjelmassa. Käytin autodetect parameters -ominaisuutta ja pyrin katsomaan että kentät ovat oikein. Modulaatioksi tuli ASK eli Amplitude-shift keying, jossa kantoaallon amplitudi eli voimakkuus vaihtelee.

Autodetect parameters katsoi yhden raakabitin olevan ajassa 300 mikrosekuntia. Maalailin hieman symboleita ja pääsin itse lähemmäksi 260, joten vaihdoin tämän arvon automaattisesti.

<img width="2880" height="1800" alt="image" src="https://github.com/user-attachments/assets/76168735-73fc-4cb1-b6b8-f0ca49758a26" />

Urh, raakabitti ajassa

Kuten kaikki tietää, yksi tavu on 8 bittiä, joten yritin etsiä tästä signaalista jotakin toistuvaa kuviota. Näyttäisi oleva niin, että raakabitteinä toistuu joko 10100000 tai vastaavasti 10000010.

<img width="2880" height="1800" alt="image" src="https://github.com/user-attachments/assets/88527151-de19-4245-a36e-bbd3f4a1cfce" />

Urh, raakabittien kuviot

Menin urhissa edit -> decoding ja substitution, missä voi määritellä oman dekoodauksen.

<img width="2880" height="1800" alt="image" src="https://github.com/user-attachments/assets/7723cd67-6581-4279-bd44-4cbc806bb384" />

Urh dekoodaus


## Lähteet

Karvinen, T 2026. Haaga-Helia ammattikorkeakoulu Verkkoon tunkeutuminen ja tiedustelu -luento 1.12.2026.

Siimes, E 2026. Verkkoon tunkeutuminen ja tiedustelu -kurssin aiemmat tehtävät.

tcpdump manpages 2026. Luettu 6.12.2026. Luettavissa: https://www.tcpdump.org/manpages/tcpdump.1.html
