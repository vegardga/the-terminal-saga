# Episode VI - Return of the Tmux

Tmux. Hva er det. Hvorfor er det nice. Basic intro med tilhørende kommandoer for å navigere seg rundt.

Før vi tiden hadde man noe som het `screen`, fra GNU-universet.

Installeringen av tmux er rimelig rett fram - i hvert fall om man har homebrew.

```
$ brew install tmux
```

Deretter kan man starte tmux ved å kjøre kommandoen `tmux`.

```
$ tmux
```

#### Tmux - hva er alt man ser på skjermen?

Nede til venstre, `[0]`, er "session name". Defaulter til et økende tall, men som man kan endre. Vi kommer tilbake til sessions etterpå.

Til høyre for sesjonsnavnet har vi `0:zsh*`, som er "vindu-informasjon". Per nå har vi 1 vindu, indeksert 0, som kjører zsh. `*` betyr at dette er nåværende/current window, altså det du ser på akkurat nå. Vinduer og navigasjonen med disse er noe av styrken til tmux, så dette er også noe vi kommer tilbake til om ikke så lenge.

Til høyre nederst er det en del info, som man sjeldent bruker og ser på. Først printes host-name til maskinen du er på, og deretter tid og dato.

Ellers er det bare nok en terminal, veldig lik den vi hadde før vi skrev `tmux` i terminalen. Her kan vi skrive kommandoer akkurat som i sted, og få printet ut resultatene av disse kommandoene.

Hvis man vil ut fra tmux, er det så enkelt som å skrive `exit` og trykke enter.

```
$ exit
```

#### Detaching

Vindushåndtering er en av de store styrkene til tmux, som vi som sagt snart skal se på, men det å kunne attache/detache fra sesjoner er kanskje minst like viktig. Så, hva betyr det?

Så i stedet for å `exit` og avslutte prosessen/sesjonen, så kan vi detache fra den og den vil kjøre "som normalt" i bakgrunnen. Deretter kan vi attache igjen når vi er klar for mer arbeid/sjekke status på hva som skjer.

Så, gå inn i tmux igjen, og trykk deretter kommandoen `Ctrl+b d`. Altså først `ctrl+b`, slipp alt, og så `d`.

`ctrl+b` er tmux sin default prefiks kombinasjon. Når man trykker denne kombinasjonen forteller vi tmux "hei, neste kommando er til deg!". Altså vi gjør tmux klar for kommandoer, og ikke kommuniserer med terminalen vi ser. Etter at vi har trykket inn prefiksen, så er default tasten for å detache fra tmux `d`. Alt, eller i alle fall det meste, er konfigurerbart i tmux, så du kan fint bytte prefiksen til noe annet om du ønsker det.

```
$ tmux

# ctrl+b d

[detached (from session 0)]
```

Vi har altså nå detached fra tmux, og er tilbake igjen til utgangsterminalen vår. Men, tmux forteller oss at vi har detached og fra hvilken sesjon, så denne vil kjøre som normalt i bakgrunnen på maskinen din.

Så, når vi er klare for å koble oss på igjen, så kan vi bruke følgende kommando (har lagt ved forkortelsene under, da det er langt å skrive den fulle kommandoen):

```
$ tmux attach-session
$ tmux attach
$ tmux a
```

Alle disse vil gjøre det sammen - attache oss tilbake inn i sesjonen vi var koblet på tidligere.

#### ssh - det mest vanligste bruksområdet

Så hvorfor er det nyttig å koble på og av sesjoner? Det mest vanlige er ssh-tilkoblinger. Man kobler seg til en eller annen server, utfører noe arbeid, og kobler fra. Når man så vil koble til igjen, så ønsker man ofte at man fortsetter der man slapp sist, og ikke starter fra scratch hele tiden. Til dette er tmux genialt. I dette tilfellet vil man kjøre tmux på serveren, at man kobler seg til ved ssh først, og deretter `tmux attach`. Hvis forbindelsen så blir brudd eller noe skjer, så vil sesjonene og det man driver på med være lagret på serveren, så man kan enkelt koble til når forbindelsen er tilbake igjen.

Så dette er kanskje den vanligste måten å bruke tmux på. Koble seg til en server med ssh, starte tmux med 1 sesjon og 1 vindu, men at man har tryggheten og vet at hvis noe skjer med forbindelsen så kan man koble seg på igjen der man slapp.

#### detached tasks

Et annet vanlig bruksområdet er oppgaver som fins kan kjøres i bakgrunnen, eller tar lang tid. Hvis man kopierer store filer f.eks, så er det kjipt om noe skjer underveis så oppgaven stopper opp og man må starte på nytt. Eller f.eks. kjøring av applikasjoner i bakgrunnen. Start tmux-sesjon, fyr opp serveren med node eller gradle, og så detach. Da vil programmet fortsatt kjøre, men uten at du trenger å ha det spesifikke terminal-vinduet åpnet hele tiden.

