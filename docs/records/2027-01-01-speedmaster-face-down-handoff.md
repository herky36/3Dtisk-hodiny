# Předání — Speedmaster, tisk lícem dolů v jedné barevné vrstvě

Úkol: SPEEDMASTER-20270101-05  
Čas záznamu: 2027-01-01 16:37:56 UTC  
Projekt: https://github.com/herky36/3Dtisk-hodiny  
Předchozí záznam: [stažení podkladů](2027-01-01-speedmaster-stazeni.md).

## Aktuální rozhodnutí uživatele — mají přednost před staršími návrhy

- Zachovat původní měřítko 100 % a velké díly vcelku. Dříve zvažované půlení ani zmenšení se NEPOUŽIJE.
- V práci je k dispozici Prusa CORE One L, bez MMU, ruční výměny filamentu. Tam budou velké díly. Dostupnost uvedl uživatel; tiskárna nebyla ovládána.
- Doma Prusa MK4S bez MMU: jen ručičky, bílá + fosforeskující. Tři malé ručičky bílé; tři velké bílé se svítícími vložkami.
- Bílé číslice/značky a fosforeskující indexy ciferníku mají být pouze v JEDNÉ první vrstvě. Pořadí první vrstvy: bílá → fosforeskující → černá; černá doplní pozadí ve stejné vrstvě a potom pokračuje přes barevné prvky v dalších vrstvách. Žádné lepení hodinových indexů nebo číslic.
- Uživatel tuto techniku již úspěšně používal. Jde o uživatelovu zkušenost, nikoli nový fyzický test tohoto modelu.
- Kritický kvalitativní požadavek: žádné bílé „chlupy“/vlákna mimo nápisy. Pokud je následně zakryje černá, mohou zůstat viditelné na líci u podložky.
- Uživatel chce navázat v jiném chatu. Nový chat nebyl automaticky založen.

## Dokončený rozbor originálů

Originální Bezel.3mf, Dial.3mf, Hands.3mf byly staženy a jejich původní kontrolní součty jsou v předchozím záznamu. Nezměněny.

| Soubor | Skutečná geometrie a navržené barvy | Z v originálu |
| --- | --- | --- |
| Dial.3mf | 286 těles: černé tělo ID 212, 273 bílých značek/nápisů, 12 obdélníkových hodinových indexů pro fosfor | tělo 0–22 mm, bílá 0–1 mm, indexy 0–2 mm; líc je Z=0 |
| Bezel.3mf | 144 těles: rám ID 23, černý pás ID 39, zbývajících 142 těles značky | rám −5 až +5 mm, černý pás −5 až −3 mm, značky −5 až −4 mm; líc je Z=−5 |
| Hands.3mf | bílé velké ručičky ID 1,4,8; bílé malé ID 3,6,9; svítící vložky ID 2,7,5 přiřazené k velkým 1,4,8 | velké tělo −1 až 0 mm; vložky −0,5 až −0,1 mm; malé 0–1 mm |

V původních 3MF není tabulka materiálů ani barevné přiřazení a nejsou tam slicerové tiskové profily. Tělesa jsou samostatně v resources, všechna mají v build identické transformace. Barevné přiřazení bylo určeno podle geometrie a vzhledu, nejde o přečtené původní filamentové nastavení.

Naměřený obal:
- luneta 249,965128 × 249,982563 × 10 mm;
- ciferník včetně montážních výstupků 234,697696 × 234,697698 × 22 mm.
- na plochu MK4S 250 × 210 mm se tyto celé díly nevejdou; CORE One L má 300 × 300 × 330 mm.
- ciferník a luneta se vedle sebe na 300 × 300 mm nevejdou. Každý proto tvoří vlastní úplnou tiskovou sestavu/úlohu; barevné části uvnitř jedné sestavy se nesmějí samostatně rozmisťovat.

