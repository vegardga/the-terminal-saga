# Episode IV - A New Terminal

#### Shell - hva er det?

Et "shell" er et program som tar kommandoene dine og forteller operativsystemet hva det skal gjøre med kommandoene. En slags mellommann mellom deg og kjernen av datamaskinen.

Men hvorfor kalles det et skjell? Vel, fordi "kernel" er selve kjernen i operativsystemet, og da blir liksom shellet skallet rundt denne kjernen. Det wrapper "the kernel", som du igjen kan bruke.

Når du skriver kommandoer, f.eks. `ls` eller `python main.py`, så finner shellet ut hva du mener, eksekverer kommandoen og gir deg resultatet.

Ulike shell tolker kommandoer forskjell. Dette er viktig. Det som fungerer i bash kan kanskje kræsje i sh, eller oppføre seg litt annerledes i zsh.

##### sh - the original

sh - "bourne shell".

Det originale UNIX shellet.

Kun det minimale av minimale. Ingen lister, ingen løkker, ingen moderne streng-håndtering. Men, veldig portabelt, og fungerer så og si overalt (Unix-systems).

Brukes ofte i init-scripts eller system-level-oppgaver.

##### bash - the bourne again shell

Mest brukte shellet på linux. Har lagt til mye av det som mangler i sh, som lister, løkker, kommando-historie og bedre syntaks.

Veldig bra for scripting og generell terminal-bruk. Kan kjøre i POSIX-modus (Portable Operating System Interface), og er aktivt vedlikeholdt av GNU.

##### zsh - Z shell

Moderne, brukervennlig shell. Har en del bygd-inn-funksjonalitet, som tab-completion, syntaks-highlighting og auto-suggestions.

Veldig fleksibelt og konfigurerbart. Blir ofte brukt sammen med f.eks. Oh-my-zsh.

Støtter alt bash gjør, men med en del ekstra.

Blir ofte favorisert der man trenger interaktivitet og brukerinput, mens bash er kongen av scripting og der det bare "skal fungere".

##### Andre varianter

ksh (Korn Shell): kombinerer sh og csh, og har mye scripting-funksjonalitet. Blir ofte brukt i enterprise og legacy unix-systemer.

csh (C shell): bruker C-språk-lignende syntaks og har innebygd jobb-kontroll. Minder populært da det mangler en del scripting-funksjonalitet.

fsh (friendly interactive shell): designet for å være lett og enkelt å komme i gang med. Smart autosuggestion og syntaks-highlighting. Fokuserer mer på vennlighet enn scripting-støtte.

##### Nyttige kommandoer rundt shellet

For å finne ut hvilket shell du bruker akkurat nå:

```
$ echo $0
```

Liste ut alle tilgjengelig shell på maskinen din:

```
$ cat /etc/shells
```

Viser deg default-stien til nåværende bruker:

```
$ echo $SHELL
```

Det er også mulig å bytte shell, om man ønsker det. Dette var kanskje noe man gjorde oftere før, da zsh ikke var blitt standard. Uansett greit å vite om.

```
$ chsh -s $(which zsh)
```

#### Gjør terminalen din

##### Klargjøre - lag backup av det du har i dag!

Det første vi skal gjøre er å ta backup av det du allerede har, da vi kommer til å tukle og herje en del med diverse konfig-filer underveis.

Så ta backup av `.zshrc`-fila på følgende måte (det vi egentlig gjør er å flytte den - mer om det senere):

```
$ mv ~/.zshrc{,.bak}
```

Tilde-symbolet forteller deg at du er i din egen "home"-mappe, `~`.

##### homebrew

Din pakkeautomat for terminalen. Lik npm for frontend, pip for python, etc. En slags App Store fra terminalen.

