# Episode V - The Bash Scripts Back

Bash script. Hvorfor burde man kjenne til dette. Bruker overalt. Basic kunnskap kan gi stor gevinst. Automatisere kjedelige arbeidsoppgaver.

Skrive et eksempel-script, for å gå gjennom fire hovedtema/fundamentals:

- Variabler
- If-statements
- Case-statements
- Funksjoner

#### Intro til bash/shell scripting.

Bash - Bourne Again Shell

- Interactive shell - Enkle kommandoer og syntaks
- Scripting language / Shell-språk - språk for shell-scripting

#### Hvorfor lære bash?

- Mest brukte shell-språket (i hvert fall på linux)
- Kommer med linux og MacOS (bash v3.2, så en eldre variant. Zsh er default på Mac nå)
- Lettvekt og "alltid" tilgjengelig
- Ikke mutually exclusive - altså du kan fint bruke andre greier, som igjen kan støtte seg på enkle bash-script der det er nødvendig
- Du kommer langt med grunnleggende forståelse
  - Lage enkle (eller komplekse?) progammer/utils, uten å ha en drøss med avhengigheter
- Du bruker datamaskinen daglig, så hvorfor ikke forstå mer av hva som skjer "behind the scenes"?
- Mange av kommandoene er overførbare mellom programmer
  - F.eks. `cd -`, som tar deg til forrige mappe. Denne kommandoen fungerer også for git, for å ta deg tilbake til forrige branch `git co -`
- Shell-scripts er over alt - alle prosjekter har de, om man vil det eller ikke

- Det er over alt
- CI/CD pipelines
- Docker container entrypoint
- Kubernetes init containers
- Server-automasjonsscript
- Infrastruktur-oppsett

#### Hvorfor ikke lære bash?

- Mangler en del features, som f.eks. zsh har
- Ingen OOP - object oriented programming
- Fins andre programmeringsspråk, som f.eks. Ansible, som løser en del utfordringer som tidligere ble gjort gjennom Bash
- Enkel syntaks, men kanskje litt vrient å forstå (sammenligned med f.eks. Python)

#### Bare kort om et shell-script

Bare sånn kort om et shell-script før vi starter:

- Filen eksekveres fra venstre mot høyre
- Fra topp til bunn
- Linje for linje

Man bruker ofte følgende fremgangsmåte:

- Opprett fil med `.sh`-ending (eller ingen ending)
- Legg inn innholdet i fila, med instruksjoner til hvilket shell som skal kjøre det (shebang)
- Tillatt at scriptet kan kjøres ved `chmod u+x`
- Kjør scriptet
- "kan det kjøre det som en kommando i terminalen, så kan det også legges inn i et bash-script"

#### Ditt første bash-script!

Opprett en fil, og kall den `shell-test.sh`

Fyll filen med følgende:

```
echo "Hello World!"
```

Naviger deg inn i mappen der filen er plassert/opprettet, og verifiser dette med `ls` kommandoen.

Deretter kan du kjøre filen ved å bruke følgende kommando:

```
$ bash shell-test.sh
```

For å finne ut hvilket shell du er i, kan du bruke følgende kommando:

```
$ echo $SHELL
```

