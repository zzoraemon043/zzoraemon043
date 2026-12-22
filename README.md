<div align="center">

<img src="assets/banner.svg" alt="Oba Yang: software tools, Live2D / Spine integration and tools for coding agents" width="100%" />

<br/>

[**obayang.com**](https://obayang.com) · [Hire me](https://obayang.com/#contact) · **English** · [繁體中文](#繁體中文)

</div>

### About me

- I build **developer tools**: CLIs, file viewers, editors and converters
- I make tools for **running AI coding agents in parallel**
- I work a lot with **Spine** skeletal animation and **Live2D / VTuber** models
- Most of my web tools run **offline in your browser**, so nothing you paste leaves your machine

### Featured projects

<table>
<tr>
<td width="50%" valign="top">

#### [slotenv](https://github.com/zzoraemon043/slotenv)
Run parallel coding agents without collisions: each git worktree gets its own ports, `.env` and database. No containers, works with any agent.

`TypeScript` `CLI` · [**npm**](https://www.npmjs.com/package/nocollide)

</td>
<td width="50%" valign="top">

#### [Spine Asset Inspector](https://github.com/zzoraemon043/spine-asset-inspector)
Preview, debug and export Spine 2D animations in the browser: mix lab, skins, debug overlays, atlas unpacking, PNG / sprite sheet / WebM export.

`React` `WebGL` · [**Live demo**](https://zzoraemon043.github.io/spine-asset-inspector/)

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### [hexsleuth](https://github.com/zzoraemon043/hexsleuth)
Hand an AI agent a few sample files and get back the format: a specification, a Kaitai Struct definition, a parser and tests.

`TypeScript` `MCP` · [**npm**](https://www.npmjs.com/package/hexsleuth)

</td>
<td width="50%" valign="top">

#### [layerdesk](https://github.com/zzoraemon043/layerdesk)
Open a PSD in the browser, rearrange its layers and save it back. Includes a rigging check for Live2D and Spine.

`React` `Canvas` · [**Live demo**](https://zzoraemon043.github.io/layerdesk/)

</td>
</tr>
</table>

**More:**
[sqlpane](https://github.com/zzoraemon043/sqlpane) (SQL on CSV / Excel / Parquet / SQLite, offline) ·
[zhtw-guard](https://github.com/zzoraemon043/zhtw-guard) (Traditional Chinese linter) ·
[Dev Workbench](https://github.com/zzoraemon043/dev-workbench) (JSON, Regex, JWT, Diff in one tab) ·
[Web Mock Studio](https://github.com/zzoraemon043/web-mock-studio) (mock APIs with a Service Worker) ·
[opsleuth](https://github.com/zzoraemon043/opsleuth) (recover renumbered Lua opcodes)

### Open source contributions

240 merged pull requests, including:

- [playcanvas/engine#9798](https://github.com/playcanvas/engine/pull/9798): fix math.smoothstep and smootherstep when min is greater than max
- [duckdb/duckdb-node-neo#518](https://github.com/duckdb/duckdb-node-neo/pull/518): return one empty column per column for empty query results
- [dexie/Dexie.js#2353](https://github.com/dexie/Dexie.js/pull/2353): ignore errors from aborted liveQuery runs after unsubscribe
- [CherryHQ/cherry-studio#21954](https://github.com/CherryHQ/cherry-studio/pull/21954): stop CJK text files from being detected as binary
- [gkjohnson/three-mesh-bvh#934](https://github.com/gkjohnson/three-mesh-bvh/pull/934): fix closestPointToSegment for segments crossing the triangle
- [gpac/mp4box.js#572](https://github.com/gpac/mp4box.js/pull/572): stop seek from throwing on a track without samples

<details>
<summary>212 more</summary>

- [EasyLive2D/live2d-py#149](https://github.com/EasyLive2D/live2d-py/pull/149): fix a silent crash when a Live2D model's texture is missing (OpenGL backend)
- [Kitware/vtk-js#3687](https://github.com/Kitware/vtk-js/pull/3687): fix errors in the KeyboardCameraManipulator example
- [holistics/dbml#1009](https://github.com/holistics/dbml/pull/1009): keep the written order of index columns when parsing
- [ThatOpen/engine_components#835](https://github.com/ThatOpen/engine_components/pull/835): type FragmentsManager.init options correctly
- [ormar-orm/ormar#1865](https://github.com/ormar-orm/ormar/pull/1865): make get() after exclude() report multiple matches
- [greggman/twgl.js#246](https://github.com/greggman/twgl.js/pull/246): emit declare namespace for v3, m4 and primitives in the TypeScript definitions
- [pycollada/pycollada#166](https://github.com/pycollada/pycollada/pull/166): drop XML comments and processing instructions when parsing COLLADA files with lxml
- [dcmjs-org/dcmjs#610](https://github.com/dcmjs-org/dcmjs/pull/610): format DS numbers to 16 characters instead of cutting off the exponent
- [AlaSQL/alasql#2602](https://github.com/AlaSQL/alasql/pull/2602): key the statement cache on the SQL text instead of its hash
- [moeru-ai/airi#3026](https://github.com/moeru-ai/airi/pull/3026): load the Kokoro TTS model in the window that generates speech
- [mozman/ezdxf#1449](https://github.com/mozman/ezdxf/pull/1449): allow line breaks between CJK characters in MTEXT layout
- [gkjohnson/three-gpu-pathtracer#896](https://github.com/gkjohnson/three-gpu-pathtracer/pull/896): fix a ReferenceError when a scene is generated a second time
- [tortoise/tortoise-orm#2350](https://github.com/tortoise/tortoise-orm/pull/2350): keep auto_now values naive when use_tz is False
- [lelit/pglast#226](https://github.com/lelit/pglast/pull/226): include the libpg_query upb sources in the sdist
- [abey79/vpype#872](https://github.com/abey79/vpype/pull/872): fix the plotter unit length of the HP 7550A configuration
- [NyarchLinux/NyarchAssistant#169](https://github.com/NyarchLinux/NyarchAssistant/pull/169): fix Live2D and VRM model names cut short in the model list
- [qwersyk/Newelle#461](https://github.com/qwersyk/Newelle/pull/461): fix GGUF model names cut short in the llama.cpp model lists
- [oh-jon-paul/awesome-i18n#75](https://github.com/oh-jon-paul/awesome-i18n/pull/75): add zhtw-guard to the curated i18n tools list
- [AlaSQL/alasql#3076](https://github.com/AlaSQL/alasql/pull/3076): stop reusing a cached join index whose key reads a query parameter
- [harttle/liquidjs#999](https://github.com/harttle/liquidjs/pull/999): accept whitespace control on endraw and keep entities in escape_once
- [Salamek/cron-descriptor#122](https://github.com/Salamek/cron-descriptor/pull/122): describe # and L day-of-week items separately from plain weekdays in a mixed list
- [bradymholt/cRonstrue#445](https://github.com/bradymholt/cRonstrue/pull/445): describe plain weekdays and # weekdays separately in a day-of-week list
- [holistics/dbml#1033](https://github.com/holistics/dbml/pull/1033): keep the original text of MySQL index expressions
- [mozman/ezdxf#1460](https://github.com/mozman/ezdxf/pull/1460): keep \U+XXXX escapes in fast_plain_mtext
- [taoqf/node-html-parser#326](https://github.com/taoqf/node-html-parser/pull/326): serialize elements iteratively so deep nesting no longer overflows the stack
- [dbcli/mycli#2449](https://github.com/dbcli/mycli/pull/2449): keep $1 from matching the start of $10 and above in favorite query arguments
- [i18next/i18next-cli#332](https://github.com/i18next/i18next-cli/pull/332): match whole option names when finding count and context in nested translations
- [iTowns/itowns#2868](https://github.com/iTowns/itowns/pull/2868): clear tile update state and links when a geometry layer is deleted
- [AlaSQL/alasql#3085](https://github.com/AlaSQL/alasql/pull/3085): declare the missing options in the AlaSQLOptions type
- [bradymholt/cron-expression-descriptor#208](https://github.com/bradymholt/cron-expression-descriptor/pull/208): describe plain, # and L days separately in a day-of-week list
- [Hexagon/croner#468](https://github.com/Hexagon/croner/pull/468): reject day-of-week 8 when alternativeWeekdays is on
- [jkroso/parse-duration#80](https://github.com/jkroso/parse-duration/pull/80): add type declarations for the locale modules
- [mozman/ezdxf#1478](https://github.com/mozman/ezdxf/pull/1478): make the C Matrix44 is_cartesian and perspective_projection results match the Python implementation
- [gorakhargosh/watchdog#1471](https://github.com/gorakhargosh/watchdog/pull/1471): stop Windows get_events from timing out
- [gpac/mp4box.js#583](https://github.com/gpac/mp4box.js/pull/583): seek no longer returns a NaN offset on fragmented files
- [harttle/liquidjs#1002](https://github.com/harttle/liquidjs/pull/1002): split by code point when the separator is empty
- [Salamek/cron-descriptor#127](https://github.com/Salamek/cron-descriptor/pull/127): describe Sunday once when day-of-week uses both 0 and 7
- [i18next/i18next-cli#334](https://github.com/i18next/i18next-cli/pull/334): only read and write own keys, so keys like constructor or toString are extracted
- [gpac/mp4box.js#587](https://github.com/gpac/mp4box.js/pull/587): read all three bits of numTemporalLayers in hvcC and lhvC
- [harttle/liquidjs#1009](https://github.com/harttle/liquidjs/pull/1009): support %D, %F, %R, %r, %T and the ISO week formats %G, %g, %V in the date filter
- [dbcli/mycli#2452](https://github.com/dbcli/mycli/pull/2452): quote table, schema and column names in sql-insert and sql-update output
- [mozman/ezdxf#1483](https://github.com/mozman/ezdxf/pull/1483): keep zero-length dashes as points in the C linetype renderer
- [dbcli/mycli#2457](https://github.com/dbcli/mycli/pull/2457): close backticked names that end or start with an escaped backtick
- [gkjohnson/three-mesh-bvh#1005](https://github.com/gkjohnson/three-mesh-bvh/pull/1005): fix OrientedBox.distanceToBox throwing when targets are passed for intersecting boxes
- [ormar-orm/ormar#2015](https://github.com/ormar-orm/ormar/pull/2015): escape % and _ in iexact filters so they match literally
- [Salamek/cron-descriptor#128](https://github.com/Salamek/cron-descriptor/pull/128): run format tests that were skipped for missing the test_ prefix
- [nackjicholson/aiosql#237](https://github.com/nackjicholson/aiosql/pull/237): skip -- line comments when looking for :name parameters
- [gpac/mp4box.js#589](https://github.com/gpac/mp4box.js/pull/589): read and write mvhd and tkhd volume as 8.8 fixed point
- [mozman/ezdxf#1486](https://github.com/mozman/ezdxf/pull/1486): stop the C Bezier3P and Bezier4P from raising TypeError when tuple control points are passed
- [Salamek/cron-descriptor#129](https://github.com/Salamek/cron-descriptor/pull/129): describe start/step items inside comma lists instead of dropping the start or raising FormatError
- [dbcli/mycli#2460](https://github.com/dbcli/mycli/pull/2460): accept DELIMITER values containing a semicolon, such as the ;; used in mysqldump output
- [gpac/mp4box.js#590](https://github.com/gpac/mp4box.js/pull/590): rebuild VVC constraint bytes in the order stored in vvcC
- [bradymholt/cRonstrue#448](https://github.com/bradymholt/cRonstrue/pull/448): describe Sunday once when a day-of-week field uses both 0 and 7
- [bradymholt/cron-expression-descriptor#221](https://github.com/bradymholt/cron-expression-descriptor/pull/221): describe Sunday once when a day-of-week field uses both 0 and 7
- [Hexagon/croner#469](https://github.com/Hexagon/croner/pull/469): treat SUN-SUN as Sunday only instead of every day
- [fabricjs/fabric.js#11225](https://github.com/fabricjs/fabric.js/pull/11225): restore the canvas state in toCanvasElement when rendering throws
- [reata/sqllineage#877](https://github.com/reata/sqllineage/pull/877): column lineage through a VALUES list with column aliases, like CROSS APPLY (VALUES ...)
- [reata/sqllineage#882](https://github.com/reata/sqllineage/pull/882): column lineage through array constructors like ARRAY[col1, col2] and [col1, col2]
- [bradymholt/cron-expression-descriptor#224](https://github.com/bradymholt/cron-expression-descriptor/pull/224): read L in a day-of-week list as Saturday
- [bradymholt/cRonstrue#451](https://github.com/bradymholt/cRonstrue/pull/451): read a list that has * as one of its items as *, following cronie for day fields
- [svenfuchs/rails-i18n#1190](https://github.com/svenfuchs/rails-i18n/pull/1190): Icelandic (is): pluralize 21, 31, 101, ... as one (CLDR)
- [greggman/twgl.js#248](https://github.com/greggman/twgl.js/pull/248): make m4.frustum map depth to -1..1 like perspective and ortho
- [lelit/pglast#247](https://github.com/lelit/pglast/pull/247): print COPY options HEADER 1 and REJECT_LIMIT n so they parse back
- [reata/sqllineage#885](https://github.com/reata/sqllineage/pull/885): column lineage through struct constructors and named function arguments
- [jkroso/parse-duration#81](https://github.com/jkroso/parse-duration/pull/81): read counter-word units in the ja and zh locales (3日間, 3ヶ月間, 3个月)
- [dbcli/mycli#2473](https://github.com/dbcli/mycli/pull/2473): give the destructive warning for a DELETE or UPDATE that follows a WITH clause
- [bradymholt/cron-expression-descriptor#226](https://github.com/bradymholt/cron-expression-descriptor/pull/226): read a list that has * as one of its items as *
- [bradymholt/cRonstrue#455](https://github.com/bradymholt/cRonstrue/pull/455): describe a range in a stepped day-of-week list like the list's other items, with the missing "and"
- [harttle/liquidjs#1012](https://github.com/harttle/liquidjs/pull/1012): treat a negative offset or limit in for and tablerow like Ruby Liquid
- [reata/sqllineage#888](https://github.com/reata/sqllineage/pull/888): column lineage through lambda functions like transform(col1, x -> x + col2)
- [harttle/liquidjs#1017](https://github.com/harttle/liquidjs/pull/1017): support nested comment blocks like Ruby Liquid, so an inner endcomment no longer closes the outer comment
- [vuejs/eslint-plugin-vue#3267](https://github.com/vuejs/eslint-plugin-vue/pull/3267): make no-template-shadow report template variables that shadow inject properties
- [i18next/i18next-cli#340](https://github.com/i18next/i18next-cli/pull/340): quote adjacent literal braces as one ICU quoted text, so {} and {' round-trip
- [jkroso/parse-duration#83](https://github.com/jkroso/parse-duration/pull/83): read the narrow Russian month and week names (м., н.) that Intl.DurationFormat prints
- [dgorissen/pycel#184](https://github.com/dgorissen/pycel/pull/184): RIGHT() with num_chars between 0 and 1 returns an empty string like Excel instead of the whole text
- [Salamek/cron-descriptor#140](https://github.com/Salamek/cron-descriptor/pull/140): describe the start of a step in the cs_CZ, pt_PT, sk_SK and ta_IN translations
- [Salamek/cron-descriptor#131](https://github.com/Salamek/cron-descriptor/pull/131): convert only a leading 0/ or 1/ to */, so later list items like 10/20 are described correctly
- [EvanHahn/HumanizeDuration.js#248](https://github.com/EvanHahn/HumanizeDuration.js/pull/248): fix Slovenian plural forms for counts such as 11, 12, 13, 21 and 22
- [ironcalc/IronCalc#1823](https://github.com/ironcalc/IronCalc/pull/1823): make UPPER, LOWER and PROPER map one character to one character like Excel (ß, ﬁ, İ)
- [mozman/ezdxf#1494](https://github.com/mozman/ezdxf/pull/1494): use the default relative tolerance in the C intersection_ray_ray_3d, so lines 0.5 units apart are no longer reported as intersecting
- [greggman/twgl.js#249](https://github.com/greggman/twgl.js/pull/249): point the 3D F's front, back, top and bottom normals outward, matching the triangle winding
- [tafia/calamine#828](https://github.com/tafia/calamine/pull/828): read `_`, `\` and `*` inside quoted text in number formats as literals, so formats such as `"SKU_"000" pcs"` are no longer detected as dates
- [dgorissen/pycel#185](https://github.com/dgorissen/pycel/pull/185): return #NUM! from FACT() at 171 and FACTDOUBLE() at 301 like Excel, and stop FACTDOUBLE() from wrapping around in int64 from 34!!
- [bitranox/igittigitt#54](https://github.com/bitranox/igittigitt/pull/54): keep the trailing slash of patterns ending in `/**/`, so `d/**/` ignores only directories under `d` like git
- [ironcalc/IronCalc#1828](https://github.com/ironcalc/IronCalc/pull/1828): return #NUM! from POWER and ^ when a positive exponent overflows, like Excel, instead of #DIV/0!
- [juliangruber/brace-expansion#173](https://github.com/juliangruber/brace-expansion/pull/173): decide zero padding from the sequence endpoints only, so `{1..10..02}` gives `1 3 5 7 9` like Bash
- [dgorissen/pycel#186](https://github.com/dgorissen/pycel/pull/186): return #NUM! from BITAND, BITOR and BITXOR for fractional or too large arguments, and truncate the shift amount of BITLSHIFT and BITRSHIFT, like Excel
- [dilshod/xlsx2csv#325](https://github.com/dilshod/xlsx2csv/pull/325): print weekday names for `ddd` and `dddd` in date formats instead of the day of the month
- [dilshod/xlsx2csv#326](https://github.com/dilshod/xlsx2csv/pull/326): print `hh` as a two-digit hour in date formats, 12-hour with AM/PM and 24-hour otherwise, like Excel
- [bitranox/igittigitt#55](https://github.com/bitranox/igittigitt/pull/55): read a nested `.gitignore` even when a parent rule ignores its file name, so `*` / `!*/` whitelists in subdirectories work like git
- [translate/translate#6786](https://github.com/translate/translate/pull/6786): read and write the `\a`, `\b`, `\f` and `\v` escapes in PO files like GNU gettext
- [greggman/twgl.js#250](https://github.com/greggman/twgl.js/pull/250): point the crescent's normals out of its surface
- [bradymholt/cRonstrue#457](https://github.com/bradymholt/cRonstrue/pull/457): say "and" once before a day in a day-of-week list with a step
- [bradymholt/cron-expression-descriptor#229](https://github.com/bradymholt/cron-expression-descriptor/pull/229): describe each item of a list that has a step in it
- [ExcelDataReader/ExcelDataReader#796](https://github.com/ExcelDataReader/ExcelDataReader/pull/796): read `aaa` and `aaaa` as day of the week codes, so formats such as `(aaa)` or `[$-411]aaaa` are detected as dates
- [tafia/calamine#831](https://github.com/tafia/calamine/pull/831): read `aaa` and `aaaa` as day of the week tokens, so formats such as `(aaa)` or `[$-411]aaaa` are detected as dates
- [ironcalc/IronCalc#1838](https://github.com/ironcalc/IronCalc/pull/1838): return #DIV/0! from NPV when the rate is -1, like Excel, instead of #NUM!
- [tafia/calamine#836](https://github.com/tafia/calamine/pull/836): read `bb` and `bbbb` as Buddhist era year tokens, so formats such as `bbbb/mm/dd` are detected as dates
- [ExcelDataReader/ExcelDataReader#798](https://github.com/ExcelDataReader/ExcelDataReader/pull/798): read `b` and `bb` as Buddhist era year codes, so formats such as `bbbb/mm/dd` are detected as dates
- [AlaSQL/alasql#3198](https://github.com/AlaSQL/alasql/pull/3198): fix the SyntaxError from CASE in UPDATE, DELETE and CHECK constraints
- [MathNya/umya-spreadsheet#431](https://github.com/MathNya/umya-spreadsheet/pull/431): keep the letter case of `AM/PM` and read `A/P` in date formats, so `h:mm AM/PM` prints `6:00 PM` like Excel
- [Salamek/cron-descriptor#133](https://github.com/Salamek/cron-descriptor/pull/133): describe a list that starts with a step item, and say "only on" when a day-of-week list starting with `*/N` is combined with a day of month
- [dgorissen/pycel#187](https://github.com/dgorissen/pycel/pull/187): stop ROUND(), ROUNDDOWN() and ROUNDUP() from raising `InvalidOperation` for a large `num_digits`, and return #NUM! when ROUNDUP() overflows, like Excel
- [tafia/calamine#840](https://github.com/tafia/calamine/pull/840): read `e` and `g` as era year and era name tokens, so formats such as `ggge` or `[$-404]e` are detected as dates
- [dgorissen/pycel#188](https://github.com/dgorissen/pycel/pull/188): return #NUM! from BITLSHIFT() and BITRSHIFT() when the result goes past 48 bits, and match Excel for zero and large shifts
- [Salamek/cron-descriptor#138](https://github.com/Salamek/cron-descriptor/pull/138): describe `L-N` (days before the last day of the month) in every locale instead of dropping the day part
- [taoqf/node-html-parser#336](https://github.com/taoqf/node-html-parser/pull/336): keep `classList` in sync with the `class` attribute after `setAttribute`, `removeAttribute` and `setAttributes`
- [convert-units/convert-units#376](https://github.com/convert-units/convert-units/pull/376): use the exact foot and US fluid ounce definitions for length, area, volume and volume flow rate conversions
- [cpburnz/python-pathspec#189](https://github.com/cpburnz/python-pathspec/pull/189): make a trailing `***/` match only directories below it, like Git and `**/`
- [bradymholt/cRonstrue#460](https://github.com/bradymholt/cRonstrue/pull/460): start each Japanese part that follows the time with 、, so day, month and last-day descriptions no longer run into the text before them
- [bradymholt/cRonstrue#461](https://github.com/bradymholt/cRonstrue/pull/461): start the Bulgarian, Russian and Tajik "every N months" part with a comma, so it no longer follows a leftover "every day"
- [bradymholt/cron-expression-descriptor#232](https://github.com/bradymholt/cron-expression-descriptor/pull/232): fix the Simplified and Traditional Chinese descriptions of `L-n`, `#n` and last weekday expressions, and drop stray trailing spaces
- [dgorissen/pycel#189](https://github.com/dgorissen/pycel/pull/189): return #VALUE! for text such as `nan`, `inf` and `1_000` instead of reading it as a number, like Excel
- [dilshod/xlsx2csv#327](https://github.com/dilshod/xlsx2csv/pull/327): read `m` and `mm` next to hours or seconds as minutes in date formats, so `h:mm` no longer prints the month
- [bradymholt/cron-expression-descriptor#233](https://github.com/bradymholt/cron-expression-descriptor/pull/233): fix the Vietnamese descriptions of `W` and `LW`, which read as "weekend", "first Wednesday" or left "weekday" untranslated
- [bradymholt/cRonstrue#465](https://github.com/bradymholt/cRonstrue/pull/465): remove stray spaces from Traditional Chinese day descriptions and say 每 N 個月 for "every N months"
- [dgorissen/pycel#190](https://github.com/dgorissen/pycel/pull/190): read text such as `1,000`, `12%` and `$5` as numbers in operators and number arguments, like Excel
- [bradymholt/cron-expression-descriptor#234](https://github.com/bradymholt/cron-expression-descriptor/pull/234): fix spacing in the Hungarian, Japanese and Persian descriptions of hour lists, which had leading or doubled spaces
- [bradymholt/cRonstrue#466](https://github.com/bradymholt/cRonstrue/pull/466): leave out the "only" preposition before a range that starts a day, month or year list in 13 languages
- [bradymholt/cron-expression-descriptor#235](https://github.com/bradymholt/cron-expression-descriptor/pull/235): read a year step such as `2016/4` in the last part of a 6 part expression as the year instead of failing
- [taoqf/node-html-parser#345](https://github.com/taoqf/node-html-parser/pull/345): keep a line break or tab before the first attribute in `toString()` instead of turning it into a space
- [taoqf/node-html-parser#348](https://github.com/taoqf/node-html-parser/pull/348): leave HTML comments out of `text` and `textContent` when comments are kept, like the DOM
- [dgorissen/pycel#191](https://github.com/dgorissen/pycel/pull/191): stop reading `TRUE` and `FALSE` text as numbers in operators and number arguments, like Excel
- [bradymholt/cRonstrue#467](https://github.com/bradymholt/cRonstrue/pull/467): read a year step such as `2016/4` in the last part of a 6 part expression as the year instead of failing
- [catamphetamine/read-excel-file#137](https://github.com/catamphetamine/read-excel-file/pull/137): read cells with era name and Buddhist Era year formats as dates instead of numbers
- [bradymholt/cron-expression-descriptor#236](https://github.com/bradymholt/cron-expression-descriptor/pull/236): fix stray commas and doubled prepositions in Arabic descriptions of starting points and lists
- [bendrucker/postgres-interval#58](https://github.com/bendrucker/postgres-interval/pull/58): round fractional seconds to microseconds in `toPostgres` and `toISOString`
- [PHPOffice/PhpSpreadsheet#5150](https://github.com/PHPOffice/PhpSpreadsheet/pull/5150): stop FACT and FACTDOUBLE (and COMBIN, PERMUT, POISSON) from hanging on very large numbers
- [bradymholt/cron-expression-descriptor#237](https://github.com/bradymholt/cron-expression-descriptor/pull/237): describe the nth and last weekday of the month correctly in Japanese, Norwegian and Greek
- [taoqf/node-html-parser#349](https://github.com/taoqf/node-html-parser/pull/349): read `id` and `classList` from the `id` and `class` attributes only, decoded and first one wins
- [catamphetamine/write-excel-file#22](https://github.com/catamphetamine/write-excel-file/pull/22): keep the characters next to unpaired surrogates and U+10FFFF when removing invalid XML characters
- [dgorissen/pycel#194](https://github.com/dgorissen/pycel/pull/194): read accounting style negatives such as `(5)`, `($5)` and `(5%)` in text as numbers, like Excel
- [catamphetamine/read-excel-file#139](https://github.com/catamphetamine/read-excel-file/pull/139): read Strict OpenXML date cells without a time zone as UTC and support time-only values
- [tafia/calamine#848](https://github.com/tafia/calamine/pull/848): return an error instead of panicking on truncated formula tokens and out of range sheet indexes in `.xlsb` files
- [MathNya/umya-spreadsheet#433](https://github.com/MathNya/umya-spreadsheet/pull/433): show whole elapsed hours for `[h]` and keep the quoted text after it, so `[h]:mm:ss` prints `29629:37:38` like Excel
- [taoqf/node-html-parser#350](https://github.com/taoqf/node-html-parser/pull/350): keep the class in place when `classList.replace` swaps it, instead of moving the new class to the end
- [MathNya/umya-spreadsheet#442](https://github.com/MathNya/umya-spreadsheet/pull/442): format percent values like other numbers, so `0.00 %`, `#,##0.0%` and an escaped `\%` print like Excel
- [dgorissen/pycel#195](https://github.com/dgorissen/pycel/pull/195): read text such as `$ 5`, `5 %`, `$-5` and `%5` as numbers, like Excel
- [ironcalc/IronCalc#1850](https://github.com/ironcalc/IronCalc/pull/1850): treat a result too big for a number as a #NUM! error inside formulas, so ISERROR and IFERROR catch EXP(1000) and FACT(171)
- [ironcalc/IronCalc#1876](https://github.com/ironcalc/IronCalc/pull/1876): give the right ISODD and ISEVEN answer for numbers above 2^63, like Excel
- [catamphetamine/write-excel-file#23](https://github.com/catamphetamine/write-excel-file/pull/23): reject duplicate sheet names and sheet names that start or end with an apostrophe, which Excel cannot open
- [catamphetamine/read-excel-file#140](https://github.com/catamphetamine/read-excel-file/pull/140): read Excel serial dates before March 1st, 1900 without losing a day
- [bradymholt/cRonstrue#470](https://github.com/bradymholt/cRonstrue/pull/470): leave out "at" and "on" before a second, minute, hour or day list that starts with a range
- [bradymholt/cron-expression-descriptor#238](https://github.com/bradymholt/cron-expression-descriptor/pull/238): fix the Vietnamese descriptions of minutes and seconds past the hour and of `#n`
- [ThatOpen/engine_components#844](https://github.com/ThatOpen/engine_components/pull/844): don't throw on Clipper and Outliner teardown after the world is disposed
- [translate/translate#6815](https://github.com/translate/translate/pull/6815): load the catalog passed to the MO and QM store constructors instead of returning an empty store
- [dgorissen/pycel#196](https://github.com/dgorissen/pycel/pull/196): read numbers with any size of digit groups between commas
- [bradymholt/cron-expression-descriptor#240](https://github.com/bradymholt/cron-expression-descriptor/pull/240): say "every 2 months" with the measure word in Chinese and drop a stray space before the weekday nearest a day
- [bradymholt/cRonstrue#473](https://github.com/bradymholt/cRonstrue/pull/473): put the number before the unit in Indonesian "every N" steps and drop the leading space in Arabic
- [ironcalc/IronCalc#1881](https://github.com/ironcalc/IronCalc/pull/1881): let FIND find empty text one past the end of the string, like Excel
- [catamphetamine/write-excel-file#25](https://github.com/catamphetamine/write-excel-file/pull/25): write dates before March 1, 1900 as the right Excel serial numbers
- [gpac/mp4box.js#593](https://github.com/gpac/mp4box.js/pull/593): write the mp4a and mp4v object type indication in uppercase in codec strings
- [Salamek/cron-descriptor#145](https://github.com/Salamek/cron-descriptor/pull/145): describe a leading stepped range or start inside a list, e.g. "and in October" for `1-5/2,10`
- [gkjohnson/three-mesh-bvh#1028](https://github.com/gkjohnson/three-mesh-bvh/pull/1028): close a LineLoop at the start of its draw range instead of at index 0
- [taoqf/node-html-parser#353](https://github.com/taoqf/node-html-parser/pull/353): let `classList.toggle` take the `force` argument and return whether the class is present, like the DOM
- [gkjohnson/three-mesh-bvh#1038](https://github.com/gkjohnson/three-mesh-bvh/pull/1038): keep `LineBVH` root ranges from going negative when a line has no segments
- [taoqf/node-html-parser#354](https://github.com/taoqf/node-html-parser/pull/354): let `classList.add` and `remove` take several class names and reject empty ones, like the DOM
- [dgorissen/pycel#197](https://github.com/dgorissen/pycel/pull/197): return the right date from DATE() for zero or negative days and for months that change the year, like Excel
- [catamphetamine/write-excel-file#26](https://github.com/catamphetamine/write-excel-file/pull/26): escape text that looks like an `_xHHHH_` sequence so Excel and readers show it unchanged
- [Salamek/cron-descriptor#150](https://github.com/Salamek/cron-descriptor/pull/150): drop the ja_JP and fa_IR separator left before ranges inside a list
- [translate/translate#6821](https://github.com/translate/translate/pull/6821): read octal and hex escapes in PO files like GNU gettext
- [bradymholt/cRonstrue#474](https://github.com/bradymholt/cRonstrue/pull/474): fix Bulgarian ordinal spellings, a Latin letter, a missing space and a doubled word
- [bradymholt/cron-expression-descriptor#241](https://github.com/bradymholt/cron-expression-descriptor/pull/241): fix Kazakh day-of-month descriptions and Turkish L-n and W
- [ironcalc/IronCalc#1889](https://github.com/ironcalc/IronCalc/pull/1889): return #VALUE! from SUBSTITUTE when the instance number is a boolean, like Excel
- [PHPOffice/PhpSpreadsheet#5177](https://github.com/PHPOffice/PhpSpreadsheet/pull/5177): keep INT results outside the integer range as floats instead of overflowing
- [openspout/openspout#456](https://github.com/openspout/openspout/pull/456): read `aaa` and `aaaa` as day-of-the-week date codes in XLSX number formats
- [MathNya/umya-spreadsheet#444](https://github.com/MathNya/umya-spreadsheet/pull/444): put the minus sign before the text in front of a number, like Excel
- [dgorissen/pycel#202](https://github.com/dgorissen/pycel/pull/202): drop the minus sign in TEXT() when a negative value rounds to zero, like Excel
- [dgorissen/pycel#203](https://github.com/dgorissen/pycel/pull/203): divide by 1000 for each comma after the last digit placeholder in TEXT() number formats (`#,##0,`, `0.0,,`), like Excel
- [abey79/vpype#883](https://github.com/abey79/vpype/pull/883): fix the width of the US Executive page size (184.15 mm, not 185.15 mm)
- [catamphetamine/read-excel-file#143](https://github.com/catamphetamine/read-excel-file/pull/143): read cells with elapsed time formats of three or more letters (`[hhh]`, `[sss]`) as dates instead of numbers
- [Hexagon/croner#502](https://github.com/Hexagon/croner/pull/502): use the Swedish ordinal `2:a`, not `2:e`, for step values in describe()
- [catamphetamine/write-excel-file#28](https://github.com/catamphetamine/write-excel-file/pull/28): escape double quotes in conditional formatting string values so Excel can open the file
- [Salamek/cron-descriptor#159](https://github.com/Salamek/cron-descriptor/pull/159): drop stray spaces in the cs_CZ, fa_IR, vi_VN, zh_CN and zh_TW descriptions
- [Salamek/cron-descriptor#160](https://github.com/Salamek/cron-descriptor/pull/160): give the year-only text its own message ID in 11 locales so their catalogs compile with GNU msgfmt
- [bradymholt/cron-expression-descriptor#244](https://github.com/bradymholt/cron-expression-descriptor/pull/244): fix Spanish ordinals before day names and the es-MX weekday nearest a day
- [bradymholt/cRonstrue#480](https://github.com/bradymholt/cRonstrue/pull/480): remove doubled spaces around Chinese (Simplified) day numbers
- [catamphetamine/read-excel-file#144](https://github.com/catamphetamine/read-excel-file/pull/144): read time-only cells in Strict OpenXML files that use the 1904 date system against the 1904 epoch
- [dilshod/xlsx2csv#332](https://github.com/dilshod/xlsx2csv/pull/332): keep the case of AM/PM markers and read `A/P` in date formats, like Excel
- [qwersyk/Newelle#497](https://github.com/qwersyk/Newelle/pull/497): set the Python gettext domain at launch so modules that import gettext show translated strings
- [bitranox/igittigitt#56](https://github.com/bitranox/igittigitt/pull/56): match bracket expressions that list a slash, such as `[d/]` and `src/[!/]`, as git does
- [dgorissen/pycel#213](https://github.com/dgorissen/pycel/pull/213): put thousands separators between the leading zeros in TEXT() number formats such as `0,000`, like Excel
- [bradymholt/cRonstrue#482](https://github.com/bradymholt/cRonstrue/pull/482): translate the `W` weekday as a working day in Spanish, Catalan, Italian, Portuguese, Persian and Arabic
- [bradymholt/cron-expression-descriptor#245](https://github.com/bradymholt/cron-expression-descriptor/pull/245): translate the `W` weekday as a working day in Spanish, Italian, Portuguese, Romanian, Persian and Swedish
- [dgorissen/pycel#228](https://github.com/dgorissen/pycel/pull/228): show numbers as General in TEXT() when the format only has a text section such as `@`, instead of raising `IndexError`
- [bitranox/igittigitt#57](https://github.com/bitranox/igittigitt/pull/57): treat a pattern with an unclosed `[` as matching nothing, as git does, instead of a literal `[`
- [bradymholt/cron-expression-descriptor#246](https://github.com/bradymholt/cron-expression-descriptor/pull/246): describe `1W` and `15W` in Hebrew as the working day, without a doubled `יום`
- [pallets-eco/croniter#341](https://github.com/pallets-eco/croniter/pull/341): document that the last-weekday form `L5` intersects with a restricted day of month like `#`, with regression tests
- [Salamek/cron-descriptor#163](https://github.com/Salamek/cron-descriptor/pull/163): describe each item of a list of steps on its own, e.g. `0-30/10,40-59/5`, instead of wrapping the whole list in the field wording
- [MathNya/umya-spreadsheet#454](https://github.com/MathNya/umya-spreadsheet/pull/454): read `m` and `mm` after an hour code, or next to seconds, as minutes in date formats, like Excel
- [Salamek/cron-descriptor#165](https://github.com/Salamek/cron-descriptor/pull/165): describe a leading step on its own when a later list item is also a step, e.g. `2-10/3,20,5/7`, and keep `every day` for a `/1` step
- [harttle/liquidjs#1020](https://github.com/harttle/liquidjs/pull/1020): truncate a fractional digits argument in `round`, like Ruby Liquid
- [catamphetamine/read-excel-file#145](https://github.com/catamphetamine/read-excel-file/pull/145): read cells with date codes written next to each other (`yyyymmdd`, `hhmm`) as dates instead of numbers
- [dgorissen/pycel#231](https://github.com/dgorissen/pycel/pull/231): pad unused `?` digit placeholders in TEXT() with spaces instead of zeros, like Excel
- [bradymholt/cron-expression-descriptor#248](https://github.com/bradymholt/cron-expression-descriptor/pull/248): put the Chinese "starting" word after the start value in zh-Hans and zh-Hant
- [bradymholt/cRonstrue#486](https://github.com/bradymholt/cRonstrue/pull/486): translate the `W` weekday as a working day in Finnish, and fix the Hebrew and Burmese `W` wording
- [dgorissen/pycel#232](https://github.com/dgorissen/pycel/pull/232): accept only the base's digits in BIN2DEC(), OCT2DEC() and HEX2DEC(), and read an empty string as 0, like Excel
- [Salamek/cron-descriptor#172](https://github.com/Salamek/cron-descriptor/pull/172): describe a start with a step of 1 in a list, e.g. `1,5/1`, as "every hour" or a month range instead of "every 1 hours"
- [translate/translate#6842](https://github.com/translate/translate/pull/6842): end a `.properties` key at the delimiter that follows an even run of backslashes (`key\\=value`), like Java
- [fabricjs/fabric.js#11233](https://github.com/fabricjs/fabric.js/pull/11233): add a regression test that sibling gradients survive an SVG image that fails to load
- [mozman/ezdxf#1525](https://github.com/mozman/ezdxf/pull/1525): support microinches, mils and the US survey units in `conversion_factor`, which raised TypeError for them
- [bradymholt/cron-expression-descriptor#249](https://github.com/bradymholt/cron-expression-descriptor/pull/249): describe `L` and `LW` items of a day-of-month list on their own
- [bradymholt/cRonstrue#493](https://github.com/bradymholt/cRonstrue/pull/493): describe an `L` item of a day-of-month list on its own
- [dgorissen/pycel#233](https://github.com/dgorissen/pycel/pull/233): read numeric text and check `places` in DEC2BIN(), DEC2OCT() and DEC2HEX(), like Excel
- [bendrucker/postgres-date#45](https://github.com/bendrucker/postgres-date/pull/45) (merged via [#47](https://github.com/bendrucker/postgres-date/pull/47)): keep Feb 29 of 1 BC when parsing years 0 to 99 instead of rolling over to Mar 1
- [PHPOffice/PhpSpreadsheet#5216](https://github.com/PHPOffice/PhpSpreadsheet/pull/5216): make SWITCH() match only values of the same type, as Excel does, so `1` no longer matches `TRUE` or `"1"`
- [ExcelDataReader/ExcelDataReader#800](https://github.com/ExcelDataReader/ExcelDataReader/pull/800): stop reading `[Magenta]` number formats as elapsed time, so magenta numeric cells no longer come back as `TimeSpan`
- [Salamek/cron-descriptor#175](https://github.com/Salamek/cron-descriptor/pull/175): translate `W` as the nearest weekday (working day) in the es_ES, it_IT, pt_PT, ro_RO, fa_IR, he_IL, cs_CZ and vi_VN locales
- [mozman/ezdxf#1527](https://github.com/mozman/ezdxf/pull/1527): keep the external and outermost flags when converting hatch polyline paths to edge paths, so curved holes stay open after non-uniform scaling
- [AlaSQL/alasql#3210](https://github.com/AlaSQL/alasql/pull/3210): re-read `IN` and `NOT IN` subqueries in a `WHILE` condition on every round instead of reusing the first result
- [dgorissen/pycel#234](https://github.com/dgorissen/pycel/pull/234): show `_` and the character after it as one space in TEXT() number formats, like Excel
- [dgorissen/pycel#235](https://github.com/dgorissen/pycel/pull/235): keep an empty last section in TEXT() number formats, so `TEXT(-5,"0;")` returns an empty string like Excel
- [avoidwork/filesize.js#462](https://github.com/avoidwork/filesize.js/pull/462): apply `roundingMethod` when `precision` moves the value to the next unit, so `floor` no longer rounds 195000 up to 0.20 MB
- [Salamek/cron-descriptor#176](https://github.com/Salamek/cron-descriptor/pull/176): fix the Chinese word order for a step's starting point and the nth weekday, and add the month measure word
- [catamphetamine/read-excel-file#146](https://github.com/catamphetamine/read-excel-file/pull/146): read text cells like `"1.50"` and `"2.0"` as numbers in the `Number` type
- [catamphetamine/write-excel-file#29](https://github.com/catamphetamine/write-excel-file/pull/29): write a `Date` in a conditional formatting rule as an Excel serial number so the file opens
- [yhirose/cpp-httplib#2737](https://github.com/yhirose/cpp-httplib/pull/2737): keep single characters, `put()` and `std::endl` written to a `DataSink` stream instead of dropping the rest of the response body
- [mozman/ezdxf#1530](https://github.com/mozman/ezdxf/pull/1530): absorb the float error in `float2transparency()` so all 256 alpha values survive the round trip with `transparency2float()`
- [dgorissen/pycel#236](https://github.com/dgorissen/pycel/pull/236): leave out a color like `[Red]` in TEXT() number formats instead of returning `#VALUE!`, like Excel
- [avoidwork/filesize.js#467](https://github.com/avoidwork/filesize.js/pull/467): keep a value just below a unit in the unit below it, so `999999999999999` with `roundingMethod: "floor"` reads `999.99 TB` instead of `0.99 PB`
- [dgorissen/pycel#237](https://github.com/dgorissen/pycel/pull/237): support scientific notation like `0.00E+00` in TEXT() number formats instead of returning `#VALUE!`, like Excel
- [bitranox/igittigitt#58](https://github.com/bitranox/igittigitt/pull/58): fold case on Windows the way git does there, only `A` to `Z` and not inside brackets or after a backslash, so `[A]` no longer ignores `a`
- [mozman/ezdxf#1535](https://github.com/mozman/ezdxf/pull/1535): decode the US survey units 21 to 24 in `units.decode()`, so drawings in US survey feet no longer report no units, and use `Gm` for gigameters
- [MathNya/umya-spreadsheet#464](https://github.com/MathNya/umya-spreadsheet/pull/464): show `mmmmm` as the first letter of the month and six or more `m` as the full name, like Excel
- [MathNya/umya-spreadsheet#471](https://github.com/MathNya/umya-spreadsheet/pull/471): accept upper-case date codes such as `YYYY-MM-DD` and `HH:MM:SS`, so they format the date like Excel instead of printing the code
- [dgorissen/pycel#238](https://github.com/dgorissen/pycel/pull/238): use Excel's 1900 calendar for `ddd` and `dddd` in TEXT(), so serial numbers before March 1900 get the same day name as Excel
- [druxt/druxt.js#1188](https://github.com/druxt/druxt.js/pull/1188): leave an empty exposed filter value out of the view's query, so a cleared filter no longer sends an empty condition to Drupal
- [Salamek/cron-descriptor#178](https://github.com/Salamek/cron-descriptor/pull/178): fix the Japanese wording for the last day and the nth weekday of the month, which read as "next"
- [Salamek/cron-descriptor#179](https://github.com/Salamek/cron-descriptor/pull/179): use the language's own separator before a stepped range inside a list, so Japanese and Persian descriptions no longer mix in an English comma
- [dgorissen/pycel#242](https://github.com/dgorissen/pycel/pull/242): return #VALUE! from TEXT() for day names of dates outside Excel's date range, like Excel
- [catamphetamine/read-excel-file#150](https://github.com/catamphetamine/read-excel-file/pull/150): read sheets whose cell styles have no `numFmtId` in detailed mode instead of throwing, and return custom formats with IDs below 164
- [putoutjs/printer#11](https://github.com/putoutjs/printer/pull/11): print BigInt literals that have no raw text from their value instead of printing nothing
- [beautifier/js-beautify#2605](https://github.com/beautifier/js-beautify/pull/2605): keep U+2028 and U+2029 inside strings and template literals instead of treating them as line breaks, which changed string values
- [elboletaire/manga-downloader#689](https://github.com/elboletaire/manga-downloader/pull/689): sanitize the series title in a bundle's file name like chapter and volume names, so titles with characters such as `:` no longer break the file on Windows

</details>

<!-- 暫時隱藏
### Special contributions

Private repositories. For complete AICL/達楓/青蘋果 (repair in progress) server and launcher source code, feel free to contact me.

- [vtxe02023274/aicl-v113#12](https://github.com/vtxe02023274/aicl-v113/pull/12) (merged): fix compile errors in the server submodules (86 errors, lost generics and final reassignments)
- [vtxe02023274/aicl-v113#13](https://github.com/vtxe02023274/aicl-v113/pull/13) (merged): fix compile errors in server/ui (71 errors, lost generics and a shadowed package name)
- [vtxe02023274/aicl-v113#14](https://github.com/vtxe02023274/aicl-v113/pull/14) (merged): fix compile errors in scripting and database (64 errors)
- [vtxe02023274/aicl-v113#15](https://github.com/vtxe02023274/aicl-v113/pull/15) (merged): fix compile errors in aicl, Apple, acemod and JsonAndHttps (69 errors)
- [vtxe02023274/aicl-v113#16](https://github.com/vtxe02023274/aicl-v113/pull/16) (merged): fix compile errors in tools (124 errors, including the expression tokenizer and packet builders)
- [vtxe02023274/aicl-v113#28](https://github.com/vtxe02023274/aicl-v113/pull/28) (merged): drop 5 stray javax/annotation classes and the last warnings; the class list now matches the original build
- [vtxe02023274/aicl-v113#29](https://github.com/vtxe02023274/aicl-v113/pull/29) (merged): trace the bugs kept from the original build back to the original bytecode
- [vtxe02023274/aicl-v113#31](https://github.com/vtxe02023274/aicl-v113/pull/31) (merged): add a 43-item in-game test checklist against the original server
- [vtxe02023274/VanitasShield-v113#4](https://github.com/vtxe02023274/VanitasShield-v113/pull/4) (merged): ijl15 proxy DLL forwarding all 6 exports to the genuine library by ordinal
- [vtxe02023274/VanitasShield-v113#5](https://github.com/vtxe02023274/VanitasShield-v113/pull/5) (merged): API hook framework on Microsoft Detours with install/remove in one transaction and a log file
- [vtxe02023274/VanitasShield-v113#6](https://github.com/vtxe02023274/VanitasShield-v113/pull/6) (merged): verify the rebuilt launcher against the original in 5 scenarios and fix a message mismatch
-->

### Tech stack

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![WebGL](https://img.shields.io/badge/WebGL-990000?style=flat-square&logo=webgl&logoColor=white)
![Live2D](https://img.shields.io/badge/Live2D-FF6B9D?style=flat-square)
![Spine](https://img.shields.io/badge/Spine-FF4000?style=flat-square)

---

## 繁體中文

開發者工具、AI 寫程式代理的平行開發工具，以及 Spine／Live2D 相關的離線網頁工具。開放接案，服務與價格請見 [obayang.com](https://obayang.com)。

| 專案 | 說明 |
|---|---|
| [slotenv](https://github.com/zzoraemon043/slotenv) | 同時跑多個 AI 寫程式代理不打架：每個 git worktree 有自己的埠、.env 與資料庫，不用容器（[npm](https://www.npmjs.com/package/nocollide)） |
| [Spine Asset Inspector](https://github.com/zzoraemon043/spine-asset-inspector) | 在瀏覽器檢視、除錯、匯出 Spine 動畫（[線上試用](https://zzoraemon043.github.io/spine-asset-inspector/)） |
| [hexsleuth](https://github.com/zzoraemon043/hexsleuth) | 讓 AI 從樣本檔推導二進位檔案格式，產出規格書、解析程式與測試（[npm](https://www.npmjs.com/package/hexsleuth)） |
| [layerdesk](https://github.com/zzoraemon043/layerdesk) | 在瀏覽器整理 PSD 圖層並存回，檢查 Live2D／Spine 拆件問題（[線上試用](https://zzoraemon043.github.io/layerdesk/)） |

其他作品：sqlpane、zhtw-guard、Dev Workbench、Web Mock Studio、opsleuth（說明見上方英文區）。已有 160 個 PR 合併進 PlayCanvas、DuckDB、Dexie、Cherry Studio 等開源專案。

<!-- 暫時隱藏
### 特殊貢獻

私人倉庫，如需 AICL/達楓/青蘋果 完整端口及登入器源碼，可聯繫我

- [vtxe02023274/aicl-v113#12](https://github.com/vtxe02023274/aicl-v113/pull/12)（已合併）：修正 server 子模組編譯錯誤（86 個，泛型遺失與 final 變數重新指派）
- [vtxe02023274/aicl-v113#13](https://github.com/vtxe02023274/aicl-v113/pull/13)（已合併）：修正 server/ui 編譯錯誤（71 個，泛型遺失與套件名被同名欄位遮蔽）
- [vtxe02023274/aicl-v113#14](https://github.com/vtxe02023274/aicl-v113/pull/14)（已合併）：修正 scripting、database 編譯錯誤（64 個）
- [vtxe02023274/aicl-v113#15](https://github.com/vtxe02023274/aicl-v113/pull/15)（已合併）：修正 aicl、Apple、acemod、JsonAndHttps 編譯錯誤（69 個）
- [vtxe02023274/aicl-v113#16](https://github.com/vtxe02023274/aicl-v113/pull/16)（已合併）：修正 tools 編譯錯誤（124 個，含運算式解析器與封包組裝）
- [vtxe02023274/aicl-v113#28](https://github.com/vtxe02023274/aicl-v113/pull/28)（已合併）：移除多出的 5 個 javax/annotation 類別並清掉警告，類別清單與原版完全一致
- [vtxe02023274/aicl-v113#29](https://github.com/vtxe02023274/aicl-v113/pull/29)（已合併）：比對原版位元組碼，確認保留下來的原有問題來源
- [vtxe02023274/aicl-v113#31](https://github.com/vtxe02023274/aicl-v113/pull/31)（已合併）：整理與原版對照的 43 項實機測試清單
- [vtxe02023274/VanitasShield-v113#4](https://github.com/vtxe02023274/VanitasShield-v113/pull/4)（已合併）：ijl15 代理 DLL，6 個匯出依序號轉給正版函式庫
- [vtxe02023274/VanitasShield-v113#5](https://github.com/vtxe02023274/VanitasShield-v113/pull/5)（已合併）：以 Microsoft Detours 實作的 API 掛鉤框架，一次交易安裝與還原，附日誌
- [vtxe02023274/VanitasShield-v113#6](https://github.com/vtxe02023274/VanitasShield-v113/pull/6)（已合併）：重建的登入器與原版逐項比對 5 種情境，修正一則訊息差異
-->

<div align="center">
<sub>如果有幫到你，歡迎點個星星 · If something here helps you, a star is always appreciated</sub>
</div>
