# Videók letöltése `yt-dlp` segítségével

Ismét egy jó kis parancssori eszköz videók letöltésére.
Biztos sokan találkoztatom már azzal a problémával, hogy valamelyik videómegosztó portálról le szerettek volna tölteni egy videót, egy zeneszámot, vagy akár egy egész playlistet.

Ebben a jegyzetben bemutatom, hogy hogyan tudtok egyszerűen videókat letölteni, gyakorlatilag bárhonnan, a video url-jét megadva. Illetve akár egy teljes zenealbumot, a fellelhető legjobb minsőgben.

# YouTube letöltés yt-dlp-vel
### A legegyszerűbb videótól a teljes albumig

Ez a jegyzet a `yt-dlp` leggyakoribb felhasználási eseteit gyűjti össze, a legegyszerűbbtől haladva a bonyolultabb felé. Minden parancs Linux/terminál alapú, de a kapcsolók más rendszeren is ugyanazok.

---

## 0. Előfeltételek

_Az alábbiak sok mondern linux disztribúcióban már rendelkezésre állnak_ Az ilyen disztribúciókban ez a **0.** lépés kihagyható. 

```bash
# Egy gyors ellenőrzés
yt-dlp --version
# Ha kiírja a verziót, akkor az alábbi lépésekre nincs szükség.
```

```bash
# yt-dlp – a hivatalos release bináris a mutagen-t is tartalmazza
# (kell a borítókép-beágyazáshoz opus/mp3 esetén)
sudo curl -L https://github.com/yt-dlp/yt-dlp/releases/latest/download/yt-dlp \
     -o /usr/local/bin/yt-dlp
sudo chmod a+rx /usr/local/bin/yt-dlp
# alternatíva: pipx install "yt-dlp[default]"

# ffmpeg – a hang kinyeréséhez és a videó+hang összefésüléséhez
sudo apt install ffmpeg

# frissítés (a YouTube gyakran változik, ez fontos!)
yt-dlp -U
```

---

## 1. Videó letöltése (alapértelmezett)

```bash
yt-dlp "https://www.youtube.com/watch?v=XXXX"
```

Alapból a legjobb videó+hang kombinációt szedi le és összefésüli. Ha csak egy parancsot jegyzel meg, ez legyen az.

---

## 2. Videó letöltése legjobb minőségben

```bash
yt-dlp -f "bv*+ba/b" --merge-output-format mp4 "URL"
```

- `bv*` = legjobb videó, `ba` = legjobb hang, `/b` = tartalék, ha az előző nem megy
- A `--merge-output-format mp4` összefésüli a két sávot egy `mp4`-be (`ffmpeg` kell hozzá) Amit már a **0.** lépésben megtettünk.

---

## 3. Milyen formátumok vannak egyáltalán? (`-F`)

Mielőtt bármit választasz, nézd meg, mi érhető el:

```bash
yt-dlp -F "URL"
```

Amit érdemes tudni a kimenetről:

- Csak az **`audio only`** sorok érdekesek, ha hangot keresel; a felbontásos sorok videósávok.
- A lista **rossztól a jóig** rendezett, tehát a `-f bestaudio` az **utolsó** audio-only sort választja.
- `ACODEC`: `opus` vs `mp4a.40.2` (AAC-LC) vs `mp4a.40.5` (HE-AAC, gyenge).
- `ABR`: az audio bitráta kbps-ban – kodeken belül ez dönt.
- `MORE INFO`: `low / medium / high`. A `high` (141/774) csak YouTube Premiummal érhető el.
- Több hangsáv (pl. szinkron) esetén a nyelvek is megjelennek a táblázatban.

---



## 4. Videó letöltése szinkronnal (adott hangsáv)

**Először nézd meg, milyen hangsávok vannak:**

```bash
yt-dlp -F "URL"
```

Vagy pontosan, nyelvvel együtt (kell hozzá `jq`):

```bash
yt-dlp -J "URL" | jq -r \
  '.formats[] | select(.acodec != "none") |
   "\(.format_id)\t\(.language // "-")\t\(.acodec)\t\(.abr // 0)k"'
```

**Aztán válaszd ki a magyart:**

```bash
yt-dlp -f "bv*+ba[language^=hu]/bv*+ba/b" --merge-output-format mp4 "URL"
```

Ha nincs magyar hangsáv, automatikusan a legjobb elérhető hangra esik vissza.

---

## 5. Videó legjobb minőségben ÉS szinkronnal

```bash
yt-dlp -f "bv*+ba[language^=hu]/bv*+ba/b" -S res --merge-output-format mp4 "URL"
```

