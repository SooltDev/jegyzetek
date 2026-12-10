# Copilot gombból Ctrl billentyű

Biztos midnyájotok találkozott már olyan billentyűzettel vagy laptoppal, amelyikről hiányzik például a `Jobb Ctrl`  billenyű. Ez főleg helytakarékosságból van, illetve, mert valamilyen más, a gyártónak (vagy pl a microsoft lobbinak) fontosabb a felhasználó Ctrl billentyűjénél. Ilyen az én Lenovo LOQ laptopom is. Nincs `Jobb Ctrl` helyette viszont van `CoPilot` billentyű.

Csakhogy én Linuxot használok, és nem érdekel a `Copilot` viszont hiányzik a jól megszokott `Jobb Ctrl`. 

Ezért gondoltam egy "merészet" és elkezdtem utána nézni, hogy miként lehetne Linux alatt "átprogramozni" ezt a nillentyűt, hogy az `Jobb Ctrl`-ként viselkedjen.

Ekkor találtam a `keyd`-re, ami egy kernel szintű megoldást kinál az említett problémára.

---
## Mi az a `keyd`

A keyd egy kifejezetten Linux rendszerekre tervezett, kernel-szintű billentyű - átmatricázó háttérprogram (Keyboard Daemon). 

Nem grafikus szoftver, hanem egy alacsony szintű szolgáltatásként fut a háttérben.

Legfőbb előnyei:

1. Rendszerszintű működés: Közvetlenül a hardveres beviteli eszközök (evdev) szintjén kapja el a gombnyomásokat. Emiatt teljesen független attól, hogy `X11` vagy `Wayland` grafikus kiszolgálót, illetve milyen asztali környezetet (Cinnamon, GNOME, KDE, stb.) használsz. Még a karakteres terminálban is működik.

2. Golyóálló kombinációk: Mivel mélyen a rendszerben dolgozik, az átalakított gombok (például a Copilot -> Jobb Ctrl) tökéletesen, hibátlanul és akadások nélkül kombinálhatók más fizikai módosító billentyűkkel (Shift, Alt).

3. Rendkívül gyors és könnyű: Minimális a memóriahasználata (kb. 1-2 MB), és egyáltalán nem okoz észrevehető beviteli késleltetést (input lag).

---

#### 1. Telepítsük a `keyd`- t (Ha még nincs fent.)

```bash
# csomagtároló hozzáadása
sudo add-apt-repository ppa:keyd-team/ppa

#csomagtárolók frissítése
sudo apt update

# keyd telepítése
sudo apt install keyd
```

>[!NOTE]
>A fenti utasításokat egyenként kell lefuttatni. Ha egybe bemásoljuk is sorba fogja lefuttatni őket, ám egészségesebb a hasonló jellegű utasításokat egyenként futtatni. Egy sorba is lehet őket írni, ekkor az utasít;sokat `&&` jellel kell elválasztani egymástól.
>Pl:
>`sudo apt update && sudo apt upgrade`

#### 2. Ellnőrizzük, a `Copilot` billentyűt

Ellenőrizzük, hogy milyen billentyűkombinációt eredményez a Copilot. A Copilot gomb általában nem rendelkezik önálló keycode-al, ezért meg kell néznünk, mit szimulál.

>[!NOTE]
>Egyes disztribúciókon a parancs neve `keyd` helyett `keyd.rvaiya`. Az általam használ **Linux Mint** esetében is így van ez.

```bash
keyd.rvaiya monitor
```

Ezután a terminálban ha lenyomunk egy billentyűt, láthatjuk a paramétereit.
Nyomjuk le a Copilot gombot.

Az eredmény valami ilyesmi:

```text
keyd virtual keyboard    0fac:0ade:efba1ddf    leftmeta down
keyd virtual keyboard    0fac:0ade:efba1ddf    leftshift down
keyd virtual keyboard    0fac:0ade:efba1ddf    f23 down
keyd virtual keyboard    0fac:0ade:efba1ddf    f23 up
keyd virtual keyboard    0fac:0ade:efba1ddf    leftshift up
keyd virtual keyboard    0fac:0ade:efba1ddf    leftmeta up
```

>[!NOTE]
>A "down" végződés azt jelenti, amikor lenyomtuk a billentyűt, az "up" végződés pedig azt mutatja, hogy fel is engedtük. (down-up = egy teljes billentyűleütés)
>
Tehát a Copilot gomb a fenti példa alapján, ami az én laptopom, `leftmeta+leftshift+f23` billentyűkombinációt szimulálja. 

#### 3. `keyd` konfigurációs fájl készítése

Most, hogy tudjuk mit generál a `Copilot `gomb, a `keyd` konfigurációs fájlban átírhatjuk ezt `Jobb Ctrl` billentyűre.

```bash
sudo nano /etc/keyd/default.conf
```

és az alábbi kódot másoljuk a fájlba

```text
[ids]
*

[main]
leftmeta+leftshift+f23 = rightcontrol
```

**Mentés**: `Ctrl+O`, majd `Enter`. Kilépés: `Ctrl+X`.

#### 4. Aktiválás és újratöltés

Első telepítéskor engedélyezzük a szolgáltatást, hogy rendszerindításkor magától elinduljon:

```bash
sudo systemctl enable keyd --now
```

Ha a jövőben módosítjuk a fájlt, az újratöltéshez használjuk az alábbi parancsok egyikét:

```bash
sudo keyd.rvaiya reload
#vagy a legbiztosabb megoldás:
sudo systemctl restart keyd
```

>[!NOTE]
>A `--now` kapcsoló azt mondja, hogy indítsa is el a programot a háttérben. Így a `sudo keyd.rvaiya reload` vagy a` sudo systemctl restart keyd` nem szükséges, amikor előszőr aktiváljuk a `keyd`-t.

