> **[🇬🇧 English Manual](TAGE_MANUAL_EN.md)** | **[🇨🇿 Český manuál](TAGE_MANUAL_CZ.md)** | **[⬅️ Back to README](README.md)**

# TAGE ENGINE — UŽIVATELSKÝ A AUTORSKÝ MANUÁL (v1.2.0)
**Text Adventure Game Engine (LucasArts Edition)**

---

## KAPITOLA 1: Úvod — Co je TAGE a jak přemýšlí

Vítejte ve světě textových adventur. Pokud si pamatujete klasické hry z 80. a 90. let — od prvních textovek na osmibitových počítačích ZX Spectrum až po legendární grafické adventury studia LucasArts (*Monkey Island*, *Indiana Jones*, *Maniac Mansion*) — pak jste přesně doma.

**TAGE (Text Adventure Game Engine)** je herní engine postavený na jediné hlavní myšlence: **autor hry píše příběh, nikoliv programový kód.** Celá vaše hra, její pravidla, grafické rozložení, barvy, písma, hudba, filmové cutscény i logika hádanek jsou uloženy v jediném čitelném textovém souboru s příponou **`.tagesrc`**.

### Jak TAGE funguje pod kapotou?
1. **Žádné pevně zadrátované texty (100% Data-Driven):** Engine sám o sobě neobsahuje žádný příběh ani pevně daná slovesa. Všechna tlačítka ve spodním menu, všechny nadpisy i chybové hlášky si načítá z vašeho skriptu.
2. **Spouštění hry a Launcher:**
   * Pokud do složky `games/nazev_hry/` umístíte **jedinou hru**, engine ji po spuštění okamžitě rozběhne.
   * Pokud je her více (nebo žádná), otevře se **TAGE Launcher**, kde si hráč vybere hru ze seznamu, z historie naposledy hraných her, nebo si kliknutím na **Create a New Game** založí vlastní projekt.
3. **Dva formáty herního skriptu:**
   * **`.tagesrc` (Zdrojový skript):** Čitelný textový soubor, který můžete kdykoliv upravovat v vestavěném **Ctrl + F12 Editoru** a sledovat změny v **Ctrl + F11 Inspektoru**.
   * **`.tage` (Distribuční Release verze):** Zkompilovaný a zašifrovaný soubor pro vydání hry hráčům. V tomto režimu je Editor i Inspektor z bezpečnostních důvodů uzamčen a uložené pozice hráčů jsou šifrované.

### Pravidla odsazování, relativní tabulátory a kaskády
Struktura a vnořování příkazů v **TAGE** se řídí **relativním odsazením výhradně pomocí znaku Tabulátor (`\t`)**:

* **Pouze tabulátory, nikdy mezery:** K odsazování bloků na začátku řádku vždy používejte klávesu **Tab (`\t`)**. Odsazení mezerami engine neuznává jako změnu úrovně bloku (vestavěný Script Editor v TAGE tabulátory vkládá automaticky).
* **Relativní hloubka odsazení (`0..X`):** Nezáleží na tom, zda hlavní prvek sekce (např. objekt v `[OBJECTS]` nebo příkaz v `[COMMANDS]`) napíšete s `0`, `1` nebo `2` tabulátory — rozhodující je **rozdíl oproti nadřazenému řádku**:
  * Každý řádek odsazený **o 1 tabulátor hlouběji** než jeho rodič patří do jeho bloku.
  * Jakmile se odsazení vrátí na stejnou nebo menší úroveň, nadřazený blok se uzavře.
* **Explicitní ukončování podmínek a rolování (`ENDIF` a `ENDROLL`):** Podmínky `IF:` / `ELIF:` / `ELSE:` se uzavírají klíčovým slovem **`ENDIF`** a rolovací titulky `ROLL:` klíčovým slovem **`ENDROLL`**. Díky tomu dokáže automatický formátovač (`Ctrl + Shift + F`) kdykoliv spolehlivě zarovnat odsazení celého souboru.
* **Vnořené kaskády:** Stejný princip relativních tabulátorů platí napříč celým jazykem — pro vlastnosti objektů v `[OBJECTS]`, pro vnořené podmínky `IF:` / `ELSE:` / `ENDIF` v `[COMMANDS]` i pro bloky `SUBS:` a `ROLL:` / `ENDROLL` v cutscénách:

```text
[COMMANDS]
	# Úroveň 1: Spouštěcí příkaz hráče
	Otevři truhlu
		# Úroveň 2: Vnější podmínka
		IF: "truhla_odemcena == true"
			# Úroveň 3: Vnořená kaskáda uvnitř podmínky
			IF: "klic_v_truhle == true"
				SET: "klic_v_truhle = false"
				SET: "zlaty_klic = batoh"
				"V truhle jsi našel zlatý klíč!"
			ELSE:
				"Truhla je už prázdná."
			ENDIF
		ELSE:
			"Truhla je zamčená na těžký zámek."
		ENDIF
```

---

## KAPITOLA 2: Stavba herního skriptu (`.tagesrc`)

Herní skript se čte shora dolů a je rozdělen do přehledných sekcí uzavřených v hranatých závorkách `[NAZEV_SEKCE]`. Odsazení řádků pomocí tabulátorů (`Tab`) určuje, co patří pod jaký příkaz nebo podmínku.
Komentáře začínají znakem `#` nebo `//` a lze je psát na samostatný řádek i na konec řádku za příkaz (mimo bloky víceřádkového textu `"""`).

### Přehled všech sekcí v souboru:

1. **`[ABOUT]` (Volitelná vizitka hry)**
   Umísťuje se na úplný začátek souboru. Využívá ji Launcher a systémové menu (`Esc`), kde se `WEB` a `CONTACT` zobrazí jako klikací odkazy:
   ```text
   [ABOUT]
   	NAME: "Útěk z pevnosti"
   	GAME_VERSION: "1.0.0"
   	AUTHOR: "Jan Novák"
   	WEB: "https://example.com"
   	CONTACT: "jan@novak.cz"
   ```

2. **`[SETTINGS]` (Řídicí centrum hry)**
   Zde nastavujete rozměry okna, barvy, písma, rychlost psacího stroje a české texty rozhraní. Jedinou **povinnou položkou** je `START_ROOM` (místnost, ve které hra začíná).
   * `MENU_NPC_INK: "#hex"` — Globální barva pro názvy NPC postav (objekty s prefixem `npc_`) v pravém panelu i při zobrazení odkazu `[Jméno NPC]` v textu příběhu (výchozí `#ff79c6`).


3. **`[ACTIONS]` (Slovesa a přepínač postav v LucasArts menu)**
   Definuje tlačítka v levé spodní části obrazovky. Každému slovesu můžete přiřadit vlastní barvu (`ink=`) a styl (`style="bold"`, `"inverse"` nebo `"inverse bold"`). Speciální akce **`PLAYER: ""`** zobrazí jméno a barvu aktivní postavy a po kliknutí otevře přepínání postav:
   ```text
   [ACTIONS]
   	GO: "Jdi"
   		ink="#0099ee"
   		style="bold"
   	USE: "Použij"
   		ink="#e5c07b"
   		style="inverse bold"
   	PLAYER: ""
   		style="bold"
   ```

4. **`[OBJECTS]` (Hratelné postavy, inventáře, předměty a NPC)**
   Sjednocený registr všech objektů ve hře. Každý objekt začíná zápisem `id = "Viditelný název"` (na libovolné úrovni odsazení `0..X`) a pod ním má o tabulátor hlouběji své vlastnosti (`room`, `color`, `state`, `inventory`, `size`, `empty`, `full`):
   * **Hratelné postavy (`player_*`):** mají vlastní místnost (`room`), barvu (`color`), stav (`state = "enabled" | "disabled" | "unknown"`) a seznam kontejnerů (`inventory = "v_kapse", "opasek"`).
   * **Inventáře (kontejnery):** mají volitelnou kapacitu (`size`, bez uvedení = nekonečno) a vlastní hlášky pro prázdný (`empty`) a plný (`full`) stav.
   * **Předměty a NPC (`npc_*`):** mají výchozí polohu `room = "id_mistnosti"` (nebo název inventáře, případně `"hidden"`) a volitelnou individuální barvu `color = "#hex"` pro odkaz `[Název]` v textu příběhu. Pokud `color` neuvedete, engine automaticky použije globální barvu `MENU_NPC_INK` (pro ID začínající `npc_`) nebo `MENU_ITEMS_INK` (pro ostatní předměty).

   ```text
   [OBJECTS]
   	player_vezen = "Vězeň"
   		room = "startovni_cela"
   		color = "#4fc3f7"
   		state = "enabled"
   		inventory = "v_kapse", "opasek"

   	v_kapse = "V kapse"
   		size = 2
   		empty = "Kapsy máš prázdné."
   		full = "Do kapes už se nic dalšího nevejde."

   	opasek = "Opasek"

   	sekyratupa = "tupá sekyra"
   		room = "startovni_cela"
	npc_hlidac = "hlídač"
		room = "hlidany_blok"
		color = "#ffaa00"
   ```

5. **`[CUTSCENE: nazev_sceny]` (Filmové vsuvky a titulky)**
   Samostatné bloky pro intro, outro, rozhovory s titulky (`SUBS:`) nebo rolující texty (`ROLL:`). Spouštějí se příkazem `CUTSCENE_WINDOW: "nazev_sceny"`.

6. **`[ROOM: id_mistnosti]` (Jednotlivé lokace hry)**
   Každá místnost má volitelný lidský název **`TITLE:`** (zobrazuje se v okně Save/Load místo technického ID) a dvě podsekce:
   * **`[DESCRIPTION]`** — vykoná se pokaždé, když hráč do místnosti vstoupí.
   * **`[COMMANDS]`** — reakce na kliknutí hráče na slovesa, předměty a východy.

7. **`[ALL]` (Globální reakce napříč celou hrou)**
   Funguje stejně jako `[COMMANDS]`, ale příkazy v této sekci platí **v každé místnosti hry**. Engine vždy nejprve hledá shodu v `[COMMANDS]` aktuální místnosti, a teprve když ji tam nenajde, použije pravidlo z `[ALL]` (lokální reakce místnosti tak může globální pravidlo kdykoliv přebít):
   * **Předměty stále u sebe:** `Prozkoumej deník`, `Přečti mapu` — hráč si je může prohlédnout kdekoli po světě bez kopírování do všech místností.
   * **Kombinování věcí v inventáři:** `Použij brousek na tupou sekyru` — lze spojit v libovolné lokaci.
   * **Univerzální akce postavy:** `Zazpívej`, `Odpočiň si` (uvnitř lze přes `IF:` reagovat na konkrétní situace).

---

## KAPITOLA 3: Proměnné, paměť RAM a kouzlo hranatých závorek `[]`

V klasickém BASICu jste si museli proměnné předem hlídat. V **TAGE** funguje paměť hry (`herni_pamet`) jako živý a zcela otevřený zápisník.

### Proměnné není potřeba předem deklarovat!
Kdykoliv ve skriptu použijete novou proměnnou — ať už v podmínce `IF:` nebo v příkazu `SET:` — engine si ji **sám automaticky založí**:
* Pokud se na neznámou proměnnou zeptáte v podmínce (např. `IF: "dvere_odemceny == true"`), engine ji okamžitě založí s výchozí hodnotou **`"false"`**.
* Nemusíte tedy na začátku souboru vypisovat seznam desítek přepínačů. Stačí je rovnou používat.

### Vestavěné systémové proměnné
Engine při spuštění nové hry automaticky udržuje několik užitečných systémových proměnných a počítadel, která můžete kdykoliv číst v podmínkách, měnit přes `SET:` (u počítadel) i vypisovat v textu:
* **`step_counter`** — počítadlo kroků nebo tahů hráče (výchozí `0`).
* **`gold_counter`** — počítadlo peněz, zlaťáků nebo skóre (výchozí `0`).
* **`CURRENT_ROOM`** (nebo `AKTUALNI_MISTNOST`) — automaticky uchovává ID aktuální místnosti, ve které se hráč právě nachází (např. `"nadvori_hradu"`). Určeno ke čtení v podmínkách `IF:` / `ELIF:`.
* **`CURRENT_PLAYER`** (nebo `AKTUALNI_POSTAVA` / `PLAYER_ACTIVE`) — automaticky uchovává ID aktuálně ovládané hratelné postavy (např. `"player_hrdina"`). Určeno ke čtení v podmínkách `IF:` / `ELIF:`.
* **`play_time`** — celkový odehraný čas aktuální hry v celých sekundách (automaticky se zastaví v hlavním menu nebo během pauzy a ukládá se do pozice `.tagesav`).
* **`idle_time_elapsed`** — aktuální doba nečinnosti hráče v celých sekundách (vynuluje se při každém kliknutí myší nebo stisku klávesy).
* **`room_time_elapsed`** — počet celých sekund strávených v aktuální místnosti od posledního vstupu.

