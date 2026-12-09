# Markdown Referencia Útmutató

**Mi is az a MarkDown?**

Biztos mindannyiótok találkozott már Githubon fellehető dokumentációval `readme.MD` tartalommal. Ezek olyan szöveges fájlok, melyek egyszerű, bárki számára megjegyezhető, szintaxissal rendelkeznek, s melyeket a MarkDown értelmező, formázva jelenít meg. 

Ilyen például a github felülete. Ebben a segédlet könyvtárban például csak `md` fájlok vannak, és lám milyen szépen formázottan jelennek meg.

_A Markdown tehát egy könnyűsúlyű jelölőnyelv,‪ ami lehetővé teszi,‭ hogy sima szövegben írj formázott tartalmat – úgy, hogy nyersen is olvasható marad,︌ renderelve pedig szépen néz ki.⁬_

Az alábbiakban, ennek szintaxisát gyűjtöttem össze, hogy ha valami nem jut eszembe, legyen hova fordulnom, ami kéznél is van :)

> [!NOTE]
> Ma már különösen fontos a **markdown** ismerete, hiszen, sok népszerű közösségi üzenőfelület is a **markdown** szintaxist használja. Ilyen például a **Slack** vagy a **Discord** felülete is. Így ha egy idézetet, listát, vagy címsort, netalán tán félköveér betűvel szeretnél írni, akkor ezt kizárólag a **markdown** szintaxissal tudod megtenni.

Ez a jegyzet összefoglalja a szabványos Markdown szintaxist, valamint a leggyakoribb platformok (Obsidian, GitHub, Discord, Slack) sajátosságait és korlátait.

---


## 1. Általános Markdown (Szabványos)

  

Ez az alap, ami a legtöbb helyen (így Obsidianban is) következetesen működik.

  

- **Címsorok**: `# Címsor 1`, `## Címsor 2`, `### Címsor 3`, `### Címsor 4`

- **Félkövér**: `**szöveg**` vagy `__szöveg__`

- **Dőlt**: `*szöveg*` vagy `_szöveg_`

- **Áthúzott**: `~~szöveg~~`

- **Rendezetlen lista**: `- elem` vagy `* elem`

- **Rendezett lista**: `1. elem`, `2. elem`

- **Link**: `[Megjelenő szöveg](https://pelda.hu)`

- **Kép**: `![Alt szöveg](https://pelda.hu/kep.jpg)`

- **Inline kód**: `` `kód` ``

- **Kódblokk**: 
````markdown ```bash git status git add . git commit -m "Frissítés" ```

