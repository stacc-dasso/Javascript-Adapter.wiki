### Kirjeldus:  
Javascripti adapter kuulab kindlaid kasutaja poolt veebipoes tehtavaid sündmusi (toote otsing, toote lehe avamine, toote ostukorvi lisamine, toote ostmine) ning saadab need sündmused STACC Recommender APIsse.  

### Peamine osaleja:  
Veebipoe klient  

### Põhistsenaarium:  
1.1 - Klient avab mingi kindla toote lingi  
1.2 - Klient otsib veebipoe otsingumootorit kasutades mingit toodet  
1.3 - Klient lisab toote ostukorvi  
1.4 - Klient sooritab toote ostu  

2 - JS adapter registreerib toimunud sündmuse ning kogub selle kohta vajaliku info   

3 - Adapter saadab info päringuna API-le  

### Alternatiivstsenaarium:  
3 - Kliendil kaob internetiühendus ning päringut API-le pole võimalik teha. Päring pannakse järjekorda ning seda üritatakse uuesti kindla aja pärast API-le saata. Nii üritatakse teha niikaua, kuni päring saab tehtud.