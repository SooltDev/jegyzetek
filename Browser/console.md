
# Chromium & Firefox DevTools Konzol Kézikönyv
A modern böngészők fejlesztői eszközei (DevTools) tele vannak rejtett segédfunkciókkal (Console Utilities API), amelyek drasztikusan felgyorsítják a mindennapi hibakeresést és tesztelést. Ez a dokumentum összefoglalja a legfontosabb konzolos trükköket, parancsikonokat és technikákat.

---

## 1. DOM Tulajdonságok vs. HTML Szerkezet (A kiindulópont)

A Chromium-alapú böngészők (Chrome, Edge) alapértelmezetten HTML-faként jelenítik meg a kijelölt elemeket, míg a Firefox hajlamosabb a DOM objektum tulajdonságait mutatni. Ha Chromiumban is a JavaScript objektum-tulajdonságokat szeretnéd látni lenyitáskor, az alábbi módszerek állnak rendelkezésre:

* **`console.dir(elem)` vagy `dir(elem)`:** Kifejezetten az objektum belső tulajdonságait listázza ki.
* **A tömbbe/objektumba csomagolás trükkje:** `[elem]` vagy `{elem}`. Mivel a konzol nem tud egy teljes tömböt HTML-ként renderelni, kénytelen lesz a benne lévő DOM elemet is objektumként mutatni.
    * *Példa:* `[$('#main-content > div')]`

---

## 2. Elemkiválasztás és Navigáció (Gépelés spórolás)

Nem szükséges mindig kiírni a hosszú `document.querySelector` kifejezéseket. A konzol beépített rövidítéseket biztosít (ha az oldalon nincs jQuery betöltve, ezek automatikusan aktívak):

| Parancs | Funkció | Megjegyzés / Példa |
| :--- | :--- | :--- |
| **`$('selector', [startNode])`** | `document.querySelector` rövidítése. | Második paraméterként megadható egy szülő elem, amin belül keresni akarunk. `$('span', $0)` |
| **`$$('selector', [startNode])`** | `document.querySelectorAll` rövidítése. | **Fontos:** Nem `NodeList`-et, hanem egy valódi, iterálható JavaScript `Array`-t ad vissza! |
| **`$0`** | A legutoljára kijelölt DOM elem. | Az **Elements / Inspector** fülön éppen kiválasztott elemet érhetjük el vele azonnal a konzolból. (Létezik `$1`, `$2`, `$3`, `$4` is a korábbi kijelölésekhez). |
| **`inspect(elem)`** | Átugrás a DOM fára. | Végrehajtásakor a böngésző automatikusan átvált az Elements/Inspector fülre, és kijelöli a megadott elemet. *Példa:* `inspect($('footer'))` |

---

## 3. Adatkezelés, Mentés és Formázás

| Parancs | Leírás és Példa |
| :--- | :--- |
| **`$_`** | **Az előző eredmény megmentése.** Mindig a legutoljára kiértékelt kifejezés eredményét tárolja. Ha lefuttattál egy bonyolult parancsot, de elfelejtetted változóba menteni, a `$_` változóval még elérheted. |
| **`copy(obj)`** | **Azonnali másolás a vágólapra.** A megadott stringet, DOM elemet vagy objektumot a vágólapra helyezi. Objektumok esetén automatikusan szépen formázott (pretty-printed) JSON szöveggé alakítja. *Példa:* `copy($$_('p'))` |
| **`table(data)`** | **Rendezhető táblázat.** (Vagy `console.table()`). Ha objektumok tömbjét kapod egy API-ból, átláthatatlan lista helyett egy Excel-szerű, oszlopok szerint rendezhető táblázatban jeleníti meg az adatokat. |
| **`keys(obj)`** | Rövidítés az `Object.keys(obj)` kifejezésre. Visszaadja az objektum kulcsait egy tömbben. |
| **`values(obj)`** | Rövidítés az `Object.values(obj)` kifejezésre. Visszaadja az objektum értékeit egy tömbben. |

---

## 4. Események Figyelése és Debugging

Ahelyett, hogy a forráskódot módosítanád, vagy kézzel keresgélnél a fájlokban, a konzolból közvetlenül is beavatkozhatsz a futási folyamatokba:

### Eseménykezelők lekérése
* **`getEventListeners(elem)`**: Megmutatja az összes JavaScript eseménykezelőt (pl. click, keydown, submit), ami az adott DOM elemre rá van aggatva, a hozzájuk tartozó függvényekkel együtt.
    * *Példa:* `getEventListeners($('#submit-btn'))`

### Élő eseménykövetés
* **`monitorEvents(elem, [események])`**: Élőben elkezdi logolni a konzolra az eseményeket, amint azok megtörténnek az elemen.
    * *Minden esemény:* `monitorEvents($0)`
    * *Csak specifikus események:* `monitorEvents($0, ['click', 'keyup'])`
* **`unmonitorEvents(elem)`**: Leállítja az adott elem eseményeinek követését.

