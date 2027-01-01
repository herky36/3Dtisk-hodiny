# Stažení originálních podkladů z MakerWorld

Úkol: SPEEDMASTER-20270101-04
Čas: 2027-01-01 09:53:29 UTC
Předchozí záznam: [připojení repozitáře](2027-01-01-speedmaster-github-sync.md).
Repozitář: https://github.com/herky36/3Dtisk-hodiny

## Výsledek a změna stavu
Uživatel oznámil přihlášení do MakerWorld a požádal o nový pokus o stažení. V přihlášené záložce modelu bylo aktivní tlačítko Download All. Událost stažení potvrdila ZIP v místní složce Downloads. Archiv byl zkopírován do projektových výstupů a rozbalen. Všechny tři požadované soubory jsou nyní místně dostupné, původní bajty zachovány. Dřívější blokace stažení tím skončila.

Zdroj: https://makerworld.com/en/models/543958#profileId-461703
Autor: Grant (@grantg). Stránka uvádí Standard Digital File License. Modelové soubory nejsou součástí tohoto dokumentačního commitu; níže uvedené cesty jsou pouze místní. Do veřejného repozitáře se ukládá záznam a odkaz na originál.

Místní složka: C:/Users/Dell/Documents/Codex/2027-01-01/n/outputs/source/

| Soubor v místní složce | Bajtů | SHA-256 |
| --- | ---: | --- |
| makerworld-543958-original.zip | 5886547 | 709ab2c619d81b1788a40076a9ee7dbd1e9d4e1389e9908989d1ef1b070462f8 |
| original/Bezel.3mf | 2876311 | c049b66cc83238afe7f8d7805f728e97718114c37be7250518b45ea53ce90e5d |
| original/Dial.3mf | 2359685 | f0e492699a55f440b68e6830e08f1591868b1eb3097c8a33b9151854d5038d7a |
| original/Hands.3mf | 857843 | 16170feea197a2596de0ee1093e1d2150c473df0018a374f096a416944090be0 |

## Skutečné kontroly
- Stažení: úspěšné, cesta vrácena událostí download; existence a velikost ZIP ověřeny na disku.
- Rozbalení ZIP: úspěšné, nalezeny všechny tři očekávané 3MF.
- ZIP CRC kontrola archivu i všech 3MF pomocí Python zipfile.testzip: 4/4 PASS.
- XML modelu v každém 3MF: nalezen jeden .model a úspěšně parsován pomocí ElementTree; 3/3 PASS.
- Výpočet SHA-256: úspěšný pro všechny čtyři soubory.
- Žádný nový neúspěch stažení v tomto pokusu. Výběr stránky nejprve narazil na dvě shodné záložky; vybrána přihlášená záložka 3.

Tyto kontroly ověřují přenos a čitelnost balíčků, nikoli tisknutelnost mesh nebo kompatibilitu rozměrů. Geometrie, slicing, barevné rozdělení a fyzické testy zatím neprováděny. Schéma nevzniklo. Tisk nebyl spuštěn.

## Další krok
Analyzovat geometrii a rozměry pro Prusa MK4S bez MMU a navrhnout samostatné díly nebo vhodné ruční výměny filamentu. Zachovat montážní rozhraní strojku a ověřit konkrétní strojek před finální přípravou.