#### Windows / vinduer

Så, vi har nå lært å koble til og fra (attach / detach), så la oss se nærmere på vindushåndteringen som ble nevnt tidligere. Tmux står for "terminal multiplexer", altså at 1 terminal later som at den er flere terminaler.

Okei, så åpne tmux igjen, og start et program i vinduet du har p.t. F.eks. vim (i use neovim btw).

```
$ tmux

$ nvim
```

Da vil det første, og per nå eneste, vinduet være "opptatt" med vim-editoren. Så får å gjøre noe annet i tillegg til vim kan vi opprette et nytt vindu, ved `ctrl+b c`. Altså først prefiksen, og deretter `c` (create window).

Dette vil gi oss to vinduer, som vist i statuslinjen nederst. Her ser vi vindu 0 som kjører vim, og vindu 1 som kjører zsh. Legg merke til at `*`-tegnet nå har flyttet seg til indeks 1 og det nye vinduet, mens vindu 0 som kjører vim har fått en `-` ved seg. Dette indikerere at dette er forrige vindu vi var hos (og som vi kanskje husker fra terminal-gjennomgangen så kunne vi kjøre `cd -` for å gå tilbake til forrige mappe. Linux og kommandoene er faktisk ganske konsekvente og nice når man blir vant til dem!).

Kult med to vinduer da! Men hvordan kommer vi oss frem og tilbake mellom disse? Flere muligheter faktisk.

`ctrl+b l` - `l` som i "last", eller forrige. Altså først prefiks og deretter l-bokstaven. Dette vil ta deg tilbake til forrige vindu.

`ctrl+b p` - `p` som i "previous". Dette vil følge indeksene, og ikke "previous" som i "forrige". Hvis man står på indeks 2 vil man gå til indeks 1, og så til indeks 0, og så hvis det ikke er noe mindre hoppe til den største indeksen igjen.

`ctrl+b n` - `n` som i "next", og da "next in line". Samme som for `p`, så vil `n` ta deg til neste vindu basert på indeksen din, og ikke nødvendigvis der du har tidligere (som `l` gjør).

`ctrl+b <window index>` - først prefiks, og deretter et tall som indikerer hvilken indeks man vil gå til. I tilfellet med to vindu blir det `ctrl+b 0` for å gå til det første, og `ctrl+b 1` for å gå til det andre.

Flere muligheter her altså - pick your poison. Det er ganske kjipt at man starter med indeks 0, som er heeelt til høyre på tastaturet, men dette er også noe man kan konfigurere så man f.eks. alltid starter på indeks 1 og deretter økende. Dette vil gjøre hoppingen mellom vindu en god del enklere.

Når vi så er fornøyde med vindu 2 og ha lest litt i tmux manualen, `man tmux`, så kan vi enkelt lukke et vindu med `exit`. Dette vil da ikke lukke sesjonen, men vinduet, siden det eksisterer flere vindu igjen i sesjonen. Men hvis vi så avslutter vim og skriver `exit` igjen, så vil også sesjonen avsluttes fordi det ikke er flere vinduer igjen.

#### scroll buffer

På innsiden av tmux kan man oppleve at en del terminal- og program-oppførsel ikke oppfører seg som forventet, eller normalt om du vil. F.eks. scrollbaren. Så hvis man gjør en kommando som gir deg mye data som resultat, og så du prøver å scrolle i vinduet med musa, så er det ikke sikkert at det vil fungere (uten å eventuelt konfigurere noe igjen). Dette kommer av at tmux er et eget program, som emulerer disse terminalene på innsiden, og da ikke fungerer som en vanlig terminal som man kanskje forventer. Men det er jo terminaler inne i en terminal vi snakker om her.

Mus er disabled ny default, som mange kanskje opplever som litt kjipt. Jeg har selv enabled den da jeg syns noe copy-paste er enklere p.t. med mus, men det blir litt smak og behag.

Anyway, tmux lager sin egen "scroll buffer" og lagrer historikk/status der, og ikke gjennom vanlig scrolling i en "vanlig terminal". Denne kan vi dog navigere oss i og se på tidligere historikk og data, så vi mister ikke sånn sett det vi har gjort før.

Så, for å navigere oss i scrollbufferen, så må vi gå inn i en spesiell modus kalt "copy mode" i tmux. Litt klønete kombinasjon for å gå inn dit, men by defalt er den `ctrl+b [`.

