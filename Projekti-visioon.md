## Miks süsteem ehitatakse?
Süsteemi eesmärgiks on koguda andmeid veebipoe klientide toote-eelistuste kogumine ja neile toodete soovituste näitamine. STACCil on praegu backend baasil lahendus olemas, kuid see on loodud just Magento platvormile, seega saab hetkel teenust pakkuda ainult Magentot kasutavatele poodidele. Uus lahendus peaks olema just selline, et see ei sõltuks veebipoe raamistikust ehk et seda saaks kasutada pea kõik veebipoed.

Kuna lahendus on ainult front end baasil, siis saaks seda kasutada igas veebipoes, hoolimata sellest milline on nende backend. Me ei pea nende raamistikku tundma ega tegema neile eraldi liidestust vms. Saaks süsteemi ülesseadmise protsessist kaotada ära custom liidestamise ja keskenduda ainult igale erinevale kliendile konfimisele. 


## Kes on süsteemi kasutajad?
Kasutajaid on mitu:
* Veebipoe haldaja, kes installib soovituste süsteemi ning kasutab seda enda lehel. Veebipood saab kasu kui kasutaja ostab mingi toote kuna süsteem tegi talle sobiva soovituse.
* Veebipoe kliendid. Neile soovitatakse nende käitumise põhjal tooteid.
* STACC. Müüvad veebipoele soovitamise teenuse, näitavad seejärel soovitusi ja teenivad selle eest mingi protsendi müügist. Peab konfigureerima koodi kindla kliendi jaoks.

## Mis tüüpi süsteemiga on tegu ning mida saavad selle kasutajad sellega saavutada?
Web frontend, API adapter.
Adapter jälgib kasutaja tegevusi veebipoes ning saadab teda huvitavatest toodetest andmed STACCi serverisse. Nende andmete pealt saab STACC luua võimalikult täpsed soovitused just selle kindla kasutaja eelistuste põhjal, mis siis saadetakse tagasi adapterile. Meie toode kuvab neid veebilehel saidi admini poolt määratud konteineritesse.
Kliendi kliendile ehk lõppkasutajale annab võimaluse leida uusi tooteid, vastavalt nende ja teiste poodlejate eelistustele. Vahendab neile kõige otstarbekamaid tooteid.
Veebipood saab suurendada oma käivet, kuna lõppkasutajad ostavad rohkem tooteid tänu soovitustele.
STACCile annab võimaluse enda soovitussüsteemi paremini turundada, kuna konkurentidel on vaevalisem integratsioon. Adapter võimaldaks vahendada nende soovitusi ja tuua rahalist kasu läbi veebipoe toodete müügi. STACC saab fokuseerida ainult ühele osale (kliendile konfimine), mitte paljudele custom lahendustele, seega kuluks vähem aega iga kliendi peale.