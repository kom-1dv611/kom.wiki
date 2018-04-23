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

### Iteration 5

Krav | Uppgift | Status | Skattad tid / pers. | Verklig tid / pers. | Ansvar
--- | --- | --- | --- | --- | ---
x | Handledarmöte | Ej påbörjad | 1h | - | Alla
x | Dokumentation | påbörjad | 3h | - | Alla
x | Gruppmöte, planera veckan | Slutförd | 1h | 1h | Alla
x | Kundmöte | Ej påbörjad| 1h | - | Alla
3.4 | Skrapa ner information om grupprummet | Ej påbörjad| 10h | - | Sofia, Alva
3.6 | Extra server| Ej påbörjad| 7h | - | Jonas
x | React?| Ej påbörjad| 10h | - |  Lukas
x | Låsa sidan | Ej påbörjad| 3h | - | Alla
2.4 | Anpassa och testa på Ipad | Ej påbörjad|3h | - | Alla
x | Göra om till app?| Ej påbörjad| 3h | - | Alla
3.3 | Fixade en bugg för ett room objects property | Slutförd | 0.5h | 0.5h | Jonas

**Skattad tid**: 42h


**Samlad tidsrapport**

Iteration | Alva | Sofia | Jonas | Lukas | Totalt
--- | --- | --- | --- | --- | --- 
0 | 4.5 | 4.5 | 4.5 | 4.5 | 18
1 | 7.5 | 7.5 | 7.5 | 8.5 | 31
2 | 6.5 | 7.5 | 7.5 | 3 | 24.5
3 | 9.5 | 9.5 | 10.5 | 13 | 42.5
4 | 18.5 | 17.5 | 18.5 | 19.5 | 69.5
5 | - | - | - | - | -
Total tid | 46.5 | 46.5 | 49.5 | 44 | 186.5