```
$ /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Dette lar deg enkelt laste ned og installere diverse programvare på mac'en din.

```
$ echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zshrc
$ eval "$(/opt/homebrew/bin/brew shellenv)"
```

Oppdater brew:

```
$ brew update
```

Oppdater og oppgrader pakkene/programmene du har lastet ned:

```
$ brew upgrade
```

Og for å installere programvare:

```
$ brew install cmatrix
$ cmatrix
```

Du kan selvfølgelig også liste ut pakker du allerede har installert:

```
$ brew list
```

Homebrew skiller stort sett mellom terminal-programvare og GUI-programvare med og uten `--cask`. Vet ikke om det alltid er slik, men en tommelfingerregel i alle fall.

Der brew legger alle sine programmer osv:

```
$ brew --prefix
```

Kan brukes i diverse greier, som `$(brew --prefix)/opt/fzf/install` f.eks.

##### Velg din terminal

Mange gode terminaler der ute. Har ikke prøvd alle disse, men hørt/lest mye bra om dem:

- Alacritty
- Kitty (litt usikker på denne)
- Ghostty
- WezTerm
- Warp

Har hatt og brukt Ghostty en god stund, og veldig fornøyd med den. Sporadiske oppdateringer. Lite fuzz og ting som ikke fungerer. Simpel konfigurasjon.

- Rask
- Feature-rich
- Cross-plattform
- Platform-native
- GPU-akselerasjon
- Bra fyr som står bak (Hashimoto, står bak HashiCorp blant annet)
- Fun fact - det er ikke Ghostty som egentlig er motivasjonen hans, men Ghostty-lib. At man vil lage et slags bibliotek/grunnmur som andre kan bruke for å lage egne terminaler

```
brew install --cask ghostty
```

Ghostty går for en "zero configuration philosophy". Det meste skal være bra som utgangspunkt, men du kan tilpasse alt hvis du vil. Mange som går i slike retninger for tiden, som f.eks. Omachy til Linux.

For å redigere og konfigurere, trykk `cmd+,`. Dette er en default for innstillinger i mange programmer, lite hot tip der.

For å reloade configurasjonen: `cmd+shift+,`

Se hjelp-menyen til ghostty:

```
ghostty --help
```

List ut fonter:

```
ghostty +list-fonts
```

Ghostty vil liste ut fonter du allerede har installert og tilgjengelig på maskinen. Gå til nerdfonts.com for å finne en du liker. Last ned og installer (åpne fontbok og dra over alle filene), og så sett opp i ghostty.
Finn en du liker, og legg til i konfigurasjonen som følger. Gjerne en "nerd font", som har støtte for ikoner og annen snacks.

Eventuelt kan du bruke homebrew for å installere fonter:

```
$ brew install --cask font-jetbrains-mono-nerd-font
```

Åpne fontbok og søk etter fonten din - den skal være listet der om du har installert den riktig.

Ligaturer og ikoner. Ligaturer er sånne "spesialtegn", hvor den setter sammen f.eks. == til en ekstra lang =.

```
font-family = ""
font-family = "My Favorite Font"
font-family = "JetBrains Mono"
font-size = 20
```

List ut themes:

```
ghostty +list-themes
```

Legg inn egen theme i config:

```
theme = "Catppuccin Frappe"
```

List ut keybinds:

```
ghostty +list-keybinds | fzf
ghostty +list-keybinds --default
```

Legg inn egne keybinds:

```
keybind = trigger=action
# keybind = ctrl+ö=action
keybind = ctrl+r=reload_config

keybind = ctrl+right=new_split:right
```

Vise nåværende config:

```
ghostty +show-config
ghostty +show-config --default | fzf
```

I tillegg, lite partytriks, men du har også en "terminal inspector" i ghostty. Slik du har i chrome.
Trykk `cmd+option+i`.

Og til slutt, for å vise litt av ytelsen til ghostty - spill doom!

```
$ doom
```

##### Oh-my-zsh

Ok, nok shit-shat, la oss gjøre terminalen unik og din egen. Mange gode verktøy der ute, som lettere gjøre denne jobben. F.eks:

- Oh-my-zsh
- Oh-my-posh
- Starship

Men la oss se på oh-my-zsh i dag, og så kan du heller bytte det med noe annet senere hvis du ønsker det.

oh-my-zsh er opensource, community driven, og har veldig mye rett ut av boksen. Etter hvert som man blir mer erfaren og vant til terminalen vil man sikkert bytte ut dette, men for nybegynnere (og meg selv) fungerer det fint. Det kommer med mange plugins og themes - så her er det bare å gå nuts! Morsom dokumentasjon har den også :)

Last ned og installer oh-my-zsh:

```
$ sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

Det dette gjør er basically å kjøre gjennom install.sh som du finner på github. Gjerne ta en titt her før du eventuelt kjører, for å være sikker på at ikke alle filene dine slettes f.eks. Men, dette er som sagt open source, og da skal det mer til at ekkel kode pushes og merges inn, så i dette tilfellet er det relativt trygt.

Kjør `echo $ZSH` for å se hvor alt rundt oh-my-zsh er installert.

La oss se på hvordan `.zshrc` ser ut nå.

```
$ nvim ~/.zshrc
```

Slett unna kommentarer og tomme linjer, og så ser du hvor lite som står igjen.

```
:g/^#/d
:g/^$/d
```

Oh-my-zsh legger opp til at du kan legge til plugins under plugins-variabelen. Her kan du go crazy, men la oss legge til noen "viktige" og ofte brukte.

###### zsh-autosuggestions

Gir deg forslag til å fullføre kommandoen du holder på å skrive inn. Auto-complete. Mulig å installere og sette opp dette manuelt, hvis du ikke vil ha oh-my-zsh, men denne kommer "gratis" gjennom dette.

```
$ brew install zsh-autosuggestions
```

Hvis man følger nøye med, så printer homebrew ut følgende beskjed til deg:

```
To activate the autosuggestions, add the following at the end of your .zshrc:

  source /opt/homebrew/share/zsh-autosuggestions/zsh-autosuggestions.zsh

You will also need to restart your terminal for this change to take effect.
```

Så det kan vi jo gjøre. Kopier og legg inn linjen i config-fila, og restart terminalen.

###### zsh-syntax-highlighting

Real-time syntaks-highlightning. Viser deg tilogmed om en kommando eksisterer (fargelegger med rød/grønn) mens du skriver.

Da har vi testet homebrew, og ser hvordan den fungerer. La oss prøve en annen variant også, og så kan dere selv velge hva dere vil gjøre fremover.

Søk opp `zsh-syntax-highlighting` i nettleseren, og gå til githuben for installasjonsinstruksjoner.

- https://github.com/zsh-users/zsh-syntax-highlighting

