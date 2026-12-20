---
description: >-
    Obraz diffa z czerwoną plamą to interfejs zbudowany dla ludzkich oczu. Oto
    co faktycznie dostaje agent AI do kodowania z testu wizualnego, ile to
    kosztuje i co się stało, gdy zamiast obrazków dałem mu opis zmiany.
head:
    - - meta
      - name: keywords
        content: >-
            agenci AI do kodowania, testy regresji wizualnej, screenshoty, tokeny,
            ustrukturyzowany wynik, Claude Code, Cursor, Pixsame
image:
    src: /post/what-a-visual-diff-looks-like-to-an-ai-coding-agent/splash.webp
    alt: 'Plansza tytułowa: "What a visual diff looks like to an AI coding agent"'
author: frs
---

# Jak wygląda diff wizualny dla agenta AI do kodowania

Twój agent właśnie zmienił plik CSS. Testy wizualne ruszają i padają. Agent dostaje informację „3 screenshoty się różnią" i trzy pliki PNG.

Co dzieje się dalej, to temat tego wpisu. Interfejs zbudowany dla ludzi, czyli diff z czerwoną plamą, słabo pasuje do agentów, i warto zrozumieć dlaczego, zanim wepniesz testy wizualne w pętlę agenta.

## Co widzisz, a co dostaje agent

Gdy człowiek otwiera obraz diffa, jego układ wzrokowy wykonuje mnóstwo darmowej pracy. Widzimy czerwony obszar, zerkamy na baseline i rozpoznajemy „aha, przycisk się przesunął" albo „to tylko data". Zajmuje to sekundę.

Agent dostaje coś innego:

1. Tekst w terminalu. Zwykle nazwę testu, komunikat w stylu „screenshot comparison failed: N pixels differ" i kilka ścieżek do plików.
2. Opcjonalnie obrazy. Jeśli agent otworzy PNG-i, model wizyjny zamienia każdy z nich na tokeny.

Te dwa kanały mają przeciwne problemy.

### Kanał tekstowy jest zbyt cienki

„1,204 pixels differ (ratio 0.01)" mówi ile, ale nie co ani gdzie. Czy to jedna duża rzecz, czy tysiąc małych? Czy to komponent, który agent właśnie edytował, czy sąsiad, który się przesunął przez to? Nie da się tego stwierdzić bez oglądania obrazów.

### Kanał obrazowy działa, ale nie jest za darmo

Bądźmy sprawiedliwi wobec screenshotów: są dobre. W benchmarku, do którego zaraz dojdę, Claude Sonnet 5.5 w Claude Code znalazł 94% zmian, porównując dwa screenshoty. Ale te brakujące 6% nie jest losowe. Na dziesięciu stronach, gdzie zmieniłem tylko line height, zauważył zmianę na jednej. Pomijał też część zmian paddingu i letter spacingu, a to problem, bo subtelne zmiany to dokładnie to, do czego służą testy wizualne.

No i jest cena. Claude Code dokłada do każdego wywołania około 6 900 tokenów własnych instrukcji. Do tego para screenshotów (przed i po, 1280x800) kosztuje około 3 000 tokenów na jedno sprawdzenie. Nieudany test wizualny zwykle przynosi jeszcze trzeci obraz, nakładkę diffa, a ta jest zrobiona dla ludzi: czerwone podświetlenie leży na pikselach, które mają znaczenie, i nie mówi nic o rodzaju zmiany.

## Problem zgadywania

Gdy wynik jest cienki albo drogi, agent zgaduje. Kilka scenariuszy, które możesz znać:

- Naprawia test zamiast UI. Agent widzi błąd i aktualizuje baseline'y, bo to najkrótsza droga do zielonego. Czasem to słuszne. Czasem właśnie zatwierdził regresję.
- Wini złą przyczynę. Agent zmienił padding `.card`, na nieudanym screenshocie stopka jest też 8px niżej, więc „naprawia" stopkę.
- Kręci się w kółko. Poprawia CSS, odpala ponownie, dostaje kolejny mglisty błąd, poprawia znowu.

