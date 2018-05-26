# Testspecifikation

### Syfte och målsättning
<sub>Syftet med testningen är att säkerställa kvalitén på applikationen och att den fungerar utefter de krav vi fått från kunden. Vi prioriterar funktionella krav framför kvalitetskrav.</sub>

### Strategi
<sub>Vi kommer utföra manuella tester under projektets gång. När ny funktionalitet läggs till kommer den testas manuellt. Vi kommer testa applikationen i master branchen efter varje gång då vi har gjort en merge med backend eller ln222pd-dev för att testa så allt fungerar som det ska, och för att funktionaliteten ska anses vara färdigställd. 

<sub>Vi kommer utföra användartester för att vi vill testa användarvänligheten och för att få feedback på om vi uppnår målet med en "enkel och stilren design".</sub>

<sub>Vi kommer även att skriva postman-tester för att testa vårt API.</sub>

### Ansvarsfördelning
<sub>Jonas är testansvarig och kommer därmed se till att testspecifikationen uppdateras, testfall skrivs och att resultaten rapporteras. Lukas ansvarar i första hand för manuella tester på klienten. Alva, Sofia och Jonas ansvarar för manuella tester på servern. Sofia och Alva ansvarar för att användartesterna utförs, och Jonas ansvarar för att postman tester skrivs.

<sub>Eventuella buggar löses lokalt efter bästa förmåga. Vi vill undvika att "pusha" buggar till vårt GitHub repo. </sub>

### Test suits manuella tester