Finn installasjonsinstruksjoner for oh-my-zsh, og kjør kommandoen.

```
$ git clone https://github.com/zsh-users/zsh-syntax-highlighting.git ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting
```

Her ser vi at den legger til denne pluginen i oh-my-zsh/custom-mappen.

Samme som for homebrew så må dette også legges inn i `.zshrc`-fila.

```
$ vim .zshrc
--> Legg inn plugins=( [plugins...] zsh-syntax-highlighting)
```

Restart terminalen.

###### zsh-completions

Ekspanderer og legger til ytterligere auto-completions, fra populære verktøy og kommandoer.

Kan vurdere å droppe denne. Se an tiden.

###### powerlevel10k

Denne er opp til vurdering, men morsom å vise fram. Hvis du virkelig vil ha en unik terminal med egendefinert prompt, kan denne være kul.

Last ned og installer gjennom homebrew (går man på nettsiden ser man at den ikke vedlikeholdes lenger, så her kan man vurdere å bytte til noe annet senere):

```
$ brew install powerlevel10k
```

Restart terminalen og følg instruksjonene. Ingen fare om man velger "feil", da er det bare å starte på nytt igjen senere.

```
$ p10k configure
```

##### Innstillinger-utgangspunkt

Det er noen ekstra innstillinger vi kan legge til, som du selv velger om du vil beholde eller ikke. Jeg syns de er nice, men igjen, dette er din terminal.

Uansett, legg til følgende i `.zshrc`-fila.

```
HISTFILE="$HOME/.zsh_history"
HISTSIZE=10000000
SAVEHIST=10000000

setopt EXTENDED_HISTORY      # Write the history file in the ':start:elapsed;command' format.
setopt INC_APPEND_HISTORY    # Write to the history file immediately, not when the shell exits.
#setopt SHARE_HISTORY         # Share history between all sessions.
setopt HIST_IGNORE_DUPS      # Do not record an event that was just recorded again.
setopt HIST_IGNORE_ALL_DUPS  # Delete an old recorded event if a new event is a duplicate.
setopt HIST_IGNORE_SPACE     # Do not record an event starting with a space.
setopt HIST_SAVE_NO_DUPS     # Do not write a duplicate event to the history file.
setopt HIST_VERIFY           # Do not execute immediately upon history expansion.
setopt APPEND_HISTORY        # append to history file (Default)
setopt HIST_NO_STORE         # Don't store history commands
setopt HIST_REDUCE_BLANKS    # Remove superfluous blanks from each command line being added to the history.

HIST_STAMPS="yyyy-mm-dd"

# Endre key-bind for å godta forslag fra auto-suggestions
bindkey '^[[Z'      autosuggest-accept
```

##### fzf

Fuzzy finder. Brukes mye og av mange, så bare å få installert først som sist.

(Kan vurdere å bare hoppe over dette p.t. Heller se på det i episode II om CLIs).

```
$ brew install fzf
```

F.eks. bruke fzf for å bytte mappe gjennom `cd`:

```
$ cd $(find . -type d -maxdepth 2 | fzf)
```

#### Basic commands

Okei - basic kommandoer! La oss teste litt og lære oss hvordan vi navigerer oss rundt i terminalen.

##### `whoami` - hvem er jeg?

Først og fremst - hvem er jeg? Eller du?

```
$ whoami
```

Ikke så veldig spennede, men greit å vite om (og noe du kanskje får bruk for innimellom på f.eks. servere osv).

##### `echo` - printer teksten du skriver

`echo` viser teksten du gir den som argument.

```
$ echo Hello World
```

Kanskje ikke så nyttig direkte i terminallinja slik som dette, men vi kommer tilbake til denne kommandoen og når den er veldig nyttig. F.eks. i bash-scripts eller for å dytte spesifikk tekst inn i diverse filer.

##### `pwd` - Hvor er jeg?

Hvis du vil vite hvor du er, kan du bruke "print working directory"-kommandoen, `pwd`.

```
$ pwd
```

##### `ls` - list filer/mapper

`ls` - Lister opp alle filene i mappen du befinner deg. Se hvilke filer du har tilgjengelig.

Du kan også bruke denne kommandoen med spesifikk mappe som argument, altså for å se hvilke filer/mapper som befinner seg på skrivebordet:

```
$ ls
$ ls /Desktop
```

I tillegg tar `ls` imot argumenter/parametre/flagg, som utvider hva som listes ut. Hvis du vil se rekursivt hva som befinner seg i mappen du står i, men også alle undermapper, legg til `-r`-flagget. Kan fort bli rotete hvis det er mange filer og mapper, men du har muligheten til å lage et tre rekursivt.

```
$ ls -r
```

Det er stort sett slik alle kommandoer er bygget opp.

```
[command] [option/flags] [arguments]
```

Option/flags kan du også samkjøre, og har ofte korte og lange varianter.

```
$ grep --recursive "TODO" .

$ grep -r "TODO" .
```

Man kan også som nevnt samkjøre flere flagg samtidig, fremfor å splitte de. Altså dette gjør det samme.

```
$ ls -l -a /home
$ ls -la /home
```

##### `cd` - change directory

