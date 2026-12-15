---
description: >-
    Obraz diffa z czerwoną plamą to interfejs zbudowany dla ludzkich oczu. Oto
    co faktycznie dostaje agent AI do kodowania z testu wizualnego, dlaczego to
    drogie i mgliste oraz jak wygląda lepszy wynik.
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

Co dzieje się dalej, to temat tego wpisu. Spoiler: interfejs zbudowany dla ludzi, czyli diff z czerwoną plamą, słabo pasuje do agentów, i warto zrozumieć dlaczego, zanim wepniesz testy wizualne w pętlę agenta.

## Co widzisz, a co dostaje agent

Kiedy człowiek otwiera obraz diffa, jego układ wzrokowy wykonuje mnóstwo darmowej pracy. Widzimy czerwony obszar, zerkamy na baseline i rozpoznajemy: „aha, przycisk się przesunął" albo „to tylko data". Zajmuje to sekundę.

Agent dostaje co innego:

1. **Tekst w terminalu.** Zwykle nazwę testu, komunikat w stylu „screenshot comparison failed: N pixels differ" i ścieżki do plików.
2. **Opcjonalnie obrazy.** Jeśli agent potrafi i chce otworzyć PNG-i, każdy z nich zamieniany jest na tokeny przez model wizyjny.

Te dwa kanały mają przeciwne problemy.

### Kanał tekstowy jest zbyt cienki

„1204 piksele się różnią (ratio 0.01)" mówi, _ile_, ale nie _co_ ani _gdzie_. To jedna duża rzecz czy tysiąc małych? To komponent, który agent właśnie edytował, czy sąsiad, który się przez to przesunął? Bez oglądania obrazów agent nie ma jak tego stwierdzić.

### Kanał obrazowy jest drogi i mglisty

Otwarcie obrazów rozwiązuje brak odpowiedzi na „co", ale kosztem:

- **Tokeny.** Obrazy kosztują tokeny, koszt zależy od modelu i rozmiaru obrazu, a nieudany test to zwykle co najmniej dwa obrazy (oczekiwany, aktualny) plus nakładka diffa. Screenshot całej strony razy trzy, razy każdy nieudany test, sumuje się w pętli, która może się powtarzać wiele razy w jednym zadaniu. <!-- TODO(pixsame): dodać realne liczby tokenów zmierzone na konkretnym modelu i rozmiarze obrazu. Nie używać liczb z pamięci; patrz pomysły z backlogu #66, #67, #81. -->
- **Mglistość.** Modele wizyjne dobrze opisują, co jest na obrazie, a wyraźnie mniej niezawodnie wychwytują drobną różnicę między dwoma niemal identycznymi obrazami. Subtelne zmiany (kilka pikseli przesunięcia, nieco inny odcień) to dokładnie to, do czego służą testy wizualne. <!-- TODO(pixsame): poprzeć to zmierzonym przykładem zamiast ogólnego twierdzenia przed publikacją. -->
- **Nakładka jest dla ludzi.** Czerwone podświetlenie na screenshocie zasłania piksele, które mają znaczenie, i nic nie mówi o rodzaju zmiany.

Agenci robią więc jedno z dwojga: przelatują tekst i zgadują albo wydają sporo tokenów na oglądanie obrazków i też zgadują.

## Problem zgadywania

Prawdziwe szkody dzieją się właśnie tu. Kilka znanych scenariuszy:

- **„Naprawianie" testu zamiast UI.** Agent widzi porażkę i aktualizuje baseline'y, bo to najkrótsza droga do zielonego. Czasem to słuszne. Czasem właśnie zatwierdził regresję.
- **Zła przyczyna.** Agent zmienił padding `.card`, nieudany screenshot pokazuje też stopkę 8 px niżej, a agent „naprawia" stopkę.
- **Pętla bez postępu.** Poprawia CSS, uruchamia ponownie, dostaje kolejną mglistą porażkę, poprawia znowu.

Żadne z tych zachowań nie wynika z tego, że model jest „zły". Dostał wynik w ludzkim kształcie, z brakującą najważniejszą częścią.

## Co zawiera diff w kształcie dla agenta