Når man går inn i denne modusen så skjer det to ting man kan se med øyet. For det første så får man litt informasjon oppe til høyre, `[0/198]`. Det første tallet sier hvilket linjenummer du er på, hvor nederst er tall 0. Det andre forteller deg hvor mange linjer totalt det er i dette tmux-vinduet. Det andre man ser er at det er kommer klamme-parenteser rundt vinduet man er på i statuslinjen nederst, `2:[zsh]*`.

For å navigere seg rundt i "copy mode" man kan bruke piltastene, eller page up/page down. I tillegg lar tmux deg bruke vim-kommandoer (egentlig less-style keybindings), som hjkl, som er ganske nice når man blir vant til det. `ctrl+d` for å gå nedover, eller `ctrl+u` for å navigere oppover. Osv. `g` for å gå til toppen, eller `G` for å gå helt ned.

Men, her kommer en av styrkene til tmux igjen. I stedet for å navigere oss frem og tilbake med piltaster osv, så kan vi søke etter informasjon i scrollbufferen. På samme måte som man gjør i vim egentlig. Trykk inn `?` eller `/` for å starte et søk, og deretter skriv inn teksten du vil søke etter. Effektiv og rask måte å søke på i terminalen. For å finne neste treff er det `n` eller `N` som gjelder. Just like in vim. I tillegg vil det stå antall treff øverst til høyre, hvor mange resultater fra søketreffet man fikk.

For å komme seg ut av "copy mode" trykker du `q`, for "quit". Eventuelt enter, som også får deg tilbake igjen til terminal-linjen igjen og klar for nye kommandoer.

Liten catch/heads up. Scrollbufferen vil fortsette å øke og lagre så mye som du vil at den skal lagre. Dette er igjen noe man kan konfigurere, men de fleste setter dette tallet veldig høyt (f.eks. 10.000 linjer), for å lagre mest mulig. Det tar ikke store plassen anyway, så hvorfor ikke lagre litt ekstra just in case.

Ehm, men denne modusen heter jo "copy mode" for en grunn, og det er jo fordi at man skal kunne kopiere tekst der. Så flytt cursoren til der du ønsker å starte kopieringen, deretter trykker du på `space`-tasten for å starte merkingen, og så merker du teksten du ønsker å kopiere. Når du er fornøyd, så trykker du `enter` (eller `ctrl+w`) for å kopiere market tekst inn i tmux sin clipboard, og så gå tilbake igjen til "terminal-modus".

For å bruke teksten man kopierte er den nå som sagt lagret i tmux-clipboard, og tilgjengelig via `ctrl+b ]`. Dette er også noe man konfigurerer for å samkjøre med resten av clipboardet på maskina, men dette er valgfritt. Selv har jeg satt opp det til at ting jeg kopierer i tmux kan pastes andre stedet gjennom `cmd+v`.

Det er også mulig å sette opp/utføre kommandoer som kopierer hele scrollbufferen ditt inn i f.eks. clipboard eller til en egen fil. Nice å vite om, brukes sjeldent (ennå).

#### Window panes

Tmux fungerer bra med flere vinduer, men hva om vi vil se både editoren og noe annet samtidig? Det er da panes kommer inn.

For å splitte vinduet vertikalt: `ctrl+b %`

For å splitte vinduet horisontal: `ctrl+b "`

Kanskje ikke så lett å huske dette, men igjen, hvis man vil ha noen andre kombinasjoner er dette noe man kan konfigurere i config-filen sin. `%`-tegnet ser kanskje ut som en slags vertikal splitt? `"` har jeg ingen god huskeregel for - man bare husker det etter en stund.

Hver "pane" er sin egen terminal, med sin egen scrollbuffer. Når man er fornøyd kan man exit'e shellet, og plassen blir automatisk tatt opp igjen av de andre gjenværende panes.

For å bytte mellom disse sub-vinduene, eller panes om du vil, så kan bruke kombinasjonen `ctrl+b <piltast>`.

Det er også mulig å ekspandere ett pane midlertidig til å oppta hele vinduet, da med `ctrl+b z` (z for "zoom"). Dette vil også indikeres nederst i statuslinjen at vi er i en spesiell zoom-modus, definert med "0:vim\*Z". For å komme tilbake igjen er det samme kombinasjon, `ctrl+b z`.

#### The basics of tmux

- Start/stop av tmux
- Attach/detach
- Windows, eller vinduer
- Scrollbuffer
- Panes, eller subvinduer

Bare ved å kunne disse tingene vil jeg si at tmux er en stor styrke å ha/bruke i verktøykassa si. Man kommer langt med, og burde start med, å lære seg disse tingene først, for så gå videre med mer avanserte greier.

Men, hva mer er det å kunne? Jo, konfigurere og sette det opp akkurat slik _du_ vil ha det.

