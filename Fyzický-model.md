# Diagram fyzického modelu


![](https://github.com/FIIT-DBS2020/project-horvath_drobny/blob/master/diagrams/physical.PNG)

## USER
Používateľ tejto aplikácie (policajt). Pomocou údajov z tejto tabuľky sa prihlasujú jednotliví používatelia do aplikácie.

## TEAM CHANGES
Relačná tabuľka medzi **USER** a **TEAM**. Okrem FK na mapovanie entít sa v každom zázname nachádza aj položka _status_, ktorá označuje to, či je daný vzťah aktívny. Napríklad ak je pri nejakej dvojici _userID_ a _teamID_ status s hodnotou _active_ tak vieme, že k tímu v tomto riadku je daný user aktuálne priradený. Pomocou rôznych statusov vieme taktiež odsledovať históriu členstva v tímoch, ale aj umožňovať zmenu jednotlivých tímov.

## TEAM
Tabuľka tímov ktorá obsahuje informácie ako počet členov a aktuálneho vodcu skupiny. Jednotlivé tímy majú priradené prípady na ktorých pracujú.

## CASE HISTORY
Relačná tabuľka medzi **TEAM** a **CASE**. Viacero tímov môže takto pracovať na jednom prípade a taktiež pomocou atribútu _isActive_ vieme určiť, či daný tím stále pracuje na danom prípade alebo nie. Takto vieme pomocou tejto tabuľky udržiavať aj históriu práce na prípadoch.

## CASE
Tabuľka prípadov, ktoré sa riešia v našom systéme. Obsahuje údaje o prípade a taktiež položku _CriminalGroup_, ktorá mapuje daný prípad a kriminálnu skupinu zodpovednú za tento prípad. Ak má prípad na svedomí jednotlivec, toto ID nasmeruje na špeciálnu skupinu s ID 0, vďaka ktorej bude systém vedieť, že kriminálnika má hľadať v tabuľke **CRIMINAL**, kde sa bude nachádzať položka obsahujúca ID daného prípadu.

## CRIMINAL GROUP
Tabuľka obsahujúca zoznam gangov a iných kriminálnych skupín. Obsahuje odkaz na vodcu danej skupiny a iné užitočné informácie.

## CRIMINAL
Tabuľka zločincov vystupujúcich v našom systéme. Obsahuje údaje o danej osobe, odkaz na prípad v ktorom figuruje a odkaz na **CRIMINAL GROUP** ktorej je členom. Ak nie je členom žiadnej **CRIMINAL GROUP**, táto položka odkazuje na skupinu s ID 0.

## VEHICLE
Tabuľka vozidiel, ktoré vystupujú v našom systéme. Obsauje odkaz na majiteľa a detaily samotného vozidla.

## VEHICLE HISTORY
Relačná tabuľka medzi **VEHICLE** a **CASE**. Jedno vozidlo takto môže vystupovať vo viacerých prípadoch a pomocou položky __isActive__ vieme povedať, či bolo toto vozidlo kradnuté viackrát alebo v ktorom prípade aktuálne figuruje.

## OWNER
Tabuľka poškodených osôb. Každý majiteľ môže vlastniť niekoľko áut, ktoré boli ukradnuté.


## SEX, RANK, CHANGE STATUS, CASE STATUS
Číselníky obsahujúce údaje používané inými tabuľkami. Je v nich iba jeden stĺpec, ktorý figuruje ako FK v tabuľkách, ktoré tieto hodnoty používajú.