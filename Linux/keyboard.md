
# Bilentyűzetkiosztás

Biztos sokan találkoztatok már azzal a problémával, hogy megvásároltatok egy Magyar billentyűzetkiosztással rendelkező laptopot, vagy billentyűzetet, és hozzá szerettetek volna adni például egy angol kiosztsát is. 

Hozzáadást követően azt tapasztalhattátok, hogy míg a magyar kiosztásnál rendben vannak a billentyűk, az Angolnál, a Magyarhoz képest az Y és Z billentyűk fel vannak cserélve, vagyis a Z lenyomására Y kerül a képernyőre, ami zavaró. 

Ezért szerettem volna, ha az Angol kiosztáson is a betűk ugayan azt adják, ami a laptopra van festve. Az alábbi jegyzet erre kínál megoldást Linux operációs rendszerek alatt.

#### 1. Új kiosztás kiosztás (egy meglévő egy variánsa) készítése 

Szerkesztésre nyissuk meg az alábbi fájlt

```bash
xed admin:///usr/share/X11/xkb/symbols/us
```

> [!NOTE]
> A `xed` Szövegszerkesztő az én gépemen levő Linux disztribúció grafikus szövegszerkesztője. Mindenki cserélje le, a saját disztribúcióján preferált szövegszerkesztőre.

Mjad a végére másoljuk be az alábbi sorokat. 

```bash
//Saját billentyűzet variáns

partial alphanumeric_keys
xkb_symbols "us_qwertz" {
    include "us(basic)"
    include "eurosign(e)"
    name[Group1] = "English (US, QWERTZ)";

    key <AD06>  { [            z,            Z,           endash                   ] };
    key <AB01>  { [            y,            Y,           greater                  ] };
};
```

Ezzel létrehoztunk egy billentyűzet variánst, amit használni is tudunk.  Ám ez még nem jelenik meg a grafikus felületen, mint kiválasztható billentyűzetkiosztás.

Ha ez meg van, akár már használhatjuk is az alábbi paranccsal:

```bash
setxkbmap -layout hu,us -variant ,us_qwertz
```

A fenti paranccsal beállítottunk 2 billentyűzetkiosztást. A Magyart és angol egy variánsát, amit létehoztunk.

Ahhoz, hogy ezt mindig ne kelljen lefuttatni, készíthetünk hozzá az indítópultban egy parancsot, ami, aztán minden induláskor lefut.

Viszont ha azt szeretnénk, hogy ezt a billentyűzetet hozzá is tudjuk adni a grafikus felületen, a következőket kell tennünk:

#### 2. Új variáns regisztrálása.

A grafikus felületen azok a kiosztások jellenne meg választható billentyűzetként, amelyek egy bizonyis XML fájlba fel vannak sorolva. Nos mivel ezt szerkeszteni tudjuk, egyszerűen csak a megfelelő helyre írjuk (regisztráljuk) az új kiosztásunkat, amit az **1.** részben készítettünk el.

#### 2.1 XML szerkedztése

Nyissuk meg ugyancsak szerkesztésre a `/usr/share/X11/xkb/rules/evdev.xml` fájlt.

```bash
xed admin:///usr/share/X11/xkb/rules/evdev.xml
```

majd keressük meg az alábbi részt:

```xml
<layout>
  <configItem>
    <name>us</name>
    <!-- Keyboard indicator for English layouts -->
    <shortDescription>en</shortDescription>
    <description>English (US)</description>
    <countryList>
      <iso3166Id>US</iso3166Id>
    </countryList>
    <languageList>
      <iso639Id>eng</iso639Id>
    </languageList>
  </configItem>
  <variantList>
```

és az alábbi kódrészletet helyezzük el a `<variantlis>` tegbe (Közvetlenül a `<variantlis>` alá is mehet)

```xml
    <!-- My keyboard -->
    <variant>
      <configItem>
        <name>us_qwertz</name>
        <description>English (US, QWERTZ)</description>
      </configItem>
    </variant>
    <!-- End My keyboard -->
```

és kész :) Már müködik is, mégcsak újra sem kell indítani hozzá a rendszert.
Ezek után már ki tudjuk választani, és hozzá tudjuk adni az English (US, QWERTZ) billentyűzetet. 

>[!WARNING]
>A fenti megoldásnak van egy kis hibája: Egy nagyobb rendszerfrissítésnél, ami a XKBD-t is érinti, felülírja a rendszerfájlokat, így azok elvesznek.

### 3. Hibrid megoldás

A hibrid megoldás, hogy egy saját fájlba hozzuk ezt létre:

#### 3.1 Hozzunk létre egy saját fájlt
```bash
> /usr/share/X11/xkb/symbols/custom
```

ebbe írjuk bele, az örökölt billentyűzetet:

```bash
partial alphanumeric_keys
xkb_symbols "us_qwertz" {
    include "us(basic)"
    include "eurosign(e)"
    name[Group1] = "English (US, QWERTZ)";

    key <AD06>  { [            z,            Z,           endash ] };
    key <AB01>  { [            y,            Y,          greater ] };
};
```

#### 3.2 XML módosítása

szintén módosítsuk az XML-t

```xml
<layout>
  <configItem>
	<name>custom</name>
	<shortDescription>en_qz</shortDescription>
	<description>Custom English QWERTZ Layout</description>
	<languageList>
	  <iso639Id>eng</iso639Id>
	</languageList>
  </configItem>
  <variantList>
	<variant>
	  <configItem>
		<name>us_qwertz</name>
		<description>English (US, QWERTZ)</description>
	  </configItem>
	</variant>
  </variantList>
</layout>
```

Itt is az új variáns a lényeg. Mentést követően, ha rendszerfrissítésre kerül a sor, csak az XML-t kell módosítani.

>[!NOTE]
>Nagyobb rendszerfrissítés alatt azt értem, hogy teljes verziót ugrunk! A szokásos napi/heti/havi frissítések ezt nem befolyásolják. Csak és kizárólag azok a frissítések, amelyek ezeket a fájlokat teljesen lecserélik.

Ha az XML szerkesztést mellőznénk, akkor egy indítóparanccsal is kiválthatjuk ezt:

```bash
bash -c "sleep 4 && setxkbmap -layout hu,custom -variant ,us_qwertz -option grp:win_space_toggle"
```

>[!WARNING]
>Így nem kell `XML` szerkesztéssel foglalkoznunk, cserébe nem tudjuk használni a grafikus felületen való billentyűzetkezelést, mert a fenti parancs felülírja a grafikus felületen hozzáadott kiosztásokat.
>
>Tehát, ha a fenti utasítást használjuk a klasszikus grafikus felületen való hozzáadás helyett akkor a fenti indítópult parancsba kell az újabb billentyűzetkiosztást is hozzáadni, mert ez fog érvénybe lépni, felülírva a beállításokat.