A `-S res` a felbontást helyezi előtérbe a kodek-sorrend helyett, így biztosan a legnagyobb képet kapod a kiválasztott hanggal.

**Bónusz – minden hangsáv egyszerre (mkv-be):**

```bash
yt-dlp --audio-multistreams -f "bv*+ba*" --merge-output-format mkv "URL"
```

Így az eredeti és az összes szinkron is benne marad egy fájlban; lejátszáskor választhatsz közülük.

---

## 6. Csak hangfájl (pl. zeneszám) – mp3

```bash
yt-dlp -x --audio-format mp3 --audio-quality 0 "URL"
```

- `-x` = csak a hangsávot tartsa meg
- `--audio-quality 0` = legjobb VBR (~245 kbps)

> **Figyelem:** a YouTube hangja eleve veszteséges. Ha mp3-ba kódolsz, az második generációs veszteség. Ha csak hallgatnád, jobb az eredeti sávot megtartani (lásd lent).

---

## 7. Csak hang, a lehető legjobb minőségben

**Veszteségmentes (nem kódol újra, csak konténert cserél):**

```bash
yt-dlp -f "bestaudio[acodec^=opus]/bestaudio" -x "URL"
```

Ha a forrás Opus, `.opus` lesz belőle bitre azonos adattal; ha AAC, `.m4a`. Soha nem kódol újra.

### A YouTube hangminőségei (ingyenesen elérhető plafon)

| Formátum | Kodek | Bitráta | Mintavétel | Megjegyzés |
|---|---|---|---|---|
| **251** | Opus | ~123–160 kbps VBR | 48 kHz | ✅ ez a legjobb ingyenes |
| 140 | AAC-LC | ~128–130 kbps | 44,1 kHz | használható, kicsit gyengébb |
| 250 | Opus | ~62 kbps | 48 kHz | tartalék |
| 249 | Opus | ~47 kbps | 48 kHz | tartalék |
| 139 | HE-AAC | ~49 kbps | 22 kHz | ❌ kerülendő |
| 141 | AAC-LC | ~256 kbps | 44,1 kHz | csak Premium |
| 774 | Opus | ~256 kbps | 48 kHz | csak Premium |

Azonos bitrátán az Opus hatékonyabb az AAC-nél, ezért a 251-es a nyerő még akkor is, ha a fájl kicsit kisebb.

**Ellenőrzés letöltés után:**

```bash
sudo apt install opus-tools
opusinfo *.opus | grep -E "Processing file|Average bitrate"
```

A `w/o overhead` érték a valódi hang-bitráta (a sima átlagba a beágyazott borító is beleszámít).

---

## 8. Playlist / album letöltése (zenehallgatáshoz)

Egy teljes album, mappába rendezve, sorszámozva, borítóval és tagekkel:

```bash
yt-dlp --yes-playlist \
  -f "bestaudio[acodec^=opus]/bestaudio" -x \
  --embed-thumbnail --embed-metadata \
  -o "%(playlist_title)s/%(playlist_index)02d - %(title)s.%(ext)s" \
  --download-archive letoltve.txt \
  -i --sleep-requests 0.5 \
  "https://www.youtube.com/playlist?list=XXXX"
```

**_Példa:_**
A fenti parapcssor `flac` formátumban való letöltéséhez:

```bash
yt-dlp --yes-playlist -f "bestaudio[acodec^=opus]/bestaudio" -x --audio-format flac --audio-quality 0 --embed-thumbnail --embed-metadata -o "%(playlist_title)s/%(playlist_index)02d - %(title)s.%(ext)s" --download-archive letoltve.txt -i --sleep-requests 0.5 "https://www.youtube.com/playlist?list=PLDhajrZgo0TL9w9gR3so_JPJlkvltpoR9"
```

| Kapcsoló | Mit tesz |
|---|---|
| `--yes-playlist` | Ha a link `watch?v=…&list=…`, enélkül csak EGY videót töltene le |
| `-x` | Csak a hangsáv; a natív kodeket másolja (nem kódol újra) |
| `--embed-thumbnail` | Borítókép beágyazása (opus/mp3 esetén kell a mutagen) |
| `--embed-metadata` | Cím, előadó, album, sorszám tagek |
| `-o "…"` | Fájlnév-sablon: `album-mappa/01 - cím.opus` |
| `--download-archive` | Megjegyzi, mi kész; újrafuttatva csak a hiányzót szedi le |
| `-i` | Hiba esetén továbblép a következő számra |

### Ha a tagek hibásak (rajongói feltöltésnél gyakori)

```bash
sudo apt install opustags
opustags -i -s "ARTIST=Előadó" -s "ALBUM=Album" -s "DATE=1993" \
         -s "TRACKNUMBER=01" -s "TITLE=Cím" fajl.opus
```

