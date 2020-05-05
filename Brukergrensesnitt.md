# Når spillet startes
Brukeren blir møtt med tre knapper og en boks med noen tall. Boksen med tall inneholder porten som blir brukt om spilleren velger å starte en server. Create knappen må trykkes på om denne spilleren vil starte en server. Join må trykkes på om denne klienten vil koble seg til en annen server. Quit kan bli brukt for å avslutte spillet.

## Når Create blir trykket inn
Når Create knappen blir trykket inn starter en server på porten som ble spesifisert på startskjermen. Du blir så spurt om å skrive inn et navn. Navnet må være unikt og 1-20 karakterer. Etter du godkjenner navnet ditt kommer du til lobbyen. 
På lobbyen får du en dropdown du kan bruke til å velge hvilket brett du vil spille på. Øverst kan du se hvilke spillere (inkludert deg selv) som har koblet til serveren. Når du er klar til å starte, trykker du på Start knappen.

### Spesialbrett/Moduser
I lobbyen kan man trykke på HOME knappen for å spille på et brett som viser alle typer elementer på brettet bortsett fra alle roboter, med mindre 8 spillere har blitt med.
I lobbyen kan man trykke på T knappen for å spille i en modus laget for manuell testing der kortstokken inneholder nøyaktig 9 kort og et eget testbrett blir brukt. Dersom flere spillere blir med vil spillet krasje.

## Når Join blir trykket inn
En kommer til en skjerm som inneholder en dropdown som lister alle servere på samme nettverk som kjører på standard serverport. Man kan alternativt spesifisere en annen ip (og port) til en internettserver eller en lokal server som bruker en ikke-standard port. Formatet som kan skrives inn er enten ip på formatet 10.10.10.1 eller ip + port på formatet 10.10.10.1:25565 der 25565 er porten serveren kjører på.
Etter man trykker join vil spillet prøve å koble til serveren. Om den kobles til vil brukeren se at den venter på at den som styrer serveren må starte spillet. Om serveren ikke kan kobles til, kommer det informasjon om dette.

## Når spillet starter
Uavhengig om en kjører serveren eller kobler til en server vil en se det samme. En begynner på en skjerm der en kan velge kort. En får utdelt 9 kort til å begynne med, men det varierer med hensyn på skade. Kortene blir vist med en tekstur og prioritet. Kort kan velges ved å klikke på dem med venstre musetast. Et valgt kort viser fasen det blir kjørt i oppe til venstre på kortet og får en rød strek. Når en får låste kort vil disse vises som allerede valgt og kan ikke avvelges. Om en er den siste spilleren igjen (og en ikke spiller alene) vil det komme en timer som teller ned frem til 30 sekunder har gått. Om spilleren ikke har låst kortene sine innen den går ut, vil manglende kort bli fylt inn fra begynnelsen av kortstokken til spilleren og sendes til serveren uten valg om power down. Når man vil låse kortene sine må man trykke på Confirm cards. Dersom man vil i power down må man istedenfor trykke på Confirm + PowerDown. For å kunne se hvordan tilstanden er på brettet kan man trykke på TAB for dette. Funksjonalitet når brettet vises beskrives nedenfor.

## Når en runde kjøres
Spillet vil bytte over til å vise brettet og kjører kort og brettelementer som forventet. Det er en del knapper som kan brukes for å endre visning: Musens rullehjul (og ekvivalent) kan brukes til å zoome inn og ut på brettet. Man kan klikke og dra brettet for å flytte brettet relativt til visningsområdet. R kan brukes for å rotere brettet. Q tilbakestiller posisjonen og rotasjonen av brettet til standard.

## Valg om å fortsette power down
Når en spiller har vært i power down en runde får den spørsmål om den vil fortsette power down den kommende runden. Spilleren får en skjerm med en knapp. Dersom knappen blir trykket fortsetter spilleren sin power down. Om spilleren istedenfor venter i fem sekunder går spilleren ut av power down.

## Når en spiller vinner
Når en spiller vinner får alle spillere opp en skjerm som sier hvilken spiller som har vunnet. Etter dette får en bare valg om å avslutte spillet, og om en avslutter avslutter alle andre automatisk.