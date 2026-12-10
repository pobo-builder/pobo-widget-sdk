# Widget rc-video-carousel: co je potřeba na backendu

Nový widget: karusel krátkých videí s nadpisem a popiskem (první klient trendybaby.cz). Na desktopu se video pustí po najetí myší, na mobilu hraje video, které je vidět.

Zdroje v repozitáři `pobo-widget-sdk`, větev `video-carousel`:

- `src/generic/video/rc-video-carousel.scss` – styly widgetu
- `src/utils/native-variable.scss` – blok `// Video carousel`, proměnné `--pobo-video-carousel-*`
- `generic.html` – blok `<!-- Video carousel -->`: ukázkový markup (8, 3 a 1 video) a pod ním `<script>`, který je referenční implementací runtime chování. Ten je potřeba převést do `editor.js` (`https://image.pobo.space/assets/editor.js`).

## 1. Nový typ widgetu

- Položka karuselu (video + nadpis + popisek) se musí opakovat, 1 až 10+ položek. `WidgetTypeEnum::itemRole()` vrací pro typ `video` prázdný seznam, proto je potřeba nový typ (např. `video_carousel`) s rolemi položky `stream_video` + nadpis + popisek. K tomu migrace ENUM sloupce `widget.ai_widget_type` a AI konfigurace v `MigrateAiConfigCommand`.
- Zdroj videa stejný jako u nativního videa (`nv-*` widgety): Bunny Stream z knihovny Pobo.

## 2a. Markup pro nahrání widgetu do adminu

Server při nahrání přijme video jen jako iframe s Bunny adresou. Definice widgetu proto má na místě videa iframe s třídou `rc-video-carousel__video` (bez obalového divu a bez náhledu):

```html
<div class="rc-video-carousel pb-carousel-container">
  <div class="rc-video-carousel__inner pb-carousel-inner">
    <div class="rc-video-carousel__item">
      <iframe class="rc-video-carousel__video" src="https://player.mediadelivery.net/embed/{libraryId}/{guid}"></iframe>
      <h3 class="rc-video-carousel__title">Nadpis</h3>
      <span class="rc-video-carousel__text">Popisek</span>
    </div>
  </div>
</div>
```

Šablona z toho při vykreslení na e-shopu musí udělat přesně markup z bodu 2b (div `__video` s `data-*` a náhledem uvnitř). CSS i runtime počítají jen s výstupem 2b, iframe s třídou `__video` se na e-shopu nesmí objevit.

## 2b. Markup, který má šablona vykreslit na e-shopu

```html
<div class="widget-container widget-typography widget-video-carousel">
  <div class="widget-projector">
    <div class="rc-video-carousel pb-carousel-container">
      <div class="rc-video-carousel__inner pb-carousel-inner">
        <div class="rc-video-carousel__item">
          <div class="rc-video-carousel__video" data-pobo-video-library="{libraryId}" data-pobo-video-id="{guid}">
            <img class="rc-video-carousel__video-img" src="https://{cdn_hostname}/{guid}/thumbnail.jpg" alt="" loading="lazy">
          </div>
          <h3 class="rc-video-carousel__title">Nadpis</h3>
          <span class="rc-video-carousel__text">Popisek</span>
        </div>
        <!-- další .rc-video-carousel__item -->
      </div>
    </div>
  </div>
</div>
```

Poznámky:

- **Rozhodnuto: facade.** V HTML je jen náhled a ID videa v `data-pobo-video-library` / `data-pobo-video-id` na `__video`. Iframe šablona nevypisuje, vkládá ho `editor.js` (viz 3b). Doména přehrávače, parametry URL i načítání jsou tak jen v runtime a dají se později změnit bez zásahu do uložených popisků.
- `__video-img` je náhled videa a je povinný. Bez JS je to jediné, co se zobrazí. S JS zakrývá ovládání Bunny přehrávače, dokud video nehraje (ovládání nejde vypnout přes URL, otestováno: `controls=false`, `controls=0&showPlayButton=false`, `hideControls=true` nefungují).
- URL náhledu: `cdn_hostname` + guid + `/thumbnail.jpg`. Vlastní náhledy z Bunny (`thumbnailFileName`) teď neřešíme.
- `title`, `tabindex`, `allow` a `src` iframe řeší runtime, šablona je nevypisuje.
- Prázdný nadpis nebo popisek do HTML nevypisovat. CSS je sice skryje (`:empty`), ale prázdné `<h3>` vadí čtečkám.
- Popisek (`__text`) je `<span>`, musí to být čistý text bez `<p>` a `<br>` z editoru.