Hvis du vil bytte mappe, er det `cd` som gjelder. "Change directory". Denne kommandoen tar imot argument om hvor du vil reis henn. Som ellers i terminalen vil `.` referere til nåværende mappe/posisjon, mens `..` vil være et steg opp i treet. Altså hvis du vil ut og opp et hakk fra der du står nå.

```
# Nåværende mappe
$ cd .

# Opp ett nivå
$ cd ..

# Inn i en spesifikk mappe
$ cd /Users/vegard/dev

# Til hjem-mappen din
$ cd ~

# Tilbake til forrige mappe
$ cd -
```

Tilbake til forrige mappe er supernice! Og den fungerer faktisk også andre steder. Der er linux/unix gode, at de gjenbruker samme tankegang og kommandoer for flere av verktøyene. Ikke alltid, men ofte.

Gå inn i et git-prosjekt f.eks, og sjekk ut en branch. Du kan også der bruke `git checkout -` for å bytte mellom nåværende og forrige branch. Nice!

##### `history` - se tidligere historien

Ofte har vi skrevet kommandoer før, og disse vil vi gjerne ha tilgjengelig og kunne sjekke. For å se historien din kan du kjøre følgende:

```
$ history
```

Her kan du bla i historien med piltastene dine, og trykke enter om du finner en kommando du vil kjøre igjen.

Samme historie er også tilgjengelig hvis du trykker pil-opp direkte, og da navigerer med pil-opp og pil-ned.

Du kan også søke i historien - dette er veldig nyttig! Trykk `ctrl+r` for å søke i historien din.

Et annet lite "triks" du kan legge merke til er nummerene foran i historie-listen. Dette betyr at du også kan kjøre kommandoer med disse tallene. F.eks.:

```
$ !102
```

##### `touch` - Opprett filer

`touch` kan du bruke for å enkelt opprette filer, da uten innhold.

```
$ touch test.txt

$ touch my-app/file{1..10}.txt
```

##### `mkdir` - Opprett mapper

`mkdir` brukes for å opprette mapper (directories). Tenk på det som "make directories".

Igjen, som andre kommandoer, så tar også `mkdir` imot ulike flagg. Som f.eks. `-p` som også oppretter mapper "underveis", eller flere samtidig.

Opprette mapper med en kommando:

```
mkdir -p my-app/{src/components,assets,tests}
```

##### `rm` - Remove/slett

`rm` sletter permanent filer og mapper fra systemet. Bruk denne med omhu, og vær sikker på at den er skrevet riktig før du trykker enter.

Eksempel, som sletter alle filer som ender på `.txt` i mappen man befinner seg i når kommandoen blir utført.

```
$ rm *.txt
```

Ofte kan det være lurt å f.eks. kjøre `ls` først, for å sjekke at filene man vil slette listes ut. Deretter bytte ut `ls` med `rm`, som da sletter den samme listen med resultat.

`rm` har i likhet med `mkdir` et rekursiv-flagg (`-r`), for å rekursivt slette alt innhold i en mappe f.eks. Det har også et force-flagg (`-f`) - bruk dette med omhu!

Lærte nylig at det også fins `rmdir` for sletting av mapper, men denne har jeg aldri brukt. Stort sett gjør `rm -r` samme nytten.

Også her har man "info-flagget" `-v` for mer informasjon, eller `-i` for å bekrefte slettingen.

```
$ rm -i file.txt
remove file.txt? y
```

##### `cat` - "Concatenate", eller print alt innhold ut

`cat` kommandoen blir primært brukt til å vise innholdet i filer til standard output (som igjen ofte er terminalen). Et annen bruksscenario er å "concatenate", eller joine, flere filer sammen og så printe resultatet eller videresende resultatet til en fil.

```
$ cat ./file.txt
```

##### `less` - som `cat`, bare mer kontroll

Noen ganger kan `cat` bli litt uoversiktlig, da alt innholdet blir printet ut på skjermen alt samtidig.

Hvis man vil ha mer kontroll, og bla opp/ned i en fil f.eks, er `less` et perfekt verktøy. `less` viser deg innholdet i en fil, men ikke som en one-time-print.

```
$ less ./file.txt
```

Bruk `ctrl+d` og `ctrl+u` for å navigere opp og ned, eller `/` og deretter et søkeord. `n / N` for å gå til neste treff av søkeordet. `q` for å avslutte.

##### `head` og `tail` - print ut starten eller slutten av en fil

Noen ganger er man bare interessert i starten eller slutten av en fil, og da er `head` / `tail` perfekt.

```
$ head -20 ./file.txt
```

```
$ tail -5 ./file.txt
```

Et ofte scenario man er interessert i er f.eks. å følge en logg, men fortsette å printe ut tekst hvis det kommer inn flere loggmeldinger. Da er `tail` perfekt, kombinert med et følge-flagg.

```
$ tail -10 -f ./file.txt
```

`ctrl+c` for å avslutte.

##### `cp` - Kopiering

`cp` brukes for å kopiere filer/mapper.

```
cp [file-to-copy] [destination]
```

For å kopiere enkelt fil:

```
$ cp ./logs/2026-01/app.txt ./backup/logs/2026-01-app.txt
```

Kopiere mappe, med rekursivt (`-r`) alt innhold:

```
$ cp -r my-cool-project my-cool-project-BACKUP
```

