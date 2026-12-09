---
tags: [linux, grep, cheatsheet]
---

# grep puska

A `grep` szövegből szűr ki sorokat: fájlokból vagy a standard bemenetről megmutatja azokat, amelyek illeszkednek egy mintára — akár reguláris kifejezésre is. Pipeline-okban ez a leggyakoribb szűrőszerszám, szinte minden nap előkerül.

## Alapok

| Parancs                     | Mit csinál                                  |
| --------------------------- | ------------------------------------------- |
| `grep minta fajl`           | Illeszkedő sorok kiírása                    |
| `grep minta fajl1 fajl2`    | Keresés több fájlban (fájlnévvel együtt)    |
| `parancs \| grep minta`     | Szűrés a pipeline-ban                       |
| `grep -i minta fajl`        | Kis/nagybetű nem számít                     |
| `grep -v minta fajl`        | Fordított: ami **nem** illeszkedik          |
| `grep -w szo fajl`          | Csak teljes szóként (`cat` ≠ `concatenate`) |
| `grep -x 'pontos sor' fajl` | Csak ha az egész sor egyezik                |
| `grep -F 'a.b[c]' fajl`     | Literál szöveg, nem regex – gyorsabb        |

## Találatok és kontextus

| Kapcsoló | Mit csinál |
|---|---|
| `-n` | Sorszámok megjelenítése |
| `-c` | Illeszkedő sorok száma |
| `-o` | Csak az illeszkedő rész(ek), nem az egész sor |
| `-l` / `-L` | Csak fájlnevek: ahol van / ahol **nincs** találat |
| `-m 3` | Legfeljebb 3 találat fájlonként |
| `-A 3` / `-B 2` / `-C 2` | 3 sor utána / 2 előtte / 2-2 mindkét irányban |
| `-H` / `-h` | Fájlnév mindig / soha |
| `-q` | Csendes: csak kilépési kód (szkriptekhez) |

> [!tip]
> A `-c` **sorokat** számol, nem előfordulásokat. Előfordulások száma: `grep -o szo fajl | wc -l`

## Rekurzív keresés (kódban)

| Parancs | Mit csinál |
|---|---|
| `grep -r minta .` | Rekurzívan az aktuális könyvtártól |
| `grep -rn minta src/` | Sorszámokkal |
| `grep -rn --include='*.js' minta src/` | Csak `.js` fájlokban |
| `grep -rn --exclude-dir=node_modules minta .` | `node_modules` kihagyása |
| `grep -rn --exclude-dir={node_modules,.git,dist} minta .` | Több könyvtár kihagyása (bash) |
| `grep -R minta .` | A szimbolikus linkeket is követi |

> [!tip]
> JS-projektnél a `node_modules` kizárása kötelező, különben ezer találat jön a függőségekből. Vagy használj `ripgrep`-et (lásd lentebb).

## Regex gyorstalpaló

| Minta              | Jelentés                              |
| ------------------ | ------------------------------------- |
| `^` / `$`          | Sor eleje / vége                      |
| `.`                | Bármely karakter                      |
| `.*`               | Akárhány karakter                     |
| `[abc]` / `[^abc]` | Karakterhalmaz / negáltja             |
| `[0-9]` / `[a-z]`  | Tartomány                             |
| `\b`               | Szóhatár                              |
| `x\|y`             | Vagy – **`-E` kell hozzá**            |
| `x+` / `x?`        | Egy vagy több / nulla vagy egy – `-E` |
| `(ab)` / `x{2,4}`  | Csoport / ismétlés – `-E`             |

> [!warning]
> A sima `grep` (BRE) a `+`, `?`, `|`, `()`, `{}` karaktereket literálként kezeli. Modern regexhez használd a `-E` (ERE) vagy `-P` (PCRE, GNU grep: `\d`, `\s`, lookahead) kapcsolót.

```bash
grep -E '^(import|export)' app.js          # import/export sorok
grep -E '[0-9]{4}-[0-9]{2}-[0-9]{2}' app.log   # dátumok
grep -P '\d+\.\d+\.\d+\.\d+' access.log    # IP-címek
```

## Napi példák

```bash
ps aux | grep '[n]ode'        # node folyamatok – a [n] trükk: a grep nem találja meg saját magát
pgrep -a node                 # ugyanez modernebben
tail -f app.log | grep --line-buffered -i error   # élő log szűrve
grep -rn --include='*.js' 'TODO' src/
grep -rl 'addEventListener' src/    # csak a fájlnevek
dpkg -l | grep -c '^ii'       # hány telepített csomag (apt-puska crossover)
```

> [!tip]
> A `--line-buffered` kell a `tail -f` mellé, különben a grep pufferezi a kimenetet, és csak késve jelennek meg a találatok.

## Szkriptekben

Kilépési kódok: `0` = volt találat, `1` = nem volt, `2` = hiba.

```bash
if grep -q 'error' app.log; then
    echo 'Hiba van a logban!'
fi
```

## Apróságok

| Kapcsoló | Mit csinál |
|---|---|
| `--color=auto` | Színes kiemelés (`alias grep='grep --color=auto'` a `.bashrc`-be) |
| `-I` | Bináris fájlok kihagyása |
| `-s` | Hibaüzenetek elnyomása (pl. nem létező fájl) |
| `-e '-kapcsolo'` | Minta, ami kötőjellel kezdődik |
| `-f mintak.txt` | Minták fájlból, soronként egy |

## Gyorsabb rokon: ripgrep

Nagy kódbázisban az `rg` nagyságrendekkel gyorsabb, alapból rekurzív, színes, és tiszteli a `.gitignore`-t — a `node_modules` így automatikusan kimarad.

```bash
sudo apt install ripgrep
rg -i 'minta'          # keresés mindenhol
rg -t js 'useEffect'   # csak JavaScript fájlokban
```

