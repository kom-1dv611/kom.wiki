# Testspecifikation

### Syfte och målsättning
Syftet med testningen är att säkerställa kvalitén på applikationen och att den fungerar utefter de krav vi fått från kunden. Vi prioriterar funktionella krav framför kvalitetskrav.

### Strategi
Vi kommer utföra manuella tester under projektets gång. När ny funktionalitet läggs till kommer den testas manuellt. Vi kommer testa applikationen i master branchen efter varje gång då vi har gjort en merge med backend eller ln222pd-dev för att testa så allt fungerar som det ska, och för att funktionaliteten ska anses vara färdigställd. 

Vi kommer utföra användartester för att vi vill testa användarvänligheten och för att få feedback på om vi uppnår målet med en "enkel och stilren design".

Vi kommer även att skriva postman-tester för att testa vårt API.

### Ansvarsfördelning
Jonas är testansvarig och kommer därmed se till att testspecifikationen uppdateras, testfall skrivs och att resultaten rapporteras. Lukas ansvarar i första hand för manuella tester på klienten. Alva, Sofia och Jonas ansvarar för manuella tester på servern. Alla i gruppen ansvarar för att användartester genomförs.

Eventuella buggar löses lokalt efter bästa förmåga. Vi vill undvika att "pusha" buggar till vårt GitHub repo. 

**Test suits manuella tester**

ID| Beskrivning| Testfall
--- | --- | --- | 
1 - Tillgänglighet av specifikt rum | Kunna se om grupprum är bokade eller ej | 
1.1 - Tillgänglighet ska uppdateras vid bokning | När ett rum blir bokat ska bakgrunden samt texten ändras utan att sidan behöver uppdateras | 
1.2 - Tillgänglighet ska uppdateras vid ledigt rum | När ett rum blir ledigt ska bakgrunden samt texten ändras utan att sidan behöver uppdateras | 
1.3 - Tillgänglighet ska uppdateras vid ledigt rum på översikt | När ett rum blir ledigt ska texten "In use" uppdateras till "available" | 
1.4 - Tillgänglighet ska uppdateras vid upptaget rum på översikt | När ett rum blir upptaget ska texten "available" uppdateras till "In use" | 
2 - Filtrera grupprum | Visa grupprum beroende på plats | 
3 - Boka med användarnamn| Kunna boka grupprum med sitt lnu-användarnamn | 
4 - information om grupprum | Se information om grupprum ex. utrustning och antal platser | 
5 - Avbryta bokning | Kunna avbryta en bokning i förtid | 
6 - Schema för grupprum | Kunna se dagens schema för ett specifikt grupprum | 

**Test suits användartester**

ID| Beskrivning| 
--- | --- | 
6 - designen | Designen ska vara stilren och minimalistisk, lätt att använda | 

**Test suits postman**
//Skriv test suit för postman tester

## Testfall manuella tester

**Testfall 1 - Indikera tillgänglighet av rum**

Krav som testas: 2.2

1. Gå in på ett specifikt rum. <br>
2. Se tillgänglighet av rum: Antingen "Available" eller "Unavailable".

**Testfall 2 - Tillgänglighet av rum ska uppdateras vid bokning**

Krav som testas: 3.1, 3.6

1. Gå in på ett specifikt rum. <br>
2. Välj tid att boka.
3. Klicka på "Confirm".
4. Fyll i ett användarnamn med minst fyra tecken.
5. Klicka på "Book room".
6. Tillgänglighet ska bli "Unavailable" och bakgrunden röd.

**Testfall 3 - Bokning av rum misslyckas**

Krav som testas: 3.1

1. Gå in på ett specifikt rum. <br>
2. Välj tid att boka.
3. Klicka på "Confirm".
4. Fyll i användarnamn med mindre än fyra tecken.
5. Klicka på "Book room".
6. Felmeddelande ska visas

**Testfall 4 - Tillgänglighet ska uppdateras vid ledigt rum**

Krav som testas: 3.3

1. Gå in på ett specifikt rum som är bokat just nu. <br>
2. När bokningen går ut ska tillgängligheten uppdateras till "Available" och bakgrundsfärgen bli grön.

**Testfall 5 - Tillgänglighet ska uppdateras vid ledigt rum på översikt**

Krav som testas: 3.3

1. Gå till översikten för alla rum.
2. När ett bokat rum blir tillgängligt ska det uppdateras till "Available".

