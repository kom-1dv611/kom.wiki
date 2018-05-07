# Testrapport

_Utförd 2018-04-19_ <br>
**Version av systemet:** 1 (Handlebars, ej react) <br>
**Testmiljö:** Laptop, i webbläsare Chrome.
**Analys:** Funkar bra. 

Testfall | Namn| Förväntat resultat | Verkligt resultat| Status | Typ av test
--- | --- | --- | --- | --- | --- 
1 | [Testfall 1 - Indikera tillgänglighet av rum ](https://github.com/kom-1dv611/kom/wiki/Testspecifikation#testfall-1---indikera-tillg%C3%A4nglighet-av-rum)   | Ledigt = grön bakgrund och texten Available| Rummet indikerar att det är ledigt | Godkänd | Manuellt


_Utförd 2018-04-24_<br>
**Version av systemet:** 1. (Handlebars, ej react) <br>
**Testmiljö:** Laptop, i webbläsare Chrome.<br>
**Analys:** Vi måste fixa så vi håller sidan uppdaterad med information från bokningar via TimeEdit. Vi måste också fixa ett felmeddelande om  man bokar med ett användarnamn som inte är korrekt ifyllt. <br>


Testfall | Namn| Förväntat resultat | Verkligt resultat| Status | Typ av test
--- | --- | --- | --- | --- | --- 
2 | [Testfall 2 - Tillgänglighet av rum ska uppdateras vid bokning med korrekt ifyllt användarnamn](https://github.com/kom-1dv611/kom/wiki/Testspecifikation#testfall-2---tillg%C3%A4nglighet-av-rum-ska-uppdateras-vid-bokning-med-korrekt-ifyllt-anv%C3%A4ndarnamn)| Texten visar unavailable och bakgrunden är röd| Texten visar unavailable och bakgrunden är röd. (funkar dock bara om vi bokar ett rum själva, inte om någon annan bokar ett rum via TimeEdit) | Delvis godkänd | Manuellt
6| [Testfall 6 - Tillgänglighet ska uppdateras vid upptaget rum på översikt](https://github.com/kom-1dv611/kom/wiki/Testspecifikation#testfall-6---tillg%C3%A4nglighet-ska-uppdateras-vid-upptaget-rum-p%C3%A5-%C3%B6versikt) |Att det står "in use" på rummet| Som väntat men det fungar endast när vi bokar själva, inte om någon annan bokar via timeEdit | Delvis godkänd | Manuellt
7| [Testfall 7 - Filtrera grupprum](https://github.com/kom-1dv611/kom/wiki/Testspecifikation#testfall-7---filtrera-grupprum) | Att rummen filtreras efter vald "location"| Som väntat resultat | Godkänd | Manuellt
2 | [Testfall 3 - Bokning av rum misslyckas med icke korrekt ifyllt användarnamn](hhttps://github.com/kom-1dv611/kom/wiki/Testspecifikation#testfall-3---bokning-av-rum-misslyckas-med-icke-korrekt-ifyllt-anv%C3%A4ndarnamn)| Att man ska få ut ett felmeddelande när bokning misslyckas. |Det går att boka med vilket namn som helst så länge det är minst 4 tecken | Ej godkänd | Manuellt


<br>

_Utförd 2018-04-26_ <br>
**Version av systemet:** 1. (Handlebars, ej react)<br>
**Testmiljö:** Laptop, i webbläsare Chrome. <br>
**Analys:** Funkar bra. <br>


Testfall | Namn| Förväntat resultat | Verkligt resultat| Status | Typ av test
--- | --- | --- | --- | --- | --- 
9| [Testfall 9 - Avbryta bokning lyckas](https://github.com/kom-1dv611/kom/wiki/Testspecifikation#testfall-9---avbryta-bokning-lyckas)| Rummet ska bli ledigt = bakgrundsfärgen ska ändras till grön och texten ska uppdateras till "Available"| Som förväntat| Godkänd | Manuellt



### Buggar
- 

### Slutförda buggar
* redirectar inte alltid till bokat när rummet blir bokat. Måste uppdatera sidan själv. [**commit**](https://github.com/kom-1dv611/kom/commit/74235b57f29b2459e0057640379a97cad166971a)
* endTimeBooking() funkar ej vid sena timmar (ex. 24:55 istället för 00:55) [**commit**](https://github.com/kom-1dv611/kom/commit/4c1e32069276b8588d79ef4717a17a607faf1a1e)

