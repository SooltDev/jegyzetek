# Reguláris Kifejezések Útmutató

## Bevezetés

A reguláris kifejezések (Regular Expressions, regex) illeszkedési minták, amelyek egy szövegben meghatározott formátumú szövegrészekre illeszkednek. Például egy dátum, e-mail cím vagy telefonszám felismerésére használhatjuk őket.

### Mire használhatjuk a reguláris kifejezéseket?

- **Keresés**: Rá tudunk keresni bizonyos szövegformátumokra
- **Csere**: El tudjuk végezni az illeszkedő eredmények cseréjét
- **Darabolás**: Fel tudjuk velük darabolni a szöveget meghatározott minták mentén
- **Validálás**: Tesztelni tudjuk, hogy egy adott karakterlánc pontosan megfelel-e a mintánknak

## Két szintaktika

JavaScriptben kétféleképpen hozhatunk létre reguláris kifejezést:

```javascript
// 1. Literal szintaxis (perjelek között)
let time = /[0-9]{2}:[0-9]{2}/g;

// 2. RegExp konstruktor
let timeRegExp = new RegExp("[0-9]{2}:[0-9]{2}", "g");
```

**Példa használatra:**

```javascript
let musorfuzet = "Az előadás 19:00-kor kezdődik, és 20:15-kor ér véget";

console.log(musorfuzet.match(time));
// Eredmény: ["19:00", "20:15"]

console.log(musorfuzet.match(/\d{2}:\d{2}/g));
// Ugyanaz az eredmény
```

## Alapvető metódusok

### `.match(regExp)`
Visszatér a mintára illeszkedő sztringek tömbjével, vagy `null`-lal, ha nincs egyezés.

### `.matchAll(regExp)`
Iterátort ad vissza, amely minden találatot és azok csoportjait is tartalmazza (csak `g` flaggel).

```javascript
let szoveg = "19:00 és 20:15";
for (const talalat of szoveg.matchAll(/(\d{2}):(\d{2})/g)) {
    console.log(talalat[0], talalat[1], talalat[2]);
    // "19:00" "19" "00"
    // "20:15" "20" "15"
}
```

### `.replace(regExp, csere)`
Kicseréli az illeszkedő részeket. A cseresztringben hivatkozhatunk a csoportokra: `$1`, `$2`, ...

### `.split(regExp)`
A minta mentén tömbbé darabolja a szöveget.
>**Megjegyzés:** Ha a reguláris kifejezést csoportosítjuk, azaz zárójelbe tesszük, akkor részeredményként a "szeparátor" is megjelenik az eredményben.

### `.test(sztring)`
`true`/`false` értékkel tér vissza: illeszkedik-e a szöveg a mintára. Validálásra használjuk

## Halmazok

### Karakterhalmazok `[]`

A szögletes zárójel egy halmazt jelöl, és minden olyan karakterre illeszkedik, ami ebben a halmazban található.

| Minta | Leírás |
|-------|--------|
| `[0-9]` | Szám karakterek (0-tól 9-ig) |
| `[a-z]` | Angol ABC szerinti kisbetűk |
| `[A-Z]` | Angol ABC szerinti nagybetűk |
| `[a-zA-Z]` | Angol ABC szerinti kis- és nagybetűk |
| `[a-zA-Z0-9]` | Angol ABC szerinti alfanumerikus karakterek |
| `[abc]` | Csak az 'a', 'b' vagy 'c' karakterek |

### Kizáró halmaz `[^]`

A `^` jel a halmaz elején **negációt** jelent - minden olyan karakterre illeszkedik, ami **nincs** benne a halmazban.

| Minta | Leírás |
|-------|--------|
| `[^a-z]` | Minden karakter, ami NEM angol kisbetű |
| `[^0-9]` | Minden karakter, ami NEM szám |
| `[^abc]` | Minden karakter, kivéve 'a', 'b' vagy 'c' |

## Rövidítések és Escape szekvenciák

### Karakterosztály rövidítések

| Rövidítés | Leírás | Egyenértékű kifejezés |
|-----------|--------|----------------------|
| `\d` | Szám karakterek (digit) | `[0-9]` |
| `\D` | Minden, ami NEM szám | `[^0-9]` |
| `\w` | Word karakterek (betűk, számok, aláhúzás) | `[a-zA-Z0-9_]` |
| `\W` | Minden, ami NEM word karakter | `[^a-zA-Z0-9_]` |
| `\s` | Whitespace (üres karakterek: szóköz, tab, újsor) | `[ \t\n\r\f\v]` |
| `\S` | Minden, ami NEM whitespace | `[^ \t\n\r\f\v]` |

### Escape szekvenciák

| Szekvencia | Leírás |
|------------|--------|
| `.` | Bármilyen karakter (kivéve újsor) |
| `\.` | Maga a pont karakter |
| `\b` | Szóhatároló (word boundary) - nem része az eredménynek |
| `\B` | Nem szóhatároló |

### Speciális karakterek escape-elése

