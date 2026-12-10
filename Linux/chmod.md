# A `chmod` parancs használata és működése

A **`chmod`** a Linux és Unix-alapú rendszerek egyik legalapvetőbb parancsa: a neve a **ch**ange **mod**e (mód/jogosultság megváltoztatása) kifejezésből ered. Arra szolgál, hogy beállítsd, **ki mit csinálhat** egy fájllal vagy mappával (olvashatja, írhatja vagy végrehajthatja-e).

---

## 1. A számok jelentése és sorrendje (Oktális jelölés)

Amikor a `chmod` után számokat látsz (például `chmod 755 script.sh`), a számok **három különálló felhasználói csoportra** vonatkoznak, pontosan ebben a sorrendben:

-  **1. szám:** **Tulajdonos** (*User / Owner*) – a fájl létrehozója vagy birtokosa.
-  **2. szám:** **Csoport** (*Group*) – az a felhasználói csoport, ahová a fájl tartozik.
-  **3. szám:** **Mindenki más** (*Others / World*) – mindenki, aki nem a tulajdonos és nem tagja a csoportnak.

### Honnan jönnek a számok?

Minden egyes joghoz egy bináris értéket (számot) rendel a rendszer:

| Jogosultság | Betűjeles kód | érték | Mit jelent? |
| :--- | :---: | :---: | :--- |
| **Olvasás** (*Read*) | `r` | **4** | Megtekinthető a fájl tartalma / listázható a mappa |
| **Írás** (*Write*) | `w` | **2** | Módosítható, törölhető a fájl / hozhatók létre benne új fájlok |
| **Végrehajtás** (*Execute*) | `x` | **1** | Futtatható mint program/script / beléphető a mappa |
| **Nincs jog** | `-` | **0** | Semmilyen hozzáférés |

A számokat **összeadással** képezzük:
* **7** = `4 + 2 + 1` → Olvasás + Írás + Végrehajtás (`rwx`)
* **6** = `4 + 2 + 0` → Olvasás + Írás (`rw-`)
* **5** = `4 + 0 + 1` → Olvasás + Végrehajtás (`r-x`)
* **4** = `4 + 0 + 0` → Csak olvasás (`r--`)
* **0** = `0 + 0 + 0` → Semmilyen jog (`---`)

> **Példa:** `chmod 755 program.sh`
> * **Tulajdonos (7):** `4+2+1` → teljes jog (`rwx`)
> * **Csoport (5):** `4+0+1` → olvashatja és futtathatja (`r-x`)
> * **Más (5):** `4+0+1` → olvashatja és futtathatja (`r-x`)

---

## 2. A szimbolikus jelölés: Mit jelent a `+x`?

A számok helyett használhatsz betűket és jeleket is (ezt hívják szimbolikus jelölésnek).

A szimbolikus parancs felépítése: `chmod [ki] [művelet] [milyen jog] [fájlnév]`

* **Ki?**
  * `u` (*User*): Tulajdonos
  * `g` (*Group*): Csoport
  * `o` (*Others*): Mindenki más
  * `a` (*All*): Mindenki (ha elhagyod a betűt, ez az alapértelmezett)
* **Milyen jog?**
  * `r` (olvasás), `w` (írás), `x` (végrehajtás)

A **`chmod +x script.sh`** azt jelenti: **„Mindenkinek (`a`) adj hozzá (`+`) végrehajtási (`x`) jogot.”**

---

## 3. Miért `+` jel, és mi a különbség a kötőjel (`-`) és a plusz (`+`) között?

Itt két teljesen eltérő dolgot kell megkülönböztetni a parancssorban:

### A) A parancs saját kapcsolói (Flags / Options) → Kötőjel (`-`)
A Linux parancsok beállításait/kapcsolóit szinte mindig kötőjellel adjuk meg. A `chmod`-nak is vannak ilyenei:
* **`-R`** (*Recursive*): A megadott jogot a mappa **összes almappájára és fájljára** érvényesíti.
  ```bash
  chmod -R 755 mappa/
  ```
* **`-v`** (*Verbose*): Részletesen kiírja a konzolra, hogy mit módosított.
  ```bash
  chmod -v 755 file.txt
  ```
* **`-c`** (*Changes*): Csak a tényleges módosításokról ad visszajelzést.

### B) A jogosultsági operátorok → `+`, `-`, és `=`
A `+x` vagy `-w` kifejezések **nem a parancs kapcsolói**, hanem a jogosultsági művelet leírása. Itt a jeleknek **matematikai/logikai jelentésük** van:

* **`+` (Hozzáadás):** Megadja az adott jogot úgy, hogy a **többi meglévő jogot bántatlanul hagyja**.
  ```bash
  chmod +x script.sh  # Megmarad az olvasási/írási jog, kiegészül a futtatási joggal
  ```
* **`-` (Elvétel / Megvonás):** Elveszi az adott jogot a meglévőktől.
  ```bash
  chmod -w adat.txt   # Elveszi az írási jogot (írásvédettté teszi), de az olvasási jog megmarad
  ```
* **`=` (Pontos beállítás):** Pontosan azzá teszi a jogot, amit megadsz, és **minden mást felülír/töröl**.
  ```bash
  chmod u=rw adat.txt # A tulajdonosnak pontosan olvasási és írási joga lesz (végrehajtási jog törlődik)
  ```

---

## 4. Összefoglaló példa egyben

```bash
chmod -R u+x,g-w mappa/
```

* **`-R`** *(kötőjellel az elején)*: **Parancs-kapcsoló** → Rekurzív végrehajtás (minden almappára és fájlra érvényes).
* **`u+x`** *(pluszjellel)*: **Jogosultság-művelet** → A tulajdonosnak (`u`) **adj hozzá** (`+`) végrehajtási (`x`) jogot.
* **`g-w`** *(kötőjellel a műveletben)*: **Jogosultság-művelet** → A csoporttól (`g`) **vedd el** (`-`) az írási (`w`) jogot.