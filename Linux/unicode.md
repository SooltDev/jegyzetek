# Unicode gépelés linux alatt.

gyakran előfordul, hogy speciális szimbólumokat emojikat szeretnénk egy szövegbe írni, hiszen ezeket már minden operációs rendszer tudja és ismeri, mivel szabványokról van szó.
Ez azt jelenti, hogy ugyan az alatt kód alatt, ugyan az a szimbólum jelenik meg minden oprendszerben.

Linux alatt két nagyszerű lehetőség is van.
#### 1. Grafikus felület

A menüben egyszerűen csak el kell kezdeni gépelni, hogy `karaktertábla` majd **Enter**
Egy nagyon szimpatikus felületen ki tudjuk keresni a megfelelő szimbólumot/karaktert/emojit. 

Majd innen ki lehet másolni, vagy a **2.** pontban jelölt módon alkalmazni kódbeírással.

#### 1. Gépeléssel

> [!NOTE]
> Az alábbi megoldás bármilyen felületen működik Linux alatt, ahova szöveget lehet írni!

Unicode gépelésének bekapcsolásáhoy nyomd meg a `Ctrl+Shift+U` billentyűkombinációt. Ekkor megjelenik egy u̲ (aláhúzott u) ez jelzi, hogy unicode módban vagyunk. Ebben az állapotban be kell gépelnünk a kivánt karakter kódját, és megnyomni az `Enter` billentyűt. Ekkor kilépünk a unicode gépelési módból, és megjelenik a kívánt karakter.

A folyamat lépései:
1. Legnyomjuk a `Ctrl+Shift+U` billentyűket, majd felengedjük őket.
2. Megjelenik az u̲
3. Gépelünk. Általában 4 karakter egy kód: u̲1FAE3 és `Enter`
4. Eredmény: 🫣

> [!NOTE]
> Elsőre furcsának/szokatlannak tűnhet, de ha megszokja ay ember, szinte nem is akar máshogyan unicode karaktereket elővarázsolni.  😉 

#### Az alábbiakban egy pár másolható karaktert mutatok be.

## ✍️ Írásjelek, tipográfia

| Jel   | Név / mire jó                                  | Kód                      |
| ----- | ---------------------------------------------- | ------------------------ |
| –     | rövid gondolatjel (en dash, intervallum: 5–10) | U+2013                   |
| —     | hosszú gondolatjel (em dash, közbevetés)       | U+2014                   |
| …     | három pont (ellipsis)                          | U+2026                   |
| •     | felsorolásjel (bullet)                         | U+2022                   |
| ‣     | háromszög felsorolásjel                        | U+2023                   |
| ·     | középső pont (elválasztó)                      | U+00B7                   |
| „ ”   | magyar külső idézőjel                          | U+201E / U+201D          |
| » «   | magyar belső idézőjel                          | U+00BB / U+00AB          |
| ’     | tipográfiai aposztróf                          | U+2019                   |
| §     | paragrafus (szakaszjel)                        | U+00A7                   |
| ¶     | bekezdésjel (pilcrow)                          | U+00B6                   |
| †     | lábjegyzet-jelölő (dagger)                     | U+2020                   |
| © ® ™ | copyright, védjegy                             | U+00A9 / U+00AE / U+2122 |
## ☑️ Pipák, jelölőnégyzetek

| Jel | Név / mire jó        | Kód    |
| --- | -------------------- | ------ |
| ☐   | üres jelölőnégyzet   | U+2610 |
| ☑   | pipált négyzet       | U+2611 |
| ☒   | x-elt négyzet        | U+2612 |
| ✓   | pipa                 | U+2713 |
| ✔   | vastag pipa   | U+2714 |
| ✗   | x (szavazási)        | U+2717 |
| ✘   | vastag x             | U+2718 |
| ✅   | zöld pipa (emoji)    | U+2705 |
| ❌   | piros x (emoji)      | U+274C |
| ❎   | x négyzetben (emoji) | U+274E |

## → Nyilak

|Jel|Név / mire jó|Kód|
|---|---|---|
|← ↑ → ↓|alap irányok|U+2190–2193|
|↔ ↕|oda-vissza, fel-le|U+2194 / U+2195|
|⇒|következik, implikáció|U+21D2|
|⇔|ekvivalens, ha és csak ha|U+21D4|
|↩ ↪|vissza / tovább (válasz, továbbítás)|U+21A9 / U+21AA|
|➜|vastag jobbra nyíl|U+279C|
|⟶|hosszú jobbra nyíl|U+27F6|
|↻ ↺|ismétlés, frissítés (körbenyíl)|U+21BB / U+21BA|
|⇄|csere, oda-vissza folyamat|U+21C4|