---

  ```
- **Idézet**: `> Ez egy idézet szöveg.`
- **Vízszintes elválasztó vonal**: `---`
- **Táblázat**:
  ```markdown
  | Fejléc 1 | Fejléc 2 |
  | -------- | -------- |
  | Adat 1   | Adat 2   |
  ```

Eredmény:

| Fejléc 1 | Fejléc 2 |
| -------- | -------- |
| Adat 1   | Adat 2   |
  
---

## 2. Obsidian specifikus dolgok

Az Obsidian a szabványos Markdownra épít, de kiterjeszti azt a helyi fájlok kezelésére.

- **Belső hivatkozás (Wikilink)**: `[[Jegyzet címe]]`
- **Álneves hivatkozás**: `[[Jegyzet címe|Megjelenő szöveg]]`
- **Hivatkozás fejezetre**: `[[Jegyzet címe#Fejezet neve]]`
- **Beágyazás (Transclusion)**: `![[Kép.png]]` vagy `![[Jegyzet címe]]` (megjeleníti a tartalmat a jelenlegi jegyzetben).
- **Címkék**: `#címke` vagy `#többszintű/címke` (szóköz nélkül).
- **Frontmatter (YAML)**: A fájl legtetején, metaadatok tárolására.
  ```yaml
  ---
  title: Markdown Jegyzet
  date: 2026-12-10
  tags: [referencia, obsidian]
  ---
  ```
- **Callouts (Figyelmeztető dobozok)**:
  ```markdown
  > [!info] Információ
  > Ez egy kék információs doboz.
  
  > [!warning] Figyelem
  > Ez egy sárga figyelmeztető doboz.
  ```
  *(További típusok: `note`, `tip`, `danger`, `quote`, stb.)*

---

## 3. GitHub specifikus dolgok (GFM - GitHub Flavored Markdown)

A GitHub kiterjeszti a szabványos Markdownt a fejlesztői munkafolyamatok támogatására.

- **Feladatlisták (Task lists)**:
  ```markdown
  - [ ] Ez egy elvégzendő feladat
  - [x] Ez egy elvégzett feladat
  ```
- **Hivatkozások**: `@felhasználónév` (említés), `#123` (issue vagy PR hivatkozás).
- **Lábjegyzetek**:
  ```markdown
  Ez a szöveg tartalmaz egy hivatkozást[^1].
  
  [^1]: Ez a lábjegyzet szövege, ami az oldal alján jelenik meg.
  ```
- **Összecsukható szakaszok** (HTML alapú):
  ```html
  <details>
  <summary>Kattints a részletekért</summary>
  Ez a tartalom alapértelmezetten rejtve van.
  </details>
  ```
- **Kódblokk fájlnévvel**: ````python title="script.py"` (a kód felett megjeleníti a fájlnevet).
- **GitHub Alerts**: Hasonló az Obsidian calloutjaihoz, mostanra a GitHub is támogatja:
  ```markdown
  > [!NOTE]
  > Hasznos információ a README-ben.
  > [!WARNING]
  > Fontos figyelmeztetés.
  ```

---

## 4. Discord korlátai (Markdown üzeneteknél)

A Discord chatfelülete erősen korlátozza a hagyományos Markdownt a biztonsági és felületi okok miatt.

- ❌ **Nincs egyéni szövegű link**: A `[szöveg](url)` szintaxis **nem működik**. Csak a nyers URL illeszthető be, ami automatikusan előnézeti kártyát (embed) generálhat.
- ❌ **Nincs képbemutatás szintaxissal**: A `![]()` nem működik. Képeket csak fájlként (drag-and-drop) lehet feltölteni.
- ❌ **Nincsenek táblázatok**: A `|` karakterekkel próbálkozni felesleges, nem renderelődik táblázatként.
- ⚠️ **Címsorok**: A `# `, `## `, `### ` mostanra már támogatott, de **csak vizuális** (nagyobb betűméret), nem hoz létre horgonyt (anchor) vagy tartalomjegyzéket.
- ✅ **Ami jól működik**: `**félkövér**`, `*dőlt*`, `~~áthúzott~~`, `__aláhúzott__`, `` `kód` ``, ` ```kódblokk``` `, `>` (idézet).
- 💡 **Discord specifikus bónusz**: Dinamikus időbélyegek, pl. `<t:1700000000:R>` (relatív időt mutat, pl. "2 hónapja"), vagy `<t:1700000000:F>` (teljes dátum és idő).

---

## 5. Slack korlátai

A Slack Markdown támogatása nagyon alapvető, és több helyen **szándékosan eltér** a szabványos szintaxistól.

- ⚠️ **Félkövér**: `*szöveg*` (a szabványos `**` helyett egyetlen csillag!).
- ⚠️ **Dőlt**: `_szöveg_`
- ⚠️ **Áthúzott**: `~szöveg~` (a szabványos `~~` helyett egyetlen tilde!).
- ❌ **Nincsenek címsorok**: A `#` karakter nem csinál semmit, vagy sima szövegként jelenik meg.
- ❌ **Nincsenek táblázatok**.
- ⚠️ **Linkek**: Nem a szabványos `[szöveg](url)` formátumot használja, hanem a saját szintaxisát: `<https://pelda.hu|Kattints ide>`.
- ✅ **Kódblokkok**: `` ` `` és ` ``` ` működik (a ` ``` ` után érdemes nyelvet megadni a szintaxis kiemeléshez).
- ⚠️ **Listák**: A `-` vagy `*` működik, de a Slack gyakran automatikusan a saját, kattintható listaelem-megjelenítésére cseréli őket, ami néha zavaró lehet másolásnál.
- ✅ **Idézet**: `>` működik.

---