### Függvények megfigyelése és Töréspontok (Breakpoints)
* **`debug(függvény_neve)`**: Feltételes töréspontot helyez el a függvény belépési pontjára. Amint a böngésző meghívja ezt a függvényt, a futás megáll, és a DevTools átugrik a *Sources/Debugger* fülre, ahol soronként lépkedhetsz.
    * *Leállítás:* `undebug(függvény_neve)`
* **`monitor(függvény_neve)`**: Nem állítja meg a futást, de valahányszor meghívódik a függvény, automatikusan logolja a konzolra a függvény nevét és a kapott argumentumokat.
    * *Leállítás:* `unmonitor(függvény_neve)`

---

## 5. Bónusz Pro Tippek a Hatékonysághoz

### Feltételes logolás (`console.assert`)
Ha nem akarod elárasztani a konzolt felesleges üzenetekkel, csak akkor logolj, ha valami *nem* igaz. Az első paraméter egy feltétel, a második az üzenet, ami **csak akkor jelenik meg, ha a feltétel hamis (false)**.

```javascript
console.assert(user.age >= 18, "Hiba: A felhasználó kiskorú!", user);
```

### Stílusos konzol üzenetek (`%c`)

Ha saját, feltűnő üzeneteket szeretnél elhelyezni a konzolban (például egy könyvtár betöltésekor vagy figyelmeztetésként), használhatsz CSS formázást a `%c` módosítóval:

```javascript
console.log("%cFIGYELEM! %cEz a terület fejlesztőknek van fenntartva.", "color: red; font-size: 20px; font-weight: bold;", "color: black; font-size: 14px;");
```

### Konzol gyors ürítése

* **`clear()`**: Teljesen kitakarítja a konzolt (ugyanezt teszi a `Ctrl + L` billentyűkombináció is).

### Mit találsz a fájlban összefoglalva?
1. **DOM tulajdonságok vs. HTML nézet:** A `dir()`, `console.dir()`, valamint a tömbös/objektumos csomagolási trükkök leírása.
2. **Elemkiválasztás:** A `$()`, `$$()` (ami valódi tömböt ad vissza, nem NodeListet!), a `$0` és az `inspect()` használata.
3. **Adatkezelés és Mentés:** A legutóbbi eredményt mentő `$_`, a vágólapra formázott JSON-t másoló `copy()`, valamint a rendezhető `table()`, `keys()` és `values()` parancsok.
4. **Események és Hibakeresés:** Hogyan listázd ki az eseményeket (`getEventListeners`), hogyan kövesd őket élőben (`monitorEvents`), és hogyan tegyél be töréspontokat kódmódosítás nélkül (`debug()`, `monitor()`).
5. **Bónusz Pro Tippek:** A feltételes logolás (`console.assert`) és a konzolüzenetek CSS-sel való formázása (`%c`).

---

Amit a konzolban látsz és használsz, az valójában három teljesen különböző rétegből tevődik össze. Érdemes tisztázni, mi hova tartozik, mert nem mindegy, hogy mit írhatsz bele egy éles kódfájlba, és mi az, ami csak és kizárólag a konzol ablakban működik.

### Íme a három réteg pontos elhatárolása:

1. **A szabványos JavaScript (ECMAScript)** 
    Ezek a nyelv alapvető részei. Bárhol lefutnak: éles weboldal kódjában, Node.js-ben (backend), vagy akár egy okostelefonos applikációban is.

    Ide tartozik: Az `Object.keys()` és `Object.values()`.

    A konzolos csavar: A böngészők fejlesztői a konzolban létrehoztak egy rövidítést (wrappert) ezekre. Tehát amikor a konzolba beírod, hogy `keys(obj)`, a háttérben a böngésző meghívja a rendes `Object.keys(obj)`-ot, hogy neked kevesebbet kelljen gépelned. De a sima `keys()` parancs önmagában nem létezik a JS-ben!

2. **A console objektum (Web API)**

    Ez a böngészők (és a Node.js) által biztosított hivatalos felület a naplózásra.

    Ide tartozik: `console.log()`, `console.dir()`, `console.table()`, `console.assert()`.

    Hol használható? Ezt nyugodtan beleírhatod a rendes, éles .js forráskódodba is. Amikor a felhasználó megnyitja az oldalt, a háttérben le fognak futni (még ha a felhasználó nem is látja, mert nincs megnyitva a konzolja).

3. **A "Console Utilities API" (A legnagyobb csapda!)**

    Ez az a réteg, ami sem nem JavaScript, sem nem a console objektum része. Ezeket a globális függvényeket a böngésző fejlesztői eszköze (a DevTools) „injektálja” be a környezetbe, kizárólag a te kényelmed érdekében, miközben a konzolt használod.

    Ide tartozik: `$()`, `$$()`, `$0`, `copy()`, `debug()`, `monitor()`, `getEventListeners()`.

    A veszély: Ha ezeket a parancsokat (például a `copy($0)`-t vagy a `$('div')`-et) bemásolod a weboldalad rendes .js fájljába, a program azonnal összeomlik és hibát dob: `ReferenceError: copy is not defined vagy ReferenceError: $ is not defined.`
