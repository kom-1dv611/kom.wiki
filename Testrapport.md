# Testrapport


Utförd 2018-04-19

Testfall | Teststeg| Förväntat resultat | Verkligt resultat| Status | Typ av test
--- | --- | --- | --- | --- | --- 
1 - Tillgänglighet av specifikt rum | 1. Gå in på ett rum <br> 2. Se tillgänglighet av rum   | Ledigt = grön bakgrund och texten Available| Rummet indikerar att det är ledigt | Godkänd | Manuellt

<br>
Utförd 2018-04-24

Testfall | Teststeg| Förväntat resultat | Verkligt resultat| Status | Typ av test
--- | --- | --- | --- | --- | --- 
1.1 - Tillgänglighet ska uppdateras vid bokning | 1. Gå in på ett rum <br> 2. Välj hur länge du vill boka <br> 3. Klicka på Confirm <br> 4. Skriv in ett användarnamn <br> 5. Klicka på Book room <br> 6 <br> Texten och bakgrundsfärgen indikerar att rummet är bokat  | Texten visar unavailable och bakgrunden är röd| Texten visar unavailable och bakgrunden är röd. (funkar dock bara om vi bokar ett rum själva, inte om någon annan bokar ett rum via TimeEdit) | Delvis godkänd | Manuellt
1.4 - Tillgänglighet ska uppdateras vid upptaget rum på översikt| 1. Utför testfall 1.1 <br> 2. Gå tillbaka till startsidan <br> 3. Det ska stå "in use" på det bokade rummet |Att det står "in use" på rummet| Som väntat men det fungar endast när vi bokar själva, inte om någon annan bokar via timeEdit | Delvis godkänd | Manuellt
2 - Filtrera grupprum | 1. Starta applikationen <br> 2. Välj önskad "location" i dropdown menyn uppe till höger på sidan <br> 3. Kolla så att rummen filtreras efter vald "location" | Att rummen filtreras efter vald "location"| Som väntat resultat | Godkänd | Manuellt
3 - Boka med användarnamn| 1. Välj önskat rum <br> 2. välj tid och klicka confirm <br> 3. fyll i användarnamn | Att man endast ska kunna boka med lnu-användarnamn| Det går att boka med vilket namn som helst så länge det är minst 4 tecken | Ej godkänd | Manuellt
5 - Kunna avbryta bokning i förtid| 1. Gå in på ett specifikt rum. <br> 2. Välj tid att boka. <br> 3. Klicka på "Confirm". <br> 4. Fyll i användarnamn och klicka på "Book room". <br> 5. Klicka på "Cancel booking" | Rummet ska bli ledigt = bakgrundsfärgen ska ändras till grön och texten ska uppdateras till "Available"| Som förväntat, funkar endast med "våra" bokningar som finns i vår databas. Inte med bokningar gjorda direkt i timeEdit| Delvis godkänd | Manuellt

<br>
Utförd 2018-04-26

Testfall | Teststeg| Förväntat resultat | Verkligt resultat| Status | Typ av test
--- | --- | --- | --- | --- | --- 
5 - Kunna avbryta bokning i förtid| 1. Gå in på ett specifikt rum. <br> 2. Välj tid att boka. <br> 3. Klicka på "Confirm". <br> 4. Fyll i användarnamn och klicka på "Book room". <br> 5. Klicka på "Cancel booking" | Rummet ska bli ledigt = bakgrundsfärgen ska ändras till grön och texten ska uppdateras till "Available"| Som förväntat, funkar endast med "våra" bokningar som finns i vår databas. Inte med bokningar gjorda direkt i timeEdit| Delvis godkänd | Manuellt

### Buggar
- 

### Slutförda buggar
* redirectar inte alltid till bokat när rummet blir bokat. Måste uppdatera sidan själv. [**commit**](https://github.com/kom-1dv611/kom/commit/74235b57f29b2459e0057640379a97cad166971a)
* endTimeBooking() funkar ej vid sena timmar (ex. 24:55 istället för 00:55) [**commit**](https://github.com/kom-1dv611/kom/commit/4c1e32069276b8588d79ef4717a17a607faf1a1e)