Ta backup av fil - likt det vi gjorde tidligere i dag med `.zshrc`-fila (bare at vi nå kopierer, i stedet for å flytte):

```
$ cp fil.txt fil.txt.backup

$ cp fil.txt{,.backup}

$ cp fil.txt !#1.backup
```

Du kan også få tilbakemelding/info rundt kopieringen din, hvis du vil se hva som faktisk skjedde. Dette gjør du ved å bruke `-v`-flagget.

```
$ cp -v fil.txt fil.txt.backup
fil.txt -> fil.txt.backup
```

Eller, du kan også legge ved et bekreftelsesflagg (`-i`) hvis du ikke vet om stien til dit du kopierer eksisterer fra før av eller ikke. Altså hvis det allerede eksisterer en fil som du prøver å kopiere til, så vil du overskrive filen hvis du ikke har med dette flagget.

```
$ cp -i fil.txt fil.txt.backup2
overwrite fil.txt.backup2? (y/n [n]) n
not overwritten
```

##### `mv` - Flytt filer

Hvis man ønsker å flytte på filer/mapper, og ikke bare kopiere, kan man bruke `mv`-kommandoen.

```
mv [file-to-move] [destination]
```

For eksempel flytte/rename filen `file.txt` til `file-flyttet.txt`:

```
$ mv ./file.txt ./file-flyttet.txt
```

Her har man noen triks i ermet, som vi allerede har brukt. I starten flyttet vi `.zshrc`-fila til en backup, ved hjelp av denne:

```
$ mv ~/.zshrc{,bak}
```

Syntaksen er kanskje noe rar, men veldig nyttig. Spesielt ved lange filnavn, så man slipper å skrive det to ganger (og da eventuelt skrive det feil).

Som for `cp` har også `mv` flaggene `-i` og `-v`, for henholdsvis bekreftelse (hvis destinasjon allerede eksisterer fra før) og informasjon rundt flyttet.

```
$ mv -v ./file.txt ./file-flyttet.txt
file.txt -> file-flyttet.txt

$ mv -i ./file.txt ./file-flyttet.txt
overwrite file-flyttet.txt? (y/n [n]) n
not overwritten
```

##### `man` - hjelp når man trenger det

Noen ting sitter, andre kommandoer husker man ikke. Med mindre man har skrevet det en gang før og har det i historikken sin, så kan det ofte være fint å finne hjelp.

```
$ man ls
```

Jeg er ikke helt komfortabel selv enda, og merker at jeg ofte googler før jeg tyr til `man`. Men jeg prøver å bli bedre kjent med det og lære meg å bruke det.

`man` åpner manualen til verktøyen man fyller inn som argument, i `less`-modusen. Så hurtigtastene for å navigere seg rundt kommer av seg selv med litt trening.

##### `find` - find filer/mapper

`find` brukes for å finne filer/mapper basert på ulike betingelser, som name, type, størrelse, etc. Denne er ulik `ls` ved at den er default rekursivt, den filtrerer resultatene og man kan enkelt prosessere resultatene videre.

```
$ find . -type d
```

`.` her vil si "current directory".
`-type d` betyr "type directory".

##### `|` - Pipe

Pipe, `|`, brukes for å hekte ulike kommandoer sammen. Eller, "pipe" de sammen. At man sender output fra første kommando til den neste etter pipe-symbolet. Output fra venstre side blir input til det på høyre side. Dette muliggjør komplekse operasjoner, men samtidig holder det oversiktlig og "enkelt".

Send kommando-output (stdout) til andre kommandoer. Pipe, eller piping, sender altså resultatet fra den ene kommandoen videre til neste kommando, definert etter `|` symbolet.

```
$ echo Hello there | grep there
Hello there
```

Eller hvis man ønsker å filtrere en liste over filer:

```
$ ls -l | grep hello
```

Tenkte egentlig at vi skal se på diverse cli-verktøy i Episode II The Attach of the CLIs, men for å få fram poenget rundt pipe tar vi et raskt eksempel her.
`sed` er et typisk cli-verktøy som fungerer ypperlig i pipe'ing. Dette verktøyet brukes ofte for å erstatte/bytte ut tekst. Feks hvis vi vil se på verdien til `$PATH`, så kan vi gjøre det på følgende måte:

```
$ echo $PATH

$ echo $PATH | sed 's/:/\n/g'
```

I dette eksempelet bytter vi ut alle `:` med newline, slik at det blir lettere å lese. Så unix/linux-tankegangen er ikke så dum - hvert verktøy gjør en ting, men gjør denne tingen bra. Og så kan man selv komponere og sette samme verktøyene man har behov for.

Søke rekursivt etter filer. Enten via ls og rekursivt søk, eller bruk find-kommandoen. Find-kommandoen gir deg den fulle stien til der filene ligger, mens ls bare lister de opp uten så mye kontekst.

```
$ ls -R | grep "app.txt"
app.txt
app.txt
app.txt

$ find . -type f -name "app.txt"
./logs/2026-01/app.txt
./logs/2026-02/app.txt
./logs/2026-03/app.txt
```

Find-kommandoen kan også brukes med mer generelle søkekriterier. `*` blir ofte brukt som et "wildcard", som matcher 0-mange bokstaver/symboler der det brukes. Så, for å søke etter tekst-filer kan du bruke følgende:

