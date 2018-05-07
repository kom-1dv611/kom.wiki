## Huvudscenario flöde med Lnu skrapan (2018-04-19)

LNU skrapan skrapar grupprum från lnu.se (använder för att vi ej har tillgång till någon lista över grupprum från t.ex. TimeEdit)

[[/diagrams/1dv611 general data flow(1).png]]

## Huvudscenario flöde (2018-04-19)

[[/diagrams/1dv611 general data flow_utan skrapa.png]]

## Data flow (2018-05-03)
* infoScraper är en webbskrapa som används för att skrapa information om grupprum från TimeEdit. 

1. Få in alla bokningar, både från vårt interna bokningssystem (databasen) och TimeEdit
2. Få information om varje grupprum (infoScraper)
3. Validera rummen (Kollar om rummen är bokade eller ej, och lägger till dagens bokningar till objektet)
4. Skicka ut alla rum till klienten

[[/diagrams/kom1.png]]