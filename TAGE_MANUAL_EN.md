> **[🇬🇧 English Manual](TAGE_MANUAL_EN.md)** | **[🇨🇿 Český manuál](TAGE_MANUAL_CZ.md)** | **[⬅️ Back to README](README.md)**

# TAGE ENGINE — USER & AUTHORING MANUAL (v1.2.0)
**Text Adventure Game Engine (LucasArts Edition)**

---

## CHAPTER 1: Introduction — What is TAGE and How Does It Think?

Welcome to the world of text adventures. If you remember the classic games of the 1980s and 1990s — from early text adventures on 8-bit ZX Spectrum computers to the legendary graphic adventures by LucasArts (*Monkey Island*, *Indiana Jones*, *Maniac Mansion*) — you will feel right at home.

**TAGE (Text Adventure Game Engine)** is a game engine built on a single core idea: **the game author writes a story, not program code.** Your entire game, its rules, visual layout, colors, fonts, music, cinematic cutscenes, and puzzle logic are stored in a single human-readable text file with the **`.tagesrc`** extension.

### How Does TAGE Work Under the Hood?
1. **Zero Hardcoded Strings (100% Data-Driven):** The engine itself contains no hardcoded story or fixed verbs. Every button in the bottom menu, every label, and every error message is loaded directly from your script.
2. **Launching a Game and the Launcher:**
   * If you place a **single game** inside the `games/game_name/` folder, the engine launches it immediately upon startup.
   * If there are multiple games (or none), the **TAGE Launcher** opens, allowing the player to choose a game from the directory list, from their recently played history, or to start a new project by clicking **Create a New Game**.
3. **Two Game Script Formats:**
   * **`.tagesrc` (Source Script):** A readable text file that you can edit live at any time in the built-in **Ctrl + F12 Editor** while inspecting game state changes in the **Ctrl + F11 Inspector**.
   * **`.tage` (Distribution Release Build):** A compiled and encrypted package for releasing your game to players. In this mode, the Editor and Inspector are locked for security, and player save files are encrypted.

### Indentation Rules, Relative Tabs, and Cascades
Command structure and nesting in **TAGE** are governed by **relative indentation using exclusively the Tab character (`\t`)**:

* **Tabs only, never spaces:** Always use the **Tab (`\t`)** key to indent blocks at the beginning of a line. Space-based indentation is not recognized by the engine as a block-level change (the built-in Script Editor in TAGE inserts tabs automatically).
* **Relative indentation depth (`0..X`):** It does not matter whether a top-level section element (e.g., an object in `[OBJECTS]` or a command in `[COMMANDS]`) is written with `0`, `1`, or `2` tabs — what matters is the **difference relative to its parent line**:
  * Every line indented **1 tab deeper** than its parent belongs to that parent's block.
  * As soon as indentation returns to the same or a shallower level, the parent block closes.
* **Explicit block terminators (`ENDIF` and `ENDROLL`):** Conditional branches `IF:` / `ELIF:` / `ELSE:` are closed with **`ENDIF`**, and scrolling credit blocks `ROLL:` are closed with **`ENDROLL`**. This allows the auto-formatter (`Ctrl + Shift + F`) to reliably align indentation across the entire script at any time.
* **Nested cascades:** The exact same relative-tab principle applies across the entire language — for object properties in `[OBJECTS]`, for nested `IF:` / `ELSE:` / `ENDIF` conditions in `[COMMANDS]`, and for `SUBS:` and `ROLL:` / `ENDROLL` blocks in cutscenes:

```text
[COMMANDS]
	# Level 1: Player trigger command
	Open chest
		# Level 2: Outer condition
		IF: "chest_unlocked == true"
			# Level 3: Nested cascade inside condition
			IF: "key_in_chest == true"
				SET: "key_in_chest = false"
				SET: "golden_key = backpack"
				"You found a golden key inside the chest!"
			ELSE:
				"The chest is already empty."
			ENDIF
		ELSE:
			"The chest is locked with a heavy padlock."
		ENDIF
```

---

## CHAPTER 2: Structure of a Game Script (`.tagesrc`)

A game script is read from top to bottom and divided into clear sections enclosed in square brackets `[SECTION_NAME]`. Line indentation using tabs (`Tab`) determines which commands or conditions belong together.
Comments start with `#` or `//` and can be placed either on their own line or inline at the end of a command line (outside `"""` multi-line text blocks).

### Overview of All Sections in a Script:

1. **`[ABOUT]` (Optional Game Card)**
   Placed at the very top of the file. Used by the Launcher and the System Menu (`Esc`), where `WEB` and `CONTACT` render as clickable links:
   ```text
   [ABOUT]
   	NAME: "Escape from the Fortress"
   	GAME_VERSION: "1.0.0"
   	AUTHOR: "Jane Doe"
   	WEB: "https://example.com"
   	CONTACT: "jane@doe.com"
   ```

2. **`[SETTINGS]` (Game Control Center)**
   Configures window dimensions, colors, fonts, typewriter speed, and localized UI strings. The only **mandatory entry** is `START_ROOM` (the room where the game begins).
   * `MENU_NPC_INK: "#hex"` — Global color for NPC names (objects with the `npc_` prefix) in the right-hand panel as well as when rendering `[NPC Name]` links in story text (default `#ff79c6`).

3. **`[ACTIONS]` (Verbs and Character Switcher in the LucasArts Menu)**
   Defines buttons in the bottom-left area of the screen. Each verb can be assigned its own color (`ink=`) and style (`style="bold"`, `"inverse"`, or `"inverse bold"`). The special action **`PLAYER: ""`** displays the active character's name and color and opens character switching when clicked:
   ```text
   [ACTIONS]
   	GO: "Go"
   		ink="#0099ee"
   		style="bold"
   	USE: "Use"
   		ink="#e5c07b"
   		style="inverse bold"
   	PLAYER: ""
   		style="bold"
   ```

4. **`[OBJECTS]` (Playable Characters, Inventories, Items, and NPCs)**
   A unified registry of all entities in the game. Every object starts with `id = "Visible Name"` (at any indentation level `0..X`), followed one tab deeper by its properties (`room`, `color`, `state`, `inventory`, `size`, `empty`, `full`):
   * **Playable characters (`player_*`):** have their own location (`room`), color (`color`), state (`state = "enabled" | "disabled" | "unknown"`), and list of containers (`inventory = "pocket", "belt"`).
   * **Inventories (containers):** have an optional capacity (`size`; omitted = infinite) and custom messages for empty (`empty`) and full (`full`) states.
   * **Items and NPCs (`npc_*`):** have an initial location `room = "room_id"` (or an inventory ID, or `"hidden"`) and an optional individual color `color = "#hex"` for `[Name]` links in story text. If `color` is omitted, the engine automatically uses `MENU_NPC_INK` (for IDs starting with `npc_`) or `MENU_ITEMS_INK` (for all other items).

   ```text
   [OBJECTS]
   	player_prisoner = "Prisoner"
   		room = "starting_cell"
   		color = "#4fc3f7"
   		state = "enabled"
   		inventory = "pocket", "belt"

   	pocket = "Pocket"
   		size = 2
   		empty = "Your pockets are empty."
   		full = "Nothing else fits in your pockets."

   	belt = "Belt"

   	bluntaxe = "blunt axe"
   		room = "starting_cell"

   	npc_guard = "guard"
   		room = "guarded_block"
   		color = "#ffaa00"
   ```

5. **`[CUTSCENE: scene_name]` (Cinematic Sequences and Subtitles)**
   Dedicated blocks for intros, outros, subtitled dialogues (`SUBS:`), or scrolling credits (`ROLL:`). Triggered with `CUTSCENE_WINDOW: "scene_name"`.

6. **`[ROOM: room_id]` (Individual Game Locations)**
   Each room has an optional human-readable title **`TITLE:`** (displayed in the Save/Load window instead of the technical ID) and two subsections:
   * **`[DESCRIPTION]`** — executed every time the player enters the room.
   * **`[COMMANDS]`** — responses when the player clicks verbs, items, and exits.

7. **`[ALL]` (Global Responses Across the Entire Game)**
   Works just like `[COMMANDS]`, except commands in this section apply **in every room of the game**. The engine always checks the current room's `[COMMANDS]` first, and only falls back to `[ALL]` if no local match is found (so a room-specific command can always override a global rule):
   * **Carried items:** `Examine journal`, `Read map` — the player can inspect or use them anywhere in the world without duplicating commands across rooms.
   * **Combining inventory items:** `Use whetstone on blunt axe` — can be crafted in any location.
   * **Universal character actions:** `Sing`, `Rest` (can branch internally via `IF:` based on game state).

---

## CHAPTER 3: Variables, RAM Memory, and the Magic of Square Brackets `[]`

In classic BASIC, you had to declare and track variables in advance. In **TAGE**, game memory (`herni_pamet`) works like a live, open notebook.

### Variables Do Not Need to Be Pre-Declared!
Whenever you use a new variable in your script — whether inside an `IF:` condition or a `SET:` command — the engine **automatically creates it**:
* If you check an unknown variable in a condition (e.g., `IF: "door_unlocked == true"`), the engine immediately creates it with a default value of **`"false"`**.
* You never have to list dozens of boolean flags at the top of your script — simply use them directly.

### Built-in System Variables
When starting a new game, the engine automatically maintains several handy system variables and counters that you can read in conditions, modify via `SET:` (for counters), and print in text at any time:
* **`step_counter`** — player step or turn counter (default `0`).
* **`gold_counter`** — currency, gold coins, or score counter (default `0`).
* **`CURRENT_ROOM`** — automatically holds the ID of the room the player is currently in (e.g., `"castle_courtyard"`). Intended for read-only checks inside `IF:` / `ELIF:` conditions.
* **`CURRENT_PLAYER`** (or `PLAYER_ACTIVE`) — automatically holds the ID of the currently controlled playable character (e.g., `"player_hero"`). Intended for read-only checks inside `IF:` / `ELIF:` conditions.
* **`play_time`** — total elapsed gameplay time in whole seconds (automatically pauses in menus/dialogs and is preserved in `.tagesav` save files).
* **`idle_time_elapsed`** — current player inactivity duration in whole seconds (resets on any mouse click or key press).
* **`room_time_elapsed`** — whole seconds spent in the current room since entering it.

