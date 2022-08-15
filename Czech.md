Makra pro kvantitativní metodu vyhodnocení lokalizace auxinových přenašečů pomocí obrazové analýzy

První použité makro otevře měřený snímek (nasnímaný jako Z-Stack) a k němu příslušnou předem vytvořenou masku. Dále podle masky vytvoří ROI pro jednotlivé objekty, které automaticky jednotlivě zařadí do nejvhodnějšího řezu původního snímku podle toho, kde je hodnota signálu „pod čarou“ nejsilnější. V dalších kroku se z ROI manageru manuálně vymažou buňky, které nejsou v zájmu měření – v mém případě to byly příliš malé buňky a buňky stomatální linie, a také případné objekty, které mohly vzniknout jako artefakty při tvorbě masky. Zbylé ROI představující dlaždicové buňky se uloží pomocí dalšího makra, které zároveň vytvoří složku pro vymazané ROI a ty se uloží jako buňky stomatální linie, se kterými se tak dá později dále pracovat. Pomocí dalšího makra dojde k naměření hodnot pro vybrané ROI. Makro změří pro každou buňku hodnoty oblasti o tloušťce 2 pixely znázorňující plazmatickou membránu a k tomu také oblast představující celý vnitřek buňky. Naměřené hodnoty se pro každý snímek automaticky uloží do vlastních .csv souborů.


Postup:
- z původního snímku se manuálně vytvoří černobílá maska, název masky musí obsahovat název původního snímku a musí končit slovem „skeleton“, uloží se do složky pojmenované „skeleton“ do příslušného adresáře obsahujícího složky s původními snímky
- pro další kroky se použijí makra ze složky „macros_skelets“
- jako první se použije makro 2_find_ROIs pro samostatný snímek, nebo 2_find_ROIs_whole_folder pro celou složku snímků, vyhledané ROI se uloží pro každý snímek zvlášť do složky s koncovkou „_raw_ROis“
- spustí se makro 3_review_image – otevře se vybraný snímek s příslušnými ROI
- provede se kontrola, zda došlo k zařazení vybraných buněk do různých řezů Z-Stacku (v případě zařazení všech ROI do jednoho řezu je řešení uvedeno v části „Tipy a triky“)
- manuálně se vymažou ROI nevhodné pro analýzu a také malé buňky stomatální linie
- použije se makro 6_save_preselected_ROIs --- zbylé ROI se uloží do složky s koncovkou „_preselected_ROIs“ a vymazané se uloží do složky s koncovkou „_stomata_ROIs“ 
- makro 7_open_preselected_ROIs otevře vybrané ROI pro analýzu a je možnost ještě je případně upravit nebo vymazat
- makro 8_save_selected_ROIs uloží finální ROI do složky s koncovkou „_selected_ROIs“
- nakonec pro měření vybraných ROI se použije 9_measure pro samostatný snímek, nebo 9_measure_whole_folder pro celou složku – makro uloží naměřené hodnoty pro každý snímek zvlášť do souboru .csv
- k dispozici jsou navíc makra s volitelnými mezikroky uložená ve složce „optional“



Makra pro kvantitativní metodu vyhodnocení auxinem řízené genové exprese pomocí obrazové analýzy

První makro upraví snímek tak, aby šla automaticky vyhledat veškerá jádra. Pro DII-VENUS, mDII-VENUS a R2D2 jsou použita jiná pomocná makra pro úpravu vzhledem ke svítivosti. Makro vytvoří automaticky černobílou masku, kterou použije k nalezení jader. Potom vyhledá podle původního snímku řez, kde je nesilnější signál pro každé jádro vhledem k jeho velikosti a daný ROI tam zařadí. Vybraná jádra, každé jen jednou, se automaticky uloží jako objekty ROI pro každý snímek zvlášť. Následuje kontrola, manuální výběr jader podle zájmu, a nakonec jejich naměření. Pro R2D2 jsou jádra nalezena v kanálu představujícím mDII a stejné objekty ROI jsou poté použity také pro kanál DII.


Podrobně:
- za použití prvního makra find_ROIs_whole_folder dojde v původních fotkách k nalezení jader pro celou složku, ROI se uloží jako název fotky + _raw_ROIs
- dále se spustí makro 2_review_image, které otevře původní obrázek pro kontrolu s ROI a také masku pro případnou kontrolu
- v obrázku mohou být i jiné objekty než jádra, obzvlášť v krajních řezech a je potřeba je vymazat… zkontrolované a případně upravené ROI se uloží pomocí 3_save_reviewed_ROIs do složky _reviewed_ROIs
- dál se použije 4_open_reviewed_select_ROIs pro výběr přímo jader, která chci měřit, pokud nechci měřit celou fotku, otevře se jenom původní fotka s ROI
- vybrané ROI se uloží pomocí 5_save_selected_ROIs do složky _selected_ROIs
- pak dojde k měření celé složky obrázků s vybranými ROI – lze měřit všechna jádra ve fotce pomocí 6_measure_all_reviewed_whole_folder nebo měřit jen selektovaná jádra pomocí 6_measure_selected_whole_folder
--- v případě R2D2 měření proběhne za použití stejných ROI zvlášť pro oba kanály a data se uloží zvlášť do vlastních csv.

Makra pro měření velikosti buněk u příslušných jader

Postup:
- 1_open_selected_ROIs_select_cells --- Otevře se fotka i se světleným kanálem a ROIe vybraných jader. Podle fotek se manuálně roztáhne každé jádro podle hranic buněk. ROIe tak zůstanou pojmenované podle názvů jader. 
- 2_save_selected_ROIs_cells --- ROI se uloží nově jako _selected_ROIs_cells. 
- 3_measure_selected_cells_whole folder --- Nakonec se nechají naměřit data pro buňky v celé složce.

Skripty pro použití v programu Python:

V programu python se za použití příslušného skriptu nechají sloučit hodnoty zapsané v csv. souborech pro jednotlivé obrázky v měřené složce. V případě skriptů pro lokalizaci přenašečů dojde také k automatickému vypočítání poměru hodnot signálu na PM/vnitrobuněčného signálu pro každou buňku. V případě R2D2 dojde k vypočítání poměru mezi signálem mDII/DII signálem.


Tipy a triky, chyby

Makra byla vytvořena pro foto ve formátu Z-Stack, bude fungovat jen pro jednu fotku?

Je potřeba mít makra uložená na správném místě v počítači, aby fungovalo to volání… nebo si to nějak změnit. A musí to být ve složce s názvem my_macros.
Pro otevírání obrázků pro analýzu celé složky na začátku je potřeba mít vyplou možnost, kde se program ptá na formát při otevírání fotky.

Chyba při hledání best stacku…. Může se stát, že se všechny buňky zařadí do jednoho stacku… řešení je možná mít otevřené zároveň i ty pomocná makra a ty obě makra číslo 1, ale spíš myslim, že pomohlo nejdřív udělat to pro jednu fotku zvlášť za použití makra 2_find_ROIs a pak až teprve to pustit pro celou složku.

Kontrola pojmenování kanálů jako např. C=0 a podobně jako ten červený a  zelený…