### Matematika, náhodná čísla a vestavěné funkce (`SET:`)
Příkaz `SET:` vyhodnocuje výrazy pomocí vestavěného enginu Godotu, takže v něm můžete kromě základního přiřazení a operátorů (`+=`, `-=`, `*=`, `/=`) používat i celou řadu užitečných funkcí:

* **Náhodná čísla:**
  * `randi_range(od, do)` — náhodné celé číslo včetně obou krajů (např. hod kostkou `randi_range(1, 6)`).
  * `randf_range(od, do)` — náhodné desetinné číslo v daném rozsahu (např. `randf_range(0.0, 1.0)`).
* **Omezení a porovnání hodnot (RPG statistiky):**
  * `clamp(hodnota, min, max)` — ohlídá, aby číslo nepřekročilo povolené meze (např. zdraví `0` až `100`).
  * `min(a, b)` / `max(a, b)` — vrátí menší nebo větší ze dvou čísel.
  * `abs(x)` — absolutní hodnota čísla (odstraní znaménko mínus).
* **Zaokrouhlování a mocniny:**
  * `round(x)` — zaokrouhlení na nejbližší celé číslo.
  * `floor(x)` — zaokrouhlení vždy dolů na celé číslo (užitečné např. u slev).
  * `ceil(x)` — zaokrouhlení vždy nahoru na celé číslo.
  * `sqrt(x)` / `pow(zaklad, exponent)` — druhá odmocnina a mocnina.
* **Text a převody typů:**
  * `str(hodnota)`, `int(hodnota)`, `float(hodnota)` — převod mezi textem, celým a desetinným číslem.
  * `len(text)` — vrátí počet znaků v textu.

**Praktické příklady v herním skriptu:**
```text
# Vyléčení lektvarem, ale maximálně do 100 životů (proměnnou nejprve založíme):
SET: "hp = 60"
SET: "hp = clamp(hp + randi_range(15, 30), 0, 100)"

# Výpočet slevy u obchodníka (zaokrouhleno dolů):
SET: "cena = floor(zakladni_cena * 0.8)"

# Náhodný hod kostkou (1 až 6):
SET: "hod_kostkou = randi_range(1, 6)"
```


### Zobrazování předmětů, postav a proměnných v textu (`[...]`)
Kdykoliv v běžném textu příběhu (v uvozovkách `"..."`) uzavřete slovo do **hranatých závorek `[...]`**, engine provede jednu ze dvou věcí:
* **Jde-li o objekt ze sekce `[OBJECTS]`** (můžete napsat ID `[sekyratupa]`, 1. pád `[tupá sekyra]` i libovolně vyskloňovaný tvar `[tupou sekyru]`, `[hlídače]` — engine spáruje první 3 znaky bez diakritiky):
  * Engine závorky odstraní a **automaticky název obarví barvou předmětu (`MENU_ITEMS_INK`), NPC (`MENU_NPC_INK`) nebo aktivní/jiné postavy**!
* **Jde-li o proměnnou v paměti RAM nebo vlastnost objektu** (např. `[gold_counter]`, `[player_duch.state]` nebo `[batoh.size]`):
  * Engine závorky nahradí **aktuální hodnotou** této proměnné či vlastnosti (např. `"Máš u sebe [gold_counter] zlaťáků."` se vypíše jako *„Máš u sebe 10 zlaťáků.“*).
* **Zvýrazňování východů a směrů v textu (`{...}`):**
  * Kdykoliv v textu uzavřete směr nebo název cesty do **složených závorek `{...}`** (např. `"Na {sever} vede úzká stezka"` nebo `"až k {severní věži}"`), engine závorky odstraní a text obarví barvou **`MENU_EXITS_INK`** (stejnou barvou, jakou mají východy v menu po kliknutí na sloveso pohybu).
  * Globální přepínače **`HIGHLIGHT_ITEMS`** a **`HIGHLIGHT_EXITS`** (`"on"` / `"off"`) umožňují zvýrazňování v textu kdykoliv vypnout, a aktivní **`DISPLAY_MODE`** (`"monochrome"` nebo `"night"`) se automaticky propíše do barev textu, menu i obrázků.
* **Předměty a NPC (`npc_*`):** mají výchozí polohu `room = "id_mistnosti"` (nebo název inventáře, případně `"hidden"`) a volitelnou individuální barvu `color = "#hex"` pro odkaz `[Název]` v textu příběhu. Pokud `color` neuvedete, engine automaticky použije globální barvu `MENU_NPC_INK` (pro ID začínající `npc_`) nebo `MENU_ITEMS_INK` (pro ostatní předměty).

### Dynamické změny objektů, postav, inventářů a akcí přes tečkovou notaci (`SET:` a `IF:`)
Pomocí tečkové notace (`objekt.vlastnost`) můžete za běhu hry číst (v `IF:`) i měnit (v `SET:`) vlastnosti předmětů, NPC, postav, inventářů i akcí v menu:
* **Předměty a NPC:**
  * `SET: "stary_klic.room = v_kapse"` (nebo `hidden`, `id_mistnosti`) a `IF: "stary_klic.room == startovni_cela"` — přehledné oddělení polohy objektu od běžných stavových proměnných (zkrácený zápis `stary_klic = v_kapse` funguje i nadále).
  * `SET: "stary_klic.name = Zlatý klíč"` a `SET: "npc_hlidac.color = #00ff00"` — dynamická změna názvu a barvy objektu za běhu hry.
* **Odemčení a přepnutí postavy:**
  * `SET: "player_zlodej = enabled"` (nebo `player_zlodej.state = enabled`, `disabled`, `unknown`) — při odemčení jiné postavy začne tlačítko aktivní postavy v menu **jemně pulzovat**, dokud ho hráč neotevře.
  * `SET: "PLAYER_ACTIVE = player_krysar"` — okamžité předání řízení jiné postavě přímo ze skriptu (např. v rozhovoru).
  * `SET: "player_vezen.inventory = v_kapse, opasek, batoh"` — změna inventářů postavy za běhu hry.
* **Kapacita a stav inventáře (protržení a spravení batohu):**
  * `SET: "batoh.size = 0"` — zmenší kapacitu na `0` (všechny přebytečné věci **automaticky vypadnou na zem** do aktuální místnosti; při odečítání `-=` se hodnota nikdy nedostane pod `0`).
  * `SET: "batoh.size = infinite"` — nastaví neomezenou kapacitu.
  * `SET: "batoh.name = Děravý batoh"`, `SET: "batoh.empty = ..."`, `SET: "batoh.full = ..."` — dynamická změna názvu a hlášek kontejneru.
* **Akční tlačítka v menu (`[ACTIONS]`):**
  * `SET: "LOOK.ink = #ff5555"`, `SET: "USE.style = inverse bold"`, `SET: "GO.text = Běž"` — dynamická změna barvy, stylu nebo textu slovesa za běhu hry.

> **Důležité pravidlo pro názvy proměnných:** Tečka (`.`) je v TAGE vyhrazená **pouze** pro vlastnosti objektů a akcí (`room`, `name`, `color`, `state`, `inventory`, `size`, `empty`, `full`, `ink`, `style`, `text`). Pro vlastní herní proměnné a statistiky (např. zdraví, síla, reputace) používejte vždy **podtržítko** (např. `player_hero_hp = 100`), aby bezchybně fungovaly matematické výpočty (`+=`, `clamp(...)`) i podmínky `IF:`.

---

## KAPITOLA 4: Jak funguje Fuzzy Search a skloňování v `[COMMANDS]`

Jednou z největších předností enginu **TAGE** je, že vás jako autora nenutí psát nepřirozené robotické příkazy typu `POUZIJ BROUSEK TUPA SEKYRA`. Spouštěcí řádky v sekci `[COMMANDS]` (a `[ALL]`) píšete **přirozenou češtinou a bez uvozovek**.

### Jednofázové a dvoufázové příkazy
* **Jednofázový příkaz** (sloveso + 1 předmět nebo směr):
  ```text
  Prozkoumej tupou sekyru
  	"Je to stará a úplně tupá sekyra."
  ```
* **Dvoufázový příkaz** (sloveso + 1. předmět + předložka + 2. předmět):
  ```text
  Použij brousek na tupou sekyru
  	"Přejel jsi brouskem po ostří."
  ```
  *Jak to funguje při hraní:* Když hráč klikne na sloveso **Použij** a poté na **brousek**, engine v paměti zjistí, že ve scénáři existuje delší věta začínající na *„Použij brousek...“*. Vypíše na příkazovou lištu `> Použij brousek na ...` a vyčká, až hráč klikne na druhý předmět (**tupá sekyra**).

### Kouzlo 3znakových kořenů a ignorování předložek
V sekci `[OBJECTS]` máte předmět zapsaný v 1. pádě jako `"tupá sekyra"`, ale ve větě v `[COMMANDS]` píšete ve 4. pádě `Prozkoumej tupou sekyru`. Engine si s tím poradí zcela automaticky:
1. Odstraní diakritiku a převede slova na malá písmena (`tupá` → `tupa`, `tupou` → `tupou`).
2. Porovná **první 3 znaky slovního kořene** (`tup` == `tup`, `sek` == `sek`) — takže spolehlivě spojí všechny pády českého jazyka.
3. Ignoruje předložky a spojky (`na`, `do`, `s`, `se`, `k`, `ke`, `o`, `v`, `ve`, `z`, `ze`, `u`, `pro`, `pod`, `nad`, `před`, `za`, `a`, `i`), takže fungují jak vazby s předložkou (`Použij brousek na tupou sekyru`), tak bez předložky (`Dej buráky Šimpimu`, `Dej kafe Medvědovi Béďovi`).
4. Při kliknutí hráče na `[tupá sekyra]` dokonce automaticky přebere vyskloňovaný tvar přímo z vašeho scénáře a na lištu vypíše hezky česky `> Prozkoumej tupou sekyru`.

### Východy a chůze (`GO` / `Jdi`)
Pokud hráč klikne na sloveso chůze (např. **Jdi**), prostřední panel předmětů se automaticky přepne na **seznam východů (`TEXT_TAB_EXITS`)**. Engine projde v aktuální místnosti všechny řádky začínající slovem `Jdi ` (např. `Jdi na východ`, `Jdi do věže`) a vygeneruje z nich klikací tlačítka `[na východ]`, `[do věže]`.

* **Podmíněné východy a dynamické příkazy:** Libovolný východ (`Jdi ...`) nebo příkaz v `[COMMANDS]` či `[ALL]` můžete přímo obalit podmínkou `IF:` / `ELIF:` / `ELSE:`. Dokud podmínka není splněna, východ se v panelu **Východy:** vůbec nezobrazí a příkaz je neaktivní:
  ```text
  [COMMANDS]
  	IF: "brana_otevrena == 1"
  		Jdi na nádvoří
  			GOTO: "nadvori_hradu"
  	ENDIF
  ```
* **Časované události (`ON_IDLE` a `ON_TIMER`):** Speciální bloky v `[COMMANDS]` (pro konkrétní místnost) nebo v `[ALL]` (globálně), které engine spustí automaticky po uplynutí nastaveného času v sekundách:
  * **`ON_IDLE`:** Spustí se po `IDLE_TIME` sekundách nečinnosti hráče (resetuje se při kliknutí nebo stisku klávesy). Ideální pro vtipné poznámky postavy při čekání nebo nápovědu.
  * **`ON_TIMER`:** Spustí se po `ROOM_TIMER` sekundách od vstupu do místnosti (ideální pro časové hádanky, tikající bombu nebo příchod stráže).
  ```text
  [DESCRIPTION]
  	ROOM_TIMER: 20

  [COMMANDS]
  	ON_TIMER
  		"Čas vypršel! Strážný tě načapal při činu."
  		GOTO: "vezeni"

  	ON_IDLE
  		"[color=#7dff00]'Haló, je tam u klávesnice ještě někdo?'[/color]"
  ```