### Stav: hotovo v `pobo-laravel`, větev `video-carousel` (commit `0ec962ac9`)

Body 1 a 2 jsou implementované a commitnuté, větev zatím není pushnutá.

- Typ `video_carousel` v `WidgetTypeEnum`, položka = `stream_video` + `title` + `text`. Migrace ENUMu `widget.ai_widget_type` je spuštěná lokálně.
- Šablona (`template.latte`, logika v `app/Support/Widget/VideoCarouselNode.php`) dělá z komponenty `video` s třídou `rc-video-carousel__video` přesně markup z 2b: div s `data-pobo-video-library` a `data-pobo-video-id` a náhledem `__video-img` uvnitř, bez iframe. Ověřeno vykreslením karty ze stromu, jaký vznikne nahráním markupu z 2a.
- Neplatné nebo chybějící GUID: div `__video` se vypíše bez `data-*` a bez náhledu.
- Prázdný nadpis a popisek se nevypisují (i v `marketplace.latte`). Popisek je čistý text: značky se odstraní, `<br>` a `</p>` se nahradí mezerou, výsledek se escapuje.
- Nativní video (`nv-*`) beze změny, dál iframe z `iframe.mediadelivery.net`.
- AI generování karusel nevyplňuje, převezme ho ze šablony beze změny (jako „Před a po“). AI konfigurace v `pobo:migrate-ai-config`: typ podle root class `widget-video-carousel` nebo podle třídy karty `rc-video-carousel__item`, 1 až 12 položek, role nadpisu, popisku a videa, kontejner karty.
- Karta jde v editoru kopírovat (`rc-video-carousel__item` v `Widget::GLOBAL_COPYABLE_CLASS`). Prvek karty musí mít jen tuhle jednu třídu.
- MCP: video jde do karty vložit (slot `stream_video` se mapuje i na neupravitelné komponentě `video`, dřív se GUID tiše zahodil, týkalo se i `nv-*`) a kontrola, že video patří e-shopu a je hotové, prochází i položky.

Rozdíly proti ukázce v 2b, které nevadí:

- Šablona vypisuje jen jeden obal, `widget-typography` nebo `widget-projector` podle nastavení e-shopu, ne oba vnořené (stejně jako u ostatních widgetů).
- Obal `widget-container` dostane root class widgetu. Widget založený přes MCP má `pb-{id}-{slug}`, ne `widget-video-carousel`. CSS v SDK cílí na `.rc-video-carousel`, takže to vzhledu nevadí.

Zbývá: založit widget (MCP `create_widget` → `upload_widget_html` s markupem z 2a → `set_widget_ai_config` → náhled), spustit `pobo:migrate-ai-config --dry-run`, ověřit na skutečném nahrání a zveřejnit v adminu až po nasazení backendu a nového `editor.js`.

## 3. Runtime v editor.js

### a) Karusel (stávající pb-carousel)

Widget používá existující `.pb-carousel-container` / `.pb-carousel-inner`, šipky vkládá runtime jako dosud.

Podmínka CSS: šipky (`.pb-carousel-inner__trigger-left/right`) musí zůstat v přímém potomkovi `.rc-video-carousel` (nebo jím být), mimo `__inner`. CSS jim tam nastavuje proměnné a měří svislou pozici vůči šířce widgetu. Uvnitř `__inner` by odjely s posunem.

Opravy šipek. **Platí jen pro `.rc-video-carousel`**, ostatní karusely zůstávají beze změny, viz 3e:

1. Šipka posouvá o `container.offsetWidth` včetně paddingu widgetu (2 × 50px). U widgetu, kde vykukuje kus další karty (4.3 karty na řádek), se tím ta částečně viditelná karta přeskočí. Posouvat o `inner.clientWidth`, ideálně o `floor(počet viditelných karet) × (šířka karty + gap)`.
2. Viditelnost šipek se počítá až v debounced scroll handleru, takže levá šipka je vidět hned po načtení. Zavolat výpočet jednou při initu a rozhodovat podle `inner.scrollWidth > inner.clientWidth` (i pro skrytí obou šipek, když není kam posouvat). Pak půjdou z CSS widgetu odstranit pravidla, která šipky skrývají podle počtu položek (jsou svázaná s výchozími hodnotami `--pobo-video-carousel-per-view*`).
3. Šipky mají `id="left"` / `id="right"`, při víc karuselech na stránce jsou id duplicitní.
4. Odkazy šipek nemají `aria-label` (např. „Předchozí“ / „Další“).

