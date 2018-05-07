## Veckoplanering
<sub>Varje iteration är en vecka lång. Vi ses i början av varje ny iteration och planerar upp den kommande veckan. Vi försöker då bestämma ungefär vad varje person i gruppen ska göra, och räkna ut så att alla får upp de timmar som behövs. Kommer vi på fler saker som behöver läggas till i iterationsplanen under veckans gång så görs det i samråd med resten av gruppen. 

## Kommunikation
<sub>Gruppen ses och jobbar tillsammans i skolan minst två gånger i veckan. Vid behov ses vi flera gånger. När vi inte ses så kommunicerar vi med varandra via Slack.

## Versionshantering
<sub>Projektets kod finns i ett repositorie på Github. På projektets Github repositorie hanteras all versionshantering av koden. All tillhörande dokumentation finns samlad på github repositoriets wiki.

<sub>Vi använder oss av tre branches: master, backend och ln222pd-dev. På backend så skrivs all kod på serversidan, på ln222pd-dev skrivs all kod på klientsidan. När koden på backend och ln222pd-dev brancherna är implemnterad och testad så att funktionaliteten är korrekt, så gör vi merge med masterbranchen för att endast ha fungerande kod på master.

## Jobba i en branch
<sub>1. Klona ner repot:<br>
`$ git clone https://github.com/kom-1dv611/kom.git`<br>
2. För att byta till exempelvis backend branchen: <br>
`$ git checkout backend`<br>
3. Skriv någon bra kod.<br>
4. Pusha till branchen: <br>
`$ git add .`<br>
`$ git commit -m 'commit message'`<br>
`$ git push`

### Merga till mastern
<sub>1. `$ git checkout master`<br>
2. `$ git pull`<br>
3. `$ git merge backend`<br>
4. Om det blir konflikter, fixa dem.<br>
5. `$ git add .`<br>
6. `$ git push`

## Lägg till ett nytt krav
<sub>Vill man lägga till ett nytt krav så tar man upp det med resten av gruppen antingen vid gruppmöte eller via Slack. Kravet läggs sedan till i Kravspecifikationen och vi bestämmer tillsammans i gruppen vilken prioritet kravet ska ha.

## Testning
<sub>Vi utför tester under arbetets gång. Läggs det till ny funktionalitet så testas den manuellt. Efter merge upp till mastern, testas allt igen för att kravet sedan ska anses som färdigställt.