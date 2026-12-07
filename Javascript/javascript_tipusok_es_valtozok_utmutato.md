# JavaScript Típusok és Változók: Átfogó Tanulási Útmutató

Ez a dokumentum részletes, lépésről lépésre követhető magyarázatot és gyakorlati példákat nyújt a JavaScript programozási nyelv két legalapvetőbb építőelemének — a **változóknak** és az **adattípusoknak** — a mélyreható megértéséhez.

---

## 1. Változók a JavaScriptben (`var`, `let`, `const`)

A változó egy elnevezett tároló (konténer), amelyben adatokat tárolhatunk és hivatkozhatunk rájuk a program futása során.

JavaScriptben három kulcsszóval hozhatunk létre változót:
1. `var` - (Lényegében elavult, de örökölt kódokban gyakori)
2. `let` - (Modern, változtatható értékű változókhoz)
3. `const` - (Modern, konstans/nem megváltoztatható kötésű változókhoz)

### 1.1. Részletes összehasonlítás

| Tulajdonság | `var` | `let` | `const` |
| :--- | :--- | :--- | :--- |
| **Hatókör (Scope)** | Függvény-hatókör (Function scope) | Blokkszintű (Block scope) | Blokkszintű (Block scope) |
| **Újradeklarálás** | Engedélyezett azonos hatókörben | **Tilos** azonos hatókörben | **Tilos** azonos hatókörben |
| **Újraértékadás** | Engedélyezett | Engedélyezett | **Tilos** (a hivatkozás fix) |
| **Kezdőérték kötelező?** | Nem (alapértelmezetten `undefined`) | Nem (alapértelmezetten `undefined`) | **Igen** (deklaráláskor meg kell adni) |
| **Hoisting (Kiemelés)** | Igen (értéke `undefined`) | Igen, de TDZ-ben marad (Error) | Igen, de TDZ-ben marad (Error) |

---

### 1.2. Hatókörök (Scope) működése

A hatókör azt határozza meg, hogy a kód melyik részén érhető el egy adott változó.

#### Blokkszintű hatókör (`let` és `const`)
A blokk a kapcsos zárójelek `{ ... }` közötti területet jelenti (pl. `if`, `for`, `while` ciklusok).

```javascript
if (true) {
    let blockVariable = "Én csak a blokkon belül létezem";
    const constVariable = "Én is csak itt létezem";
    var functionVariable = "Én kiszabadulok a blokkból!";
}

// console.log(blockVariable); // ReferenceError: blockVariable is not defined
// console.log(constVariable); // ReferenceError: constVariable is not defined
console.log(functionVariable); // Kiírja: "Én kiszabadulok a blokkból!"
```

---

### 1.3. Hoisting (Kiemelés) és a TDZ (Temporal Dead Zone)

JavaScriptben a változó- és függvénydeklarációk a végrehajtás előtt a hatókörük tetejére "emelkednek".

- **`var` esetén:** A változó deklarációja kiemelkedik, és azonnal `undefined` értéket kap.
- **`let` és `const` esetén:** A deklaráció szintén kiemelkedik, de nem kap alapértelmezett értéket. A deklaráció sora előtti szakasz a **Temporal Dead Zone (TDZ)**, ahol a változó elérése `ReferenceError` hibát dob.

```javascript
// var viselkedése:
console.log(a); // Kiírja: undefined (nem dob hibát!)
var a = 10;

// let / const viselkedése:
console.log(b); // ReferenceError: Cannot access 'b' before initialization
let b = 20;
```

---

### 1.4. Melyiket mikor használjuk? (Best Practice)

1. **Alapértelmezés szerint használd a `const`-ot!** Ez megakadályozza a véletlen újraértékadást és tisztábbá teszi a kód szándékát.
2. **Használj `let`-et, ha az érték megváltoztatása szükséges!** (Például ciklusváltozóknál: `for (let i = 0; ...)`).
3. **Kerüld a `var` használatát!** A `var` kiszámíthatatlan hatóköre és hoisting viselkedése gyakran vezet nehezen detektálható hibákhoz (bugokhoz).