### b) Vložení přehrávače a přehrávání (nové)

Vložení iframe (funkce `mount` v ukázce):

```js
iframe.className = 'rc-video-carousel__iframe';
iframe.src = 'https://player.mediadelivery.net/embed/' + library + '/' + id
  + '?autoplay=false&loop=true&muted=true&preload=true&responsive=false';
iframe.setAttribute('allow', 'autoplay; encrypted-media; picture-in-picture');
iframe.setAttribute('title', textNadpisuKarty || 'Video');
iframe.setAttribute('tabindex', '-1');
video.insertBefore(iframe, video.firstChild); // před náhled, náhled musí zůstat nad ním
```

- **Doména `player.mediadelivery.net`, ne `iframe.mediadelivery.net`.** Otestováno ve stejném prohlížeči se stejným videem: přehrávač na `player.` posílá `ready` a odpovídá na `getPaused` / `play`. Přehrávač na `iframe.` se načte, ale na player.js zprávy neodpoví vůbec, hover ani autoplay by nefungovaly. Nativní video (`nv-*`) může zůstat na `iframe.`.
- `autoplay=false` (spouští runtime), `preload=true` (vkládají se jen přehrávače u viditelných karet a kousek dopředu, video pak po najetí naběhne zhruba za 0,3 s; s `preload=false` to bylo 1 až 3 s).
- Při vložení přepnout náhled na `img.loading = 'eager'`, ať je načtený dřív, než se karta posune na obrazovku.
- Kdy vložit: přehrávače se načítají jen u karet, které jsou vidět nebo leží v karuselu do jedné šířky karuselu napravo. Dva IntersectionObservery:
  - na `.rc-video-carousel` vůči oknu s `rootMargin: '300px 0px'`. Až se widget přiblíží, začne se sledovat jeho položky a tenhle observer se odpojí,
  - na každou `__item` s `root: __inner` a `rootMargin` `'0px 25% 0px 0px'` na zařízení s myší (cca jedna karta dopředu, jinak by se při 4.3 kartách na řádek načetlo hned 8 přehrávačů), `'0px 100% 0px 0px'` na dotyku. Karusel posouvá vodorovně, viditelnost se musí měřit vůči němu. Při průniku `mount` a `unobserve`.
  - Hover nebo autoplay u karty, která ještě nemá iframe, ho vloží hned.
  - Bez IntersectionObserveru vložit všechny hned.
- Ověřeno v ukázce: třetí widget pod okrajem okna se načte až po posunu stránky, u 8 videí na mobilu se na začátku načtou 3 přehrávače a další až při posunu karuselu.
- Po `load` iframe (i opakovaném, když ho editor nebo AJAX přesune) nastavit `ready = false`, odebrat `--playing` a znovu se ptát `getPaused`.

Bunny přehrávač se ovládá přes player.js, tedy `postMessage` do iframe:

```js
iframe.contentWindow.postMessage(
  JSON.stringify({ context: 'player.js', version: '0.0.11', method: 'play' }), // 'pause', 'getPaused'
  'https://player.mediadelivery.net'
);
```

Zjištěné chování Bunny (otestováno):

