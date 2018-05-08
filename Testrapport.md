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

### Buggar
- 

### Slutförda buggar
* <sub>redirectar inte alltid till bokat när rummet blir bokat. Måste uppdatera sidan själv. 
* <sub>endTimeBooking() funkar ej vid sena timmar (ex. 24:55 istället för 00:55) [**commit**](https://github.com/kom-1dv611/kom/commit/4c1e32069276b8588d79ef4717a17a607faf1a1e)

<sub>Bugg |<sub>Status
--- | --- 
<sub> Klienten redirectas inte alltid tillbaks till specific room vyn efter en bokning. Måste uppdateras manuellt. | <sub> Löst 2018-04-26 [**(commit)**](https://github.com/kom-1dv611/kom/commit/74235b57f29b2459e0057640379a97cad166971a)
<sub> endTimeBooking metoden funkar ej vid sena timmar (Ex. den visar 24:55 istället för 00:55) | <sub> Löst 2018-04-27 [**(commit)**](https://github.com/kom-1dv611/kom/commit/4c1e32069276b8588d79ef4717a17a607faf1a1e)
