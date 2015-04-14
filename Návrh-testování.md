# Návrh testovaní
## pro Datové úložiště osobní elektronické zdravotní dokumentace
Náš tým je rozdělen na dva „podtýmy“, první (Markét a Martin) pracuje na programu Converter, který převádí archetypy na JSON zprávy a druhý (Mára a Adam) se stará o práci s databází ElasticSearch. Programy jsou testovány v průběhu vývoje. Na GitHub se nesmí „commitnout“ pokud obsahují „erorry“ a musí předtím projít revizí druhou osobou z „podtýmu“. Všechny revize jsou dostupné na GitHubu a aktuální funkční verze zároveň testované zadavatelem.

Converter je průběžně testován pomocí všech acrhetypů dostupných na stránkách OpenEHR. Výsledný output je zkontrolován a program je dle výsledků upraven. _[Markét, Martin]_

Klient komunikující s ElasticSearch je testován průběžně (zda se správně vytvoří indexy a jejich mapping) a nyní po dokončení bude testován pomocí vkládaných dat (správné ukládání dat, chybová hláška při vložení dat, které neodpovídají restrikcím) a následnými dotazy nad těmito daty. Testovací data budou náhodná (splňující restrikce i nesplňující). _[Mára, Adam]_

Komunikační klient s uživatelem bude testován v průběhu vývojáři (Adam, Markét) a následně testery. _[Martin, Mára]_
