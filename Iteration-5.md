## Anteckningar inför iteration 5

Sammanfattning:
- Ta bort en förbrukad bokning från databasen.
- Gör en timeedit skrapa för grupprum som skrapar information om grupprum
- En route på servern som ansvarar för att hålla bokningsinformationen om grupprummen uppdaterad. Förbrukade bokningar tas bort. Om det uppkommer ny bokningsinformation så skickas det till klienten (med t.ex. Web Sockets). Klienten gör ett anrop till denna route exempelvis varje X minut. (Ska finnas en variant för översikt av rum och en för ett specifikt rum, så det blir flera websocket rum)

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
x | Handledarmöte | Slutförd | 1h | 0.5h | Alla
x | Dokumentation | påbörjad | 3h | 1h | Alva, Sofia
x | Gruppmöte, planera veckan | Slutförd | 1h | 1h | Alla
x | Kundmöte | Ej påbörjad| 1h | - | Alla
3.4 | Skrapa ner information om grupprummet | Ej påbörjad| 10h | 11h | Sofia, Alva
3.6 | Hålla bokningsinformation uppdaterat | Påbörjad | 7h | 6.5h | Jonas
x | Byta till React | Påbörjad| 10h | 17h |  Lukas
x | Validate bugfix | Slutförd | 1h | 0.5h| Lukas
x | Research låsa sidan | Påbörjad| 3h | 0.5h | Alva, Sofia
2.4 | Anpassa och testa på Ipad | Ej påbörjad|3h | - | Alla
x | Konvertera till app | Ej påbörjad| 3h | - | Alla
3.3 | Bugfixes | Slutförd | 0.5h | 1.5h | Jonas
x | Testning| Påbörjad | 0.5h | 1h | Alva, Sofia
3.5 | Kunna avbryta en bokning i förtid| Påbörjad | 4h| 2.5 |  Sofia
3.5 | Se schema för dagen| Påbörjad | 3h| 2h |  Sofia
x | Testning| Påbörjad | 1h| 0.5 |  Sofia

**Skattad tid**: 50.5h


**Samlad tidsrapport**

Iteration | Alva | Sofia | Jonas | Lukas | Totalt
--- | --- | --- | --- | --- | --- 
0 | 4.5 | 4.5 | 4.5 | 4.5 | 18
1 | 7.5 | 7.5 | 7.5 | 8.5 | 31
2 | 6.5 | 7.5 | 7.5 | 3 | 24.5
3 | 9.5 | 9.5 | 10.5 | 13 | 42.5
4 | 18.5 | 17.5 | 19.5 | 15 | 69.5
5 | - | - | - | - | -
Total tid | 46.5 | 46.5 | 49.5 | 44 | 186.5
