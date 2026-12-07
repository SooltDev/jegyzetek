# JSON ÚTMUTATÓ ÉS OKTATÓI PUSKA

> Átfogó segédanyag JavaScriptet tanulók számára — Elmélet, Szintaxis, XML vs JSON és Cheat Sheet  
> **Hivatalos szabvány:** A pontos és részletes szabványleírás elérhető a [json.org/json-hu.html](https://www.json.org/json-hu.html) oldalon.

---

## 1. Mi az a JSON, mire használjuk és honnan ered?

### Pontosan mire használjuk?
* **Webes API-k & Adatcsere:** A böngésző (Client) és a szerver (Backend) közötti adatátvitel standard formátuma (pl. `fetch()`, REST API-k).
* **Konfigurációs fájlok:** Projektbeállítások és függőségek tárolása (pl. `package.json`, `tsconfig.json`).
* **Böngészős adattárolás:** Komplex adatok elmentése a böngészőben (`localStorage`, `sessionStorage`).
* **NoSQL Adatbázisok:** Modern adatbázisok (pl. MongoDB) JSON-szerű formátumban tárolják a dokumentumokat.

### Eredet & Miért a JS volt az ihlető?
* **Eredete:** Douglas Crockford határozta meg a 2000-es évek elején (2001 körül). Célja egy minimális, ember által is könnyen olvasható adatformátum megalkotása volt.
* **Miért a JS volt az ihlető?** A JS objektum-literál (`{ key: value }`) szintaxisa rendkívül tömör volt. Crockford felismerte, hogy ha ennek a szintaxisnak a szigorított, biztonságos részhalmazát szabványosítják, az tökéletes univerzális adatformátummá válik.

---

## 2. Szerializálás és Deszerializálás (Adatfolyam a hálózaton)

> **Szerializálás (Serialization):** Az a folyamat, amely során a memóriában lévő élő adatszerkezetet (JS objektumot, tömböt) egy folytonos, átvihető szöveges karakterlánccá (stringgé) alakítunk át (`JSON.stringify()`).
>
> **Deszerializálás (Deserialization):** A szerializáció ellentéte. A fogadott szöveges JSON stringet újra élő, memóriabeli adatszerkezetté (JS objektummá/tömbbé) alakítjuk vissza (`JSON.parse()`).

### Miért elengedhetetlen ez a két folyamat?
A hálózat (HTTP protokoll) és a fájlrendszerek kizárólag bájtsorozatokat/szöveges karaktereket tudnak továbbítani. Nem lehet memóriacímeket vagy élő objektum-referenciákat átdobni a hálózaton! 

* **Küldéskor:** Élő objektum ➔ `JSON.stringify()` ➔ JSON String (áthalad a hálózaton).
* **Fogadáskor:** JSON String ➔ `JSON.parse()` ➔ Élő objektum (futtatható benne a kód).

---

## 3. XML vs. JSON – Miért győzött a JSON?

A JSON megjelenése előtt az XML (*eXtensible Markup Language*) volt a standard adatátviteli formátum (innen az *AJAX* kifejezésben az 'X'). A JSON gyorsan kiszorította az XML-t az alábbi okok miatt:

| Jellemző | XML (eXtensible Markup Language) | JSON (JavaScript Object Notation) |
| :--- | :--- | :--- |
| **Szintaxis & Méret** | Verbózus, nehézkes. Nyitó és záró tagek kellenek:<br>`<user><name>Anna</name></user>` | Tömör, minimális overhead:<br>`{"name": "Anna"}` (kisebb fájlméret, gyorsabb átvitel). |
| **Adattípusok** | Mindent szövegként (string) kezel. A számokat és booleant külön konvertálni kell. | Natív típusok: String, Number, Boolean, Null, Array, Object. |
| **Feldolgozás (Parsing)** | Bonyolult DOM parser szükséges, lassabb és memóriaigényesebb. | A legtöbb nyelvben szupergyors, natív parser támogatja. JS-ben natív egy lépés. |
| **Adatstruktúra** | Fa/Dokumentum struktúra (attribútumok vs elemek keveredhetnek). | Közvetlenül leképezhető a nyelvek Key-Value (Hash/Dict) és Array szerkezeteire. |

---

## 4. Miért szigorúak a szabályok? (A tiltott elemek miértje)

A JSON nem JavaScript kód, hanem egy **nyelvfüggetlen univerzális adatleíró szabvány**, amit Python, PHP, C++, Java, Rust és C# is feldolgoz.

### Tiltott elemek & Miértjük
* **`undefined`** ❌ — **Miért tiltott?** JS-specifikus fogalom. A PHP-ban `null`, Pythonban `None` van. Más nyelvek nem értik.
* **`NaN` & `Infinity`** ❌ — **Miért tiltottak?** A lebegőpontos matematikai kivételeket sok nyelv parsere nem tudja adatként kezelni.
* **Függvények** ❌ — **Miért tiltottak?** A függvény *futtatható kód (logika)*, nem adat. Kód átküldése hálózaton óriási biztonsági kockázat (RCE).

### Szintaktikai szigorúság okai
* **Kommentek hiánya** ❌ — **Miért tiltott?** A JSON célja a maximális adatátviteli sebesség. A kommentek lassítanák a parsert.
* **Dupla idézőjel (`"`)** ❌ — **Miért kötelező?** Az egységes dupla idézőjel miatt a parser logikája végtelenül egyszerű és gyors minden nyelvben.
* **Trailing comma** ❌ — **Miért tiltott az utolsó vessző?** A lezáró vessző elhagyása egyértelművé teszi a tömb/objektum végét.

---

## 5. JSON Cheat Sheet (Diák Puska)

| Kategória | Érvényes Szintaxis ✅ | Érvénytelen Szintaxis ❌ |
| :--- | :--- | :--- |
| **Kulcsok (Keys)** | `"age": 25` (Kötelező dupla idézőjel) | `age: 25` vagy `'age': 25` |
| **Szövegek (Strings)** | `"city": "Pécs"` | `'city': 'Pécs'` (Egyes idézőjel tiltott!) |
| **Utolsó vessző** | `[1, 2, 3]` | `[1, 2, 3,]` (Trailing comma tiltott!) |
| **Adattípusok** | String, Number, Boolean, Null, Array, Object | Function, undefined, NaN, Date object |

---

## 6. JavaScript Metódusok Részletesen

### 6.1. Szerializálás: `JSON.stringify(value, replacer, space)`

#### 1. Paraméter: `value`
A konvertálandó JavaScript objektum, tömb vagy primitív érték.

#### 2. Paraméter: `replacer` (Szűrő vagy Transzformátor)
Meghatározza, mely mezők kerüljenek a JSON-ba, vagy hogyan módosuljanak az értékek.

* **A) Tömbként (`Array`) — Whitelist szűrő:**  
  Kizárólag a tömbben felsorolt kulcsok kerülnek bele az eredménybe.

  ```javascript
  const user = { id: 101, name: "Anna", pass: "secret123", email: "anna@test.com" };

  // Csak a 'name' és 'email' mezők megtartása:
  const json = JSON.stringify(user, ["name", "email"]);
  console.log(json); // '{"name":"Anna","email":"anna@test.com"}'
  ```

