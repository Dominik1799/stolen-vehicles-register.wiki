# Úvod
Dáta do databázy som vkladal prostreníctvom .csv súborov príkazom **COPY**. Tieto súbory som generoval prostredníctvom samostatného java projektu, ktorý je k dispozícií [tu.](https://github.com/Dominik1799/fakeDataGen)
V tomto projekte som používal knižnice java faker, openCSV a JSOUP. Niektoré dáta som čerpal z voľne dostupného generátoru mockaroo. Jednotlivé využitie knižníc a webov spolu s odkazom na zdroje sú uvedené nižšie v dokumente.
## [JavaFaker](https://github.com/DiUS/java-faker)
Väčšinu dát v databáze som generoval prostredníctvom tejto knižnice. Dáta ako mená, priezviská, dátumy narodenia a iné.

## [OpenCSV](http://opencsv.sourceforge.net/)
Knižnica na vytváranie csv súborov, ktoré som následne kopíroval do databázy. 

## [JSOUP](https://jsoup.org/)
Knižnica na parsovanie web stránok. V projekte vystupuje aj tabuľka kriminálnych skupín, a tieto údaje nie sú generovateľné cez java faker. Preto som pomocou JSOUP knižnice "zparsoval" obsah [zoznamu](https://en.wikipedia.org/wiki/List_of_criminal_enterprises,_gangs,_and_syndicates) kriminálnych skupín dostupného na wikipédií. Pomocou tohoto datasetu som do výsledných CSV súborov dával tieto údaje.

## [Mockaroo](https://mockaroo.com/) 
Web, ktorý som použil na generovanie údajov, ktoré tiež nie sú k dipozícií cez java faker. V tomto prípade sa jednalo o dataset národností, výrobcov áut a modely áut.
