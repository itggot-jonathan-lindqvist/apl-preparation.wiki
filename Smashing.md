### Beskrivning
Få smashing att fungera med docker

### Språk, ramverk och program
Smashing (alpine_smashing)
Docker

### Dagbok :)
**18-12-2018:** Tjooooooooooooo dagboken, detta är ju den andra delen av idag, smashing gick ju lite sisådär va, de ville ju inte riktigt funka med docker va. Jätte skumt va. Fattar inte. Aja. Imon ska vi ju iaf fortsätta med smashing så det är ju ngt :)

**19-12-2018:** Ummmmm, lite seg dag idag, lekte runt i Smashing och dess widgets, va ganska kuuul för det finns vääääääääldigt mååånga widgets som folk har gjort. Dock var det lite segt när jag skulle använda en widget som berättade vädret, föööööör den funkade inte riktig för den använde sig av nån yahoo weather api som hade uppdaterats sen widgeten skapades och jag kunde inte fixa det :( MEN imorgon ska jag förhoppningsvis få det att fuuuuuunka :)

**8-1-2019:** Såååå dååå va man tillbaka på kontoret. Började kollade igenom allt, upptäckte att väder widgeten inte funkade och kunde inte fixade, sedan gjorde en som kollade reddit posts men widgeten verkade vara lite skum då den använde response ibland från reddit och ibland inte. Sedan började jag jobba på en egen countdown, det var lite klurigt då jag inte visste hur jag skickade info mellan de olika delarna för widgeten. Första försöket gjorde jag i coffeescript men insåg sedan att man kunde göra ett "job" med ruby som var mycket simplare. Det jag ska göra nästa gång är att testa göra en till countdown med coffeescript igen.

**9-1-2019:** Började dagen med att göra om det i coffeescript men behövde göra att den bara körde varje sekund, dock om man gjorde en sleep funktion så frös hela hemsidan/dashboarden. Det jag kom fram till vara att det inte funkade med coffeescript och jobs var det rätta sätt. Sedan kollade jag vad Mike gjorde och samarbetade med honom, han gjorde en widget som fick info från kubernetes. Nästa gång ska jag köra docker och kubernetes så jag kommer ihåg det.

**10-1-2019:** Läste igenom guiden för docker och kubernets följde båda guiderna igen. Sedan samarbetade jag vidare med Mike. Inga riktiga problem förutom att aktivera en del av apin för kubernetes. Nästa gång ska jag försöka göra om Mikes widget fast för min dashboard.  

**11-1-2019:** Började med att skapa en img med docker för en väldigt basic hemsida, sedan satte jag upp kubernetes med denna image på dess pods. Fick igång allt med kubernetes och docker hade jag jag problem med att komma åt sidan som kubernetes nu skötte. Löste inte det. Och nästa gång ska jag använda mig utav deras img i guiden för att se om den fungerar.

**14-1-2019:** Upptäckte att jag missade en liten detalj när jag byggde min image, behövde skapa några filer och ändra lite i några för att få det att fungera med rätt port m.m. Sedan kunde man använda minikubes dashboard som en API och få JSON tillbaka. Så jag skapade ett nytt smashing dashboard där jag kunde få en widget som visade information om kubernetes pods. Det största problemet jag hade idag var att leta igenom JSON responsen efter vettig information. Sedan hade jag ett litet problem i smashing med att deras SCSS ändrar helt på h2 och h3 men inte h1 vilket gjorde mig lite förvirrad. Imorgon siktar jag på att kolla på docker-compose och kubernetes secrets. Och jag ska även kolla på att göra en smashing dahsboard till en img (genom docker) och sedan få upp den på kubernetes. 

**15-1-2019:** Jobbade med docker-compose, gick ganska felfritt. Hade enbart problem med att när man skapade en image så var man tvungen att ta bort den manuellt om man gjorde något fel vilket jag missade först. Sedan gick jag igenom gamla kubernetes guides om det var något jag hade glömt av. Men imorgon ska jag kolla på secrets.

**16-1-2019:** Lärde mig mer om secrets och hur man kan använda det. Hade i inte några problem direkt. Nästa gång ska jag skapa en dashboard image till kubernetes.

**17-1-2019:** Klonade alpine_smashing, byggde en image, körde den med docker för att se om den funkade. Sedan pushade jag upp imagen till dockerhub. Efter det satte jag upp en deployment med kubernetes med den imagen. Hade enbart lite problem med att skapa en yml-fil men fick hjälp av Mike. Sedan ett litet irriterande problem va med att "exposea" porter. När jag var klar med detta läste jag en guide på Scrumban. Och nästa gång ska jag lära mig mer coffeescript.

**18-1-2019:** Började skapa widgets som enbart skulle fungera med coffeescript, första widgeten blev en knapp som skulle "tända" och "släcka" en "lampa". Hade problem med att det finns funktionalitet inbyggt med smashing som jag inte visste när jag började. Sedan upptäckte jag att jquery finns redan, vilket underlättade mycket. Fick inte knappen helt att fungera. Nästa gång ska jag lösa det och börja på nästa widget. 

**21-1-2019:** Blev klar med widigetn då jag upptäckte hur man faktiskt aktiverade en funktion. Sedan förbättrade jag funktionen. Efter detta började jag på nästa coffeescript widget, som skulle ta ett namn som input och sedan välkomna den personen. Hade lite problem med att skicka tillbaka namnet till html men löste det ganska snabbt. Nästa gång ska jag skapa ytterligare en widget som använder mycket coffeescript.