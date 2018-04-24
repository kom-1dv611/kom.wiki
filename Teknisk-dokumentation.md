
Hur får man igång en utvecklingsmiljö?
Hur lär man sig ev. nya tekniker på bästa sätt

## Kodspråk
För att utveckla applikationen på så bra sätt som möjligt så har vi valt att använda följande kodspråk:
* JavaScript 
* Node.js
* HTML5
* CSS3

## Ramverk
För att förenkla arbetet med applikationen och utveckla den så bra som möjligt så har vi valt att anväda följande ramverk:
* Express
* Bootstrap
* SASS
* React

## API:er
* TimeEdit API <br>
Vi kommer använda TimeEditAPI för att skrapa ner schemat för varje grupprum för de bokningar som finns sparade i TimeEdit. 


## Databas
* MongoDB (mLab)<br>
Vi kommer använda oss av MongoDB för att spara ner timeEdit schemat som vi skrapar ner med hjälp av TimeEditAPI, information om grupprum och bokningar som bokas genom applikationen. 

Vår collection för ett grupprum innehåller information om rummet bland annat rummets namn, i vilken stad grupprummet är och i vilken byggnad.

Vår collection för en bokning innehhåller rummets namn, lnu-användarnamn för den person som bokar rummet, vilken tid bokningen startar och hur länge rummet ska vara bokat.

Vår collection för schemat kommer innehålla en kombination av bokningarna som vi skrapar ner från timeEdit med timeEditAPI:et och de bokningar som finns i vår collection för bokningar.

## Driftsättning

## Versionshantering
* Github

## Dokumentation
* Github wiki
* Google Docs

## Testning
Vi kommer utföra manuella tester under projektets gång. När ny funktionalitet läggs till kommer den testas manuellt innan den anses färdigställd.

Vi kommer utföra användartester för att vi vill testa användarvänligheten och för att få feedback på om vi uppnår målet med en "enkel och stilren design".

## Arkitektur
* Layered n-tier (se diagram)

## Moduler

## Utvecklingsmiljö
Utvecklingsmiljön som vi använder oss av Visual Studio Code.

## Servrar
I projektet har vi en applikationsserver, och vi kommer implementera en server som ska hålla applikationen uppdaterad.