- Událost `ready` pošle jen jednou a na `addEventListener('ready')` ji nezopakuje. Příkazy poslané před připravením zahodí. Proto se po `load` vloženého iframe ptáme `getPaused` každých 250 ms, nejvýš 40×. První odpověď = přehrávač je připravený, a pokud mezitím přišel hover nebo autoplay, rovnou se pošle `play`.
- Události `play` / `pause` neposílá. A `getPaused` hlásí `false` už pár milisekund po příkazu `play`, i když video ještě načítá, takže se jako potvrzení nehodí (náhled by zmizel a pod ním by bylo vidět načítání Bunny).
- Potvrzení přehrávání proto přes **`getCurrentTime`**: po příkazu `play` se ptáme každých 150 ms (nejvýš cca 15 s). První odpověď si uložíme jako výchozí čas, jakmile přijde jiná hodnota (čas se posunul, video opravdu hraje), naplánujeme přidání `--playing`. Výchozí čas se nuluje při každém novém `play`.
- Na jeden přehrávač smí běžet jen jeden tento časovač: před novým ho zrušit (`clearTimeout`), při `pause` taky, stejně jako naplánované přidání `--playing`. Jinak opakované najetí a odjetí spustí víc paralelních smyček.
- Hned po startu přehrávání Bunny asi na 1 s ukáže spodní lištu (čas, zvuk) a doznívá velké tlačítko play. Lištu řeší CSS (iframe přesahuje kartu nahoře i dole o `--pobo-video-carousel-iframe-crop`). Kvůli tlačítku přidat třídu `rc-video-carousel__item--playing` až 250 ms po potvrzení, že video hraje (posun času, viz výše), a jen pokud ho uživatel pořád chce pustit. Třída schová náhled a indikátor a zviditelní iframe: bez ní má iframe v CSS `opacity: 0`, takže ovládání Bunny neprosvitne ani tam, kde se náhled ještě nenačetl nebo chybí.

Chování:

- Zařízení s myší (`matchMedia('(hover: hover) and (pointer: fine)')`): `mouseenter` na `__item` pošle `play`, `mouseleave` pošle `pause` a hned odebere `--playing` (náhled se vrátí okamžitě, bez animace, aby neprosvitlo ovládání Bunny v pauze).
- Dotyk (vše, co není myš, tedy i iPad na šířku): `IntersectionObserver` na `__video` (ne na celou kartu s textem, na telefonu na šířku by karta nikdy nebyla vidět ze 60 %), `threshold: [0, 0.1, 0.6, 0.8, 1]`. Na celé stránce hraje **jen jedno** video: to s nejvyšším `intersectionRatio`, aspoň 0.6. Ostatní pauza. Jinak by na tabletu hrály 3 až 4 videa naráz a v každém dalším widgetu další.
- Dotyk, klepnutí na kartu, která hraje: video zastaví a samospouštění se zastaví **na celé stránce** (nesmí se hned rozjet video v jiném widgetu), dokud zastavená karta neodjede z obrazovky (ratio pod 0.1). Pohyblivý obsah tak jde vždy zastavit (WCAG 2.2.2).
- Dotyk, klepnutí na kartu, která nehraje: zruší všechny ruční pauzy a pustí tuhle kartu, dokud neodjede z obrazovky. Pak se zase vybírá podle viditelnosti.
- Dotyk + `prefers-reduced-motion: reduce`: nic se nespouští samo, klepnutí na kartu přepíná play/pause.
- Detekce myši musí být stejná jako v CSS: `(hover: hover) and (pointer: fine)` = myš. CSS schovává šipky na `(hover: none), (pointer: coarse)`.
- `message` listener: kontrolovat `e.origin === 'https://player.mediadelivery.net'` a přiřazovat zprávu k přehrávači přes `e.source === iframe.contentWindow`. Listener a seznam přehrávačů držet jen jednou, i když se init spustí znovu (editor, AJAX).
- Iframe je schovaný pod náhledem a má `pointer-events: none`, proto `tabindex="-1"`: klávesnicí se na něj nemá dát dostat.
- Init značka `data-pobo-video-carousel-init` na `.rc-video-carousel`. Schválně jiná než `data-pobo-init`, ten si nastavuje runtime karusel na stejném elementu.

### c) Poměr stran videa

CSS emuluje `object-fit: cover` (Bunny video do iframe vždy vpasuje celé s pruhy). Potřebuje k tomu poměr stran nahraného videa v proměnné `--pobo-video-carousel-iframe-aspect-ratio` (výchozí `16 / 9`). Video na výšku (9:16) by bez správné hodnoty mělo v kartě černé pruhy.

Řešení přes runtime (`media_file` rozměry videa nemá): vzít `naturalWidth / naturalHeight` z `__video-img` (po jeho `load`, případně hned, když je `complete`) a nastavit na `__video` inline proměnnou `--pobo-video-carousel-iframe-aspect-ratio: {w} / {h}`. Tak to dělá ukázka v `generic.html`.

### d) Stav: hotovo v `pobo-plugin`, větev `video-carousel`

