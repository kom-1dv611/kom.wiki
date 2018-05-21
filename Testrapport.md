# Testrapport

<sub>_Utförd 2018-04-19_ <br>
**Version av systemet:** 1 (Handlebars, ej react) <br>
**Testmiljö:** Laptop, i webbläsare Chrome.<br>
**Analys:** Funkar bra. 

<sub>Testfall | <sub>Namn| <sub>Förväntat resultat | <sub>Verkligt resultat| <sub>Status | <sub>Typ av test
--- | --- | --- | --- | --- | --- 
<sub>1 | [<sub>Testfall 1 - Indikera tillgänglighet av rum ](https://github.com/kom-1dv611/kom/wiki/Testspecifikation#testfall-1---indikera-tillg%C3%A4nglighet-av-rum)   |<sub> Ledigt = grön bakgrund och texten "Available", Upptaget = röd bakgrund och texten "Unavailable"|<sub> Rummet indikerar att det är ledigt |<sub> Godkänd |<sub> Manuellt


<sub>_Utförd 2018-04-24_<br>
**Version av systemet:** 1. (Handlebars, ej react) <br>
**Testmiljö:** Laptop, i webbläsare Chrome.<br>
**Analys:** Vi måste fixa så vi håller sidan uppdaterad med information från bokningar via TimeEdit. Vi måste också fixa ett felmeddelande om  man bokar med ett användarnamn som inte är korrekt ifyllt. <br>


<sub>Testfall | <sub>Namn| <sub>Förväntat resultat | <sub>Verkligt resultat|<sub> Status | <sub>Typ av test
--- | --- | --- | --- | --- | --- 
<sub>2 | [<sub>Testfall 2 - Tillgänglighet av rum ska uppdateras vid bokning med korrekt ifyllt användarnamn](https://github.com/kom-1dv611/kom/wiki/Testspecifikation#testfall-2---tillg%C3%A4nglighet-av-rum-ska-uppdateras-vid-bokning-med-korrekt-ifyllt-anv%C3%A4ndarnamn)| <sub>Texten visar unavailable och bakgrunden är röd| <sub>Texten visar unavailable och bakgrunden är röd. (funkar dock bara om vi bokar ett rum själva, inte om någon annan bokar ett rum via TimeEdit) | <sub>Delvis godkänd |<sub> Manuellt
<sub>6| [<sub>Testfall 6 - Tillgänglighet ska uppdateras vid upptaget rum på översikt](https://github.com/kom-1dv611/kom/wiki/Testspecifikation#testfall-6---tillg%C3%A4nglighet-ska-uppdateras-vid-upptaget-rum-p%C3%A5-%C3%B6versikt) |<sub>Att det står "in use" på rummet|<sub> Som väntat men det fungar endast när vi bokar själva, inte om någon annan bokar via timeEdit |<sub> Delvis godkänd |<sub> Manuellt
<sub>7| [<sub>Testfall 7 - Filtrera grupprum](https://github.com/kom-1dv611/kom/wiki/Testspecifikation#testfall-7---filtrera-grupprum) |<sub> Att rummen filtreras efter vald "location"| <sub>Som väntat resultat | <sub>Godkänd |<sub> Manuellt
<sub>2 | [<sub>Testfall 3 - Bokning av rum misslyckas med icke korrekt ifyllt användarnamn](https://github.com/kom-1dv611/kom/wiki/Testspecifikation#testfall-3---bokning-av-rum-misslyckas-med-icke-korrekt-ifyllt-anv%C3%A4ndarnamn)|<sub> Att man ska få ut ett felmeddelande när bokning misslyckas. |<sub>Det går att boka med vilket namn som helst så länge det är minst 4 tecken | <sub>Ej godkänd | <sub>Manuellt


<br>

<sub>_Utförd 2018-04-26_ <br>
**Version av systemet:** 1. (Handlebars, ej react)<br>
**Testmiljö:** Laptop, i webbläsare Chrome. <br>
**Analys:** Funkar bra. <br>


<sub>Testfall |<sub> Namn|<sub>Förväntat resultat | <sub>Verkligt resultat| <sub>Status | <sub>Typ av test
--- | --- | --- | --- | --- | --- 
<sub>9| [<sub>Testfall 9 - Avbryta bokning lyckas](https://github.com/kom-1dv611/kom/wiki/Testspecifikation#testfall-9---avbryta-bokning-lyckas)| <sub>Rummet ska bli ledigt = bakgrundsfärgen ska ändras till grön och texten ska uppdateras till "Available"| <sub>Som förväntat|<sub> Godkänd |<sub> Manuellt

<br>

<sub>_Utförd 2018-05-07_ <br>
**Version av systemet:** 2. (React)<br>
**Testmiljö:** Laptop, i webbläsare Chrome. <br>
**Analys:** Vi måste fixa validering och felmeddelande vid bokning med för kort användarnamn. Fixa så sidna inte behöver uppdateras. Avbryta bokning måste fixas.<br>


<sub>Testfall | <sub>Namn|<sub> Förväntat resultat | <sub>Verkligt resultat|<sub> Status | <sub>Typ av test
--- | --- | --- | --- | --- | --- 
<sub>1| [<sub>Testfall 1 - Indikera tillgänglighet av rum](https://github.com/kom-1dv611/kom/wiki/Testspecifikation#testfall-1---indikera-tillg%C3%A4nglighet-av-rum)| <sub>Ledigt = grön bakgrund och texten "Available", Upptaget = röd bakgrund och texten "Unavailable"| <sub>Som förväntat|<sub> Godkänd | <sub>Manuellt
<sub>2| [<sub>Testfall 2 - Tillgänglighet av rum ska uppdateras vid bokning med korrekt ifyllt användarnamn](https://github.com/kom-1dv611/kom/wiki/Testspecifikation#testfall-2---tillg%C3%A4nglighet-av-rum-ska-uppdateras-vid-bokning-med-korrekt-ifyllt-anv%C3%A4ndarnamn)| <sub>Tillgänglighet ska bli "Unavailable" och bakgrunden röd| <sub>Som förväntat|<sub> Godkänd | <sub>Manuellt
<sub>3| [<sub>Testfall 3 - Bokning av rum misslyckas med icke korrekt ifyllt användarnamn](https://github.com/kom-1dv611/kom/wiki/Testspecifikation#testfall-3---bokning-av-rum-misslyckas-med-icke-korrekt-ifyllt-anv%C3%A4ndarnamn)|<sub> Felmeddelande ska visas| <sub>Rummet bokas|<sub> Ej godkänd | <sub>Manuellt
<sub>4| [<sub>Testfall 4 - Tillgänglighet ska uppdateras vid ledigt rum](https://github.com/kom-1dv611/kom/wiki/Testspecifikation#testfall-4---tillg%C3%A4nglighet-ska-uppdateras-vid-ledigt-rum)|<sub> När bokningen går ut ska tillgängligheten uppdateras till "Available" och bakgrundsfärgen bli grön|<sub> Sidan måste uppdateras |<sub> Ej godkänd | <sub>Manuellt
<sub>5| [<sub>Testfall 5 - Tillgänglighet ska uppdateras vid ledigt rum på översikt](https://github.com/kom-1dv611/kom/wiki/Testspecifikation#testfall-5---tillg%C3%A4nglighet-ska-uppdateras-vid-ledigt-rum-p%C3%A5-%C3%B6versikt)|<sub>När ett bokat rum blir tillgängligt ska det uppdateras till "Available".|<sub> Sidan måste uppdateras|<sub> Ej godkänt |<sub> Manuellt
<sub>6| [<sub>Testfall 6 - Tillgänglighet ska uppdateras vid upptaget rum på översikt](https://github.com/kom-1dv611/kom/wiki/Testspecifikation#testfall-6---tillg%C3%A4nglighet-ska-uppdateras-vid-upptaget-rum-p%C3%A5-%C3%B6versikt)|<sub>När ett ledigt rum blir bokat ska det uppdateras till "Unavailable".| <sub>Sidan måste uppdateras för att det ska fungera| <sub>Ej godkänd | <sub>Manuellt
<sub>7| [<sub>Testfall 7 - Filtrera grupprum](https://github.com/kom-1dv611/kom/wiki/Testspecifikation#testfall-7---filtrera-grupprum)|<sub>Grupprummen ska filtreras efter location| <sub>Som förväntat| <sub>Godkänd | <sub>Manuellt
<sub>9| [<sub>Testfall 9 - Avbryta bokning lyckas](https://github.com/kom-1dv611/kom/wiki/Testspecifikation#testfall-9---avbryta-bokning-lyckas)|<sub>Rummet ska bli ledigt| <sub>Rummet är fortfarande bokat| <sub>Ej godkänd | <sub>Manuellt


<sub>_Utförd 2018-05-21_ <br>
**Version av systemet:** 2. (React)<br>
**Testmiljö:** Laptop, i webbläsare Chrome. <br>
**Analys:** Vi måste fixa så att en bokning av rum misslyckas med icke korrekt ifyllt användarnamn, få in information om varje grupprum i databasen, att man bara kan avbryta en bokning med det användarnamn som man bokade med, visa meddelande att en bokning framåt i tiden har sparats och så det funkar att checka in på en bokning gjord framåt i tiden.<br>

<sub>Testfall | <sub>Namn|<sub> Förväntat resultat | <sub>Verkligt resultat|<sub> Status | <sub>Typ av test
--- | --- | --- | --- | --- | --- 
<sub>1| [<sub>Testfall 1 - Indikera tillgänglighet av rum](https://github.com/kom-1dv611/kom/wiki/Testspecifikation#testfall-1---indikera-tillg%C3%A4nglighet-av-rum)| <sub>Ledigt = grön bakgrund och texten "Available", Upptaget = röd bakgrund och texten "Unavailable"| <sub>Som förväntat|<sub> Godkänd | <sub>Manuellt
<sub>2| [<sub>Testfall 2 - Tillgänglighet av rum ska uppdateras vid bokning med korrekt ifyllt användarnamn](https://github.com/kom-1dv611/kom/wiki/Testspecifikation#testfall-2---tillg%C3%A4nglighet-av-rum-ska-uppdateras-vid-bokning-med-korrekt-ifyllt-anv%C3%A4ndarnamn)| <sub>Rummet blir bokat = bakgrunden röd och texten uppdateras till "Unavailable""| <sub>Som förväntat|<sub> Godkänd | <sub>Manuellt
<sub>3| [<sub>Testfall 3 - Bokning av rum misslyckas med icke korrekt ifyllt användarnamn](https://github.com/kom-1dv611/kom/wiki/Testspecifikation#testfall-3---bokning-av-rum-misslyckas-med-icke-korrekt-ifyllt-anv%C3%A4ndarnamn)| <sub>Rummet blir inte bokat = ska bli felmeddelande & texten ska fortfarande vara "Available"| <sub>Man kan boka med ett användarnamn med mindre än fyra tecken|<sub> Ej godkänd | <sub>Manuellt
<sub>4| [<sub>Testfall 4 - Tillgänglighet ska uppdateras vid ledigt rum](https://github.com/kom-1dv611/kom/wiki/Testspecifikation#testfall-4---tillg%C3%A4nglighet-ska-uppdateras-vid-ledigt-rum)| <sub>När bokningen går ut ska tillgängligheten uppdateras till "Available" och bakgrundsfärgen bli grön.| <sub>Som förväntat|<sub> Godkänd | <sub>Manuellt
<sub>5| [<sub>Testfall 5 - Tillgänglighet ska uppdateras vid ledigt rum på översikt](https://github.com/kom-1dv611/kom/wiki/Testspecifikation#testfall-5---tillg%C3%A4nglighet-ska-uppdateras-vid-ledigt-rum-p%C3%A5-%C3%B6versikt)| <sub>När bokningen går ut ska tillgängligheten uppdateras till "Available" och bakgrundsfärgen bli grön.| <sub>Som förväntat|<sub> Godkänd | <sub>Manuellt
<sub>6| [<sub>Testfall 6 - Tillgänglighet ska uppdateras vid upptaget rum på översikt](https://github.com/kom-1dv611/kom/wiki/Testspecifikation#testfall-6---tillg%C3%A4nglighet-ska-uppdateras-vid-upptaget-rum-p%C3%A5-%C3%B6versikt)| <sub>När ett ledigt rum blir bokat ska det uppdateras till "Unavailable".| <sub>Som förväntat|<sub> Godkänd | <sub>Manuellt
<sub>7| [<sub>Testfall 7 - Filtrera grupprum](https://github.com/kom-1dv611/kom/wiki/Testspecifikation#testfall-6---tillg%C3%A4nglighet-ska-uppdateras-vid-upptaget-rum-p%C3%A5-%C3%B6versikt)| <sub>Det ska bara visas grupprum som är på den platsen.| <sub>Som förväntat|<sub> Godkänd | <sub>Manuellt
<sub>8| [<sub>Testfall 8 - information om grupprum](https://github.com/kom-1dv611/kom/wiki/Testspecifikation#testfall-8---information-om-grupprum)| <sub>Det ska visas ikoner som visar vilken utrustning som finns i just det grupprummet.| <sub>Ikoner visas samma på alla rum = hårdkodat|<sub> Ej godkänd | <sub>Manuellt
<sub>9| [<sub>Testfall 9 - Avbryta bokning lyckas](https://github.com/kom-1dv611/kom/wiki/Testspecifikation#testfall-9---avbryta-bokning-lyckas)| <sub>Bokningen av rummet ska avbrytas. Tillgänglighet ska bli "Available" och bakgrunden grön.| <sub>Som förväntat|<sub> Godkänd | <sub>Manuellt
<sub>10| [<sub>Testfall 10 - Avbryta bokning misslyckas](https://github.com/kom-1dv611/kom/wiki/Testspecifikation#testfall-10---avbryta-bokning-misslyckas)| <sub>Bokningen ska inte avbrytas. Felmeddelande ska visas.| <sub>Går att avbryta bokning med vilket namn som helst|<sub> Ej godkänd | <sub>Manuellt
<sub>11| [<sub>Testfall 11 - Schema för grupprum](https://github.com/kom-1dv611/kom/wiki/Testspecifikation#testfall-11---schema-f%C3%B6r-grupprum)| <sub>Dagens schema för rummet ska visas.| <sub>Som förväntat|<sub> Godkänd | <sub>Manuellt
<sub>12| [<sub>Testfall 12 - Boka rum framåt i tiden](https://github.com/kom-1dv611/kom/wiki/Testspecifikation#testfall-12---boka-rum-fram%C3%A5t-i-tiden)| <sub>Meddelande att din bokning har sparats.| <sub>Får inget meddelande om att bokningen sparats|<sub> Ej godkänd | <sub>Manuellt
<sub>13| [<sub>Testfall 13 - Rummet ska bli bokningsbart om man inte loggar in med sitt användarnamn efter 15 minuter](https://github.com/kom-1dv611/kom/wiki/Testspecifikation#testfall-13---rummet-ska-bli-bokningsbart-om-man-inte-loggar-in-med-sitt-anv%C3%A4ndarnamn-efter-15-minuter)| <sub>Tillgänglighet ska bli "Available" och bakgrunden grön.|<sub> Rummet är fortfarande bokat |<sub> Ej godkänd | <sub>Manuellt
<sub>14| [<sub>Testfall 14 - Logga in med användarnamn inom 15 minuter på en bokning som du bokat framåt i tiden](https://github.com/kom-1dv611/kom/wiki/Testspecifikation#testfall-14---logga-in-med-anv%C3%A4ndarnamn-inom-15-minuter-p%C3%A5-en-bokning-som-du-bokat-fram%C3%A5t-i-tiden)| <sub>Tillgänglighet ska bli "Unavailable" och bakgrunden röd.|<sub>Som förväntat fast checka in funkar inte |<sub> Ej godkänd | <sub>Manuellt






## Buggar

<sub>Bugg |<sub>Status
--- | --- 
<sub> Klienten redirectas inte alltid tillbaks till specific room vyn efter en bokning. Måste uppdateras manuellt. | <sub> Löst 2018-04-26 [**(commit)**](https://github.com/kom-1dv611/kom/commit/74235b57f29b2459e0057640379a97cad166971a)
<sub> endTimeBooking metoden funkar ej vid sena timmar (Ex. den visar 24:55 istället för 00:55) | <sub> Löst 2018-04-27 [**(commit)**](https://github.com/kom-1dv611/kom/commit/4c1e32069276b8588d79ef4717a17a607faf1a1e)
<sub> Bokning som skapas innan midnatt och som har sluttid efter midnatt fungerar ej | <sub> Ej löst 2018-05-08