---

## 2. Adattípusok a JavaScriptben

A JavaScript **gyengén típusos (weakly typed)** és **dinamikusan típusos (dynamically typed)** nyelv.
- **Dinamikus:** Nem kell megadni a változó típusát deklaráláskor; a típus a hozzárendelt értékből derül ki, és futás közben megváltozhat.
- **Adattípusok megoszlása:** 8 beépített adattípus létezik, amelyeket két fő csoportra osztunk: **Primitív típusok** és **Referencia típusok**.

```javascript
let adatolvasas = 42;      // number típusú
adatolvasas = "negyvenkettő"; // most már string típusú!
```

---

### 2.1. Primitív Adattípusok (Primitive Types)

A primitív értékek egyszerű adatértékek, amelyek **megváltoztathatatlanok (immutable)** és **érték szerint tárolódnak**.

| Típus | Leírás | Példa |
| :--- | :--- | :--- |
| **Number** | Egész és lebegőpontos számok (64-bit IEEE 754) | `42`, `-3.14`, `NaN`, `Infinity` |
| **String** | Karakterláncok (szövegek) | `"Szia"`, `'JS'`, `` `Érték: ${x}` `` |
| **Boolean** | Logikai érték | `true`, `false` |
| **Undefined** | Deklarált, de értékkel el nem látott változó | `let x;` -> `x` értéke `undefined` |
| **Null** | Szándékos hiányzó érték ("semmi") | `let user = null;` |
| **Symbol** (ES6) | Egyedi és megváltoztathatatlan azonosító | `Symbol("id")` |
| **BigInt** (ES2020) | Tetszőleges pontosságú egész számok | `9007199254740991n` |

#### Részletes áttekintés a fontosabb primitívekről:

##### A) Number (Számok)
A JS nem tesz különbséget egész számok (integer) és tizedes tört számok (float) között.
- Különleges számértékek:
  - `Infinity` (és `-Infinity`): Pl. `1 / 0` eredménye.
  - `NaN` (Not a Number): Érvénytelen matematikai művelet eredménye (pl. `"szöveg" * 5`).

##### B) String (Szövegek)
Szövegek megadására háromféle idézőjel használható:
1. Dupla idézőjel: `"Szia"`
2. Sima idézőjel: `'Szia'`
3. Sablonliterál (Template Literal / Backtick): `` `Szia` ``
   - Támogatja a több soros szövegeket és a kifejezések beágyazását (`${kifejezés}`).

```javascript
let nev = "Anna";
let üdvözlet = `Szia, ${nev}! 2 + 2 = ${2 + 2}`;
console.log(üdvözlet); // "Szia, Anna! 2 + 2 = 4"
```

##### C) `null` vs `undefined`
- **`undefined`:** A nyelv írja jóvá, ha valami létezik, de még nem adtunk neki értéket.
- **`null`:** A fejlettebb/tudatos kódfejlesztői szándékot jelzi: "Itt szándékosan nincs érték".

```javascript
let x; 
console.log(x); // undefined

let felhasznalo = null; // Kifejezetten jelezzük, hogy nincs bejelentkezve felhasználó
```

---

### 2.2. Referencia Típusok (Reference Types / Objects)

Minden, ami nem primitív, az **Objektum (`Object`)**. Ez magában foglalja:
- Sima objektumokat `{ key: "value" }`
- Tömböket `[1, 2, 3]`
- Függvényeket `function() {}`
- Dátumokat `new Date()`

A referencia típusok összetett adatszerkezetek, amelyek **referencia (memóriacím) szerint tárolódnak és másolódnak**.

---

### 2.3. Érték szerinti vs. Referencia szerinti működés

#### Primitív – Érték szerinti másolás (Copy by Value)
Amikor egy primitív változót átadsz egy másiknak, a rendszer a tényleges értéket másolja le. A két változó teljesen független marad.

```javascript
let a = 10;
let b = a; // b kap egy másolatot a 10-ről

b = 20; // b megváltozik, a VÁLTOZATLAN marad!

console.log(a); // 10
console.log(b); // 20
```