### Rozbalovací akordeon inventáře a více postav v menu
* **Rozbalovací kontejnery (`Inventář:`):** V pravé části spodního panelu vidí hráč své přidělené inventáře v barvě aktivní postavy:
  * **Sbalený inventář:** `▸ V kapse (1/2)` (u neomezeného inventáře jen `▸ Opasek`). Pokud do sbaleného kontejneru přibude nový předmět, záhlaví ztuční a **pulzuje jasem**, dokud na něj hráč neklikne.
  * **Rozbalený inventář:** `▾ V kapse (1/2)` s odsazeným seznamem uložených předmětů (nový předmět pulzuje 5 sekund) nebo hláškou prázdného kontejneru.
  * **Nově objevené předměty v místnosti (`Poblíž:`):** Pokud při akci hráče (`[COMMANDS]` / `[ALL]`) nebo časovači (`ON_TIMER` / `ON_IDLE`) přibude v aktuální místnosti nový předmět či postava (např. po rozbití objektu nebo vysypání z batohu), jeho název v levém sloupci rovněž ztuční a **5 sekund pulzuje**, aby jej hráč nepřehlédl (při běžném příchodu do místnosti přes `GOTO` nepulzuje).
  * Pokud postava nemá přidělený žádný `inventory`, celá sekce `Inventář:` se u ní skryje.
* **Přepínání postav (`PLAYER: ""`) a barva příkazů:** Pokud je v `[ACTIONS]` definováno `PLAYER: ""`, zobrazuje se v mřížce sloves jméno a barva aktivní postavy. Po kliknutí nabídne v pravém sloupci ostatní známé postavy (`enabled` i zašedlé `disabled`, zatímco postavy se stavem `unknown` v přepínači nejsou, ale v seznamu `Poblíž:` v místnosti zůstávají viditelné). Při přepnutí postavy engine automaticky vypíše hlášku `TEXT_MSG_PLAYER_SWITCH` (výchozí `"Playing as {player}"`) v barvě nové postavy; stejnou barvu přebírá i skládaný a odeslaný příkaz (pokud není přebita barvou `ink` konkrétní akce).
---

## KAPITOLA 5: Psací stroj, iniciály, grafika a přechody (`FADE_IN` / `FADE_OUT`)

### Přímé formátování textu (BBCode a HTML značky)
Uvnitř libovolného textu příběhu (`"..."` nebo `""" ... """`) můžete kombinovat základní HTML značky (které engine automaticky převádí na BBCode) i přímé BBCode značky Godotu:

#### Řezy písma (HTML i BBCode zápis)
* **Tučné písmo:** `<b>tučný text</b>` nebo `[b]tučný text[/b]`
* **Kurzíva:** `<i>kurzíva</i>` nebo `[i]kurzíva[/i]`
* **Podtržení:** `<u>podtržený text</u>` nebo `[u]podtržený text[/u]`
* **Přeškrtnutí:** `[s]přeškrtnutý text[/s]`
* **Kombinace řezů:** `<b><i>tučná kurzíva</i></b>` nebo `[b][i]tučná kurzíva[/i][/b]`

#### Barvy a zvýraznění textu (BBCode zápis)
* **Vlastní barva textu:** `[color=#ff5555]červený text[/color]` *(hexadecimální kód barvy se píše **bez uvozovek**)*.
* **Podbarvení pozadí slov:** `[bgcolor=#333333]zvýrazněný text[/bgcolor]`
* **Kombinace barvy a tučného písma:** `<b>[color=#e5c07b]Zlatý nápis[/color]</b>`

#### Zalomení řádku a zarovnání
* **Nový řádek uvnitř jednoho odstavce:** `<br>` (nebo `<p>`)
* **Zarovnání textu:** `[center]text na střed[/center]`, `[right]text doprava[/right]`

#### Dynamické objekty a proměnné (`[...]`)
* **Odkaz na objekt ze sekce `[OBJECTS]`:** `[nazev_objektu]` nebo vyskloňovaný tvar `[zlatou minci]` — engine závorky odstraní a slovo automaticky obarví barvou předmětu, NPC nebo postavy.
* **Výpis proměnné z paměti:** `[gold_counter]` — nahradí se aktuální hodnotou proměnné.

```text
"""
Na kamenné desce je vyrytý <b>[color=#e5c07b]prastarý nápis[/color]</b>:<br>
<i>„Kdo vstoupí do [temné chodby] bez [pochodně], ten už nenajde cestu zpět.“</i>

[center][color=#ff5555]*** KONEC PRVNÍ KAPITOLY ***[/color][/center]
"""
```

### Režimy psacího stroje (`TEXT_WRITE_MODE` a `TEXT_WRITE_SPEED`)
Texty v uvozovkách `"..."` se vypisují do konzole příběhu. Rychlost a styl výpisu řídí dva parametry:
* **`TEXT_WRITE_MODE`:**
  * `"characters"` — postupné psaní po jednotlivých písmenech.
  * `"words"` — plynulé psaní po celých slovech *(výchozí)*.
  * `"sentences"` — dávkování po celých větách (ukončených `.`, `?`, `!`).
  * `"pages"` — okamžité zobrazení celého odstavce najednou bez čekání.
* **`TEXT_WRITE_SPEED`:** Prodleva v sekundách mezi jednotlivými kroky (doporučený rozsah **`0.0` až `1.0`**; hodnota `0.0` vypíše text okamžitě).

* **Ovládání hráčem během animace:**
  * Kliknutím myší do textového okna nebo stiskem **Mezerníku / Enteru** hráč okamžitě dokončí právě vypisovaný odstavec (nebo potvrdí přechod na další stránku v režimu `"pages"`).

```text
[SETTINGS]
	TEXT_WRITE_MODE: "pages"
	TEXT_WRITE_SPEED: "0.03"
```

### Knižní iniciála (`INITIAL:`)
Chcete-li uvést kapitolu nebo popis místnosti velkým ozdobným prvním písmenem přes několik řádků (jako ve staré kronice), napište před odstavec příkaz `INITIAL:`:
* **Syntax:** `INITIAL: <počet_řádků 2..6> [slot_písma] ["#hex_barva"] [b|i|bi]`
* **Příklad:**
  ```text
  INITIAL: 3 3 "#e5c07b"
  "Sedíš na vlhké slaměné palandě v chladné kamenné cele..."
  ```
* Iniciála je **jednorázová** (platí jen pro bezprostředně následující odstavec) a automaticky přebírá tučné písmo (`<b>`) i kurzívu (`<i>`), pokud jimi odstavec začíná. *(Poznámka: V rolovacích titulcích `ROLL:` se iniciála ignoruje).*

### Obrázky a rozložení obrazovky (`LAYOUT`, `IMAGE`, `IMAGE_MODE`)
* **`LAYOUT: "<režim> [posuvník]"`** Určuje, kde se zobrazí obrázek místnosti a jak se má chovat svislý posuvník textové konzole:
  * **Režimy rozložení:**
    * `"txt"` — čistě textová hra bez obrázků *(výchozí)*.
    * `"side_r"` — text vlevo (65 %), obrázek vpravo (35 %).
    * `"side_l"` — obrázek vlevo (35 %), text vpravo (65 %).
    * `"top"` — obrázek v horní třetině obrazovky (33 %), text pod ním.
    * `"bg"` — obrázek přes celou horní scénu přímo pod textem příběhu.
    * `"full"` — obrázek přes celé herní okno i pod poloprůhledným spodním menu.
  * **Volitelný parametr posuvníku (oddělený mezerou):**
    * *(výchozí bez parametru)* — posuvník má trvale vyhrazený prostor (`always`), takže při zaplnění okna během psaní nedochází k přeskládání zalomení řádků (důležité zejména u iniciál).
    * `"auto"` — posuvník se zobrazí až ve chvíli, kdy text přesáhne výšku okna (např. `LAYOUT: "txt auto"`).
    * `"noscroll"` — posuvník je zcela skrytý (např. `LAYOUT: "bg noscroll"`; text lze stále posouvat kolečkem myši).
* **`IMAGE: "cesta/k/obrazku.png"`** — Načte ilustraci do aktivního rozložení (nebo do pozadí cutscény). Zápis `IMAGE: ""` obrázek ze scény odstraní.
* **`IMAGE_MODE:`** `"scale"` (roztáhnout), `"fit"` (zachovat poměr stran), `"crop"` (vyplnit s ořezem), `"center"` (1:1 na střed).

### Plynulé stmívání a rozsvícení (`FADE_OUT` a `FADE_IN`)
Engine používá **dvě nezávislé přechodové vrstvy** — jednu pro samotné okno příběhu (`okno_historie`) a druhou pro celé herní okno včetně menu (`full`):
* **Syntax:** `FADE_OUT: <sekundy> ["#hex_barva"] [full] [async]` (a stejně pro `FADE_IN:`)
* **Výchozí barva z `PAPER` a automatický přenos z cutscény:** Pokud nezadáte vlastní barvu (např. `"#000000"` nebo `"#ffffff"` pro bílý záblesk), engine automaticky použije aktuální barvu pozadí **`PAPER`**. Pokud cutscéna skončí s jinou barvou `PAPER`, než má cílová místnost, engine tuto barvu plynule přenese na přechodovou vrstvu (a první `FADE_IN` bez zadané barvy ji automaticky převezme), takže přechod proběhne bez probliknutí.
* **Stavová opona přes `CLS` a `GOTO`:** Opona zatažená přes `FADE_OUT` zůstává zatažená i po vykonání `CLS` nebo přechodu `GOTO` do jiné místnosti, dokud ji nezvednete příkazem `FADE_IN` (automaticky se vynuluje pouze při načtení uložené pozice nebo restartu hry). Pokud je opona už zvednutá, další `FADE_IN` se bezpečně ignoruje bez probliknutí.
* **Parametr `full`:** Zatmí/rozsvítí **celé okno i s menu** (bez `full` se zatmí pouze plocha textu příběhu).
* **Parametr `async`:** Spustí přechod na pozadí **souběžně s psacím strojem** (skript na konec animace nečeká), takže se text vynořuje přímo během psaní.

### Písma a správa slotů (`FONT_SLOT_1..X`, `FONT:`, `MENU_FONT`)
**TAGE** umožňuje registrovat **neomezený počet písem** (`FONT_SLOT_1` až `FONT_SLOT_X`) v sekci `[SETTINGS]` a pak je kdykoliv během příběhu i v cutscénách přepínat jedním číslem.

#### Registrace písem v `[SETTINGS]`
Do slotu můžete zapsat buď **relativní cestu k souboru písma** (`.ttf` nebo `.otf` ve složce hry), nebo **systémové písmo operačního systému s předponou `sys:`** (např. `sys:Georgia`, `sys:Consolas`, `sys:Monospace`, `sys:Arial`). Na konec řetězce můžete volitelně připsat mezeru a **výchozí velikost v pixelech**:

```text
[SETTINGS]
	# Vlastní soubory písem ze složky hry (nikdy nepoužívejte res://):
	FONT_SLOT_1: "fonts/CascadiaCode-Regular.ttf"
	FONT_SLOT_2: "fonts/Tinos-Regular.ttf 22"
	FONT_SLOT_3: "fonts/PetitFormalScript-Regular.ttf 26"

	# Systémová písma operačního systému (vždy s předponou sys:):
	FONT_SLOT_4: "sys:Monospace 20"
	FONT_SLOT_5: "sys:Georgia 18"

	# Výchozí písmo a velikost pro spodní ovládací menu (slovesa, inventář, východy):
	MENU_FONT: "2"
	MENU_FONT_SIZE: "18"
```

#### Přepínání písem uvnitř příběhu (`FONT:`)
V sekcích `[DESCRIPTION]`, `[COMMANDS]` i `[CUTSCENE]` přepnete aktivní písmo příkazem `FONT: "<číslo_slotu>"` (platí pro všechny následující odstavce, dokud ho znovu nezměníte):

