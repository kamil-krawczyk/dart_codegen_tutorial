# Generowanie kodu w Dart

Tutorial dla zaawansowanych programistów, którzy używają Darta jako **backendu parsującego i obliczeniowego dla aplikacji graficznych** i chcą przestać pisać ręcznie kod powtarzalny: modele danych i ich serializację, klasy węzłów AST z wizytatorami, dekodery i enkodery formatów binarnych, tablice przeglądowe. Pokazuje całą drogę: od skryptu w `tool/`, przez `build_runner` i gotowe generatory, po własne buildery na `source_gen`, `analyzer` i `code_builder`, z testami, debugowaniem i pomiarami.

Nie powtarza podstaw języka ani narzędzia `dart` — odsyła do [samouczka języka Dart](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/README.md), [tutorialu narzędzia `dart`](https://github.com/kamil-krawczyk/dart_cli_tutorial/blob/main/README.md) i, przy JSON-ie i `drift`, do [tutorialu backendowego](https://github.com/kamil-krawczyk/dart_backend_tutorial/blob/main/README.md).

Wszystkie przykłady zweryfikowano z pakietami `build` 5.0.0, `build_runner` 2.17.1, `build_test` 3.5.23, `source_gen` 4.3.1, `analyzer` 14.7.0, `code_builder` 4.13.0, `dart_style` 3.1.14, `json_serializable` 6.15.2 i `freezed` 4.0.3. Każdy blok kodu był uruchomiony, a wygenerowany kod wklejony jest z prawdziwych buildów.

## Środowisko

- Przykłady sprawdzono na macOS (Apple Silicon, arm64) z **Dart SDK 3.14.2** z Homebrew. Czasy buildów pochodzą z tej maszyny i są orientacyjne.
- Generowany kod nie zależy od systemu — pliki `.g.dart` wygenerowane na macOS przechodzą `build_runner build --only-check` na Linuksie. Części linuksowe modułu 3.2 (`--dart-aot-perf` z `perf`, polecenia CI) uruchomiono w kontenerze Linux arm64 (Podman, obraz `dart:stable` z Dartem 3.14.3).
- Windows jest poza zakresem tutorialu.

## Jak korzystać

1. Sprawdź wersję: `dart --version` (3.14 lub nowsza). API `analyzer` i `source_gen` zmienia się szybko — przy innych wersjach pakietów nazwy mogą się różnić (moduł 0.1 opisuje najważniejsze zmiany).
2. Zacznij od 0.1 i 1.1 — przegląd i model działania `build_runner`. Moduły 2.1–2.5 czytaj po kolei: każdy dokłada jedną warstwę.
3. Przykłady wieloplikowe (pakiet adnotacji, pakiet generatora, aplikacja) są pokazane jako kilka bloków z nazwą pliku w komentarzu na górze. Odtwórz je w osobnym katalogu roboczym, połącz zależnościami `path:` i uruchom `dart run build_runner build`.
4. Pierwszy build w każdym projekcie kompiluje buildery (kilkanaście–kilkadziesiąt sekund). To normalne — kolejne trwają ułamki sekundy.
5. Rób ćwiczenia na końcu modułów, zanim zajrzysz do rozwiązań.

### Konwencje

| Oznaczenie | Znaczenie |
|------------|-----------|
| **Ściągawka** | Na końcu modułu, przed podsumowaniem: najważniejsze cechy tematu i to, co może zaskoczyć, w jednej tabeli |
| **Pułapka** | Miejsce, w którym intuicja (albo stary przykład z internetu) prowadzi do błędu |
| **W aplikacji graficznej** | Jak temat przekłada się na backend obliczeniowy aplikacji graficznej |
| `// Plik: lib/...` | Nazwa pliku w przykładzie wieloplikowym |
| `// ❌ BŁĄD KOMPILACJI` | Kod celowo niepoprawny — z dosłownym komunikatem |
| `// Oczekiwane wyjście:` | Dokładnie to, co wypisze program |
| `// Przykładowe wyjście (zależy od maszyny):` | Prawdziwe wyjście z pomiarów; u ciebie liczby będą inne |

## Spis treści

### 0. Start
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 0.1 | [Generowanie kodu w Dart w pigułce](00-start/01-generowanie-kodu-w-pigulce.md) | intermediate | Dlaczego Dart generuje kod, cztery drogi, status makr i augmentacji w 3.14.2, koszt/zysk, co commitować. |

### 1. build_runner
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 1.1 | [Jak działa build_runner](01-build-runner/01-jak-dziala-build-runner.md) | intermediate | Buildery, fazy, `build.yaml` (`targets`, `generate_for`, `options`), części współdzielone, `watch`/`stop`/`clean`, `--only-check`, usunięte `-d`, typowe błędy. |
| 1.2 | [Gotowe generatory w praktyce: json_serializable i freezed](01-build-runner/02-gotowe-generatory.md) | intermediate | Konwertery, `fieldRename`, `checked`, generyki, brak obsługi `sealed`, `freezed` 4: unie, głęboki `copyWith`, konstruktory główne, koszt kodu. |

### 2. Własne generatory
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 2.1 | [Najprostszy generator: skrypt w tool/](02-wlasne-generatory/01-skrypt-generujacy.md) | intermediate | DSL → kod Darta, `DartFormatter`, tablice przeglądowe (CRC, gamma) a obliczenia w runtime, test aktualności w CI. |
| 2.2 | [Pierwszy własny builder bez source_gen](02-wlasne-generatory/02-pierwszy-builder.md) | advanced | `Builder`, `BuildStep`, `buildExtensions`, wejścia niedartowe, rejestracja w `build.yaml`, opcje, użycie w drugim pakiecie. |
| 2.3 | [source_gen i adnotacje](02-wlasne-generatory/03-source-gen-adnotacje.md) | advanced | `GeneratorForAnnotation`, `SharedPartBuilder`/`PartBuilder`/`LibraryBuilder`, `ConstantReader`, `TypeChecker`, błędy z pozycją; generator wizytatorów AST. |
| 2.4 | [package:analyzer w generatorze — model elementów i typów](02-wlasne-generatory/04-analyzer-elementy.md) | advanced | Model elementów i typów analyzer 14, nullability, generyki, adnotacje na polach, typy z innych bibliotek, `AnalysisContextCollection` poza `build_runner`. |
| 2.5 | [code_builder i dart_style — kod jako drzewo, nie napis](02-wlasne-generatory/05-code-builder.md) | advanced | Kod jako drzewo zamiast sklejania napisów: `Library`, `Class`, `Method`, `refer`, importy z prefiksami, formatowanie. |

### 3. Testy i debugowanie
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 3.1 | [Testowanie generatorów](03-testy-i-debugowanie/01-testowanie-generatorow.md) | advanced | `build_test`: `testBuilder`, `resolveSource`, testy złote, testy błędów, testy kompilujące wygenerowany kod. |
| 3.2 | [Debugowanie i wydajność generatorów](03-testy-i-debugowanie/02-debugowanie-wydajnosc.md) | advanced | `log`, program budujący w `.dart_tool`, AOT/JIT, debugger przez VM Service, czasy buildów, inkrementalność, CI. |

### 4. Projekt
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 4.1 | [Projekt końcowy: generator dekoderów i enkoderów binarnych](04-projekt/01-generator-dekoderow-binarnych.md) | advanced | `@BinaryStruct` z polami `@U16`/`@F32`/`@Array` → `fromBytes`/`writeTo`/`sizeInBytes`, walidacja w czasie generowania, testy, porównanie z kodem ręcznym i dynamicznym. |
