# Widget rc-video-carousel: výchozí obsah

Výchozí obsah widgetu Karusel videí, který obchodník uvidí po vložení widgetu do popisku.
Na devu (client.pobo.dev, widget #2106) je nastavený. Na produkci se nastaví stejně při
založení widgetu. Widget patří do kategorie Nativní video (na devu kategorie není).

## Videa

Všechna 4 videa jsou v Bunny Stream knihovně `632850` (pull zóna `vz-a1b2ec14-8a2.b-cdn.net`),
nahraná v rozlišení 1920 × 1080 (16:9). Karta 4:5 z nich ukazuje prostřední část, hlavní motiv
je proto ve střední třetině záběru. Videa nejsou v médiích Pobo, takže je v editoru nejde vybrat
přes „Vybrat video“. Výchozí obsah je odkazuje přímo přes ID.

| # | Obsah videa | ID videa (GUID) |
|---|---|---|
| 1 | padající kávová zrna | `ad553966-610d-488e-a43c-e7b62ef53249` |
| 2 | namletá káva v páce | `4bf33a83-9398-45ea-9e47-616b809d3f21` |
| 3 | espresso teče z páky | `73885322-a7d4-4403-87ce-12a5ef7772af` |
| 4 | mléko do šálku | `4dc3f6c4-f669-4bf6-8430-0dd9b7c0b61a` |

Bunny odmítá požadavky bez hlavičky Referer (403). Z domén e-shopů i z adminu Pobo se náhled
i přehrávač načtou.

## Postup v adminu (Widgety a komponenty)

1. Root třídu widgetu nastav ve tvaru `pb-<id>-karusel-videi` (na devu `pb-2106-karusel-videi`),
   stejně jako u ostatních widgetů. Nikdy ne `rc-video-carousel`: root třída se vypisuje
   na obal `widget-container` a karusel by pak měl třídu `rc-video-carousel` dvakrát.
   Runtime by do každé karty vložil dva přehrávače a CSS by se aplikovalo i na obal.
   Po změně root třídy je potřeba popisky s widgetem znovu zveřejnit.
2. U widgetu Karusel videí otevři „Nahrát HTML“, vlož markup níže a nahraj ho.
   Pozor: nahrání prvky jen přidá. Pokud widget už nějaké prvky má, staré smaž
   v „Elementy widgetu“ (ikona koše), jinak bude widget obsahovat obojí.
3. V „Elementy widgetu“ klikni na „Aktivovat hromadně“. Tím se zapne editovatelnost
   nadpisů a popisků.
4. U každého prvku `rc-video-carousel__video` (4×) otevři úpravu, zaškrtni
   „Editovatelný element“ a ulož. Bez toho nejde video v editoru vyměnit.
5. U každého nadpisu a popisku (8×) otevři úpravu a vyplň výchozí text pro sk, en, de,
   pl a hu podle tabulky překladů. Nahrání HTML do všech jazyků vloží češtinu.
   Pole `default` nech prázdné.

## Markup k nahrání

```html
<div class="rc-video-carousel pb-carousel-container">
  <div class="rc-video-carousel__inner pb-carousel-inner">
    <div class="rc-video-carousel__item">
      <iframe class="rc-video-carousel__video" src="https://player.mediadelivery.net/embed/632850/ad553966-610d-488e-a43c-e7b62ef53249"></iframe>
      <h3 class="rc-video-carousel__title">Pražíme každý týden</h3>
      <span class="rc-video-carousel__text">Zrna odesíláme nejpozději sedm dní po pražení.</span>
    </div>
    <div class="rc-video-carousel__item">
      <iframe class="rc-video-carousel__video" src="https://player.mediadelivery.net/embed/632850/4bf33a83-9398-45ea-9e47-616b809d3f21"></iframe>
      <h3 class="rc-video-carousel__title">Namleté na espresso</h3>
      <span class="rc-video-carousel__text">Hrubost mletí nastavíme podle vašeho kávovaru.</span>
    </div>
    <div class="rc-video-carousel__item">
      <iframe class="rc-video-carousel__video" src="https://player.mediadelivery.net/embed/632850/73885322-a7d4-4403-87ce-12a5ef7772af"></iframe>
      <h3 class="rc-video-carousel__title">Dvojité espresso</h3>
      <span class="rc-video-carousel__text">Z 18 g kávy připravíte 36 g espressa za 25 sekund.</span>
    </div>
    <div class="rc-video-carousel__item">
      <iframe class="rc-video-carousel__video" src="https://player.mediadelivery.net/embed/632850/4dc3f6c4-f669-4bf6-8430-0dd9b7c0b61a"></iframe>
      <h3 class="rc-video-carousel__title">Cappuccino doma</h3>
      <span class="rc-video-carousel__text">Chuť zrna se v mléce neztratí.</span>
    </div>
  </div>
</div>
```

## Překlady

Překlady nemají kontrolu rodilým mluvčím.

### Karta 1: zrna

| Jazyk | Nadpis | Popisek |
|---|---|---|
| cs | Pražíme každý týden | Zrna odesíláme nejpozději sedm dní po pražení. |
| sk | Pražíme každý týždeň | Zrná odosielame najneskôr sedem dní po pražení. |
| en | Roasted every week | We ship the beans no later than seven days after roasting. |
| de | Jede Woche frisch geröstet | Wir versenden die Bohnen spätestens sieben Tage nach dem Rösten. |
| pl | Palimy co tydzień | Ziarna wysyłamy najpóźniej siedem dni po paleniu. |
| hu | Minden héten pörkölünk | A kávét legkésőbb hét nappal a pörkölés után postázzuk. |

### Karta 2: mletí

| Jazyk | Nadpis | Popisek |
|---|---|---|
| cs | Namleté na espresso | Hrubost mletí nastavíme podle vašeho kávovaru. |
| sk | Namleté na espresso | Hrubosť mletia nastavíme podľa vášho kávovaru. |
| en | Ground for espresso | We set the grind to suit your coffee machine. |
| de | Für Espresso gemahlen | Den Mahlgrad stellen wir passend zu Ihrer Kaffeemaschine ein. |
| pl | Zmielona do espresso | Stopień zmielenia dobierzemy do Twojego ekspresu. |
| hu | Eszpresszóhoz őrölve | Az őrlés finomságát az Ön kávéfőzőjéhez igazítjuk. |

### Karta 3: espresso

| Jazyk | Nadpis | Popisek |
|---|---|---|
| cs | Dvojité espresso | Z 18 g kávy připravíte 36 g espressa za 25 sekund. |
| sk | Dvojité espresso | Z 18 g kávy pripravíte 36 g espressa za 25 sekúnd. |
| en | Double espresso | 18 g of coffee makes 36 g of espresso in 25 seconds. |
| de | Doppelter Espresso | Aus 18 g Kaffee werden in 25 Sekunden 36 g Espresso. |
| pl | Podwójne espresso | Z 18 g kawy przygotujesz 36 g espresso w 25 sekund. |
| hu | Dupla eszpresszó | 18 g kávéból 25 másodperc alatt 36 g eszpresszó készül. |

### Karta 4: cappuccino

| Jazyk | Nadpis | Popisek |
|---|---|---|
| cs | Cappuccino doma | Chuť zrna se v mléce neztratí. |
| sk | Cappuccino doma | Chuť zrna sa v mlieku nestratí. |
| en | Cappuccino at home | The flavour of the beans comes through the milk. |
| de | Cappuccino zu Hause | Der Geschmack der Bohne geht in der Milch nicht unter. |
| pl | Cappuccino w domu | Smak ziarna nie ginie w mleku. |
| hu | Cappuccino otthon | A kávé íze a tejben sem vész el. |