Zdroje rozměrů tiskáren: [MK4S](https://www.prusa3d.com/en/product/original-prusa-mk4s-3d-printer/), [CORE One L](https://www.prusa3d.com/p/core-one-l/).
Originální model: https://makerworld.com/en/models/543958#profileId-461703

## Správný připravovaný postup pro ciferník

Výška první vrstvy 0,20 mm je zatím pracovní předpoklad, nikoli potvrzená tisková konfigurace. Při její volbě platí:

| Krok | Výška / rozsah | Barva a děj |
| --- | --- | --- |
| Start | před tiskem | zavést bílou, čistá podložka |
| 1 | první vrstva, 0–0,20 mm | všechny bílé značky a texty |
| 2 | stále stejná první vrstva | ruční výměna na fosfor, všechny hodinové indexy |
| 3 | stále stejná první vrstva | ruční výměna na černou, doplnit zbytek první vrstvy |
| 4 | nad 0,20 mm | černá včetně prostoru původně určeného hlubším bílým/svítícím objemům |

Cíl jsou dvě ruční výměny po předem zavedené bílé. To je plán pro upravený ciferník; takový G-code zatím NEBYL vytvořen ani ověřen.

Důležitá nutná úprava pracovní geometrie: pouhé zkrácení bílé a fosforeskující mesh nestačí. Nad první vrstvou se musí jejich původní objemy vyplnit černou, aby nevznikly dutiny. Obrys, průměr, závity/otvory, uložení strojku a montážní geometrie zůstávají v původním měřítku. Pro fyzický strojek dosud nemáme rozměry ani test usazení.

M600 mezi vrstvami samo nepřepíná barvy uvnitř jedné vrstvy. Je potřeba připravit a ověřit ruční vícemateriálovou úlohu pro jedinou skutečnou trysku. Logická přiřazení barev nejsou povel k zapnutí MMU. Diagnostické virtuální T0/T1/T2 příkazy se nesmějí bez příslušného zpracování považovat za hotový G-code pro tiskárnu bez MMU. Zachovat skutečný start/end profil konkrétního stroje; nepouštět zvlášť soubory s novým homingem/MBL na již potištěný plech.
Dokumentace: [Prusa Color change / M600](https://help.prusa3d.com/article/color-change_1687), [Buddy G-code / M600](https://help.prusa3d.com/article/buddy-firmware-specific-g-code-commands_633112).

První zkouška má ověřit kryvost jediné světlé vrstvy pod černou, svit fosforu, spojení vrstev a především chlupy/stringing. Navržené tenké čáry vzorku: 0,4 / 0,6 / 0,8 / 1,0 mm. Při pauze po světlých barvách vizuálně zkontrolovat a odstranit volná vlákna před zakrytím černou, bez odlepení písmen. Konkrétní teploty a retrakce stanovit pro skutečný filament a trysku; dosud nejsou odsouhlaseny ani odzkoušeny.

U lunety je nutné zvlášť vyřešit stříbrný rám z fotografie: původní geometrie má bílou/černou/stříbrnou, žádné původní svítící prvky. Nepřidávat bez rozhodnutí lepení rámu ani automaticky přebarvit celý rám načerno. Prioritní další příprava je jednovrstvý ciferník a odpovídající vzorek.

## Co bylo skutečně ověřeno

- REUSED PASS: neporušenost staženého ZIP a všech tří 3MF, XML parse 3/3 — viz předchozí záznam; neopakovat bez změny souborů.
- PASS: 439/439 původních mesh je podle trimesh watertight a má kladný orientovaný objem.
- PASS: čtení rozměrů ze skutečných vrcholů, soubor work/mesh_inventory.py; žádné build transformace měřítka.
- PASS: nové geometrické sestavy zachovaly celkový původní objem 334485,648722 mm³ v mezích zaokrouhlení vůči 334485,64872171334 mm³. Šlo o sestavy s PŮVODNÍ hlubokou geometrií, nikoli požadovanou jednovrstvou úpravu.
- PASS: sestava ručiček je rozmístěna na ploše MK4S, obal 158,998464 × 118,499696 × 1 mm. Vložky se posouvaly společně s příslušnými bílými těly, jejich výška nebyla samostatně vynulována. Původní hloubka 0,4 mm a zapuštění 0,1 mm zachovány. Dvě logické barvy jsou pouze geometrické přiřazení.
- PASS, ale PŘEKONANÁ VARIANTA: PrusaSlicer 2.9.8 diagnosticky rozřezal dvoubarevný vzorek, samostatný černobílý pás lunety a ciferník s prázdnými kapsami pro lepené indexy. Každý měl 9 skutečných přepnutí do Z=1,0 mm plus iniciační M600 před první vrstvou. Nejde o současný plán; nepřebírat jeho počet výměn ani profily.
- Inicializační CLI pokus s nesprávným boolean zápisem --binary-gcode 0 skončil „No such file: 0“; opraveno na --no-binary-gcode. První diagnostický start obsahoval doslovné znaky zpětné lomítko+n, opraveno pro následné tři úspěšné diagnostické řezy. Žádný z těchto G-code není určen pro zařízení.
- První pomalý výpočet 2D řezů byl přerušen bez výsledku; vektorová oprava doběhla úspěšně. Řezy potvrdily vzájemně doplňující objemy těla a vložek.
- Výpočet/cache matplotlib nejprve hlásil nedostupný výchozí cache adresář, další běhy používaly work/mplcache. Nejde o selhání modelu.
- NEOVĚŘENO: mesh samoprůniky, fyzická tolerance strojku, hotový profil pro CORE One L/MK4S s ručními změnami uvnitř vrstvy, kvalita první vrstvy, stringing, kryvost/svit a vlastní tisk.
- Fyzické testy a tisk NEPROVÁDĚNY. Žádná tiskárna nebyla spuštěna.

## Artefakty a stav rozpracování

Všechny zdejší cesty jsou MÍSTNÍ, nikoli soubory přenesené na GitHub:
- Základ: C:/Users/Dell/Documents/Codex/2027-01-01/n/
- Originály: outputs/source/original/{Dial,Bezel,Hands}.3mf; jejich SHA viz záznam stažení.
- Rozbor: outputs/analysis/mesh-inventory.json.
- Náhled původních barevných objemů: outputs/analysis/barevne-cleneni.png; SHA-256 960303D152006C058E07AE7E7050F4B87B2D1DF7DA46A6A8D83C9817AFDD7EEB. Zobrazuje navržené přiřazení barev, nikoli splnění jednovrstvé úpravy.
- Geometrie ručiček: outputs/print-preparation/MK4S_rucicky_geometrie_bila_fosfor.3mf; SHA-256 29f35af386b195c37eee4c5b8fb2efc2e044d9fde4333cd386ca7feba7b4e361. Není to hotový ověřený tiskový profil/G-code.
- Stav výstupů: outputs/print-preparation/README.md.
- work/reference-deep-inlays/: odložené úplné tříbarevné sestavy ciferníku/lunety a vzorek s PŮVODNÍ hlubokou barevnou geometrií, plus jejich manifesty. NEPOUŽÍT jako finální jednovrstvé modely.
- work/superseded-separate-inserts/: odložená varianta lepených vložek a odděleného rámu. ZAMÍTNUTO následným upřesněním uživatele.
- Pomocné skripty v work/, závislosti v work/pydeps. Nejsou nutné pro pokračování z originálních 3MF. G-code jen diagnostický v work/, nespouštět na stroji.
- Mapování repozitáře a posledních voleb: work/project-repository.json.
- Modely ani jejich odvozeniny nebyly nahrány do veřejného GitHubu; původní MakerWorld uvádí Standard Digital File License. GitHub obsahuje dokumentaci a odkazy, nikoli zálohu těchto binárních modelů.

## Předání a jediný další krok

LOCAL, dostupný PC: z originálního Dial.3mf připravit pracovní jednovrstvou variantu pro zvolenou první vrstvu (výchozí návrh 0,20 mm), převést zbytek původních bílých/fosforeskujících objemů na černou a vytvořit STEJNĚ konstruovaný malý tříbarevný vzorek. Ověřit shodný obrys, rozhraní strojku, uzavřenost a vyplnění objemů. Poté vytvořit bezpečný profil ručních změn uvnitř první vrstvy; fyzický test provede uživatel.

Stav při předání: rozbor a rozhodnutí dokončeny; požadovaná jednovrstvá geometrie a finální tiskové soubory dosud NEJSOU hotové. Není třeba znovu hledat model, stahovat originály, měnit měřítko, dělit kruhy ani navrhovat lepení indexů. Žádná potvrzená běžící úloha. Uživatel autorizoval přípravu postupu a dokumentační commity, nikoli spuštění fyzického zařízení.
