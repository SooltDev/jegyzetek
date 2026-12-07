Biztos veletek is előfordult már, hogy keresték egy doksit, tananyagot, jegyzetet... stb, és egy weboldalon találtad azt meg, nem `.pdf`, `.ppt` vagy `.docx` formájában, hanem weboldal formájában, ahol a címek és alcímek egy-egy aloldala volt a témaadó főoldalnak. És ezt le szeretted volna tölteni, hogy a gépeden is meglegyen, mert ki tudja. Egy ilyen jellegű weboldal ma van, holnap nincs.

Az alábbiakban egy egyszerű utasítást fogok közzétenni, mellyel lehetőség nyílik egy weboldal offline is teljes értékűen használható, és hordozható formában való letöltésére.

először navigálj abba a mappába ahova le szeretnéd tölteni

```bash
cd ./Dokumentumok
```

majd:

```bash
wget -mkEpnp https://letotenem.hu/
```

### Mit jelentenek a kapcsolók?⁫

- **`-m` (mirror):** Bekapcsolja a tükrözés módot.⁡ Ez egy gyűjtőkapcsoló,︄ ami beállítja a végtelen rekurziót és az időbélyegzők kezelését.︂
- **`-k` (convert-links):** **Ez a legfontosabb!⁤** A letöltés után átírja a HTML fájlokban lévő linkeket,‍ hogy azok a helyi fájlokra mutassanak.​ Így offline is tudsz kattintgatni a menüpontok és a hivatkozások között.︎
- **`-E` (adjust-extension):** Hozzáadja a `.html` kiterjesztést azokhoz a fájlokhoz,⁣ amiknek a URL-ben nincs (pl. ha a link `/fejezet1`,⁣ akkor a fájl neve `fejezet1.html` lesz), így a böngésződ biztosan felismeri őket.⁮
- **`-p` (page-requisites):** Letölti az oldal megjelenítéséhez szükséges összes "kelléket" (CSS, JavaScript, képek, ikonok), hogy az oldal ne csak szövegesen,︊ hanem szépen formázva jelenjen meg, pont úgy, ahogy a böngészőben online láttad .⁡
- **`-np` (no-parent):** Megtiltja, hogy a letöltő "feljebb" menjen a könyvtárszerkezetben.‌ Ez biztosítja, hogy csak a megadott URL alatti tartalmakat töltse le,︉ és ne kezdje el letölteni a `koczka.com` főoldalát vagy más,​ odalinkelt külső weboldalakat.︃

### Használat és olvasás

1. Futtasd le a parancsot a terminálban.︋
2. A parancs létrehoz egy `letoltenem.hu` nevű mappát.
3. Egy fájlkezelőből dupla kattintással nyisd meg az `index.html` fájlt.
   vagy terminálból
   ```bash
    firefox letoltenem.hu/index.html
   ```   
4. Élvezd a doksit! 😎

A `wget` egyébként egy nagyon fejlett és nagy tudású parancssori letöltő eszköz. Érdemes a használatáról többet tudni. 