Jeśli zaprojektujemy wynik pod odbiorcę, który ma na jego podstawie działać, lista jest krótka:

1. **Rodzaj zmiany.** Tekst się zmienił, kolor, element się przesunął, został dodany lub usunięty, zmienił rozmiar. Nie „piksele się różnią".
2. **Gdzie.** Regiony ze współrzędnymi, żeby agent mógł je zmapować na komponent lub selektor zamiast wpatrywać się w obraz.
3. **Jak duże.** Region szeroki na 4 px to inna historia niż połowa viewportu.
4. **Podsumowanie gotowe do werdyktu.** Zdanie lub dwa, np. „nagłówek przesunął się o 8 px w dół, a wszystko pod nim razem z nim", żeby widać było jedną przyczynę źródłową.
5. **Obrazy na żądanie.** Wskaźniki do obrazów oczekiwanego, aktualnego i diffa, otwieranych tylko wtedy, gdy tekst nie wystarcza.

W postaci JSON wyglądałoby to mniej więcej tak (ilustracyjnie, to nie jest prawdziwy format Pixsame):

```json
{
    "test": "pricing page / desktop",
    "status": "changed",
    "summary": "One region changed: the primary button is 8px lower than in the baseline.",
    "regions": [
        {
            "kind": "moved",
            "box": { "x": 640, "y": 312, "width": 180, "height": 44 },
            "delta": { "x": 0, "y": 8 }
        }
    ],
    "images": {
        "expected": "baseline/pricing-desktop.png",
        "actual": "run/pricing-desktop.png",
        "diff": "run/pricing-desktop.diff.png"
    }
}
```

<!-- TODO(pixsame): zastąpić ilustracyjny JSON prawdziwym formatem wyjścia Pixsame po weryfikacji w repozytorium i napisać, które z tych pól faktycznie są wydane. -->

Dzięki temu agent często może zdecydować bez otwierania żadnego obrazu: „zmieniłem margines przycisku, przycisk przesunął się o 8 px, to zamierzona zmiana, aktualizuję baseline" albo „tego nie ruszałem, trzeba zbadać".

## Trzy zasady wpinania testów wizualnych w pętlę agenta

Niezależnie od używanego narzędzia:

1. **Najpierw tekst, obrazy na końcu.** Daj agentowi zwięzłe, ustrukturyzowane podsumowanie i pozwól mu prosić o piksele tylko wtedy, gdy podsumowanie jest niejednoznaczne.
2. **Nigdy nie pozwalaj na ciche auto-zatwierdzanie.** Aktualizacja baseline'u to decyzja. Niech agent napisze, co się zmieniło i dlaczego jest to zamierzone, a człowiek (albo jasna polityka) niech pilnuje, co jest zatwierdzane.
3. **Najpierw uczyń środowisko deterministycznym.** Agent ganiający za flaky porażkami spala tokeny na szum. Zobacz [Testy screenshotowe nie są flaky. Flaky jest Twoje środowisko](/post/screenshot-tests-arent-flaky-your-environment-is/).

## Gdzie jest Pixsame

[Pixsame](https://pixsame.com) to narzędzie do testów regresji wizualnej od FRSource, a wynik czytelny dla agentów to jeden z powodów, dla których ten temat nas obchodzi.

<!-- TODO(pixsame): opisać na podstawie repozytorium, co Pixsame obecnie daje agentowi (wynik tekstowy, wyniki ustrukturyzowane, wykrywanie „przesunięte vs zmienione" itd.). Wymieniać tylko to, co wydane; planów nie umieszczać w artykule. -->

> **[Placeholder]** Dodaj prawdziwe „przed i po": to samo nieudane uruchomienie widziane przez agenta przez (a) zwykły wynik z liczbą pikseli i (b) wynik Pixsame, wraz z działaniem agenta, które z tego wynikło.

## Podsumowanie

Czerwona plama była świetnym interfejsem dla człowieka na końcu potoku. Agenci to nowy odbiorca o innych potrzebach: nie chcą obrazu różnicy, chcą jej opisu. Daj im zdanie, współrzędne i rodzaj zmiany, a piksele zostaw na przypadki, które ich potrzebują.
