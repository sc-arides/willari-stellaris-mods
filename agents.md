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

## Vlastní obrazovky a menu

Pro malé samostatné menu použij diplomatickou událost s vlastním GUI. Funkční předloha je `mod\repeatable_whitelist\`, zejména `events\rwl_menu.txt` a `interface\rwl_whitelist.gui`.

1. V `interface\<prefix>_menu.gui` přidej pod `guiTypes` vlastní `containerWindowType` s jedinečným `name`. Vyjdi z funkční předlohy nebo z instalačního `interface\diplomacy_event_view.gui` (`DiplomaticEventWindow`); původní okno nepřepisuj. Zachovej názvy, typy a zanoření prvků, které hra hledá. Nepoužívané části (portrét, údaje o říši, TTS atd.) přesuň mimo viditelnou plochu (`y = -20000`), nemaž je. Chybějící prvky jako `portrait`, `portrait_background`, `tts_button` nebo `EVENT_DIPLO\action_desc` způsobily pád při otevření.
2. V `events\` založ vlastní `namespace`. Každá stránka je `country_event` s `is_triggered_only = yes`, `diplomatic = yes`, `custom_gui = <název_okna>` a lokalizačními klíči `title` a `desc`. Hra vkládá volby `option` do `listboxType` pojmenovaného `option_list` uvnitř `EVENT_DIPLO`. Na každé stránce dej jako první bezpečnou volbu `option = { name = CLOSE default_hide_option = yes }`, bez efektu a bez další události. Použije ji horní X; navigaci zpět dej do samostatné volby.
3. Pro řádky používej standardní tlačítka události: **nedávej `custom_gui` do jednotlivých `option`**, jen do události samotné. Vlastní řádky v Repeatable Whitelist měly stejně posunuté hitboxy i při shodných rozměrech tlačítka a kontejneru. Dostatek místa zajisti rozměry seznamu a standardním scrollbarem, ne změnou globální šablony `event_option_entry`.
4. Lokalizaci ulož jako UTF‑8 s BOM. Ikony vkládej přímo do lokalizovaného popisku jako `£<prefix>_ikona£`; odpovídající sprite v `interface\*.gfx` musí mít jméno `GFX_text_<prefix>_ikona`. Použij texturu v cílové velikosti (v tomto menu 24 × 24 px). Pokud nativní tlačítka text centrují, ale řádky mají začínat na stejné levé hraně, lze popisky dorovnat koncovým průhledným spritem na stejnou šířku podle metrik fontu. Předloha je `interface\rwl_technology_icons.gfx` a `localisation\english\rwl_l_english.yml`.
5. Menu otevři např. ediktem v `common\edicts\` s `length = 0`, `resources = { category = edicts }`, `potential = { is_ai = no }`, `ai_weight = { weight = 0 }` a efektem `hidden_effect = { country_event = { id = <namespace>.1 } }`. Z existujícího panelu lze stejnou událost otevřít přes `effectbuttonType` a pojmenovaný efekt v `common\button_effects\`; v tomto kontextu je hráčova říše `from`. Pokud jiný mod nahrazuje stejný `.gui` soubor panelu, uprav jeho variantu v samostatném kompatibilním modu uvedeném za oběma závislostmi. Příklad pro panel výzkumu je `mod\repeatable_whitelist_uiod\interface\technology_view.gui`.

Po načtení modu ověř přímo ve hře otevření, navigaci, zavření přes X i to, že kurzor zvýrazňuje správný řádek po celé výšce tlačítka. Při pádu či chybě hledej název vlastního okna v `logs\error.log` a v posledním adresáři pod `crashes\`; zprávy `Could not find … in window …` určují chybějící typ, název a rodičovské okno.

## Pravidla pro nové mody

- Pro každý nový mod založ v `mod\` vlastní složku s `descriptor.mod` a přímo v `mod\` přidej odpovídající soubor `.mod`.
- Přidávej jen adresáře, které mod potřebuje: například `common\` pro herní definice, `events\` pro události a `localisation\` pro zobrazované texty.
- Pro nové identifikátory používej jedinečnou předponu nebo jmenný prostor. Herní definice přepisuj jen v nezbytném rozsahu a případné závislosti uveď v metadatech.
- Pokud zadání nelze splnit běžným modem pro Stellaris, stručně vysvětli konkrétní omezení a skonči. Nenavrhuj ani nevytvářej náhradní řešení mimo mod, pokud si je uživatel výslovně nevyžádá.

## Herní názvosloví

- Názvy surovin, oborů výzkumu, technologií, lodí, exponátů, tradic a dalších herních prvků nepřekládej. V českých odpovědích, tabulkách i dokumentaci používej jejich přesné názvy z anglické lokalizace Stellaris (např. `Minerals`, `Physics Research`, `Corvette`); okolní text piš česky.

## Git

- Po každé dokončené změně v tomto repozitáři ji ověř a vytvoř lokální commit. Do commitu zahrň jen soubory související s úkolem, ne provozní změny hry nebo launcheru.