### Math, Random Numbers, and Built-in Functions (`SET:`)
The `SET:` command evaluates expressions using Godot's built-in expression engine, allowing you to use standard operators (`+=`, `-=`, `*=`, `/=`) alongside a wide range of built-in functions:

* **Random numbers:**
  * `randi_range(from, to)` — random integer inclusive of both endpoints (e.g., a six-sided die roll `randi_range(1, 6)`).
  * `randf_range(from, to)` — random floating-point number within the range (e.g., `randf_range(0.0, 1.0)`).
* **Clamping and comparing values (RPG stats):**
  * `clamp(value, min, max)` — keeps a number within allowed bounds (e.g., health `0` to `100`).
  * `min(a, b)` / `max(a, b)` — returns the smaller or larger of two numbers.
  * `abs(x)` — absolute value (removes a minus sign).
* **Rounding and powers:**
  * `round(x)` — rounds to the nearest integer.
  * `floor(x)` — always rounds down to an integer (useful for discounts).
  * `ceil(x)` — always rounds up to an integer.
  * `sqrt(x)` / `pow(base, exponent)` — square root and power.
* **Strings and type conversion:**
  * `str(value)`, `int(value)`, `float(value)` — converts between string, integer, and float.
  * `len(text)` — returns the number of characters in a string.

**Practical script examples:**
```text
# Heal with a potion, capped at 100 HP (initialize variable first):
SET: "hp = 60"
SET: "hp = clamp(hp + randi_range(15, 30), 0, 100)"

# Calculate merchant discount (rounded down):
SET: "price = floor(base_price * 0.8)"

# Roll a six-sided die (1 to 6):
SET: "dice_roll = randi_range(1, 6)"
```

### Displaying Items, Characters, and Variables in Text (`[...]`)
Whenever you enclose a word in **square brackets `[...]`** inside story text (`"..."`), the engine performs one of two actions:
* **If it matches an object in `[OBJECTS]`** (you can write its ID `[bluntaxe]`, base name `[blunt axe]`, or plural/variant forms like `[guards]` — the engine matches the first 3 characters of each word):
  * The engine removes the brackets and **automatically colors the name using the item color (`MENU_ITEMS_INK`), NPC color (`MENU_NPC_INK`), or character color**!
* **If it matches a variable in RAM or an object property** (e.g., `[gold_counter]`, `[player_rat.state]`, or `[backpack.size]`):
  * The engine replaces the brackets with the **current value** of that variable or property (e.g., `"You carry [gold_counter] gold coins."` renders as *"You carry 10 gold coins."*).
* **Highlighting Exits and Directions in Text (`{...}`):**
  * Whenever you enclose a direction or exit phrase in **curly braces `{...}`** inside story text (e.g., `"A narrow trail leads {north}"` or `"toward the {North Tower}"`), the engine strips the braces and colors the phrase using **`MENU_EXITS_INK`** (matching the exit buttons shown when clicking a movement verb).
  * Global toggles **`HIGHLIGHT_ITEMS`** and **`HIGHLIGHT_EXITS`** (`"on"` / `"off"`) allow you to turn text coloring on or off at any time, and any active **`DISPLAY_MODE`** (`"monochrome"` or `"night"`) automatically adapts all story text, menus, and artwork.

### Dynamic Changes to Objects, Characters, Inventories, and Actions via Dot Notation (`SET:` and `IF:`)
Using dot notation (`object.property`), you can both read (in `IF:`) and modify (in `SET:`) properties of items, NPCs, characters, containers, and menu verbs at runtime:
* **Items and NPCs:**
  * `SET: "old_key.room = pocket"` (or `hidden`, `room_id`) and `IF: "old_key.room == starting_cell"` — cleanly separates an object's location from regular state variables (the shorthand `old_key = pocket` remains supported).
  * `SET: "old_key.name = Golden key"` and `SET: "npc_guard.color = #00ff00"` — dynamically updates an object's display name or color during gameplay.
* **Unlocking and switching characters:**
  * `SET: "player_thief = enabled"` (or `player_thief.state = enabled`, `disabled`, `unknown`) — when another character is unlocked, the active character button in the menu **gently pulses** until the player opens it.
  * `SET: "PLAYER_ACTIVE = player_rat"` — immediately hands control over to another character from the script (e.g., mid-dialogue).
  * `SET: "player_prisoner.inventory = pocket, belt, backpack"` — changes a character's containers at runtime.
* **Inventory capacity and state (tearing and mending a backpack):**
  * `SET: "backpack.size = 0"` — reduces capacity to `0` (all excess items **automatically drop to the floor** in the current room; subtracting with `-=` never goes below `0`).
  * `SET: "backpack.size = infinite"` — sets unlimited capacity.
  * `SET: "backpack.name = Torn backpack"`, `SET: "backpack.empty = ..."`, `SET: "backpack.full = ..."` — dynamically updates the container's title and messages.
* **Action buttons in the menu (`[ACTIONS]`):**
  * `SET: "LOOK.ink = #ff5555"`, `SET: "USE.style = inverse bold"`, `SET: "GO.text = Walk"` — dynamically modifies a verb's color, style, or label at runtime.

> **Important naming rule:** Dot notation (`.`) in TAGE is reserved **exclusively** for object and action properties (`room`, `name`, `color`, `state`, `inventory`, `size`, `empty`, `full`, `ink`, `style`, `text`). For your own custom variables and character stats (such as health, strength, or reputation), always use an **underscore** (e.g., `player_hero_hp = 100`) so that math expressions (`+=`, `clamp(...)`) and `IF:` conditions evaluate properly.

---

## CHAPTER 4: How Fuzzy Search and Word Matching Work in `[COMMANDS]`

One of **TAGE**'s biggest strengths is that it never forces you to write robotic commands like `USE WHETSTONE BLUNT AXE`. Trigger lines in `[COMMANDS]` (and `[ALL]`) are written in **natural language without quotes**.

### Single-Phase and Two-Phase Commands
* **Single-phase command** (verb + 1 item or direction):
  ```text
  Examine blunt axe
  	"It is an old and completely dull axe."
  ```
* **Two-phase command** (verb + 1st item + preposition + 2nd item):
  ```text
  Use whetstone on blunt axe
  	"You draw the whetstone across the blade."
  ```
  *How it works during play:* When the player clicks **Use** and then **whetstone**, the engine detects that a longer phrase starting with *"Use whetstone..."* exists in the room's script. It displays `> Use whetstone on ...` on the command bar and waits for the player to click the second item (**blunt axe**).

### 3-Character Word Stems and Preposition Filtering
Even when an item's name in `[OBJECTS]` differs slightly from its form in a sentence (such as singular vs. plural forms or capitalization), the engine matches them automatically:
1. Normalizes characters and converts words to lowercase.
2. Compares the **first 3 characters of each word stem**, reliably linking singular and plural forms.
3. Ignores common prepositions, conjunctions, and articles (`on`, `to`, `with`, `in`, `into`, `at`, `from`, `for`, `and`, `the`, `a`, `an`), so both prepositional phrases (`Use whetstone on blunt axe`) and direct two-object phrases (`Give peanuts to Simpi` / `Give peanuts Simpi`) work seamlessly.
4. When a player clicks an item, the engine automatically adopts the phrased form directly from your script for the command bar.

### Exits and Movement (`GO`)
When the player clicks a movement verb (such as **Go**), the middle item panel automatically switches to the **exits list (`TEXT_TAB_EXITS`)**. The engine scans the current room for all lines starting with `Go ` (e.g., `Go east`, `Go into the tower`) and generates clickable buttons `[east]`, `[into the tower]`.
* **Conditional Exits & Dynamic Commands:** Any exit (`Go ...`) or command inside `[COMMANDS]` or `[ALL]` can be wrapped directly in an `IF:` / `ELIF:` / `ELSE:` block. While the condition is false, the exit will not appear in the **Exits:** panel at all and the command remains inactive:
  ```text
  [COMMANDS]
  	IF: "gate_unlocked == 1"
  		Go to courtyard
  			GOTO: "castle_courtyard"
  	ENDIF
  ```
* **Timed Events (`ON_IDLE` and `ON_TIMER`):** Special blocks inside `[COMMANDS]` (room-specific) or `[ALL]` (global) triggered automatically after a configured number of seconds:
  * **`ON_IDLE`:** Fires after `IDLE_TIME` seconds of player inactivity (resets on click or key press). Great for idle character remarks or subtle hints.
  * **`ON_TIMER`:** Fires after `ROOM_TIMER` seconds spent in the current room (great for timed puzzles, ticking bombs, or patrolling guards).
  ```text
  [DESCRIPTION]
  	ROOM_TIMER: 20

  [COMMANDS]
  	ON_TIMER
  		"Time is up! The guard caught you red-handed."
  		GOTO: "prison"

  	ON_IDLE
  		"[color=#7dff00]'Hey, is anyone still at the keyboard?'[/color]"
  ```

### Collapsible Inventory Accordion and Multi-Character Menu
* **Collapsible containers (`Inventory:`):** In the bottom-right panel, the player sees their assigned containers in the active character's color:
  * **Collapsed inventory:** `▸ Pocket (1/2)` (or simply `▸ Belt` for unlimited containers). When a new item enters a collapsed container, its header turns bold and **pulses** until clicked.
  * **Expanded inventory:** `▾ Pocket (1/2)` showing an indented list of stored items (newly added items pulse for 5 seconds) or the empty message.
  * **Newly revealed items in the room (`Nearby:`):** Whenever an action (`[COMMANDS]` / `[ALL]`) or timer (`ON_TIMER` / `ON_IDLE`) spawns or drops a new item or character into the current room, its entry in the left column turns bold and **pulses for 5 seconds** so the player never misses it (entering a room via `GOTO` does not trigger pulsing).
  * If a character has no `inventory` assigned, the entire `Inventory:` section is hidden for that character.
