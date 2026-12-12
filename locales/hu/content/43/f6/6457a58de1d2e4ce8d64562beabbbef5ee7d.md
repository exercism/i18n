# Részletesen

A MoonScript **listakomprehenziói** (`[...]`) deklaratív szintaxist kínálnak 1-től indexelt sorozattáblák felépítésére ciklusokból és szűrőkből.

## Szintaxis és formák

Minden listakomprehenzió kiértékel egy kimeneti kifejezést egy vagy több `for` záradék minden egyes iterációjára, majd az eredményeket egy friss sorozatba gyűjti:

- **Sorozat bejárása**: `[expr for item in *seq]` (a szeletelt tartományokat is beleértve, például `*seq[2, 4]`).
- **Számtartomány**: `[expr for i = start, stop]` vagy `[expr for i = start, stop, step]` (a `stop` értéket is beleértve, a `step` alapértéke pedig `1`).
- **Szűrés**: `[expr for item in *seq when condition]` kihagyja azokat az iterációkat, ahol a `condition` értéke `false` vagy `nil`.

```moonscript
scores = {12, 5, 18, 9, 25}

boosted = [s + 10 for s in *scores]                  -- {22, 15, 28, 19, 35}
high = [s for s in *scores when s >= 10]             -- {12, 18, 25}
countdown = [i for i = 5, 1, -1]                     -- {5, 4, 3, 2, 1}
```

A szögletes zárójelek teszik komprehenzióvá.
Nélkülük az utasítás utáni `for` záradék egysoros ciklus, ami nem épít táblát.

```moonscript
print s for s in *scores             -- a loop: prints each score
doubled = [s * 2 for s in *scores]   -- a comprehension: builds a table
```

## Több `for`-t használó komprehenziók és a `when` elhelyezése

Egyetlen `[...]` zárójelen belül akármennyi `for` záradékot egymásba fűzhetsz.
A záradékok balról jobbra futnak le, a legkülső ciklustól a legbelsőig, és bármelyik `for` záradék viheti a saját `when` feltételét:

```moonscript
grid = [{r, c} for r = 1, 3 when r != 2 for c = 1, 2]
-- {{1, 1}, {1, 2}, {3, 1}, {3, 2}}
```

A több `for`-t használó komprehenziók különösen kézre esnek sorozatok sorozatának kilapításához (`[item for inner in *outer for item in *inner]`), vagy ahhoz, hogy több sorozatból minden kombinációt felépíts.

## Hogyan fordulnak le a komprehenziók Luára

A MoonScript a listakomprehenziót egy lokális `_accum_0` táblává és egy `_len_0` számlálóvá fordítja egy Lua `do ... end` blokkon belül, így elkerüli a `table.insert` minden iterációra jutó többletköltségét:

```lua
-- doubled = [n * 2 for n in *nums]
local doubled
do
  local _accum_0 = { }
  local _len_0 = 1
  for _index_0 = 1, #nums do
    local n = nums[_index_0]
    _accum_0[_len_0] = n * 2
    _len_0 = _len_0 + 1
  end
  doubled = _accum_0
end
```

Ha a kimeneti kifejezés értéke egy olyan iterációban `nil`, amelyet nem hagy ki `when` feltétel, a `_len_0` akkor is növekszik, és egy `nil` lyukat hoz létre a sorozatban.
A nem kívánt elemeket mindig `when` feltétellel szűrd ki, ne úgy, hogy `nil`-t adsz vissza.

## A kurzus stíluskonvenciója

A kurzus konvenciója szerint, ha az átalakítás vagy a szűrés tisztán belefér egy komprehenzióba, részesítsd előnyben a listakomprehenziót az olyan imperatív `for` ciklusokkal szemben, amelyek egy üres `{}`-re hívják a `table.insert`-et.
A többsoros `for` ciklusokat tartsd meg az összetett, állapotot őrző logikának, ahol egy komprehenzió nehezebben olvasható lenne.
