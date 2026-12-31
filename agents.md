# Vývoj modů pro Stellaris

## Cíl

Vytvářet nové, samostatné mody pro Stellaris. Každý mod má řešit jednu konkrétní herní mechaniku nebo funkci, aby jej šlo zapnout nezávisle na ostatních úpravách. Existující mody slouží jako reference; neměň je, pokud to úkol výslovně nevyžaduje.

## Uživatelská složka Stellaris

Toto je uživatelská složka hry (`Documents\Paradox Interactive\Stellaris`), nikoli instalační adresář. Nové mody a změny jejich souborů patří do `mod\`. Nastavení, uložené hry a ostatní provozní soubory hry ponech beze změny, pokud úkol neříká jinak.

| Adresáře | Obsah |
| --- | --- |
| `mod\` | Lokální mody a soubory `.mod` pro launcher, včetně odkazů na Steam Workshop. Podrobnosti jsou níže. |
| `logs\` | Herní a diagnostické logy, například `error.log`, `game.log`, `setup.log` a `system.log`. |
| `logs\script_documentation\` | Vygenerovaná reference ke skriptování: `effects.log`, `triggers.log`, `scopes.log`, `modifiers.log` a `localizations.log`. |
| `crashes\`, `dumps\`, `exceptions\`, `oos\` | Diagnostika pádů, výpisů, výjimek a ztráty synchronizace v multiplayeru. |
| `save games\`, `screenshots\`, `playsets_backup\` | Uložené hry (`.sav` v podsložkách), snímky obrazovky (`.png`) a zálohy sad modů (`.json`). |
| `.launcher-cache\`, `cache\`, `shadercache\` | Mezipaměti launcheru (včetně náhledů modů), herní relace (`session\`) a shaderů (`dx11_win32\`, `dx9\`). |
| `account\`, `data\`, `pops_filestorage\` | Provozní adresáře pro účet, interní data (`pf`, `pftest`) a úložiště služeb Paradoxu. |

Přímo v kořeni jsou nastavení hry (`settings.txt`, `pdx_settings.txt`, `alert_settings.txt`, `message_settings.txt`), data launcheru a DLC (`launcher-v2.sqlite`, `game_data.json`, `dlc_load.json`, `dlc_signature`), soubory související s pokračováním ve hře (`continue_game.json`), vlastní říše (`user_empire_designs_v3.4.txt`) a index úložiště (`pops_filestorage.index`).

## Herní definice v instalaci Stellaris

Základní herní definice najdeš v `C:\Program Files (x86)\Steam\steamapps\common\Stellaris\common`. Instalaci používej jako referenci; změny ukládej do odpovídajících složek pod `mod\<název_modu>\common\`.

| Cesta relativně k instalačnímu `common\` | Co v ní hledat |
| --- | --- |
| `defines\00_defines.txt` | Hlavní soubor herních konstant. Hodnoty jsou seskupené do bloků, například `NGameplay`, `NShip`, `NCombat`, `NPop`, `NEconomy` a `NAI`. |
| `defines\00_defines_additional_content.txt` | Blok `NAdditionalContent` pro rozhraní doplňkového obsahu. |
| `script_values\`, `scripted_variables\`, `static_modifiers\` | Skriptované výpočty a hodnoty, proměnné a statické modifikátory. Ne každá hodnota je v `defines\`. |
| `game_rules\`, `scripted_triggers\`, `scripted_effects\` | Pravidla, opakovaně použitelné podmínky a efekty. |
| `buildings\`, `technology\`, `component_templates\`, `ship_sizes\` | Definice budov, technologií, komponent a velikostí lodí. |

Při změně konstanty hledej její přesný klíč i nadřazený blok. Do vlastního souboru `.txt` v `common\defines\` přidej jen měněné klíče ve stejných blocích; nekopíruj celý `00_defines.txt`. Příklad malého přepisu je `mod\willari_gigas\common\defines\giga_defines.txt`.

## Struktura `mod\`

Lokální mod má přímo v `mod\` soubor `.mod`, kterým launcher odkazuje na složku modu. Ve složce modu je vlastní `descriptor.mod` s metadaty.

| Složka lokálního modu (v `mod\`) | Soubor pro launcher (v `mod\`) | Obsah vedle `descriptor.mod` |
| --- | --- | --- |
| `willari_gigas\` | `Willari Gigas.mod` | `common\`, `events\`, `flags\`, `gfx\`, `interface\`, `localisation\`, `sound\` |
| `Willari_Rebalance\` | `Willari_Rebalance.mod` | `common\` |
| `Willari_Ultimate_Rebalance\` | `Willari_Ultimate_Rebalance.mod` | `common\`, `events\`, `gfx\`, `interface\`, `localisation\`, `Unfinished concepts\`, `thumbnail.png` |

- `ugc_<ID>.mod` jsou soubory launcheru odkazující na mody uložené mimo `mod\`, ve Steam Workshopu (`steamapps\workshop\content\281990\<ID>`).
- `willari_strikecraft.mod`, `Willari_Traits.mod` a `willari_vassals_equivalent.mod` odkazují na lokální složky, které v `mod\` momentálně chybí.
- `Willari_Rebalance.zip` je archiv vedle rozbalené složky modu.

V lokálních modech jsou herní definice v `common\` rozdělené podle typu, například do `buildings\`, `component_templates\`, `defines\`, `section_templates\` a `ship_sizes\`. Pokud je mod obsahuje, `events\` slouží pro události, `localisation\` pro zobrazované texty, `gfx\` a `interface\` pro grafiku a uživatelské rozhraní, `flags\` pro vlajky a `sound\` pro zvuky.

## Pravidla pro nové mody

- Pro každý nový mod založ v `mod\` vlastní složku s `descriptor.mod` a přímo v `mod\` přidej odpovídající soubor `.mod`.
- Přidávej jen adresáře, které mod potřebuje: například `common\` pro herní definice, `events\` pro události a `localisation\` pro zobrazované texty.
- Pro nové identifikátory používej jedinečnou předponu nebo jmenný prostor. Herní definice přepisuj jen v nezbytném rozsahu a případné závislosti uveď v metadatech.
- Pokud zadání nelze splnit běžným modem pro Stellaris, stručně vysvětli konkrétní omezení a skonči. Nenavrhuj ani nevytvářej náhradní řešení mimo mod, pokud si je uživatel výslovně nevyžádá.

## Git

- Po každé dokončené změně v tomto repozitáři ji ověř a vytvoř lokální commit. Do commitu zahrň jen soubory související s úkolem, ne provozní změny hry nebo launcheru.
