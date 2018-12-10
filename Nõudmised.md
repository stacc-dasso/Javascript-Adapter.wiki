## Funktsionaalsed nõudmised
* Adapter peaks suutma kuvada sisestatud veebilehel ettenähtud kohta soovituste plokki (mingi \<div\> täis soovitusi). Kuvatud peavad saama vähemalt toote pilt, nimi ja väärtus. Tootel klikkamine peaks viima toote leheni.  
(https://github.com/stacc-dasso/Javascript-Adapter/issues/13)
* On vaja lahendada suhtlus eventidega, soovituste saamisega, logidega. Peab kinni püüdma eventid, mida kasutaja veebilehel teeb - kasutaja läheb toote lehele (payload toote info, kasutaja id, veebipood), kasutaja on lisanud toote lehel toote ostukorvi, kasutaja on sooritanud ostu, kasutaja teeb päringu (toote otsimine mingite märksõnade abil, (selle põhjal tahetakse edaspidi soovitusi teha)). Need sündmused peaksid jõudma API endpointidesse.  
[UC1](https://github.com/stacc-dasso/Javascript-Adapter/wiki/UC1:-S%C3%BCndmuse-k%C3%A4sitlemine-ja-APIsse-saatmine)  
(https://github.com/stacc-dasso/Javascript-Adapter/issues/11)
* Adapter peab suutma suhelda STACCi soovituste APIga, seejuures peavad olema vastavad handlerid. [UC1](https://github.com/stacc-dasso/Javascript-Adapter/wiki/UC1:-S%C3%BCndmuse-k%C3%A4sitlemine-ja-APIsse-saatmine)  
* STACCi töötaja peab saama koodi konfigureerida kindla kliendi vajaduste ja veebilehe ülesehituse järgi.
* Logimine - vigade logimine, erinevad vigade levelid. (See nõudmine lahendatud ühel juhul - kui tekib probleem requesti saatmisega serverisse, siis hiljem logitakse see viga).  
(https://github.com/stacc-dasso/Javascript-Adapter/issues/16)
* ~~Adminil peaks olema eraldi javascripti jupike kus on võimalik adapter disable’ida mingi valikuga, nt API päringuga ja kasutaja jaoks cookie’dega.~~ (See nõudmine jääb ajapuudusel tegemata).
* ~~Veebipoe admin saab väikse personaalse koodijupi enda veebilehe koodi panna ning skript ise tõmbab kõik muu vajaliku.~~ (See nõudmine jääb ajapuudusel tegemata).  
(https://github.com/stacc-dasso/Javascript-Adapter/issues/7)
* Kui päringu API-sse saatmisel API ei vasta, siis saatmisel olev sündmus pannakse järjekorda ning ühenduse taasloomisel üritatakse see ära saata [UC1](https://github.com/stacc-dasso/Javascript-Adapter/wiki/UC1:-S%C3%BCndmuse-k%C3%A4sitlemine-ja-APIsse-saatmine)  

## Kraapija (Python, nt Scrapy)
Eraldiseisev süsteem adapterist. Vaja toodete kataloogi saamiseks. Praegune lahendus backendi baasil, kuid uue frontend lahenduse puhul andmebaasile ligi ei saa.
Kraapija on fikseeritud mingile veebipoele.
Peab suutma regulaarselt käivituda (mingi schedule). Cronjob
Peab lehelt kätte saama kõik olulise info (esialgu nt toodete veebilehed, edaspidi nimi, pilt, maksumus).
Antakse ette mingi start url, parsitakse DOM ära, saadakse kätte kõik lingid, käiakse mööda neid linke ning talletatakse info lehtedelt mis vastavad kindlatele tingimustele (nt teame toote lehe layouti, tunneme mingi pildiklassi järgi ära jne). Järgmisel sammul hakkame sellelt lehelt otsima vajalikku infot ning salvestame selle andmebaasi (MongoDB).    
https://github.com/stacc-dasso/Javascript-Adapter/issues/9  
https://github.com/stacc-dasso/Javascript-Adapter/issues/10 

* Scraper should be able to parse all products that are placed on a Magento shop.  
(https://github.com/stacc-dasso/Javascript-Adapter/issues/9)
* Scraper should be able to recursively find and follow all needed links which are leading to the certain product page.  
(https://github.com/stacc-dasso/Javascript-Adapter/issues/8)
* Scraper should be able to save all parsed products to the DB and update existing data if needed.  
(https://github.com/stacc-dasso/Javascript-Adapter/issues/10)

## Mittefunktsionaalsed nõudmised
* Kood, mis lõpuks on kliendi serveris, peab olema minimeeritud ja obfuscate’itud.
* Kood peab olema testitud.
* Adapteri osa peab olema javascriptis kirjutatud.
* Kraapija peab olema Pythonis kirjutatud.
* ~~Versioneerimine~~
* ~~Accessibility - WCAG 2.0~~
* Responsive design - mõõdetavus et nt igal tootel igal võimalikul laiusel vähemalt laius 150px, et oleks mugav tootele klikkida
* ~~Adaptability - Sobib vähemalt pooltele veebipoodidele.~~
* ~~Auditability - vähemalt kõik errorid logitud~~
* ~~Deployment - saab alla 5min ära installida~~
* Documentation - installimine kindlasti dokumenteeritud, docstringi baasil
* Escrow/open source - source code peab olema open source ja üleval veebis.
* Fault tolerance - kui juhtub midagi ja backendist ei tule õige data, siis on javascriptis kontroll: näiteks ei näita üldse seda. Kindlasti ei tohi hanguda terve leht meie koodi pärast.
* Interoperability - peab töötama ka siis kui backend muutub
* Maintainability - konfimine ei võta üle 5min (välja arvatud aeg, mis kulub enda poest kõigi vajalike selectorite leidmiseks).
* ~~Performance - Info kättesaamine ja kuvamine peab toimuma 3 seki jooksul. Lehe laadimiskiirus ei tohi aeglustuda meie pärast. Kraapima umbes 4 tunniga 10k toodet~~
* Platform compatibility -  peaks töötama 90% enamlevinud brauserites
* ~~Throughput - peab suutma samaaegselt töödelda viit eventi~~
* Integration w/ API - api urlist peab piisama, et saaks suhelda serveriga ja saata/kätte saada infot