```text
[ROOM: knihovna]
	[DESCRIPTION]
		FONT: "2"
		"Na dubovém stole leží otevřená stará kronika. Na zažloutlém pergamenu stojí krasopisným písmem:"
		FONT: "3"
		"„Kdo hledá klíč ke sklepení, nechť otočí třetí svícen na severní stěně.“"
		FONT: "1"
		"Poznamenal jsi si tuto zprávu do svého zápisníku."
```

### Víceřádkové bloky textu (`""" ... """`)
Pro delší vyprávění, dopisy, kroniky nebo úvody kapitol nemusíte každý odstavec uzavírat do samostatných uvozovek `"..."`. Místo toho můžete celý blok textu uzavřít mezi **trojité uvozovky `"""`** (vždy na samostatných řádcích):

* **Víceřádkové texty (`"""`):** Konec řádku v bloku se bere jako mezera (věty plynule navazují). **Jeden prázdný řádek** ukončí odstavec a začne nový hned na dalším řádku, zatímco **dva prázdné řádky** vloží viditelný volný řádek mezi odstavci.
* **Plná podpora formátování:** Uvnitř trojitých uvozovek normálně fungují iniciály (`INITIAL:` platí pro první odstavec bloku), psací stroj (`TEXT_WRITE_MODE`), české uvozovky (`CZECH_QUOTES`), BBCode (`<b>`, `<i>`) i barevné odkazy na předměty a proměnné (`[predmet]`, `[promenna]`).

```text
[ROOM: stara_knihovna]
	TITLE: "Zaprášená knihovna"
	[DESCRIPTION]
		FONT: "2"
		INITIAL: 3 3 "#e5c07b"
		"""
		Vysoké dubové regály sahají až ke klenutému stropu a vzduch je prosycený vůní starého pergamenu a vosku. Na prostředním čtecím pultu leží otevřená [těžká kronika].

		U krbu v rohu místnosti podřimuje starý [knihovník] a na stolku vedle něj leží [mosazný klíč].
		"""
```

---

## KAPITOLA 6: Filmové cutscény (`[CUTSCENE]`), titulky (`SUBS`), rolování (`ROLL`) a zvuk

Cutscény jsou samostatné bloky `[CUTSCENE: nazev]`, které zakryjí horní scénu a přehrají filmovou sekvenci. Spouštějí se příkazem **`CUTSCENE_WINDOW: "nazev"`**.

### Filmové titulky (`SUBS:`)
Zobrazují vycentrované řádky titulků s volitelným prolínáním (`fade_sec`) a kontrastním pruhem pod textem (`BG:`):
```text
[CUTSCENE: intro]
	PAPER: "#0b0c10"
	IMAGE: "obrazky/pevnost_noc.png"
	SUBS: "mid" 0.4
		INK: "#ffff00"
		BG: "#121212"
		FONT: "3"
		"Procitáš za chladného úsvitu roku 2026."
		WAIT: 2.5
		"Z chodby slyšíš těžké kroky stráží."
		WAIT: 2.5
		CLS
```
* Pozice `"low"` umístí titulky k dolnímu okraji scény, `"mid"` přesně na střed.

### Filmové cutscény (`[CUTSCENE]`) vs. běžné místnosti (`[ROOM]`)
V **TAGE** mají oba bloky jasně oddělenou roli:

* **`[CUTSCENE: _nazev]` (filmová overlay vsuvka):** Slouží jako vložená filmová scéna vyvolaná uprostřed hry (`CUTSCENE_WINDOW: "_nazev"`). Cutscéna dočasně pozastaví a překryje aktuální místnost vlastní vrstvou s pozadím (`PAPER:`) a obrázkem (`IMAGE:`), přes který se promítají filmové titulky (**`SUBS:`**) nebo závěrečné/úvodní rolující titulky (**`ROLL:`**). Po skončení cutscény se overlay automaticky uklidí a hra pokračuje přesně tam, kde byla pozastavena.
* **`[ROOM: nazev]` (knižní a interaktivní scény):** Pro klasické úvodní kapitoly, dlouhé stránkované texty s iniciálou (`INITIAL:`), střídání celoobrazovkového obrázku s textem (`LAYOUT:`, `IMAGE:`, `WAIT: 0`, `CLS`) a veškeré herní lokace používejte vždy standardní **`[ROOM]`**.

Příkaz **`ROLL: <rychlost_px_s> [šířka_px|šířka%]`** nechá text plynule odrolovat zdola nahoru (ideální pro úvodní příběh ve stylu *Star Wars* nebo závěrečné titulky):
* Volitelný druhý parametr omezí šířku vycentrovaného sloupce (např. `ROLL: 45 60%` nebo `ROLL: 45 500`).
* Uvnitř bloku `ROLL:` můžete kromě formátovaného textu (`<b>`, `<i>`, `[b]`, `[i]`) vložit i **logo hry** příkazem **`IMAGE: "obrazky/logo.png" 280`**.

### Hudba a zvukové efekty (`PLAY_MUSIC`, `STOP_MUSIC`, `PLAY_SOUND`)
**TAGE** podporuje přehrávání hudby na pozadí i jednorázových zvukových efektů (formáty `.ogg`, `.mp3`, `.wav`). Všechny cesty se zadávají **relativně ke složce hry** (bez `res://`).

#### `PLAY_MUSIC: "<cesta>" [hlasitost 0-100] [once]`
Spustí hudební podkres na pozadí (s automatickým 1,5s plynulým prolínáním *crossfade*). Volitelné parametry se píší za cestu oddělené mezerou:
* **`<0-100>`** — hlasitost skladby v procentech (výchozí `100`).
* **`once`** (nebo `noloop`) — přehraje skladbu pouze jednou (bez uvedení se opakuje ve smyčce).

#### `STOP_MUSIC: [sekundy]`
Zastaví aktuálně hrající hudbu na pozadí s plynulým ztišením (*fade-out* běží automaticky na pozadí a nebrzdí text):
* **`<sekundy>`** — délka ztišení v sekundách (výchozí `1.5`, hodnota `0` vypne hudbu okamžitě).

#### `PLAY_SOUND: "<cesta>" [hlasitost 0-100]`
Přehraje jednorázový zvukový efekt souběžně s hudbou na pozadí, aniž by ji přerušil:
* **`<0-100>`** — hlasitost efektu v procentech (výchozí `100`).

```text
[ROOM: tajemny_les]
	TITLE: "Temný hvozd"
	[DESCRIPTION]
		# Spustí lesní atmosféru ve smyčce na 80 % hlasitosti:
		PLAY_MUSIC: "sounds/lesni_vitr.ogg" 80
		"Vstoupil jsi pod klenbu starých dubů. V korunách stromů hučí vítr."

	[COMMANDS]
		Použij ostrou sekyru na strom
			# Jednorázový zvuk úderu sekyry na 90 % hlasitosti (hudba lesa hraje dál):
			PLAY_SOUND: "sounds/sekyra_uder.wav" 90
			"Zasekl jsi sekyru hluboko do kůry!"

		Jdi do jeskyně
			# Plynulé ztišení venkovní hudby během přechodu do podzemí:
			STOP_MUSIC: 1.5
			GOTO: "hluboka_jeskyne"
```

---

## KAPITOLA 7: Kompletní referenční tabulka nastavení `[SETTINGS]` a příkazů

### Parametry v sekci `[SETTINGS]`

| Klíč | Popis a povolené hodnoty | Výchozí hodnota |
| :--- | :--- | :--- |
| **`START_ROOM`** | **POVINNÉ.** ID místnosti, ve které hra začíná. | *(žádná — povinné)* |
| **`WINDOW_SCREEN`** | Rozměry a chování okna: `"šířka výška režim"` (`fixed`, `resizible`, `full`). | `"1280 720 fixed"` |
| **`WINDOW_TITLE`** | Název hry zobrazený v horní liště okna. | `"TAGE - Text Adventure Game Engine"` |
| **`WINDOW_ICON`** | Relativní cesta k vlastní ikoně hry ve složce hry (`.png`, `.ico`, `.webp`) — přepíše výchozí ikonu enginu TAGE v horní liště okna a na hlavním panelu (stejný soubor se zobrazí i jako miniatura hry v Launcheru). | *(výchozí ikona TAGE)* |
| **`GAME_VERSION`** | Verze hry — doporučuje se zadávat přímo v sekci [ABOUT], ale funguje i v [SETTINGS] (ověřuje se při načítání savů `.tagesav`). | `"1.0.0"` |
| **`GAME_ENCRYPTED`** | `"on"` / `"off"` — Šifruje uložené pozice a uzamkne F12 Editor pro vydání. | `"off"` |
| **`LAYOUT`** | Rozložení scény: `"txt"`, `"bg"`, `"full"`, `"top"`, `"side_r"`, `"side_l"`. | `"txt"` |
| **`IMAGE_MODE`** | Škálování obrázku: `"scale"`, `"fit"`, `"crop"`, `"center"`. | `"scale"` |
| **`INK`** | Barva písma příběhu (hex kód `#RRGGBB` nebo název). | `"#e0e0e0"` |
| **`BG`** | Barva podbarvení řádků textu (`#RRGGBB`, `#RRGGBBAA` nebo `"transparent"`). | `"transparent"` |
| **`PAPER`** | Barva pozadí herního papíru (v režimech `bg` a `full` se ignoruje). | `"#1a1a1a"` |
| **`MENU_BG`** | Barva pozadí spodního LucasArts panelu. | `"#121212"` |
| **`MENU_INK`** | Základní barva písma a nadpisů v menu. | `"#e0e0e0"` |
| **`MENU_ACTIONS_INK`** | Výchozí barva tlačítek sloves. | `"#4fc3f7"` |
| **`MENU_ITEMS_INK`** | Barva klikacích předmětů v menu i v textu příběhu. | `"#ffb74d"` |
| **`MENU_NPC_INK`** | Barva názvů NPC postav (`npc_*`) v menu i v textu příběhu. | `"#ff79c6"` |
| **`MENU_EXITS_INK`** | Barva východů v menu (`Exits:`) i v textu příběhu označených složenými závorkami `{východ}`. | `"#4fc3f7"` |
| **`DISPLAY_MODE`** | Režim zobrazení celého enginu: `"normal"` (plné barvy), `"monochrome"` (stupně šedi, saturace 0), `"night"` (tmavý noční režim do modra). Lze měnit i za běhu hry přes `SET:`. | `"normal"` |
| **`HIGHLIGHT_ITEMS`** | `"on"` / `"off"` — Globálně zapíná nebo vypíná barevné zvýraznění `[předmětů]` a `[NPC]` v textu. | `"on"` |
| **`HIGHLIGHT_EXITS`** | `"on"` / `"off"` — Globálně zapíná nebo vypíná barevné zvýraznění `{východů}` v textu. | `"on"` |
| **`MENU_SYSTEM_INK`** | Barva systémových tlačítek (*Save, Load, Restart, Quit*) a východů. | `"#81c784"` |
| **`MENU_BORDER_INK`** | Barva rámečků tlačítek v menu. | *(barva tlačítka)* |
| **`MENU_HOVER_INK`** | Barva zvýraznění tlačítka po najetí myší. | `"#ffff00"` |
| **`MENU_HOVER`** | Barva zvýraznění tlačítka při najetí myší: `"<#hex|player> [complementary|analogous]"` (přepíše `MENU_HOVER_INK`). | *(bere `MENU_HOVER_INK`)* |
| **`CMD_INK_OVERRIDE`** | `"on #hex"` / `"off"` — Přebije vícebarevný skládaný příkaz jednou barvou. | `"off"` |
| **`FONT_SLOT_1..X`** | Registrace písma do slotu `1` až `X`: `"cesta/pismo.ttf [velikost]"`. | *(systémové písmo)* |
| **`FONT`** | Aktivní slot písma pro text příběhu (`1` až `9`). | `"1"` |
| **`MENU_FONT`** | Aktivní slot písma pro spodní LucasArts menu (`1` až `9`). | `"1"` |
| **`MENU_FONT_SIZE`** | Velikost písma tlačítek v menu v pixelech (`10` až `32`). | `"16"` |
| **`MENU_ACTIONS_COLUMNS`** | Počet sloupců sloves v levé části menu (`1` až `6`). | `"3"` |
| **`TEXT_WRITE_MODE`** | Režim psacího stroje: `"characters"`, `"words"`, `"sentences"`, `"pages"`. | `"words"` |
| **`TEXT_WRITE_SPEED`** | Prodleva kroku psacího stroje v sekundách (`0.0` až `1.0+`). | `"0.02"` |
| **`CZECH_QUOTES`** | `"on"` / `"off"` — Převádí apostrofy `'slovo'` na české uvozovky `„slovo“`. | `"on"` |
| **`TYPO_BIND_WORDS`** | Seznam předložek svazovaných pevnou mezerou (nebo `"off"`). | `"v s z k o u a i..."` |
| **`TEXT_MSG_SAVED`** | Hláška po uložení hry (podporuje značku `{slot}`). | `"Game saved successfully. [{slot}]"` |
| **`TEXT_MSG_LOADED`** | Hláška po načtení hry (podporuje značku `{slot}`). | `"Game loaded successfully. [{slot}]"` |
| **`TEXT_MSG_QUICKSAVED`** | Hláška po rychlém uložení `F5` (podporuje značku `{slot}`). | `"Quick save completed: [{slot}]"` |
| **`TEXT_MSG_QUICKLOADED`** | Hláška po rychlém načtení `F6` (podporuje značku `{slot}`). | `"Quick load completed: [{slot}]"` |
| **`CLS_AFTER_GOTO_MOVE`** | `"on"` / `"off"` — Automaticky vymaže konzoli příběhu (`CLS`) při přechodu přes `GOTO` nebo `MOVE`. | `"off"` |
| **`TEXT_MSG_DIZZY`** | Hláška zobrazená při zakopnutí / ztrátě směru během aktivní dezorientace (`dizzy_steps > 0`). | `""` *(tichý efekt)* |
| **`TEXT_MSG_DIZZY_END`** | Hláška zobrazená v okamžiku, kdy dezorientace vyprší (`dizzy_steps` klesne na `0`). | `""` *(tichý konec)* |
| **`TEXT_MSG_PLAYER_SWITCH`** | Hláška vypsaná s promptem `TEXT_DEFAULT_PROMPT` v barvě nové postavy při jejím přepnutí (podporuje značku `{player}`, `""` = vypnuto). | `"Playing as {player}"` |
| **`TEXT_FULL_INVENTORY`** | Výchozí hláška při pokusu vložit předmět do plného inventáře. | `"Your inventory is full."` |
| **`PLAYER_ACTIVE`** | ID výchozí aktivní postavy ze sekce `[OBJECTS]` (např. `"player_vezen"`). | *(první `player_*`)* |
| **`IDLE_TIME`** | Čas nečinnosti v sekundách, po kterém se spustí událost `ON_IDLE` (`0` = vypnuto). | `"0"` |
| **`ROOM_TIMER`** | Časový limit v sekundách pro aktuální místnost (nebo globálně), po kterém se spustí `ON_TIMER` (`0` = vypnuto). | `"0"` |