#### Konfigurasjon

Tmux er veeeeldig konfigurerbar. Noe som kan være bra, eller dårlig, litt etter som øye som ser. Men, jeg vil påstå at det er en stor styrke å kunne tilpasse/konfigurere applikasjoner, programmer og verktøy slik at det passer inn i din hverdag og ditt mentale bildet. Gitt at man har den grunnleggende forståelsen på plass selvsagt så man ikke freaker helt ut om man plutselig ikke skulle ha alt fra eget oppsett.

Så, tmux-konfigurasjonen befinner seg i fila `~/.tmux.conf`. Eller, det starter i hvert fall der, og så kan man source/legge til flere filer derfra om man ønsker det.

Naviger deg derfor til hjem-mappa di (med `cd` bare), og start redigeringen/opprett fila derfra. `touch .tmux.conf`, eller `nvim .tmux.conf`.

##### Endre prefix

Det første folk liker å gjøre er å endre prefiksen. Jeg personlig har beholdt den, men jeg jobber jo på et litt spesielt tastatur og finner ikke kombinasjonen `ctrl+b`så kronglete å taste, men har forståelsen for at det ikke er optimalt på et vanlig tastatur. Så, for å endre prefiksen kan du legge inn følgende i `.tmux.conf`-fila:

```
# set - brukes for å sette/endre kommandoer. Dette er en forkortelse for set-option
# g - globalt, man vil at dette skal gjelde globalt (og ikke for spesifikke vinduer/panes). Dette er en forkortelse for --global
# C-s - ctrl+s. I slike konfigurasjonsfiler blir kommando-taster definert på følgende måter: C=ctrl, M=option, S=shift, A=command
set -g prefix C-s

# Siden vi har satt en ny prefiks kan vi fjerne den gamle defaulten
unbind C-b

# Til slutt vil vi legge til en måte så vi faktisk kan sende ctrl-s om vi ønsker, ved å trykke denne kombinasjonen to ganger
bind C-s send-prefix
```

Mange på internett endrer fra `ctrl+b` til `ctrl+a` (noen fra gammel vane fra screen-tiden, andre fordi man har fulgt en eller annen tmux-tutorial/-artikkel). Men, dette vet jeg ikke om jeg vil anbefale, fordi `ctrl+a` er jo som vi allerede har lært "gå til starten av linjen" i terminalen. Så da må du evt trykke `ctrl+a ctrl+a` hver eneste gang du vil gå til starten av linja.

Men etter at man har lagt til dette i configen sin vil `ctrl+b` fungere som `ctrl+b`, mens da `ctrl+s` vil være den nye prefiksen som gjør at tmux venter på neste kommando. At den går inn i en spesiell "venter på kommando-modus". Eller hvis man trykker `ctrl-s ctrl-s`, altså to ganger, så sender man da `ctrl-s` til terminalen som denne kombinasjonen og gjør da det `ctrl-s` ville ha gjort basert på hva som kjører.

##### Endre window index

Det at vinduene i tmux er 0-indeksert er kjipt og unødvendig. 0-tallet er jo laaangt til høyre på tastaturet, mens resten av tallene er til venstre (starter på 1). Så, for å forenkle navigasjonen mellom vinduer vil vi heller at tmux skal være 1-indeksert, altså første element starter på 1.

Bort fra:
0 1 2 3 ... 9

Og over til:
1 2 3 4 ... 9

Dette er ganske enkelt å få til, ved å legge inn følgende:

```
# Endre window index til å være 1-indeksert, slik at første vindu starter på indeks 1
set -g base-index 1
```

For å ta i bruk disse nye endringene må vi enten restarte tmux, eller vi kan reloade konfigurasjonen. Det holder ikke bare å legge til masse greier her. Tmux leser bare inn dette ved oppstart, eller da ved reload-kommandoen.

##### Escape time

Som en aktiv bruker av vim, er dette noe man raskt ønsker seg. Default-verdien for dette i tmux er 1 sekund. Altså at tmux venter 1 helt sekund før programmet sender escape videre til det underliggende programmet, noe som ikke vil fungere overhode hvis man bruker vim.

Grunnen til dette er at escape er det første tegnet i en ansi-escape-sequence. Og hva betyr det? Ansi escape sequence er en måte å sende spesielle kommandoer/instruksjoner til terminalen på. Noen ganger veldig spesielle. Som f.eks.:

- `Esc [D` - flytte cursor til venstre ved å trykke på venstre piltast
- `Esc [C` - flytte cursor til høyre ved å trykke på høyre piltast
- `Esc [1m` - bold tekst

