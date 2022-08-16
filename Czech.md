# Úvod 

## Popis dat
Analyzované snímky byly ve formátu .czi pořízených jako Z-Stack (cca 7 řezů).
Byly provedeny dva druhy měření:
* fluorescenční signál na plazmatické membráně a ve vnitrobuněčném prostoru - snímáno v 1 fluorescenčním kanálu
* fluorescenční signál v jádrech - snímáno v 1 (DII-VENUS, mDII-VENUS) nebo 2 fluorescenčních kanálech (R2D2) + světelném kanálu
   
## Popis maker
Makra jsou sekvenčně číslována podle pořadí jejich spuštění.

# Měření intenzity signálu na plazmatické membráně a uvnitř buněk (kvantitativní vyhodnocení lokalizace auxinových přenašečů pomocí obrazové analýzy)

## Manuální příprava dat
Z původního snímku byla manuálně vytvořena černobílá maska. Název masky obsahuje název původního snímku a končí slovem „skeleton“. Všechny masky jsou uloženy ve složce pojmenované „skeleton“ v příslušném adresáři obsahujícím původními snímky.

## Postup spouštění maker
Pro další kroky procesu analýzy se použijí makra ze složky `/Fiji_macros/macros_skelets`.

**Kroky zpracování:**
1. `2_find_ROIs.ijm` - spustí se pro samostatný snímek, nebo `2_find_ROIs_whole_folder.ijm` pro celou složku snímků, vyhledané ROI se uloží pro každý snímek zvlášť do složky s koncovkou „_raw_ROIs“.
První použité makro otevře měřený snímek (nasnímaný jako Z-Stack) a k němu příslušnou předem vytvořenou masku. Dále podle masky vytvoří ROI pro jednotlivé objekty, které automaticky jednotlivě zařadí do nejvhodnějšího řezu původního snímku podle toho, kde je hodnota signálu „pod čarou“ nejsilnější.

2. `3_review_image.ijm` – otevře se vybraný snímek s příslušnými ROI, provede se kontrola, zda došlo k zařazení vybraných buněk do různých řezů Z-Stacku (v případě zařazení všech ROI do jednoho řezu je řešení uvedeno v části „Tipy a triky“)

3. manuálně se vymažou ROI nevhodné pro analýzu a také malé buňky stomatální linie
V dalších kroku se z ROI manageru manuálně vymažou buňky, které nejsou v zájmu měření – v mém případě to byly příliš malé buňky a buňky stomatální linie, a také případné objekty, které mohly vzniknout jako artefakty při tvorbě masky.

4. `6_save_preselected_ROIs.ijm` - zbylé ROI se uloží do složky s koncovkou „_preselected_ROIs“ a vymazané se uloží do složky s koncovkou „_stomata_ROIs“ 
Zbylé ROI představující dlaždicové buňky se uloží pomocí dalšího makra, které zároveň vytvoří složku pro vymazané ROI a ty se uloží jako buňky stomatální linie, se kterými se tak dá později dále pracovat.

5. `7_open_preselected_ROIs.ijm` - otevře vybrané ROI pro analýzu a je možnost ještě je případně upravit nebo vymazat

6. `8_save_selected_ROIs.ijm` - uloží finální ROI do složky s koncovkou „_selected_ROIs“

7.  `9_measure.ijm` nakonec-pro měření vybraných ROI se použije pro samostatný snímek, nebo 9_measure_whole_folder pro celou složku – makro uloží naměřené hodnoty pro každý snímek zvlášť do souboru `.csv`
Pomocí dalšího makra dojde k naměření hodnot pro vybrané ROI. Makro změří pro každou buňku hodnoty oblasti o tloušťce 2 pixely znázorňující plazmatickou membránu a k tomu také oblast představující celý vnitřek buňky. Naměřené hodnoty se pro každý snímek automaticky uloží do vlastních .csv souborů.

Ve složce `/Fiji_macros/macros_skelets/optional` jsou makra s volitelnými mezikroky (příklad?)


# Makra pro kvantitativní metodu vyhodnocení auxinem řízené genové exprese pomocí obrazové analýzy

První makro upraví snímek tak, aby šla automaticky vyhledat veškerá jádra. Pro DII-VENUS, mDII-VENUS a R2D2 jsou použita jiná pomocná makra pro úpravu vzhledem ke svítivosti. Makro vytvoří automaticky černobílou masku, kterou použije k nalezení jader. Potom vyhledá podle původního snímku řez, kde je nesilnější signál pro každé jádro vhledem k jeho velikosti a daný ROI tam zařadí. Vybraná jádra, každé jen jednou, se automaticky uloží jako objekty ROI pro každý snímek zvlášť. Následuje kontrola, manuální výběr jader podle zájmu, a nakonec jejich naměření. Pro R2D2 jsou jádra nalezena v kanálu představujícím mDII a stejné objekty ROI jsou poté použity také pro kanál DII.