*(Další lokalizační klíče v `[SETTINGS]`: `TEXT_DEFAULT_PROMPT`, `TEXT_TAB_ROOM`, `TEXT_TAB_INVENTORY`, `TEXT_TAB_EXITS`, `TEXT_TAB_PLAYERS`, `TEXT_SYS_SAVE`, `TEXT_SYS_LOAD`, `TEXT_SYS_RESTART`, `TEXT_SYS_QUIT`, `TEXT_CONFIRM_RESTART_TITLE`, `TEXT_CONFIRM_RESTART_BODY`, `TEXT_CONFIRM_RESTART_OK`, `TEXT_CONFIRM_RESTART_CANCEL`, `TEXT_CONFIRM_QUIT_TITLE`, `TEXT_CONFIRM_QUIT_BODY`, `TEXT_CONFIRM_QUIT_OK`, `TEXT_CONFIRM_QUIT_CANCEL`, `TEXT_NO_DESCRIPTION`, `TEXT_DEFAULT_NOTHING`, `TEXT_EMPTY_INVENTORY`, `TEXT_EMPTY_ROOM`, `TEXT_EMPTY_EXITS`.)*

#### Jak fungují `MENU_HOVER` a `MENU_HOVER_INK` (včetně vlivu přepínání postav)

* **`MENU_HOVER`** má syntaxi **`"<#hex|player> [complementary|analogous]"`** a určuje barvu zvýraznění tlačítek v dolním menu při najetí myší (lze jej měnit i za běhu hry).
* Pokud **`MENU_HOVER`** neuvedeš, engine použije pevnou barvu z **`MENU_HOVER_INK`** (výchozí `"#ffff00"`). Jakmile je `MENU_HOVER` nastavený, má přednost před `MENU_HOVER_INK`:

| Zápis `MENU_HOVER` | Odkud bere základní barvu | Vliv přepnutí aktivní postavy (`PLAYER_ACTIVE`) |
| :--- | :--- | :--- |
| **`"#ffff00"`** *(jen hex barva, nebo neuvedeno → bere `MENU_HOVER_INK`)* | Z zadaného **`#hex`** (nebo z **`MENU_HOVER_INK`**) | **Žádný** — všechna tlačítka svítí při najetí vždy touto pevnou barvou bez ohledu na aktivní postavu. |
| **`"#4fc3f7 complementary"`** / **`"#4fc3f7 analogous"`** | Ze zadaného **`#hex`** + otočení odstínu o `+180°` (`complementary`) nebo `+30°` (`analogous`) | **Žádný** — výsledná barva najetí je pevně spočítaná ze zadaného hex kódu. |
| **`"player"`** | Přímo z **`color` aktivní postavy** (`player_*` v `[OBJECTS]`) | **Okamžitý** — tlačítka při najetí svítí přesně barvou aktuálně ovládané postavy. |
| **`"player complementary"`** | Z **`color` aktivní postavy** + otočení odstínu o `+180°` | **Okamžitý** — spočítá opačnou (vysoce kontrastní) barvu k aktuální postavě (např. modrý hráč → oranžový hover; růžový hráč → zelený hover). |
| **`"player analogous"`** | Z **`color` aktivní postavy** + otočení odstínu o `+30°` | **Okamžitý** — spočítá sousední (harmonický) odstín k aktuální postavě (např. modrý hráč → tyrkysový hover; růžový hráč → fialový hover). |

---

### Dějové a řídicí příkazy (`[DESCRIPTION]`, `[COMMANDS]`, `[ALL]`, `[CUTSCENE]`)

* **`GOTO: "id_mistnosti"`** — Přemístí aktivní postavu do cílové místnosti (včetně teleportace na souřadnice `"x_y_z"`) a okamžitě vypíše její popis (funguje jak v reakcích pod `[COMMANDS]`, tak na konci úvodních sekvencí uvnitř `[DESCRIPTION]`, např. pro automatický přechod ze `start_room` do první herní lokace).
* **`MOVE: "<směr>"`** — Relativní pohyb o 1 pole na souřadnicové síti `x_y_z`. Podporuje 8 rovinných směrů (`north`/`n`, `northeast`/`ne`, `east`/`e`, `southeast`/`se`, `south`/`s`, `southwest`/`sw`, `west`/`w`, `northwest`/`nw`) a vertikální pohyb (`up`/`u`, `down`/`d`). Pokud není aktivní `DEFAULT_GRID`, engine automaticky zkontroluje existenci cílové místnosti a nepustí hráče mimo mapu.
* **`SET: "vyraz"`** — Nastaví proměnnou (`SET: "klic_nalezen = true"`), přesune předmět (`SET: "stary_klic = v_kapse"` nebo `SET: "stary_klic.room = hidden"`), upraví vlastnosti objektů, postav, inventářů a akcí (`batoh.size = 0`, `LOOK.ink = "#ff0000"`, `PLAYER_ACTIVE = player_krysar`) nebo provede výpočet (`+=`, `-=`, `*=`, `/=`, `randi_range(1, 6)`).
* **`IF: "podminka"` / `ELIF: "podminka"` / `ELSE:` / `ENDIF`** — Odsazené větvení děje ukončené klíčovým slovem `ENDIF` (`==`, `!=`, `<`, `>`, `<=`, `>=`, kombinace `AND`, `OR`, `NOT` i kulaté závorky `(...)` v jednom řádku).
  * **Vestavěné stavové proměnné v podmínkách:** Kromě vlastních proměnných můžete v podmínkách přímo testovat také `CURRENT_ROOM` (ID aktuální místnosti), `CURRENT_PLAYER` (ID aktivní postavy), `step_counter`, `gold_counter` a `pos_x`, `pos_y`, `pos_z`, `play_time`, `idle_time_elapsed` a `room_time_elapsed`.
* **`WAIT: <sekundy> [skip]`** — Pozastaví běh skriptu. Hodnota **`WAIT: 0`** čeká na kliknutí myší nebo mezerník (`Space`); přídavek `skip` umožní přeskočení časované pauzy.
* **`CLS`** — Vymaže dosavadní text z konzole příběhu (v bloku `SUBS:` skryje aktuální titulek).
* **`RESTART`** — Otevře potvrzovací okno pro restart celé hry.
* **`INITIAL: <2..6> [slot] ["#hex"] [b|i|bi]`** — Vytvoří knižní iniciálu pro následující odstavec.
* **`IMAGE: "cesta" [šířka_v_roll]`** — Nastaví ilustraci místnosti, pozadí cutscény nebo logo v `ROLL:`.
* **`FADE_OUT: <sek> ["#hex"] [full] [async]`** — Plynule zatmí okno historie (nebo celou obrazovku s `full`).
* **`FADE_IN: <sek> ["#hex"] [full] [async]`** — Plynule rozsvítí scénu.
* **`CUTSCENE_WINDOW: "id_sceny" | "hide"`** — Spustí nebo zavře celoobrazovkovou cutscénu.
* **`SUBS: "low|mid" [fade_sek]`** — Odsazený blok filmových titulků uvnitř cutscény.
* **`ROLL: <rychlost_px_s> [šířka_px|šířka%]` / `ENDROLL`** — Odsazený blok rolujících titulků uvnitř cutscény ukončený klíčovým slovem `ENDROLL`.
* **`PLAY_MUSIC: "cesta"` / `STOP_MUSIC` / `PLAY_SOUND: "cesta"`** — Ovládání hudby (s prolínáním) a zvukových efektů.

---

## KAPITOLA 8: Ukládání pozic (`.tagesav`), kompilace (`.tage`) a klávesové zkratky

### Systém ukládání pozic (LucasArts Save/Load & Quick Save)
* Veškeré uložené pozice se ukládají do podsložky **`saves/`** s příponou **`.tagesav`**.
* **Správce pozic (`Save` / `Load` v menu):**
  * Pozice jsou přehledně **seskupené podle data** a seřazené ve sloupcích (**24h čas** | **Název pozice / místnosti** | štítek **`[QUICKSAVE]`**).
  * U každé pozice je zaškrtávací políčko (**fajfka**), které umožňuje označit více starých pozic najednou a bezpečně je smazat tlačítkem **Delete** (s potvrzovacím oknem).
  * Dvojklikem na řádek (nebo klávesou `Enter`) pozici ihned uložíte či načtete.
* **Čisté načtení scény:** Při načtení pozice (přes menu i `F6`) engine nejprve vyčistí starý text (`CLS`) a vypíše čistý popis načtené místnosti bez rušivé systémové hlášky.
* **Ochrana integrity savů:** Při načítání engine automaticky ověřuje, zda pozice patří ke stejné hře (`WINDOW_TITLE`), stejné verzi (`GAME_VERSION`) a zda souhlasí režim šifrování (`GAME_ENCRYPTED`).

### Vydání finální hry (`📦 PACKAGE GAME (.tage)`)
* Ve vestavěném **Ctrl + F12 Editoru** klikněte dole na tlačítko **`📦 PACKAGE GAME (.tage)`**.
* Engine zapíše zašifrovaný soubor s příponou **`.tage`** a automaticky do něj přidá příznak `GAME_ENCRYPTED: "on"`.
* Hráči finální verze nebudou moci otevřít Editor ani Inspektor a jejich uložené pozice `.tagesav` budou chráněny šifrováním.