ID| Testfall
--- | --- | 
<sub>1 | [<sub>Testfall 1 - Indikera tillgänglighet av rum](#testfall-1---indikera-tillgänglighet-av-rum)
<sub>1.1  | [<sub>Testfall 2 - Tillgänglighet av rum ska uppdateras vid bokning med korrekt ifyllt användarnamn](#testfall-2---tillgänglighet-av-rum-ska-uppdateras-vid-bokning-med-korrekt-ifyllt-användarnamn)
<sub>1.2 | [<sub>Testfall 4 - Tillgänglighet ska uppdateras vid ledigt rum](#testfall-4---tillgänglighet-ska-uppdateras-vid-ledigt-rum)
<sub>1.3  | [<sub>Testfall 5 - Tillgänglighet ska uppdateras vid ledigt rum på översikt](#testfall-5---tillgänglighet-ska-uppdateras-vid-ledigt-rum-på-översikt)
<sub>1.4  | [<sub>Testfall 6 - Tillgänglighet ska uppdateras vid upptaget rum på översikt](#testfall-6---tillgänglighet-ska-uppdateras-vid-upptaget-rum-på-översikt) 
<sub>2 | [<sub>Testfall 7 - Filtrera grupprum](#testfall-7---filtrera-grupprum)
<sub>3 | [<sub>Testfall 2 - Tillgänglighet av rum ska uppdateras vid bokning med korrekt ifyllt användarnamn](#testfall-2---tillgänglighet-av-rum-ska-uppdateras-vid-bokning-med-korrekt-ifyllt-användarnamn),<sub> [Testfall 3 - Bokning av rum misslyckas med icke korrekt ifyllt användarnamn](#testfall-3---bokning-av-rum-misslyckas-med-icke-korrekt-ifyllt-användarnamn)
<sub>4 | [<sub>Testfall 8 - information om grupprum](#testfall-8---information-om-grupprum)
<sub>5 | [<sub>Testfall 9 - Avbryta bokning lyckas](#testfall-9---avbryta-bokning-lyckas)
<sub>5.1 | [<sub>Testfall 10 - - Avbryta bokning misslyckas](#testfall-10---avbryta-bokning-misslyckas)
<sub>6| [<sub>Testfall 11 - Schema för grupprum](#testfall-11---schema-för-grupprum)
<sub>7 | [<sub>Testfall 12 - Boka rum framåt i tiden](#testfall-12---boka-rum-framåt-i-tiden)
<sub>7.1  | [<sub>Testfall 13 - Rummet ska bli bokningsbart om man inte loggar in med sitt användarnamn efter 15 minuter](#testfall-13---rummet-ska-bli-bokningsbart-om-man-inte-loggar-in-med-sitt-användarnamn-efter-15-minuter), [<sub>Testfall 14 - Logga in med användarnamn inom 15 minuter på en bokning som du bokat framåt i tiden](#testfall-14---logga-in-med-användarnamn-inom-15-minuter-på-en-bokning-som-du-bokat-framåt-i-tiden)

<hr>

### Test suits användartester

ID| Beskrivning| Testfall 
--- | --- | --- | 
<sub>8 | <sub>Designen ska vara stilren och minimalistisk, lätt att använda | <sub> Testfall |

<hr>

### Test suits postman

ID| Testfall
--- | --- | 
<sub> A | <sub> Testfall A - Get all rooms in overview
<sub> B | <sub> Testfall B - Get specific room
<sub> C | <sub> Testfall C - Book now
<sub> D | <sub> Testfall D - Cancel booking

## Testfall manuella tester

#### Testfall 1 - Indikera tillgänglighet av rum

<sub>Krav som testas: 2.2

<sub>1. Gå in på ett specifikt rum. <br>
2. Se tillgänglighet av rum: Antingen "Available" eller "Unavailable".

#### Testfall 2 - Tillgänglighet av rum ska uppdateras vid bokning med korrekt ifyllt användarnamn

<sub>Krav som testas: 3.1, 3.6

<sub>**Indata:** Fyll i ett användarnamn med minst fyra tecken<br>
**Förväntat utdata:** Tillgänglighet ska bli "Unavailable" och bakgrunden röd.

<sub>**Teststeg:**

<sub>1. Gå in på ett specifikt rum. <br>
2. Klicka på "Book now"<br>
3. Välj tid att boka.<br>
4. Fyll i ett användarnamn med minst fyra tecken.<br>
5. Klicka på "Book now".<br>
6. Tillgänglighet ska bli "Unavailable" och bakgrunden röd.
<br>
#### Testfall 3 - Bokning av rum misslyckas med icke korrekt ifyllt användarnamn

<sub>Krav som testas: 3.1

<sub>**Indata:** Fyll i ett användarnamn med mindre än fyra tecken<br>
**Förväntat utdata:** Felmeddelande ska visas.

<sub>**Teststeg:**

<sub>1. Gå in på ett specifikt rum. <br>
2. Klicka på "Book now"<br>
3. Välj tid att boka.<br>
4. Fyll i användarnamn med mindre än fyra tecken.<br>
5. Klicka på "Book now".<br>
6. Felmeddelande ska visas<br>

#### Testfall 4 - Tillgänglighet ska uppdateras vid ledigt rum

<sub>Krav som testas: 3.3

<sub>1. Gå in på ett specifikt rum som är bokat just nu. <br>
2. När bokningen går ut ska tillgängligheten uppdateras till "Available" och bakgrundsfärgen bli grön.

#### Testfall 5 - Tillgänglighet ska uppdateras vid ledigt rum på översikt

<sub>Krav som testas: 3.3

<sub>1. Gå till översikten för alla rum.<br>
2. När ett bokat rum blir tillgängligt ska det uppdateras till "Available".

#### Testfall 6 - Tillgänglighet ska uppdateras vid upptaget rum på översikt

<sub>Krav som testas: 3.3

<sub>1. Gå till översikten för alla rum.<br>
2. När ett ledigt rum blir bokat ska det uppdateras till "Unavailable".

#### Testfall 7 - Filtrera grupprum

<sub>Krav som testas: 2.3

<sub>1. Gå till översikten för alla rum.<br>
2. Välj en "Location".<br>
3. Det ska bara visas grupprum som är på den platsen.<br>

#### Testfall 8 - information om grupprum

<sub>Krav som testas: 3.4

<sub>1. Gå till ett specifikt rum.<br>
2. Det ska visas ikoner som visar vilken utrustning som finns i just det grupprummet.

#### Testfall 9 - Avbryta bokning lyckas

<sub>Krav som testas: 3.5

<sub>**Indata:** Det användarnamn som du bokade rummet med<br>
**Förväntat utdata:** Tillgänglighet ska bli "Available" och bakgrunden grön.

<sub>**Teststeg:**

<sub>1. Boka ett rum.(Se testfall 2)<br>
2. Under tiden av din aktuella bokning, klicka på "Cancel booking".<br>
3. Fyll i samma användarnamn som du bokade rummet med.<br>
4. Bokningen av rummet ska avbrytas.<br>

#### Testfall 10 - Avbryta bokning misslyckas

<sub>Krav som testas: 3.5

<sub>**Indata:** Fyll i ett annat användarnamn än det som du bokade rummet med.<br>
**Förväntat utdata:** Felmeddelande ska visas.

<sub>**Teststeg:**

<sub>1. Boka ett rum. (Se testfall 2)<br>
2. Under tiden av din aktuella bokning, klicka på "Cancel booking".<br>
3. Fyll i ett annat användarnamn än det som du bokade rummet med.<br>
4. Felmeddelande ska visas.<br>
5. Bokningen ska inte avbrytas.<br>

#### Testfall 11 - Schema för grupprum

<sub>Krav som testas: 3.8

<sub>1. Gå till ett specifikt rum.<br>
2. Klicka på kalenderikonen.<br>
3. Dagens schema för rummet ska visas.<br>

#### Testfall 12 - Boka rum framåt i tiden

<sub>Krav som testas: 3.10

<sub>**Indata:** Datum, tid och hur länge du vill boka. Samt fyll i ett användarnamn med minst fyra tecken.<br>
**Förväntat utdata:** Meddelande att din bokning har sparats.

<sub>**Teststeg:**

<sub>1. Gå till ett specifikt rum.<br>
2. Klicka på "Book later".<br>
2. Välj datum, tid och hur länge du vill boka rummet.<br>
3. Fyll i ett användarnamn på minst 4 tecken.<br>
4. Klicka på "Book later"<br>
5. Bokningen ska sparas.<br>

#### Testfall 13 - Rummet ska bli bokningsbart om man inte loggar in med sitt användarnamn efter 15 minuter

<sub>Krav som testas: 3.9

<sub>**Indata:** Checka INTE in med det användarnamn som du gjorde bokningen med.<br>
**Förväntat utdata:** Tillgänglighet ska bli "Available" och bakgrunden grön.

<sub>**Teststeg:**

<sub>1. Boka ett rum framåt i tiden. (Se testfall 12)<br>
2. När det aktuella bokningen är: logga inte in med ditt användarnamn.<br>
3. Bokningen tas bort och rummet ska bli bokningsbart igen.<br>

#### Testfall 14 - Logga in med användarnamn inom 15 minuter på en bokning som du bokat framåt i tiden

<sub>Krav som testas: 3.9

<sub>**Indata:** Checka in med det användarnamn som bokningen gjorde med inom 15 minuter från bokningens start.<br>
**Förväntat utdata:** Tillgänglighet ska bli "Unavailable" och bakgrunden röd.

<sub>**Teststeg:**

<sub>1. Boka ett rum framåt i tiden.<br>
2. När det aktuella bokningen är: logga in med ditt användarnamn inom 15 minuter.<br>
3. Rummet ska bli "Unavailable"

## Testfall användartester

#### Testfall 1 - Boka ett grupprum

<sub>Krav som testas: 2.1, 4

<sub>Utrustning: Ipad med applikationen som körs i webbläsaren.

<sub>Vi förklarar följande scenario för användaren och låter sedan användaren utföra en bokning:

<sub>1. Du sitter i ett klassrum och arbetar tillsammans med din grupp på ett grupparbete. Ni vill gå iväg till ett grupprum för att kunna arbeta ostört<br>
2. Ni går förbi ett grupprum som indikerar att det är ledigt.<br>
3. Du bokar grupprummet via Ipaden som sitter utanför.

#### Testfall 2 - Avbryta en bokning

<sub>Krav som testas: 2.1, 4

<sub>Utrustning: Ipad med applikationen som körs i webbläsaren.

<sub>Förkrav: Testfall 1, användartester

<sub>Vi förklarar följande scenario för användaren och låter sedan användaren avbryta en bokning:

<sub>1. Ni sitter och jobbar i ett grupprum<br>
2. Ni blir klara innan er bokning har gått ut och vill därför avbryta er bokning<br>
3. Avbryt bokningen

#### Testfall 3 - Boka ett grupprum längre fram

<sub>Krav som testas: 2.1, 4

<sub>Utrustning: Ipad med applikationen som körs i webbläsaren.

<sub>Vi förklarar följande scenario för användaren och låter sedan användaren utföra en bokning:

<sub>1. Du planerar att sitta i ett grupprum och jobba under morgondagen<br>
2. Du går förbi ett grupprum för att se om det är ledigt under morgondagen.<br>
3. Du kollar schema för grupprummet på en ipad som sitter utanför rummet.<br>
3. Är det ledigt den tiden du vill boka, boka grupprummet till morgondagen.

#### Testfall 4 - Boka grupprum från översikten

<sub>Krav som testas: 2.1, 4

<sub>Utrustning: Ipad med applikationen som körs i webbläsaren.

<sub>Vi förklarar följande scenario för användaren och låter sedan användaren kolla på översikten för alla grupprum:

<sub>1. Du planerar att sitta i ett grupprum och jobba under dagen<br>
2. Du går in i loobyn på universitetet och kollar översikten för alla grupprum för att se vilka som är tillgängliga.<br>
3. Du bokar det grupprum du vill.

## Testfall Postman-tester

<sub>1. Öppna Postman  
2. Navigera till projektmappen och gå till "tests/postman"    
3. Importera </sub>```KOM.postman_collection.json```  <sub>till Postman  
4. Kör collectionen  
