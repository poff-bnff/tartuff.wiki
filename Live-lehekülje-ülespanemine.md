
Live lehekülje laeb serverisse üles GitHub'i action - Build and publish LIVE site (.github\workflows\stable.yml).
Live action on kirjutatud selle järgi - https://github.com/SamKirkland/FTP-Deploy-Action
Live lehekülje release tehakse alati stable branch'ist (GitHub action'isse on see sisse kirjutatud ja teisiti ei saagi)

Kuidas saada live'i:
 samm 1. Kui master branch'is on avaldamiskõlbulik site, siis: tee pull request masterist stable branch'i
 samm 2. Mine GitHub'is projekti lehele (https://github.com/poff-bnff/tartuff), paremalt servast vali Releases - create a new realease
 samm 3. * Tag version = järgmise versiooni nr (nt 0.0.1), 
         * **Target: Stable**
         * Release title = kirjuta oma versiooni pealkiri
         * Kui on pre- realease siis lisa alla linnuke (This is a pre-release) ette
 samm 4. vajuta publish nuppu
See käivitab GitHub action - Build and publish LIVE site ja stable's olev versioon laetakse serverisse
Kui valid GitHub ülemisest menüüst Action, siis peaksid nägema käivitunud workflow'd (kollene ring- protsess käib, punane rist- midagi läks valesti, roheline linnuke- site on üleval)
Lahti klõpsates näed, mis parasjagu toimub



