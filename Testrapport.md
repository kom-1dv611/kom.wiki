# Testrapport


Utförd 2018-04-19

Testfall | Teststeg| Förväntat resultat | Verkligt resultat| Status | Typ av test
--- | --- | --- | --- | --- | --- 
1 - Tillgänglighet av specifikt rum | 1. Gå in på ett rum <br> 2. Se tillgänglighet av rum   | Ledigt = grön bakgrund och texten Available| Rummet indikerar att det är ledigt | Godkänd | Manuellt
1.1 - Tillgänglighet ska uppdateras vid bokning | 1. Gå in på ett rum <br> 2. Välj hur länge du vill boka <br> 3. Klicka på Confirm <br> 4. Skriv in ett användarnamn <br> 5. Klicka på Book room <br> 6 <br> Texten och bakgrundsfärgen indikerar att rummet är bokat  | Texten visar unavailable och bakgrunden är röd| RuTexten visar unavailable och bakgrunden är röd. (funkar dock bara om vi bokar ett rum själva, inte om någon annan bokar ett rum via TimeEdit) | Delvis godkänd | Manuellt


<br>


### Buggar
* TimeEdit APIet ger olika antal grupprum varje gång som det körs (spelar dock inte så stor roll då vi sparar alla rum i databasen för tillfället).

