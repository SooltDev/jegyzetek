# Git & GitHub Gyorstalpaló és Cheat Sheet

Webfejlesztés tanfolyam kezdőknek · HTML · CSS · JavaScript

> Ez a segédlet összefoglalja a legfontosabb fogalmakat, parancsokat és
> munkafolyamatokat. Nyomtasd ki, vagy tartsd nyitva egy második monitoron!

---

## 1. Alapfogalmak 

| Fogalom               | Mit jelent egyszerűen?                                                |
| --------------------- | --------------------------------------------------------------------- |
| **Git**               | A gépeden futó "időgép": minden fontos állapotot elment a projektből. |
| **GitHub**            | Online tárhely és közös munkatér a Git tárolóidnak.                   |
| **Repository (repo)** | A projekt mappája + a teljes változástörténete.                       |
| **Commit**            | Mentési pont (checkpoint) egy érthető üzenettel.                      |
| **Push**              | A helyi commitjaid felküldése GitHubra.                               |
| **Pull**              | A friss változat letöltése GitHubról a gépedre.                       |
| **Clone**             | A teljes repo letöltése GitHubról a gépedre.                          |
| **Branch (ág)**       | Párhuzamos munkavonal: biztonságos kísérletezéshez.                   |
| **Pull Request (PR)** | Kérelem: "nézd át a munkámat és olvaszd be!"                          |

---

## 🛠️ 2. Egyszeri beállítások (csak az első alkalommal)

Nyisd meg a terminált (Windows: *Git Bash* / *Command Prompt*, Mac/Linux: *Terminal*)!

**Git beállítása (ki vagy te?):**

```bash
git config --global user.name "A Te Neved"
git config --global user.email "a.te.emailled@example.com"
```

Ellenőrzés:

```bash
git config --global user.name
git config --global user.email
```

**A tanfolyami repo letöltése (klónozás):**

```bash
# Lépj abba a mappába, ahová a projektet szeretnéd
cd Dokumentumok/tanfolyam

# Töltsd le a repót
git clone https://github.com/oktato/webfejlesztes-tanfolyam.git

# Lépj be a letöltött mappába
cd webfejlesztes-tanfolyam
```

---

## 🔄 3. A napi rutin (ezt használod a legtöbbször)

Mielőtt bármit módosítasz, **mindig** frissítsd a repót!

1. **Frissítés (sync le):**
   ```bash
   git pull
   ```
2. **Munka:** módosítod a HTML/CSS/JS fájlokat (pl. VS Code-ban).
3. **Ellenőrzés:**
   ```bash
   git status
   ```
   *(Piros = még nincs előkészítve, zöld = commitra kész.)*
4. **Kijelölés (staging):**
   ```bash
   git add .
   ```
   *(A pont = minden módosított fájl. Egy fájl: `git add index.html`)*
5. **Mentés (commit):**
   ```bash
   git commit -m "Rövid, érthető leírás a módosításról"
   ```
6. **Feltöltés (sync fel):**
   ```bash
   git push
   ```

> **Jó commit üzenet:** "Navigációs menü stílusának javítása"
> ❌ **Rossz commit üzenet:** "javítás", "asdf", "kész"

---

## 📝 4. Házi feladat leadása (ipari standard: Fork + Pull Request)

**1. Fork:** a feladat repó GitHub oldalán kattints a **Fork** gombra → létrejön a saját másolatod a te fiókod alatt.

**2. A saját forkod klónozása:**

```bash
git clone https://github.com/A_TE_FIOKOD/feladat-repo.git
cd feladat-repo
```

**3. Saját munkavonal (branch) létrehozása:**

```bash
git switch -c hazi-01-vezeteknev-keresztnev
```

**4. Dolgozz, ments, tölts fel:**

```bash
git add .
git commit -m "Házi 01: első weboldal elkészült"
git push -u origin hazi-01-vezeteknev-keresztnev
```

**5. Pull Request:** a GitHub-on a forkod oldalán kattints a **"Compare & pull request"** gombra, és küldd el. Az oktató itt nézi át és kommenteli a kódodat (code review).

---

## 5. Mentőöv (ha valami elromlott)

Ne pánikolj! Először mindig:

```bash
git status
```

**"Elrontottam egy fájlt, még NEM commitoltam, vissza akarom a régit:"**

```bash
git restore index.html
```

> [!WARNING]
>
> ez végleg eldobja a fájl nem commitolt módosításait!

**"Commitoltam, de rossz volt – visszavonás:"**

```bash
git revert HEAD
git push
```

**"Hol tartok? Mik voltak a mentési pontjaim?"**

```bash
git log --oneline --graph --decorate
```

**"Nem abban a mappában vagyok?"**

```bash
cd webfejlesztes-tanfolyam
```

---

## 6. Az 5 arany szabály

1. **Pull first!** Mindig `git pull`, mielőtt kódolni kezdesz.
2. **Kis lépések:** gyakran commitolj, érthető üzenetekkel.
3. **Tiszta kezek:** jelszót, API kulcsot, `.env` fájlt SOHA ne commitolj.
4. **Kuka:** a `node_modules/` mappát nem commitoljuk (`.gitignore` kezeli).
5. **Szentély:** a `.git` rejtett mappát soha ne töröld és ne módosítsd kézzel!

---

## 📌 Gyors puskaponty

```bash
git --version                          # Git telepítve van-e?
git clone <repo-url>                   # repo letöltése
git pull                               # frissítés letöltése
git status                             # mi változott?
git add .                              # minden módosítás előkészítése
git add <fájl>                         # egy fájl előkészítése
git commit -m "üzenet"                 # mentési pont létrehozása
git push                               # feltöltés GitHubra
git log --oneline --graph --decorate   # történet megtekintése
git restore <fájl>                     # nem commitolt módosítás eldobása
git revert HEAD                        # utolsó commit visszavonása
git switch -c <ág-neve>                # új branch létrehozása
git switch main                        # vissza a fő ágra
```