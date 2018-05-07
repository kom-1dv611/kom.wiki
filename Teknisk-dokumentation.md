## Kodspråk
<sub>För att utveckla applikationen på så bra sätt som möjligt så har vi valt att använda följande kodspråk:
* <sub>JavaScript (vi kommer använda JavaScript standard style som kodstandard)
* <sub>Node.js
* <sub>HTML5
* <sub>CSS3

## Ramverk
<sub>För att förenkla arbetet med applikationen och utveckla den så bra som möjligt så har vi valt att anväda följande ramverk:
* <sub>Express
* <sub>Bootstrap
* <sub>SASS
* <sub>React

## API:er
**<sub>TimeEdit API** <br>
<sub>Vi kommer använda TimeEditAPI för att skrapa ner schemat för varje grupprum för de bokningar som finns sparade i TimeEdit. 

## Databas
**<sub>MongoDB (mLab)**<br>
<sub>Vi kommer använda oss av MongoDB för att spara ner timeEdit schemat som vi skrapar ner med hjälp av TimeEditAPI, information om grupprum och bokningar som bokas genom applikationen. 

<sub>Vår collection för ett grupprum innehåller information om rummet bland annat rummets namn, i vilken stad grupprummet är och i vilken byggnad.

<sub>Vår collection för en bokning innehhåller rummets namn, lnu-användarnamn för den person som bokar rummet, vilken tid bokningen startar och hur länge rummet ska vara bokat.

<sub>Vår collection för schemat kommer innehålla en kombination av bokningarna som vi skrapar ner från timeEdit med timeEditAPI:et och de bokningar som finns i vår collection för bokningar.

## Driftsättning
<sub>Har inte fått information från kunden än.

## Versionshantering
<sub>Vi använder oss av Git för versionshantering och github som plattform där vi lägger upp all kod. Vi har valt att använda git och github på grund av att alla medlemmar i gruppen känner sig bekväma med att använda dessa.

## Dokumentation
<sub>Vi har valt att använda oss av Github wiki och Google Docs för dokumentationen. Vi valde att använda Google Docs till projektplan och vision för att alla i gruppen skulle kunna skriva i dokumenten samtidigt, och att det underlättar att dela dokumenten med vår kund. Men till största del använder vi Github wiki.

## Testning
<sub>Vi kommer utföra manuella tester under projektets gång. När ny funktionalitet läggs till kommer den testas manuellt innan den anses färdigställd.

<sub>Vi kommer utföra användartester för att vi vill testa användarvänligheten och för att få feedback på om vi uppnår målet med en "enkel och stilren design".

## Arkitektur
* <sub>Layered n-tier ([se diagram](https://github.com/kom-1dv611/kom/wiki/Arkitektur))

## Utvecklingsmiljö
<sub>Utvecklingsmiljön som vi använder oss av Visual Studio Code.

## Servrar
<sub>I projektet har vi en Web API Server som ansvarar över bokningar, scheman etc. för grupprum som klienten kommunicerar med.

## Starta applikationen

<sub>1. Klona repositoriet<br>
2. cd till repositoriet<br>
3. Kör ```npm install```<br>
4. Starta applikationen med ```npm run kom```