* **Character switcher (`PLAYER: ""`) and command coloring:** When `PLAYER: ""` is defined in `[ACTIONS]`, the active character's name and color appear in the verb grid. Clicking it lists all other known characters (`enabled` as well as grayed-out `disabled`; `unknown` characters stay hidden from the switcher while remaining visible in the room's `Nearby:` list). Upon switching characters, the engine automatically prints `TEXT_MSG_PLAYER_SWITCH` (default `"Playing as {player}"`) in the new character's color; composed and submitted commands inherit the active character's color as well (unless overridden by a verb's `ink` property).
---

## CHAPTER 5: Typewriter, Drop Caps, Graphics, and Transitions (`FADE_IN` / `FADE_OUT`)

### Inline Text Formatting (BBCode and HTML Tags)
Inside any story text (`"..."` or `""" ... """`), you can mix basic HTML tags (automatically converted to BBCode by the engine) with native Godot BBCode tags:

#### Font Styles (HTML and BBCode Syntax)
* **Bold:** `<b>bold text</b>` or `[b]bold text[/b]`
* **Italic:** `<i>italic text</i>` or `[i]italic text[/i]`
* **Underline:** `<u>underlined text</u>` or `[u]underlined text[/u]`
* **Strikethrough:** `[s]strikethrough text[/s]`
* **Combined styles:** `<b><i>bold italic</i></b>` or `[b][i]bold italic[/i][/b]`

#### Colors and Highlighting (BBCode Syntax)
* **Custom text color:** `[color=#ff5555]red text[/color]` *(write hex color codes **without quotes**)*.
* **Background highlight:** `[bgcolor=#333333]highlighted text[/bgcolor]`
* **Color + bold combined:** `<b>[color=#e5c07b]Golden Inscription[/color]</b>`

#### Line Breaks and Alignment
* **New line inside a single paragraph:** `<br>` (or `<p>`)
* **Text alignment:** `[center]centered text[/center]`, `[right]right-aligned text[/right]`

#### Dynamic Objects and Variables (`[...]`)
* **Object reference from `[OBJECTS]`:** `[object_id]` or `[golden coin]` — the engine removes the brackets and automatically colors the name using the item, NPC, or character color.
* **Memory variable output:** `[gold_counter]` — replaced with the variable's current value.

```text
"""
Carved into the stone slab is an <b>[color=#e5c07b]ancient inscription[/color]</b>:<br>
<i>"Whosoever enters the [dark corridor] without a [torch] shall never find the way back."</i>

[center][color=#ff5555]*** END OF CHAPTER ONE ***[/color][/center]
"""
```

### Typewriter Modes (`TEXT_WRITE_MODE` and `TEXT_WRITE_SPEED`)
Text in quotes `"..."` prints into the story console. Two settings control its pacing and style:
* **`TEXT_WRITE_MODE`:**
  * `"characters"` — prints letter by letter.
  * `"words"` — prints smoothly word by word *(default)*.
  * `"sentences"` — prints sentence by sentence (ending in `.`, `?`, `!`).
  * `"pages"` — displays the entire paragraph at once without delay.
* **`TEXT_WRITE_SPEED`:** Delay in seconds between steps (recommended range **`0.0` to `1.0`**; `0.0` prints immediately).

* **Player controls during animation:**
  * Clicking inside the text window or pressing **Space / Enter** immediately completes the currently printing paragraph (or advances to the next page in `"pages"` mode).

```text
[SETTINGS]
	TEXT_WRITE_MODE: "pages"
	TEXT_WRITE_SPEED: "0.03"
```

### Decorative Drop Cap (`INITIAL:`)
To start a chapter or room description with a large ornamental first letter spanning multiple lines (like an illuminated chronicle), place `INITIAL:` directly above the paragraph:
* **Syntax:** `INITIAL: <line_count 2..6> [font_slot] ["#hex_color"] [b|i|bi]`
* **Example:**
  ```text
  INITIAL: 3 3 "#e5c07b"
  "You sit on a damp straw cot inside a cold stone cell..."
  ```
* `INITIAL:` is **single-use** (applies only to the immediately following paragraph) and automatically inherits bold (`<b>`) and italic (`<i>`) formatting if the paragraph starts with them. *(Note: `INITIAL:` is ignored inside scrolling `ROLL:` credits.)*

### Images and Screen Layouts (`LAYOUT`, `IMAGE`, `IMAGE_MODE`)
* **`LAYOUT: "<mode> [scrollbar]"`** Controls where room artwork is displayed and how the story console's vertical scrollbar behaves:
  * **Layout modes:**
    * `"txt"` — pure text adventure without artwork *(default)*.
    * `"side_r"` — text on the left (65%), image on the right (35%).
    * `"side_l"` — image on the left (35%), text on the right (65%).
    * `"top"` — image in the top third of the screen (33%), text below.
    * `"bg"` — full-width background image across the upper scene behind the story text.
    * `"full"` — full-window background image extending beneath the semi-transparent bottom menu.
  * **Optional scrollbar parameter (space-separated):**
    * *(default when omitted)* — scrollbar space is permanently reserved (`always`), preventing line-wrap reflows while text prints (especially important with drop caps).
    * `"auto"` — scrollbar appears only when text exceeds window height (e.g., `LAYOUT: "txt auto"`).
    * `"noscroll"` — scrollbar is completely hidden (e.g., `LAYOUT: "bg noscroll"`; text can still be scrolled with the mouse wheel).
* **`IMAGE: "path/to/image.png"`** — Loads artwork into the active layout (or cutscene background). Writing `IMAGE: ""` clears the image from the scene.
* **`IMAGE_MODE:`** `"scale"` (stretch), `"fit"` (preserve aspect ratio), `"crop"` (fill with crop), `"center"` (1:1 centered).

### Smooth Fades (`FADE_OUT` and `FADE_IN`)
The engine provides **two independent transition overlays** — one for the story text console (`okno_historie`) and one for the entire window including the menu (`full`):
* **Syntax:** `FADE_OUT: <seconds> ["#hex_color"] [full] [async]` (and identically for `FADE_IN:`)
* **Default color from `PAPER` and automatic cutscene carryover:** If no custom color is given (such as `"#000000"` or `"#ffffff"` for a white flash), the engine automatically uses the current **`PAPER`** background color. If a cutscene ends with a different `PAPER` color than the target room, the engine smoothly carries that color over to the transition overlay (and the first `FADE_IN` without an explicit color adopts it) for a flicker-free transition.
* **Stateful overlay across `CLS` and `GOTO`:** Once closed with `FADE_OUT`, the curtain remains opaque across `CLS` and `GOTO` transitions until explicitly lifted with `FADE_IN` (it resets automatically only when loading a saved game or restarting). If the curtain is already lifted, calling `FADE_IN` again safely does nothing without flickering.
* **`full` parameter:** Fades **the entire window including the menu** (without `full`, only the story console fades).
* **`async` parameter:** Runs the fade in the background **concurrently with the typewriter** (the script does not wait for the fade to finish), allowing text to emerge as it types.

### Fonts and Font Slot Management (`FONT_SLOT_1..X`, `FONT:`, `MENU_FONT`)
**TAGE** lets you register an **unlimited number of fonts** (`FONT_SLOT_1` through `FONT_SLOT_X`) in `[SETTINGS]` and switch between them anywhere in your story or cutscenes using a single slot number.

#### Registering Fonts in `[SETTINGS]`
Assign either a **relative path to a font file** (`.ttf` or `.otf` inside your game folder) or an **OS system font prefixed with `sys:`** (e.g., `sys:Georgia`, `sys:Consolas`, `sys:Monospace`, `sys:Arial`). You may optionally append a space and a **default pixel size**:

```text
[SETTINGS]
	# Custom font files inside the game folder (never use res://):
	FONT_SLOT_1: "fonts/CascadiaCode-Regular.ttf"
	FONT_SLOT_2: "fonts/Tinos-Regular.ttf 22"
	FONT_SLOT_3: "fonts/PetitFormalScript-Regular.ttf 26"

	# Operating system fonts (always prefixed with sys:):
	FONT_SLOT_4: "sys:Monospace 20"
	FONT_SLOT_5: "sys:Georgia 18"

	# Default font slot and size for the bottom control menu (verbs, inventory, exits):
	MENU_FONT: "2"
	MENU_FONT_SIZE: "18"
```

#### Switching Fonts Mid-Story (`FONT:`)
Inside `[DESCRIPTION]`, `[COMMANDS]`, and `[CUTSCENE]`, switch the active font with `FONT: "<slot_number>"` (remains active for all subsequent paragraphs until changed again):

```text
[ROOM: library]
	[DESCRIPTION]
		FONT: "2"
		"An ancient chronicle lies open on the oak desk. In calligraphic script, the yellowed parchment reads:"
		FONT: "3"
		"\"Whoever seeks the cellar key must turn the third candlestick on the north wall.\""
		FONT: "1"
		"You jot the message down in your notebook."
```

### Multi-Line Text Blocks (`""" ... """`)
For longer narratives, letters, chronicles, or chapter intros, you do not need to wrap every paragraph in individual quotes `"..."`. Instead, enclose the entire block between **triple quotes `"""`** (always on their own lines):

* **Multi-line Texts (`"""`):** Single line breaks inside the block are treated as spaces (sentences flow continuously). **One blank line** ends the paragraph and starts a new one on the next line, while **two blank lines** insert a visible empty line between paragraphs.
* **Full formatting support:** Drop caps (`INITIAL:` applies to the first paragraph of the block), typewriter pacing (`TEXT_WRITE_MODE`), smart quotes (`CZECH_QUOTES`), BBCode (`<b>`, `<i>`), and colored object/variable references (`[item]`, `[variable]`) all work seamlessly inside triple-quoted blocks.

```text
[ROOM: old_library]
	TITLE: "Dusty Library"
	[DESCRIPTION]
		FONT: "2"
		INITIAL: 3 3 "#e5c07b"
		"""
		Tall oak bookshelves reach all the way to the vaulted ceiling, and the air smells of old parchment and beeswax. On the central reading lectern lies an open [heavy chronicle].

		By the fireplace in the corner, an elderly [librarian] dozes while a [brass key] rests on the side table beside him.
		"""
```
---

## CHAPTER 6: Cinematic Cutscenes (`[CUTSCENE]`), Subtitles (`SUBS`), Scrolling (`ROLL`), and Audio

Cutscenes are standalone `[CUTSCENE: name]` blocks that overlay the upper stage to play a cinematic sequence. They are launched with **`CUTSCENE_WINDOW: "name"`**.

### Cinematic Subtitles (`SUBS:`)
Displays centered subtitle lines with optional crossfade (`fade_sec`) and a contrasting backing bar (`BG:`):
```text
[CUTSCENE: intro]
	PAPER: "#0b0c10"
	IMAGE: "images/fortress_night.png"
	SUBS: "mid" 0.4
		INK: "#ffff00"
		BG: "#121212"
		FONT: "3"
		"You awaken at the chilly dawn of the year 2026."
		WAIT: 2.5
		"Heavy footsteps of patrolling guards echo from the corridor."
		WAIT: 2.5
		CLS
```
* Position `"low"` places subtitles near the bottom edge of the stage; `"mid"` places them dead center.

### Cinematic Cutscenes (`[CUTSCENE]`) vs. Standard Rooms (`[ROOM]`)
In **TAGE**, both block types have distinct roles:

* **`[CUTSCENE: _name]` (cinematic overlay sequence):** Acts as an embedded film sequence triggered mid-game (`CUTSCENE_WINDOW: "_name"`). A cutscene temporarily pauses and overlays the active room with its own background (`PAPER:`) and artwork (`IMAGE:`), projecting cinematic subtitles (**`SUBS:`**) or opening/closing scrolling credits (**`ROLL:`**). Once finished, the overlay cleans itself up automatically and gameplay resumes right where it left off.
* **`[ROOM: name]` (book-style and interactive scenes):** For classic opening chapters, long paged narratives with drop caps (`INITIAL:`), alternating full-screen illustrations with text (`LAYOUT:`, `IMAGE:`, `WAIT: 0`, `CLS`), and all playable locations, always use standard **`[ROOM]`** blocks.

The **`ROLL: <speed_px_s> [width_px|width%]`** command smoothly scrolls text from bottom to top (ideal for *Star Wars*-style opening crawls or end credits):
* The optional second parameter constrains the width of the centered text column (e.g., `ROLL: 45 60%` or `ROLL: 45 500`).
* Inside a `ROLL:` block, in addition to formatted text (`<b>`, `<i>`, `[b]`, `[i]`), you can embed a **game logo** using **`IMAGE: "images/logo.png" 280`**.

### Music and Sound Effects (`PLAY_MUSIC`, `STOP_MUSIC`, `PLAY_SOUND`)
**TAGE** supports background music playback and one-shot sound effects (`.ogg`, `.mp3`, `.wav`). All paths are specified **relative to the game folder** (never use `res://`).

#### `PLAY_MUSIC: "<path>" [volume 0-100] [once]`
Starts background music (with an automatic 1.5s crossfade). Optional parameters follow the path separated by spaces:
* **`<0-100>`** — track volume percentage (default `100`).
* **`once`** (or `noloop`) — plays the track once instead of looping continuously.

#### `STOP_MUSIC: [seconds]`
Stops currently playing background music with a smooth fade-out (runs asynchronously in the background without blocking text):
* **`<seconds>`** — fade-out duration in seconds (default `1.5`; `0` stops immediately).

#### `PLAY_SOUND: "<path>" [volume 0-100]`
Plays a one-shot sound effect concurrently with background music without interrupting it:
* **`<0-100>`** — sound effect volume percentage (default `100`).

```text
[ROOM: mysterious_forest]
	TITLE: "Dark Woods"
	[DESCRIPTION]
		# Start forest ambience looped at 80% volume:
		PLAY_MUSIC: "sounds/forest_wind.ogg" 80
		"You step beneath the canopy of ancient oaks. Wind rustles through the treetops."

	[COMMANDS]
		Use sharp axe on tree
			# One-shot axe chop sound at 90% volume (forest music keeps playing):
			PLAY_SOUND: "sounds/axe_chop.wav" 90
			"You bury the axe deep into the bark!"

		Go into cave
			# Smoothly fade out outdoor music while transitioning underground:
			STOP_MUSIC: 1.5
			GOTO: "deep_cave"
```
---

## CHAPTER 7: Complete `[SETTINGS]` and Command Reference Table

### Parameters in `[SETTINGS]`

| Key | Description and Allowed Values | Default Value |
| :--- | :--- | :--- |
| **`START_ROOM`** | **MANDATORY.** ID of the room where the game starts. | *(none — required)* |
| **`WINDOW_SCREEN`** | Window size and behavior: `"width height mode"` (`fixed`, `resizible`, `full`). | `"1280 720 fixed"` |
| **`WINDOW_TITLE`** | Game title displayed in the top window title bar. | `"TAGE - Text Adventure Game Engine"` |
| **`WINDOW_ICON`** | Relative path to a custom game icon inside the game folder (`.png`, `.ico`, `.webp`) — overrides the default TAGE engine icon in the title bar and taskbar (also used as the game thumbnail in the Launcher). | *(default TAGE icon)* |
| **`GAME_VERSION`** | Game version — recommended inside [ABOUT], also supported in [SETTINGS] (verified when loading `.tagesav` save files). | `"1.0"` |
| **`GAME_ENCRYPTED`** | `"on"` / `"off"` — Encrypts save files and locks the F12 Editor for release. | `"off"` |
| **`LAYOUT`** | Stage layout: `"txt"`, `"bg"`, `"full"`, `"top"`, `"side_r"`, `"side_l"`. | `"txt"` |
| **`IMAGE_MODE`** | Image scaling mode: `"scale"`, `"fit"`, `"crop"`, `"center"`. | `"scale"` |
| **`INK`** | Story font color (hex `#RRGGBB` or color name). | `"#e0e0e0"` |
| **`BG`** | Text line background color (`#RRGGBB`, `#RRGGBBAA`, or `"transparent"`). | `"transparent"` |
| **`PAPER`** | Story paper background color (ignored in `bg` and `full` modes). | `"#1a1a1a"` |
| **`MENU_BG`** | Background color of the bottom LucasArts panel. | `"#121212"` |
| **`MENU_INK`** | Base font and header color in the menu. | `"#e0e0e0"` |
| **`MENU_ACTIONS_INK`** | Default color for verb buttons. | `"#4fc3f7"` |
| **`MENU_ITEMS_INK`** | Color for clickable items in the menu and story text. | `"#ffb74d"` |
| **`MENU_NPC_INK`** | Color for NPC names (`npc_*`) in the menu and story text. | `"#ff79c6"` |
| **`MENU_EXITS_INK`** | Color for exits in the menu (`Exits:`) and story text wrapped in curly braces `{exit}`. | `"#4fc3f7"` |
| **`DISPLAY_MODE`** | Global display mode for the entire engine: `"normal"` (full colors), `"monochrome"` (grayscale, 0 saturation), `"night"` (dark blue-tinted night mode). Can also be changed at runtime via `SET:`. | `"normal"` |
| **`HIGHLIGHT_ITEMS`** | `"on"` / `"off"` — Globally enables or disables color highlighting for `[items]` and `[NPCs]` in text. | `"on"` |
| **`HIGHLIGHT_EXITS`** | `"on"` / `"off"` — Globally enables or disables color highlighting for `{exits}` in text. | `"on"` |
| **`MENU_SYSTEM_INK`** | Color for system buttons (*Save, Load, Restart, Quit*) and exits. | `"#81c784"` |
| **`MENU_BORDER_INK`** | Border color for menu buttons. | *(button color)* |
| **`MENU_HOVER_INK`** | Button highlight color on mouse hover. | `"#ffff00"` |
| **`MENU_HOVER`** | Button highlight color on mouse hover: `"<#hex|player> [complementary|analogous]"` (overrides `MENU_HOVER_INK`). | *(uses `MENU_HOVER_INK`)* |
| **`CMD_INK_OVERRIDE`** | `"on #hex"` / `"off"` — Overrides multi-colored command lines with one color. | `"off"` |
| **`FONT_SLOT_1..X`** | Registers a font into slot `1`–`X`: `"path/font.ttf [size]"`. | *(system font)* |
| **`FONT`** | Active font slot for story text (`1` to `9`). | `"1"` |
| **`MENU_FONT`** | Active font slot for the bottom LucasArts menu (`1` to `9`). | `"1"` |
| **`MENU_FONT_SIZE`** | Menu button font size in pixels (`10` to `32`). | `"16"` |
| **`MENU_ACTIONS_COLUMNS`** | Number of verb columns on the left side of the menu (`1` to `6`). | `"3"` |
| **`TEXT_WRITE_MODE`** | Typewriter mode: `"characters"`, `"words"`, `"sentences"`, `"pages"`. | `"words"` |
| **`TEXT_WRITE_SPEED`** | Typewriter step delay in seconds (`0.0` to `1.0+`). | `"0.02"` |
| **`CZECH_QUOTES`** | `"on"` / `"off"` — Converts single quotes `'word'` into typographic quotes `„word“` (central European style). | `"on"` |
| **`TYPO_BIND_WORDS`** | List of short prepositions/conjunctions bound with non-breaking spaces to prevent single-letter line wraps (or "off"). | `"v s z k o u a i..."` |
| **`TEXT_MSG_SAVED`** | Save confirmation message (supports `{slot}` placeholder). | `"Game saved successfully. [{slot}]"` |
| **`TEXT_MSG_LOADED`** | Load confirmation message (supports `{slot}` placeholder). | `"Game loaded successfully. [{slot}]"` |
| **`TEXT_MSG_QUICKSAVED`** | Quick save (`F5`) message (supports `{slot}` placeholder). | `"Quick save completed: [{slot}]"` |
| **`TEXT_MSG_QUICKLOADED`** | Quick load (`F6`) message (supports `{slot}` placeholder). | `"Quick load completed: [{slot}]"` |
| **`CLS_AFTER_GOTO_MOVE`** | `"on"` / `"off"` — Automatically clears the story console (`CLS`) upon `GOTO` or `MOVE`. | `"off"` |
| **`TEXT_MSG_DIZZY`** | Message displayed when stumbling off-course during active disorientation (`dizzy_steps > 0`). | `""` *(silent stumble)* |
| **`TEXT_MSG_DIZZY_END`** | Message displayed the moment disorientation wears off (`dizzy_steps` reaches `0`). | `""` *(silent recovery)* |
| **`TEXT_MSG_PLAYER_SWITCH`** | Message printed with `TEXT_DEFAULT_PROMPT` in the new character's color when switching characters (supports `{player}`, `""` = disabled). | `"Playing as {player}"` |
| **`TEXT_FULL_INVENTORY`** | Default message when attempting to add an item to a full container. | `"Your inventory is full."` |
| **`PLAYER_ACTIVE`** | ID of the default active character from `[OBJECTS]` (e.g., `"player_prisoner"`). | *(first `player_*`)* |
| **`IDLE_TIME`** | Inactivity time in seconds before `ON_IDLE` triggers (`0` = disabled). | `"0"` |
| **`ROOM_TIMER`** | Room time limit in seconds before `ON_TIMER` triggers (`0` = disabled). | `"0"` |

*(Additional localization keys in `[SETTINGS]`: `TEXT_DEFAULT_PROMPT`, `TEXT_TAB_ROOM`, `TEXT_TAB_INVENTORY`, `TEXT_TAB_EXITS`, `TEXT_TAB_PLAYERS`, `TEXT_SYS_SAVE`, `TEXT_SYS_LOAD`, `TEXT_SYS_RESTART`, `TEXT_SYS_QUIT`, `TEXT_CONFIRM_RESTART_TITLE`, `TEXT_CONFIRM_RESTART_BODY`, `TEXT_CONFIRM_RESTART_OK`, `TEXT_CONFIRM_RESTART_CANCEL`, `TEXT_CONFIRM_QUIT_TITLE`, `TEXT_CONFIRM_QUIT_BODY`, `TEXT_CONFIRM_QUIT_OK`, `TEXT_CONFIRM_QUIT_CANCEL`, `TEXT_NO_DESCRIPTION`, `TEXT_DEFAULT_NOTHING`, `TEXT_EMPTY_INVENTORY`, `TEXT_EMPTY_ROOM`, `TEXT_EMPTY_EXITS`.)*

#### How `MENU_HOVER` and `MENU_HOVER_INK` Work (Including Character Switching)

* **`MENU_HOVER`** uses the syntax **`"<#hex|player> [complementary|analogous]"`** to control how clickable buttons in the bottom menu highlight on mouse hover (and can also be changed mid-game).
* If **`MENU_HOVER`** is omitted, the engine falls back to **`MENU_HOVER_INK`** (default `"#ffff00"`). Whenever `MENU_HOVER` is set, it overrides `MENU_HOVER_INK`:

| `MENU_HOVER` Value | Base Color Source | Effect of Switching Active Character (`PLAYER_ACTIVE`) |
| :--- | :--- | :--- |
| **`"#ffff00"`** *(hex only, or omitted → uses `MENU_HOVER_INK`)* | From the specified **`#hex`** (or **`MENU_HOVER_INK`**) | **None** — all buttons always highlight in this fixed color regardless of which character is active. |
| **`"#4fc3f7 complementary"`** / **`"#4fc3f7 analogous"`** | From the specified **`#hex`** + hue shift of `+180°` (`complementary`) or `+30°` (`analogous`) | **None** — the hover color is calculated from the fixed hex code. |
| **`"player"`** | Directly from the **active character's `color`** (`player_*` in `[OBJECTS]`) | **Immediate** — buttons highlight in the exact color of the currently controlled character. |
| **`"player complementary"`** | From the **active character's `color`** + `+180°` hue shift | **Immediate** — calculates the opposite (high-contrast) color from the current character (e.g., blue character → orange hover; pink character → green hover). |
| **`"player analogous"`** | From the **active character's `color`** + `+30°` hue shift | **Immediate** — calculates an adjacent (harmonious) hue from the current character (e.g., blue character → cyan hover; pink character → purple hover). |

---

### Flow and Control Commands (`[DESCRIPTION]`, `[COMMANDS]`, `[ALL]`, `[CUTSCENE]`)

* **`GOTO: "room_id"`** — Moves the active character to the target room (including teleporting to coordinates `"x_y_z"`) and immediately prints its description (works both inside `[COMMANDS]` responses and at the end of intro sequences inside `[DESCRIPTION]`, e.g., transitioning automatically from `start_room` into the first playable location).
* **`MOVE: "<direction>"`** — Relative 1-step movement on an `x_y_z` coordinate grid. Supports 8 planar directions (`north`/`n`, `northeast`/`ne`, `east`/`e`, `southeast`/`se`, `south`/`s`, `southwest`/`sw`, `west`/`w`, `northwest`/`nw`) and vertical movement (`up`/`u`, `down`/`d`). When `DEFAULT_GRID` is not active, the engine automatically verifies that the target room exists and prevents stepping out of bounds.
* **`SET: "expression"`** — Sets a variable (`SET: "key_found = true"`), moves an item (`SET: "old_key = pocket"` or `SET: "old_key.room = hidden"`), modifies object, character, container, or action properties (`backpack.size = 0`, `LOOK.ink = "#ff0000"`, `PLAYER_ACTIVE = player_rat`), or evaluates math (`+=`, `-=`, `*=`, `/=`, `randi_range(1, 6)`).
* **`IF: "condition"` / `ELIF: "condition"` / `ELSE:` / `ENDIF`** — Indented conditional branching closed with `ENDIF` (`==`, `!=`, `<`, `>`, `<=`, `>=`, combined `AND`, `OR`, `NOT`, and parentheses `(...)` on a single line).
  * **Built-in State Variables in Conditions:** In addition to custom variables, conditions can directly evaluate `CURRENT_ROOM` (current room ID), `CURRENT_PLAYER` (active character ID), `step_counter`, `gold_counter`, and `pos_x`, `pos_y`, `pos_z`, `play_time`, `idle_time_elapsed`, and `room_time_elapsed`.
* **`WAIT: <seconds> [skip]`** — Pauses script execution. **`WAIT: 0`** waits for a mouse click or `Space`; adding `skip` allows the player to skip a timed pause.
* **`CLS`** — Clears existing text from the story console (inside a `SUBS:` block, hides the current subtitle).
* **`RESTART`** — Opens the confirmation dialog to restart the entire game.
* **`INITIAL: <2..6> [slot] ["#hex"] [b|i|bi]`** — Creates a decorative drop cap for the following paragraph.
* **`IMAGE: "path" [width_in_roll]`** — Sets the room illustration, cutscene background, or logo inside `ROLL:`.
* **`FADE_OUT: <sec> ["#hex"] [full] [async]`** — Smoothly fades out the story window (or the whole screen with `full`).
* **`FADE_IN: <sec> ["#hex"] [full] [async]`** — Smoothly fades the scene back in.
* **`CUTSCENE_WINDOW: "scene_id" | "hide"`** — Launches or closes a full-stage cutscene.
* **`SUBS: "low|mid" [fade_sec]`** — Indented cinematic subtitle block inside a cutscene.
* **`ROLL: <speed_px_s> [width_px|width%]` / `ENDROLL`** — Indented scrolling credits block inside a cutscene closed with `ENDROLL`.
* **`PLAY_MUSIC: "path"` / `STOP_MUSIC` / `PLAY_SOUND: "path"`** — Controls background music (with crossfades) and sound effects.

---

## CHAPTER 8: Saving Progress (`.tagesav`), Packaging (`.tage`), and Keyboard Shortcuts

### Save Game System (LucasArts Save/Load & Quick Save)
* All save files are stored inside the **`saves/`** subfolder with the **`.tagesav`** extension.
* **Save Manager (`Save` / `Load` in the menu):**
  * Save slots are neatly **grouped by date** and arranged in columns (**24h time** | **Save / Room name** | **`[QUICKSAVE]`** badge).
  * Each entry includes a checkbox (**checkmark**) allowing you to select multiple old saves at once and safely remove them with **Delete** (with a confirmation dialog).
  * Double-clicking a row (or pressing `Enter`) immediately saves or loads that slot.
* **Clean scene loading:** When loading a saved game (from the menu or via `F6`), the engine clears old console text (`CLS`) and displays a clean description of the loaded room without a distracting system confirmation banner.
* **Save integrity protection:** When loading, the engine automatically verifies that the save belongs to the same game (`WINDOW_TITLE`), matching version (`GAME_VERSION`), and matching encryption mode (`GAME_ENCRYPTED`).

### Releasing Your Final Game (`📦 PACKAGE GAME (.tage)`)
* Inside the built-in **Ctrl + F12 Editor**, click the **`📦 PACKAGE GAME (.tage)`** button at the bottom.
* The engine writes an encrypted package with the **`.tage`** extension and automatically sets `GAME_ENCRYPTED: "on"` inside it.
* Players of the release build cannot open the Editor or Inspector, and their `.tagesav` save files are encrypted.

### Keyboard Shortcuts Overview
* **`F5`** — Quick save (`saves/quicksave.tagesav`) *(active once the typewriter finishes printing)*.
* **`F6`** — Quick load (`saves/quicksave.tagesav`).
* **`Space` / Left Mouse Button** — Immediately finish printing the current paragraph or advance past `WAIT: 0`.
* **`Ctrl + F11`** — Toggle **Live Inspector** (real-time RAM variables, object locations, and settings).
* **`Ctrl + F12`** — Toggle **Authoring Script Editor** (live script editing and instant scene preview).
* **`Ctrl + Space`** — Trigger **context-aware code completion** in the Editor (displays syntax, default values, and a color picker).
* **`ESC`** — Close an open dialog or the Editor; if no dialog is open, prompts to quit the game.

### Built-in Script Editor Tools (`Ctrl + F12`)
* **`☰` Sections Outline:** A toggleable left-hand navigation panel listing all sections and rooms in file order. Click any entry to jump straight to it; moving the caret automatically highlights the active section.
* **`{x}` Objects & Variables Panel (`OBJECTS & VARS`):** A toggleable second left-hand column that live-lists all objects, NPCs, inventories, user variables, actions, and built-in system symbols (`CURRENT_ROOM`, `hidden`, etc.). **Left-click** to jump to its definition in the script; **right-click** to insert its name at the caret.
* **Visual Block Nesting & Color Previews:** Each level of tab indentation is shaded with subtle translucent layers ("sets within sets") for instant structural clarity. Hex color codes (`#RRGGBB`) render in readable string color and display a live color swatch preview on mouse hover.
* **`↩` Word Wrap:** Toggles line wrapping to the editor window width. Wrapped lines display a dark turquoise margin bar with a `↩` symbol on the right edge so they remain clearly distinguishable from hard line breaks.
* **`¶` Whitespace Characters:** Enabled by default to reveal hidden tabs and spaces for easy indentation verification.
* **`Ctrl + Shift + F` (`Format`):** Auto-aligns tab indentation (using `ENDIF` and `ENDROLL`) and dynamically wraps long paragraphs inside triple-quoted `""" ... """` blocks to fit the editor width (capped at 85 characters). The entire formatting pass is recorded as a single undo step (`1× Ctrl + Z`).
* **`↶` / `↷` Undo & Redo History:** Step backward or forward through edits (`Ctrl + Z` / `Ctrl + Y`), or hold / right-click either button to open the edit history and jump directly to a previous state.
* **`Line: yyy, Col: xxx`:** Bottom-right status indicator showing the current caret line, column, and selected character count.
* **Unsaved changes guard on TAGE exit:** If you have unsaved edits in the Script Editor and attempt to close either the Editor window or the entire TAGE application (via titlebar close button, System Menu, or `Alt + F4`), the engine prompts you with a confirmation dialog first.
* **`🗺 yEd` Game Graph Export (`.graphml`):** With a single click, exports two `.graphml` files into the game folder for **yEd / yEd Live** (recommended layout: *Layout -> Hierarchical*):
  * **`*_logic_map.graphml` (Complete Logic Map):** Visualizes all rooms, trigger commands, `IF` / `ELIF` / `ELSE` branches, `SET` mutations, and dashed red data-dependency edges linking `SET` to `IF`.
  * **`*_world_map.graphml` (World Geography Map):** Visualizes only rooms and direct navigation edges (`GOTO` / `MOVE`) labeled with exit commands and unlock conditions.

---

## CHAPTER 9: Practical Use Cases and Best Practices

This chapter demonstrates proven design patterns from real **TAGE** games that you can copy directly into your own projects.

### Use Case 1: Tearing, Mending, and Magically Expanding a Backpack
When you assign a capacity (`size`) to an inventory, the engine monitors the number of items stored inside. If you reduce capacity below the current item count during gameplay, **excess items automatically spill onto the floor in the current room**.

```text
[OBJECTS]
	backpack = "Leather backpack"
		size = 10
		empty = "The backpack is completely empty."
		full = "The backpack is bursting at the seams."

[COMMANDS]
	# 1. Tearing the backpack (items inside immediately drop to the current room):
	Use sharp axe on backpack
		SET: "backpack.size = 0"
		SET: "backpack.name = Torn backpack"
		SET: "backpack.empty = The backpack is slashed open and empty."
		SET: "backpack.full = Anything you put in would fall straight through the hole."
		"The sharp axe rips a huge gash in the backpack and everything spills onto the floor!"

	# 2. Sewing the backpack with needle and thread:
	Use needle on backpack
		SET: "backpack.size = 10"
		SET: "backpack.name = Leather backpack"
		SET: "backpack.empty = The backpack is completely empty."
		SET: "backpack.full = The backpack is bursting at the seams."
		"You deftly stitch the tear in the backpack closed."

	# 3. Magical expansion to unlimited capacity:
	Use magic scroll on backpack
		SET: "backpack.size = infinite"
		"The backpack transforms into a bottomless bag of holding!"
```

---

### Use Case 2: Multi-Character Cooperation and Handing Off Control in Dialogue
In **TAGE**, you can combine two multi-character playstyles:
1. **Free player switching** (via `PLAYER: ""` in `[ACTIONS]`): As soon as you unlock a hidden (`unknown`) or locked (`disabled`) character with `SET: "player_thief = enabled"`, the active character button gently pulses in the menu.
2. **Narrative control handoff** (*Indiana Jones and the Fate of Atlantis* style): Characters pass control directly during dialogue via `SET: "PLAYER_ACTIVE = ..."` — which works even if you omit `PLAYER: ""` from `[ACTIONS]` altogether.

```text
[OBJECTS]
	player_prisoner = "Prisoner"
		room = "starting_cell"
		color = "#4fc3f7"
		state = "enabled"
		inventory = "pocket"

	player_thief = "Thief"
		room = "guarded_block"
		color = "#ff79c6"
		state = "disabled"
		inventory = "backpack"

	# Character with no inventory and state = unknown (hidden in PLAYER: switcher, but visible in room Nearby: list):
	player_rat = "Rat Spirit"
		room = "starting_cell"
		color = "#a6e22e"
		state = "unknown"

[COMMANDS]
	# Unlocking a locked character from afar:
	Examine bars
		IF: "player_thief.state == disabled"
			SET: "player_thief.state = enabled"
			"Through the bars you spot the Thief in the corridor — you can now switch to her!"
		ENDIF

	# Immediate control handoff during conversation:
	Talk to Rat Spirit
		"\"Squeak! I'll slip through the crack under the door and unlock it from the other side.\""
		SET: "PLAYER_ACTIVE = player_rat"
```

---

### Use Case 3: Shared Containers and Bulk Item Transfers (`SET:`)
In **TAGE**, you can transfer items in bulk in two ways:

1. **Handing over an entire container with its contents (assigning an inventory to another character):**
   ```text
   Give backpack to Thief
   	SET: "player_prisoner.inventory = pocket"
   	SET: "player_thief.inventory = backpack"
   	"You hand the leather backpack and everything inside it to the Thief."
   ```

2. **Bulk transfer of contents between inventories and rooms (`SET: "source = target"`):**
   * `SET: "satchel = belt"` — moves all items from `satchel` into `belt`.
   * `SET: "backpack = CURRENT_ROOM"` — dumps the entire contents of `backpack` onto the floor in the current room (or `"hidden"` to hide them).
   * `SET: "CURRENT_ROOM = backpack"` (or `"starting_cell = backpack"`) — gathers all loose items in the room into `backpack`.

   **Bulk transfer rules:**
   * **What moves and what stays:** Only regular items are moved. Playable characters (`player_*`) and NPCs (`npc_*`) are never moved by `CURRENT_ROOM = backpack`.
   * **When space runs out:** The engine transfers items one by one until the target container reaches its capacity (`size`). Once full, the transfer stops, **remaining items stay in their original location** (in the source container or room), the engine prints the container's `full` message, and aborts the rest of the command block (so text like *"You picked up everything"* will not print).

---

### Use Case 4: Common Authoring Mistakes and How to Avoid Them
* **Using `res://` in asset paths:** Never write `res://images/pic.png` in a game script; always use relative paths like `"images/pic.png"` so your game works properly after packaging into `.tage`.
* **Forgetting `PAPER` carryover after a cutscene:** If a cutscene changes `PAPER` (background color), use `FADE_IN: 1.5 async` upon returning to the room — the engine automatically carries the cutscene's background color into the fade overlay for a seamless transition.
* **Forced phrasing in brackets:** You do not need to write stiff phrasing in story text — natural forms inside `[...]` are matched and colored automatically by the 3-character fuzzy matcher.
---

### Use Case 5: Random Numbers, Dice Rolls, and Math in `SET:`
The engine evaluates the right-hand side of `SET:` using Godot's built-in mathematical expression parser (`Expression`), giving you direct access to randomization, rounding, and clamping functions:

* **`randi_range(min, max)`** — random integer between `min` and `max` inclusive (e.g., a six-sided die roll `randi_range(1, 6)`).
* **`randi() % N`** — random integer from `0` to `N - 1` (e.g., `randi() % 100` for percentages `0..99`).
* **`randf()`** — random float between `0.0` and `1.0`.
* **`clamp(value, min, max)`** — clamps the result to an allowed range (great for health `0..100`).
* **`min(a, b)`, `max(a, b)`, `abs(x)`, `round(x)`, `floor(x)`, `ceil(x)`** — standard math operations.

```text
# 1. Rolling a six-sided die at the tavern:
Roll die
	SET: "roll = randi_range(1, 6)"
	"You rolled a [roll]!"
	IF: "roll >= 5"
		SET: "gold_counter += 5"
		"You won 5 gold coins!"
	ELSE:
		"No luck this time."

# 2. Percentage chance of success (e.g., lockpicking — 40% chance):
Use lockpick on chest
	SET: "chance = randi_range(1, 100)"
	IF: "chance <= 40"
		SET: "chest_open = true"
		"The lock clicks open! The chest is unlocked."
	ELSE:
		"The lockpick slips inside the keyhole."

# 3. Healing capped at maximum health (never exceeds 100):
Drink healing potion
	SET: "hp = clamp(hp + 35, 0, 100)"
	"You drink the potion. Current health: [hp] / 100."
```

---

### Use Case 6: Cinematic Cutscenes, Subtitles (`SUBS:`), and Scrolling Credits (`ROLL:`)
`[CUTSCENE: _name]` sections are designed for automated narrative sequences, intros, or end credits. Players can speed up or skip animations at any time by clicking or pressing Space.

* **`SUBS: "<position>" <opacity>`** — displays a semi-transparent subtitle bar over the cutscene artwork or background. Position can be `"low"` or `"mid"` (e.g., `SUBS: "mid" 0.4`).
* **`ROLL: <speed_px_s> <width_%>`** — smoothly scrolls text from bottom to top (e.g., `ROLL: 60 60%` scrolls at 60 pixels per second inside a column spanning 60% of the window width). Supports BBCode (`<b>`, `<i>`), drop caps (`INITIAL:`), images (`IMAGE:`), and `[...]` variables/items.
* **Local style overrides:** `PAPER:`, `INK:`, `BG:`, and `FONT:` inside a cutscene apply only to that cutscene; when it ends, the engine automatically carries its background color into the transition overlay for a smooth return to gameplay.

```text
[CUTSCENE: _game_intro]
	PAPER: "#1a0d1f"
	PLAY_MUSIC: "sounds/intro_theme.ogg"

	# 1. Subtitles centered on screen with 40% backing opacity
	SUBS: "mid" 0.4
		INK: "#ffff00"
		BG: "#000000"
		FONT: "3"
		"You awaken at the chilly dawn of the year 2026."
		WAIT: 2.5
		"Heavy footsteps of patrolling guards echo from the corridor..."
		WAIT: 2.5
		CLS

	# 2. Smoothly scrolling opening crawl and artwork (60 px/s, 65% window width)
	ROLL: 60 65%
		INK: "#fefedd"
		FONT: "2"
		INITIAL: 3 3 "#e5c07b"
		"<b>ESCAPE FROM THE FORTRESS</b>"
		""
		"You sit on a damp straw cot inside a cold stone cell. Leaning against the wall is a [blunt axe] beside an old [whetstone]."
		""
		"<b>Story & Design</b>"
		"Game Author"
		IMAGE: "images/fortress_intro.png" 240

# Triggering the cutscene on first entry into the room:
[ROOM: starting_cell]
	[DESCRIPTION]
		IF: "intro_played == false"
			CUTSCENE_WINDOW: "_game_intro"
			SET: "intro_played = true"
			STOP_MUSIC: 1.5
			FADE_IN: 2.0 async
		"You look around the gloomy cell..."
```

---

### Use Case 7: Decorative Drop Caps (`INITIAL:`) and Colored Object Highlights in Text
For a classic book-style presentation on chapter or room introductions, **TAGE** provides native drop-cap support with automatic text wrapping:

* **Syntax:** `INITIAL: <line_count> <size_multiplier> "<hex_color>"`
  * **`<line_count>`** — number of lines the drop cap spans (e.g., `3` lines; after the 3rd line, the remaining paragraph wraps back to full width beneath the drop cap).
  * **`<size_multiplier>`** — scale multiplier for the initial letter relative to body text (e.g., `3` = triple size).
  * **`"<hex_color>"`** — drop-cap color (optional; defaults to current `INK` if omitted).
  * *(Note: `INITIAL:` always applies once to the **immediately following paragraph** in quotes.)*

* **Combining with object coloring (`[...]`):**
  * Whenever you write `[object_id]` or `[blunt axe]`, `[guard]`, `[Knight]` in story text, the engine strips the brackets and automatically colors the name:
    * **Items** in `MENU_ITEMS_INK`
    * **NPCs (`npc_*`)** in `MENU_NPC_INK`
    * **Playable characters (`player_*`)** in their personal `color` defined in `[OBJECTS]`
  * Colored object links work cleanly even along the wrap boundary beneath a drop cap — an item name will never split awkwardly mid-phrase.

```text
[ROOM: throne_room]
	TITLE: "Throne Room"
	[DESCRIPTION]
		FONT: "3"
		INITIAL: 3 3 "#e5c07b"
		"You stride across the crimson carpet toward the carved throne. On a pedestal gleams the [golden crown], flanked by the [captain of the guard]. Beside the tall window stands the [Alchemist]."
		"The next paragraph continues in regular body text without a drop cap."
```

---

### Use Case 8: Building Conditions Properly (`IF:` / `ELIF:` / `ELSE:` / `ENDIF`)
Inside `IF: "..."` and `ELIF: "..."`, you can chain checks using `AND` or `OR` (use either `AND` or `OR` on a single line; combine both via nested `IF:` blocks):

* **Comparisons:** `==` (equals), `!=` (not equals), `<`, `>`, `<=`, `>=`
* **Logical operators:** `AND`, `OR`

```text
# 1. Check whether the player holds an item (in any assigned container) and another item:
IF: "axe == pockets OR axe == backpack"
	IF: "whetstone == backpack"
		"You have both the axe and the whetstone ready for sharpening."
	ENDIF
ENDIF

# 2. Combine multiple conditions (currency, quest state, and character location):
IF: "gold_counter >= 10 AND guard_bribed == false AND player_prisoner == guarded_block"
	SET: "gold_counter -= 10"
	SET: "guard_bribed = true"
	"You bribe the guard."

# 3. Check playable character state (always via .state: enabled / disabled / unknown):
IF: "player_thief.state == enabled AND NOT guard_awake"
	"The Thief is ready and the guard is asleep."

# 4. Multi-stage branching using IF / ELIF / ELSE / ENDIF:
Examine chest
	IF: "chest_open == true"
		"The chest is already wide open."
	ELIF: "golden_key == pockets OR lockpick == pockets"
		"The chest is locked, but you have a tool to open it!"
	ELSE:
		"The chest is locked and you don't have the key."
	ENDIF
```

---
### Use Case 9: Conditional Exit and Secret Passage (`IF:` + `GO ...`)

In **TAGE**, the **Exits:** panel only displays `GO ...` commands whose `IF:` condition currently evaluates to true. This makes it effortless to create secret doors, collapsed tunnels, or gates that only appear in the menu after unlocking them or moving a piece of furniture.

```text
[OBJECTS]
	secret_button = "discreet button"
		room = "study"

[ROOM: study]
	TITLE: "Old Study"

	[DESCRIPTION]
		"You are standing in a dusty study. A heavy oak bookcase leans against the wall, and a [secret_button] rests on the desk."

	[COMMANDS]
		# Standard exit, always visible:
		GO to the hallway
			GOTO: "hallway"

		# Hidden exit – invisible in the Exits menu until 'bookcase_moved' equals 1:
		IF: "bookcase_moved == 1"
			GO into the secret passage
				GOTO: "secret_passage"

		# Action that unlocks the exit and immediately reveals it in the menu:
		USE discreet button
			IF: "bookcase_moved == 1"
				"The button is already pressed and the secret passage stands open."
			ELSE:
				SET: "bookcase_moved = 1"
				PLAY_SOUND: "assets/sounds/secret_door.ogg"
				"A sharp click echoes through the room as the heavy bookcase slides aside, revealing a way {into the secret passage}."
```

---

### Use Case 10: Timed Events and Idle Prompts (`ROOM_TIMER` and `IDLE_TIME`)

The engine tracks two independent timers in seconds:
* **`ROOM_TIMER` + `ON_TIMER`:** Counts elapsed seconds since entering the current room (ideal for ticking traps, approaching guards, or timed puzzles).
* **`IDLE_TIME` + `ON_IDLE`:** Counts elapsed seconds of player inactivity since the last click or key press (great for character quips, impatient NPCs, or subtle hints).

```text
[SETTINGS]
	START_ROOM: "cell_corridor"
	# Global idle timeout (30 seconds across the entire game, can be overridden per room):
	IDLE_TIME: 30

[ALL]
	# Global reaction if the player does not click anything for 30 seconds:
	ON_IDLE
		"[color=#7dff00]'Hello? Anyone still at the keyboard? We've got a game to beat!'[/color]"

[ROOM: guarded_hall]
	TITLE: "Main Corridor"

	[DESCRIPTION]
		# Local room timer – the guard returns exactly 15 seconds after entering this room:
		ROOM_TIMER: 15
		"You slipped into the main corridor. Heavy footsteps echo from around the corner—you only have seconds to hide!"

	[COMMANDS]
		# Triggers automatically after 15 seconds in this room:
		ON_TIMER
			PLAY_SOUND: "assets/sounds/alarm.ogg"
			"Too late! The guard turned the corner, caught you in his flashlight beam, and marched you back to your cell."
			GOTO: "starting_cell"

		GO into the air vent
			"You scrambled into the narrow vent just seconds before the guard stepped into the hall!"
			GOTO: "air_vent"
```

---

## CHAPTER 10: Advanced Mechanics (3D Grid Maps and Disorientation Mode)

Alongside classic interconnected rooms, **TAGE** includes two built-in systems for mazes, open terrains, and character status effects.

### 3D Grid Maps (`DEFAULT_GRID` and Relative `MOVE:`)
When building a forest, desert, underground maze, or multi-story building, you can connect rooms using coordinate IDs **`x_y_z`** (e.g., `"0_0_0"`, `"1_0_0"`, `"-1_2_0"`) and the **`MOVE:`** command.

* **Two ways to build grid maps:**
  1. **Explicitly defined rooms `[ROOM: x_y_z]`:** Define only the rooms that exist on your map (e.g., `0_0_0` through `1_1_0`). Before every `MOVE:` step, the engine automatically verifies that the target coordinate room exists — preventing players from ever stepping out of bounds.
  2. **Infinite template `DEFAULT_GRID`:** If you enable `DEFAULT_GRID: "0 0 0"` in `[SETTINGS]` and define `[ROOM: default_grid]`, the player can move freely across open coordinates without writing individual rooms (you can enforce boundaries via `IF:` conditions).

* **Supported `MOVE:` directions (1-step movement):**
  * **Cardinal directions:** `"north"` (`"n"`), `"south"` (`"s"`), `"east"` (`"e"`), `"west"` (`"w"`)
  * **Diagonal directions:** `"northeast"` (`"ne"`), `"northwest"` (`"nw"`), `"southeast"` (`"se"`), `"southwest"` (`"sw"`)
  * **Vertical movement (Z-axis):** `"up"` (`"u"`), `"down"` (`"d"`)
  * *(Note: For multi-tile jumps or teleportation, use `GOTO: "2_0_0"`.)*

* **Using coordinates in conditions and text:**
  * The engine automatically maintains system variables **`pos_x`**, **`pos_y`**, and **`pos_z`**.
  * Items in `[OBJECTS]` can be placed directly at specific coordinates, e.g., `room = "2_-1_0"` (X=2, Y=-1, Z=0).
    ```text
    [ROOM: default_grid]
    	TITLE: "Dark Woods"
    	[DESCRIPTION]
    		IF: "pos_x == 2 AND pos_y == -1"
    			"You stand beside an old stone well deep in the forest."
    		ELSE:
    			"Dense trees surround you on all sides (coordinates [[pos_x], [pos_y]])."
    ```

---

### Built-in Disorientation / Dizzy Mode (`dizzy_mode`)
The engine includes native disorientation simulation (for alcohol, stunning spells, poison, heatstroke, or dense fog).

* **System variables:**
  * **`dizzy_steps`** — remaining turns/steps the effect lasts (automatically decrements by `1` on each `MOVE:`).
  * **`dizzy_chance`** — percentage chance (`0` to `100`) that the character stumbles in an unintended direction when attempting to move.
  * **`dizzy_mode`** — effect behavior (`"random"` = random direction, `"reverse"` = opposite direction).
* **Localization keys in `[SETTINGS]` (can also be updated at runtime via `SET:`):**
  * `TEXT_MSG_DIZZY: "Your head spins and you stagger off in a completely different direction..."`
  * `TEXT_MSG_DIZZY_END: "Your head finally clears."`

```text
# Example usage on a mug of ale (can similarly represent fog, poison, or heatstroke):
Drink mug of ale
	SET: "TEXT_MSG_DIZZY = Your head spins and you stagger off in another direction..."
	SET: "TEXT_MSG_DIZZY_END = You have sobered up."
	SET: "dizzy_steps = 5"
	SET: "dizzy_chance = 75"
	SET: "dizzy_mode = random"
	"You drain the mug of strong dwarven ale to the last drop. The world begins to sway!"
```

---

## CHAPTER 11: Complete Single-Character Game Template

If you are creating a classic adventure for a single protagonist, omit `PLAYER: ""` from `[ACTIONS]` and define only one character in `[OBJECTS]`. The character switcher will not appear in the menu at all, while the collapsible inventory accordion, capacity limits, and pulsing notifications remain fully active.

*(Tip: If you are writing a purely narrative game without an inventory, omit `inventory = ...` from the character as well and the right-hand `Inventory:` column will automatically hide.)*

```text
[ABOUT]
	NAME: "Secret of the Old Tower"
	AUTHOR: "Author"

[SETTINGS]
	START_ROOM: "outside_tower"
	PLAYER_ACTIVE: "player_hero"
	WINDOW_TITLE: "Secret of the Old Tower"
	TEXT_TAB_ROOM: "Nearby:"
	TEXT_TAB_INVENTORY: "Inventory:"
	TEXT_TAB_EXITS: "Exits:"
	TEXT_EMPTY_INVENTORY: "nothing"
	TEXT_FULL_INVENTORY: "You cannot carry anything else."
	TEXT_EMPTY_ROOM: "nothing of interest"

[ACTIONS]
	# Without PLAYER: "" — no character switcher appears in the menu
	GO: "Go"
	LOOK: "Examine"
	TAKE: "Take"
	USE: "Use"

[OBJECTS]
	# Single playable character
	player_hero = "Adventurer"
		room = "outside_tower"
		color = "#4fc3f7"
		state = "enabled"
		inventory = "pockets", "backpack"

	# Collapsible inventory containers
	pockets = "Pockets"
		size = 3
		empty = "Your pockets are empty."
		full = "Nothing else fits in your pockets."

	backpack = "Leather backpack"
		size = 10
		empty = "The backpack is empty."
		full = "The backpack is full."

	# Items in the room
	rusty_key = "rusty key"
		room = "outside_tower"

	tower_door = "heavy door"
		room = "outside_tower"

[ROOM: outside_tower]
	TITLE: "Outside the Stone Tower"
	[DESCRIPTION]
		"You stand before an ancient stone tower. Glinting in the grass beside the path is a [rusty key], and ahead of you stands a locked [heavy door]."

	[COMMANDS]
		Take rusty key
			SET: "rusty_key = pockets"
			"You pick up the [rusty key] and slip it into your pocket."

		Use rusty key on heavy door
			IF: "rusty_key == pockets OR rusty_key == backpack"
				SET: "door_unlocked = true"
				"The lock clicks and the [heavy door] creaks slightly ajar."
			ELSE:
				"You don't have a key on you."

		Go inside
			IF: "door_unlocked == true"
				GOTO: "tower_ground"
			ELSE:
				"The door is locked."

[ROOM: tower_ground]
	TITLE: "Tower Ground Floor"
	[DESCRIPTION]
		"You step into the cool ground floor of the tower. Congratulations, you made it inside!"
	[COMMANDS]
		Go outside
			GOTO: "outside_tower"
```

---

## CHAPTER 12: Complete Two-Character Cooperative Game Template

This template demonstrates a complete mini-game in which two characters cooperate to escape from separate rooms:
* **Unlocking the second character from afar:** `SET: "player_alchemist = enabled"` makes the active character button pulse in the menu.
* **Passing an item between characters:** `SET: "golden_key = belt"` places the key directly into the second character's inventory (once switched, the key pulses for 5 seconds).
* **Narrative control handoff:** `SET: "PLAYER_ACTIVE = player_knight"` switches control back to the Knight automatically without needing to click the character switcher.

```text
[ABOUT]
	NAME: "Double Escape"
	AUTHOR: "Author"

[SETTINGS]
	START_ROOM: "cell_a"
	PLAYER_ACTIVE: "player_knight"
	WINDOW_TITLE: "Double Escape"
	TEXT_TAB_ROOM: "Nearby:"
	TEXT_TAB_INVENTORY: "Inventory:"
	TEXT_TAB_EXITS: "Exits:"
	TEXT_TAB_PLAYERS: "Switch Character:"
	TEXT_EMPTY_INVENTORY: "nothing"
	TEXT_FULL_INVENTORY: "You cannot carry anything else."
	TEXT_EMPTY_ROOM: "nothing of interest"
	TEXT_EMPTY_EXITS: "none"

[ACTIONS]
	GO: "Go"
	LOOK: "Examine"
	TAKE: "Take"
	USE: "Use"
	TALK: "Talk"
	# Character switcher button in the verb grid
	PLAYER: ""
		style="bold"

[OBJECTS]
	# --- 1. TWO PLAYABLE CHARACTERS ---
	player_knight = "Knight"
		room = "cell_a"
		color = "#4fc3f7"
		state = "enabled"
		inventory = "belt"

	player_alchemist = "Alchemist"
		room = "laboratory"
		color = "#ff79c6"
		state = "disabled"
		inventory = "satchel"

	# --- 2. INVENTORIES FOR BOTH CHARACTERS ---
	belt = "Leather belt"
		size = 4
		empty = "Nothing hangs from your belt."
		full = "Your belt is full."

	satchel = "Alchemist's satchel"
		size = 8
		empty = "The satchel is empty."
		full = "The satchel is full."

	# --- 3. ITEMS ---
	golden_key = "golden key"
		room = "laboratory"

	barred_window = "small barred window"
		room = "cell_a"

	guardhouse_grate = "guardhouse grate"
		room = "laboratory"

	cell_door = "oak door"
		room = "cell_a"

[ROOM: cell_a]
	TITLE: "Locked Guardhouse"
	[DESCRIPTION]
		"You are locked inside the guardhouse. In the wall is a [small barred window] looking into the adjacent room, and to the east stands a locked [oak door]."

	[COMMANDS]
		Examine small barred window
			IF: "player_alchemist.state == disabled"
				SET: "player_alchemist.state = enabled"
				"Through the grate you spot the Alchemist in the next laboratory! The character button in the menu is now pulsing — you can switch to her."
			ELSE:
				"You look into the adjacent laboratory."
			ENDIF

		Use golden key on oak door
			IF: "golden_key == belt"
				SET: "door_unlocked = true"
				"You unlock the [oak door] with the golden key!"
			ELSE:
				"You don't have the key — the Alchemist still has it in the next room."
			ENDIF

		Go east
			IF: "door_unlocked == true"
				GOTO: "freedom"
			ELSE:
				"The oak door is locked."
			ENDIF

[ROOM: laboratory]
	TITLE: "Ancient Laboratory"
	[DESCRIPTION]
		"You stand in a laboratory cluttered with flasks. Resting on the table is a [golden key], and set into the wall is a [guardhouse grate] overlooking the neighboring guardhouse."

	[COMMANDS]
		Take golden key
			SET: "golden_key = satchel"
			"You take the [golden key] and place it in your satchel."

		Use golden key on guardhouse grate
			IF: "golden_key == satchel"
				SET: "golden_key = belt"
				"You slip the [golden key] through the grate directly onto the Knight's belt!"
			ELSE:
				"You don't have the key with you."
			ENDIF

		Talk into guardhouse grate
			"\"Now switch back to me — I'll unlock the door and we're out of here!\""
			SET: "PLAYER_ACTIVE = player_knight"

[ROOM: freedom]
	TITLE: "Open Courtyard"
	[DESCRIPTION]
		"Both heroes reunite in freedom. Great teamwork!"
```

---
**TAGE — Text Adventure Game Engine (v1.2.0)**  
Author: **awe-s0me** | Web & Releases: [https://github.com/awe-s0me/tage](https://github.com/awe-s0me/tage) | Issues: [https://github.com/awe-s0me/tage/issues](https://github.com/awe-s0me/tage/issues)