Stort sett er ikke dette noe problem, da man sitter lokalt og tegnene flyttes raskt "over the wire". Men, hvis man sitter på en treg internettforbindelse, så vil det ta lengre tid for disse tegnene å bli overført, og da ønsker man kanskje å ha denne delayen for å kunne være sikker på at alle kombinasjoner osv man gjør skal bli prosessert riktig av tmux på den andre siden. Men som sagt, ikke når man sitter lokalt og alt går rimelig raskt.

I vim bruker man f.eks. escape til å komme seg ut av insert mode, og dette er noe man gjør ofte og at det skjer kjapt. For som regel er det noe annet man vil gjøre like etter at man har exit'et insert mode med escape, og er klar for å gjøre nye kommandoer/motions.

Så, for å endre dette og senke escape-tiden, legg inn følgende i configen:

```
# Senk escape time så man ikke trenger å vente et helt sekund på at tmux skal gå videre. Tiden blir definert i millisekunder.
set -g escape-time 1
```

##### Endre/bytte vindu med vim-keybinds

Etter å ha brukt og blitt vant til vim-keybinds, så ønsker man gjerne mye herfra andre steder på maskinen sin. Feks i tmux, for å bytte mellom panes. Det er langt å flytte hånda si ned til piltastene, bort fra home-row, så la oss heller endre denne mappingen.

```
# Bruk vim-keybinds h,j,k,l for å bytte mellom panes
# -L: venstre, L for Left
# -D: ned, D for Down
# -U: opp, U for Up
# -R: høyre, R for Right
bind h select-pane -L
bind j select-pane -D
bind k select-pane -U
bind l select-pane -R
```

Alle keybinds så langt er lagt til slik at vi alltid må trykke prefiksen først, og deretter tasten/tastekombinasjonen etterpå. Men, tmux lar oss også definere keybinds som vil fungere uten bruk av prefiks først, noe som vil spare oss for tid og tastetrykk.

Så, vi kan også legge til kombinasjoner som vi kan trykke direkte uten å gå via prefiksen, for å endre/bytte mellom ulike panes (noe man ofte gjør):

```

# Bruk ctrl-h, ctrl-j, ctrl-k, ctrl-l for å bytte mellom panes
# -n: betyr "no prefix", altså at vi ikke trenger å taste prefiksen først men kan bruke disse direkte
bind -n C-h select-pane -L
bind -n C-j select-pane -D
bind -n C-k select-pane -U
bind -n C-l select-pane -R
```

##### Hurtigtast for å reloade configen

Det er tungvint å måtte restarte tmux hver gang man gjør en endring (etter hvert gjør man sjeldent endringer dog, men i starten og under testing er det kjekt å bare kunne reloade config uten restart).

For å reloade/restarte configen kan man bruke tmux sin innebygde source-kommando. I likhet med terminalen/shellet og andre steder, at man bruker `source .zshrc`.

Dette kan vi legge inn i configen som følger:

```
# Reloade config ved å trykke prefiks + r
bind r source ~/.tmux.conf
```

Så, tmux kommer ikke med noen default keybinding for å reloade, og siden vi heller ikke har lagt til en egen keybinding for det (enda), så kan vi støtte oss på tmux-modusen "command mode". Det er en egen modus man gå inn i for å rett og slett skrive kommandoer til tmux, og som da gjør tilsvarende man ber den om.

For å gå inn i command mode kan du trykke følgende kombinasjon: `ctrl+b :`

Da vil statuslinjen nederst endre seg til en slags kommando-linje-bar, klar for input.

Faktisk, alt vi har gjort og skrevet inn så langt i configen vår er faktiske tmux kommandoer. Det kan vi bevise/teste ved å teste en av disse, f.eks. ved å skrive følgende:

```
$ source ~/.tmux.conf
```

Trykk deretter enter, og vipps, så har configen vår blitt lastet inn og tatt i bruk i tmux.

##### Theme - gjør tmux _din_

Tmux sine standard-farger er, vel, kanskje ikke så attraktiv? Godt å vite at vi også kan konfigurere dette da til vår egen fargepalett, som virkelig gjør opplevelsen til din egen. Noen liker light mode, andre dark mode. Så choose your poison, og la oss konfigurere fargene.

Tmux lar deg konfigurere alt med statusbaren nederst. Både fargene og teksten, informasjonen du vil ha der.

Standardfargene kan vel diskuteres. Blå tekst på grønn bakgrunn? Garantert en utvikler, kanskje fargeblind utvikler, som har fått herje vilt her. Og teksten som vises nederst, spesielt nede til høyre. Her bruker vi mye plass på informasjon som vi egentlig allerede er klar over.

Vi kan først se på fargene. Vi kan sette bakgrunn- og forgrunnfargene ved følgende innstillinger:

