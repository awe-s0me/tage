# TAGE — Text Adventure Game Engine

> **[🇬🇧 English](#english)** | **[🇨🇿 Čeština](#-čeština)**

---

## 🇬🇧 English

**TAGE** is a portable game engine and integrated authoring environment for creating classic and modern text adventure games with visuals, sound effects, music, and a *LucasArts* (SCUMM)-style interface.

> **Download:** Get the latest Windows (x64) release including the sample game and manuals in **[Releases](https://github.com/awe-s0me/tage/releases)**.

### ✨ Key Features

* **100% Portable (No Installation):** The entire engine is packed into a single `TAGE.exe` file. All settings (`tage.cfg`) and save files (`saves/`) are stored directly inside the program folder.
* **Built-in Script Editor (`Ctrl + F12`):** Write and edit game scripts (`.tagesrc`) live while the game is running, featuring a collapsible **Sections Outline (`☰`)**, live **Objects & Variables Panel (`{x}`)** (left-click to jump, right-click to insert), translucent **nested block highlighting**, hover color previews, **Word Wrap (`↩`)** with visual wrap indicators, live cursor position (`Line / Col`), syntax highlighting, context-aware code completion (`Ctrl + Space`), smart auto-formatting (`Ctrl + Shift + F`, supporting `ENDIF`, `ENDROLL`, and `"""` paragraph wrapping), real-time script validation, and an integrated reference manual.
* **Live Inspector (`Ctrl + F11`):** Real-time inspection and editing of game variables, room states, objects, and inventory during testing.
* **Flexible Layouts & Display Modes:** Supports pure text mode (`txt`), side-by-side and top artwork (`side_r`, `side_l`, `top`), full-background visuals (`bg`, `full`), and dynamic `DISPLAY_MODE` switching (`normal`, `monochrome`, and blue-tinted `night` mode) at runtime.
* **Visual Graph Export (`🗺 yEd`):** Export your entire script with one click into two `.graphml` diagrams for **yEd / yEd Live** — a complete logic & variable dependency graph (`*_logic_map.graphml`) and a clean world geography map (`*_world_map.graphml`).
* **Game Packaging (`PACKAGE GAME (.tage)`):** Compile and encrypt your game along with all images, audio, and fonts into a single distributable `.tage` package with authoring tools locked for players.
* **Multi-Monitor Support:** Automatically remembers the screen, position, and size of the main window, Script Editor, and Live Inspector.

### 🚀 Quick Start (Windows x64)

1. Download **`TAGE_v1.1.0_Win64.zip`** from **[Releases](https://github.com/awe-s0me/tage/releases)**.
2. Extract the archive into any folder.
3. Run **`TAGE.exe`**.

#### Distribution Folder Structure
```text
TAGE_v1.1.0/
├── TAGE.exe             # Main executable (engine + built-in editor)
├── TAGE_MANUAL_EN.md    # Complete English authoring manual and syntax reference
├── TAGE_MANUAL_CZ.md    # Complete Czech authoring manual and syntax reference
├── README.md            # Quick start guide, shortcuts & license
├── tage.cfg             # Portable audio, window layout & history config (auto-created)
└── games/               # Games folder (automatically scanned by the launcher)
```

### ⌨️ Keyboard Shortcuts

#### In-Game

| Shortcut | Action |
| :--- | :--- |
| **Space / Click** | Skip typewriter animation / continue after `WAIT` |
| **F5** | Quicksave |
| **F6** | Quickload |
| **Esc** | System Menu (Save, Load, Volume, Restart, Quit) |

#### Authoring Tools (for open `.tagesrc` source scripts)

| Shortcut | Action |
| :--- | :--- |
| **Ctrl + F12** | Toggle built-in Script Editor |
| **Ctrl + F11** | Toggle Live Inspector |
| **Ctrl + Space** | Trigger code completion in Editor |
| **Ctrl + Shift + F** | Auto-format code indentation in Editor |
| **Ctrl + F / Ctrl + R** | Find and Replace in Editor |
| **Ctrl + Z / Ctrl + Y** | Undo and Redo in Editor (`↶` / `↷` buttons with history on long-press or right-click) |


### 📖 Documentation

Complete instructions for creating your own games, syntax rules, sections (`[SETTINGS]`, `[OBJECTS]`, `[ROOM]`, `[ACTIONS]`), and examples are available in **[TAGE_MANUAL_EN.md](TAGE_MANUAL_EN.md)** or **[TAGE_MANUAL_CZ.md](TAGE_MANUAL_CZ.md)** (and directly inside the Editor via the **Help / Reference** button).

### 🔗 Links & Contact

* **Web & Repository:** [https://github.com/awe-s0me/tage](https://github.com/awe-s0me/tage)
* **Bug Reports & Issues:** [https://github.com/awe-s0me/tage/issues](https://github.com/awe-s0me/tage/issues)
* **Download (Releases):** [https://github.com/awe-s0me/tage/releases](https://github.com/awe-s0me/tage/releases)
* **E-mail:** [tage@centrum.cz](mailto:tage@centrum.cz)

### 📄 License

**TAGE — Text Adventure Game Engine**  
Copyright © 2026 **awe-s0me**

1. **Engine License (Freeware):** The `TAGE.exe` executable and accompanying documentation are provided as freeware. You are permitted to download, use, copy, and redistribute the unmodified TAGE package free of charge. You may not sell the TAGE engine itself, modify the executable, or reverse-engineer its binaries.
2. **Games Created with TAGE:** All games, scripts (`.tagesrc` / `.tage`), artwork, and audio created by users remain the sole intellectual property of their respective authors. Authors are explicitly permitted to distribute or sell their games commercially and bundle the unmodified `TAGE.exe` runtime royalty-free.
3. **Disclaimer of Warranty:** THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED.

---

## 🇨🇿 Čeština

**TAGE** je přenositelný (portable) herní engine a integrované vývojové prostředí pro tvorbu klasických i moderních textových adventur s grafikou, zvukovými efekty, hudbou a rozhraním ve stylu *LucasArts* (SCUMM).

> **Stažení:** Nejnovější verzi pro Windows (x64) včetně ukázkové hry a manuálů najdete v sekci **[Releases](https://github.com/awe-s0me/tage/releases)**.

### ✨ Hlavní funkce

* **100% Portable (bez instalace):** Celý engine je zabalený v jediném souboru `TAGE.exe`. Veškerá konfigurace (`tage.cfg`) i uložené pozice (`saves/`) se ukládají přímo do složky programu.
* **Integrovaný Script Editor (`Ctrl + F12`):** Psaní a úprava herních skriptů (`.tagesrc`) přímo za běhu hry, včetně sbalitelné **Osnovy sekcí (`☰`)**, živého **panelu Objektů a Proměnných (`{x}`)** (levý klik skočí na řádek, pravý klik vloží do kódu), průsvitného **barevného zvýraznění vnořených bloků**, náhledu barev po najetí myší, **zalamování řádků (`↩`)** s vizuálním označením zlomů, ukazatele pozice kurzoru (`Line / Col`), zvýrazňování syntaxe, kontextového našeptávače (`Ctrl + Space`), chytrého formátování (`Ctrl + Shift + F`, s podporou `ENDIF`, `ENDROLL` a zalamování odstavců v `"""`), živé kontroly chyb a vestavěné referenční příručky.
* **Live Inspector (`Ctrl + F11`):** Živý náhled a úprava herních proměnných, stavů místností, předmětů a inventáře při testování.
* **Flexibilní rozvržení a režimy zobrazení:** Podpora čistě textového režimu (`txt`), zobrazení obrázků vedle textu či nahoře (`side_r`, `side_l`, `top`), celoplošného pozadí (`bg`, `full`) i přepínání celého enginu mezi plnými barvami (`normal`), stupni šedi (`monochrome`) a tmavým nočním režimem (`night`).
* **Export grafů hry (`🗺 yEd`):** Jedním kliknutím vygeneruje dva `.graphml` diagramy pro **yEd / yEd Live** — kompletní logickou mapu příkazů, podmínek `IF` a vazeb `SET` (`*_logic_map.graphml`) i čistou geografickou mapu místností a cest (`*_world_map.graphml`).
* **Balíčkování pro hráče (`PACKAGE GAME (.tage)`):** Možnost zkompilovat a zašifrovat hru včetně všech obrázků, zvuků a písem do jediného distribučního souboru `.tage` s uzamčenými vývojářskými nástroji.
* **Podpora více monitorů:** Automatické zapamatování obrazovky, pozice a velikosti hlavního okna, Editoru i Inspektoru.

### 🚀 Rychlý start (Windows x64)

1. Stáhněte archiv **`TAGE_v1.1.0_Win64.zip`** ze sekce **[Releases](https://github.com/awe-s0me/tage/releases)**.
2. Rozbalte archiv do libovolné složky.
3. Spusťte **`TAGE.exe`**.

#### Struktura distribuční složky
```text
TAGE_v1.1.0/
├── TAGE.exe             # Hlavní program (engine + integrovaný editor)
├── TAGE_MANUAL_EN.md    # Kompletní anglická dokumentace a referenční příručka
├── TAGE_MANUAL_CZ.md    # Kompletní česká dokumentace a referenční příručka
├── README.md            # Stručný návod, klávesové zkratky a licence
├── tage.cfg             # Přenositelná konfigurace zvuku, oken a historie (vytvoří se automaticky)
└── games/               # Složka se hrami (launcher ji načítá automaticky)
```

### ⌨️ Klávesové zkratky

#### Ve hře

| Zkratka | Akce |
| :--- | :--- |
| **Mezerník / Klik** | Zrychlení výpisu textu / pokračování po pauze (`WAIT`) |
| **F5** | Rychlé uložení pozice (Quicksave) |
| **F6** | Rychlé načtení pozice (Quickload) |
| **Esc** | Systémové menu (Uložit, Načíst, Hlasitost, Restart, Konec) |

#### Vývojářské nástroje (pro otevřené soubory `.tagesrc`)

| Zkratka | Akce |
| :--- | :--- |
| **Ctrl + F12** | Otevřít / zavřít integrovaný Script Editor |
| **Ctrl + F11** | Otevřít / zavřít Live Inspector |
| **Ctrl + Space** | Vyvolat našeptávač příkazů v Editoru |
| **Ctrl + Shift + F** | Automatické formátování odsazení kódu v Editoru |
| **Ctrl + F / Ctrl + R** | Vyhledávání a nahrazování textu v Editoru |
| **Ctrl + Z / Ctrl + Y** | Zpět a Znovu v Editoru (tlačítka `↶` / `↷` s historií při podržení nebo pravém kliku) |


### 📖 Dokumentace

Kompletní návod pro tvorbu vlastních her, popis všech příkazů, sekcí (`[SETTINGS]`, `[OBJECTS]`, `[ROOM]`, `[ACTIONS]`) a příklady najdete v souboru **[TAGE_MANUAL_CZ.md](TAGE_MANUAL_CZ.md)** nebo anglicky v **[TAGE_MANUAL_EN.md](TAGE_MANUAL_EN.md)** (a přímo v Editoru po kliknutí na tlačítko **Help / Reference**).

### 🔗 Odkazy a kontakt

* **Web & Repozitář:** [https://github.com/awe-s0me/tage](https://github.com/awe-s0me/tage)
* **Hlášení chyb & Dotazy (Issues):** [https://github.com/awe-s0me/tage/issues](https://github.com/awe-s0me/tage/issues)
* **Stažení (Releases):** [https://github.com/awe-s0me/tage/releases](https://github.com/awe-s0me/tage/releases)
* **E-mail:** [tage@centrum.cz](mailto:tage@centrum.cz)

### 📄 Licence

**TAGE — Text Adventure Game Engine**  
Copyright © 2026 **awe-s0me**

1. **Engine (Freeware):** Spustitelný soubor `TAGE.exe` a přiložená dokumentace jsou poskytovány zdarma jako freeware. Můžete je volně stahovat, používat a šířit v nezměněné podobě. Není povoleno samotný engine prodávat, upravovat jeho spustitelný soubor ani jej zpětně dekompilovat.
2. **Hry vytvořené v TAGE:** Veškeré hry, skripty (`.tagesrc` / `.tage`), grafika a zvuky vytvořené uživateli zůstávají výhradním duševním vlastnictvím jejich autorů. Autoři mohou své hry distribuovat zdarma i **komerčně prodávat** a přibalit k nim nezměněný `TAGE.exe` bez jakýchkoli poplatků.
3. **Vyloučení záruky:** Software je poskytován „tak, jak je“, bez jakékoli záruky.

---

*Powered by [Godot Engine](https://godotengine.org) (MIT License).*
