Makra pro kvantitativní metodu vyhodnocení lokalizace auxinových přenašečů pomocí obrazové analýzy:

Obecně: 
Vezme skelet a fotku Z-Stacku, najde buňky a zařadí je do nejostřejšího řezu jednotlivě, člověk si vybere buňky pro analýzu a zbylé vymaže, může si vymazané buňky uložit jako stomata pro další analýzu, pak se čistě vybrané buňky nechají změřit automaticky na hodnoty znázorňující membránu o tloušťce 2 pixely a k tomu přiřazenou hodnotu představující celý vnitřek buňky.

Postup:
- použije se složka „macros_skelets“
- nejprve se z původní fotky vytvoří černobílá maska, která se vloží do adresáře do složky zvlášť vedle složky s daty a pojmenuje se „skeleton“, skelet musí obsahovat název obrázku a končit „skeleton“
- potom se použije makro 2_find_ROIs pro použití na jednu fotku nebo 2_find_ROIs_whole_folder
- je potřeba provést kontrolu, jestli došlo k zařazené do různých řezů a kdyžtak to vyřešit
- zařazené vybrané buňky se uloží jako ROIe do složky s názvem fotky _raw_ROIs
- spustí se makro 3_review_image --- ze složky se otevře obrázek s příslušnými ROI a možná i ten skelet??
- člověk si zkontroluje, jestli to je v pohodě a vyřadí malé buňky, které nechce analyzovat určitě, jako jsou stomata
- dále se pokračuje na makro 6_save_preselected_ROIs --- zbylé ROIe se uloží do složky s názvem _preselected_ROIs a vymazané se uloží do složky _stomata_ROIs 
- dál 7_open_preselected_ROIs otevře předvybrané pro analýzu a člověk si projde více podrobně, které chce vybrat pro analýzu a jestli jsou v pořádku
- pak 8_save_selected_ROIs uloží ROIe do složky _selected_ROIs
- nakonec pro měření vybraných ROIů se dá 9_measure pro jednu fotku nebo pro celou složku 9_measure_whole_folder


Makra pro kvantitativní metodu vyhodnocení auxinem řízené genové exprese pomocí obrazové analýzy

Obecně:


Tipy a triky, chyby

Makra byla vytvořena pro foto ve formátu Z-Stack, bude fungovat jen pro jednu fotku?

Je potřeba mít makra uložená na správném místě v počítači, aby fungovalo to volání… nebo si to nějak změnit. A musí to být ve složce s názvem my_macros.
Pro otevírání obrázků pro analýzu celé složky na začátku je potřeba mít vyplou možnost, kde se program ptá na formát při otevírání fotky.

Chyba při hledání best stacku…. Může se stát, že se všechny buňky zařadí do jednoho stacku… řešení je možná mít otevřené zároveň i ty pomocná makra a ty obě makra číslo 1, ale spíš myslim, že pomohlo nejdřív udělat to pro jednu fotku zvlášť za použití makra 2_find_ROIs a pak až teprve to pustit pro celou složku.

Kontrola pojmenování kanálů C=0 a tak jako ten červený a  zelený…