```
# Sett bakgrunnsfargen til svart
set -g status-bg black

# Sett forgrunnsfargen (altså teksten) til hvit
set -g status-fg white
```

I tillegg kan vi definere hvor mye plass vi skal tillate til venstre og høyre side. Dette gjør vi på følgende måte:

```
# Sett lengden på venstre side til 20 characters
set -g status-left-length 20

# Sett lengden på høyre side til 20 characters
set -g status-right-length 20
```

Etter at vi har gjort dette kan vi reloade konfigurasjonen. Enten ved å skrive inn kommandoen `ctrl-b : --> source ~/.tmux.conf`, eller da ved shortcut'en vi la inn, `ctrl-b r`.

Man kan legge inn rimelig avanserte greier nederst i statuslinjen hvis man ønsker. Kjøre egendefinerte script som viser deg gjenværende batteritid på maskina osv. For min del blir det minst og simplest mulig, da jeg allerede har denne andre typen informasjon andre steder på maskinen.

##### Støtte for mus

Denne er kontroversiell. Mange mener at dette er ordenlig fy-fy. Selv har jeg ikke landet på en mening enda. Eller, jeg har kanskje det, ved at jeg har tillat bruk av mus i tmux. Mens andre er 100% keyboard only.

Uansett, du aktiverer støtte for mus i tmux ved:

```
# Støtte for mus-interaksjon
set -g mouse on
```

Denne er default off, så må aktiveres selv på denne måten.

#### Organisering av sesjoner og vinduer

Vi har jo allerede sett på hvordan vi kan attache til en allerede eksisterende og kjørende tmux-sesjon. Men hva hvis vi ønsker å opprette en ny sesjon, og ikke attache til eksisterende sesjoner?

Vel, vi har vel egentlig allerede lært det også. `tmux`. Det var det første vi gjorde. Dette vil opprette en ny sesjon.

```
$ tmux
```

Hvis vi gjør dette, så ser vi nede til venstre at vi nå er på sesjon nummer 1. Tidligere stod det 0 her, men nå står det 1. I tillegg ser vi at numereringen av vinduer er mye bedre, ved at det starter på 1 og ikke 0.

Prøv nå å detache.

```
ctrl-b d
```

Vi ser at terminalen printer ut `detached from (Session 1)`. Altså vi detached fra sesjon 1, som vi akkurat var innom. Hvis vi nå vil attache igjen, kjører vi:

```
$ tmux attach
```

Vi ser nå at vi er tilbake igjen i sesjon 1, altså den siste sesjonen vi var innom. Dette er defaulten til tmux, at hvis du ikke spesifiserer hvilken sesjon du vil attache til så får du den sist brukte sesjonen.

For å velge hvilken sesjon vi vil attache til, kan vi bruke `-t`-flagget samt navnet på sesjonen vi vil attache til.

```
$ tmux attach -t 0
```

Obs! Hvis vi gjør dette inne i en allerede kjørende tmux-sesjon klager tmux. Du kan skru av dette, og tillate det, men da mener jeg vi raskt er ute å sykler. Tmux inne i tmux? Hell no.

Så først detache fra eksisterende sesjon, og deretter kjør samme kommando.

```
ctrl-b d
$ tmux attach -t 0
```

Se der - vi er nå inne i den første sesjonen vi opprettet.

For å se alle kjørende sesjoner i tmux, kan du prøve følgende kommando:

```
$ tmux ls
```

Dette vil liste ut alle eksisterende og kjørende sesjoner. Som vi ser, så gjenbrukes mange av kommandoene og tegnene i terminalen. `ls` har vi jo allerede lært hva gjør, og da er det fint at samme kommando fungerer på samme måte også her. Dette er noe av det beste med linux. Gjenbruk av enkle konsepter, som man så kan sette sammen til komplekse greier.

Men for å gi oss selv litt mer informasjon og lettere håndtere alle disse sesjonene vi nå kommer til å opprette og la kjøre i bakgrunnen, la oss lære å navngi disse sesjonene mer fornuftig.

#### Navngivning av sesjoner

Det blir med tiden mange sesjoner, som kjører i parallell, og da er det fint å huske hvilken sesjon som gjør og kjører hva. Dette får vi til med å navngi de ulike sesjonene fornuftig.

Dette kan gjøres på to ulike måter. Enten eksplisitt med kommando, eller ved hurtigtast. La oss teste begge.

```
ctrl-b :
rename-session Hello
```

Eller, ved hurtigtasten:

```
ctrl-b $
```

Navngi sesjonen til noe fornuftig og beskrivende, og så blir det lettere å finne tilbake til den senere.

Se nederst på statuslinjen at det ikke står et tall lenger, men det står navnet vi ga sesjonen vår. Dette er veldig nyttig.