```
$ find . -type f -name "*.txt"
./logs/2026-01/app.txt
./logs/2026-01/redis.txt
./logs/2026-02/app.txt
./logs/2026-03/app.txt
./logs/2026-03/db.txt
```

##### `find + cat` - Find og print ut innholdet i flere filer

Så, for å vise innholdet til flere filer samtidig kan vi kombinere `find` med `cat`. Eksempel, vi vil vise alt innhold fra `app.txt`-filene:

```
$ find . -type f -name "app.txt" | cat
```

Men, dette gir deg bare samme output som `find`. Altså at filene bare blir listet. Det er fordi det er denne listen vi sender videre til `cat`, som bare printer dette ut som tekst-strenger. Så, for å gi mer kontekst til `cat` om at dette er filer vi gjerne vil se innholdet i, kan vi bruke `xargs`:

```
$ find . -type f -name "app.txt" | xargs cat
```

`xargs` - tar input fra standard input (stdin) og gjør det om til argumenter for neste kommando. Dette fungerer ved at den leser input (ofte fra en pipe), deretter splitter input til argumenter, og så eksekverer neste kommando med disse argumentene.

Så i eksempelet over blir de tre filene som tre argumenter til `cat`, som da forstår at dette er filer som skal printes ut til konsollet. Dette er veldig kraftig, men med `cat` kan det fort bli uoversiktlig da det er mye som printes ut i terminalen.

##### `grep` - Søke med patterns

`grep` er et kraftig verktøy for å søke etter tekst-patterns, i filer eller stream av data.

grep - Global Regular Expression Print

`grep` er perfekt for å filtrerer terminal-kommandoer, spesielt etter f.eks. `cat`. Så la oss filtrere forrige eksempel, hvor vi printer ut alle loggmeldingene fra ulike filer, og se om vi kan kun printe error-meldinger:

```
$ find . -type f -name "app.txt" | xargs cat | grep "ERROR"
2025-01-02 13:12:00 ERROR Database connection
2025-01-02 13:13:00 ERROR Invalid user input
2025-01-02 13:14:00 ERROR Database connection
...
```

##### `sort` - sortering av output

Denne listen kan så sorteres, med `sort`-kommandoen. `sort` kan, som mange andre linux-kommandoer, ta imot ulike flagg, for å gi beskjed om hvordan man vil at kommandoen skal utføres. Så, for å sortere en annen kolonne enn default første, kan man legge til flagget `-kX`, hvor `X` er hvilken kolonne man vil sortere på. Kolonnene er definert ved hjelp av mellomrom, med mindre annet er definert.

```
$ find . -type f -name "app.txt" | xargs cat | grep "ERROR" | sort -k4
2025-01-02 13:12:00 ERROR Database connection
2025-01-02 13:14:00 ERROR Database connection
2025-01-02 13:13:00 ERROR Invalid user input
...
```

##### `uniq` - filtrer listen med kun unike treff

`uniq` er et filtreringsverktøy som fjerner duplikate innslag fra en fil eller piped input, og kun viser unike linjer by default. Den finner bare unike innslag hvis de ligger inntil hverandre, og brukes derfor ofte/bare etter en sort-kommando like før. At man først sorterer listen for å samle like resultater, og deretter fjerner duplikate innslag.

Så, for å fortsette med eksempelet over, kan vi fjerne duplikate feilmeldinger ved å bruke `uniq`, men med flagget `-f3`.

```
$ find . -type f -name "app.txt" | xargs cat | grep "ERROR" | sort -k4 | uniq -f3
2025-01-02 13:12:00 ERROR Database connection
2025-01-02 13:13:00 ERROR Invalid user input
...
```

Så, for å gjøre eksempelet komplett. Vi vil bare ha unike innslag av feilmeldinger, men sortert på timestamp for å henge med på flyten/rekkefølgen. Da vil følgende "chain" med kommandoer gjøre jobben:

```
$ find . -type f -name "app.txt" | xargs cat | grep "ERROR" | sort -k4 | uniq -f4 | sort
2025-01-02 13:12:00 ERROR Database connection
2025-01-02 13:13:00 ERROR Invalid user input
...
```

##### `>` - Output redirection

`>` - tar standard input fra kommandoen på venstre side og sender det som input til filen spesifisert på høyre side.

Så, forskjellen på `>` og `|` er "hvor" outputen sendes. `|` sender output videre til en annen kommando, mens `>` sender det videre til en fil.

Du kan bruke ulike symboler for å skrive eller "appende" til en fil. `>` vil skrive til en fil, mens `>>` til appende.

```
$ echo Hello world! > hello.txt
cat hello.txt

$ echo Good day! > hello.txt
cat hello.txt

$ echo Hello world append! >> hello.txt
cat hello.txt
```

Dette kan være svært nyttig, og viktig å vite forskjellen. At `>` skriver, og da overskriver, det som eventuelt eksisterer fra før av filen. Mens `>>` legger til på slutten. Logging og dynamisk oppretting av filer er dette mye brukt.

Du kan også mate funksjonen din ved å vri om på krokodillemunnen, altså:

```
$ cat < hello.txt
```

