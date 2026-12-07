# Flatpak Útmutató és Parancskészlet (Cheat Sheet)

Kompakt összefoglaló a Flatpak alkalmazások kezeléséről, karbantartásáról és a leggyakoribb grafikus/homokozó (sandbox) hibák elhárításáról Linux Mint alatt.

## Mi az a flatpak?

A Flatpak egy nyílt forráskódú csomagolási és terjesztési rendszer Linuxra, amivel alkalmazásokat lehet telepíteni és futtatni.

A lényeg egyszerűen: a hagyományos telepítés helyett a Flatpak az alkalmazást egy önálló, önellátó "dobozba" csomagolja, ami magában hordoz mindent, amire a program futtatásához szüksége lehet (függőségek, könyvtárak). Így:

    Bárhol működik: mivel minden benne van, ugyanaz a csomag fut Ubuntu-n, Fedorán, Archon vagy bármely más disztribúción — nem kell disztrónként külön csomagot készíteni.
    Nem ütközik a rendszerrel: az alkalmazás elkülönítve (sandboxban) fut, tehát nem tudja "összekoszolni" a rendszer többi részét, sem összeakadni a rendszer saját könyvtáraival.
    Frissítés a fejlesztőtől: az alkalmazások a Flathub nevű központi tárolóból frissülnek, közvetlenül a fejlesztők legújabb verziójából — nem kell várni, amíg a disztribúció karbantartói beépítik.

Egy analógiával: míg a hagyományos Linux-csomagok úgy működnek, mint egy bútor, amit a lakás meglévő alkatrészeiből szerelsz össze, addig a Flatpak inkább egy előre összeszerelt, kibontható konténer, amit csak leteszel a szoba közepére, és máris működik.

Hátrányai is vannak: a csomagok nagyobb helyet foglalnak (minden magában hordoz), és a sandbox miatt néha nehezebb hozzáférésüket adni pl. fájlokhoz vagy külső eszközökhöz.

Ha parancssorból gondolkodsz: kb. ez a Linux-világ válasza arra a problémára, hogy "hála az égnek, végre nem a függőségi pokolban kell turkálnnom, ha egy programot akarok feltenni". :)

---

## 1. Információk és Lekérdezések

| Parancs                                                      | Leírás                                                               |
| :----------------------------------------------------------- | :------------------------------------------------------------------- |
| `flatpak list`                                               | Összes telepített alkalmazás és futtatókörnyezet (runtime) listázása |
| `flatpak list --app`                                         | Csak a telepített grafikus alkalmazások megjelenítése                |
| `flatpak list --runtime`                                     | Csak a háttérben lévő futtatókörnyezetek és témák listázása          |
| `flatpak list --app --columns=name,application,version,size` | Részletes lista névvel, azonosítóval, verzióval és mérettel          |
| `flatpak history`                                            | A frissítések, telepítések és törlések időrendi naplója              |
| `flatpak info <app_id>`                                      | Adott alkalmazás részletes adatainak és engedélyeinek megjelenítése  |

---

## 2. Telepítés, Frissítés és Eltávolítás

### Frissítés:
| Parancs                           | Leírás                                      |
| :-------------------------------- | :------------------------------------------ |
| `flatpak update`                  | Összes Flatpak frissítése (rákérdezéssel)   |
| `flatpak update -y`               | Frissítés automatikus megerősítéssel        |
| `flatpak update <app_id>`         | Csak egy adott alkalmazás frissítése        |


### Eltávolítás és Takarítás: 
  ```bash
  # Alkalmazás törlése (beállítások megmaradnak)
  flatpak uninstall <app_id>
  
  # Alkalmazás ÉS a ~/.var/app alatti beállítások törlése
  flatpak uninstall --delete-data <app_id> 
  
  # Árva, nem használt futtatókörnyezetek feltakarítása
  flatpak uninstall --unused               
  ```

---

## 3. Tárhely és Karbantartás

#### Tényleges lemezterület-használat lekérdezése:
  ```bash
  du -sh /var/lib/flatpak ~/.local/share/flatpak 2>/dev/null
  ```

#### Sérült tároló vagy hivatkozások javítása:
| Parancs                           | Leírás                                      |
| :-------------------------------- | :------------------------------------------ |
| `sudo flatpak repair`             | Rendszerszintű tároló javítása (alapértelmezett) |
| `flatpak repair --user` | Saját felhasználói tároló javítása: |
| `flatpak repair --dry-run` | Tesztüzemmód (csak ellenőriz, de nem módosít semmit) |

---

## 4. Hibaelhárítás és Jogosultságok (Overrides)

### Qt6 / Xorg Indítási Hiba Áthidalása (Pl. KMahjongg, GIMP Xorg alatt)
Ha egy alkalmazás Xorg munkamenetben összeomlik a hibás Wayland-visszalépési logika miatt:
```bash
flatpak override --user --nosocket=wayland --socket=x11 --share=ipc --env=QT_QPA_PLATFORM=xcb
```


### Intelligens Kijelző-választás (Fallback X11)

```bash
flatpak override --user --socket=wayland --socket=fallback-x11
```

### Felülbírálások Kezelése

| Parancs                                    | Leírás                                             |
| :----------------------------------------- | :------------------------------------------------- |
| `flatpak override --show`                  | Aktív globális felülbírálások megtekintése         |
| `flatpak override --show <app_id>`         | Adott app felülbírálásainak megtekintése           |
| `flatpak override --user --reset `         | Összes globális felülbírálás törlése (alaphelyzet) |
| `flatpak override --user --reset <app_id>` |Adott app felülbírálásainak törlése                 |


### X11 Kijelző Hozzáférési Engedély Feloldása
Ha a homokozó nem éri el az X-szervert munkamenet-váltás után:
```bash
xhost +si:localuser:$USER
```

---

## 5. Futtatás és Hibakeresés

* Alkalmazás indítása terminálból (hibaüzenetek megtekintése):
  ```bash
  flatpak run <app_id>
  ```

* Belépés az alkalmazás homokozójába (Debug Shell):
  ```bash
  flatpak run --command=bash <app_id>
  ```
