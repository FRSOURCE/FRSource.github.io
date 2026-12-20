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

# Testy ze screenshotami nie są flaky, to Twoje środowisko takie jest

Każdy zespół, który wdraża testy regresji wizualnej, przechodzi przez ten sam scenariusz. Tydzień pierwszy: „wow, wyłapało prawdziwy błąd". Tydzień szósty: „czemu to wywala się na CI, a lokalnie przechodzi?". Tydzień dwunasty: ktoś podnosi próg, ktoś inny dodaje `test.skip` i zestaw testów po cichu umiera.

Słowo, po które sięgamy, to _flaky_. Ale flaky sugeruje losowość, a test ze screenshotem to jeden z najmniej losowych testów, jakie można napisać. Ten sam kod, ta sama przeglądarka, ta sama maszyna, te same piksele. Skoro piksele się zmieniły, zmieniło się coś w środowisku, i zwykle da się to znaleźć.

Przejdźmy przez najczęstszych podejrzanych, mniej więcej w kolejności, jak często dają się we znaki.

## Screenshot to artefakt builda

Screenshot nie jest zdjęciem Twojej aplikacji. To zdjęcie Twojej aplikacji wyrenderowanej przez konkretny stos:

```
twój kod + dane + czas + build przeglądarki + stos tekstowy OS + fonty + GPU/rasteryzer + viewport
```

Test funkcjonalny zależy tylko od pierwszej części tego równania. Test wizualny zależy od wszystkiego. Gdy „flaczy", nie pytaj więc, jak sprawić, żeby tolerował różnicę. Zapytaj, który element równania się właśnie ruszył.

## Podejrzany 1: fonty

Fonty to przyczyna numer jeden i najbardziej podstępna, bo strona dla człowieka _wygląda_ dobrze.

- Font, o który prosi Twój CSS, nie jest zainstalowany w obrazie CI, więc przeglądarka podstawia inny.
- To web font, który nie zdążył się załadować, gdy robiony jest screenshot.
- To ta sama rodzina fontów, ale w innej wersji albo z innym hintingiem i antyaliasingiem na innym systemie.

Co z tym zrobić:

- Hostuj używane fonty u siebie i czekaj na nie przez `await page.evaluate(() => document.fonts.ready)` przed screenshotem.
- Zainstaluj fonty, na których polegasz, w obrazie CI jawnie, zamiast ufać temu, co dostarcza obraz bazowy.
- Traktuj „jakie fonty ma ten obraz" jako część definicji środowiska testowego.

## Podejrzany 2: ten sam Chromium, inne piksele

Nawet przy tej samej wersji przeglądarki Chrome oddaje rasteryzację tekstu systemowi operacyjnemu. Dlatego screenshot z macOS nigdy nie zgodzi się bajt w bajt ze screenshotem z Linuksa na CI. Baseline nagrany na laptopie jest, mówiąc delikatnie, pamiątką z tego laptopa.

Jak duża jest ta różnica? Dokumentacja pakietu analizy w Pixsame mówi, że ta sama strona różni się w 1 do 9 procent pikseli między macOS, Linuksem i Windowsem. Zapamiętaj tę liczbę do sekcji o progu poniżej.

Rozwiązanie jest nudne i działa: zawsze nagrywaj i porównuj baseline'y w tym samym środowisku. Zwykle oznacza to przypięty obraz kontenera, używany zarówno przez deweloperów (gdy aktualizują baseline'y), jak i przez CI.

```bash
# Uruchom testy wizualne w przypiętym kontenerze zamiast na hoście.
# Podmień tag na dokładną wersję swojego @playwright/test.
docker run --rm -v "$PWD":/work -w /work \
  mcr.microsoft.com/playwright:v<your-playwright-version>-noble \
  npx playwright test --update-snapshots
```

Przypnij tag. Ruchomy tag tylko przenosi flakiness z Twojego kodu do obrazu bazowego.

## Podejrzany 3: czas

