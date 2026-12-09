# Az `apt` csomegkezelő

Linux alatt gyakran találkozunk egy program telepítése során csak egy-két parancssorral: 
```bash
sudo apt update
```
majd
```bash
sudo apt install package_name
```
És a `package_name` programot fel is telepítette a függőségekkel együtt. Ez azért lehetséges, mert a Linux un. csomagtárolókból szedi a programokat. Az első `sudo apt update` utasítás erre is mutat. Valójában frissíti a csomagtároló adatbázist, hogy a második `sudo apt install package_name` sor hatására a tárolókban fellehető legfrisebb verziót telepítse.

---

Az `apt` a Debian-alapú rendszerek (Debian, Ubuntu, Linux Mint…) csomagkezelője: programokat telepít, frissít és távolít el a tárolókból, a függőségeket automatikusan feloldva. A tényleges telepítési munkát a `dpkg` végzi alatta, az `apt` a letöltést és a forrásokat szervezi.

## Napi rutin

| Parancs                 | Mit csinál                                                                    |
| ----------------------- | ----------------------------------------------------------------------------- |
| `sudo apt update`       | Csomaglisták frissítése a tárolókból – még **nem frissít** programokat!       |
| `sudo apt upgrade`      | Telepített csomagok frissítése (nem távolít el semmit)                        |
| `sudo apt full-upgrade` | Frissítés akkor is, ha csomagot kell eltávolítani/cserélni (pl. kernelváltás) |
| `sudo apt autoremove`   | Árva, már nem szükséges függőségek eltávolítása                               |

Az egész egy sorban:

```bash
sudo apt update && sudo apt full-upgrade && sudo apt autoremove
```

> [!NOTE]
> Az `&&` egymás után fűzi az utasításokat. 
> Az utasítások bevárják egymást. Tehát nem egyszerre indulnak el. Valójában egy gyorsított szintaxis, amivel sorba lehet állítani több utasítást, hogy azokat ne külön-külön kelljen beírni. 
> A hatása viszont ugyan az, mintha egyenként futtatuk volna le őket, egymás után.

## Telepítés és eltávolítás

| Parancs | Mit csinál |
|---|---|
| `sudo apt install csomag` | Telepítés |
| `sudo apt install csomag1 csomag2` | Több csomag egyszerre |
| `sudo apt install ./fajl.deb` | Helyi `.deb` telepítése függőségfeloldással |
| `sudo apt install --only-upgrade csomag` | Csak frissít, ha már telepítve van |
| `sudo apt install --reinstall csomag` | Újratelepítés |
| `sudo apt install csomag=1.2.3` | Adott verzió (elérhető verziók: `apt policy csomag`) |
| `sudo apt remove csomag` | Eltávolítás, a rendszer-szintű beállítások megmaradnak |
| `sudo apt purge csomag` | Eltávolítás a beállításokkal együtt |
| `sudo apt autoremove --purge` | Árvák törlése a konfigjaikkal együtt |

> [!tip]
> - A `-y` kapcsoló minden kérdésre igent mond (szkriptekhez).
> - A `purge` a `~`-ban lévő felhasználói beállításokat **nem** törli.

## Keresés, információ

| Parancs | Mit csinál |
|---|---|
| `apt search kifejezes` | Keresés névben és leírásban |
| `apt show csomag` | Részletes infó: verzió, méret, függőségek |
| `apt policy csomag` | Melyik verzió érhető el, melyik tárolóból |
| `apt depends csomag` | Mitől függ a csomag |
| `apt rdepends csomag` | Mi függ ettől a csomagtól |
| `apt list --installed` | Telepített csomagok listája |
| `apt list --upgradable` | Mi frissíthető (`update` után) |
| `apt list 'lib*'` | Lista szűrőmintával (idézőjel kell a `*` miatt!) |
| `apt download csomag` | `.deb` letöltése telepítés nélkül az aktuális könyvtárba |

## Verzió visszatartása (hold)

| Parancs | Mit csinál |
|---|---|
| `sudo apt-mark hold csomag` | A csomag ne frissüljön |
| `sudo apt-mark unhold csomag` | Visszatartás feloldása |
| `apt-mark showhold` | Visszatartott csomagok listája |

## Takarítás

| Parancs | Mit csinál |
|---|---|
| `sudo apt clean` | A letöltött `.deb` cache teljes ürítése (`/var/cache/apt/archives`) |
| `sudo apt autoclean` | Csak a már nem elérhető, régi `.deb`-ek törlése |

## Ha valami elromlott

| Parancs | Mit csinál |
|---|---|
| `sudo apt --fix-broken install` | Félbemaradt, hibás függőségek javítása (röviden: `-f install`) |
| `sudo dpkg --configure -a` | Félbeszakadt telepítések befejezése |
| `sudo apt update --fix-missing` | Ha a listák letöltése közben hiba volt |

> [!WARNING] 
> Lock hiba
> Ha `Could not get lock` hibát kapsz, általában épp fut egy másik apt (pl. automatikus frissítés a háttérben). Várj pár percet — **ne töröld kézzel a lockfájlt.**

## dpkg-trükkök az apt mellé

| Parancs | Mit csinál |
|---|---|
| `dpkg -L csomag` | Milyen fájlokat telepített a csomag |
| `dpkg -S /usr/bin/valami` | Melyik csomagé ez a fájl |
| `dpkg -l \| grep kifejezes` | Gyors keresés a telepítettek között |

Nem telepített csomag fájljainak keresése: `sudo apt install apt-file && sudo apt-file update`, utána `apt-file search fajlnev`.

> [!note] Mit keres miben?
> Az `apt search` az **elérhető** csomagokban keres (tárolólista-cache, név + leírás), a telepítetteket `[telepítve]` jelöli. Telepítettek közt: `dpkg -l | grep '^ii.*kifejezes'` vagy `apt list --installed | grep kifejezes`.

## Tárolók és kulcsok

- Források: `/etc/apt/sources.list` és `/etc/apt/sources.list.d/` (régi formátum: `.list`, új deb822: `.sources`).
- PPA hozzáadása (Ubuntu): `sudo add-apt-repository ppa:valaki/valami`
- Aláírókulcsok helye: `/etc/apt/keyrings/`, a forrásban `signed-by=` hivatkozással. Az `apt-key add` elavult, ne használd.
- Új tároló vagy kulcs hozzáadása után mindig: `sudo apt update`

## apt vs. apt-get

- Az `apt` embereknek való: szebb kimenet, folyamatjelző. **Szkriptbe, Dockerfile-ba `apt-get`-et használj** — annak stabil a CLI-je, nem figyelmeztet.
- Megfeleltetés: `apt upgrade` ≈ `apt-get upgrade`, `apt full-upgrade` ≈ `apt-get dist-upgrade`.
- Klasszikus Dockerfile-sor:

```bash
apt-get update && apt-get install -y --no-install-recommends csomag && rm -rf /var/lib/apt/lists/*
```

## Naplók

- `/var/log/apt/history.log` — mit telepítettél/frissítettél és mikor
- `/var/log/apt/term.log` — a telepítések teljes kimenete
- `/var/log/dpkg.log` — csomagszintű események

```bash
less /var/log/apt/history.log
```