Hvis vi så prøver `tmux ls` for å liste alle sesjoner, så ser vi at det nye navnet også listes ut her.

Btw, `tmux ls` vil også vise deg hvilken sesjon du er attached til. Så hvis du da ikke definererer et navn er det denne sesjonen du vil koble til.

Vi kan også navngi sesjoner direkte når vi lager de. Dette gjør vi ved følgende kommando:

```
$ tmux new -s batman
```

Dette vil gi oss en ny sesjon ved navn "batman". Dette er nice, så vi slipper å først opprette en sesjon og deretter gi den et nytt navn. To fluer i en smekk.

Du kan vel også bruke `tmux new-session -s batman`, men det er mange bokstaver å skrive, så mye forkortes til de minste kommandoene.

#### Session-organisering

Fullt mulig å lage egne sesjoner, for egne oppgaver, hvis man vil ha det så spisset. F.eks. hvis du sitter i Jira eller andre oppgave-verktøy, og har en form for id pr oppgave, så kan du opprette egne tmux-sesjoner for hver av disse oppgavene.

Selv er ikke dette noe jeg bruker. Jeg har stort sett 1 sesjon pr git-repo, men til tider også for et git worktree. Worktree kan du også ha i egne vinduer innen en sesjon. Smak og behag.

Dette kan du igjen automatisere ved hjelp av enkle bash script. Selv er jeg ikke der helt enda, men syns tanken er god.

#### Navngi vinduer

I tillegg til å navngi sesjoner, kan du også navngi vinduer i tmux.

Vinduer navngis by default av programmet som kjører, med mindre noe annet er konfigurert/satt opp.

Start tmux, eller attach til en eksisterende sesjon, og opprett to vinduer. Kjør vim i det første, og ikke gjør noe i det andre.

Vi kan se nederst på statuslinjen at vi har to vinduer, ett som kjører vim og et annet som kjører zsh.

Men hva skjer om vi oppretter enda et nytt vindu? Da ser vi nederst at vi har vim, zsh og zsh. Ikke bare-bare å skille på de to siste, og huske hvilket som eventuelt gjør hva?

For å navngi vinduer kan vi bruke kommandoen `rename-window`, eller hurtigtasten `ctrl-b ,`. Altså disse to gjør det samme:

```
ctrl-b :
rename-window test

ctrl-b , test
```

Hvis man endrer navn eksplisitt, så vil navnet stå selv om man gjør ulike operasjoner i vinduet. Hvis man ikke gjør noe vil navnet endre ettersom hva man gjør. Men som sagt, endrer man og setter et eksplisitt navn så forblir det navnet der uansett hva som skjer i terminalen/vinduet.

#### Automatisering

Okei, da har vi basisen på plass. La oss se på noe litt morsommere - nemlig automatisering.

Så la oss bruke noe av det vi har lært i episoden om bash scripts, og lag noen enkle automatiseringscript for tmux.

Man har typiske forskjellige behov og flyter for hva det er man holder på med. Det man ofte gjør og trenger for frontend-utvikling er ikke nødvendigvis det samme som for backend-utvikling. Eller for å ta notater og skrive ned ting man vil huske. Mest sannsynlig ikke de samme behovene som for utvikling.

Og det er her automatisering kommer inn. Vi kan lage ulike script som vi kan kjøre, basert på hva vi trenger og hvilke behov vi har. Noen ting gjør vi sjeldent, og da trenger vi kanskje ikke egne script. Mens andre ting gjør vi ofte, kanskje daglig, og da kan det være nice med noen enkle script som setter opp miljøet/sesjonen/vinduene for deg.

En annen ting som er nice med automatisering, er at du slipper å huske alt. Og ikke minst, du slipper at det er noe du plutselig glemmer. Dette er det script er ekstremt gode på. De gjør det samme igjen, og igjen, og igjen, og blir aldri lei. De er også selvdokumenterende. Bare se i scriptet for å se hva som skjer, og eventuelt endre om noe ikke fungerte som forventet.

Alt i tmux er tilgjengelig gjennom kommandoer. Selv om vi har brukt noen hurtigtaster her og der, så kaller disse hurtigtastene tmux-kommandoer i bakgrunnen. F.eks. reload av config eller navngivning av vinduer/sesjoner.

Tmux har kommandoer for å opprette vinduer, opprette panes, endre navn, bytte mellom sesjoner, bytte mellom vinduer, kjøre terminal-kommandoer, sende key strokes, you name it.

Du kan også kjøre disse tmux-kommandoene fra hvor som helst. Du trenger ikke være i en gitt sesjon for å endre den. Du kan være hvor som helst. Eneste du må huske er å angi hvilken sesjon osv du vil treffe.

