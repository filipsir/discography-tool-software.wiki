# Nástroj pro verifikaci diskografických dat 
Vytvoření softwaru Nástroj pro verifikaci diskografických dat (Národní diskografická databáze - původní název schválený MK ČR) bylo podpořeno z programu MK ČR NAKI II v rámci realizace projektu „Nový fonograf: naslouchejme zvuku historie“ (DG18P02OVV032).

Softwarový nástroj umožňuje automatickou kontrolu kompletnosti diskografického záznamu a jeho online opravu.

## Funkcionalita - Kompletnost záznamu
Tato funkce softwaru je navržena tak, aby zkontrolovala kompletnost údajů v diskografickém záznamu pomocí naprogramované funkce getRecordDataFillPercentage. 
Tato speciální funkce na základě automatického dotazu softwaru vrací výsledek dotazu formou hodnoty v procentech. Tato hodnota udává, z kolika procent jsou metadatové pole diskografického záznam vyplněné. Kompletním záznamem se myslí vyplněná všechna pole v rámci samotného záznamu viz 2.1.1.1. Pole diskografického záznamu.
 
Příklad 1: pokud je záznam zcela vyplněný, funkce vrací hodnotu 100%. Pokud je záznam napůl vyplněný, funkce vrátí hodnotu 50%.

<img width="1250" alt="Snímek obrazovky 2023-01-22 v 21 42 04" src="https://user-images.githubusercontent.com/8732899/213939388-fc178d65-2520-40bf-bbd4-cd665e6aeed3.png">

Obr. 1. Ukázka diskografického záznamu

<img width="375" alt="Snímek obrazovky 2023-01-22 v 21 42 28" src="https://user-images.githubusercontent.com/8732899/213939389-a939c376-81f5-4bd0-bbd1-3dcfd50c4e8a.png">

Obr. 2. Detail funkčnosti softwaru - Kompletnost záznamu a Upravit záznam

Kompletnost záznamu se hodnotí na základě toho, jaká procentuální část z celkového množství metadatových polí u diskografického záznamu má vyplněna vstupní data. Skript PHP funkce přistoupí následně k načtení všech polí z daného záznamu, získá jejich počet, v rámci hodnotícího cyklu zjistí zda jsou pole prázdná či vyplněná (viz niže Pole diskografického záznamu). Výsledkem je hodnota např. 10 vyplněných polí z celku.
Následně je daný výsledek zpracován skrze výpočet do podoby procentuálního výsledku. Celý tento proces je opakován vždy při načtení detailu záznamu, díky tomu je zaručena aktuálnost tohoto údaje.


2.2.1.1. Pole diskografického záznamu
Jedná se základní seznam polí použitých v rámci jednoho diskografického záznamu obsahující jak popisná a technická metadata, tak případně i související soubory (obrazové či zvukové soubory). Níže vypsaný seznam polí vychází z doporučení pro diskografie mezinárodní asociace ARSC (Guidelines for Discographies in the ARSC Journal):
* Název záznamu
* Podtitul
* Žánr
* Matriční číslo
* Objednací číslo
* Label
* Reedice
* Typ nosiče
* Fyzické parametry
* Místo vydání
* Datum vydání
* Autor
* Hudba
* Dirigent
* Interpret
* Nástroje/hlasy
* Těleso
* Poznámka
* Audio soubor
* Obrázek etikety
* Vlastník nahrávky
* Dedikace

<img width="1057" alt="Snímek obrazovky 2023-01-05 v 14 31 04" src="https://user-images.githubusercontent.com/8732899/213939462-c335280f-81d5-45d9-813d-279e326c39f1.png">

Obr. 3. Detail diskografického záznamu v backend 

## Funkcionalita - Úprava záznamu
Návrh editace záznamů je řešen pomocí několika souvisejících modulů, kdy na počátku procesu se po kliknutí na tlačítko „upravit záznam“ zobrazí vyplněný diskografických záznam v podobě nového okna.
V tom jsou na začátku textové kolonky pro identifikaci osoby, v našem případě navrhovatele úprav – jméno navrhovatele a jeho e-mailovou adresu. Dále jsou zobrazena všechna pole diskografického záznamu a jejich hodnoty, které jsou již do databáze importovány.
Navrhovatel úpravy tak může jednoduše doplnit chybějící metadata či přímo změnit ta, která jsou již předvyplněná. Stejně tak může přidat obrazovou dokumentaci v podobě etikety gramofonové desky.


<img width="641" alt="Snímek obrazovky 2023-01-05 v 14 50 47" src="https://user-images.githubusercontent.com/8732899/213939542-e4d2f308-03bb-4029-8af1-7cb478d7ccaa.png">
<img width="641" alt="Snímek obrazovky 2023-01-05 v 14 50 55" src="https://user-images.githubusercontent.com/8732899/213939545-4b33ccd0-3802-4a7c-88ed-3a1ef94a5df6.png">

Obr. 4. Detail úpravy záznamu 

Po odeslání je správce webu notifikován e-mailem o návrhu úpravy, přičemž přímo v textu zprávy má k dispozici veškeré vyplněné údaje.
Kromě toho vyplněný požadavek na úpravu se propíše do databáze záznamů. Zde je ve stavu „koncept“, což zajišťuje dva důležité aspekty správy aplikace – tj. záznam není vidět veřejně a správce má možnost vyfiltrovat záznamy pro následnou práci.
Správce si tak vyfiltruje všechny koncepty a ty následně může v případě nevyhovujících nebo nežádoucích návrhů smazat. Pokud návrh vyžaduje dílčí úpravy, tak správce může jednotlivé záznamy klasickou cestou editovat a následně je zveřejnit.