A következő karaktereket escape-elni kell (`\` jellel), ha szó szerint szeretnénk őket használni:

```
. * + ? ^ $ { } ( ) | [ ] \
```

**Példa:**

```javascript
let szoveg = "Az ár 100.50 Ft.";
console.log(szoveg.match(/\d+\.\d+/g)); // ["100.50"]
```

## Alternatíva

Az `|` operátor **vagy** kapcsolatot jelöl.

```javascript
let minta = /kutya|macska/g;
let szoveg = "Van egy kutyám és egy macskám.";
console.log(szoveg.match(minta)); // ["kutya", "macska"]
```

## Mennyiségek (Kvantifikátorok)

### Pontos mennyiségek `{n,m}`

| Minta | Leírás |
|-------|--------|
| `n{x}` | Pontosabban x-szer ismétlődik |
| `n{x,y}` | Legalább x-szer, legfeljebb y-szor ismétlődik |
| `n{x,}` | Legalább x-szer, de többször is ismétlődhet |

### Rövidített mennyiségek

| Rövidítés | Leírás | Egyenértékű |
|-----------|--------|-------------|
| `n+` | Legalább 1-szer, de többször is | `n{1,}` |
| `n*` | 0 vagy több alkalommal | `n{0,}` |
| `n?` | 0 vagy 1 alkalommal (opcionális) | `n{0,1}` |

### Kapzsi vs. lusta illeszkedés

Alapértelmezetten a kvantifikátorok **kapzsik** (greedy) - a lehető legtöbbet próbálják meg illeszteni. Ha `?` jelet teszünk utánuk, **lusták** (lazy) lesznek - a lehető legkevesebbet illesztik.

```javascript
let html = "<b>cím</b> szöveg <b>másik</b>";

// Kapzsi (greedy)
console.log(html.match(/<b>.*<\/b>/g));
// ["<b>cím</b> szöveg <b>másik</b>"] - mindent egybe vesz!

// Lusta (lazy)
console.log(html.match(/<b>.*?<\/b>/g));
// ["<b>cím</b>", "<b>másik</b>"] - külön-külön
```

## Csoportok

### Alapcsoportok `()`

A zárójelek csoportosítják a mintarészeket, és a csoportok részeredményként is megjelennek a `matchAll` és `split` függvényekben.

```javascript
let datum = "2024-01-15";
let minta = /(\d{4})-(\d{2})-(\d{2})/;
let match = datum.match(minta);

console.log(match[0]); // "2024-01-15" (teljes egyezés)
console.log(match[1]); // "2024" (év)
console.log(match[2]); // "01" (hónap)
console.log(match[3]); // "15" (nap)
```

### Nem-rögzítő csoportok `(?:)`

Ha nem szeretnénk, hogy a csoport részeredményként megjelenjen, használjuk a `?:` jelölést.

```javascript
let minta = /(?:https?:\/\/)?(www\.)?example\.com/;
let url = "https://www.example.com";
let match = url.match(minta);
// Csak a www. csoport jelenik meg, a https?:// nem
```

### Elnevezett csoportok `(?<név>)`

A csoportoknak nevet is adhatunk, ami olvashatóbbá teszi a kódot.

```javascript
let datum = "2024-01-15";
let minta = /(?<ev>\d{4})-(?<honap>\d{2})-(?<nap>\d{2})/;
let match = datum.match(minta);

console.log(match.groups.ev);    // "2024"
console.log(match.groups.honap); // "01"
console.log(match.groups.nap);   // "15"
```

### Visszahivatkozások (Backreferences)

Hivatkozhatunk korábban definiált csoportokra.

```javascript
// Ismétlődő szavak keresése
let szoveg = "Ez egy egy példa szöveg.";
let minta = /\b(\w+)\s+\1\b/gi;
console.log(szoveg.match(minta)); // ["egy egy"]
```

## Lookaround (Körülnéző) csoportok

A lookaround csoportok **nem fogyasztják** a karaktereket, csak pozíciót ellenőriznek.

### Positive Lookahead `(?=n)`

Illeszkedik, ha a mintát `n` **követi**, de `n` nem lesz része az eredménynek.

```javascript
// Olyan számok, amelyeket "Ft" követ
let arak = "100 Ft, 200 dollár, 300 Ft";
let minta = /\d+(?= Ft)/g;
console.log(arak.match(minta)); // ["100", "300"]
```

### Negative Lookahead `(?!n)`

Illeszkedik, ha a mintát `n` **nem követi**.

```javascript
// Olyan számok, amelyeket NEM "Ft" követ
let arak = "100 Ft, 200 dollár, 300 Ft";
let minta = /\d+(?! Ft)/g;
console.log(arak.match(minta)); // ["200"]
```

### Positive Lookbehind `(?<=n)`

Illeszkedik, ha a mintát `n` **megelőzi**, de `n` nem lesz része az eredménynek.

```javascript
// "Ár: " utáni számok
let arak = "Ár: 100 Ft, kedvezmény: 200 Ft";
let minta = /(?<=Ár: )\d+/g;
console.log(arak.match(minta)); // ["100"]
```

### Negative Lookbehind `(?<!n)`

Illeszkedik, ha a mintát `n` **nem előzi meg**.

```javascript
let minta = /(?<!ne )kedvenc/g;
let szoveg = "A kedvenc színem a kék.";
console.log(szoveg.match(minta)); // ["kedvenc"]
```

---

## Kapcsolók (Flags)

A reguláris kifejezések után kapcsolókat (flag-eket) tehetünk, amelyek módosítják a keresés viselkedését. Tetszőleges sorrendben és kombinálva is használhatók (pl. `gi`, `gu`, `gim`).

| Kapcsoló | Név | Leírás |
|----------|-----|--------|
| `g` | Global (globális) | Nem áll meg az első egyezésnél, az **összes** találatot megkeresi. Enélkül csak az első találatot adja vissza. |
| `i` | Ignore case (kis-/nagybetű független) | Kis- és nagybetűk között nem tesz különbséget: `/kék/i` illeszkedik a "Kék" szóra is. |
| `m` | Multiline (többsoros) | A `^` és `$` horgonyok minden **sor** elejére/végére illeszkednek, nem csak a teljes szöveg elejére/végére. |
| `s` | Dotall (pont-mód) | A pont (`.`) az újsor (`\n`) karakterre is illeszkedik. |
| `u` | Unicode | Unicode mód: a minta UTF-16 kódpontok helyett valódi Unicode karakterekben gondolkodik, és engedélyezi a `\p{...}` tulajdonság-illesztéseket. |
| `y` | Sticky (ragacsos) | Csak a `lastIndex` pozíciótól kezdődően keres, "odaragad" a megadott indexhez. |

### Használat

```javascript
// Literal szintaxis: a perjelek után írjuk
let minta = /szöveg/gi; // global és case-insensitive

// RegExp konstruktor: második paraméterként
let minta2 = new RegExp("szöveg", "gi");
```

### Példák kapcsolónként

```javascript
let szoveg = "Kék\nkék\nKÉK";

// g nélkül: csak az első találat
console.log(szoveg.match(/kék/));    // ["kék"] (index: 4)

// g: összes találat
console.log(szoveg.match(/kék/g));   // ["kék"]

// gi: összes találat, betűmérettől függetlenül
console.log(szoveg.match(/kék/gi));  // ["Kék", "kék", "KÉK"]

// m: sorhorgonyok
console.log(szoveg.match(/^kék/gm)); // ["kék"] (a 2. sor eleje)

// s: pont az újsorra is
console.log("a\nb".match(/a.b/s));   // ["a\nb"]
console.log("a\nb".match(/a.b/));    // null

// y: ragacsos - csak a megadott pozíciótól
let re = /kék/y;
re.lastIndex = 4;
console.log(re.test(szoveg));        // true (pont a 4. indexen kezdődik)
re.lastIndex = 0;
console.log(re.test(szoveg));        // false (0. indexen "Kék" van, nem "kék")
```

---

## Az `u` kapcsoló (Unicode mód) részletesen

Az `u` kapcsoló (Unicode flag) **kritikus fontosságú** a modern JavaScriptben, ha helyesen szeretnénk kezelni az Unicode karaktereket: az ékezetes betűket, emojikat és más speciális szimbólumokat.

### Miért van szükség az `u` kapcsolóra?

Az `u` flag nélkül a JavaScript regex motorja **UTF-16 kódegységekben** gondolkodik, ami problémás lehet:

```javascript
// 'u' flag nélkül
let emoji = "😀";
console.log(emoji.length); // 2 (két UTF-16 kódegység - surrogate pair!)

let minta = /^.$/; // pontosan egy karakter
console.log(minta.test(emoji)); // false! (mert 2 kódegység)

// 'u' flaggel
let mintaU = /^.$/u;
console.log(mintaU.test(emoji)); // true! (egy Unicode karakter)
```

### Unicode tulajdonság-illesztések (Unicode Property Escapes): `\p{...}`

Az `u` flag engedélyezi a **Unicode tulajdonságok** használatát a `\p{...}` szintaxissal.

#### A szintaxis felépítése

- `\p` - maga az escape-jel: "Unicode **p**roperty", azaz egy Unicode tulajdonság szerinti illeszkedést vezet be. Önmagában nem jelent semmit, mindig kell utána egy kapcsos zárójeles tulajdonságnév.
- `{...}` - a kapcsos zárójelben adjuk meg a **tulajdonság nevét vagy kategóriáját**, pl. `{L}`, `{Lu}`, `{Script=Latin}`.
- `\p{L}` - tehát: `\p` = Unicode tulajdonság-illesztés, `{L}` = a **L**etter (betű) kategória. Együttesen: "illeszkedik minden betűre".
- `\P{...}` (nagy P) - a **negáció**: minden karakter, ami NEM rendelkezik a tulajdonsággal. Pl. `\P{L}` = minden, ami nem betű.

**Fontos:** A `\p{...}` **csak `u` flaggel működik!** Enélkül szintaktikai hibát dob.

```javascript
// HIBA: u flag nélkül
// let minta = /\p{L}/g;   // SyntaxError: Invalid property name

// HELYES: u flaggel
let minta = /\p{L}/gu;
```

#### Általános kategóriák (General Category)

A Unicode minden karaktert kategóriákba sorol. A kategórianevek két betűből állnak: az első a főcsoport, a második az alcsoport (pl. `Lu` = **L**etter, **u**ppercase). A főcsoport önmagában is használható (pl. `L` = minden betű).

##### Betűk (Letter) - `L`

```javascript
// Minden betű, beleértve az ékezeteseket is!
let minta = /\p{L}/gu;
let szoveg = "Hello Világ! Árvíztűrő tükörfúrógép.";
console.log(szoveg.match(minta));
// ["H","e","l","l","o","V","i","l","á","g","Á","r","v","í","z","t","ű","r","ő",
//  "t","ü","k","ö","r","f","ú","r","ó","g","é","p"]
```

##### Betűkategóriák részletesen

| Tulajdonság | Jelentés              | Leírás                                                         | Példák                 |
| ----------- | --------------------- | -------------------------------------------------------------- | ---------------------- |
| `\p{L}`     | Letter (bármely betű) | Minden betű, bármely írásrendszerből, **ékezetesekkel együtt** | a, b, Á, é, ű, 中, א    |
| `\p{Lu}`    | Letter, uppercase     | **Nagybetűk, beleértve az ékezetes nagybetűket is**            | A, B, Á, É, Ö, Ő, Ú, Ü |
| `\p{Ll}`    | Letter, lowercase     | Kisbetűk, ékezetesekkel együtt                                 | a, b, á, é, ö, ő, ú, ü |
| `\p{Lt}`    | Letter, titlecase     | Címkezdő betűk (nagybetűvel kezdődő ligatúrák)                 | ǈ, ǋ, ǅ                |
| `\p{Lm}`    | Letter, modifier      | Módosító betűk                                                 | ʰ, , ˆ                 |
| `\p{Lo}`    | Letter, other         | Egyéb betűk (nagy/kisbetű nélküli írások)                      | 中, 日, א, ك             |

**Gyakorlati példa ékezetes betűkkel:**

```javascript
let magyarSzoveg = "Árvíztűrő Tükörfúrógép";

// Nagybetűk keresése - beleértve az ékezetes nagybetűket is!
// (Az [A-Z] itt ELBUKNA: az "Á", "Ű", "Ő" nem része az angol tartománynak!)
console.log(magyarSzoveg.match(/\p{Lu}/gu));
// ["Á", "T"]

// Kisbetűk keresése - ékezetesekkel együtt
console.log(magyarSzoveg.match(/\p{Ll}/gu));
// ["r","v","í","z","t","ű","r","ő","ü","k","ö","r","f","ú","r","ó","g","é","p"]

// Minden betű
console.log(magyarSzoveg.match(/\p{L}/gu).length); // 21
```

**Miért jobb ez, mint az `[A-Z]`?**

```javascript
let szoveg = "Árvíztűrő Tükörfúrógép";

// Hagyományos megoldás: az ékezetes nagybetűket NEM találja meg!
console.log(szoveg.match(/[A-Z]/g));   // ["T"]  <-- az "Á" kimarad!

// Unicode megoldás: minden nagybetűt megtalál
console.log(szoveg.match(/\p{Lu}/gu)); // ["Á", "T"]
```

##### Számok (Number) - `N`

| Tulajdonság | Jelentés              | Leírás                 | Példák (nem a teljes lista) |
| ----------- | --------------------- | ---------------------- | --------------------------- |
| `\p{N}`     | Number                | Minden szám karakter   | 0-9, Ⅻ, Ⅲ, ²                |
| `\p{Nd}`    | Number, decimal digit | Decimális számjegyek   | 0-9, ٠-٩ (arab számok)      |
| `\p{Nl}`    | Number, letter        | Betűként kezelt számok | Ⅻ, Ⅲ, Ⅳ (római számok)      |
| `\p{No}`    | Number, other         | Egyéb számok           | ², ³, ½                     |

```javascript
let szoveg = "Az év 2024, a fejezet Ⅲ, a képlet x².";

// Csak decimális számok
console.log(szoveg.match(/\p{Nd}/gu));
// ["2","0","2","4"]

// Minden szám, beleértve a római számokat és a kitevőket
console.log(szoveg.match(/\p{N}/gu));
// ["2","0","2","4","Ⅲ","²"]
```

##### Írásjelek (Punctuation) - `P`

| Tulajdonság | Jelentés                       | Példák (nem a teljes lista) |
| ----------- | ------------------------------ | --------------------------- |
| `\p{P}`     | Minden írásjel                 | . , ! ? ; : "               |
| `\p{Pc}`    | Connector (összekötő)          | _                           |
| `\p{Pd}`    | Dash (kötőjel)                 | - – —                       |
| `\p{Ps}`    | Open (nyitó)                   | ( [ {                       |
| `\p{Pe}`    | Close (záró)                   | ) ] }                       |
| `\p{Pi}`    | Initial quote (nyitó idézőjel) | « “ ‘                       |
| `\p{Pf}`    | Final quote (záró idézőjel)    | » ” ’                       |
| `\p{Po}`    | Other (egyéb)                  | . , ! ? @ # &               |

```javascript
let szoveg = "Helló! Hogy vagy? (Jól.)";
console.log(szoveg.match(/\p{P}/gu));
// ["!", "?", "(", ".", ")"]
```

##### Szimbólumok (Symbol) - `S`

| Tulajdonság | Jelentés            | Példák (nem a teljes lista) |
| ----------- | ------------------- | --------------------------- |
| `\p{S}`     | Minden szimbólum    | + = < > $ © €               |
| `\p{Sm}`    | Math (matematikai)  | + = < > ± ÷                 |
| `\p{Sc}`    | Currency (pénznem)  | $ € £ ¥ ₿ ₹ ₩               |
| `\p{Sk}`    | Modifier (módosító) | ^ ` ¨                       |
| `\p{So}`    | Other (egyéb)       | © ® ™                       |

```javascript
let szoveg = "Az ár €100, a képlet 2+2=4.";

console.log(szoveg.match(/\p{Sc}/gu)); // ["€"]
console.log(szoveg.match(/\p{Sm}/gu)); // ["+", "="]
```

##### Elválasztók (Separator) - `Z` és Egyéb (Other) - `C`

| Tulajdonság | Jelentés            | Példák (nem a teljes lista)           |
| ----------- | ------------------- | ------------------------------------- |
| `\p{Z}`     | Minden elválasztó   | szóköz, nbsp, sor-elválasztók         |
| `\p{Zs}`    | Space (térköz)      | szóköz, nem-törő szóköz               |
| `\p{Zl}`    | Line separator      | sor-elválasztó karakter               |
| `\p{Zp}`    | Paragraph separator | bekezdés-elválasztó karakter          |
| `\p{C}`     | Other (egyéb)       | vezérlőkarakterek, formázó karakterek |
| `\p{Cc}`    | Control (vezérlő)   | \n, \t, \r                            |
| `\p{Cf}`    | Format (formázó)    | zero-width space                      |

### Bináris tulajdonságok

Néhány gyakran használt, egyszerű (bináris) tulajdonság:

| Tulajdonság                       | Leírás                 |
| --------------------------------- | ---------------------- |
| `\p{Emoji}`                       | Emoji karakterek       |
| `\p{Emoji_Presentation}`          | Megjelenített emojik   |
| `\p{Alphabetic}`                  | Alfabetikus karakterek |
| `\p{Uppercase}` / `\p{Lowercase}` | Nagy- / kisbetűk       |
| `\p{White_Space}`                 | Üres karakterek        |
| `\p{M}`                           | Módosító karakterek    |

```javascript
let szoveg = "Szia! 😀 Ma jó idő van 🌞!";
console.log(szoveg.match(/\p{Emoji}/gu)); // ["😀", "🌞"]

let szoveg1 = "Sorból: #5, ©, ™ és 😀 🎉";

// \p{Emoji}: a "sim" karaktereket is elkapja!
console.log(szoveg1.match(/\p{Emoji}/gu));
// ["#", "5", "©", "™", "😀", "🎉"]   <-- #, 5, ©, ™ is találat!

// \p{Emoji_Presentation}: csak a ténylegesen emojiként megjelenőket
console.log(szoveg1.match(/\p{Emoji_Presentation}/gu));
// ["😀", "🎉"]
```

> **Megjegyzés:** A „Példák” oszlop csak szemelvény! Az egyes kategóriák teljes
> karakterkészletét az Unicode szabvány rögzíti (kategóriánként több tucat / több száz
> karakter, minden írásrendszerből), és a JS motor Unicode-verziója határozza meg.

**Példakód egy adott Unicode csoport összes karakterének megjelenítéséhez**

```javascript
function teljesLista(kategoria) {
    const re = new RegExp("\\p{" + kategoria + "}", "u");
    const talalatok = [];
    for (let cp = 0; cp <= 0x10FFFF; cp++) {
        if (cp >= 0xD800 && cp <= 0xDFFF) continue; // surrogate tartomány kihagyása
        const ch = String.fromCodePoint(cp);
        if (re.test(ch)) talalatok.push(ch);
    }
    return talalatok;
}

const pd = teljesLista("Pd");
console.log(pd.length);     // a pontos szám a Unicode-verziótól függ
console.log(pd.join(" "));  // a kategória ÖSSZES karaktere
```

### Unicode Scriptek (Írásrendszerek)

A karaktereket írásrendszerek szerint is csoportosíthatjuk a `\p{Script=...}` szintaxissal.

```javascript
// Latin betűk (magyar ékezetesekkel együtt!)
console.log("Hello Árvíztűrő 你好".match(/\p{Script=Latin}/gu));
// ["H","e","l","l","o","Á","r","v","í","z","t","ű","r","ő"]

// Kínai karakterek (Han)
console.log("Hello 你好 こんにちは".match(/\p{Script=Han}/gu));
// ["你", "好"]

// Cirill betűk
console.log("Hello Привет".match(/\p{Script=Cyrillic}/gu));
// ["П","р","и","в","е","т"]

// Görög betűk
console.log("Alpha: α, β, γ".match(/\p{Script=Greek}/gu));
// ["α", "β", "γ"]
```

### Unicode Blokkok (Blocks)

A karaktereket Unicode blokkok szerint is szűrhetjük: `\p{Block=...}`.

```javascript
// Latin-1 Supplement blokk (benne a magyar ékezetes betűk nagy része)
console.log("á é í ó ú".match(/\p{Block=Latin_1_Supplement}/gu));
// ["á", "é", "í", "ó", "ú"]

// Emoticons blokk
console.log("😀 😎 🎉".match(/\p{Block=Emoticons}/gu));
// ["😀", "😎", "🎉"]
```

### Gyakorlati példák az `u` kapcsolóra

#### 1. Magyar szöveg szavakra bontása

```javascript
let magyarSzoveg = "Árvíztűrő tükörfúrógép! Készíts egy programot.";

// Szavak keresése Unicode támogatással - az ékezetes betűk is betűk!
console.log(magyarSzoveg.match(/\p{L}+/gu));
// ["Árvíztűrő", "tükörfúrógép", "Készíts", "egy", "programot"]

// (Ugyanez \w+-zal bukt volna: az \w nem ismeri az ékezetes karaktereket!)
console.log(magyarSzoveg.match(/\w+/g));
// ["rv","zt","r","t","k","rf","r","g","p","K","sz","ts","egy","programot"] <-- HIBÁS!
```

#### 2. Emoji kezelés

```javascript
// 'u' flag nélkül problémás
console.log("😀".length);          // 2
console.log(/^.$/.test("😀"));     // false

// 'u' flaggel helyes
console.log(/^.$/u.test("😀"));    // true

// Emojik keresése
let szoveg = "Szia! 😀 Ma jó idő van 🌞!";
console.log(szoveg.match(/\p{Emoji}/gu)); // ["😀", "🌞"]
```

#### 3. Validáció Unicode támogatással

```javascript
// Felhasználónév: csak betűk és számok, BÁRMILYEN nyelven
function validalFelhasznalonev(nev) {
    let minta = /^[\p{L}\p{Nd}]+$/u;
    return minta.test(nev);
}

console.log(validalFelhasznalonev("Péter"));        // true
console.log(validalFelhasznalonev("Árvíztűrő123")); // true
console.log(validalFelhasznalonev("田中太郎"));      // true (japán)
console.log(validalFelhasznalonev("user_name"));    // false (_ nem megengedett)

// E-mail cím validálás Unicode domainekkel
function validalEmail(email) {
    let minta = /^[\p{L}\p{Nd}._%+-]+@[\p{L}\p{Nd}-]+\.[\p{L}]{2,}$/u;
    return minta.test(email);
}

console.log(validalEmail("pelda@cegnev.hu"));            // true
console.log(validalEmail("felhasználó@szolgáltató.com")); // true
```

#### 4. Rövidítések (mozaikszavak) kinyerése

```javascript
let szoveg = "Marcsitól az iskolába bekérték a TAJ kártyáját, és a NEK adatlapját.";

// \p{Lu} = nagybetű (u flag kell hozzá!)
console.log(szoveg.match(/\b\p{Lu}{2,}\b/gu)); // ["TAJ", "NEK"]
```

### Fontos megjegyzések az `u` kapcsolóhoz

1. **Mindig használd**, ha ékezetes karakterekkel, emojikkal vagy nem-ASCII karakterekkel dolgozol.
2. **`\p{...}` csak `u` flaggel működik** - enélkül szintaktikai hibát kapsz.
3. **Kompatibilitás**: ES2018-tól támogatott (modern böngészők, Node.js).
4. **Szigorúbb szintaxis**: `u` flaggel bizonyos, korábban néma hibák (pl. felesleges escape-ek: `\_`) hibát dobnak.
5. **Nem csak betűk**: számok, írásjelek, szimbólumok, írásrendszerek, blokkok mind elérhetők.

### Összefoglaló táblázat az `u` kapcsolóhoz

| Használat    | Minta                 | Leírás                           |
| ------------ | --------------------- | -------------------------------- |
| Minden betű  | `\p{L}`               | Beleértve az ékezeteseket is     |
| Nagybetűk    | `\p{Lu}`              | A, Á, É, Ö, Ő, Ü, Ú, stb.        |
| Kisbetűk     | `\p{Ll}`              | a, á, é, ö, ő, ü, ú, stb.        |
| Nem betű     | `\P{L}`               | Negáció: minden, ami nem betű    |
| Számok       | `\p{N}` / `\p{Nd}`    | 0-9 és egyéb számjegyek          |
| Írásjelek    | `\p{P}`               | . , ! ? stb.                     |
| Szimbólumok  | `\p{S}` / `\p{Sc}`    | + = € $ stb.                     |
| Emojik       | `\p{Emoji}`           | 😀 🎉 stb.                       |
| Írásrendszer | `\p{Script=Latin}`    | Magyar, angol, német, stb. betűk |
| Blokk        | `\p{Block=Emoticons}` | Unicode blokk szerinti szűrés    |

### Különleges tulajdonság: `\p{Diacritic}` (Ékezetek és módosítók)

A `\p{Diacritic}` azokat a karaktereket gyűjti össze, amelyek ékezetként, hangsúlyjelként vagy kiejtést módosító jellként funkcionálnak. 

**⚠️ Nagyon fontos különbségtétel:**
A magyar ékezetes betűk (pl. `á`, `ő`, `ű`) a Unicode-ban **egyetlen, önálló betűként** (`\p{L}`) vannak kódolva, ezért a `\p{Diacritic}` **NEM** találja meg őket! Ez a tulajdonság csak az önálló ékezetjeleket és a kombináló (kombináló) jeleket kapja el.

```javascript
let minta = /\p{Diacritic}/gu;

// 1. Önálló ékezetjelek (ezeket MEGTALÁLJA)
console.log("´ ¨ ¸ ˆ ˜".match(minta)); 
// Eredmény: ["´", "¨", "¸", "ˆ", "˜"]

// 2. Magyar ékezetes betűk (ezeket NEM találja meg!)
console.log("á é í ó ú ő ű".match(minta)); 
// Eredmény: null (mert ezek \p{L} kategóriájú betűk)

// 3. Kombináló jelek (ezeket MEGTALÁLJA)
// Az 'a' betű, majd utána egy kombináló ékezetjel (U+0301)
let kombinalt = "a\u0301"; // vizuálisan "á"-nak látszik a böngészőben
console.log(kombinalt.match(minta)); 
// Eredmény: ["́"] (csak a lebegő ékezetet szedi ki, az 'a'-t nem)
```
### Ékezet-eltávolítás: `\p{Diacritic}` vs `[\u0300-\u036f]` vs `\p{M}`

Melyik a jobb?
`str.normalize("NFD").replace(/\p{Diacritic}/gu, "")`
vagy
`s.normalize("NFD").replace(/[\u0300-\u036f]/g, "")`?

Röviden: **majdnem ugyanazt tudják, de nem teljesen – a különbségek éppen a szélső esetekben döntenek.** A `\p{Diacritic}` modernebb és szélesebb lefedésű, de van egy kellemetlen mellékhatása; a hex-tartomány kiszámíthatóbb, de vak foltjai vannak.

#### Összehasonlító táblázat

| Szempont | `\p{Diacritic}` (u flag) | `[\u0300-\u036f]` |
|---|---|---|
| Latin/magyar ékezetek NFD után | ✔ mindet törli | ✔ mindet törli (a blokk egészét lefedi) |
| Nem-latin diakritikus jelek (héber nikud, arab tashkeel, cirill jelölők, Combining Supplement U+1DC0–1DFF) | ✔ törli | ✘ **megtartja** (kívül esnek a tartományon) |
| Önálló, „szóközös” ékezetjelek (`^` U+005E, `` ` `` U+0060, `´`, `¨`, `¯`, `¸`, `ˆ`, `˜`) | ⚠️ **ezeket is törli**, mert Diacritic=Yes! | ✔ megtartja |
| `u` flag szükséges | igen (nélküle SyntaxError – fail fast) | nem (minden karakter BMP-beli) |
| Olvashatóság | öndokumentáló szándék | „mágikus számok”, komment kell |
| Unicode-verzió követése | automatikus (a motor Unicode-adattáblája) | fagyott tartomány |
| Eredet | ES2018+ property escape | klasszikus, ES2018 előtti (StackOverflow-era) recept |

#### A két döntő különbség kódban

**1) A `\p{Diacritic}` megeszi a `^` és `` ` `` karaktereket is:**

```javascript
let s = "Markdown: `kód` és x^2, valamint Árvíztűrő";

console.log(s.normalize("NFD").replace(/\p{Diacritic}/gu, ""));
// "Markdown: kod és x2, valamint Arvizturo"   <-- a ^ és a ` eltűnt!

console.log(s.normalize("NFD").replace(/[\u0300-\u036f]/g, ""));
// "Markdown: `kod` és x^2, valamint Arvizturo"  <-- minden a helyén
```

(Mert az U+005E CIRCUMFLEX ACCENT és az U+0060 GRAVE ACCENT a Unicode szerint diakritikus jel – csak épp nem kombináló, hanem önálló karakter.)

**2) A hex-tartomány a nem-latin jeleket megtartja:**

```javascript
let heb = "שָׁלוֹם"; // héber nikud-pontokkal

console.log(heb.normalize("NFD").replace(/\p{Diacritic}/gu, "")); // "שלום"
console.log(heb.normalize("NFD").replace(/[\u0300-\u036f]/g, "")); // változatlan
```

#### És itt jön a képbe a harmadik jelölt: `\p{M}`

Ha a cél az NFD-pipeline, akkor a **legpontosabb** eszköz valójában a `\p{M}` (Mn+Mc+Me, minden kombináló jel):

```javascript
s.normalize("NFD").replace(/\p{M}/gu, "")
// ✔ minden kombináló jelet töröl, bármelyik blokkban legyen is,
// ✘ de NEM bántja a ^, `, ´, ¨ önálló karaktereket
```

NFD után ugyanis minden törlendő dolog definíció szerint kombináló jel – tehát a `\p{M}` pontosan azt a halmazt fedi le, amit a felbontás létrehozott: sem többet, sem kevesebbet.

#### Verdikt

- **Magyar/latin szövegre a kettő funkcionálisan egyenértékű** – itt ízlés kérdése.
- **Modern guide-ba / öndokumentáló kódba:** `\p{Diacritic}`, vagy még inkább `\p{M}` – de a `^` / `` ` `` mellékhatást érdemes mellé írni.
- **Éles kódba, ahol a bemenet tartalmazhat kódot, markdownot, fonetikai jeleket:** a hex-tartomány vagy a `\p{M}` a biztonságosabb, mert nem nyúl önálló szimbólumokhoz.
- **Többnyelvű szöveg (héber, arab, cirill jelölők):** csak `\p{Diacritic}` vagy `\p{M}` működik, a tartomány nem.

**Ajánlott sorrend:** 1. `\p{M}` (legpontosabb az NFD-recepthez) → 2. `\p{Diacritic}` (ha az önálló ékezetjeleket is akarod) → 3. `[\u0300-\u036f]` (legacy fallback, megjegyzéssel).

### A kombináló jelek alcsoportjai: `Mn`, `Mc`, `Me`

Ezek az Unicode **Mark (Jelölő / Kombináló jel)** főkategóriájának (`\p{M}`) az alcsoportjai. A három rövidítés a következőt jelenti:

*   **Mn (Mark, Nonspacing):** Nem térközjellegű (nulla szélességű) kombináló jelek. Ezek "ráülnek" vagy "hozzátapadnak" az előttük álló alapkarakterhez anélkül, hogy külön helyet foglalnának a sorban.
*   **Mc (Mark, Spacing Combining):** Térközjellegű kombináló jelek. Ezek helyet foglalnak a szövegben (van saját szélességük), de funkcionálisan mégis egy előző betűhöz tartoznak (pl. módosítják annak kiejtését).
*   **Me (Mark, Enclosing):** Befoglaló / körbezáró jelek. Olyan szimbólumok, amelyek "rákereteznek" egy előttük álló karaktert.

#### 1. `\p{Mn}` – A leggyakoribb (Latin ékezetek, Arab/Héber pontok)
Amikor a magyar vagy latin szövegekből NFD után az ékezeteket töröljük, azok 99%-a `Mn` kategóriájú.
```javascript
// Pl. az "á" betűből az ékezet (U+0301) egy Mn jel.
"á".normalize("NFD").replace(/\p{Mn}/gu, ""); // "a"

// Arab és héber szövegek magánhangzó-jelölői (nikud, tashkeel) is Mn-ek.
```

#### 2. `\p{Mc}` – Helyet foglaló kombinálók (főleg ázsiai írások)
Ezek főleg az indiai (pl. dévanágari, tamil) vagy délkelet-ázsiai írásokban fordulnak elő, ahol a magánhangzók jelei nem a betű "tetejére" kerülnek, hanem mellé, de mégis a mássalhangzóhoz tartoznak.
```javascript
// Dévanágari (Hindi) példa:
// A "क" (ka) + "ि" (i jel, ami Mc kategória) = "कि" (ki)
let hindi = "कि";
console.log(hindi.length); // 2 kódpont
console.log(hindi.match(/\p{Mc}/gu)); // ["ि"] (csak az Mc jelet találja meg)
```

#### 3. `\p{Me}` – Körbezáró jelek
Ezekből viszonylag kevés van az Unicode-ban. Tipikus példák a körök, négyzetek, amelyek "ráhúzódnak" az előző karakterre.
```javascript
// Kombináló kör (U+20DD): ◌⃝
let szoveg = "A⃝ B⃝"; // "A" és "B" befoglaló körökkel
console.log(szoveg.match(/\p{Me}/gu)); // ["⃝", "⃝"]
```

#### Melyiket mikor használd a gyakorlatban?

| Cél | Ajánlott regex | Miért? |
|---|---|---|
| **Ékezetek leszedése (latin/magyar)** | `\p{Mn}` (vagy `\p{M}`) | NFD után a magyar ékezetek mind `Mn`-ek lesznek. Biztonságos, mert nem bántja a térközjellegű (Mc) ázsiai jeleket, ha véletlenül kevert szöveged van. |
| **MINDEN kombináló jel törlése** | `\p{M}` | Ez a "kalapács": az `Mn`, `Mc` és `Me` uniója. Ha biztosra akarsz menni, hogy semmilyen "lebegő" vagy "hozzátapadó" jel ne maradjon a szövegben (pl. URL-barát slug generálásnál). |
| **Csak latin ékezetek, de ázsiai írások megőrzése** | `\p{Mn}` | Ha egy többnyelvű adatbázist tisztítasz, és a hindi/tamil betűk "szétesését" el akarod kerülni (az Mc jelek törlése tönkretenné azokat a szavakat). |

**Összegezve:**
Ha a cél az ékezetek eltávolítása (pl. URL-barát slug készítése), akkor a `\p{Mn}` a legbiztonságosabb és legpontosabb fegyver, míg a `\p{M}` a legátfogóbb.

---

## Gyakorló feladatok

### 1. Rendszám felismerés

**Feladat:** Írj reguláris kifejezést, ami az XXX-123 és az XX XX-123 típusú rendszámokra illeszkedik.

```javascript
let rendszamok = "ABC-123, DE TX-678, XYZ-999, GHJ-812.";

let minta = /(?:[A-Z]{2}\s)?[A-Z]{2,3}-\d{3}/gi;
console.log(rendszamok.match(minta));
// ["ABC-123", "DE TX-678", "XYZ-999", "GHJ-812"]
```

**Magyarázat:**
- `(?:[A-Z]{2}\s)?` - Opcionális csoport: 2 nagybetű + szóköz (pl. "DE ")
- `[A-Z]{2,3}` - 2 vagy 3 nagybetű (pl. "ABC" vagy "TX")
- `-` - Kötőjel
- `\d{3}` - Pontosan 3 számjegy

### 2. Árcsere - számok egységesítése

**Feladat:** Töröld ki a számok közül a "." és szóköz karaktereket, hogy egységesen egybe íródjanak.

```javascript
let prices = "Árak: 100 Ft, 1.500 Ft, 10 000 Ft, 50 Ft.";

// Megoldás: ismételt csere, amíg van mit összevonni
let megoldas = prices;
while (megoldas !== megoldas.replace(/(\d)[\s.](\d)/g, '$1$2')) {
    megoldas = megoldas.replace(/(\d)[\s.](\d)/g, '$1$2');
}
console.log(megoldas);
// "Árak: 100 Ft, 1500 Ft, 10000 Ft, 50 Ft."
```

**Megjegyzés:** A `10 000` esetén az első csere után `100 0` maradna, ezért kell ismételni (vagy balról jobbra haladó lookaround-ot használni).

### 3. Színcsere

**Feladat:** Cseréld ki a "kék" színt "zöld"-re.

```javascript
let s1 = "Peti kedvenc szine a kék. Kék labdával játszik, és kék pulcsit visel.";

// Csak kisbetűs "kék"
console.log(s1.replace(/\bkék\b/g, "zöld"));

// Kis- ÉS nagybetűs változatok is
console.log(s1.replace(/\bkék\b/gi, "zöld"));
```

### 4. Többszörös szóközök cseréje

**Feladat:** Az egymás melletti szóközöket és tabulátorokat cseréld egyetlen szóközre.

```javascript
let szoveg = "Ez    egy   példa\t\tszöveg   több    szóközzel.";

console.log(szoveg.replace(/[ \t]+/g, " "));
// "Ez egy példa szöveg több szóközzel."

// Unicode változat: minden whitespace-elválasztó
console.log(szoveg.replace(/\p{Zs}+|\t+/gu, " "));
```

### 5. CSS hexa színkód ellenőrzése

**Feladat:** #fff vagy #ffaa00 formátum ellenőrzése.

```javascript
function validalHexa(szinkod) {
    return /^#([0-9a-fA-F]{3}|[0-9a-fA-F]{6})$/.test(szinkod);
}

console.log(validalHexa("#fff"));    // true
console.log(validalHexa("#ffaa00")); // true
console.log(validalHexa("#gg0000")); // false
console.log(validalHexa("fff"));     // false
```

### 6. CSS rgb színkód ellenőrzése

```javascript
function validalRGB(szinkod) {
    let minta = /^rgb\(\s*(\d{1,3})\s*,\s*(\d{1,3})\s*,\s*(\d{1,3})\s*\)$/;
    let m = szinkod.match(minta);
    if (!m) return false;
    return m.slice(1).every(v => parseInt(v) <= 255);
}

console.log(validalRGB("rgb(255, 255, 255)")); // true
console.log(validalRGB("rgb(300, 100, 50)"));  // false
```

### 7. Színkódok kinyerése CSS-ből

```javascript
let css = ".header { color: #ff0000; background: rgb(255, 255, 255); } .btn { color: #0f0; }";

console.log(css.match(/#[0-9a-fA-F]{3,6}|rgb\([^)]+\)/g));
// ["#ff0000", "rgb(255, 255, 255)", "#0f0"]
```

### 8. Rövidítések kinyerése

**Feladat:** Szedd ki a több nagybetűből álló rövidítéseket!

```javascript
let s = "Marcsitól az iskolába bekérték a TAJ kártyáját, és a NEK adatlapját.";

// u flag + \p{Lu}: így az ékezetes nagybetűs rövidítések is mennek (pl. "ÁNTSZ")
console.log(s.match(/\b\p{Lu}{2,}\b/gu)); // ["TAJ", "NEK"]
```

---

## Tipikus hibák és megoldásaik

### 1. Escape karakterek elhagyása

```javascript
// HIBA: a pont bármilyen karaktert jelent
let rossz = /file.txt/;

// HELYES
let jo = /file\.txt/;
```

### 2. Kapzsi vs. lusta illeszkedés

```javascript
let html = "<div>szöveg</div> más <div>szöveg</div>";

console.log(html.match(/<div>.*<\/div>/g));  // egyben mindent
console.log(html.match(/<div>.*?<\/div>/g)); // külön-külön
```

### 3. Ékezetes karakterek és az `[A-Z]` csapdája

```javascript
// HIBA: az [A-Z] nem ismeri az ékezetes nagybetűket
console.log("Árvíztűrő".match(/[A-Z]/g)); // ["A"? nem! -> [] vagy részleges]

// HELYES: u flag + \p{Lu}
console.log("Árvíztűrő".match(/\p{Lu}/gu)); // ["Á"]
```

### 4. Szóhatárolók elhagyása

```javascript
let szoveg = "A kék szín szép, de a kékes árnyalat nem.";

// HIBA: a "kékes" eleje is egyezik
console.log(szoveg.replace(/kék/g, "zöld"));

// HELYES: csak teljes szó
console.log(szoveg.replace(/\bkék\b/g, "zöld"));
```

---

## Hasznos eszközök és források

### Online tesztelők
- [RegExr](https://regexr.com/) - Interaktív regex tesztelő magyarázatokkal
- [Regex101](https://regex101.com/) - Részletes elemzés és debugging (Unicode támogatással)

### Dokumentációk
- [MDN - Regular Expressions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_expressions)
- [MDN - Unicode property escapes](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Regular_expressions/Unicode_character_class_escape)

---

## Összefoglalás

1. **Két szintaxis**: literal (`/.../`) és `new RegExp(...)`.
2. **Kapcsolók**: `g`, `i`, `m`, `s`, `u`, `y` - kombinálhatók.
3. **Az `u` flag** teszi lehetővé a `\p{...}` Unicode tulajdonság-illesztéseket.
4. **`\p{L}`** = minden betű, **`\p{Lu}`** = nagybetűk (ékezetesekkel!), **`\p{Ll}`** = kisbetűk.
5. **Magyar szövegnél szinte mindig kell az `u` flag**, mert az `[A-Z]`, `\w` csak az angol ABC-t ismeri.