---
description: >-
    „Flaky" testy wizualne rzadko są losowe. Fonty, rasteryzery, zegary i
    animacje różnią się między uruchomieniami, a każdą z tych rzeczy da się
    przypiąć. Oto checklista, dzięki której screenshoty znów będą nudne.
head:
    - - meta
      - name: keywords
        content: >-
            testy regresji wizualnej, flaky testy, CI, screenshoty, Playwright,
            Cypress, fonty, deterministyczne testy, Pixsame
image:
    src: /post/screenshot-tests-arent-flaky-your-environment-is/splash.webp
    alt: 'Plansza tytułowa: "Screenshot tests aren''t flaky, your environment is"'
author: frs
---

# Testy screenshotowe nie są flaky. Flaky jest Twoje środowisko

Każdy zespół, który wdraża testy regresji wizualnej, przechodzi ten sam cykl. Tydzień pierwszy: „wow, złapało prawdziwy błąd". Tydzień szósty: „czemu to pada na CI, a lokalnie przechodzi?". Tydzień dwunasty: ktoś podnosi próg, ktoś inny dodaje `test.skip`, a cały zestaw testów po cichu umiera.

Sięgamy wtedy po słowo _flaky_. Ale flaky sugeruje losowość, a test screenshotowy to jeden z najmniej losowych testów, jakie można napisać. Ten sam kod, ta sama przeglądarka, ta sama maszyna, te same piksele. Jeśli piksele się zmieniły, **zmieniło się coś w środowisku**, i zwykle da się to znaleźć.

Ten tekst to przewodnik po tych „czymś", mniej więcej w kolejności, w jakiej najczęściej dają się we znaki.

## Inny model myślenia

Screenshot nie jest zdjęciem Twojej aplikacji. To zdjęcie aplikacji **wyrenderowanej przez konkretny zestaw technologii**:

```
Twój kod + dane + czas + wersja przeglądarki + systemowy stos tekstu + fonty + GPU/rasteryzer + viewport
```

Test funkcjonalny zależy tylko od pierwszego elementu. Test wizualny zależy od wszystkich. Gdy więc „flakuje", nie pytaj „jak sprawić, żeby to tolerował?". Zapytaj: „który element tego równania się przesunął?".

## Podejrzany 1: Fonty

Fonty to przyczyna numer jeden i najbardziej podstępna, bo dla człowieka strona _wygląda_ dobrze.

- Font, o który prosi CSS, nie jest zainstalowany w obrazie CI, więc przeglądarka używa innego.
- To web font, który nie zdążył się załadować przed zrobieniem screenshota.
- Ta sama rodzina fontów, ale inna wersja albo inne hintowanie i antyaliasing w innym systemie.

Co zrobić:

- Hostuj używane fonty samodzielnie i czekaj na nie: `await page.evaluate(() => document.fonts.ready)` przed screenshotem.
- Zainstaluj potrzebne fonty w obrazie CI jawnie, zamiast ufać temu, co przyniesie obraz bazowy.
- Traktuj „jakie fonty ma ten obraz" jako część definicji środowiska testowego.

## Podejrzany 2: „Ten sam Chromium, inne piksele"

Nawet przy tej samej wersji przeglądarki renderowanie tekstu i kształtów zależy od systemowego stosu fontów, pozycjonowania subpikselowego i użytego rasteryzera. Baseline nagrany na laptopie to, mówiąc delikatnie, pamiątka z tego laptopa.

Rozwiązanie jest nudne i skuteczne: **nagrywaj i porównuj baseline'y zawsze w tym samym środowisku**. Zwykle oznacza to przypięty obraz kontenera, używany zarówno przez developerów (przy aktualizacji baseline'ów), jak i przez CI.

```bash
# Przykład: uruchom testy wizualne w przypiętym kontenerze zamiast na hoście.
# Podmień tag na dokładną wersję swojego test runnera.
docker run --rm -v "$PWD":/work -w /work \
  mcr.microsoft.com/playwright:<your-playwright-version> \
  npx playwright test --update-snapshots
```

Przypnij tag. Ruchomy tag tylko przenosi flakiness z Twojego kodu do obrazu bazowego.

## Podejrzany 3: Czas