* **B) Függvényként (`Function`) — Dinamikus szűrés és átalakítás:**  
  Minden `(key, value)` párra lefut. Ha `undefined`-ot ad vissza, az a kulcs teljesen kimarad a JSON-ból.

  ```javascript
  const user = { name: "Zsolt", pass: "12345", role: "admin", age: 30 };

  const json = JSON.stringify(user, (key, value) => {
    if (key === "pass") return undefined; // Jelszó kiszűrése
    if (typeof value === "string") return value.toUpperCase(); // Szövegek nagybetűsítése
    return value;
  });

  console.log(json); // '{"name":"ZSOLT","role":"ADMIN","age":30}'
  ```

#### 3. Paraméter: `space` (Formázás / Pretty Print)
A JSON olvashatóságáért (behúzásért) felelős.

* **A) Számként (`Number`):**  
  A megadott számú szóköz lesz a behúzás mértéke (maximum 10 lehet).

  ```javascript
  const data = { title: "Teszt", tags: ["js", "json"] };

  console.log(JSON.stringify(data, null, 2));
  /* Output:
  {
    "title": "Teszt",
    "tags": [
      "js",
      "json"
    ]
  }
  */
  ```

* **B) Sztringként (`String`):**  
  A megadott karaktersorozatot (pl. tabulátort `"\t"`) használja behúzásként.

  ```javascript
  // Tabulátoros behúzás:
  JSON.stringify(data, null, "\t");

  // Egyedi karakteres behúzás:
  JSON.stringify(data, null, "---");
  ```

---

### 6.2. Deszerializáció: `JSON.parse(text, reviver)`

A `JSON.parse()` a kapott JSON karakterláncot konvertálja vissza JavaScript objektummá.

#### Alapvető használat és hibakezelés (`try...catch`)
Mivel a hibás JSON string szintaktikai hibát (`SyntaxError`) dob és leállítja a JS futását, a `JSON.parse()` használata **mindig `try...catch` blokkot igényel**:

```javascript
const rawJson = '{"name":"Anna","age":22}';

try {
  const user = JSON.parse(rawJson);
  console.log(user.name); // "Anna"
} catch (error) {
  console.error("Érvénytelen JSON formátum!", error.message);
}
```

#### Opcionális paraméter: `reviver` (Függvény)
A `JSON.stringify()` replacer metódusának az ellentéte. Lehetővé teszi, hogy az adatokat a visszaalakítás pillanatában módosítsuk (például ISO dátum stringekből valódi JS `Date` objektumokat hozzunk létre):

```javascript
const jsonWithDate = '{"title":"Esemény","date":"2026-07-29T12:00:00.000Z"}';

const parsedData = JSON.parse(jsonWithDate, (key, value) => {
  // Ha a szöveg ISO dátum formátumú, konvertáljuk Date objektummá:
  if (key === "date") return new Date(value);
  return value;
});

console.log(parsedData.date.getFullYear()); // 2026 (Valódi Date objektum!)
```

---

### Quick Checklist — "Miért hibás a JSON-om?"
* [ ] Minden kulcson és szövegen **dupla idézőjel** (`"`) van?
* [ ] Törölted az utolsó elem mögül a felesleges vesszőt?
* [ ] Nincs a fájlban semmilyen komment (`//` vagy `/* */`)?
* [ ] Nem használtál `undefined`-ot vagy függvényt?
* [ ] A `JSON.parse()` valid stringet kapott, nem `undefined`-ot?

---

## 7. Javasolt Oktatási Tematika (Tanári Óraterv)

1. **Koncepció (15 p):** Memóriabeli objektum vs. hálózati JSON string. Szerializálás és deszerializálás fogalma.
2. **Szintaxis (20 p):** Dupla idézőjel szabálya, támogatott vs. tiltott típusok, miért nyelvfüggetlen.
3. **JS Integráció (20 p):** `JSON.stringify()` (replacer, space) és `JSON.parse()` (try...catch, reviver).
4. **Használat (15 p):** API-k (`fetch`), `localStorage`, és `package.json` bemutatása.
5. **Gyakorlás (20 p):** Hibás JSON kódok javítása, mini localStorage-os to-do projekt.
