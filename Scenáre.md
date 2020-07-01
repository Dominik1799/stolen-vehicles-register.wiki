Jednotlivé požiadavky na projekt sú vysvetlené tu.

# Zobrazenie prehľadu všetkých záznamov
Výpis všetkých aktívnych prípadov, kriminálnikov alebo tímov.


### Zobrazenie všetkých kriminálnikov

V sekcii _criminals_ je k dispozícií tabuľka, v ktorej je na jednej stránke 16 záznamov. Po  kliknutí na tlačidlo _List all_ sa zobrazí prvých 16 záznamov. Používateľ sa pomocou tlačidiel next a back pohybuje po záznamoch.

**QUERY: SELECT * FROM criminal ORDER BY id LIMIT 16 OFFSET x**

Premenná x sa mení klikaním na tlačidlá next alebo back, vždy buď +16 alebo -16.
Jeden záznam obsahuje aj veľkosť kriminálnej skupiny, ktorý je obsiahnutý v inej tabuľke ako _criminal_ a získava sa jednoduchými query neuvedenými v tejto dokumentácií. Kriminálnikov môže filtrovať podľa mena, priezviska, národnosti alebo pohlavia. Samotné query na filtrovanie sa stavia dynamicky podľa toho, či používateľ vyplnil niektoré z políčok, ale v podstate sa iba na koniec query postupne pridávajú podmienky ako **WHERE firstname=meno AND lastname=priezvisko**.
![Screenshot zobrazenia všetkých kriminálnikov](https://github.com/FIIT-DBS2020/project-horvath_drobny/blob/master/diagrams/zobrazenie_zaznamov.png)

### Zobrazenie všetkých tímov (Realizované prostredníctvom ORM)

Ak sa chce používateľ pridať do niektorého z tímov, v sekcii __Teams__ sa po kliknutí na tlačidlo __Join team__ dostane na obrazovku výberu tímu. Tam si dokáže zobraziť všetky tímy buď na základe  filtrov ktoré vyplní, alebo bez nich. 

**QUERY: from Team**

Query je relizované pomocou HQL jazyku. Trieda __Team__ je namapovaná anotáciami na tabuľku __team__, a obsahuje aj mapovacie vzťahy na tabuľky __users__(leader tímu a zároveň všetci členovia tímu) a __case_history__(Skupina prípadov na ktorých daný tím aktuálne pracuje). Filter funguje podobne ako pri zobrazení všetkých kriminálnikov. Povodné querry sa generuje dynamicky na základe toho, čo používateľ zadá do filtrovacích políčok. 
![Screenshot zobrazenia všetkých tímov](https://github.com/FIIT-DBS2020/project-horvath_drobny/blob/master/diagrams/zobrazenie_timov.png)



# Zobrazenie konkrétneho záznamu
Detailné zobrazenie prípadu, kriminálnika, samotného používateľa a požívateľovho tímu.
### Zobrazenie detailov jedného používateľa po prihlásení do systému

Po prihlásení sa zobrazia detaily aktuálne prihláseného používateľa.

**QUERY: SELECT * FROM Users WHERE id=x**

Premenná x je zadané ID používateľa pri log-ine do systému.
![](https://github.com/FIIT-DBS2020/project-horvath_drobny/blob/master/diagrams/detail.png)

### Zobrazenie záznamu jedného kriminálnika
V časti __crimminals__ si po zakliknutí konkrétneho kriminálnika môže používateľ zobraziť jeho detail. 

**QUERY: SELECT groupname FROM criminalgroup WHERE id=?**

**QUERY: SELECT * FROM criminal WHERE criminalgroup=?**

Otáznik reprezentuje skupinu zvoleného kriminálnika. Na zobrazenie údajov o kriminálnikovi samotnom nepotrebujeme žiadne query, keďže jeho objekt je už v tabuľke. Avšakt v tomto detaile sa zobrazia aj jeho "kolegovia", ktorí vystupujú v tej istej kriminálnej skupine. Prostredníctvom tohoto zoznamu kolegov sa používateľ môže preklikávať na detaily iných kriminálnikov. Kolegovia sa získajú použitím upraveného filtra zo scény zobrazenia všetkých kriminálnikov.
![Screenshot zobrazenia detailu kriminálnika](https://github.com/FIIT-DBS2020/project-horvath_drobny/blob/master/diagrams/detail_kriminalnika.png)

### Zobrazenie detailu tímu (Realizované prostredníctvom ORM)
Ak je aktuálne prihlásený  používateľ členom nejakého tímu, detailný záznam o ňom sa zobrazí v časti __team__.
Trieda __Team__ je namapovaná anotáciami na tabuľku __team__, a obsahuje aj mapovacie vzťahy na tabuľky __users__(leader tímu a zároveň všetci členovia tímu) a __case_history__(Skupina prípadov na ktorých daný tím aktuálne pracuje). V detaile je uvedený vodca tímu, členovia tímu a prípady, ktoré má daný tím pridelený. Po zakliknutí jedného z prípadov sa zobrazí popis samotného prípadu.

Na vytvorenie detailu tímu som použil iba anotácie v triede __Team__ a v triede __Case__, cez ktoré som objekty a dôležité dáta namapoval tak, že údaje do detailu získam hibernate funkciou **get()**.
![](https://github.com/FIIT-DBS2020/project-horvath_drobny/blob/master/diagrams/detail_tim.png)

### Zobrazenie detailu prípadu (Realizovane prostredníctvom ORM)
Ak je nutne zobraziť detail vytvoreného pripadu, alebo akéhokoľvek iného, je to mozne cez obrazovku prehľadávania. Je v nej možne prehladovať prípady podla kľúčového slova, skupiny, ktorá je s ňou spojená, dôležitosti, alebo statusu daného prípadu. Zobrazenie je namapovane pomocou ORM triedou **Case** v ktorom sú uložene atribúty tabuľky s rovnakým názvom. 
  
![](https://github.com/FIIT-DBS2020/project-horvath_drobny/blob/master/diagrams/searchingCases.JPG)



# Vytvorenie nového záznamu
Registrácia nového používateľa, vytvorenie záznamu nového prípadu.

### Implementované: Registrácia nového používateľa
Na prvej obrazovke programu je možné vytvoriť nového používateľa v sekcii registrácia.

**QUERY: INSERT INTO users(firstname,lastname,birthdate,rank,sex) VALUES (?,?,?,?,?)**

Otázniky reprezentujú rôzne dáta, ktoré sa tam pridajú prostredníctvom preparedStatement v JDBC knižnici.
![](https://github.com/FIIT-DBS2020/project-horvath_drobny/blob/master/diagrams/loginScreen.png)


### Pridanie nového prípadu (Realizovane pomocou ORM)
Užívateľ môže vytvoriť novy prípad, v ktorom môže zadať jeho detaily. Po uvedení všetkých detailov, sa na základe mena kriminálnika zisti jeho id a tabuľka sa pridá medzi prípady. Trieda **Cases** je mapovane anotáciami na tabuľku **cases**. Jej obsahom sú atribúty danej tabuľky a objekty **CriminalGroup** a **Status**, obidve sú namapovane triedy na tabuľky s rovnakými menami.  

![](https://github.com/FIIT-DBS2020/project-horvath_drobny/blob/master/diagrams/addingCase.JPG) 

Po správnom vyplnení formulára sa vytvorí novy prípad.
![](https://github.com/FIIT-DBS2020/project-horvath_drobny/blob/master/diagrams/caseSuccessful.JPG) 



# Aktualizácia existujúceho záznamu
Zmena tímu pre používateľa, zmena údajov používateľa.
### Zmena údajov aktuálne prihláseného používateľa 

**QUERY: UPDATE Users SET firstname= '%s', lastname= '%s', birthdate= '%s' WHERE id= '%s'**

Placeholdery %s reprezentujú jednotlivé argumenty vstupujúce do query.
![](https://github.com/FIIT-DBS2020/project-horvath_drobny/blob/master/diagrams/zmena.png)

### Opustenie aktuálneho tímu používateľa
Používateľ môže v časti __team__ opustiť svoj tím.
**QUERIES**
**UPDATE team SET memberamount=memberamount-1 WHERE id=?**
**UPDATE team_changes SET status=3 WHERE userid=? AND teamid=?**

Obe query sa realizujú ako **transakcie**, a to tak, že na JDBC pripojení vypnem autocommit a príkazy commitnem až keď spustím oba updaty.
![](https://github.com/FIIT-DBS2020/project-horvath_drobny/blob/master/diagrams/leave_team.png)

### Pridanie používateľa do tímu.
Používateľ sa môže v časti __team__ pridať do tímu.

**QUERIES**
**UPDATE team SET memberamount=memberamount+1 WHERE id=?**
**INSERT INTO team_changes(id,userid,teamid,status) VALUES (nextval('team_changes_sequence'),?,?,?)**

Po pridaní do tímu sa obnoví aktuálna obrazovka a zobrazí sa detail aktuálneho tímu používateľa. Tieto queries sú taktiež realizované transakciami rovnakým spôsobom ako opustenie tímu.
![](https://github.com/FIIT-DBS2020/project-horvath_drobny/blob/master/diagrams/join_team.png)

# Vymazanie záznamu 
Odstránenie záznamu kriminálnika, ak bol obvinený neprávom. Ak používateľ príde o pracovnú pozíciu, jeho záznam bude vymazaný.
### Vymazanie jedného kriminálnika pri výpise všetkých kriminálnikov

**QUERY: DELETE FROM criminal WHERE id='%s'**
kde placeholder %s reprezentuje id kriminálnika, ktorého chceme vymazať.
![](https://github.com/FIIT-DBS2020/project-horvath_drobny/blob/master/diagrams/zmazanie.png)



# Scenáre, ktoré menia dáta musia byť realizované s použitím transakcií
pri zmene stavu prípadu je nutné spolu s ním zmeniť aj históriu prípadu.
Ak sa pripojí nový kriminálnik do skupiny kriminálnikov, je nutné zvýšiť ich počet a
jeho spojenie s danou skupinou.
Ak užívateľ mení tím, alebo ukončuje prípad je nutné zmeniť jeho kľúč, ako aj kľúč
nového tímu, do ktorého bude zapísaný




# Grafické rozhranie
Grafické rozhranie je implementované pomocou knižnice javaFX. Screenshot prvej obrazovky systému: 
![](https://github.com/FIIT-DBS2020/project-horvath_drobny/blob/master/diagrams/loginScreen.png)