Her kan du legge til opptil 3 krokodillemunn, basert på hva du vil mate funksjonen din med (eksempel med word count):

- `<` - input fra tekstfil
- `<<` - input fra multilinje-tekst
- `<<<` - single strings of text

```
$ wc -w hello.txt
6 hello.txt

$ wc -w < hello.txt
6

$ hello.txt | wc -w
6
```

`EOF` er bare en nøkkel, som sier "ta all teksten mellom dette nøkkelordet, og helt til det samme nøkkelordet kommer på nytt". `EOF` er et vanlig slikt nøkkelord, som står for "End Of File".

```
$ cat << EOF
> I will
> write some
> text here
> EOF
I will
write some
text here
```

Mate en kommando med en tekst, som også inneholder mellomrom. Bruk da dobbel-fnutter eller enkelt-fnutter, og `<<<`.

```
$ wc -w <<< "Hello there wordcount!"
3
```

##### `find -exec` - Finne filer/mapper, men også gjøre noe med de

`find` har også muligheten til å ta imot flagget `-exec`, som betyr "ta resultatet og gjør følgende med det". Dette er noe man kan bruke fremfor `xargs` som vi så på tidligere.

`-exec` tillater å eksekvere en angitt ekstern kommando på hvert resultat som matcher i `find`-kommandoen. Det man skriv etter `-exec` har selvfølgelig et spesielt format, som man kan bruke for angi mer spesifikt hva man ønsker å gjøre.

`{}` - et symbolsk placeholder som blir erstattet med navnet/stien til hvert resultat fra `find`. Dette gjør at kommandoen man bruker kjøres for hvert enkelt resultat, og så blir `{}` erstattet med søkeresultatet.

I tillegg så krever `-exec` at man angir når kommandoen man vil utføre er ferdig. Dette angis med `;`, som forteller at kommandoen er ferdig. `;` blir ofte brukt som en "kommando-separator", at du kan utføre flere uavhengige kommandoer på samme linje etter hverandre. I `-exec`-tilfellet må dette symbolet "escapes", så kommandoen skjønner at det er "ferdig-symbolet". `\`, eller "escape symbolet", forteller systemet at neste symbol må tolkes som et faktisk symbol/bokstav, og ikke som som en funksjon/flagg/operator/kommando eller tilsvarende.

```
$ find . -type f -name "app.txt" -exec cp {} ./backup \;
```

Men, slik kommandoen er nå, så vil like filer med samme navn overskrives i `./backup`-mappen. Så for å løse dette, med identiske navn, har `-exec` et parameter kalt `rsync` som er veldig nyttig.

`rsync` brukes for effektiv kopiering og synkronisering av filer og mapper mellom source og destination.

```
$ find . -type f -name "app.txt" -exec rsync -R cp {} ./backup \;
```

Dette vil kopiere inn hele mappestrukturen fra resultatet fra `find`-kommandoen. Så i dette tilfellet vil man få mappen `logs`, med undermappene `2026-01`, `2026-02` og `2026-03`, og så tilsvarende filer i disse mappene igjen.

#### `sudo !!`

I terminalen, så vil `!!` referere til forrige kommando du kjørte. Så hvis du utfører en kommando, som gir deg tilbakemelding om at du må bruke sudo, så kan du gjøre følgende:

```
$ sudo !!
```

Da vil du kjøre forrige kommando, bare med sudo først.

F.eks, opprett følgende bash-script:

```
#!/bin/bash
echo "This script is running as user: $(whoami)"
```

Kjør scriptet, først som deg selv, og deretter som sudo.

```
$ chmod +x whoami.sh
$ ./whoami.sh
$ sudo !!
```

Eller, så kan du legge til noe på slutten hvis det var noe du glemte. Altså, etter å ha kjørt `ls -la`, og du gjør følgende:

```
!!x
```

Da vil dette "resolves" til `ls -lax`. Dette er noe jeg selv bruker sjeldent. Bruker som regel pil opp i stedet, og så legge til det man trenger. Men greit å vite at det går an.

En annen finuerlighet er at du kan bruke `!<kommando>`, som vil kjøre tilsvarende kommando bare med forrige rundes argumenter, hentet fra historien din. Altså, gjør du følgende:

```
$ !cd
```

Så vil terminalen lete gjennom historien din og kjøre `cd` med det den da finner i historien din som argumenter.

Det er også mulig å hente ut forrige argument du brukte, ved `!$`. OBS: dette refererer til det siste argumentet i forrige kjøring, så hvis forrige kommando inneholdt flere argumenter vil dette gi deg det siste. Så hvis du gjør følgende:

```
$ ls -la /Users/vegard/dev

$ cd !$
```

Her vil du første liste ut innholdet i denne mappen, og deretter bytte mappe dit gjennom `cd`. Flaggene du eventuelt benytter på forrige kommando regnes altså ikke som noe argument, men det er selve mappen som blir lagret som første argument. Dette vil selvfølgelig også fungere med andre tall om du har flere argumenter enn bare ett.

Det er også mulig å referere til nåværende argumenter du holder på med, altså på den linja du holder på å skrive. F.eks. hvis du har en lang sti du ikke vil skrive to ganger:

```
$ cp /Users/vegard/dev/work/domstolene/ !#:1
```

Hvis du så trykker på "tab"-tasten, så vil hele stien fra argument 1 fylles inn der du har skrevet `!#:1`. Brukes sjeldent, men igjen, nice å vite at det går an.