Żaden z tych przypadków nie oznacza, że model jest zły. Dostał wynik skrojony pod człowieka, z brakującą najważniejszą częścią.

## Co zawiera diff skrojony pod agenta

Jeśli zaprojektujemy wynik dla odbiorcy, który ma na jego podstawie działać, lista jest krótka:

1. Jaki to rodzaj zmiany: tekst, kolor, element przesunięty, dodany, usunięty albo zmieniony rozmiarem. Nie „piksele się różnią".
2. Który element, żeby agent mógł zmapować go na komponent albo selektor, zamiast wpatrywać się w obraz.
3. Jak duża: przycisk szerszy o 4px to inna historia niż sekcja niżej o pół viewportu.
4. Czy zmieniło się coś, co nie miało się zmienić.
5. Obrazy tylko wtedy, gdy tekst nie wystarcza.

Tak to wygląda w `pixsame snap`, poleceniu, które dodałem do [Pixsame](https://pixsame.com/agents/) dokładnie w tym celu. Odpalasz je na stronie przed edycją i jeszcze raz po:

```bash
npx pixsame snap http://localhost:3000/cart   # przed edycją: zapisuje pierwszą migawkę
# ...edycja...
npx pixsame snap http://localhost:3000/cart   # po: mówi, co się różni
```

```
http://localhost:3000/cart at 1280x800: 2 changes since the first capture on commit 25b0fb7:
  - button.checkout "Checkout": border-radius 8px → 4px, padding 12px → 16px; resized 80.3x39 → 88.3x47
  - 1 element moved down by 8 px: p "Total: 24.99"
```

Każda linia to jeden fakt: element, właściwość, obie wartości. Zmiana paddingu powiększyła przycisk, a akapit pod nim przesunął się w dół z tego powodu, i widać to bez otwierania choćby jednego obrazu. Gdy layout nie potrafi wyjaśnić zmiany (canvas, obrazek), `snap` zapisuje mały wycinek przed i po i wypisuje ścieżki, więc agent może obejrzeć dwa malutkie obrazki zamiast dwóch pełnych screenshotów.

To nie jest test, więc nie ma baseline'u do zatwierdzania. Obie migawki pochodzą z tej samej przeglądarki na tej samej maszynie, a każda jest robiona dwa razy, więc to, co różni się między nimi (zegar, karuzela), jest pomijane i zgłaszane jako pominięte.

## Czy agent zmienił coś jeszcze?

Najbardziej lubię `--only`. Mówisz poleceniu, który element chciałeś zmienić:

```bash
npx pixsame snap http://localhost:3000/cart --only '.checkout-button'
```

```
http://localhost:3000/cart at 1280x800: 3 changes since the first capture on commit 25b0fb7, 1 of them NOT on .checkout-button:
  - OUTSIDE: text changed on h1: "Cart" → "Basket"
  - button.checkout "Checkout": border-radius 8px → 4px, padding 12px → 16px; resized 80.3x39 → 88.3x47
  - 1 element moved down by 8 px: p "Total: 24.99"
```

Wszystko, co nie dotyczy tego elementu i nie jest przez niego spowodowane, dostaje `OUTSIDE:`, jest wypisane na początku i sprawia, że polecenie kończy się kodem 1. To dokładnie ta sytuacja, w której agent zmienił nagłówek przy stylowaniu przycisku, a liczba pikseli nigdy by Ci tego nie powiedziała. Kod wyjścia 1 to coś, na co pętla agenta może zareagować bez czytania ani słowa.

## Czy to działa?

Zmierzyłem to, ze wszystkimi zwykłymi zastrzeżeniami. Benchmark ma dziesięć małych stron, które napisałem, 29 rodzajów zmian pojedynczej właściwości CSS (290 zmienionych stron) i 30 niezmienionych. Agent za każdym razem dostaje to samo zadanie: wypisz każdą różnicę wizualną. Różni się tylko materiał:

| Co dostał agent        | Znalezione zmiany | Koszt jednej odpowiedzi |
| ---------------------- | ----------------- | ----------------------- |
| Dwa screenshoty        | 94%               | $0.0158                 |
| Wynik `pixsame snap`   | 99%               | $0.0049                 |

Liczby dotyczą Claude Sonnet 5.5 w Claude Code. Bez stałego narzutu agenta wynik `snap` kosztuje około 180 tokenów wejściowych, wobec około 3 000 dla dwóch screenshotów. Przy zmianie line height agent znalazł 1 z 10 ze screenshotów i 10 z 10 z `snap`. Na niezmienionych stronach nikt nie wymyślił różnicy. Gemini 4 Carbon uzyskał 92% ze screenshotów i 100% z `snap`, przez API, a nie w agencie, więc porównywalny jest tylko ten procent.

Zanim zacytujesz te liczby gdziekolwiek, oto czego nie pokazują:

- To dwa modele i jeden rodzaj zmiany: jedna właściwość CSS na jednym elemencie. Prawdziwa zmiana dotyka kilku.
- Strony są małe (od 40 do 80 elementów), a ja napisałem i strony, i narzędzie. Zmieniałem `snap` po pierwszym przebiegu (wtedy znajdował 77%), a potem testowałem go trzy razy na stronach, których nie widział. Wynikiem jest tylko ostatni zestaw.
- Na DiffSpot, benchmarku prawdziwych stron, których nie pisałem, nie ma stron do uruchomienia `snap`, są tylko screenshoty. Tam samo porównanie pikseli z Pixsame podniosło Claude'a z 88% do 94%.

Strony, zmiany, harness i surowe odpowiedzi są w [folderze benchmarku](https://github.com/pixsame/pixsame/blob/main/benchmark/README.md), więc możesz go odpalić ponownie albo spróbować go złamać.

## Trzy zasady wpinania testów wizualnych w pętlę agenta

Niezależnie od narzędzia:

1. Najpierw tekst, obrazy na końcu. Daj agentowi zwięzłe podsumowanie i pozwól mu prosić o piksele tylko wtedy, gdy podsumowanie jest niejednoznaczne.
2. Nigdy nie pozwalaj zatwierdzać po cichu. Aktualizacja baseline'u to decyzja. Niech agent powie, co się zmieniło i dlaczego jest to zamierzone, a człowiek albo jasna polityka zostają w pętli.
3. Najpierw zadbaj o deterministyczne środowisko. Agent gonący flaky błędy spala tokeny na szum. Zobacz [Testy ze screenshotami nie są flaky, to Twoje środowisko takie jest](/post/screenshot-tests-arent-flaky-your-environment-is/).

## Wpięcie w Claude Code

`npx pixsame init` kopiuje do `.claude/skills` skill o nazwie `pixsame-verify`. Uczy on agenta powyższej pętli: migawka przed edycją, edycja, kolejna migawka z `--only`, poprawienie tego, co ma `OUTSIDE:`, i wklejenie `pixsame snap --report` do opisu pull requesta. Skille mają format Agent Skills, więc inni agenci też je przeczytają, jeśli wskażesz `--skills-dir` na właściwy folder.

Z `--hook` dodaje też hook Stop. Gdy agent chce skończyć, a strona, którą migawkował, zmieniła się w sposób, którego nikt jeszcze nie obejrzał, zostaje raz wstrzymany i dostaje listę zmian. Nigdy nie zablokuje go na dobre: brak migawek, zatrzymany serwer deweloperski albo strona, której nie da się otworzyć, pozwalają mu skończyć.

## Podsumowanie

Czerwona plama była świetnym interfejsem dla człowieka na końcu pipeline'u. Agent potrzebuje innego: zdania, elementu, właściwości i dwóch wartości, z pikselami zostawionymi na przypadki, które naprawdę ich potrzebują.
