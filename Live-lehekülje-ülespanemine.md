
Live lehekülje laeb serverisse üles GitHub'i action - Build and publish LIVE site (.github\workflows\stable.yml).

Github.com -> ACTIONS -> WORKFLOWS -> **Build and publish LIVE site**

Live action on kirjutatud selle järgi - https://github.com/SamKirkland/FTP-Deploy-Action
Live lehekülje release tehakse alati stable branch'ist (GitHub action'isse on see sisse kirjutatud ja teisiti ei saagi)


## Kuidas saada live'i


### Variant 1
Kui master branchi arenduses on live-i kõlbulik seis

1. Kui master branch'is on avaldamiskõlbulik site, siis: tee pull request masterist stable branch'i
> 1.1.1. Github Destop'is vali **Current Branch** -> **MASTER**-> **Pull??** -> **Stable**
> 1.1.2. Menüüst vali **Branch** -> **Update from master**

2. Mine GitHub'is projekti lehele (https://github.com/poff-bnff/tartuff), paremalt servast vali Releases - create a new release

3. * Tag version = järgmise versiooni nr (nt 0.0.1), 
         * **Target: Stable**
         * Release title = kirjuta oma versiooni pealkiri
         * Kui on pre- realease siis lisa alla linnuke (This is a pre-release) ette

4. vajuta publish nuppu

See käivitab GitHub action - Build and publish LIVE site ja stable's olev versioon laetakse serverisse.
Kui valid GitHub ülemisest menüüst ACTIONS, siis peaksid nägema käivitunud workflow'd (kollene ring- protsess käib, punane rist- midagi läks valesti, roheline linnuke- site on üleval)
Lahti klõpsates näed, mis parasjagu toimub


### Variant 2 
Kui live leheküljel on vaja teha väike parandus ilma kaasamata kogu master branchi hetkeseisu - HOTFIX

 samm 1. Tee vajalikule muudatusele uus hotfix branch - seal tee muudatused. Hotfix branchis - Pull request Hotfix'ist Stabel'isse. 
Kontrolli üle, et stable'is oleks olemas muudatus, mida tahad üles panna. 

edasi sama nagu eelmises variandis...

 samm 2. Mine GitHub'is projekti lehele (https://github.com/poff-bnff/tartuff), paremalt servast vali Releases - create a new release

 samm 3. * Tag version = järgmise versiooni nr (nt 0.0.1), 
         * **Target: Stable**
         * Release title = kirjuta oma versiooni pealkiri
         * Kui on pre- realease siis lisa alla linnuke (This is a pre-release) ette

 samm 4. vajuta publish nuppu

See käivitab GitHub action - Build and publish LIVE site ja stable's olev versioon laetakse serverisse
Kui valid GitHub ülemisest menüüst Action, siis peaksid nägema käivitunud workflow'd (kollene ring- protsess käib, punane rist- midagi läks valesti, roheline linnuke- site on üleval)
Lahti klõpsates näed, mis parasjagu toimub