### Přehled všech klávesových zkratek
* **`F5`** — Rychlé uložení pozice (`saves/quicksave.tagesav`) *(aktivní po dopsání psacího stroje)*.
* **`F6`** — Rychlé načtení pozice (`saves/quicksave.tagesav`).
* **`Space` / Levé tlačítko myši** — Okamžité dopsání aktuálního odstavce psacího stroje nebo pokračování po `WAIT: 0`.
* **`Ctrl + F11`** — Otevřít / zavřít **Živý Inspektor** (aktuální proměnné v RAM, polohy předmětů a nastavení).
* **`Ctrl + F12`** — Otevřít / zavřít **Autorský Script Editor** (živá úprava skriptu a okamžitý náhled scény).
* **`Ctrl + Mezerník`** — Vyvolat **kontextový našeptávač** v Editoru (zobrazí syntaxi, výchozí hodnotu i paletu barev).
* **`ESC`** — Zavřít otevřený dialog nebo Editor; pokud žádné okno není otevřené, zobrazí potvrzení ukončení hry.

### Nástroje vestavěného Script Editoru (`Ctrl + F12`)
* **`☰` Osnova sekcí (Sections Outline):** Levý navigační panel zobrazuje všechny hlavní sekce a místnosti skriptu v pořadí v souboru. Kliknutím skočíte na danou sekci; při psaní se automaticky zvýrazňuje sekce, ve které se nachází kurzor.
* **`{x}` Panel Objektů a Proměnných (`OBJECTS & VARS`):** Přepínatelný druhý levý sloupec, který živě vypisuje všechny objekty, NPC, inventáře, uživatelské proměnné, akce i vestavěné systémové hodnoty (`CURRENT_ROOM`, `hidden` atd.). **Levý klik** skočí na definici v kódu, **pravý klik** vloží název přímo na pozici kurzoru.
* **Vizuální zvýraznění vnořených bloků a barev:** Jednotlivé úrovně tabulátorového odsazení jsou podbarveny jemnými průsvitnými vrstvami („množiny v množině“) pro okamžitý přehled o struktuře kódu. Hex kódy barev (`#RRGGBB`) se zobrazují čitelnou barvou textu a jejich skutečný barevný náhled se ukáže po najetí myší.
* **`↩` Zalamování řádků (Word Wrap):** Přepíná zalamování dlouhých řádků podle šířky okna editoru. Zalomené řádky jsou na pravém okraji označeny tmavě tyrkysovým pruhem se symbolem `↩`, abyste je snadno odlišili od skutečných konců řádků.
* **`¶` Netisknutelné znaky:** Ve výchozím stavu zapnuté zobrazení skrytých tabulátorů a mezer pro snadnou kontrolu odsazení.
* **`Ctrl + Shift + F` (`Format`):** Automaticky zarovná odsazení tabulátorů (s využitím `ENDIF` a `ENDROLL`) a dynamicky zalomí dlouhé odstavce uvnitř trojitých uvozovek `""" ... """` podle šířky editoru (max. 85 znaků). Celá operace je uložena jako jediný krok historie (`1× Ctrl + Z`).
* **`↶` / `↷` Historie Zpět a Znovu:** Krok zpět nebo vpřed v úpravách (`Ctrl + Z` / `Ctrl + Y`), případně podržením tlačítka nebo pravým kliknutím otevřete seznam historie a skočíte rovnou na vybraný stav.
* **`Line: yyy, Col: xxx`:** Stavový ukazatel vpravo dole zobrazuje aktuální řádek, sloupec a počet označených znaků.
* **Ochrana neuložených změn při zavření TAGE:** Pokud máte v otevřeném Editoru neuložené změny a pokusíte se zavřít nejen samotný Editor, ale i celé hlavní okno TAGE (křížkem, v systémovém menu nebo `Alt + F4`), engine vás nejprve upozorní potvrzovacím dialogem.
* **`🗺 yEd` Export diagramů hry (`.graphml`):** Jediným kliknutím vygeneruje do složky se hrou dva soubory pro bezplatný nástroj **yEd / yEd Live** (doporučeno rozvržení *Layout -> Hierarchical*):
  * **`*_logic_map.graphml` (Kompletní logická mapa):** Zobrazuje všechny místnosti, spouštěcí příkazy, podmínky `IF` / `ELIF` / `ELSE`, změny `SET` i přerušované červené vazby datových závislostí mezi `SET` a `IF`.
  * **`*_world_map.graphml` (Geografická mapa světa):** Zobrazuje čistě jen místnosti a přímé šipky cest (`GOTO` / `MOVE`) včetně názvů východů a případných podmínek odemčení.

---

## KAPITOLA 9: Praktické příklady použití (*Use Cases*) a osvědčené postupy

Tato kapitola ukazuje osvědčené vzory ze skutečných her v enginu **TAGE**, které můžete přímo zkopírovat do svého projektu.

### Use Case 1: Protržení, zašití a kouzelné zvětšení batohu
Pokud inventáři nastavíte kapacitu (`size`), engine hlídá počet uložených předmětů. Jakmile kapacitu za běhu hry snížíte pod aktuální počet věcí v batohu, **přebytečné předměty se automaticky vysypou na zem do aktuální místnosti**.

```text
[OBJECTS]
	batoh = "Kožený batoh"
		size = 10
		empty = "Batoh zeje prázdnotou."
		full = "Batoh je plný k prasknutí."

[COMMANDS]
	# 1. Protržení batohu (věci uvnitř okamžitě vypadnou do aktuální místnosti):
	Použij ostrou sekyru na batoh
		SET: "batoh.size = 0"
		SET: "batoh.name = Děravý batoh"
		SET: "batoh.empty = Batoh je rozseknutý a prázdný."
		SET: "batoh.full = Dírou v batohu by to okamžitě propadlo na zem."
		"Ostrá sekyra udělala do batohu obří díru a všechno se vysypalo na zem!"

	# 2. Zašití batohu jehlou a nití:
	Použij jehlu na batoh
		SET: "batoh.size = 10"
		SET: "batoh.name = Kožený batoh"
		SET: "batoh.empty = Batoh zeje prázdnotou."
		SET: "batoh.full = Batoh je plný k prasknutí."
		"Zručně jsi zašil díru v batohu."

	# 3. Kouzelné zvětšení na neomezenou kapacitu:
	Použij kouzelný svitek na batoh
		SET: "batoh.size = infinite"
		"Batoh se proměnil v bezedný vak!"
```

---

### Use Case 2: Spolupráce více postav a předání řízení v rozhovoru
V **TAGE** můžete kombinovat dva styly hraní za více postav:
1. **Volné přepínání hráčem** (pomocí `PLAYER: ""` v `[ACTIONS]`): Jakmile odemknete skrytou (`unknown`) nebo zamčenou (`disabled`) postavu přes `SET: "player_zlodej = enabled"`, tlačítko aktivní postavy začne v menu jemně pulzovat.
2. **Příběhové předání řízení** (styl *Indiana Jones and the Fate of Atlantis*): Postavy si předají slovo automaticky v rozhovoru přes `SET: "PLAYER_ACTIVE = ..."` — funguje i tehdy, když tlačítko `PLAYER: ""` z `[ACTIONS]` úplně vynecháte.

```text
[OBJECTS]
	player_vezen = "Vězeň"
		room = "startovni_cela"
		color = "#4fc3f7"
		state = "enabled"
		inventory = "v_kapse"

	player_zlodej = "Zlodějka"
		room = "hlidany_blok"
		color = "#ff79c6"
		state = "disabled"
		inventory = "batoh"

	# Postava bez inventáře se stavem unknown (v menu PLAYER: je skrytá, ale v místnosti Poblíž: ji lze oslovit):
	player_krysar = "Krysí duch"
		room = "startovni_cela"
		color = "#a6e22e"
		state = "unknown"

[COMMANDS]
	# Odemčení zamčené postavy na dálku:
	Prozkoumej mříže
		IF: "player_zlodej.state == disabled"
			SET: "player_zlodej.state = enabled"
			"Skrz mříže zahlédneš v chodbě Zlodějku — nyní se na ni můžeš přepnout!"
		ENDIF

	# Okamžité předání řízení v rozhovoru (engine automaticky rozpozná vyskloňované jméno):
	Mluv s Krysím duchem
		"„Písk! Protáhnu se škvírou pod dveřmi a otevřu ti z druhé strany.“"
		SET: "PLAYER_ACTIVE = player_krysar"
```

---

### Use Case 3: Sdílené kontejnery a hromadný přesun předmětů (`SET:`)
V **TAGE** můžete předměty přesouvat hromadně dvěma způsoby:

1. **Předání celého kontejneru i s obsahem (přiřazení inventáře jiné postavě):**
   ```text
   Dej batoh Zlodějce
   	SET: "player_vezen.inventory = v_kapse"
   	SET: "player_zlodej.inventory = batoh"
   	"Předal jsi kožený batoh i se vším, co v něm bylo, Zlodějce."
   ```

2. **Hromadný přesun obsahu mezi inventáři a místností (`SET: "zdroj = cil"`):**
   * `SET: "brasna = opasek"` — přesype všechny předměty z `brasna` do `opasek`.
   * `SET: "batoh = CURRENT_ROOM"` — vysype celý obsah `batoh` na zem do aktuální místnosti (nebo `"hidden"` pro skrytí).
   * `SET: "CURRENT_ROOM = batoh"` (nebo `"startovni_cela = batoh"`) — posbírá všechny volné předměty z místnosti do `batoh`.

   **Pravidla hromadného přesunu:**
   * **Co se přesouvá a co ne:** Přesouvají se výhradně běžné předměty. Hratelné postavy (`player_*`) ani vedlejší postavy (`npc_*`) se při příkazu `CURRENT_ROOM = batoh` nikdy nepřesunou.
   * **Co když se všechno nevejde:** Engine přesouvá předměty postupně, dokud v cílovém inventáři nedojde místo (`size`). Jakmile je cílový kontejner plný, přesun se zastaví, **zbylé věci zůstanou na svém původním místě** (v původním inventáři nebo v místnosti), engine vypíše hlášku plného inventáře (`full`) a přeruší zbytek příkazu (aby se nevypisoval text jako *„Posbíral jsi úplně všechno“*).

---

### Use Case 4: Nejčastější chyby autorů a jak se jim vyhnout
* **Psaní `res://` v cestách:** V herním skriptu nikdy nepište `res://images/obr.png`, ale vždy relativní cestu `"images/obr.png"` (aby hra fungovala i po exportu do `.tage`).
* **Zapomenutý konec `ROLL:` nebo `CUTSCENE`:** Pokud cutscéna mění `PAPER` (barvu pozadí), po návratu do místnosti použijte `FADE_IN: 1.5 async` — engine si barvu z cutscény automaticky přebere pro plynulý přechod.
* **Složitý 1. pád v závorkách v textu:** V textu příběhu nemusíte psát nepřirozeně *"vidíš [hlídač]"* — klidně napište *"vidíš [hlídače]"* nebo *"vzal jsi [tupou sekyru]"*, 3znakový fuzzy vyhledávač slovo správně rozpozná a obarví.

### Use Case 5: Náhodná čísla, hody kostkou a matematika v `SET:`
Engine vyhodnocuje pravou stranu příkazu `SET:` pomocí vestavěného matematického parseru Godotu (`Expression`), takže můžete přímo používat standardní funkce pro náhodu, zaokrouhlování i omezování hodnot:

* **`randi_range(min, max)`** — celé náhodné číslo v rozsahu `min` až `max` včetně (např. hod šestistěnnou kostkou `randi_range(1, 6)`).
* **`randi() % N`** — celé číslo od `0` do `N - 1` (např. `randi() % 100` pro procenta `0..99`).
* **`randf()`** — desetinné číslo mezi `0.0` a `1.0`.
* **`clamp(hodnota, min, max)`** — ořízne výsledek do povoleného intervalu (skvělé pro zdraví `0..100`).
* **`min(a, b)`, `max(a, b)`, `abs(x)`, `round(x)`, `floor(x)`, `ceil(x)`** — běžné matematické operace.

