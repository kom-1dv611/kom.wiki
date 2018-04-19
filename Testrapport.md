# Testrapport


Utförd 2018-04-19

Testfall | Teststeg| Förväntat resultat | Verkligt resultat| Status | Typ av test
--- | --- | --- | --- | --- | --- 
1 - Tillgänglighet av specifikt rum | 1. Gå in på ett rum <br> 2. Se tillgänglighet av rum   | Ledigt = grön bakgrund och texten Available| Rummet indikerar att det är ledigt | Godkänd | Manuellt


<br>


### Buggar
* TimeEdit APIet ger olika antal grupprum varje gång som det körs (spelar dock inte så stor roll då vi sparar alla rum i databasen för tillfället).

