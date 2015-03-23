
## Zápočtová úloha z předmětu KIV/ZSWI

# OBJEKTOVÝ NÁVRH APLIKACE
## 	pro datové úložiště osobní elektronické zdravotní dokumentace 


Út 5. 5. 15


Tým: Trained Monkeys

Členové:

Martin	Graubner	graubnerm@email.cz

Markéta	Wolfová	market.wolfova@gmail.com

Adam	Barák		light.fire@seznam.cz

Marek	Ľuptáčik	maraluptacik@gmail.com
 
# Obsah

1 ÚVOD	3

1.1 ÚČEL SYSTÉMU 3

1.2 SLOVNÍČEK DEFINIC, POJMŮ A ZKRATEK	3

2 KONTEXT A ARCHITEKTURA SYSTÉMU	3

2.1 KONTEXT SYSTÉMU	3

2.2 ARCHITEKTURA SYSTÉMU, PŘEHLED PODSYSTÉMŮ	3

2.3 ZVOLENÁ TECHNOLOGIE, PROGRAMOVACÍ JAZYK AD., DŮVODY	4

3 TYPY INFORMACÍ ZPRACOVÁVANÉ SYSTÉMEM	4

4 PODSYSTÉMY	5

4.1 KNIHOVNA PRO KONVERZI ARCHETYPŮ	5

4.1.1 Přehled tříd	5

4.1.2 Třída Loader	5

4.1.3 Třída DataParser	5

4.1.4 Třída Converter	6

4.2 KNIHOVNA PRO KOMUNIKACI S ELASTICSEARCH	6

4.2.1 Přehled tříd	6

4.2.2 Třída Elasticsearch	6

4.3 KLIENT – KOMUNIKACE S UŽIVATELEM	7

4.3.1 Přehled tříd	7

4.3.2 Třída ArchetypeManager	7

4.3.3 Třída DatabaseManager	7

5 PŘIŘAZENÍ TŘÍD/MODULŮ PROGRAMÁTORŮM	8

 
# 1. Úvod 

Tento dokument má popisovat návrh softwarového systému. Nejprve bude popsán kontext systému a jeho celková architektura. Poté následuje návrh jednotlivých podsystémů. Poslední oddíl dokumentu obsahuje přidělení jednotlivých částí programátorům.

Návrh systému slouží jako kostra pro implementaci a jako dokumentace pro jeho pozdější údržbu. 

## 1.1 Účel systému 
Námi vyvíjený systém bude prototypem úložiště elektronické zdravotní dokumentace. Cílem je vytvořit program, který na základě dodaného archetypuc) připraví databázi na přidání nových dat. Náš prototyp bude poté dále vyvíjen skupinou Neuroinformatics Research Group.

Celkovou vizí do budoucna je vytvoření funkčního systému elektronické zdravotní dokumentace, tedy jednotného úložiště, kam si uživatel-pacient bude moci ukládat svá naměřená data a poté je prohlížet, analyzovat či sdílet se svým lékařem.

## 1.2 Slovníček definic, pojmů a zkratek

a)	EHR (Electronic Health Record): elektronická zdravotní dokumentace

b)	JSON (JavaScript Object Notation): datový formát pro výměnu dat

c)	Archetypy: soubory ve formátu ADL, který zajišťují jednoznačný popis jednotlivých medicínských domén

# 2. Kontext a architektura systému

## 2.1 Kontext systému

Námi vyvíjený systém bude jen prototypem, na kterém bude dále pracovat tým Neuroinformatics Research Group, není tedy zamýšlen k využití dalšími uživateli.

## 2.2 Architektura systému, přehled podsystémů

Systém je rozdělen do tří částí. Prvním podsystémem je program, který zajistí načtení a konverzi archetypů, druhým pak klient pro komunikaci s databází ElasticSearch, který provede kontrolu archetypu a vytvoří indexy pro uložení dat. Tyto dvě části jsou na sobě nezávislé. Třetím podsystémem je klient zajišťující komunikaci s uživatelem pomocí konzole, který zároveň bude využívat předchozí dva podsystémy formou knihoven.
 
_Diagram tříd_

## 2.3 Zvolená technologie, programovací jazyk ad., důvody

Systém je vyvíjen v programovacím jazyce Java. Využívá archetypy standardu openEHRa) a pracuje s nerelační databází ElasticSearch. Všechny technologie byly zvoleny dle požadavku zadavatele.

