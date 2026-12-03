# lib-events: roadmapa

**Wersja planu:** 1.0.0 · **Data:** 2026-12-03 · **Priorytet:** P1 (kolejny etap po P0)
**Szacunek:** 2–3 PR do odbioru zaplanowanego zakresu. To liczba pakietów pracy, nie procent gotowości ani gwarancja wydania.

## Punkt wyjścia

0.1.0: walidacja podzbioru schematu, metadanych dostarczenia i spójności powtórzonych identyfikatorów. Issue #3 dotyczy odbioru migracji.

Wersja źródłowa zapisana w metadanych: `0.1.0`.

Źródła: [main 786335535e](https://github.com/MatPomGit/lib-events/commit/786335535e7362626505e3dfe3a498d9ffd629ad) · [README](https://github.com/MatPomGit/lib-events/blob/786335535e7362626505e3dfe3a498d9ffd629ad/README.md) · [PROJECT_STATE.yaml](https://github.com/MatPomGit/lib-events/blob/786335535e7362626505e3dfe3a498d9ffd629ad/PROJECT_STATE.yaml) · [kod](https://github.com/MatPomGit/lib-events/blob/786335535e7362626505e3dfe3a498d9ffd629ad/src/lib_events/queue.py) · [Issue #3](https://github.com/MatPomGit/lib-events/issues/3).

## Kolejność realizacji

1. **Pierwsze zadanie.** Wypełnić #3 neutralnymi fixture: poprawne/błędne rekordy, wartości nieskończone, replay, konflikt treści pod tym samym ID i reguły stanów dostarczenia.
2. **Weryfikacja.** Zbudować wheel, zainstalować poza drzewem źródeł i porównać z autoryzowanym adapterem konsumenta. W artefakcie nie może być snapshotu migracyjnego.
3. **Odbiór i dalszy zakres.** Skontrolować zakres licencji. Nie dodawać transportu sieciowego ani reguł konkretnego badania do rdzenia.

## Kryterium zamknięcia

Pakiet albo minimalny przepływ offline zweryfikowany poza checkoutem, udokumentowane testy na docelowym SHA i jeden opisany przypadek użycia. Walidacja urządzenia wyłącznie tam, gdzie jest wymagana przez zakres. Stabilne wydanie wymaga dodatkowo niezależnej recenzji, licencji, zgodności kontraktu, autoryzacji oraz testu instalacji wydanego artefaktu.