Må vi spesifisere at det er bash vi ønsker å kjøre, selv om fila ender på .sh? Jepp, for terminalen din (bash-shellet vet ikke egentlig hvilket shell-script som er tiltenkt i hvert enkelt tilfellet, så det lureste er å være på den sikre siden. Zsh er også et shell-språk f.eks. Eller fsh.

Men, det er andre måter vi kan være sikre på at det vi scripter skal kjøre som bash, og det er ved å legge inn en "she-bang!" på toppen av fila. Dette forteller shell-scriptet hvilken "interpreter" som skal brukes. `/bin/bash` er den fulle stien til der hvor dette ligger på maskina di.

```
#!/bin/bash

echo "Hello World!"
```

Så ved å gjøre dette sier vi altså "Use bash to run this file".

Eller, for å være mer på den sikre siden, kan man legge til følgende bash-sti på toppen:

```
#!/usr/bin/env bash

# Dette er en kommentar - disse starter med hash-tegnet

echo "Hello World!"
```

Ved å bruke denne stien vil maskinen lete flere plasser etter bash (lete gjennom system $PATH etter bash), hvis man er på en maskin som ikke har lagret bash på default-stien.

Etter at vi har lagt inn dette kan vi kjøre scriptet gjennom følgende kommando:

```
./shell-test.sh
```

Men, først må man gi beskjed og gi tilgang til at denne fila er såkalt "executable", altså at det er en fil som kan eksekveres og kjøres. Dette gjør man ved å endre tilgangene ved `chmod` kommandoen:

```
chmod u+x shell-test.sh
```

`+x` betyr kort fortalt excecutable, at den kan kjøres. `u` betyr at det bare er eieren/user av fila som får lov til å eksekvere den, og ingen andre (f.eks. grupper eller andre brukere).

Du kan se hvilke tilganger og rettigheter en gitt fil/mappe har ved å legge til `-l` flagget på `ls` kommandoen (long format):

```
$ ls -l
```

Opprett en ny fil, og endre rettigheter uten å bruke `u`. Hvis du så kjører `ls -l` så ser man tydelig forskjell på "bruker" og "alle", hvor `x` flagget er listet opp blant rettighetene.

Kort forklaring av hva alle disse greiene betyr:

```
-rw-r--r--
```

Dette kan deles inn i 4 deler. Det første tegnet, deretter 3+3+3.

```
(Type of file)(Owner)(Group)(Others)
```

"Type of file" - det første tegnet forteller hva slags type fil dette er. I linux/unix er alt filer, også mapper! Dette kan jeg ikke nok om, men mapper defineres med `d` og filer `-`. Det er det jeg trenger å vite. Mener å huske at symlinker defineres med `l`.

For hver av de 3+3+3, så er det altså tre tegn. Read-Write-Executable. Forkortes da selvfølgelig til `rwx`.

Dette betyr at man kan spesifisere tilgangsstyringen pr eier, pr gruppe og pr andre.

Noen har kanskje sett noe ala dette tidligere:

```
$ chmod 777 file.sh
```

Det er en forenkling, i stedet for å fylle inn de ulike read-write-executable-bit'ene. For hvis man ser på det med 2-tallssystemet, så blir ikke 777 så magisk lenger.

```
4: Read (r)
2: Write (w)
1: Execute (x)
```

777 betyr altså følgende:

```
7 (Owner): 4 (read) + 2 (write) + 1 (execute)
7 (Group): 4 (read) + 2 (write) + 1 (execute)
7 (Others): 4 (read) + 2 (write) + 1 (execute)
```

Eller, man kan gå helt bananas og gjøre dette med tegn og symboler:

```
$ chmod u+r-w,go+w-rx,o+w-rx file.sh

$ chmod u=x,go=w,o=w fil2.txt
```

En morsom greie, som du aldri får bruk for men som vi kan ta nå, er å teste dette på en mappe. La oss leke litt med rettigheter før vi går videre.

Opprett en mappe med en tekstfil inni.

```
$ mkdir secret
$ touch secret/{foo,bar,baz}
$ ls secret/
bar baz foo
```

Som forventet, tre filer inne i secret-mappa. Hva skjer om vi nå fjerner executable fra secret-mappen?

```
$ chmod -x secret/
$ ls -l
drw-r--r--

$ stat secret
```

Som vi ser, så har mappen nå `drw-r--r--`. Men hva betyr det? La oss gå inn i mappen med cd.

```
$ cd secret
Permission denied
```

Hm, rart? Kan vi lese inneholdet med ls?

```
$ ls secret
Permission denied
```

Ikke det heller. La oss gi mappen tilbake executable, men fjern les-tilgang.

```
$ chmod -r+x secret
$ ls -l
d-wx--x--x
```

Som vi ser, ikke les, men skriv og executable. Hva skjer nå, kan vi lese innholdet?

```
$ ls secret
Permission denied

$ cd secret
$ ls
Permission denied
```

Hm, vi kan altså ikke liste ut innholdet, men vi kan gå inn i mappen? Vi kan være i mappen, men ikke vise innholdet? Kan vi åpne mappen i finder?

```
$ open .
```

Nope, tydeligvis ikke. Hvordan ser egentlig dette ut, hvis vi går ut igjen og så åpner i finder.

```
$ cd ..
$ open .
```

Kan vi gjøre noe annet da? La oss gå inn i mappen og opprette noen filer, evt prøve å slette noe vi vet eksisterer.

```
$ cd secret
$ touch hello
$ rm foo
```

Jepp, det går!

Okei, nok weird-tilgangsgreier. La oss gå ut av dette kaninhullet og fortsette med bash-script!

##### Kommentarer

Som tidligere nevnt kan vi legge inn kommentarer ved hjelp av `#`-tegnet. For flerlinje-kommentarer kan vi gjøre følgende triks:

```
#!/bin/bash

: '
This is a multi-line comment
used to document large sections
of a script.
'
```

Dette er noe uvanlig, og man ser oftere noe ala dette:

```
#!/bin/bash

# -----------------------------------
# Script Name: deploy.sh
# Description: Deploys the application
# Author: DevOps Team
# -----------------------------------
```

#### Variabler

Du kan definere variabler ved å bare skrive de rett ut, etterfulgt av `=` og deretter verdien. OBS - uten mellomrom mellom variabelnavn og verdi. Altså:

```
$ FIRST_NAME="Vegard"
$ echo "Hello $FIRST_NAME"
```

Variabler definert på denne måten er bare tilgjengelig så lenge shellet er åpent. Lukker man det, evt åpner et nytt, så er den midlertidige verdien man skrev rett i terminalen borte.

Test ut dette ved å lage et nytt script, `hellothere.sh`.

```
#!/bin/bash

FIRST_NAME="Vegard"
LAST_NAME="Gamnes"

echo "Hello $FIRST_NAME $LAST_NAME"
```

Husk å gjør scriptet executable, og deretter kjør scriptet, `./hellothere.sh`.

Det er også mulig å definere kommandoer som blir satt til disse variablene. F.eks. putte dagens dato inn i en variabel.

```
#!/bin/bash

today=$(date)
echo "$today"
```

Bruken av variabler er selvfølgelig avhengig av kontekst, men hvis man bruker en verdi mer enn 1 gang, så er ofte variabler ønskelig.

```
#!/bin/bash

## Not good
cp /my/location/from /my/location/to

cp /my/location/from/here /my/location/to/there

## Better

FROM=/my/location/from
TO=/my/location/to

cp "$FROM" "$TO"

cp "$FROM/here" "$TO/there"
```

En god tommelfingerregel er å alltid bruke quotes rundt variabler. For hvis noen av variablene inneholder mellomrom, så vil hele greia tryne. Så alltid bruk "" rundt variabler.

```
# Bad — breaks if filename has a space
rm $filename

# Good
rm "$filename"

# Also good for multi-word strings
message="Hello World"
echo "$message"
```

#### Be om input fra brukeren

Vi kan også be brukeren om input underveis i scriptet. Opprett et nytt script, `interactive.sh`.

```
#!/bin/bash

echo "What is your first name?"
read FIRST_NAME

echo "What is your last name?"
read LAST_NAME

echo "Hello $FIRST_NAME $LAST_NAME"
```

#### Positional arguments / argumenter

"Positional arguments" er argumenter på spesifikke posisjoner. Bash-script kan ta imot input som argumenter ved spesifikke posisjoner, starter ved 1 (0 er reservert for shellet/kommandoen). Argumentene er adskilt med mellomrom/space. Dette er noe man kan tune, og f.eks. skille argumenter med newline, men vi starter med det enkle.

```
echo Hello There!
 0     1    2
```

Opprett et nytt script, `arg.sh`

```
#!/bin/bash

echo Hello $1 $2
```

Kjør scriptet, etter å ha gitt rettigheter:

```
$ ./arg.sh Vegard Gamnes
```

#### Test - innebygget test-kommando

Egen test-kommando som gir deg True/False.

```
$ [ hello = hello ]
$ echo $?
0

$ [ 1 = 0 ]
$ echo $?
1
```

Dette gir deg ingen output i terminalen. Rart? Du kan hente resultatet (exit code) fra forrige kjøring ved bruk av følgende:

`0` er et resultat som viser at det du gjorde sist gikk bra. 0 betyr success. Alle andre tall betyr at noe har gått galt.

Hvis man sammenligner tall, kan man benytte seg av en annen operator som sikrer at det man validerer/sjekker er tall (numerical). Denne vil kaste en feil om det ikke er gyldige felter/tall man sjekker.

```
$ [ 1 -eq 1 ]
$ echo $?
0

$ [ 1 -eq ABC ]
[: integer expression expected: ABC
```

Et utvalg av operatorene man kan bruke for å sammenligne tall:

```
#!/bin/bash

echo enter the first value
read a
echo enter the second value
read b

echo "a==b":$((a==b))          #Equals
echo "a!=b":$((a!=b))          #Not Equals
echo "a>b":$((a>b))            #Greater than
echo "a<b":$((a<b))            #Lesser than
echo "a>=b":$((a>=b))          #Greater than or Equal to
echo "a<=b":$((a<=b))          #Lesser than or Equal to
```

Man har også den innebygde kommandoen `test`, som er det samme som `[ ... ]` i bash. Altså. `test == [ ... ]`. `[` er et synonym for den innebygde `test` kommandoen, men hvor siste argument må være en `]`.

For å liste ut alt `test` kan gjøre, som vil være det samme som å bruke klamme-parenteser, kan du lese manualen:

```
$ man test

$ man [
```

Du kan se at det fins både `/bin/test` og `/bin/[` på maskinen din, ved følgende kommando:

```
$ type -a test
test is a shell builtin
test is /Users/vegard/.local/scripts/test
test is /bin/test
test is /Users/vegard/.local/scripts/test

$ type -a [
[ is a shell builtin
[ is '/bin/['
```

`[[ ... ]]` er spesifikt for bash. Det er ikke det samme som `test` eller enkelt-klammer `[ ... ]`, men noe bash i seg selv har bygd inn. Disse har en del ekstra og mer kraftig, men igjen, bash-spesifikt. F.eks. patterns.

#### Conditionals - If/else

Man kan bruke slike test-kommandoer videre, og da ofte gjennom conditionals/betingelser. Altså if / else.

Opprett et nytt script, kalt `if.sh`.

```
#!/bin/bash

# Tar inn en positional argument, og sjekker om det er likt enten admin eller help
# ${1,,} er et såkalt "parameter expansion", som gjør at vi ignorerer upper/lower cases når vi skal sammeligne med det andre ordet

if [ ${1,,} = admin ]; then
	echo "Oh, hello admin!"
elif [ ${1,,} = help ]; then
	echo "Just enter your username"
else
	echo "I dont know who you are."
fi
```

Prøv skriptet under både med enkelt- og dobbelt-klammer:

```
#!/bin/bash

f='test.jpg'
if [[ $f == *.jpg ]]; then
	echo "$f is a jpg file"
else
	echo "$f is not a jpg file"
fi
```

`*.jpg` vil ekspandere til alle jpg-filene i den mappa du står i. Så hvis du bare har 1 fil der, og den tilfeldigvis heter det samme, så vil dette gå bra! Men, er det mer enn 1 fil, så vil det feile (da `==` bare matcher mot 1 argument på begge sider, og ikke flere).

Så hvis du ikke vil ha patterns eller lignende er det nødvendig med fnutter rundt uttrykkene. Altså, hvis du vil bokstavelig matche `'*.jpg'` så trenger du fnutter rundt uttrykket.

```
#!/bin/bash

f='test.jpg'
if [[ $f == '*.jpg' ]]; then
	echo "$f is *.jpg"
else
	echo "$f is not LITERALLY *.jpg"

```

Det er flere gotchas med slike uttrykk. F.eks. tall. Hvordan sjekker man to ulike tall mot hverandre?

```
#!/bin/bash

a=9
b=10

if [ $b > $a ]; then
	echo "$b is greater than $a"
else
	echo "uh oh"
fi
```

For tall må/burde man alltid bruke de innebygde "flagg-operatorene", og ikke alligatormunn. Altså, bruk `-gt` i stedet for `>` for å sjekke om noe er større enn. Eller, så har du en annen innebygd bash-greie for du kan bruke `(( ... ))` i stedet for disse flaggene. Vær obs, dette er igjen bash-spesifikt, kalt "aritmetriske operasjoner".

```
#!/bin/bash

a=9
b=10

if ((b > a)); then
	echo "$b is greater than $a"
else
	echo "uh oh"
fi
```

Et annet eksempel som leser inn to tall fra brukeren, og deretter gjør en del ulike operasjoner:

```
#!/bin/bash

echo enter the first value
read num1
echo enter the second value
read num2

sum=$((num1+num2))           #Addition
sub=$((num1-num2))           #Subtraction
prod=$((num1*num2))          #Multiplication
div=$((num1/num2))           #Division
mod=$((num1%num2))           #Modulus

echo Add:$sum
echo Sub:$sub
echo Mul:$prod
echo Div:$div
echo Mod:$mod
```

Tekst-operatorer:

- `=`: Sjekker om to tekster er like
- `!=`: sjekker om to tekster er ulike
- `-z`: sjekker om teksten er null (tom)
- `-n`: sjekker om teksten ikke er null

Fil-operatorer:

- `-e`: sjekker om filen eller mappen eksisterer
- `-f`: sjekker om filen eksisterer og er en fil
- `-d`: sjekker om mappen eksisterer
- `-r`: sjekker om filen er lesbar
- `-w`: sjekker om filen er skrivbar
- `-x`: sjekker om filen er eksekverbar
- `-s`: sjekker om filen ikke er tom (size > 0)

#### Case statements

Det kan bli tungvint og vanskelig å lese om det er mange if/else-statements. En `case` gjør dette mer lettlest.

```
#!/bin/bash

case ${1,,} in
	admin | vegard)
		echo "Hello admin"
		;;
	help)
		echo "Just enter your username"
		;;
	*)
		echo "I dont know who you are"
esac
```

#### Arrays - lister

Du kan enkelt lage lister/arrays, ved å assigne en liste til en variabel. Start med en åpen parentes, etterfulgt av verdier splittet med mellomrom, før man til slutt lukker listen med slutt-parentes.

```
$ MY_LIST=(one two three four five)
$ echo $MY_LIST
one

$ echo ${MY_LIST[@]}
one two three four five

$ echo ${MY_LIST[1]}
two

$ for item in ${MY_LIST[@]}; do echo -n $item | wc -c; done
3
3
5
4
4
```

Dette kan være litt rart og underlig i starten. Men, det er viktig å være klar over, ellers vil scriptene man lager oppføre seg uforventet. Bash er også 0-indeksert, at første element i listen starter på indeks 0.

`echo -n` vil fjerne newline-tegnet, som ellers blir telt med i word-count kommandoen.

#### Funksjoner

Unngå duplikat kode, eller innkapsle kode som forenkler forståelsen av hva som skjer.

Lag en ny fil, kalt `function.sh`. Funksjoner må være definert i fila før man kaller den senere i scriptet.

```
#!/bin/bash

showuptime(){
	up=$(uptime -p | cut -c4-)
	since=$(uptime -s)
	cat << EOF
-----
This machine has been up for ${up}
It has been running since ${since}
-----
EOF
}

showuptime
```

Når man definerer variabler i et script/funksjoner, som er de by default tilgjengelig for å hele scriptet. Dette kan være greit, men enda en ting man burde være klar over. For å lage lokale variabler som kun er tilgjengelig for funksjonen kan man enkelt legge til `local` før variabelen.

```
#!/bin/bash

up="before"
since="function"
echo $up
echo $since

showuptime(){
	local up=$(uptime -p | cut -c4-)
	local since=$(uptime -s)
	cat << EOF
-----
This machine has been up for ${up}
It has been running since ${since}
-----
EOF
}

showuptime

echo $up
echo $since
```

#### Loops

Eksempel på en enkel løkke:

```
#!/bin/bash

for i in 1 2 3 4 5
do
  echo "Iteration $i"
done
--------------------
for((i=1;i<=5;i++))
do
  echo "Number $i"
done
```

#### Exit codes

Alle bash-script har en exit code. Kanskje ikke alltid like åpenbart, men du får alltid en exit-code i retur.

F.eks. echo, som ofte går bra:

```
$ echo "Hello world"
Hello world
```

Terminalen printer "Hello world", og echo har suksess. Men, du kan også hente ut exit-koden til sist kjørte kommando (`$?`):

```
$ echo $?
0
```

Som vi ser, sist kjørte kommando, altså echo, returnerte med exit code 0. 0 betyr suksess. Alt annet er en form for feil (eller ikke-suksess, sagt på en annen måte). Andre tall kan ha andre betydninger. Men kort fortalt, 0 suksess. Noe annet, feil.

Prøv å framprovoser en feilkode, f.eks. `cat` en fil som ikke eksisterer.

```
$ cat wrong-file.txt
cat: wrong-file.txt: No such file or directory

$ echo $?
1
```

Men hva kan man bruke dette til? F.eks, hva skjer om vi "chainer" kommandoer etter hverandre.

```
$ echo "foo"; echo "bar"
foo
bar

$ cat wrong-file.txt; echo "bar"
cat: wrong-file.txt: No such file or directory
bar

$ echo $?
0
```

Så hvis vi bruker `;` for å skille mellom kommandoer, så vil alle kjøre, uavhengig om de går bra eller ikke. Dette er en viktig detalj. For hva skjer om vi bytter ut `;` med `&&`?

```
$ cat wrong-file.txt && echo "bar"
cat: wrong-file.txt: No such file or directory

$ echo $?
1
```

Den første kommandoen feilet, og da vil ikke påfølgende kommando kjøre (gitt feil i første kommando).

Et annet triks man kan bruke er `||`, hvis man vil kjøre kommando 2 kun hvis første kommando feiler.

```
$ echo "foo" || echo "bar"
foo
```

Som vi ser printes det bare ut "foo", og ikke "bar", da første echo går fint og da kjører ikke det etter `||`.

I virkeligheten kan vi jo se for oss følgende scenario, at vi kjører en del tester, og bare pusher til github hvis alt går bra. F.eks.

```
$ ./tests.sh && git push
```

På denne måten, hvis testene ikke går bra og returnerer noe annet enn suksess, så vil ikke git push bli kjørt.

La oss fortsette på den tanken, og faktisk implementere en `tests.sh`-fil. Åpne med din favoritteditor, og skriv inn følgende.

```
$ vim tests.sh
```

Fyll inn følgende i fila:

```
#!/bin/bash

# Vi har ikke noe slikt akkurat her, så mocker det ut og bare later som for eksempelet sin skyld.

function unit_tests() {
  return 0
}

function integration_tests() {
  return 0
}

function e2e_test() {
  return 0
}

# Kjør tester
unit_tests
integration_tests
e2e_test
```

Gjør scriptet eksekverbar, og kjør scriptet. Som du ser, ingen ting skjer eller blir printet. Men hvis du sjekker exit-koden, så er den 0 (suksess).

```
$ chmod u+x tests.sh
$ ./tests.sh
$ echo $?
0
```

Okei, la oss legge til litt logging for å se hva som skjer.

```
#!/bin/bash

# Vi har ikke noe slikt akkurat her, så mocker det ut og bare later som for eksempelet sin skyld.

function unit_tests() {
  echo "running unit tests"
  return 0
}

function integration_tests() {
  echo "running integration tests"
  return 0
}

function e2e_test() {
  echo "running e2e tests"
  return 0
}

# Kjør tester
unit_tests
integration_tests
e2e_test
```

Kjør på nytt, og se at det blir logget.

```
$ ./tests.sh && echo "git push"
running unit tests
running integration tests
running e2e tests
git push
```

Okei, og til slutt, la oss late som enhetstestene feiler.

```
#!/bin/bash

# Vi har ikke noe slikt akkurat her, så mocker det ut og bare later som for eksempelet sin skyld.

function unit_tests() {
  echo "running unit tests"
  return 1
}

function integration_tests() {
  echo "running integration tests"
  return 0
}

function e2e_test() {
  echo "running e2e tests"
  return 0
}

# Kjør tester
unit_tests
integration_tests
e2e_test
```

Kjør, og se hva som skjer nå:

```
$ ./tests.sh && echo "git push"
running unit tests
running integration tests
running e2e tests
git push
```

Hm, er ikke dette litt rart? Testen feiler, men scriptet fortsetter. Her er det noe som ikke stemmer. Vi kan løse det ved å chaine kommandoene på slutten av fila.

```
#!/bin/bash

# Vi har ikke noe slikt akkurat her, så mocker det ut og bare later som for eksempelet sin skyld.

function unit_tests() {
  echo "running unit tests"
  return 1
}

function integration_tests() {
  echo "running integration tests"
  return 0
}

function e2e_test() {
  echo "running e2e tests"
  return 0
}

# Kjør tester
unit_tests && integration_tests && e2e_test
```

Lagre, og kjør. Da ser vi at det fungerer.

```
$ ./tests.sh && echo "git push"
running unit tests

$ echo $?
1
```

Men, det er en mer nice måte å gjøre dette på, ved å legge til `set -e` på starten. Det dette betyr er "feil hardt ved første feil".

```
#!/bin/bash

# Vi har ikke noe slikt akkurat her, så mocker det ut og bare later som for eksempelet sin skyld.

# Stopp med en gang ved feil
set -e

function unit_tests() {
  echo "running unit tests"
  return 1
}

function integration_tests() {
  echo "running integration tests"
  return 0
}

function e2e_test() {
  echo "running e2e tests"
  return 0
}

# Kjør tester
unit_tests
integration_tests
e2e_test
```

Lagre, kjør, og se samme resultat.

```
$ ./tests.sh && echo "git push"
running unit tests

$ echo $?
1
```

Som vi ser så har vi `-e`, men det betyr at vi også har `+e`. Dette kan vi bruke i script for å eventuelle ikke feile hardt der vi ikke ønsker der.

```
#!/bin/bash

# Vi har ikke noe slikt akkurat her, så mocker det ut og bare later som for eksempelet sin skyld.

# Stopp med en gang ved feil
set -e

function unit_tests() {
  echo "running unit tests"
  return 1
}

function integration_tests() {
  echo "running integration tests"
  return 0
}

function e2e_test() {
  echo "running e2e tests"
  return 1
}

# Kjør tester
set +e
unit_tests
set -e
integration_tests
e2e_test
```

Lagre, kjør, og se hva som skjer. unit-tests kjører, men feiler, men vi fortsetter som forventet. Integrasjonstestene kjører og går bra, men så feiler e2e-testene, og det bryr vi oss om, så vi feiler hardt. Dette medfører at git push ikke kjører.

```
$ ./tests.sh && echo "git push"
running unit tests
running integration tests
running e2e tests
```

Du kan også gjøre dette i pipe - med `set -o pipefail`.

Lag et nytt script, `exit.sh`.

```
#!/bin/bash

showname(){
	echo hello $1
	if [ ${1,,} == admin ]; then
		return 0
	else
		return 1
	fi
}

showname $1

if [ $? = 1 ]; then
	echo "Someone unknown called this"
fi
```

#### Eksempel-script - system stats

Lag et lite script som printer/viser deg noen system-statistikker. F.eks. et lite script som sjekker diskplassen til hjem-mappen din, og forteller deg om det er mye eller lite plass igjen (over/under en viss terskel).

For å finne hvor mye diskplass du har, bruk følgende kommando:

```
$ df -h $HOME

Filesystem      Size    Used   Avail Capacity iused ifree %iused  Mounted on
/dev/disk3s5   926Gi   409Gi   496Gi    46%    4.1M  5.2G    0%   /System/Volumes/Data
```

`-h` er for å gjøre kommandoen "human readable".

Resultatet som printes viser deg mange tall, men vi er bare interessert i hvor mye plass som er igjen, altså kolonnen `Capacity 46%`, kolonne 5.

https://youtu.be/EUXD6xeEqRg?si=tKOfWgggEeqL7RKy

```
$ df -h $HOME | awk '/^\/dev/ {print $5}' | sed 's/%//'
```

#### Error codes

Lag en reusable-funksjon som du kan gjenbruke gjennom scriptet, hvis det deler av scriptet som kan tryne.

```
#!/bin/bash

# Function to handle errors
error_exit() {
    echo "❌ ERROR: $1" >&2
    exit 1
}

# Example commands
file="/tmp/data.txt"

# Check if file exists
[[ -f "$file" ]] || error_exit "File $file not found."

# Try copying the file
cp "$file" /backup/ || error_exit "Failed to copy $file to /backup/."

# Try moving the file
mv /backup/data.txt /final/ || error_exit "Failed to move file to /final/."

echo "✅ Script executed successfully!"
```

Eller, du kan bruke `trap` for å automatisk catche errors og trigge denne funksjonen.

```
#!/bin/bash

# Function for error messages
error_exit() {
    echo "❌ ERROR: Script failed at line $1." >&2
    exit 1
}

# Trap any error and call error_exit with the line number
trap 'error_exit $LINENO' ERR
set -e  # Stop script immediately if any command fails

# Example commands
echo "Running script..."
mkdir /data/testdir

cp /nonexistent/file.txt /data/testdir/   # This will cause an error

echo "This line will not be executed."
```

Dette vil gi følgende feilmelding i terminalen:

```
Running script...
❌ ERROR: Script failed at line 11.
```

Og hvorfor ikke legge til litt farger, for å synliggjøre feilmeldingene enda bedre:

```
RED='\033[0;31m'
NC='\033[0m' # No Color

error_exit() {
    echo -e "${RED}❌ ERROR:${NC} $1" >&2
    exit 1
}
```

#### Safety flags

```
#!/bin/bash

set -e # exit immediately if any command fails
set -u # treat unset variables as errors
set -o pipefail # catch failures inside pipes
```

Du kan også sjekke scriptet ditt for enkle feil, enten ved `bash -n` eller shellcheck.

```
# Check syntax without executing
$ bash -n myscript.sh
```

#### Kjør fra hvor som helst

Du har sikkert sett flere stedet at det er noen som bare kjører script, fra hvor som helst, og uten `.sh`-endingen. F.eks.

```
deploy
backup
cleanup
```

Dette får man til ved å ta nytten av `$PATH`, PATH-miljøvariabelen.

Prøv følgende:

```
$ echo $PATH

$ echo $PATH | sed 's/:/\n/g'
```

Hvis du legger inn et script i noen av disse mappene, så kan du kjøre scriptet fra hvor som helst. Du kan også legge til egne mapper som en del av path, og da kjøre script som befinner seg i denne mappen også.

Altså, du kan utvide PATH-variabelen på følgende måte:

```
$ mkdir $HOME/scripts
$ cd !$
$ export PATH=$PATH:$HOME/scripts
```

Da vil alt vi legger inn i scripts blir globalt tilgjengelig. For å gjøre dette permanent kan du legge inn denne eksport-linja i din `.zshrc`-konfigfil.

Så opprett et bash-script her, gjør det eksekverbar og kjør det fra hvor som helst!

```
$ vim deploy
--> fyll inn noe greier
$ chmod u+x deploy
$ deploy
```
