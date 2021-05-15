Idag påbörjade jag min komplettering utifrån de poängteringar jag fått från läraren. Jag började med att specifiera och utveckla projektplanen, mer specifikt Arkitekturen genom att exempelvis förklara att projektet strukturerar efter restful routes. Därefter lade jag in mina hjälpfunktioner i model.rb samt fixade till min arkitektur bland slim-filers för att just följa restful routes och de offentliga benämningarna. Jag fixade därefter till att routes hämtar id'n med params istället för sessions. Till sist löste jag så att all dokumentation nu finns tillgänglig med yardoc.

Några frågor som uppstått under dagen är:
* Varför fungerar inte min module jag försöker skapa med yardoc? - Leder dessutom till att jag inte kan köra koden?
* Bör publik filerna (css och js) placeras inom views?
* Bör model.rb ha sin egna map (model) samt ifall något annat i sådana fall bör ingå i den mappen?
* Jag påbörjade delete cascade, men hittade ingen bra källa på hur man använder det, vet bara hur jag "manuellt" tar bort ett element ur flera tabeller.

Fokus på nästa gång:
* Lösa de problem som uppstått idag, se ovan.
* Varför fungerar inte id't i routen under /business/:id.
* Felhantering med sessions. Därmed även validera indata.
* Kod som följer DRY, med before-block.
* Cool down.

Extra förbättringar:
* Lägga updates (såsom uppdatera användarnamn) som en egen slimfil som följer restful routes.
* Bygga klart sidan med articles under browse som använder datan från posts-table.