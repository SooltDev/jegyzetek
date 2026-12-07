# docs

### Magyar nyelvű dokumentációk.

> [!WARNING]
> Első sorban magamnak készítem őket!
> Amikor sikerül megoldanom valamit, akkor a megfelelő `MarkDown` fájlba elmentem, hogy megőrizzem.
> Ezért mindenki így is kezelje! Tehát itt mindent a teljesség igénye nélkül teszek közzé.
>
> Viszont minden itt fellelhető megoldás, valós gyakorlati problémák megoldásai, amelyekkel a mindennapi számítógép használattal szembesültem.
> 
> __Hogy egy példát említsek:__
> 
> Ennek a jegyzetnek készítését megelőző nap, rátaláltam egy weboldalra, ami egy hasznos szakmai jegyzet volt. Már-már inkább egy átfogó könyv. Ezt a HTML oldalt le szerettem volna menteni, hogy megőrizzem magamnak, mint egy HTML könyvet. Ekkor merült fel, hogy le kellene töltenem a teljes weboldalt. Ám az sok menüből (fejezetek), és sok almenüből (alfejezetek) állt.
> Egyenként ezeket majdhogynem lehetetlen lett volna letölteni, így mivel Linuxot használok, gondoltam, rákeresek, hogyan tudnék letölteni egy teljes weboldalt, egy paranccsal. Ekkor szembesültem, hogy a `wget` egy fantasztikus lehetőség, mert arra is alkalmas (a megfelelő kapcsolók használatával), hogy a teljes weboldalból rekurzívan (azt jelenti, hogy teljes mélységen keresztül) statikus, a gépen offline is tökéletesen használható `html` alapú doksit készítsen.
> 
>  A szóban forgó parancs tehát:
> ```bash
> wget -mkEpnp https://example.com/
> ```
> És le is töltődött a kért oldal, úgy, hogy a linkeket (beleértve a scripteket képeket, css állományokat is) átalakította a letöltött oldalak elérési útvonalára.
>
> __*Tehát a fenti esetben sem egy wget dokumentáció lesz majd olvasható, hanem egy-egy konkrét problémára való megoldás.*__