A `-s` csak az adott mezőt írja újra. **A `--delete-all`-t ne használd**, mert a borító is egy tag (`METADATA_BLOCK_PICTURE`).

---

A `-f` (teljes nevén `--format`) a **formátum-kiválasztó** – ezzel mondod meg a yt-dlp-nek,​ hogy a YouTube-on elérhető sokféle videó- és hangsáv közül pontosan melyiket (melyikeket) kéri.

## Miért van rá szükség?︊

Egy videó alatt nem egyetlen „fájl” van a YouTube szerverein, hanem több, különböző minőségű és formátumú stream:

- videó csak: 144p, 360p, 720p, 1080p (VP9, AV1, H.264)
- hang csak: Opus 47k, Opus 123k, AAC 130k, AAC 256k (premium)
- kombinált (videó+hang): 360p, 720p (kis felbontásnál)

Ha nem adsz meg `-f`-et, a yt-dlp alapértelmezés szerint a legjobb **kombinált** formátumot szedi le – ami gyakran csak 720p vagy rosszabb.︎

## A logika: szelektorok

A yt-dlp formátum-kiválasztása egy mini nyelv:

|Kifejezés|Jelentés|
|---|---|
|`251`|az a konkrét formátum (itag/id)|
|`bestaudio` / `bestvideo` / `best`|a legjobb hang / videó / kombinált|
|`worstaudio`|a legrosszabb hang|
|`ba` / `bv` / `b`|rövidítések|

### Szűrés szögletes zárójelben

```text
bestaudio[acodec^=opus]     → legjobb hang, ami Opus kodekű
bestvideo[height<=1080]     → legjobb videó, max 1080p
ba[language=hu]             → magyar hangsáv
bv[vcodec^=vp9]             → legjobb VP9 videó
```

A `^=` a „szöveg elején egyezik" operátor – az `opus` kódok valójában `opus`, `mp4a.40.2` stb. formában jönnek, ezért kell a `^` prefix egyezés, ne a pontos.︌

### Kombinálás `+`-szal

```
bv+ba                  → legjobb videó ÉS legjobb hang (összefésülve)
bv*+ba                 → legjobb videó (amihez hang is tartozhat) + legjobb hang
bv+ba[language=hu]     → legjobb videó + magyar hangsáv
```

A `+` azt mondja: „töltsd le külön a két sávot,‍ aztán fésüld össze ffmpeg-gel egyetlen fájlba" (mp4/mkv).

### Alternatíva `/`-szel (fallback)

```text
bv*+ba/b                  → ha a bv*+ba nem sikerül, akkor kombinált (b)
ba[language=hu]/ba        → magyar hang, ha nincs, akkor bármelyik hang
```

## Gyakorlati példák

```bash
# 1. A YouTube 251-es sávja (legjobb ingyenes Opus hang)
yt-dlp -f 251 URL

# 2. Legjobb videó + legjobb hang, összefésülve
yt-dlp -f "bv+ba" URL

# 3. Legjobb videó + magyar hang, fallback ha nincs magyar
yt-dlp -f "bv+ba[language=hu]/bv+ba" URL

# 4. Csak hang, veszteségmentesen
yt-dlp -f "bestaudio[acodec^=opus]/bestaudio" -x URL
```

---
## 9. Gyorsreferencia

| Feladat | Parancs |
|---|---|
| Alap videó | `yt-dlp URL` |
| Legjobb videó | `yt-dlp -f "bv*+ba/b" URL` |
| Formátumok listája | `yt-dlp -F URL` |
| Magyar hangsáv | `yt-dlp -f "bv*+ba[language^=hu]/bv*+ba/b" URL` |
| Minden hangsáv | `yt-dlp --audio-multistreams -f "bv*+ba*" --merge-output-format mkv URL` |
| Csak hang (mp3) | `yt-dlp -x --audio-format mp3 --audio-quality 0 URL` |
| Csak hang (veszteségmentes) | `yt-dlp -f "bestaudio[acodec^=opus]/bestaudio" -x URL` |
| Album / playlist | lásd 8. pont |

---

## Megjegyzések

- **Minőségi realitás:** a YouTube-ra feltöltött hang már veszteséges; semmilyen átkódolás nem ad vissza belőle többet. Ha valódi CD-minőség kell, FLAC-forrást keress (pl. Bandcamp, CD-rip).
- **Jogi:** saját, személyes célra a letöltés elfogadott gyakorlat; terjeszteni nem érdemes.
- A `letoltve.txt` (download-archive) fájl a barátod: soha nem töltöd le kétszer ugyanazt.