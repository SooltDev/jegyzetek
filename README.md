# Jegyzetek

### Magyar nyelvű dokumentációk, megoldások, jegyzetek.

Egy gyűjtemény gyakorlati IT megoldásokról,  _**Linux**_ parancsokról, web scrapingről, automatizálásról, a hétköznapokban felmerülő problémák megoldásairól, és egyéb jegyzetekről. 

Minden, itt felelhető jegyzetet, megoldást, az internet felhasználásával, **ingyen kaptam, ezért ingyen is adom!**

> [!WARNING]
> Az alábbi jegyzeteket, első sorban magamnak készítem!
> Amikor sikerül megoldanom valamit, akkor a megfelelő [`MarkDown`](markdown.md) fájlba elmentem, hogy megőrizzem.
> Ezért mindenki így is kezelje! Tehát itt mindent a teljesség igénye nélkül teszek közzé. *Ám teljes értékű használhatósággal!*

Viszont minden itt fellelhető megoldás, valós gyakorlati problémák megoldásai, amelyekkel a mindennapi számítógép használattal szembesültem.
 
__Hogy egy példát említsek:__

Ennek a jegyzetnek készítését megelőző nap, rátaláltam egy weboldalra, ami egy hasznos szakmai jegyzet volt. Már-már inkább egy átfogó könyv. Ezt a HTML oldalt le szerettem volna menteni, hogy megőrizzem magamnak, mint egy HTML könyvet. Ekkor merült fel, hogy le kellene töltenem a teljes weboldalt. Ám az sok menüből (fejezetek), és sok almenüből (alfejezetek) állt.
Egyenként ezeket majdhogynem lehetetlen lett volna letölteni, így mivel Linuxot használok, gondoltam, rákeresek, hogyan tudnék letölteni egy teljes weboldalt, egy paranccsal. Ekkor szembesültem, hogy a `wget` egy fantasztikus lehetőség, mert arra is alkalmas (a megfelelő kapcsolók használatával), hogy a teljes weboldalból rekurzívan (azt jelenti, hogy teljes mélységen keresztül) statikus, a gépen offline is tökéletesen használható `html` alapú doksit készítsen.
A szóban forgó parancs tehát:
```bash
wget -mkEpnp https://example.com/
```
És le is töltődött a kért oldal, úgy, hogy a linkeket (beleértve a scripteket képeket, css állományokat is) átalakította a letöltött oldalak elérési útvonalára.
__*Tehát a fenti esetben sem egy `wget` dokumentáció lesz majd olvasható, hanem egy-egy konkrét problémára való megoldás.*__

## Tartalomjegyzék

#### Linux
- [flatpak](Linux/flatpak_cheatsheet.md)
- [apt – csomagkezelő](Linux/apt.md)
- [unicode karakterek gépelése](Linux/unicode.md)
- [grep – az eredményesebb keresésért](Linux/grep.md)
- [chmod](Linux/chmod.md)
- [keyboard](Linux/keyboard.md) — Feécserélt `ZY` Angol kiosztás alatt
- [Copilot gomb ⟶ Jobb Ctrl](Linux/keyd.md)

#### Letöltések
- [yt-dlp – videók és zenék letöltése](Letöltések/yt-dlp.md)
- [wget – teljes weboldal letöltése](Letöltések/wget.md)
#### Fejlesztés
- **Git és Github alapok**
	- [terminal utasítások](Github/git_github.md)
- **Javascript**
	- [JSON](Javascript/JSON.md)
	- [Regulris kifejezések](Javascript/regexp.md)
- **Böngészők**
	- [A console használata, érdekességek](Browser/console.md)

[markdown](markdown.md) — Alap MD szintaxis