Bod 3 je implementovaný v repozitáři `pobo-plugin` (z něj se builduje `editor.js`). Body 1 a 2 (typ widgetu, migrace, šablona) zůstávají na backendu.

- `src/editor/widget/VideoCarousel.ts`: vložení přehrávače, lazy načítání přes dva IntersectionObservery, ovládání přes player.js, hover na myši, výběr jednoho videa na dotyku, ruční pauza, reduced motion, poměr stran z náhledu. Init značka `data-pobo-video-carousel-init`.
- Spouští se všude, kde se spouští `Carousel`: `editor.ts`, `b2b.ts`, `LazyLoad` (event `pobo:reinit:lazyload`), `LiveTemplate`.
- Proti ukázce v `generic.html` navíc:
  - při každém initu se zapomenou přehrávače, jejichž karta už není v DOM (LiveTemplate přepisuje obsah),
  - dotyk bez IntersectionObserveru: klepnutí video pustí nebo zastaví (ukázka by nepustila nic).
- Opravy šipek v `src/editor/widget/Carousel.ts` (všechny body z 3a), jen pro `.rc-video-carousel` (viz 3e):
  1. šipka posouvá o `floor(viditelné karty) × (šířka karty + gap)`, bez změřitelné karty o `inner.clientWidth`,
  2. viditelnost šipek se počítá hned při initu a při změně velikosti (ResizeObserver), obě se schovají, když `scrollWidth <= clientWidth`,
  3. šipky nemají `id`,
  4. šipky mají `aria-label` podle `<html lang>` (cs, sk, pl, hu, de, ro, jinak en).
- Rychlost startu po najetí (změřeno v prohlížeči): Bunny začne hrát do 40 ms po příkazu `play`. Původně se náhled schoval až zhruba za 0,75 s (dotaz `getCurrentTime` po 150 ms, k tomu 250 ms zdržení kvůli tlačítku play a 300 ms prolínání v CSS). Teď se `getCurrentTime` posílá každých 40 ms, zdržení 250 ms je pryč a náhled se schová 65 až 90 ms po najetí. Tlačítko play Bunny ukazuje jen v pauze, po příkazu `play` ho na snímcích nebylo vidět ani jednou. V `rc-video-carousel.scss` se zkrátilo prolínání náhledu z `.3s` na `.12s`, delší prolínání ukazovalo dvojitý obraz, protože snímek videa se od náhledu liší. Čisté hrající video je vidět zhruba 160 ms po najetí.
- Změna kroku a šipek platí jen pro videokarusel, ostatní karusely běží na produkčním kódu beze změny. Hotovo podle 3e v commitu `126c085`.
- Testy: `tests/editor/widget/VideoCarousel.test.ts`, `tests/editor/widget/Carousel.test.ts`.
- Opravy po nezávislém review (commit `43e9246`):
  - přehrávání se potvrdí až po dvou po sobě rostoucích odpovědích `getCurrentTime`. Odpovědi nemají ID dotazu, takže opožděná odpověď z předchozího `play` (najetí, rychlé odjetí, znovu najetí) by jinak schovala náhled nad pauznutým videem. Start po najetí je teď 110 až 130 ms,
  - když přehrávač neodpoví do 10 s, při dalším najetí nebo autoplay se ho runtime ptá znovu,
  - na dotyku se ignoruje klepnutí na kartu, jejíž video je vidět méně než z 10 %,
  - `VideoCarousel` se spouští před `Carousel`. Produkční kód karuselu spadne na `.pb-carousel-container` bez `.pb-carousel-inner` a shodil by i videokarusel (ve všech čtyřech místech, kde se spouští).