```text
# 1. Hod šestistěnnou kostkou v hospodě:
Hoď kostkou
	SET: "hod = randi_range(1, 6)"
	"Hodil jsi na kostce číslo [hod]!"
	IF: "hod >= 5"
		SET: "gold_counter += 5"
		"Vyhrál jsi 5 zlaťáků!"
	ELSE:
		"Tentokrát to nevyšlo."

# 2. Procentuální šance na úspěch (např. páčení zámku — 40 % šance):
Použij paklíč na truhlu
	SET: "sance = randi_range(1, 100)"
	IF: "sance <= 40"
		SET: "truhla_otevrena = true"
		"Zámek povolil! Truhla je otevřená."
	ELSE:
		"Paklíč v zámku sklouzl."

# 3. Léčení s horním limitem zdraví (nikdy nepřekročí 100):
Vypij léčivý lektvar
	SET: "hp = clamp(hp + 35, 0, 100)"
	"Vypil jsi lektvar. Aktuální zdraví: [hp] / 100."
```

### Use Case 6: Filmové cutscény, titulky (`SUBS:`) a rolující titulky (`ROLL:`)
Sekce `[CUTSCENE: _nazev]` slouží pro automatizované příběhové sekvence, intro nebo závěrečné titulky. Hráč může animaci kdykoliv zrychlit nebo přeskočit kliknutím či mezerníkem.

* **`SUBS: "<pozice>" <průhlednost>`** — zobrazí poloprůhledný titulkův pruh přes obrázek nebo pozadí cutscény. Pozice může být `"low"` nebo `"mid"`, (např. `SUBS: "mid" 0.4`).
* **`ROLL: <rychlost_px_s> <šířka_%>`** — plynulé filmové rolování textu zespodu nahoru (např. `ROLL: 60 60%` roluje rychlostí 60 pixelů za sekundu v pruhu širokém 60 % okna). Podporuje BBCode (`<b>`, `<i>`), iniciály (`INITIAL:`), obrázky (`IMAGE:`) i proměnné a předměty v `[...]`.
* **Lokální přepis vzhledu:** Příkazy `PAPER:`, `INK:`, `BG:` a `FONT:` uvnitř cutscény platí jen pro ni; po skončení cutscény engine automaticky přenese její barvu pozadí do přechodové vrstvy pro plynulý návrat do hry.

```text
[CUTSCENE: _uvedeni_do_hry]
	PAPER: "#1a0d1f"
	PLAY_MUSIC: "sounds/intro_theme.ogg"

	# 1. Titulky přes střed obrazovky s 40% průhledností podkladu
	SUBS: "mid" 0.4
		INK: "#ffff00"
		BG: "#000000"
		FONT: "3"
		"Procitáš za chladného úsvitu roku 2026."
		WAIT: 2.5
		"Z chodby slyšíš těžké kroky stráží..."
		WAIT: 2.5
		CLS

	# 2. Plynulé rolování úvodního textu a obrázku (60 px/s, šířka 65 % okna)
	ROLL: 60 65%
		INK: "#fefedd"
		FONT: "2"
		INITIAL: 3 3 "#e5c07b"
		"<b>ÚTĚK Z PEVNOSTI</b>"
		""
		"Sedíš na vlhké slaměné palandě v chladné kamenné cele. U zdi leží [tupá sekyra] a vedle ní starý [brousek]."
		""
		"<b>Scénář a design</b>"
		"Autor hry"
		IMAGE: "images/pevnost_intro.png" 240

# Spuštění cutscény při prvním vstupu do místnosti:
[ROOM: startovni_cela]
	[DESCRIPTION]
		IF: "intro_prehrano == false"
			CUTSCENE_WINDOW: "_uvedeni_do_hry"
			SET: "intro_prehrano = true"
			STOP_MUSIC: 1.5
			FADE_IN: 2.0 async
		"Rozhlížíš se po tmavé cele..."
```

### Use Case 7: Ozdobné iniciály (`INITIAL:`) a barevné zvýraznění objektů v textu
Pro knižní vzhled úvodních odstavců kapitol nebo místností nabízí **TAGE** nativní podporu ozdobných iniciál s automatickým obtékáním textu:

* **Syntaxe:** `INITIAL: <počet_řádků> <násobek_velikosti> "<barva_hex>"`
  * **`<počet_řádků>`** — přes kolik řádků odstavce má iniciála zasahovat (např. `3` řádky; po 3. řádku se zbytek odstavce automaticky vrátí na plnou šířku pod iniciálu).
  * **`<násobek_velikosti>`** — zvětšení prvního písmene oproti běžnému písmu (např. `3` = trojnásobná velikost).
  * **`"<barva_hex>"`** — barva iniciály (volitelná; pokud se neuvede, použije se aktuální `INK`).
  * *(Poznámka: Příkaz `INITIAL:` platí vždy jednorázově pro **bezprostředně následující odstavec** v uvozovkách.)*

* **Kombinace s obarvováním objektů (`[...]`):**
  * Kdykoliv v textu napíšete `[id_objektu]` nebo vyskloňovaný název `[tupou sekyru]`, `[hlídače]`, `[Rytíře]`, engine odstraní hranaté závorky a slovo automaticky obarví:
    * **Předměty** barvou `MENU_ITEMS_INK`
    * **NPC (`npc_*`)** barvou `MENU_NPC_INK`
    * **Hratelné postavy (`player_*`)** jejich osobní barvou `color` ze sekce `[OBJECTS]`
  * Obarvené objekty fungují bezchybně i na hranici obtékání pod iniciálou — celý název předmětu se nikdy neroztrhne napůl.

```text
[ROOM: trunni_sal]
	TITLE: "Trůnní sál"
	[DESCRIPTION]
		FONT: "3"
		INITIAL: 3 3 "#e5c07b"
		"Kráčíš po rudém koberci vstříc vyřezávanému trůnu. Na podstavci se leskne [zlatá koruna] a vedle ní stojí strážce [kapitán stráží]. U okna postává [Alchymistka]."
		"Další odstavec už běží normálním písmem bez iniciály."
```

### Use Case 8: Jak správně skládat podmínky (`IF:` / `ELIF:` / `ELSE:` / `ENDIF`)
V příkazech `IF: "..."` a `ELIF: "..."` můžete řetězit kontroly pomocí operátorů `AND` nebo `OR` (v jednom řádku používejte vždy buď jen `AND`, nebo jen `OR`; kombinaci obojího řešte vnořeným `IF:`):

* **Porovnávání:** `==` (rovná se), `!=` (nerovná se), `<`, `>`, `<=`, `>=`
* **Logické spojky:** `AND` (a zároveň), `OR` (nebo)

```text
# 1. Kontrola, zda má hráč předmět u sebe (v jednom ze svých inventářů) a zároveň další věc:
IF: "sekyra == kapsy OR sekyra == batoh"
	IF: "brousek == batoh"
		"Máš sekyru i brousek připravené k nabroušení."
	ENDIF
ENDIF

# 2. Kombinace více podmínek (peníze, stav úkolu a poloha postavy):
IF: "gold_counter >= 10 AND hlidac_podplacen == false AND player_vezen == hlidany_blok"
	SET: "gold_counter -= 10"
	SET: "hlidac_podplacen = true"
	"Podplatil jsi hlídače."

# 3. Kontrola stavu hratelné postavy (vždy přes .state: enabled / disabled / unknown):
IF: "player_zlodej.state == enabled AND NOT strazny_vzhuru"
	"Zlodějka je připravená a strážný spí."

# 4. Vícestupňové rozhodování pomocí IF / ELIF / ELSE / ENDIF:
Prozkoumej truhlu
	IF: "truhla_otevrena == true"
		"Truhla už je dokořán."
	ELIF: "zlaty_klic == kapsy OR paklic == kapsy"
		"Truhla je zamčená, ale máš u sebe nástroj k jejímu otevření!"
	ELSE:
		"Truhla je zamčená a nemáš klíč."
	ENDIF
```

---

### Use Case 9: Podmíněný východ a skrytá cesta (`IF:` + `Jdi ...`)

V **TAGE** se v panelu **Východy:** zobrazují pouze ty příkazy `Jdi ...`, jejichž podmínka `IF:` je v daný okamžik splněna. Díky tomu můžete snadno vytvořit tajné dveře, zasypaný tunel nebo bránu, která se v nabídce objeví až po odemčení nebo odsunutí skříně.

```text
[OBJECTS]
	tajne_tlacitko = "nenápadné tlačítko"
		room = "pracovna"

[ROOM: pracovna]
	TITLE: "Starý kabinet"

	[DESCRIPTION]
		"Stojíš v zaprášené pracovně. U stěny stojí těžká dubová knihovna a na stole leží [tajne_tlacitko]."

	[COMMANDS]
		# Standardní východ, který je viditelný vždy:
		Jdi na chodbu
			GOTO: "chodba"

		# Skrytý východ – dokud proměnná 'knihovna_odsunuta' není 1, v menu Východy se vůbec neukáže:
		IF: "knihovna_odsunuta == 1"
			Jdi do tajné chodby
				GOTO: "tajna_chodba"

		# Akce, která východ odemkne a okamžitě ho zpřístupní v menu:
		Použij nenápadné tlačítko
			IF: "knihovna_odsunuta == 1"
				"Tlačítko už je zamáčknuté a tajný průchod je otevřený."
			ELSE:
				SET: "knihovna_odsunuta = 1"
				PLAY_SOUND: "assets/sounds/secret_door.ogg"
				"Ozvalo se cvaknutí a těžká knihovna se s rachotem odsunula stranou! Odkryla se cesta {do tajné chodby}."
```

---

### Use Case 10: Časované události a hlášky při nečinnosti (`ROOM_TIMER` a `IDLE_TIME`)

Engine hlídá dva nezávislé časovače v sekundách:
* **`ROOM_TIMER` + `ON_TIMER`:** Odpočítává čas od vstupu do místnosti (ideální pro tikající past, příchod stráže nebo časový limit hádanky).
* **`IDLE_TIME` + `ON_IDLE`:** Odpočítává dobu nečinnosti hráče od posledního kliknutí nebo stisku klávesy (skvělé pro oživení postavy, netrpělivé poznámky NPC nebo nenápadné nápovědy).

```text
[SETTINGS]
	START_ROOM: "chodba_pred_celou"
	# Globální čas nečinnosti (30 sekund pro celou hru, lze přepsat v konkrétní místnosti):
	IDLE_TIME: 30

[ALL]
	# Globální reakce, pokud hráč 30 sekund na nic neklikne:
	ON_IDLE
		"[color=#7dff00]'Haló, je tam u klávesnice ještě někdo? Čas běží...'[/color]"

[ROOM: strazena_chodba]
	TITLE: "Hlavní chodba"

	[DESCRIPTION]
		# Místní časovač – strážný se vrátí přesně za 15 sekund od vstupu do místnosti:
		ROOM_TIMER: 15
		"Vklouzl jsi do hlavní chodby. Z dálky slyšíš kroky blížící se stráže — máš jen pár vteřin!"

	[COMMANDS]
		# Spustí se automaticky po vypršení 15 sekund v této místnosti:
		ON_TIMER
			PLAY_SOUND: "assets/sounds/alarm.ogg"
			"Pozdě! Strážný zahnul za roh, posvítil na tebe baterkou a odvedl tě zpět do cely."
			GOTO: "startovni_cela"

		Jdi do větrací šachty
			"Rychle jsi vklouzl do úzké šachty těsně předtím, než se objevil strážný!"
			GOTO: "vetraci_sachta"
```

---

## KAPITOLA 10: Pokročilé mechaniky (Gridové mapy a Režim dezorientace)

Kromě klasických propojených místností nabízí **TAGE** dva vestavěné systémy pro bludiště, rozlehlé světy a stavové efekty postavy.

### 3D Gridové mapy (`DEFAULT_GRID` a relativní pohyb `MOVE:`)
Pokud tvoříte les, poušť, podzemní bludiště nebo vícepatrovou budovu, můžete místnosti propojovat pomocí souřadnicových ID **`x_y_z`** (např. `"0_0_0"`, `"1_0_0"`, `"-1_2_0"`) a příkazu **`MOVE:`**.

* **Dva způsoby použití:**
  1. **Pevně definované místnosti `[ROOM: x_y_z]`:** Definujete jen existující místnosti mapy (např. `0_0_0` až `1_1_0`). Engine před každým krokem `MOVE:` automaticky ověří, zda cílová místnost existuje — hráč tak nikdy nemůže vykročit mimo mapu.
  2. **Nekonečná šablona `DEFAULT_GRID`:** Pokud v `[SETTINGS]` zapnete `DEFAULT_GRID: "0 0 0"` a vytvoříte šablonovou místnost `[ROOM: default_grid]`, můžete se volně pohybovat po celém prostoru bez psaní jednotlivých místností (hranice si pak hlídáte podmínkami `IF:`).