Så altså - du kan sende og konfigurere en hvilken som helst sesjon fra terminalen din. Dette åpner for en ny verden av muligheter.

La oss prøve. Vi kan opprette en ny sesjon, la oss kalle den superman, og ved oppstart detacher vi direkte.

```
$ tmux new -s superman -d
```

Vi er nå tilbake igjen i terminalen, og ikke attached til superman-sesjonen.

Hvis du nå kjører `tmux ls` kan du se at den ble opprettet, vi bare attachet ikke.

Okei, så la oss opprette et eget script som setter opp en sesjon med ulike vindu og program.

```
#!/bin/bash

if ! tmux has-session -t ironman; then
    tmux new -s ironman -d
    tmux new-window -t ironman:2
    tmux split-window -t ironman:2 -v
    tmux send-keys -t ironman:1 vim Enter
    tmux send-keys -t ironman:2.1 "echo \"Run your tests here\"" Enter
    tmux send-keys -t ironman:2.2 "export TEST_IRONMAN=1" Enter
    tmux new-window -t ironman:3 top
    tmux new-window -t ironman:4
fi
tmux attach -t ironman
```

Okei, så hva er det som skjer her. Først sjekker vi om det eksisterer en sesjon kalt ironman fra før. Hvis ja, ikke gjør alt dette men bare attach. Hvis nei, kjør resten av script.

Så først oppretter vi en sesjon kalt ironman. Deretter lager vi et nytt vindu, som vi så splitter i to (vertikalt). I det første vinduet kjører vi vim. I den første splitten, i det andre vinduet, printer vi ut en test-hjelpetekst, mens i den andre eksporterer vi en miljøvariabel.

Deretter oppretter vi et nytt vindu, hvor vi kjører top direkte.

Til slutt lager vi et tredje vindu som vi ikke gjør noe med. Og så attacher.

#### Andre automatiseringsoppsett

Du har andre programmer, eller plugins, som også kan tilby slike automatiseringer. F.eks. tmuxifier, eller sesh. Men, tenk over hvor mye og hva du vil automatisere. Slike små enkle script er ikke akkurat vanskelig å skrive selv. Og det er ofte noe du gjør én gang, og så glemmer litt av. Så jeg har valgt å ikke ha enda en avhengighet i verktøyskuffa mi, men heller bare lage script sjøl for det jeg trenger.

Men nice å se på slike automatiseringsbiblioteker. Se hva de gjør og hvordan de gjør det. For husk, its all bash scripts in the end. Mye av dette er også open source som gir deg tilgang til å se og lære av alt de gjør.

#### Aaaaaaand thats a wrap

Det var egentlig det. En superrask intro til tmux og alt den kan tilby.

Jeg liker at mye av greiene mine bare er der, og raskt tilgjengelig.

Det begynner å komme andre lignende greier direkte i terminalen. F.eks. cmux, som gjør mye av det tmux gjør bare direkte i terminalen. På en måte så er dette nice, da du slipper en terminal inne i en terminal, og alle utfordringene det eventuelt byr på. På en annen side syns jeg tmux og oppsettet fungerer bra nok. Og er tilgjengelig "overalt".

Jeg kommer nok til å fortsette med tmux en stund til, da det "sitter i fingrene". Men du skal ikke se bort i fra at det kommer noe annet og bedre en dag.

Uansett, så håper jeg konseptene osv fortsatt gir mening og er verdt å tenke over. Grunnforståelsen er uansett fin å ha, og kan overføres til andre oppgaver og flyter i hverdagen.

Annen ting som jeg ikke har prøvd så mye selv enda, men som jeg vet er mulig, er at andre kan koble til "dine" tmux-sesjoner. At du åpner sesjoner for andre, og at dere kan være der samtidig. Noen har kanskje prøvd noe lignende i intellij, at du kan koble til og følge en annen person mens de utvikler/viser noe. Det samme er mulig i tmux, men så langt har jeg ikke kommet enda.

Et annet triks er å bruke statuslinjen til mer enn bare vise sesjon og vinduer. F.eks. kan du ha grønn statuslinje for test-miljøet, og rød for prod. Da vil du enkelt kunne se om du må være ekstra forsiktig eller ikke.

Og til slutt, et lite partytriks, men du har også mulighet til å synkronisere panes i tmux. Altså at du sender samme tegn til flere panes, samtidig. Kommandoer for sette er:

```
ctrl-b :
set synchronize-panes on
```

Da kan du skriv det samme til flere panes. Vær veldig forsiktig med dette hvis du f.eks. søker i historikken din samtidig! Det er ikke sikkert at du får samme treff, og vil da potensielt kjøre forskjellige kommandoer i de ulike vinduene/panes.