Daty, względne znaczniki czasu („3 minuty temu"), odliczania, powitania „dzień dobry". Jeśli UI wie, która jest godzina, to Twój screenshot też wie.

Zamroź zegar, zanim strona się załaduje. W Playwright:

```ts
await page.clock.install({ time: new Date('2026-01-15T10:00:00Z') });
await page.goto('/dashboard');
```

Większość test runnerów ma odpowiednik. Którego byś nie użył, zainstaluj go przed startem aplikacji, żeby żaden timer nie zaplanował się na prawdziwym zegarze.

## Podejrzany 4: ruch i rzeczy, które mrugają

- Przejścia i animacje CSS złapane w połowie.
- Migający kursor w aktywnych polach.
- Karuzele, spinnery, skeletony zamieniające się w prawdziwą treść.
- Płynne przewijanie.

`toHaveScreenshot` w Playwright domyślnie wyłącza animacje CSS i ukrywa kursor, a `matchImage` z Pixsame robi to samo (opcja `deterministicRendering`, domyślnie włączona). Przy reszcie, jak karuzele czy autoodtwarzane wideo, uczciwa odpowiedź brzmi: zatrzymaj je w testowanej aplikacji, np. flagą `?test=1` albo preferencją reduced-motion, zamiast liczyć, że screenshot trafi w dobrą klatkę.

## Podejrzany 5: dane i sieć

Jeśli strona pokazuje dane z prawdziwego backendu, screenshot to migawka humoru tego backendu. Losowe awatary, „polecane dla Ciebie", reklamy, warianty testów A/B, znaczniki czasu w odpowiedziach API.

- Zamockuj albo zasiej dane, żeby to samo zapytanie dawało tę samą odpowiedź.
- Blokuj zewnętrzne widgety, które nie należą do Ciebie.
- Czekaj na _stan_, którego chcesz (zapytanie się skończyło, selektor jest obecny), a nie na dowolny `waitForTimeout`.

## Podejrzany 6: screenshot robiony w złym momencie

Obrazy ładowane leniwie, treść pojawiająca się przy scrollu, layout przesuwający się po hydracji. Test, który „zwykle przechodzi", to często wyścig między screenshotem a ostatnim kawałkiem renderowania. Niech strona sama zgłasza, kiedy jest gotowa, i rób screenshot dopiero wtedy.

## A może po prostu podnieść próg?

Kusi. Tolerancja „1% pikseli może się różnić" sprawia, że czerwień znika. Ale próg to tępe narzędzie: tym samym ruchem ukrywa szum środowiska i małe prawdziwe regresje (przycisk przesunięty o 1px, kolor lekko nie ten). A jak widzieliśmy wyżej, różnica między dwoma systemami może i tak przekraczać te 1%. Zamieniłeś hałaśliwy test na taki, który po cichu kłamie.

Używaj progu, żeby wchłaniać różnice na poziomie antyaliasingu, które już zbadałeś. Jeśli podnosisz go raz za razem, któryś z podejrzanych powyżej wciąż jest na wolności.

## Checklista

Zanim zrzucisz winę na flakiness, sprawdź, czy Twoje testy wizualne:

1. Działają w przypiętym obrazie kontenera, lokalnie i na CI.
2. Mają zainstalowane fonty i czekają na `document.fonts.ready`.
3. Zamrażają zegar przed startem aplikacji.
4. Wyłączają animacje i ukrywają kursor.
5. Używają zamockowanych lub zasianych danych i blokują zewnętrzne treści.
6. Czekają na jawny stan gotowości, a nie na timeout.
7. Mają próg tak niski, jak to możliwe.

## Gdzie jest Pixsame

Pracuję nad [Pixsame](https://pixsame.com), zestawem narzędzi do testów regresji wizualnej, które trzymają baseline'y w Twoim repo. Żadne narzędzie nie zrobi z niedeterministycznego środowiska deterministycznego, ale może ułatwić zobaczenie przyczyny, tak by błąd nie był tylko czerwoną plamą, w którą trzeba się wpatrywać. Dwie rzeczy w [pakiecie dla Playwrighta](https://pixsame.com/playwright/) celują dokładnie w podejrzanych z góry.

Pierwsza to `remoteBrowser()`. Uruchamia przeglądarkę w oficjalnym obrazie Dockera Playwrighta, a test runner, serwer deweloperski i edytor zostają na hoście:

```ts
// playwright.config.ts
import { defineConfig } from '@playwright/test';
import { remoteBrowser } from '@pixsame/playwright-visual-regression-diff/remote';

const remote = remoteBrowser({ keepAlive: true });

export default defineConfig({
    globalSetup: remote.globalSetup,
    globalTeardown: remote.globalTeardown,
    use: { connectOptions: remote.connectOptions },
});
```

Tag obrazu jest wyliczany z wersji Twojego `@playwright/test`, więc piksele, które zatwierdzasz lokalnie, to piksele, które produkuje CI (na GitHub Actions możesz użyć tego samego obrazu jako `container` joba). Pierwsze uruchomienie pobiera około 2 GB, więc warto to zrobić wcześniej.

Druga to komunikat o błędzie. Zaraz po każdym screenshocie Pixsame zapisuje w PNG migawkę layoutu strony. Gdy późniejsze porównanie się nie powiedzie, dopasowuje elementy z obu migawek i mówi, co się stało: zdaniem w stylu „One element moved down by 40 px" zamiast liczby pikseli oraz listą zmian per element (`button.checkout "Checkout": border-radius 8px → 4px`). Zapisuje też, co wyrenderowało każdy obraz, więc diff między baseline'em z macOS a przebiegiem na Linuksie może dostać etykietę `cross-os`, gdy tłumaczą go tylko różnice w renderowaniu, zamiast wyglądać jak regresja. Dzięki temu „wszystko zmieniło się odrobinę" da się rozpoznać na pierwszy rzut oka i odróżnić od jednego obszaru, który naprawdę się zmienił.

## Podsumowanie

Testy wizualne zyskują opinię flaky, bo są uczciwe: zauważają każdą zmianę w stosie renderowania, którą test funkcjonalny ignoruje. Przypnij ten stos, a staną się jednymi z najstabilniejszych testów, jakie masz. Trzymaj niski próg i nudne środowisko.
