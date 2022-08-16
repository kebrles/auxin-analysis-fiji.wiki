# Úvod 

## Popis dat
Analyzované snímky byly uloženy ve formátu `.czi` pořízených jako Z-Stack (cca 7 řezů).
Byly provedeny dva druhy měření:
* fluorescenční signál na plazmatické membráně a ve vnitrobuněčném prostoru - snímáno v 1 fluorescenčním kanálu
* fluorescenční signál v jádrech - snímáno v 1 (DII-VENUS, mDII-VENUS) nebo 2 fluorescenčních kanálech (R2D2) + světelném kanálu
   
## Popis maker
Makra jsou sekvenčně číslována podle pořadí jejich spuštění. Pro správnou funkci maker je vyžadováno stažení doplňkových maker uložených ve složce `/Fiji_macros/auxiliary_macros`.

# Měření intenzity fluorescenčního signálu na plazmatické membráně a uvnitř buněk (kvantitativní vyhodnocení lokalizace auxinových přenašečů pomocí obrazové analýzy)

## Manuální příprava dat
Z původního snímku byla manuálně vytvořena černobílá maska. Název masky musí obsahovat název původního snímku a končit slovem „skeleton“. Všechny masky musí být uloženy ve složce pojmenované „skeleton“ v příslušném adresáři obsahujícím původními snímky.
![asdf](https://github.com/kebrles/auxin-analysis-fiji/blob/main/GitHub_wiki_images/mask_nuclei.png|width=500)
![Ukázka manuálně vytvořené masky](https://github.com/kebrles/auxin-analysis-fiji/blopp/main/GitHub_wiki_images/mask_skeleton.png)

## Postup spouštění maker
Pro další kroky procesu analýzy se použijí makra ze složky `/Fiji_macros/macros_skelets`, a to v pořadí uvedeném níže.

**Kroky zpracování:**
1. `2_find_ROIs.ijm` – spustí vyhledání ROI buněk podle předem vytvořené masky pro samostatný snímek, dále `2_find_ROIs_whole_folder.ijm` provede vyhledání ROI pro celou složku snímků; vyhledané ROI automaticky jednotlivě zařadí podle původního snímku do nejvhodnějšího řezu, kde je nejvyšší intenzita signálu pro oblast plazmatické membrány dané buňky; nakonec uloží ROI pro každý snímek zvlášť do vlastní složky s koncovkou „_raw_ROIs“

2. `3_review_image.ijm` – otevře vybraný snímek s příslušnými ROI; manuálně se provede kontrola, zda došlo k zařazení ROI buněk do různých řezů v Z-Stacku; manuálně se vymažou ROI nevhodné pro analýzu nebo ROI nechtěných buněk (v mém případě příliš malé buňky, buňky stomatální linie)

3. `6_save_preselected_ROIs.ijm` – zbylé ROI pro daný snímek automaticky uloží do složky s koncovkou „_preselected_ROIs“ a vymazané ROI uloží do složky s koncovkou „_stomata_ROIs“ pro možnost dalšího zpracovaní v případě potřeby

4. `7_open_preselected_ROIs.ijm` – otevře předem vybrané ROI pro analýzu a jsou tak umožněny konečné úpravy ROI a případně dodatečné promazání

5. `8_save_selected_ROIs.ijm` – uloží finální ROI pro měření do složky s koncovkou „_selected_ROIs“

6. `9_measure.ijm` – naměří data pro vybrané ROI samostatného snímku, nebo `9_measure_whole_folder.ijm` celé složky – makro změří pro každý ROI předem nastavené hodnoty nejprve v oblasti o tloušťce 2 pixely představující plazmatickou membránu buňky a poté v oblasti představující celý vnitřek příslušné buňky; makro automaticky uloží naměřené hodnoty pro každý snímek zvlášť do souboru `.csv`

* Ve složce `/Fiji_macros/macros_skelets/optional` jsou navíc makra představující volitelné mezikroky.

![Ukázka výstupních souborů](https://github.com/kebrles/auxin-analysis-fiji/blopp/main/GitHub_wiki_images/mask_skeleton.png)

# Měření intenzity fluorescenčního signálu v oblasti buněčných jader (kvantitativní vyhodnocení auxinem řízené genové exprese pomocí obrazové analýzy)

## Manuální příprava dat
Není vyžadována.

## Postup spouštění maker
Pro veškeré kroky procesu analýzy se použijí makra z příslušné složky `/Fiji_macros/macros_VENUS/DII-V`, `/Fiji_macros/macros_VENUS/mDII-V` nebo `/Fiji_macros/macros_R2D2` podle druhu použitého reportéru, a to v pořadí uvedeném níže. Výběr správého souboru maker je rozhodujízí z důvodu rozdílného počtu snímaných kanálů a také z důvodu rozdílných hodnot intenzity fluorescenčního signálu, což vyžaduje použití rozdílných doplňkových maker na prvotní úpravu snímků.

**Kroky zpracování:**
1. `1_find_ROIs_whole_folder.ijm` – v původních snímcích dojde pro celou složku k automatickému nalezení ROI představujících oblasti jader – makro upraví snímek podle příslušného pomocného makra vzhledem k vybranému reportéru a vytvoří černobílou masku, kterou následně použije k nalezení oblastí jader omezených určeným kritériem cirkularity; pro každé jádro může dojít k nalezení ROI ve více řezech, a proto podle původního snímku makro automaticky vybere ROI umístěný v řezu, kde je intenzita signálu pro danou oblast jádra nejvyšší vzhledem k její velikosti, překrývající se ROI v dané oblasti z ostatních řezů vymaže; vybrané oblasti, každá ve snímku pouze 1x, makro nakonec automaticky uloží pro každý snímek zvlášť do příslušné složky s koncovkou „_raw_ROIs“
* V případě R2D2 makro pracuje pouze s kanálem s větší intenzitou signálu (mDII:ntdTomato) pro jednodušší nalezení ROI.

2. `2_review_image.ijm` – otevře původní snímek s vybranými ROI a také vytvořenou masku pro případnou kontrolu; v tomto kroku je vhodné manuálně vymazat  nežádoucí ROI, které mohly vzniknout například v krajních řezech

3. `3_save_reviewed_ROIs.ijm` – po provedené kontrole uloží zbylé ROI do složky s koncovkou „_reviewed_ROIs“

4. `4_open_reviewed_select_ROIs.ijm` – otevře původní snímek se zkontrolovanými ROI – je možnost provést finální kontrolu a vymazat nechtěné ROI, například pokud není mým cílem měřit jádra v celém snímku

5. `5_save_selected_ROIs.ijm` – uloží vybrané ROI do složky s koncovkou „_selected_ROIs“

6. `6_measure_all_reviewed_whole_folder.ijm`– změří požadované hodnoty pro všechny zkontrolované ROI ve snímcích pro celou složku, nebo `6_measure_selected_whole_folder.ijm`– změří požadované hodnoty pro všechny vybrané ROI ve snímcích pro celou složku; naměřené hodnoty uloží automaticky pro každý snímek zvlášť do příslušného `.csv` souboru 
*  V případě R2D2 makro automaticky naměří hodnoty pro oba fluorescenční kanály zvlášť za použití stejných ROI; naměřené hodnoty nakonec uloží zvlášť do 
dvou `.csv` souborů odlišených koncovkou v názvu.

![Ukázka vytvořené masky](https://github.com/kebrles/auxin-analysis-fiji/blopp/main/GitHub_wiki_images/mask_skeleton.png)

## Makra pro dodatečné změření velikosti buněk příslušných jader

**Kroky zpracování:**
1. `1_open_selected_ROIs_select_cells.ijm` – otevře původní snímek i se světleným kanálem a dříve vybranými ROI (složka s koncovkou „_selected_ROIs“); podle snímků se manuálně roztáhne oblast každého ROI dle viditelných hranic buněk (ROI oblastí buněk tak zůstanou přiřazené stejným názvem k jednotlivým ROI oblastí jader)  

2. `2_save_selected_ROIs_cells.ijm` – uloží nové oblasti ROI do složky s koncovkou „_selected_ROIs_cells“

3. `3_measure_selected_cells_whole folder.ijm` – automaticky změří hodnoty pro ROI každého snímku v celé složce; automaticky uloží naměřené hodnoty pro každý snímek do příslušných souborů `.csv`

# Python skripty pro sjednocení `.csv` souborů jednotlivých snímků v celé složce

V příkazové řádce se pomocí interpretu programovacího jazyka Python spouští příslušné skripty umístěné ve složce `/python_csv_merge`, které automaticky sloučí hodnoty zapsané v `.csv` souborech pro jednotlivé snímky v dané složce. V případě skriptů na lokalizaci přenašečů dojde také pro každou buňku k automatickému vypočítání poměru hodnot signálu na plazmatické membráně/vnitrobuněčného signálu. V případě R2D2 dojde pro každou buňku k vypočítání poměru mezi hodnotami signálu ve fluorescenčních kanálech (mDII:ntdTomato/DII:n3xVenus). Výsledkem je pak jeden souhrnný soubor `.csv` obsahující naměřené hodnoty ze všech snímků v dané složce. Skripty mohou sloučit buď naměřené hodnoty ze všech zkontrolovaných ROI ve snímcích do společného souboru s koncovkou „_ALL“, nebo mohou sloučit naměřené hodnoty ze všech vybraných ROI ve snímcích do souboru s koncovkou "_selected_ALL".

![Ukázka výstupního souboru pro jednu složku (nahoře)](https://github.com/kebrles/auxin-analysis-fiji/blopp/main/GitHub_wiki_images/mask_skeleton.png)

# Tipy

* Pro správné fungování maker je nutné, aby se snímky otevíraly přímo a jednotlivé kanály samostatně – v možnostech Bio-Formats Plugins Configuration je nutné zaškrtnout možnost Windowless pro daný formát otevíraných snímků (v mém případě Zeiss CZI).
* Pro spávné fungování maker je dále nutné v editoru maker zkontrolovat a případně manuálně přepsat uvedené adresáře, ze kterých se volají například doplňová makra pomocí funkce `runMacro`.
* Kontrola by měla být provedena také v případě uvedených názvů jednotlivých kanálů (např. C=0, C=1) v makrech, které se může lišit v případě snímání odlišného množství kanálů.