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

ID| Testfall
--- | --- | 
1 | <sub>[Testfall 1 -Indikera tillgänglighet av rum](https://github.com/kom-1dv611/kom/wiki/Testspecifikation/#testfall-1----indikera-tillganglighet-av-rum)</sub>
1.1  | Testfall 2 - Tillgänglighet av rum ska uppdateras vid bokning
1.2 | Testfall 4 - Tillgänglighet ska uppdateras vid ledigt rum 
1.3  | Testfall 5 - Tillgänglighet ska uppdateras vid ledigt rum på översikt 
1.4  | Testfall 6 - Tillgänglighet ska uppdateras vid upptaget rum på översikt 
2 | [Testfall 7 - Filtrera grupprum](https://github.com/kom-1dv611/kom/wiki/Testspecifikation#testfall-7---filtrera-grupprumm)
3 | Testfall 2 - Tillgänglighet av rum ska uppdateras vid bokning med korrekt ifyllt användarnamn, Testfall 3 - Bokning av rum misslyckas med icke korrekt ifyllt användarnamn 
4 | Testfall 8 - information om grupprum 
5 | Testfall 9 - Avbryta bokning lyckas, Testfall 10 - Avbryta bokning misslyckas 
6| Testfall 11 - Schema för grupprum 
7 | Testfall 12 - Boka rum framåt i tiden 
7.1  | Testfall 13 - Rummet ska bli bokningsbart om man inte loggar in med sitt användarnamn efter 15 minuter, Testfall 14 - Logga in med användarnamn inom 15 minuter på en bokning som du bokat framåt i tiden

**Test suits användartester**

ID| Beskrivning| 
--- | --- | 
8 | Designen ska vara stilren och minimalistisk, lätt att använda | 

**Test suits postman**

//Skriv test suit för postman tester

## Testfall manuella tester

#### [Testfall 1 - Indikera tillgänglighet av rum](#testfall-1----indikera-tillganglighet-av-rum)

Krav som testas: 2.2

1. Gå in på ett specifikt rum. <br>
2. Se tillgänglighet av rum: Antingen "Available" eller "Unavailable".

**[Testfall 2 - Tillgänglighet av rum ska uppdateras vid bokning med korrekt ifyllt användarnamn](#Testfall-2----Tillganglighet-av-rum-ska-uppdateras-vid-bokning-med-korrekt-ifyllt-anvandarnamn)**

Krav som testas: 3.1, 3.6

1. Gå in på ett specifikt rum. <br>
2. Välj tid att boka.
3. Klicka på "Confirm".
4. Fyll i ett användarnamn med minst fyra tecken.
5. Klicka på "Book room".
6. Tillgänglighet ska bli "Unavailable" och bakgrunden röd.

**[Testfall 3 - Bokning av rum misslyckas med icke korrekt ifyllt användarnamn](#Testfall-3----Bokning-av-rum-misslyckas-med-icke-korrekt-ifyllt-anvandarnamn)**

Krav som testas: 3.1

1. Gå in på ett specifikt rum. <br>
2. Välj tid att boka.
3. Klicka på "Confirm".
4. Fyll i användarnamn med mindre än fyra tecken.
5. Klicka på "Book room".
6. Felmeddelande ska visas

**[Testfall 4 - Tillgänglighet ska uppdateras vid ledigt rum](#Testfall-4----Tillganglighet-ska-uppdateras-vid-ledigt-rum)**

Krav som testas: 3.3

1. Gå in på ett specifikt rum som är bokat just nu. <br>
2. När bokningen går ut ska tillgängligheten uppdateras till "Available" och bakgrundsfärgen bli grön.

**[Testfall 5 - Tillgänglighet ska uppdateras vid ledigt rum på översikt](#Testfall-5----Tillganglighet-ska-uppdateras-vid-ledigt-rum-pa-oversikt)**

Krav som testas: 3.3

1. Gå till översikten för alla rum.
2. När ett bokat rum blir tillgängligt ska det uppdateras till "Available".

**[Testfall 6 - Tillgänglighet ska uppdateras vid upptaget rum på översikt](#Testfall-6----Tillganglighet-ska-uppdateras-vid-upptaget-rum-pa-oversikt)**

Krav som testas: 3.3

1. Gå till översikten för alla rum.
2. När ett ledigt rum blir bokat ska det uppdateras till "Unavailable".

#### [Testfall 7 - Filtrera grupprum](#Testfall-7----Filtrera-grupprum)

Krav som testas: 2.3

1. Gå till översikten för alla rum.
2. Välj en "Location".
3. Det ska bara visas grupprum som är på den platsen.

**[Testfall 8 - information om grupprum](#Testfall-8----Information-om-grupprum)**

Krav som testas: 3.4

1. Gå till ett specifikt rum.
2. Det ska visas ikoner som visar vilken utrustning som finns i just det grupprummet.

**[Testfall 9 - Avbryta bokning lyckas](#Testfall-9----Avbryta-bokning-lyckas)**

Krav som testas: 3.5

1. Boka ett rum.
2. Under tiden av din aktuella bokning, klicka på "Cancek booking".
3. Fyll i samma användarnamn som du bokade rummet med.
4. Bokningen av rummet ska avbrytas.

**[Testfall 10 - Avbryta bokning misslyckas](#Testfall-10----Avbryta-bokning-misslyckas)**

Krav som testas: 3.5

1. Boka ett rum.
2. Under tiden av din aktuella bokning, klicka på "Cancek booking".
3. Fyll i ett annat användarnamn än det som du bokade rummet med.
4. Felmeddelande ska visas.
5. Bokningen ska inte avbrytas.

**[Testfall 11 - Schema för grupprum](#Testfall-11----Schema-for-grupprum)**

Krav som testas: 3.8

1. Gå till ett specifikt rum.
2. Klicka på kalenderikonen.
3. Dagens schema för rummet ska visas.

**[Testfall 12 - Boka rum framåt i tiden](#Testfall-12----Boka-rum-framat-i-tiden)**

Krav som testas: 3.10

1. Gå till ett specifikt rum.
2. Välj datum och hur länge du vill boka rummet.
3. Klicka på "Confirm" och fyll i ditt användarnamn.
4. Bokningen ska sparas.

**[Testfall 13 - Rummet ska bli bokningsbart om man inte loggar in med sitt användarnamn efter 15 minuter](#Testfall-13----Rummet-ska-bli-bokningsbart-om-man-inte-loggar-in-med-sitt-anvandarnamn-efter-15-minuter)**

Krav som testas: 3.9

1. Boka ett rum framåt i tiden.
2. När det aktuella bokningen är: logga inte in med ditt användarnamn.
3. Bokningen tas bort och rummet ska bli bokningsbart igen.

**[Testfall 14 - Logga in med användarnamn inom 15 minuter på en bokning som du bokat framåt i tiden](#Testfall-13----Logga-in-med-anvandarnamn-inom-15-minuter-pa-en-bokning-som-du-bokat-framat-i-tiden)**

Krav som testas: 3.9

1. Boka ett rum framåt i tiden.
2. När det aktuella bokningen är: logga in med ditt användarnamn inom 15 minuter.
3. Rummet ska bli "Unavailable"