Podrobně:
- pro analýzu se použije sada maker s příslušným názvem (DII-VENUS, mDII-VENUS či R2D2)
- za použití prvního makra 1_find_ROIs_whole_folder dojde v původních snímcích k nalezení jader pro celou složku, příslušné ROI se uloží do složky s názvem snímku a koncovkou „_raw_ROIs“
- dále se spustí makro 2_review_image, které otevře původní obrázek s ROI a také vytvořenou masku pro případnou kontrolu
- manuálně se vymažou případné nežádoucí objekty, které mohly vzniknout například v krajních řezech
- po provedené kontrole se zbylé ROI uloží pomocí makra 3_save_reviewed_ROIs do složky s názvem příslušného snímku a s koncovkou „_reviewed_ROIs“
- dále se použije makro 4_open_reviewed_select_ROIs, které otevře původní snímek a příslušné ROI – je možnost vymazat nechtěné ROI, pokud není mým cílem měřit celý snímek, a provést finální kontrolu
- vybrané ROI se uloží pomocí makra 5_save_selected_ROIs do složky s názvem snímku a koncovkou „_selected_ROIs“
- nakonec dojde k měření celé složky obrázků s příslušnými vybranými ROI – lze měřit všechna jádra ve snímku pomocí 6_measure_all_reviewed_whole_folder nebo měřit pouze selektovaná jádra pomocí 6_measure_selected_whole_folder, naměřená data se uloží zvlášť pro každý snímek do příslušného .csv souboru
- v případě linií R2D2 dojde automaticky k měření jader pro oba kanály za použití stejných ROI, naměřená data se uloží zvlášť do vlastních .csv souborů 


## Makra pro měření velikosti buněk u příslušných jader

Postup:
- 1_open_selected_ROIs_select_cells --- Otevře snímek i se světleným kanálem a ROI vybraných jader. Podle snímků se manuálně roztáhne každé jádro přibližně dle hranic buněk. ROI buněk tak zůstanou přiřazené k jednotlivým jádrům. 
- 2_save_selected_ROIs_cells --- ROI se uloží nově do složky s koncovkou „_selected_ROIs_cells“. 
- 3_measure_selected_cells_whole folder --- Nakonec se nechají automaticky změřit data pro buňky v celé složce a dojde k uložení dat do jednotlivých souborů .csv.


# Skripty pro použití v programu Python

V programu python se za použití příslušného skriptu nechají sloučit hodnoty zapsané v .csv souborech pro jednotlivé snímky v měřené složce. V případě skriptů pro lokalizaci přenašečů dojde také k automatickému vypočítání poměru hodnot signálu na PM/vnitrobuněčného signálu pro každou buňku. V případě R2D2 dojde k vypočítání poměru mezi signálem mDII/DII. Výsledkem je jeden souhrnný soubor .csv s koncovkou „_ALL“ obsahující data ze všech snímků v dané složce.


# Tipy a triky, chyby - info update ještě dnes

- Je potřeba mít makra uložená na správném místě v počítači, aby fungovalo to volání… nebo si to nějak změnit. A musí to být ve složce s názvem my_macros.
- Pro otevírání obrázků pro analýzu celé složky na začátku je potřeba mít vyplou možnost, kde se program ptá na formát při otevírání fotky.
- Chyba při hledání best stacku…. Může se stát, že se všechny buňky zařadí do jednoho stacku… řešení je možná mít otevřené zároveň i ty pomocná makra a ty obě makra číslo 1, ale spíš myslim, že pomohlo nejdřív udělat to pro jednu fotku zvlášť za použití makra 2_find_ROIs a pak až teprve to pustit pro celou složku. 
- Kontrola pojmenování kanálů C=0 a tak jako ten červený a zelený…
- taky záleží, kolik kanálů člověk snímal… třeba já tam mám navíc ten světelný kanál, ale kdyby tam nebyl, tak se to musí upravit celé jinak 
- Data je potřeba mít rozdělená do složek podle příslušných linií. V případě měření lokalizace auxinových přenašečů je vyžadována navíc složka obsahující veškeré předem vytvořené masky k měřeným mikroskopickým snímkům.
- Při použití merge v Pythonu je potřeba napsat kód a buď _selected pro sloučení všech _selected nebo nic pro sloučení dat měřených z celých snímků.