Daty, względne znaczniki czasu („3 minuty temu"), odliczania, powitania „dzień dobry". Jeśli UI wie, która jest godzina, to Twój screenshot też wie.

Zamroź zegar, zanim strona się załaduje. W Playwright:

```ts
await page.clock.install({ time: new Date('2026-01-15T10:00:00Z') });
await page.goto('/dashboard');
```

Większość test runnerów ma odpowiednik. Którego byś nie użył, zamroź zegar **przed** startem aplikacji; podmiana po fakcie zostawia już zaplanowane timery na prawdziwym czasie.

## Podejrzany 4: Ruch i rzeczy, które mrugają

- Przejścia i animacje CSS złapane w połowie.
- Migający kursor w aktywnych polach.
- Karuzele, spinnery, skeletony zamieniające się w prawdziwą treść.
- Płynne przewijanie.

`toHaveScreenshot` w Playwright potrafi wyłączyć animacje CSS i ukryć kursor:

```ts
await expect(page).toHaveScreenshot({
    animations: 'disabled',
    caret: 'hide',
});
```

Przy reszcie (karuzele, autoodtwarzane wideo) uczciwa odpowiedź brzmi: zatrzymaj to w testowanej aplikacji, np. flagą `?test=1` albo preferencją reduced-motion, zamiast liczyć, że screenshot trafi w dobrą klatkę.

## Podejrzany 5: Dane i sieć

Jeśli strona pokazuje dane z prawdziwego backendu, screenshot to migawka humoru tego backendu. Losowe awatary, „polecane dla Ciebie", reklamy, warianty testów A/B, znaczniki czasu w odpowiedziach API.

- Zamockuj lub zasiej dane, tak żeby to samo żądanie dawało tę samą odpowiedź.
- Blokuj zewnętrzne widgety, których nie kontrolujesz.
- Czekaj na _stan_, którego potrzebujesz (żądanie zakończone, selektor obecny), a nie na arbitralne `waitForTimeout`.

## Podejrzany 6: Screenshot zrobiony za wcześnie (lub za późno)

Leniwie ładowane obrazy, treści pojawiające się przy przewijaniu, przesunięcia layoutu po hydracji. Test, który „zwykle przechodzi", to często wyścig między screenshotem a ostatnim kawałkiem renderowania. Niech strona sama zgłasza, kiedy jest gotowa, i dopiero wtedy rób screenshot.

## A może po prostu podnieść próg?

Kusi. Tolerancja „1% pikseli może się różnić" sprawia, że czerwień znika. Ale próg to tępe narzędzie: jednym ruchem ukrywa szum środowiska _i_ małe, prawdziwe regresje (przesunięty o 1 px przycisk, lekko inny kolor). Zamieniłeś hałaśliwy test na test, który po cichu kłamie.

Używaj progu do wchłaniania różnic na poziomie **antyaliasingu**, które już zbadałeś, a nie jako zamiennika badania. Jeśli ciągle go podnosisz, któryś z podejrzanych powyżej wciąż jest na wolności.

## Checklista

Zanim zwalisz winę na flaky, sprawdź, czy Twoje testy wizualne:

1. Działają w **przypiętym** obrazie kontenera, lokalnie i na CI.
2. Mają **zainstalowane fonty** i czekają na `document.fonts.ready`.
3. **Zamrażają zegar** przed startem aplikacji.
4. **Wyłączają animacje** i ukrywają kursor.
5. Używają **zamockowanych lub zasianych danych** i blokują zewnętrzne treści.
6. Czekają na **jawny stan gotowości**, a nie na timeout.
7. Mają próg tak **niski**, jak to możliwe.

## Gdzie jest Pixsame

[Pixsame](https://pixsame.com) to narzędzie do testów regresji wizualnej od FRSource. Dobre narzędzie nie zrobi z niedeterministycznego środowiska deterministycznego, ale może ułatwić zobaczenie przyczyny, tak by „to się zmieniło" nie było tylko czerwoną plamą, w którą trzeba się wpatrywać.

<!-- TODO(pixsame): zastąpić ten akapit konkretnymi, zweryfikowanymi informacjami z repozytorium Pixsame: jak raportowane są błędy i które elementy diffa pomagają odróżnić problem środowiska (wszystko lekko się przesuwa) od prawdziwej zmiany (zmienia się jeden obszar). Nie publikować bez sprawdzenia faktów i linku powyżej. -->

> **[Placeholder]** Dodaj tu krótki, prawdziwy przykład: jedno nieudane uruchomienie spowodowane podmianą fontu, z wyglądem wyniku diffa. Źródło: uruchomienie Pixsame na prawdziwym projekcie.

## Podsumowanie

Testy wizualne zyskują opinię flaky, bo są uczciwe: zauważają każdą zmianę w stosie renderowania, którą test funkcjonalny ignoruje. Przypnij ten stos, a staną się jednymi z najstabilniejszych testów, jakie masz. Trzymaj niski próg i nudne środowisko.
