## Anteckningar inför iteration 5

Sammanfattning:
- Ta bort en förbrukad bokning från databasen.
- Gör en timeedit skrapa för grupprum som skrapar information om grupprum
- Gör en till server som regelbundet skrapar schemat för grupprummen (timeedit API)
Skicka ut en hook vid förändringar av schemat för att hålla klienten uppdaterad (med hjälp av web sockets på applikations servern)

**Steg för att skrapa information om grupprum:**

0. https://se.timeedit.net/web/lnu/db1/schema1/ri1Q7.html
1. Söka på rummet
2. Visa schemat för rummet
3. Kolla om det finns bokningar i schemat
3.5. Om det inte går ändra tidsperioden för rummet
4. Välj/Klicka en bokning
5. Klicka på 'Lokal' länken 
6. Skrapa den informationen


