* Platform compatibility - peaks töötama 90% enamlevinud brauserites
Selleks, et seda nõudmist testida, võtsin lahti enamlevinud brauserite [nimekirja](https://en.wikipedia.org/wiki/Usage_share_of_web_browsers) ja laadisin vajalikud brauserid alla. Siis tegin igas brauseris läbi proovimiseks kaks test case'i:
    * Esimene case:
        * Avan poe avalehe
        * Veendun, et avalehel näidatakse soovitatud toodete kasti, ning see näeb välja samasugune, nagu prototüübil
        * Klikin mingil tootel
        * Veendun, et ka seal näidatakse soovitatud toodete kasti, ning see näeb välja samasugune, nagu prototüübil
        * Lähen logifaili, ning veendun, et juurde on tekkinud kolm rida - get_recs event, view_item event ja uuesti get_recs event
    * Teine case:
        * Avan poe avalehe
        * Kirjutan "Chelsea Tee" otsingukasti
        * Avan esimese vaste
        * Valin vajalikud valikud ning vajutan "Add to cart"
        * Lähen logifaili, ning veendun, et juurde on tekkinud viis rida - get_recs event, send_search event, view_item event, get_recs event, add_to_cart event

Testisin kuue brauseri peal - Google Chrome, Safari, UC Browser, Firefox, Opera ja Microsoft Edge peal. Kõigi peal töötasid mõlemad testcase'id, kõik vajalikud eventid saadeti ilusti ära ja salvestati.