* **Podporované směry v `MOVE:` (posun o 1 pole):**
  * **Hlavní světové strany:** `"north"` (`"n"`), `"south"` (`"s"`), `"east"` (`"e"`), `"west"` (`"w"`)
  * **Úhlopříčné směry:** `"northeast"` (`"ne"`), `"northwest"` (`"nw"`), `"southeast"` (`"se"`), `"southwest"` (`"sw"`)
  * **Vertikální pohyb (osa Z):** `"up"` (`"u"`), `"down"` (`"d"`)
  * *(Poznámka: Pro skoky o více polí nebo teleportaci použijte příkaz `GOTO: "2_0_0"`.)*

* **Použití souřadnic v podmínkách a textu:**
  * Engine automaticky udržuje systémové proměnné **`pos_x`**, **`pos_y`** a **`pos_z`**.
  * Předměty můžete v `[OBJECTS]` umístit přímo na konkrétní souřadnici, např. `room = "2_-1_0"` (X=2, Y=-1, Z=0).
    ```text
    [ROOM: default_grid]
    	TITLE: "Temný hvozd"
    	[DESCRIPTION]
    		IF: "pos_x == 2 AND pos_y == -1"
    			"Stojíš u staré kamenné studny uprostřed lesa."
    		ELSE:
    			"Všude kolem tebe jsou jen husté stromy (souřadnice [[pos_x], [pos_y]])."
    ```

---

### Vestavěný režim dezorientace / závratě (`dizzy_mode`)
Engine obsahuje nativní simulaci ztráty orientace (např. po vypití alkoholu, zásahu omračujícím kouzlem, otravě, úžehu nebo v husté mlze).

* **Systémové proměnné:**
  * **`dizzy_steps`** — počet zbývajících tahů/kroků, po které efekt trvá (při každém kroku `MOVE:` se automaticky snižuje o `1`).
  * **`dizzy_chance`** — procentuální šance (`0` až `100`), že postava při pokusu o chůzi zabloudí jiným směrem.
  * **`dizzy_mode`** — typ efektu (`"random"` = náhodný směr, `"reverse"` = opačný směr).
* **Lokalizační klíče v `[SETTINGS]` (lze měnit i za běhu hry přes `SET:`):**
  * `TEXT_MSG_DIZZY: "Zatočila se ti hlava a vrávoravě jsi vykročil úplně jinam..."`
  * `TEXT_MSG_DIZZY_END: "Hlava se ti konečně projasnila."`

```text
# Příklad použití u korbelu piva (lze obdobně použít pro mlhu, otravu či úžeh):
Vypij korbel piva
	SET: "TEXT_MSG_DIZZY = Zatočila se ti hlava a vykročil jsi jinam..."
	SET: "TEXT_MSG_DIZZY_END = Vystřízlivěl jsi."
	SET: "dizzy_steps = 5"
	SET: "dizzy_chance = 75"
	SET: "dizzy_mode = random"
	"Vypil jsi silné trpasličí pivo až do dna. Svět kolem tebe se začal lehce houpat!"
```

---

## KAPITOLA 11: Kompletní vzor hry pro jednu postavu

Pokud tvoříte klasickou textovku pro jednoho hrdinu, vynechejte v sekci `[ACTIONS]` akci `PLAYER: ""` a v `[OBJECTS]` definujte pouze jednu postavu. Přepínač postav se v menu vůbec neobjeví, zatímco rozbalovací akordeon inventáře, limity kapacity i pulzující notifikace zůstávají plně aktivní.

*(Tip: Pokud vytváříte čistě příběhovou hru bez inventáře, vynechejte u postavy i řádek `inventory = ...` a pravý sloupec `Inventář:` se v menu automaticky skryje.)*

```text
[ABOUT]
	NAME: "Tajemství staré věže"
	AUTHOR: "Autor"

[SETTINGS]
	START_ROOM: "pred_vezi"
	PLAYER_ACTIVE: "player_hrdina"
	WINDOW_TITLE: "Tajemství staré věže"
	TEXT_TAB_ROOM: "Poblíž:"
	TEXT_TAB_INVENTORY: "Inventář:"
	TEXT_TAB_EXITS: "Východy:"
	TEXT_EMPTY_INVENTORY: "nic nemáš"
	TEXT_FULL_INVENTORY: "Už nic dalšího neuneseš."
	TEXT_EMPTY_ROOM: "nic zajímavého"

[ACTIONS]
	# Bez PLAYER: "" — v menu se nezobrazí přepínač postav
	GO: "Jdi"
	LOOK: "Prozkoumej"
	TAKE: "Vezmi"
	USE: "Použij"

[OBJECTS]
	# Jediná hratelná postava
	player_hrdina = "Dobrodruh"
		room = "pred_vezi"
		color = "#4fc3f7"
		state = "enabled"
		inventory = "kapsy", "batoh"

	# Rozbalovací kontejnery inventáře
	kapsy = "Kapsy"
		size = 3
		empty = "Kapsy máš prázdné."
		full = "Do kapes už nic dalšího nenacpeš."

	batoh = "Kožený batoh"
		size = 10
		empty = "Batoh je prázdný."
		full = "Batoh je plný."

	# Předměty v místnosti
	rezavy_klic = "rezavý klíč"
		room = "pred_vezi"

	dvere_veze = "těžké dveře"
		room = "pred_vezi"

[ROOM: pred_vezi]
	TITLE: "Před kamennou věží"
	[DESCRIPTION]
		"Stojíš před starou kamennou věží. V trávě u cesty se leskne [rezavý klíč] a před tebou jsou zamčené [těžké dveře]."

	[COMMANDS]
		Vezmi rezavý klíč
			SET: "rezavy_klic = kapsy"
			"Zvedl jsi [rezavý klíč] a strčil ho do kapsy."

		Použij rezavý klíč na těžké dveře
			IF: "rezavy_klic == kapsy OR rezavy_klic == batoh"
				SET: "dvere_odemceny = true"
				"Zámek cvakl a [těžké dveře] se s vrzáním pootevřely."
			ELSE:
				"Nemáš u sebe žádný klíč."

		Jdi dovnitř
			IF: "dvere_odemceny == true"
				GOTO: "vnitrek_veze"
			ELSE:
				"Dveře jsou zamčené."

[ROOM: vnitrek_veze]
	TITLE: "Přízemí věže"
	[DESCRIPTION]
		"Vstoupil jsi do chladného přízemí věže. Gratulujeme, jsi uvnitř!"
	[COMMANDS]
		Jdi ven
			GOTO: "pred_vezi"
```

---

## KAPITOLA 12: Kompletní vzor hry pro dvě postavy (spolupráce)

Tento vzor ukazuje kompletní minihru, ve které dvě postavy spolupracují na útěku z oddělených místností:
* **Odemčení druhé postavy na dálku:** `SET: "player_alchymistka = enabled"` rozpulzuje tlačítko aktivní postavy v menu.
* **Předání předmětu mezi postavami:** Přesun `SET: "zlaty_klic = opasek"` vloží klíč přímo do inventáře druhé postavy (po přepnutí na ni bude klíč 5 sekund pulzovat).
* **Příběhové předání řízení:** Příkaz `SET: "PLAYER_ACTIVE = player_rytir"` přepne ovládání zpět na Rytíře i bez nutnosti klikat na přepínač.

```text
[ABOUT]
	NAME: "Dvojitý útěk"
	AUTHOR: "Autor"

[SETTINGS]
	START_ROOM: "cela_a"
	PLAYER_ACTIVE: "player_rytir"
	WINDOW_TITLE: "Dvojitý útěk"
	TEXT_TAB_ROOM: "Poblíž:"
	TEXT_TAB_INVENTORY: "Inventář:"
	TEXT_TAB_EXITS: "Východy:"
	TEXT_TAB_PLAYERS: "Přepnout postavu:"
	TEXT_EMPTY_INVENTORY: "nic nemáš"
	TEXT_FULL_INVENTORY: "Už nic dalšího neuneseš."
	TEXT_EMPTY_ROOM: "nic zajímavého"
	TEXT_EMPTY_EXITS: "žádné"

[ACTIONS]
	GO: "Jdi"
	LOOK: "Prozkoumej"
	TAKE: "Vezmi"
	USE: "Použij"
	TALK: "Mluv"
	# Tlačítko přepínání postav v mřížce sloves
	PLAYER: ""
		style="bold"

[OBJECTS]
	# --- 1. DVĚ HRATELNÉ POSTAVY ---
	player_rytir = "Rytíř"
		room = "cela_a"
		color = "#4fc3f7"
		state = "enabled"
		inventory = "opasek"

	player_alchymistka = "Alchymistka"
		room = "laborator"
		color = "#ff79c6"
		state = "disabled"
		inventory = "brasna"

	# --- 2. INVENTÁŘE OBOU POSTAV ---
	opasek = "Kožený opasek"
		size = 4
		empty = "Na opasku nic nevisí."
		full = "Opasek je plný."

	brasna = "Alchymistická brašna"
		size = 8
		empty = "Brašna zeje prázdnotou."
		full = "Brašna je plná."

	# --- 3. PŘEDMĚTY ---
	zlaty_klic = "zlatý klíč"
		room = "laborator"

	okno_mrize = "malé okénko"
		room = "cela_a"

	mrizka_straznice = "mřížka do strážnice"
		room = "laborator"

	dvere_cely = "dubové dveře"
		room = "cela_a"

[ROOM: cela_a]
	TITLE: "Zamčená strážnice"
	[DESCRIPTION]
		"Jsi zavřený ve strážnici. Ve zdi je [malé okénko] do vedlejší místnosti a na východ vedou zamčené [dubové dveře]."

	[COMMANDS]
		Prozkoumej malé okénko
			IF: "player_alchymistka.state == disabled"
				SET: "player_alchymistka.state = enabled"
				"Skrz mřížku vidíš ve vedlejší laboratoři Alchymistku! Tlačítko postavy v menu začalo pulzovat — můžeš se na ni přepnout."
			ELSE:
				"Vidíš do vedlejší laboratoře."
			ENDIF

		Použij zlatý klíč na dubové dveře
			IF: "zlaty_klic == opasek"
				SET: "dvere_otevreny = true"
				"Odemkl jsi [dubové dveře] zlatým klíčem!"
			ELSE:
				"Nemáš u sebe klíč — ten má zatím Alchymistka ve vedlejší místnosti."
			ENDIF

		Jdi na východ
			IF: "dvere_otevreny == true"
				GOTO: "svoboda"
			ELSE:
				"Dubové dveře jsou zamčené."
			ENDIF

[ROOM: laborator]
	TITLE: "Starobylá laboratoř"
	[DESCRIPTION]
		"Stojíš v laboratoři plné baněk. Na stole leží [zlatý klíč] a ve zdi je [mřížka do strážnice]."

	[COMMANDS]
		Vezmi zlatý klíč
			SET: "zlaty_klic = brasna"
			"Vzala jsi [zlatý klíč] do své brašny."

		Použij zlatý klíč na mřížku do strážnice
			IF: "zlaty_klic == brasna"
				SET: "zlaty_klic = opasek"
				"Prostrčila jsi [zlatý klíč] mřížkou přímo Rytíři do jeho opasku!"
			ELSE:
				"Nemáš klíč u sebe."
			ENDIF

		Mluv do mřížky do strážnice
			"„Teď se přepni zpátky na mě, odemknu dveře a jsme venku!“"
			SET: "PLAYER_ACTIVE = player_rytir"

[ROOM: svoboda]
	TITLE: "Nádvoří pod širým nebem"
	[DESCRIPTION]
		"Oba hrdinové se setkali na svobodě. Skvělá týmová práce!"
```

---
**TAGE — Text Adventure Game Engine (v1.2.0)**  
Autor: **awe-s0me** | Web & Releases: [https://github.com/awe-s0me/tage](https://github.com/awe-s0me/tage) | Issues: [https://github.com/awe-s0me/tage/issues](https://github.com/awe-s0me/tage/issues)