Dette trikset kan du også bruke hvis det er to påfølgende kommandoer som skal bruke samme argument. F.eks. først opprette en mappe, og deretter kopiere en sti inn i akkurat denne sammen mappen.

```
$ mkdir /Users/vegard/dev/personal/bash-scripts/test3

$ cp file.txt !:1
```

Dette vil kopiere filen `file.txt` inn i mappen som ble definert med den lange stien like over. Dette fungerer kun hvis du ikke gjør noe i mellomtiden. Altså `!:1` refererer bare til forrige kommando, så hvis du gjør noe annet i mellomtiden vil du miste denne muligheten. Her kan du også bruke `!$` som vil gi deg det siste argumentet. Så ved å bruke `!:<number>` kan du være mer spesifikk på hvilket argument du vil bruke, og ikke bare det siste som du får med `!$`.

Her har du også muligheten til gå helt bananas, noe man sjeldent/aldri gjør. Men si at du skrev feil, og byttet om på argumentene dine, så kan du kjøre det samme på nytt bare ved å bytte om plassen på dem.

```
$ !:0 !:2 !:1
```

Siste crazy triks, som ingen bruker, er at du kan erstatte noe du skrev feil i forrige runde med `^<typo>^<correct>`. Altså, du prøver deg på en kommando, men har noe feil en eller annen plass. Da kan du kjøre det samme men at du bytter ut det du skrev feil med noe annet.

```
$ mkdir /Users/vegard/dev/personal/vash-scripts/test3
mkdir: /Users/vegard/dev/personal/vash-scripts: No such file or directory

$ ^vash^bash
```

#### Default bash/terminal key bindings

`ctrl+c` - "avbryt" det du holder på med, og gi deg ny linje.

`ctrl+l` - fjern alt på skjermen. "clear screen". Du kan også skrive `clear` i terminalen, som vil gi samme resultat.

`ctrl+a` - hopp til begynnelsen av linjen.

`ctrl+e` - hopp til slutten av linjen.

`ctrl+w` - slett forrige ord, altså ordet like før cursor. Her kan du også bruke `alt+backspace`, noe jeg ofte bruker selv.

`ctrl+k` - sletter alt etter cursor.

`ctrl+u` - cut/delete alt på linjen, og lagre det i terminal-clipboardet.

`ctrl+y` - lim inn det du akkurat klippet bort.

`ctrl+q` - kutt ut det som står på linjen, skriv en annen kommando som du kjører, og så vil det du kuttet ut settes rett inn igjen.

`ctrl+_` - redo. Hvis du først bruker ctrl+w, for så angre deg, så kan du hente tilbake igjen det du kuttet ut ved ctrl+-.

`ctrl+d` - samme som å skrive exit i terminalen. Du lukker terminal-vinduet (gitt at du ikke har skrevet noe i prompten).

#### Alias

Aliases er enkle by design. Men, denne enkelheten er også dens største begrensning.

- Alias kan ikke ta imot argumenter
- Alias kan ikke inneholde logikk
- Alias er vanskelige å utvide

Så hvis man krever/vil ha noe mer avanserte greier er det bedre å bruke shell-funksjoner.

Alias-eksempel:

```
alias myip="curl ifconfig.me"
alias ..="cd .."
```

Shell-funksjon eksempel:

```
mkcd() {
  mkdir -p "$1" && cd "$1"
}
```

Hvis du er usikker og vil vite hva alias'en du har satt opp er og gjør, kan du bruke følgende kommando:

```
type <alias-kommando>

type ll
```

Du kan også legge til egne suffix-aliaser, altså det som du eventuelt vil legge til på slutte av egne kommandoer. Hvis det er noe du alltid gjør og skriver på slutten, så kan dette bli til egne suffix-aliaser.

```
alias -g NE="2>/dev/null"
alias -g JQ="| jq"
alias -g L="| less"
```

Eller, du kan også legge til aliaser som blir kjørt for ulike filtyper. F.eks. hvis du alltid vil gjøre noe med ulike filtyper, kan du definere hva som skal skje om du skriver filnavnet direkte i terminalen.

```
alias -s md="bat"
alias -s mov="open"
alias -s png="open"
alias -s txt="bat"
alias -s js="$EDITOR"
alias -s ts="$EDITOR"
alias -s yaml="bat -l yaml"
```

#### Process substitution

```
vim <(sort file1)
```

```
diff <(sort file1) <(sort file2)
```

```
diff file1 <(sed g/rabbit/dog/I file1)
```

Det som blir plassert mellom parentesene, `()`, blir ansett som en temp-fil. Man slipper da å lage egne backup/temp-filer før man skal teste noe. Dette gjør disse parentesene for deg.

Party-triks:

```
ls -l >(cat)
```

Forskjellen mellom pipe og dette, er at pipe ikke lager noen midlertidige fil(er), mens process substitution faktisk gjør det. Prøv disse to kommandoene, og følg med på om du har en fil eller ikke:

```
cat file1 file2 | vim

vim <(cat file1 file2)
```