## ⭐ Jelölők, kiemelések jegyzetekhez

|Jel|Név / mire jó|Kód|
|---|---|---|
|★ ☆|csillag (fontos / még nem)|U+2605 / U+2606|
|⚠|figyelmeztetés|U+26A0|
|❗ ❓|fontos / kérdés|U+2757 / U+2753|
|💡|ötlet|U+1F4A1|
|📌 📍|rögzített, kitűzött|U+1F4CC / U+1F4CD|
|📎 🔖|csatolmány / könyvjelző|U+1F4CE / U+1F516|
|● ○|teli / üres kör (állapotjelző)|U+25CF / U+25CB|
|■ □ ▪|teli / üres / kis négyzet|U+25A0 / U+25A1 / U+25AA|
|🔴 🟡 🟢|státusz: blokkolt / folyamatban / kész|U+1F534 / U+1F7E1 / U+1F7E2|
|█ ▓ ▒ ░|blokkok (haladásjelző: ███▒▒ 60%)|U+2588–2591|

## Matek, mértékegységek

|Jel|Név / mire jó|Kód|
|---|---|---|
|±|plusz-mínusz|U+00B1|
|× ÷|szorzás / osztás|U+00D7 / U+00F7|
|≈ ≠|közelítőleg / nem egyenlő|U+2248 / U+2260|
|≤ ≥|kisebb-egyenlő / nagyobb-egyenlő|U+2264 / U+2265|
|∞ √|végtelen / gyök|U+221E / U+221A|
|∑ π Δ|összeg / pi / delta (változás)|U+2211 / U+03C0 / U+0394|
|½ ¼ ¾|törtek|U+00BD / U+00BC / U+00BE|
|² ³ ⁿ|felső indexek (m², m³)|U+00B2 / U+00B3 / U+207F|
|° ′ ″|fok / perc / másodperc (szög)|U+00B0 / U+2032 / U+2033|
|µ ‰|mikro / ezrelék|U+00B5 / U+2030|

## Táblázat- és keretrajzolás

| Készlet            | Karakterek            |
| ------------------ | --------------------- |
| Egyszeres vonal    | ─ │ ┌ ┐ └ ┘ ├ ┤ ┬ ┴ ┼ |
| Vastag vonal       | ━ ┃                   |
| Dupla vonal        | ═ ║ ╔ ╗ ╚ ╝ ╠ ╣ ╦ ╩ ╬ |
| Lekerekített sarok | ╭ ╮ ╰ ╯               |

A fenti karakterekkel sima txt-ben szoktunk táblázatokat, folyamatokat készíteni. A könnyű hordozhatóság, és szövegtárolás miatt, sokszor az egyik legjobb választás a sima txt. Erre példa az alábbi szövegese álományrészlet.

```
┌──────────────┐
│   Táblázat   │
├──────┬───────┤        projekt/
│ Név  │ Érték │        ├── src/
├──────┼───────┤        │   └── main.js
│ alma │ 12    │        └── README.md
└──────┴───────┘

──────────── Teendők ────────────
[ ] Egy teendő
[-] Folyamatban lévő teendő
[ ] Másik teendő
[✓] Sikeresen elvégzett teendő
[✗] Sikertelenül zárúló teendő
─────────────────────────────────
```

> [!NOTE]
> Gyakran én is egy jegyzettömb (notepad) segítségével készítem a teendőim listáit, amikor gyorsan kell. A fenti listát azért is készítettem, hogy innen másolva egszerűen tudjam az egyes státuszú bejegyzéselőkéket másolni. Vagyis, ahogy az `előszóban` írtam, elsősorban egy segédlet magamnak 🙂 Az él vele, aki szeretne 🙂
## Smileys, emoji

| Kategória            | Karakterek           |
| -------------------- | -------------------- |
| Vidám                | 🙂 😀 😄 😂 😉 😊 😍 |
| Gondolkodó, semleges | 🤔 😐 😴 🙄          |
| Szomorú, mérges      | 🙁 😢 😭 😡 🤯       |
| Kézjelek             | 👍 👎 👏 🙏 💪 👀    |
| Szív, energia        | ❤️ 🔥 ✨ 🎉           |
| Jegyzet, munka       | 📝 📅 ⏰ 🔍 📚        |

---

**Gyorstipp:** `Ctrl+Shift+U`,‭ majd a kód hexa számjegyei,︅ végül Enter
Pl: `Ctrl+Shift+U` + `2014` + Enter = —

