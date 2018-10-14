### Kirjeldus
Javascripti adapter küsib API-lt kindlale kliendile soovitatud toodete nimekirja ning kuvab seda veebipoe haldaja poolt ette nähtud kohtadesse veebipoes.

### Peamised osalejad
* JS adapter
* Veebipoe haldaja

### Põhistsenaarium
0 - Veebipoe haldaja lisab soovitud kohtadesse koodis märkme (kindla konteineri kindla ID-ga)  
1 - Adapter küsib API käest soovituste nimekirja  
2 - Adapter saab API käest vastuse, milleks on JSON toodetest  
3 - Adapter näitab seda nimekirja soovituste tabelina [(vt Wireframe)](https://github.com/stacc-dasso/Javascript-Adapter/wiki/Wireframe)

### Alternatiivstsenaarium
2 - Adapter ei saa API käest vastust  
3 - Adapter ei näita üldse soovituste kasti