- Ověřeno v prohlížeči (Chromium): nedostupné video zůstane na náhledu bez chyb v konzoli, karta bez ID nic nedělá, chybějící náhled = video hraje s výchozím poměrem 16 / 9. Zpomalené požadavky na Bunny (1,5 s na každý): náhled s indikátorem zůstane, dokud video nehraje (asi 5 s), načítání Bunny není vidět. Návrat zpět v prohlížeči: nic se nezdvojí, hover i autoplay fungují (bfcache v testovacím prohlížeči ověřit nešlo).
- **Datová náročnost (původní měření, před úpravou níže):** `preload=true` stahuje video i bez interakce. Změřeno na testovacím eshopu (pobo.myshoptet.com, karusel s 8 videi, sloupec obsahu 719 px, 3 načtené přehrávače): desktop bez najetí 4,3 MB za 10 s, z toho 2,5 MB video, za 60 s 4,8 MB (video už neroste, zbytek jsou měřicí požadavky Bunny, asi 5 kB/s). Mobil (3 přehrávače, 1 hraje sám) 7,6 MB za 10 s, za 60 s 8,0 MB. Přednačítání tedy po začátku videa skončí, ale stojí asi 1,4 MB na přehrávač. Stahuje se až u widgetu (300 px předem), načtení stránky to nezdrží. Hotová varianta C (commit `5afc96e`): bez přednačítání pro šetření daty (`saveData`) a pomalé připojení (`effectiveType` 3g a horší), Safari tyto údaje neposkytuje.
- Úprava dat (commit `5ead88d`), rozhodnuto: `levelCap=true` (Bunny omezí kvalitu podle velikosti přehrávače) všude kromě karuselu s jediným videem na desktopu, který je přes celou šířku widgetu a s omezením je rozmazaný. Na dotyku se přehrávače nevkládají dopředu, vkládá se jen přehrávač karty, která má hrát. Mobil na testovacím eshopu: za 10 s 1,0 MB místo 7,6 MB, první video naběhne za 0,8 s, po swipu na další kartu za 0,3 s (rychlé připojení, na pomalém 1 až 3 s, mezitím je vidět náhled).
- `allow` iframe má navíc `fullscreen` (commit `c9d5b51`): Safari jinak při každém načtení hlásí v konzoli „Permission policy 'Fullscreen' check failed“ z přehrávače Bunny.
- Testovací eshop pobo.myshoptet.com (nový `editor.js` podvržený přes Playwright, videokarusel vložený do stránky): starý karusel se chová stejně jako s produkčním `editor.js` (desktop i mobil: kroky, šipky, `id`, bez chyb). Videokarusel přebírá font eshopu, se Shoptetem se nic netluče, jediná chyba v konzoli je ze skriptu Facebooku a je tam i bez změn.
- BrowserStack (automaticky, testovací eshop): Safari na macOS najetí → video 0,24 s, Firefox na Windows 0,54 s, Chrome na Samsung Galaxy S23 video samo naběhne a klepnutí ho zastaví. Bez chyb v konzoli.
- `playsinline=true` v URL přehrávače (commit `c7dcbd8`), aby iPhone nepouštěl video ve svém přehrávači přes celou obrazovku.
- Ruční test na iPhonu a iPadu (Safari, testovací stránka přes dočasnou veřejnou adresu): první video se samo pustí, při posunu karuselu se pustí další, klepnutí video zastaví a vrátí náhled. Oranžové tlačítko Bunny se neobjevilo, nic se neotevřelo přes celou obrazovku. iPad se chová stejně jako iPhone. Neověřeno: úsporný režim iPhonu (automatické přehrávání pak neproběhne, zůstane náhled s ikonou play).

Po nasazení nového `editor.js` se dají z `rc-video-carousel.scss` smazat pravidla, která skrývají šipky podle počtu položek (`&:has(.rc-video-carousel__item:last-child:nth-child(-n+4))` a další). Dřív ne, jinak by šipky zůstaly vidět i tam, kde není kam posouvat.

### e) Zadání: změny karuselu jen pro videokarusel

**Stav: hotovo** v `pobo-plugin`, commit `126c085`. `git diff 88c5785^ -- src/editor/widget/Carousel.ts` nemá žádný odebraný ani změněný řádek, v produkční třídě přibyla jen podmínka `rc-video-carousel`. Testy podle zadání jsou v `tests/editor/widget/Carousel.test.ts`. V prohlížeči na všech karuselech z `generic.html` (1400 a 390 px): staré karusely posouvají o šířku widgetu, mají `id` a nemají `aria-label` ani nastavení šipek při načtení. Videokarusel posouvá po celých kartách, levá šipka je na začátku skrytá a při 1 a 3 videích na desktopu nejsou šipky žádné. Na skutečném eshopu se starým karuselem zatím ověřeno není.

**Proč.** `pb-carousel` mají v popiscích tisíce produktů na mnoha eshopech. Změny v `Carousel.ts` (commity `88c5785` a `3596fe1`) mění, co zákazník na všech těch stránkách vidí:

1. Šipka posouvá o celé karty místo o šířku widgetu a cíl se přichytává ke kartám.
2. Šipky se nastaví hned při načtení: levá na začátku zmizí a obě zmizí, když se karty vejdou. Dřív byly vidět obě až do prvního posunu.
3. Šipky ztratily `id="left"` / `id="right"`. V `pobo-widget-sdk` na ně nic necílí, ale vlastní CSS klientů ověřit nejde.
4. ResizeObserver, `aria-label`, přeskočení karuselu bez `.pb-carousel-inner`.

První verze nového kroku už jednou starší karusely rozbila. Karty v nich mají odsazení marginem, ne `gap`, takže krok vycházel kratší a karty se s každým kliknutím posouvaly mimo (opraveno v `3596fe1`). Takových rozdílů mezi starými karusely může být víc a projít ručně všechny eshopy nejde. Videokarusel nové chování potřebuje, ostatní karusely ne. Proto se nové chování zapne jen pro něj.

Vlastní karusel pro videa nevzniká: zdvojil by šipky, jejich styly a proměnné a každá oprava by se dělala dvakrát.

**Co udělat v `pobo-plugin`, `src/editor/widget/Carousel.ts`:**

1. Karusel bez třídy `rc-video-carousel` se musí chovat **přesně jako v produkčním `editor.js`** (stav před `88c5785`). Nejjistější je vrátit pro něj původní kód beze změny, ne ho přepisovat:
   - šipky přes `innerHTML` včetně `id="left"` / `id="right"`, bez `aria-label`,
   - krok `carouselElement.offsetWidth`,
   - viditelnost šipek jen v debounced scroll handleru, bez výpočtu při initu, bez ResizeObserveru,
   - `data-pobo-init` nastavený na stejném místě jako dřív.
2. Karusel s třídou `rc-video-carousel` (na stejném elementu jako `pb-carousel-container`) dostane nové chování: `carouselTarget`, `updateCarouselArrows` při initu i při změně velikosti, `aria-label`, bez `id`.
3. Rozhodnutí podle třídy jednou při initu, např. `const enhanced = carouselElement.classList.contains('rc-video-carousel')`. Žádná jiná podmínka (lang, šířka, počet karet) do starého chování zasahovat nesmí.

**Testy (`tests/editor/widget/Carousel.test.ts`):**

- Starý karusel: po initu jsou obě šipky viditelné, mají `id="left"` / `id="right"` a nemají `aria-label`. Klik doprava posune `scrollLeft` přesně o `offsetWidth` kořene.
- Videokarusel: levá šipka je skrytá hned po initu, obě se skryjí, když `scrollWidth <= clientWidth`, a posun jde po celých kartách.
- Na jedné stránce starý i nový karusel vedle sebe: každý se chová podle svého.

**Přejímka:**

- Kód starého chování proti produkční verzi `Carousel.ts` nesmí mít žádný jiný rozdíl než podmínku `enhanced`. Ověřit přes `git diff` proti commitu před `88c5785`.
- Ruční kontrola na jednom eshopu se starým karuselem (inline-block karty s marginem): šipky a posun stejné jako dnes.
- Ruční kontrola videokaruselu: levá šipka skrytá na začátku, posun po celých kartách, při 1 až 4 videích na desktopu žádné šipky.

CSS v `rc-video-carousel.scss` se kvůli tomu nemění. Pravidla, která skrývají šipky podle počtu videí, smí zmizet až po nasazení `editor.js` s tímto chováním (viz konec 3d).

## 4. Do budoucna

- Rozhodnuto: po odjetí kurzoru se vrací náhled, video nezůstává vidět pauznuté. V pauze Bunny přes video trvale ukazuje velké tlačítko play (otestováno, nezmizí ani po 4 s). Kdyby to mělo být jinak, šlo by velké tlačítko vypnout v nastavení přehrávače vlastní Bunny knihovny jen pro karusel, nebo přejít na přímé MP4 (níže).

- Přímé soubory v Bunny: `play_720p.mp4` i `playlist.m3u8` z pull zóny teď vrací 403. Kdyby se v knihovně povolily (MP4 fallback / bez token auth), mohl by runtime místo iframe vkládat `<video>`. Odpadlo by schovávání ovládání, ořez přes zvětšený iframe i řízení přes postMessage. Díky facade by se to dalo změnit jen v `editor.js`, markup by zůstal.