#### Referencia – Cím szerinti másolás (Copy by Reference)
Objektumok esetén a változó nem magát az objektumot tárolja, hanem egy mutatót (referenciát/memóriacímet), ami az objektumra mutat.

```javascript
let obj1 = { nev: "Péter" };
let obj2 = obj1; // obj2 UGYANARRA a memóriacímre mutat, mint obj1!

obj2.nev = "Károly"; // obj2-n keresztül módosítjuk a közös objektumot

console.log(obj1.nev); // "Károly" (obj1 is megváltozott!)
console.log(obj2.nev); // "Károly"
```

---

## 3. Típusellenőrzés JavaScriptben

A változók adattípusának megállapítására a `typeof` operátort használhatjuk.

```javascript
console.log(typeof 42);          // "number"
console.log(typeof "Szia");      // "string"
console.log(typeof true);        // "boolean"
console.log(typeof undefined);   // "undefined"
console.log(typeof Symbol());    // "symbol"
console.log(typeof 10n);         // "bigint"
console.log(typeof { a: 1 });    // "object"
console.log(typeof [1, 2, 3]);   // "object" (A tömb is objektum!)
console.log(typeof function(){});// "function"
```

### Critical Gotcha (Híres típusellenőrzési csapda)

```javascript
console.log(typeof null); // "object"  <-- JS történelmi hiba (bug)!
```
A `typeof null` eredménye `"object"`. Ez a JavaScript első verziójából fennmaradt hiba, amit a meglévő weboldalak kompatibilitása miatt nem javítottak ki.

#### Tömbök helyes ellenőrzése:
Mivel a `typeof []` eredménye `"object"`, tömbök azonosítására a következőt kell használni:
```javascript
Array.isArray([1, 2, 3]); // true
```

---

## 4. Típuskonverziók (Type Conversion & Coercion)

A típuskonverzió az a folyamat, amikor egy értéket egyik adattípusból a másikba alakítunk át.

### 4.1. Explicit (Kifejezett) konverzió
Amikor a fejlesztő szándékosan átalakítja az adattípust beépített függvények segítségével.

```javascript
// Számmá alakítás
let strNum = "123";
let num = Number(strNum); // 123
let parsedInt = parseInt("123.45", 10); // 123
let parsedFloat = parseFloat("123.45"); // 123.45

// Szöveggé alakítás
let szam = 456;
let str1 = String(szam); // "456"
let str2 = szam.toString(); // "456"

// Logikai értékké alakítás
let bool = Boolean(1); // true
```

---

### 4.2. Implicit (Rejtett) konverzió – Típuskényszerítés (Type Coercion)
Amikor a JavaScript automatikusan átalakítja az típusokat a műveletek elvégzéséhez.

#### A `+` operátor kettős szerepe (Összeadás vs Csatolás)
Ha a `+` operátor egyik oldala `string`, a JS a másik oldalt is `string`-gé konvertálja és összefűzi őket!

```javascript
console.log("5" + 2);  // "52" (String összefűzés)
console.log("5" - 2);  // 3    (A '-' operátor csak számmal működik, így a "5"-ből szám lesz!)
console.log("5" * "2"); // 10   (Mindkettő számmá alakul)
console.log(true + 1);  // 2    (true számmá alakul: 1)
console.log(false + 1); // 1    (false számmá alakul: 0)
```

---

### 4.3. Truthy és Falsy értékek

Amikor egy nem-boolean értéket logikai kontextusba helyezünk (pl. `if` feltételben), a JS átkonvertálja azt `true` vagy `false` értékké.

#### A pontosan 6 Falsy érték JavaScriptben:
Minden más érték **Truthy** (igaznak számít)!

1. `false`
2. `0` (és `-0`, `0n`)
3. `""` (üres string)
4. `null`
5. `undefined`
6. `NaN`

```javascript
// Példa Falsy értékre:
if ("") {
    console.log("Ez nem fut le, mert az üres string Falsy");
}

// Példa Truthy értékre:
if ("0") { // Figyelem! A nem üres string Truthy akkor is, ha "0"-t tartalmaz!
    console.log("Ez lefut!");
}

if ([]) { // Figyelem! Az üres tömb és objektum is Truthy!
    console.log("Az üres tömb is Truthy!");
}
```

