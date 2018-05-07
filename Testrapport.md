# Testrapport

Utförd 2018-04-19 <br>
Version av systemet: 1. <br>
Testmiljö: Laptop, i webbläsare Chrome.


Testfall | Namn| Förväntat resultat | Verkligt resultat| Status | Typ av test
--- | --- | --- | --- | --- | --- 
1 | [Testfall 1 - Indikera tillgänglighet av rum ](https://github.com/kom-1dv611/kom/wiki/Testspecifikation#testfall-1---indikera-tillg%C3%A4nglighet-av-rum)   | Ledigt = grön bakgrund och texten Available| Rummet indikerar att det är ledigt | Godkänd | Manuellt

Analys: 

<br>
Utförd 2018-04-24
Version av systemet: 1. <br>
Testmiljö: Laptop, i webbläsare Chrome.<br>


Testfall | Namn| Förväntat resultat | Verkligt resultat| Status | Typ av test
--- | --- | --- | --- | --- | --- 
2 | [Testfall 2 - Tillgänglighet av rum ska uppdateras vid  bokning av korrekt ifyllt användarnamn](https://github.com/kom-1dv611/kom/wiki/Testspecifikation#Testfall-2----Tillganglighet-av-rum-ska-uppdateras-vid-bokning-med-korrekt-ifyllt-anvandarnamn)| Texten visar unavailable och bakgrunden är röd| Texten visar unavailable och bakgrunden är röd. (funkar dock bara om vi bokar ett rum själva, inte om någon annan bokar ett rum via TimeEdit) | Delvis godkänd | Manuellt
6| [Testfall 6 - Tillgänglighet ska uppdateras vid upptaget rum på översikt](https://github.com/kom-1dv611/kom/wiki/Testspecifikation#Testfall-6----Tillganglighet-ska-uppdateras-vid-upptaget-rum-pa-oversikt) |Att det står "in use" på rummet| Som väntat men det fungar endast när vi bokar själva, inte om någon annan bokar via timeEdit | Delvis godkänd | Manuellt
7| [Testfall 7 - Filtrera grupprum](https://github.com/kom-1dv611/kom/wiki/Testspecifikation#Testfall-7----Filtrera-grupprum) | Att rummen filtreras efter vald "location"| Som väntat resultat | Godkänd | Manuellt
2 | [Testfall 2 - Tillgänglighet av rum ska uppdateras vid bokning med korrekt ifyllt användarnamn](https://github.com/kom-1dv611/kom/wiki/Testspecifikation#Testfall-2----Tillganglighet-av-rum-ska-uppdateras-vid-bokning-med-korrekt-ifyllt-anvandarnamn)| Det går att boka med vilket namn som helst så länge det är minst 4 tecken | Ej godkänd | Manuellt

Analys: 


<br>
Utförd 2018-04-26
Version av systemet: 1. <br>
Testmiljö: Laptop, i webbläsare Chrome. <br>

Testfall | Teststeg| Förväntat resultat | Verkligt resultat| Status | Typ av test
--- | --- | --- | --- | --- | --- 
5 - Kunna avbryta bokning i förtid| 1. Gå in på ett specifikt rum. <br> 2. Välj tid att boka. <br> 3. Klicka på "Confirm". <br> 4. Fyll i användarnamn och klicka på "Book room". <br> 5. Klicka på "Cancel booking" | Rummet ska bli ledigt = bakgrundsfärgen ska ändras till grön och texten ska uppdateras till "Available"| Som förväntat| Godkänd | Manuellt

Analys: 

### Buggar
- 

### Slutförda buggar
* redirectar inte alltid till bokat när rummet blir bokat. Måste uppdatera sidan själv. [**commit**](https://github.com/kom-1dv611/kom/commit/74235b57f29b2459e0057640379a97cad166971a)
* endTimeBooking() funkar ej vid sena timmar (ex. 24:55 istället för 00:55) [**commit**](https://github.com/kom-1dv611/kom/commit/4c1e32069276b8588d79ef4717a17a607faf1a1e)

