## Rollid
Enamjaolt tahaksime kõik proovida kõike. Unit testid kirjutame enda koodile ise, kui vahepeal tahaks teha ka code review'd ja manuaalset testimist üksteisele. Kuna projekt koosneb kahest osast- Pythonis web scraper ja Javascriptis API adapter, siis hetkel on mõlema jaoks kahesed tiimid loodud. Arvatavasti on küll Pythoni osa vähem mahukas ning mingi hetk lähme kõik javascripti osa peale üle.

* Rodion - Python
* Mark - Python
* Karl - javascript
* Liina - javascript

## Kommunikatsioon
Slack, võibolla videokoosolekud, paar korda kuus vajadusel kokkusaamine.  

## Skoop
#### 1. iteratsioon
* Nõuete analüüs - functional ja nonfunctional
* Research: kuidas Google Analytics/Maps nt laeb enda scripte, kuidas dünaamiliselt ja asünkroonselt laadida. Javascripti standardid, oop, networking, DOM manipulating, 3rd party, AJAX
* Research kraapija kohta, kas vanilla või scrapy

#### 2. iteratsioon
* Keskkonna ülesseadmine, arendusmetoodika (agile, waterfall), repode seadistamine ja neis käitumine, kuidas testimine ja review käib (COMMUNICATION). Docker, testpoe ülesseadmine.
* CI, testide kirjutamine
* Skriptide laadimine. Teeme mingi js jupi mis laeb teise jupi vms
* Eventide kuulamine, kuidas see toimiks ja kuidas oleks kõige lihtsam ja mõistlikum
* Mockup API püstipanek
* Esimesed handlerid mis saadavad päringuid ja saavad midagi tagasi
* Juba mingite soovituste kuvamine
* Veebipoes ringi vaatamine ja kraapija jaoks vajalike selectorite ja lehtede leidmine
* Veebipoes ringi vaatamine ja eventide kuulamise jaoks vajalike selectorite ja andmete leidmine. Kas teiste toodete lehtedel samades kohtades andmed?
* Suudaksime lihtsalt kraapijaga ringi käia
* Saame kraapijaga juba midagi vajalikku kätte (praegu ei salvesta midagi andmebaasi)
* Saame kraapijaga kõik vajaliku ning saame ka salvestada kuskile andmebaasi

#### 3. ja enamus 4.-st iteratsioonist
* Üldistamine
* Refaktoreerimine
* Non functional requirementide täitmine (kas töötab teistes veebioodides, kas piisavalt kiire etc)

#### 4. iteratsiooni lõpp (detsember)
* Dokumentatsiooni loomine, vormistamine