---

## 5. Egyenlőségvizsgálat: `==` vs `===`

JavaScriptben kétféle egyenlőség operátor létezik:

- **`==` (Laza egyenlőség / Loose equality):** Típuskényszerítést (implicit konverziót) hajt végre az összehasonlítás előtt, ha a típusok eltérnek.
- **`===` (Szigorú egyenlőség / Strict equality):** Nem végez típuskonverziót. Csak akkor igaz, ha az **érték** és a **típus** is megegyezik.

```javascript
console.log(5 == "5");   // true  (A string "5" számmá konvertálódik)
console.log(5 === "5");  // false (Eltérő típusok: number vs string)

console.log(0 == false);  // true
console.log(0 === false); // false

console.log(null == undefined);  // true  (Történelmi kivétel a == esetén)
console.log(null === undefined); // false
```

> **Aranyszabály:** Mindig a szigorú egyenlőséget (`===` és `!==`) használd a váratlan típuskonverziós hibák elkerülésére!

---

## 6. Gyakori csapdák és érdekességek

### 1. `NaN` önmagával sem egyenlő
```javascript
console.log(NaN === NaN); // false!

// Helyes ellenőrzés:
console.log(Number.isNaN(NaN)); // true
```

### 2. Konstans objektumok módosíthatósága
A `const` használata megakadályozza a **változó újbóli hozzárendelését**, de **nem teszi fagyasztottá/módosíthatatlanná az objektum tartalmát**!

```javascript
const user = { nev: "Péter" };

// Ez ENGEDÉLYEZETT (a tulajdonság módosítása):
user.nev = "Gábor"; 
console.log(user.nev); // "Gábor"

// Ez HIBA (újraértékadás):
// user = { nev: "Mária" }; // TypeError: Assignment to constant variable.
```

---

## 7. Önelőnyőrző Kvíz és Gyakorlatok

Próbáld meg kitalálni az alábbi kifejezések eredményét a kód lefuttatása nélkül!

```javascript
// 1. Kérdés
let x = "10";
let y = 5;
console.log(x + y); // ?

// 2. Kérdés
console.log(typeof []); // ?

// 3. Kérdés
let a = { val: 1 };
let b = a;
a.val = 2;
console.log(b.val); // ?

// 4. Kérdés
console.log(Boolean("false")); // ?

// 5. Kérdés
const arr = [1, 2, 3];
arr.push(4);
console.log(arr); // ?
```

<details>
<summary><b>👉 Kattints ide a megoldásokért</b></summary>

1. **`"105"`** — A `+` operátor összefűzi a szöveget és a számot (`string` kimenet).
2. **`"object"`** — A tömbök objektumnak számítanak a `typeof` szerint.
3. **`2`** — Referencia szerinti másolás történt, mindkét változó ugyanarra az objektumra mutat.
4. **`true`** — Bármilyen nem üres string Truthy értéknek számít (függetlenül a tartalmától)!
5. **`[1, 2, 3, 4]`** — A `const` tömb tartalma módosítható (`push`), csak maga a tömb változója nem rendelhető újra.

</details>

---

## 8. Összefoglaló Csekklista

- [ ] Használj `const`-ot alapértelmezetten, `let`-et pedig ha változik az érték.
- [ ] Kerüld a `var` használatát a blokkszintű hatókör megsértése miatt.
- [ ] Ismerd a 7 primitív típust: `Number`, `String`, `Boolean`, `Undefined`, `Null`, `Symbol`, `BigInt`.
- [ ] Ne feledd: A primitívek **érték szerint**, az objektumok **referencia szerint** működnek.
- [ ] Figyelj a `typeof null === "object"` történelmi hibára.
- [ ] Használj `Array.isArray()`-t a tömbök ellenőrzésére.
- [ ] Mindig `===` és `!==` operátorokat használj a `==` és `!=` helyett!