# 3. Typy informací zpracovávané systémem

Vstupními soubory jsou archetypy standardu openEHR v textovém formátu ADL. S těmito soubory bude pracovat první podsystém, který daný soubor rozparsuje. Z dat, která z archetypu získá, doplněných o příkazy vytvoří soubor formátu JSONb) (tento formát je nutností pro komunikaci s databází ElasticSearch). Ten bude poté načten druhým podsystémem a budou podle něj vytvořeny indexy v databázi.

# 4. Podsystémy

## 4.1 Knihovna pro konverzi archetypů
 
### 4.1.1 Přehled tříd

o	Loader

o	DataParser

o	Converter

### 4.1.2 Třída Loader

Tato třída načte archetypy ze složky zadané uživatelem a poté je pomocí externí knihovny rozparsuje na objekty.

4.1.2.1 Metody

o	LoadFiles: načte archetypy ze zadané složky (název předán parametrem) a uloží je do array listu, který vrací.

o	ParseFiles: pomocí externí knihovny načte a rozparsuje soubory v array listu, který je předán parametrem. Výsledné pole rozparsovaných souborů vrací.

o	Main: spojuje jednotlivé metody.

### 4.1.3 Třída DataParser

Tato třída získá relevantní data z rozparsovaného souboru a uloží je v textovém formátu.

4.1.3.1 Metody

o	GetFileName: vrátí jméno daného archetypu.

o	GetFileID: vrátí ID daného archetypu.

o	GetFileDate: vrátí datum poslední změny daného archetypu.

o	GetObject: vrátí objekt na daném indexu.

o	GetAttributes: vrátí atributy daného objektu.

o	WriteDown: zapíše daný parametr do souboru.

### 4.1.4 Třída Converter

Tato třída k uloženým datům doplní příkazy pro vytvoření indexů v databázi a uloží výsledný soubor ve formátu JSON.

4.1.4.1 Metody

o	CompleteMessages: doplní příkazy do souboru.

o	ConvertMessages: uloží výsledné zprávy jako JSON soubor.

## 4.2 Knihovna pro komunikaci s ElasticSearch

### 4.2.1 Přehled tříd

o	Elasticsearch

### 4.2.2 Třída Elasticsearch

Tato třída zajišťuje veškerou komunikaci s databází ElasticSearch.

4.2.2.2 Metody

o	Load: čte JSON soubor, vypisuje jeho obsah na konzoli a ukládá název do proměné name.

o	CreateIndex: vytvoří index, pokud index neexistuje a vytvoří type.

o	Query: základní set dotazů pro komunikaci s databází.

o	ArchetypeControler: zkontroluje, zda zadaný archetyp existuje v databázi.

o	AddType: přidá type, který ještě není v databázi.

o	Main: spojuje jednotlivé metody.

## 4.3 Klient – komunikace s uživatelem

### 4.3.1 Přehled tříd

o	ArchetypeManager

o	DatabaseManager

4.3.2 Třída ArchetypeManager

Tato třída zajistí pomocí knihovny pro konverzi archetypů načtení a rozparsování souborů. Přitom bude zajišťovat komunikaci s uživatelem.

4.3.2.1 Metody

o	GetFilePath: zjistí od uživatele cestu ke složce s archetypy a vrátí ji.

o	ConvertFiles: pomocí výše uvedené knihovny vytvoří JSON soubor se zprávami pro databázi. Vrací číselnou hodnotu, která ukazuje, zda se převod povedl bez chyb.

### 4.3.3 Třída DatabaseManager

Tato třída zajistí pomocí knihovny pro komunikaci s databází vytvoření indexů pro nová data. Přitom bude zajišťovat komunikaci s uživatelem.

4.3.3.1 Metody

o	PrepareDatabase: pomocí výše uvedené knihovny připraví databázi na nová data. Vrací číselnou hodnotu, která ukazuje, zda se převod povedl bez chyb.

# 4. Přiřazení tříd/modulů programátorům

o	Knihovna pro konverzi archetypů
Implementace: Markét, Martin

o	Knihovna pro komunikaci s ElasticSearch
Implementace: Mára, Adam

o	Klient – komunikace s uživatelem
Implementace: Adam, Markét
