---
id: "1.1"
title: "Jak działa build_runner"
difficulty: "intermediate"
section: "01-build-runner"
prerequisites:
  - "Generowanie kodu w Dart w pigułce"
  - "Biblioteki, pakiety i widoczność (part / part of)"
---

# 1.1 Jak działa build_runner

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [0.1 Generowanie kodu w Dart w pigułce](../00-start/01-generowanie-kodu-w-pigulce.md), [Biblioteki, pakiety i widoczność](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/09-libraries/01-libraries-packages.md), [dart pub — podstawy](https://github.com/kamil-krawczyk/dart_cli_tutorial/blob/main/05-pakiety/01-dart-pub-podstawy.md)
- **Cele nauki:**
  1. Rozumieć model `build_runner`: zasoby (*assets*), buildery, rozszerzenia wyjść, fazy, budowanie do źródeł albo do cache.
  2. Czytać i pisać `build.yaml`: sekcje `targets` i `builders`, `generate_for`, `options`, `enabled`, `--define`.
  3. Rozumieć, skąd się biorą pliki `*.g.dart`: części współdzielone (*shared parts*) i `combining_builder`.
  4. Używać komend `build`, `watch`, `stop`, `clean` oraz flag `--only-check` i `--keep-modified-outputs`. Wiedzieć, że `--delete-conflicting-outputs` już nic nie robi.
  5. Rozpoznawać typowe błędy po komunikatach.

---

`build_runner` to zwykły pakiet z `dev_dependencies`, a nie część SDK. Uruchamiasz go przez `dart run build_runner <komenda>`. Wyszukuje w zależnościach pakiety z plikiem `build.yaml`, które deklarują **buildery**. Generuje z nich program budujący, kompiluje go (domyślnie AOT) i uruchamia na plikach twojego pakietu. Każdy builder deklaruje z góry, jakie pliki może zapisać dla danego wejścia (`build_extensions`). Dzięki temu `build_runner` zna graf zależności i przy kolejnym uruchomieniu przebudowuje tylko to, co się zmieniło.

---

## 1. Pierwszy build od środka

Pakiet `scena` z jednym modelem. Podstawy `json_serializable` znasz już z [tutorialu backendowego](https://github.com/kamil-krawczyk/dart_backend_tutorial/blob/main/02-rest/02-modele-json.md), więc tu patrzymy na sam mechanizm.

```console
$ dart create -t package scena
$ cd scena
$ dart pub add json_annotation
$ dart pub add dev:build_runner dev:json_serializable
```

```yaml
# Plik: pubspec.yaml (fragment)
environment:
  sdk: ^3.14.2

dependencies:
  json_annotation: ^4.12.0

dev_dependencies:
  build_runner: ^2.17.1
  json_serializable: ^6.15.2
  lints: ^6.0.0
  test: ^1.25.6
```

Podział zależności jest istotny. `json_annotation` zawiera tylko klasy adnotacji (`@JsonSerializable`) i trafia do programu. `json_serializable` (generator, razem z całym `analyzer`) potrzebny jest tylko przy budowaniu, więc jest w `dev_dependencies`. Ten sam podział zastosujesz we własnych generatorach: osobny pakiet adnotacji i osobny pakiet generatora ([2.3](../02-wlasne-generatory/03-source-gen-adnotacje.md)).

```dart
// Plik: lib/src/warstwa.dart
import 'package:json_annotation/json_annotation.dart';

part 'warstwa.g.dart';

@JsonSerializable()
class Warstwa {
  final String nazwa;
  final double krycie;
  final bool widoczna;

  Warstwa({required this.nazwa, this.krycie = 1.0, this.widoczna = true});

  factory Warstwa.fromJson(Map<String, dynamic> json) =>
      _$WarstwaFromJson(json);
  Map<String, dynamic> toJson() => _$WarstwaToJson(this);
}
```

```console
$ dart run build_runner build
  compiling builders/aot
  48s compiling builders/aot
  0s json_serializable on 1 input; lib/src/warstwa.dart
  2s json_serializable on 1 input: 1 output; spent 2s sdk
  0s source_gen:combining_builder on 1 input; lib/src/warstwa.dart
  0s source_gen:combining_builder on 1 input: 1 output
  Built with build_runner/aot in 51s; wrote 2 outputs.
```

Z tego wyjścia da się odczytać cały model działania:

1. **`compiling builders/aot`**: `build_runner` wygenerował program `.dart_tool/build/entrypoint/build.dart`, który importuje wszystkie znalezione buildery, i skompilował go do kodu maszynowego. To trwało 48 s, bo maszyna była obciążona. Na spokojnej maszynie inny projekt kompilował się 13 s. Od wersji 2.14 kompilacja AOT jest domyślna (`--force-jit` przywraca JIT). Przy kolejnych uruchomieniach ten krok jest pomijany, dopóki nie zmienią się zależności.
2. **`json_serializable on 1 input`**: pierwszy builder. Dostał jeden plik pasujący do jego wejścia. Linia `spent 2s sdk` to jednorazowy koszt przygotowania podsumowania SDK dla analizatora.
3. **`source_gen:combining_builder`**: drugi builder, który skleja wynik pierwszego w `warstwa.g.dart` (sekcja 3).
4. **`wrote 2 outputs`**: liczone są oba wyjścia: ukryte w cache i widoczne w `lib/`.

Wynik:

```dart
// Plik: lib/src/warstwa.g.dart (wygenerowany)
// GENERATED CODE - DO NOT MODIFY BY HAND

part of 'warstwa.dart';

// **************************************************************************
// JsonSerializableGenerator
// **************************************************************************

Warstwa _$WarstwaFromJson(Map<String, dynamic> json) => Warstwa(
  nazwa: json['nazwa'] as String,
  krycie: (json['krycie'] as num?)?.toDouble() ?? 1.0,
  widoczna: json['widoczna'] as bool? ?? true,
);

Map<String, dynamic> _$WarstwaToJson(Warstwa instance) => <String, dynamic>{
  'nazwa': instance.nazwa,
  'krycie': instance.krycie,
  'widoczna': instance.widoczna,
};
```

Drugie uruchomienie bez zmian w plikach niczego nie generuje:

```console
$ dart run build_runner build
  0s json_serializable on 1 input; lib/src/warstwa.dart
  0s json_serializable on 1 input: 1 skipped
  0s source_gen:combining_builder on 1 input; lib/src/warstwa.dart
  0s source_gen:combining_builder on 1 input: 1 skipped
  Built with build_runner/aot in 0s; wrote 0 outputs.
```

`skipped` oznacza, że wejścia buildera (plik źródłowy i wszystko, co builder przeczytał, łącznie z rozwiązanymi importami) mają te same skróty (*digest*) co poprzednio. `build_runner` zapisuje to w `.dart_tool/build/asset_graph.json`.

---

## 2. Skąd `build_runner` wie, co uruchomić

Nie rejestrujesz builderów w swoim projekcie. Robi to pakiet generatora we własnym `build.yaml`. Tak wygląda fragment pliku `build.yaml` z `json_serializable` 6.15.2:

```yaml
# Plik: ~/.pub-cache/hosted/pub.dev/json_serializable-6.15.2/build.yaml (fragment)
builders:
  json_serializable:
    import: "package:json_serializable/builder.dart"
    builder_factories: ["jsonSerializable"]
    build_extensions: {".dart": ["json_serializable.g.part"]}
    auto_apply: dependents
    build_to: cache
    applies_builders: ["source_gen|combining_builder"]
```

| Klucz | Znaczenie |
|-------|-----------|
| `import` + `builder_factories` | biblioteka i funkcja najwyższego poziomu `Builder jsonSerializable(BuilderOptions)`. `build_runner` wpisze jej wywołanie do `entrypoint/build.dart` |
| `build_extensions` | dla każdego wejścia `x.dart` builder może zapisać `x.json_serializable.g.part` |
| `auto_apply: dependents` | builder działa w każdym pakiecie, który **bezpośrednio** zależy od `json_serializable`. Inne wartości: `none`, `root_package`, `all_packages` |
| `build_to: cache` | wynik ląduje w `.dart_tool/build/generated/...`, a nie w `lib/` |
| `applies_builders` | „gdy stosujesz mnie, zastosuj też `combining_builder`” |

A tak wygląda `build.yaml` z `source_gen` 4.3.1:

```yaml
# Plik: ~/.pub-cache/hosted/pub.dev/source_gen-4.3.1/build.yaml
builders:
  combining_builder:
    import: "package:source_gen/builder.dart"
    builder_factories: ["combiningBuilder"]
    build_extensions: {".dart": [".g.dart"]}
    auto_apply: none
    build_to: source
    required_inputs: [".g.part"]
    applies_builders: ["source_gen|part_cleanup"]
post_process_builders:
  part_cleanup:
    import: "package:source_gen/builder.dart"
    builder_factory: "partCleanup"
```

Tu widać, jak powstają **fazy**. `required_inputs: [".g.part"]` mówi: „uruchom mnie dopiero po wszystkich builderach, które produkują `.g.part`”. `build_runner` układa z tego kolejność: najpierw wszystkie generatory części (`json_serializable`, `freezed`, twój własny), potem `combining_builder`, a na końcu *post-process builder* `part_cleanup`, który usuwa z cache pośrednie pliki `.g.part`. Trzecim narzędziem do porządkowania kolejności jest `runs_before: ["inny|builder"]`. Kolejności nie ustawia się numerami faz.

> **Pułapka:** `auto_apply: dependents` działa tylko dla **bezpośrednich** zależności. Jeśli pakiet `scena_modele` ma `json_serializable` w `dev_dependencies`, a aplikacja zależy tylko od `scena_modele`, to `build_runner` w aplikacji nie uruchomi generatora dla plików aplikacji. Każdy pakiet, który zawiera adnotowane klasy, musi mieć generator we własnych `dev_dependencies`.

### Ukryte wyjście w cache

```console
$ find .dart_tool/build -type f | grep -v "\.aot"
.dart_tool/build/asset_graph.json
.dart_tool/build/lock/build_runner.lock
.dart_tool/build/entrypoint/build.dart
.dart_tool/build/generated/scena/lib/src/warstwa.json_serializable.g.part
```

Zawartość `warstwa.json_serializable.g.part` to dokładnie środek `warstwa.g.dart` bez nagłówka i bez `part of`. Katalog `.dart_tool/build/generated` dokumentacja `build_runner` nazywa „drzewem artefaktów” (*artifact tree*). Wszystko, co jest w `.dart_tool/build`, to cache, który można bezpiecznie usunąć. Do repozytorium go nie dodajesz. Strukturę `entrypoint/build.dart` i debugowanie skompilowanego programu budującego omawia [3.2](../03-testy-i-debugowanie/02-debugowanie-wydajnosc.md).

---

## 3. `part`, części współdzielone i jeden plik `.g.dart`

Dlaczego dwa buildery, a nie jeden? Klasa może mieć jednocześnie `@JsonSerializable()` i `@freezed`, czyli dwa generatory chcą dopisać kod do **tej samej** biblioteki. Dart pozwala na wiele dyrektyw `part`, ale konwencją ekosystemu jest jeden plik `x.g.dart` na bibliotekę. Rozwiązanie z `source_gen`:

1. Każdy generator zapisuje do cache **część współdzieloną** (*shared part*) `x.<id>.g.part`, bez nagłówka i bez `part of`.
2. `combining_builder` zbiera wszystkie `x.*.g.part`, sortuje je, dodaje nagłówek `// GENERATED CODE` i `part of 'x.dart';`, formatuje całość i zapisuje `x.g.dart` do źródeł.

```mermaid
flowchart LR
    X["lib/x.dart<br/>@JsonSerializable, @Inny"] --> J["json_serializable"]
    X --> I["inny generator<br/>(SharedPartBuilder)"]
    J --> PJ["x.json_serializable.g.part<br/>(cache)"]
    I --> PI["x.inny.g.part<br/>(cache)"]
    PJ & PI --> C["combining_builder<br/>sortuje, dodaje nagłówek<br/>i part of, formatuje"]
    C --> G["lib/x.g.dart<br/>(w źródłach)"]
```

Plik źródłowy musi mieć dyrektywę `part 'x.g.dart';`. Dyrektywa `part` dołącza wygenerowany plik do **tej samej biblioteki**, dzięki czemu generowane funkcje mogą używać prywatnych nazw (`_$WarstwaFromJson`) i widzą wszystkie importy pliku źródłowego (zob. [9.1](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/09-libraries/01-libraries-packages.md)). Część nie może mieć własnych importów. To dlatego generatory części nie dodają importów, a typy z innych bibliotek muszą być zaimportowane w pliku źródłowym. Generatory, które potrzebują własnych importów, piszą osobną bibliotekę (`LibraryBuilder`, [2.3](../02-wlasne-generatory/03-source-gen-adnotacje.md)).

Dyrektywa `part` z inną nazwą niż `.g.dart` oznacza zwykle inny builder. `freezed` pisze na przykład `x.freezed.dart` przez `PartBuilder`, a nie przez część współdzieloną ([1.2](02-gotowe-generatory.md)).

> **Nowość (eksperymentalna):** `build` 5.0.0 dodał `BuildStep.librarySourceSink`, a `build_runner` 2.17 obsługuje buildery z `adds_to_library: true`. Takie buildery dopisują kod do jednej wspólnej części biblioteki bez pośrednictwa `combining_builder`, a `build_runner` sam dodaje lub usuwa brakującą dyrektywę `part`. CHANGELOG opisuje to jako eksperyment („may change following feedback”). `source_gen` 4.3.1 z tego jeszcze nie korzysta, więc gotowe generatory działają po staremu. Więcej w [2.2](../02-wlasne-generatory/02-pierwszy-builder.md).

---

## 4. `build.yaml` w twoim pakiecie: `targets`

W pakiecie, który **używa** generatorów, `build.yaml` jest opcjonalny. Bez niego każdy builder z `auto_apply` działa na wszystkich plikach z domyślnymi opcjami. Plik pozwala zawęzić wejścia i ustawić opcje:

```yaml
# Plik: build.yaml
targets:
  $default:
    builders:
      json_serializable:
        generate_for:
          - lib/src/**.dart
        options:
          field_rename: snake
          include_if_null: false
```

- **`targets: $default:`**: cel (*target*) to zbiór plików pakietu. `$default` bez jawnego `sources:` obejmuje m.in. `lib/**`, `bin/**`, `test/**`, `tool/**`, `web/**`, `example/**`, `benchmark/**`, `assets/**` oraz `pubspec.yaml` (lista `defaultInBuildPackageSources` w źródłach `build_runner`). Pliki spoza tej listy, np. `shaders/**`, trzeba dopisać w `sources:`, inaczej żaden builder ich nie zobaczy. Własnych celów potrzeba rzadko.
- **Klucz buildera** to `pakiet:nazwa` albo `pakiet|nazwa`. Gdy nazwa buildera jest taka sama jak nazwa pakietu, wystarczy sama nazwa (`json_serializable`).
- **`generate_for`**: globy ścieżek, dla których builder ma działać. Zawężenie przyspiesza build w dużym pakiecie.
- **`options`**: dowolna mapa przekazywana do fabryki buildera jako `BuilderOptions.config`. Co w niej wolno ustawić, zależy od generatora. Opcje `json_serializable` mają te same nazwy co pola `@JsonSerializable`, tylko w `snake_case`. Istnieją też `dev_options` i `release_options` (wybierane flagą `--release`).

Wynik dla zmienionego modelu (pole `trybMieszania` zamiast `widoczna`):

```dart
// Plik: lib/src/warstwa.dart
import 'package:json_annotation/json_annotation.dart';

part 'warstwa.g.dart';

@JsonSerializable()
class Warstwa {
  final String nazwa;
  final double krycie;
  final String? trybMieszania;

  Warstwa({required this.nazwa, this.krycie = 1.0, this.trybMieszania});

  factory Warstwa.fromJson(Map<String, dynamic> json) =>
      _$WarstwaFromJson(json);
  Map<String, dynamic> toJson() => _$WarstwaToJson(this);
}
```

```console
$ dart run build_runner build
  0s json_serializable on 1 input; lib/src/warstwa.dart
  0s json_serializable on 1 input: 1 output
  0s source_gen:combining_builder on 2 inputs; bin/main.dart
  0s source_gen:combining_builder on 2 inputs: 1 output, 1 no-op
  Built with build_runner/aot in 0s; wrote 2 outputs.
```

```dart
// Plik: lib/src/warstwa.g.dart (wygenerowany, bez nagłówka)
Warstwa _$WarstwaFromJson(Map<String, dynamic> json) => Warstwa(
  nazwa: json['nazwa'] as String,
  krycie: (json['krycie'] as num?)?.toDouble() ?? 1.0,
  trybMieszania: json['tryb_mieszania'] as String?,
);

Map<String, dynamic> _$WarstwaToJson(Warstwa instance) => <String, dynamic>{
  'nazwa': instance.nazwa,
  'krycie': instance.krycie,
  'tryb_mieszania': ?instance.trybMieszania,
};
```

Warto zauważyć dwie rzeczy:

- `json_serializable` objął tylko `lib/src/warstwa.dart`, ale `combining_builder` ma osobną konfigurację i przejrzał też `bin/main.dart` („1 no-op”: nie było tam żadnej części do sklejenia). Opcje i `generate_for` dotyczą **jednego** buildera.
- `include_if_null: false` w obecnej wersji generuje **element mapy z operatorem null-aware** `'klucz': ?wartosc` (Dart 3.8+): wpis jest pomijany, gdy wartość to `null`. Starsze wersje generowały pomocniczą funkcję. Kod sprzed aktualizacji może więc dać zupełnie inny diff, mimo że zachowuje się tak samo.

```dart
// Plik: bin/main.dart
import 'package:scena/src/warstwa.dart';

void main() {
  final w = Warstwa(nazwa: 'Tło', krycie: 0.5);
  print(w.toJson());
  final z = Warstwa.fromJson({'nazwa': 'Cień', 'tryb_mieszania': 'mnozenie'});
  print('${z.nazwa} ${z.krycie} ${z.trybMieszania}');
}
// Oczekiwane wyjście:
// {nazwa: Tło, krycie: 0.5}
// Cień 1.0 mnozenie
```

### Opcje z wiersza poleceń i wyłączanie buildera

`--define` nadpisuje opcje bez edycji pliku. Składnia to `builder=opcja=wartość`:

```console
$ dart run build_runner build --define "json_serializable=field_rename=pascal"
...
$ grep "json\['" lib/src/warstwa.g.dart
  nazwa: json['Nazwa'] as String,
  krycie: (json['Krycie'] as num?)?.toDouble() ?? 1.0,
  trybMieszania: json['TrybMieszania'] as String?,
```

Następny `build` bez `--define` przywraca `snake`, bo zmiana opcji unieważnia wyniki buildera.

`enabled: false` wyłącza builder w danym celu. Wtedy `build_runner` **usuwa** wcześniej wygenerowane przez niego pliki:

```yaml
# Plik: build.yaml
targets:
  $default:
    builders:
      json_serializable:
        enabled: false
```

```console
$ dart run build_runner build
  Built with build_runner/aot in 0s; wrote 0 outputs.
$ ls lib/src
warstwa.dart
```

---

## 5. Komendy: `build`, `watch`, `stop`, `clean`

```console
$ dart run build_runner --help
Dart build tool.

Usage: build_runner <command> [arguments]

Global options:
-h, --help    Print this usage information.

Available commands:
  build   Builds the current package.
  clean   Deletes the package or workspace build cache. The next build will be a
          full build.
  run     Builds the current package, executes a script.
  serve   Continuously builds and serves the current package.
  stop    Stops `watch` and `serve` commands in the same package or workspace.
  test    Builds the current package then runs tests.
  watch   Continuously builds the current package.

Run "build_runner help <command>" for more information about a command.
```

**`watch`** robi pełny build, a potem obserwuje pliki i przebudowuje po każdej zmianie. Tak wyglądał log, gdy w trakcie działania dodałem do `Warstwa` pole `final int? kolejnosc;` (i parametr konstruktora), a potem zmieniłem datę modyfikacji `README.md` (`touch`):

```console
$ dart run build_runner watch
  0s json_serializable on 1 input; lib/src/warstwa.dart
  0s json_serializable on 1 input: 1 skipped
  0s source_gen:combining_builder on 1 input; lib/src/warstwa.dart
  0s source_gen:combining_builder on 1 input: 1 skipped
  Built with build_runner/aot in 0s; wrote 0 outputs.

Starting build #2.

  0s json_serializable on 1 input; lib/src/warstwa.dart
  0s json_serializable on 1 input: 1 output
  0s source_gen:combining_builder on 1 input; lib/src/warstwa.dart
  0s source_gen:combining_builder on 1 input: 1 output
  Built with build_runner/aot in 0s; wrote 2 outputs.
Exiting as requested by another build_runner process.
```

`touch README.md` nie wywołał buildu #3: od 2.17 `watch` nie buduje, gdy zmiana nie może wpłynąć na żadne wyjście. Ostatnią linię wypisał `watch` po komendzie **`stop`** wydanej w drugim terminalu:

```console
$ dart run build_runner stop
Waiting for already-running build_runner.
```

`build_runner` używa blokady (`.dart_tool/build/lock`). Druga komenda w tym samym pakiecie czeka na pierwszą, a uruchomienie `build` przy działającym `watch` zamyka `watch` po bieżącym buildzie. Dwa procesy nie piszą więc jednocześnie do tych samych plików.

**`clean`** usuwa cache:

```console
$ dart run build_runner clean
$ ls .dart_tool/build
lock
```

Wygenerowane pliki w `lib/` zostają. Usunięte są graf, drzewo artefaktów i skompilowany program budujący, więc następny build znów zacznie od `compiling builders/aot`. Po `clean` w powyższym projekcie `watch` kompilował buildery 37 s.

> **W aplikacji graficznej:** przy pracy nad modelami sceny trzymaj `watch` w osobnym terminalu. Nawet z kilkudziesięcioma modelami inkrementalny build trwa poniżej sekundy, a analizator w edytorze widzi nowe pola od razu. `clean` uruchamiaj dopiero wtedy, gdy podejrzewasz uszkodzony cache, np. po przełączeniu gałęzi z innymi wersjami generatorów.

---

## 6. Pliki wygenerowane, ręcznie poprawione i konfliktowe

Od wersji 2.16 `build_runner` **zawsze naprawia** wygenerowane pliki, które ktoś zmienił ręcznie:

```console
$ echo "// moja poprawka" >> lib/src/warstwa.g.dart
$ dart run build_runner build
  0s json_serializable on 1 input; lib/src/warstwa.dart
  0s json_serializable on 1 input: 1 skipped
  0s source_gen:combining_builder on 1 input; lib/src/warstwa.dart
  0s source_gen:combining_builder on 1 input: 1 fixed
  Built with build_runner/aot in 0s; wrote 1 output.
$ tail -1 lib/src/warstwa.g.dart
};
```

Stare zachowanie (zachowanie ręcznych zmian do czasu zmiany wejścia) daje `--keep-modified-outputs`.

**Plik, który koliduje z wyjściem**: jeśli napiszesz ręcznie `rysik.g.dart`, a builder ma zapisać plik o tej samej nazwie, `build_runner` go nadpisze bez pytania:

```console
$ printf "// napisane ręcznie\npart of 'rysik.dart';\n" > lib/src/rysik.g.dart
$ dart run build_runner build
  0s json_serializable on 2 inputs; lib/src/rysik.dart
  0s json_serializable on 2 inputs: 1 skipped, 1 output
  0s source_gen:combining_builder on 2 inputs; lib/src/rysik.dart
  0s source_gen:combining_builder on 2 inputs: 1 skipped, 1 output
  Built with build_runner/aot in 0s; wrote 2 outputs.
$ head -1 lib/src/rysik.g.dart
// GENERATED CODE - DO NOT MODIFY BY HAND
```

Kiedyś `build_runner` pytał o zgodę albo wymagał flagi `--delete-conflicting-outputs` (`-d`). Od 2.7 kasuje zawsze, a obecnie flaga jest na liście usuniętych opcji:

```console
$ dart run build_runner build -d
W These options have been removed and were ignored: --delete-conflicting-outputs
  0s json_serializable on 1 input; lib/src/warstwa.dart
  0s json_serializable on 1 input: 1 skipped
  0s source_gen:combining_builder on 2 inputs; bin/main.dart
  0s source_gen:combining_builder on 2 inputs: 2 skipped
  Built with build_runner/aot in 0s; wrote 0 outputs.
```

> **Pułapka:** w README i skryptach CI wciąż roi się od `build_runner build -d`. Nie psuje to niczego, ale sugeruje, że bez flagi coś mogłoby pójść inaczej. Usuń ją. Ręcznie pisanym plikom nie nadawaj nazw, które pasują do `build_extensions` jakiegoś buildera (`*.g.dart`, `*.freezed.dart`).

### `--only-check`: bramka w CI

```console
$ echo "// moja poprawka" >> lib/src/warstwa.g.dart
$ dart run build_runner build --only-check
  0s json_serializable on 1 input; lib/src/warstwa.dart
  0s json_serializable on 1 input: 1 skipped
  0s source_gen:combining_builder on 1 input; lib/src/warstwa.dart
  0s source_gen:combining_builder on 1 input: 1 fixed
E Verify failed due to Incorrect|Missing|Unexpected:
  
  I lib/src/warstwa.g.dart
  Failed to build with build_runner/aot in 0s; wrote 1 output.
$ echo $?
1
```

Litera przed ścieżką oznacza rodzaj różnicy: `I` (*Incorrect*) to plik z inną treścią, `M` (*Missing*) to brakujący plik, `U` (*Unexpected*) to plik, którego być nie powinno. Mimo komunikatu „wrote 1 output” plik na dysku pozostał niezmieniony: `--only-check` niczego nie zapisuje w drzewie źródeł. Ta flaga zastępuje stary wzorzec „zbuduj i sprawdź `git diff --exit-code`”. Konfigurację CI rozwija [3.2](../03-testy-i-debugowanie/02-debugowanie-wydajnosc.md).

---

## 7. Typowe błędy i ich komunikaty

### Brak dyrektywy `part`

```dart
// Plik: lib/src/pedzel.dart (bez `part 'pedzel.g.dart';`)
import 'package:json_annotation/json_annotation.dart';

@JsonSerializable()
class Pedzel {
  final double rozmiar;
  Pedzel(this.rozmiar);
  factory Pedzel.fromJson(Map<String, dynamic> json) => _$PedzelFromJson(json);
}
```

```console
$ dart run build_runner build
  0s json_serializable on 2 inputs; lib/src/pedzel.dart
  0s json_serializable on 2 inputs: 1 skipped, 1 output
  0s source_gen:combining_builder on 2 inputs; lib/src/pedzel.dart
W source_gen:combining_builder on lib/src/pedzel.dart:
  pedzel.g.dart must be included as a part directive in the input library with:
      part 'pedzel.g.dart';
  0s source_gen:combining_builder on 2 inputs: 1 skipped, 1 no-op
  Built with build_runner/aot in 0s; wrote 1 output.
$ echo $?
0
```

To tylko ostrzeżenie (`W`), a kod wyjścia wynosi 0. Błąd wyjdzie dopiero przy analizie (`_$PedzelFromJson` nie istnieje). W CI nie polegaj więc na samym kodzie wyjścia `build_runner`. Uruchamiaj też `dart analyze`.

### Plik poza `generate_for`

Plik `lib/narzedzia/pedzel.dart` (z poprawnym `part`) przy `generate_for: [lib/src/**.dart]`:

```console
$ dart analyze lib/narzedzia
Analyzing narzedzia...

  error - pedzel.dart:3:6 - Target of URI hasn't been generated: 'package:scena/narzedzia/pedzel.g.dart'. Try running the generator that will generate the file referenced by the URI. - uri_has_not_been_generated
  error - pedzel.dart:9:57 - The method '_$PedzelFromJson' isn't defined for the type 'Pedzel'. Try correcting the name to the name of an existing method, or defining a method named '_$PedzelFromJson'. - undefined_method

2 issues found.
```

Sam `build_runner` niczego nie zgłasza, bo plik nie jest jego wejściem. Komunikat `uri_has_not_been_generated` zawsze znaczy „nikt nie wygenerował pliku, do którego prowadzi `part`/`import`”. Sprawdź wtedy kolejno: czy build był uruchomiony, czy plik mieści się w `generate_for` i czy generator jest w **bezpośrednich** `dev_dependencies`.

### Błąd zgłoszony przez generator

Pole typu, którego generator nie umie obsłużyć:

```dart
// Plik: lib/src/pedzel.dart
import 'package:json_annotation/json_annotation.dart';

part 'pedzel.g.dart';

class Kolor {
  final int argb;
  const Kolor(this.argb);
}

@JsonSerializable()
class Pedzel {
  final double rozmiar;
  final Kolor kolor;
  Pedzel(this.rozmiar, this.kolor);
  factory Pedzel.fromJson(Map<String, dynamic> json) => _$PedzelFromJson(json);
}
```

```console
$ dart run build_runner build
  0s json_serializable on 2 inputs; lib/src/pedzel.dart
E json_serializable on lib/src/pedzel.dart:
  Could not generate `fromJson` code for `kolor`.
  To support the type `Kolor` you can:
  * Use `JsonConverter`
    https://pub.dev/documentation/json_annotation/latest/json_annotation/JsonConverter-class.html
  * Use `JsonKey` fields `fromJson` and `toJson`
    https://pub.dev/documentation/json_annotation/latest/json_annotation/JsonKey/fromJson.html
    https://pub.dev/documentation/json_annotation/latest/json_annotation/JsonKey/toJson.html
  package:scena/src/pedzel.dart:13:15
     ╷
  13 │   final Kolor kolor;
     │               ^^^^^
     ╵
  0s json_serializable on 2 inputs: 1 skipped, 1 no-op
  0s source_gen:combining_builder on 2 inputs; lib/src/pedzel.dart
  0s source_gen:combining_builder on 2 inputs: 1 skipped, 1 no-op
  Failed to build with build_runner/aot in 0s; wrote 0 outputs.
$ echo $?
1
```

Tak wygląda dobrze zgłoszony błąd generatora: poziom `E`, opis, propozycje naprawy i **pozycja w pliku** z podkreśleniem. Taki sam komunikat wygenerujesz we własnym generatorze przez `InvalidGenerationSource(..., element: pole)` ([2.3](../02-wlasne-generatory/03-source-gen-adnotacje.md)). Każdy błąd na poziomie `E` (*severe*) kończy build kodem 1, a plik `pedzel.g.dart` nie powstaje.

| Objaw | Przyczyna | Co zrobić |
|-------|-----------|-----------|
| `uri_has_not_been_generated` w analizatorze | brak buildu, plik poza `generate_for`, generator nie w bezpośrednich zależnościach | `build`, sprawdź `build.yaml` i `pubspec.yaml` |
| `W ... must be included as a part directive` | brak `part 'x.g.dart';` | dopisz dyrektywę |
| `E <builder> on <plik>` + kod 1 | generator odrzucił wejście | czytaj komunikat i pozycję |
| `compiling builders/aot` przy każdym uruchomieniu | zmieniają się zależności albo `build.yaml` buildera | normalne po `pub upgrade`, podejrzane w kółko |
| `Waiting for already-running build_runner.` | inny proces trzyma blokadę | poczekaj albo `build_runner stop` |
| `W These options have been removed and were ignored` | stara flaga (`-d`, `--low-resources-mode` itp.) | usuń ze skryptów |
| konflikt wersji `analyzer` przy `pub get` | dwa generatory wymagają różnych wersji | `dart pub deps`, podnieś generatory razem |

## Ściągawka

| Pojęcie | W `build_runner` | Na co uważać |
|---------|------------------|--------------|
| plik wejściowy | *asset*, np. `scena|lib/src/warstwa.dart` | identyfikowany przez pakiet i ścieżkę (`AssetId`) |
| builder | klasa `Builder` z pakietu generatora | dodaje się go zależnością, nie konfiguracją |
| wyjście | zadeklarowane w `build_extensions` (`.dart` → `.g.dart`) | builder nie może zapisać pliku, którego nie zadeklarował |
| `build_to: source` | wynik w drzewie pakietu (`lib/...g.dart`) | commitujesz go |
| `build_to: cache` | wynik w `.dart_tool/build/generated` | niewidoczny dla ciebie, czyta go inny builder |
| fazy | kolejność wynika z `runs_before`, `required_inputs`, `applies_builders` | nie ustawiasz jej ręcznie numerami |
| konfiguracja | `build.yaml` w pakiecie użytkownika: `targets` | klucz buildera to `pakiet:builder` albo sam `pakiet` |
| pierwszy build | kompiluje buildery AOT: u mnie 13–50 s | kolejne buildy trwają ułamek sekundy |
| `-d`, `--delete-conflicting-outputs` | **usunięte**, ignorowane z ostrzeżeniem | konflikty są usuwane zawsze |
| CI | `--only-check` | nic nie zapisuje, kończy się błędem, gdy pliki są nieaktualne |

---

## Podsumowanie

1. `build_runner` to pakiet, a nie część SDK. Znajduje buildery w `build.yaml` zależności, kompiluje z nich program budujący (domyślnie AOT, raz) i uruchamia go na twoich plikach.
2. Builder deklaruje wyjścia z góry (`build_extensions`). Dzięki temu `build_runner` zna graf i przebudowuje tylko zmienione wejścia (`skipped`, `same`, `fixed`).
3. Fazy wynikają z `required_inputs`, `runs_before` i `applies_builders`. Części `.g.part` z wielu generatorów skleja `combining_builder` w jeden `x.g.dart`.
4. `build.yaml` w twoim pakiecie: `targets: $default: builders: <klucz>:` z `generate_for`, `options`, `enabled`. `--define` nadpisuje opcje z wiersza poleceń.
5. Pliki konfliktowe i ręcznie zmienione są zawsze nadpisywane. `--delete-conflicting-outputs` nic już nie robi, a `--only-check` to bramka dla CI.
6. Brak `part` to tylko ostrzeżenie, więc w CI uruchamiaj też `dart analyze`.

---

## Ćwiczenia

### Ćwiczenie 1: Wyłączony generator (Przewidź wynik)

W projekcie z sekcji 4 istnieją `lib/src/warstwa.dart` i wygenerowany `lib/src/warstwa.g.dart`. Zmieniasz `build.yaml` na:

```yaml
targets:
  $default:
    builders:
      json_serializable:
        enabled: false
```

i uruchamiasz `dart run build_runner build`. Co będzie w `lib/src`? Czy `dart run bin/main.dart` zadziała?

<details><summary>Odpowiedź</summary>

```console
$ dart run build_runner build
  Built with build_runner/aot in 0s; wrote 0 outputs.
$ ls lib/src
warstwa.dart
```

`build_runner` pamięta w grafie, że `warstwa.g.dart` był jego wyjściem. Skoro builder, który go produkował, jest wyłączony, plik jest nieaktualny i zostaje **usunięty**. `bin/main.dart` się nie skompiluje: `warstwa.dart` ma `part 'warstwa.g.dart';`, a pliku nie ma. Wyłączenie buildera nie jest więc sposobem na „zamrożenie” wygenerowanego kodu. Jeśli naprawdę chcesz go zamrozić, przenieś kod do zwykłego pliku i usuń adnotacje.

</details>

### Ćwiczenie 2: Pędzel bez kodu (Znajdź błąd)

`build.yaml`:

```yaml
targets:
  $default:
    builders:
      json_serializable:
        generate_for:
          - lib/src/**.dart
```

Nowy model `lib/narzedzia/pedzel.dart` ma poprawne `part 'pedzel.g.dart';` i `@JsonSerializable()`. `dart run build_runner build` kończy się sukcesem, a `dart analyze` zgłasza:

```
  error - pedzel.dart:3:6 - Target of URI hasn't been generated: 'package:scena/narzedzia/pedzel.g.dart'. Try running the generator that will generate the file referenced by the URI. - uri_has_not_been_generated
```

Co jest nie tak i jak to naprawić na dwa sposoby?

<details><summary>Odpowiedź</summary>

Plik leży poza `generate_for`, więc `json_serializable` go nie przetwarza. `build_runner` nie widzi w tym błędu, bo dla niego to po prostu nie jest wejście. Możliwe naprawy:

1. Poszerzyć `generate_for`, np. do `- lib/**.dart`.
2. Przenieść model do `lib/src/`. To często lepsza opcja, bo zawężenie miało pewnie cel (np. wykluczenie dużego katalogu z kodem, który nie potrzebuje generatora).

Wniosek dla CI: kod wyjścia `build_runner` nie wystarczy, potrzebny jest też `dart analyze`.

</details>

### Ćwiczenie 3: Skrypt CI z 2022 roku (Przepisz idiomatycznie)

```bash
#!/bin/sh
set -e
dart pub get
dart run build_runner build --delete-conflicting-outputs
git diff --exit-code -- '*.g.dart'
dart analyze
dart test
```

Przepisz krok sprawdzania wygenerowanego kodu z użyciem możliwości `build_runner` 2.17.

<details><summary>Rozwiązanie referencyjne</summary>

```bash
#!/bin/sh
set -e
dart pub get
dart run build_runner build --only-check
dart analyze
dart test
```

- `--delete-conflicting-outputs` jest ignorowane (`W These options have been removed and were ignored: --delete-conflicting-outputs`). Konflikty i tak są usuwane zawsze.
- `--only-check` niczego nie zapisuje, a każdą różnicę (`I`/`M`/`U` + ścieżka) zgłasza błędem z kodem 1. `git diff` nie jest potrzebny, a skrypt nie zmienia drzewa roboczego. Wyłapuje też przypadek, którego `git diff -- '*.g.dart'` nie widzi: nowy, nieśledzony wygenerowany plik, o którym ktoś zapomniał przy commicie (`M`).
- `dart analyze` zostaje, bo brak `part` jest tylko ostrzeżeniem buildu.

</details>

### Ćwiczenie 4: Konfiguracja modeli sceny (Zadanie)

Skonfiguruj pakiet `scena` tak, żeby:

- `json_serializable` działał tylko dla `lib/src/**.dart`,
- klucze JSON były w `snake_case` bez dopisywania `fieldRename` do każdej klasy,
- pola z wartością `null` nie trafiały do mapy.

Sprawdź wynik na klasie `Warstwa` z polami `nazwa`, `krycie` (domyślnie `1.0`) i `trybMieszania` (`String?`).

<details><summary>Rozwiązanie referencyjne</summary>

```yaml
# Plik: build.yaml
targets:
  $default:
    builders:
      json_serializable:
        generate_for:
          - lib/src/**.dart
        options:
          field_rename: snake
          include_if_null: false
```

```console
$ dart run build_runner build
  0s json_serializable on 1 input; lib/src/warstwa.dart
  0s json_serializable on 1 input: 1 output
  0s source_gen:combining_builder on 2 inputs; bin/main.dart
  0s source_gen:combining_builder on 2 inputs: 1 output, 1 no-op
  Built with build_runner/aot in 0s; wrote 2 outputs.
```

```dart
// Plik: lib/src/warstwa.g.dart (wygenerowany, fragment)
Map<String, dynamic> _$WarstwaToJson(Warstwa instance) => <String, dynamic>{
  'nazwa': instance.nazwa,
  'krycie': instance.krycie,
  'tryb_mieszania': ?instance.trybMieszania,
};
```

Program z sekcji 4 wypisuje `{nazwa: Tło, krycie: 0.5}`, czyli klucz `tryb_mieszania` nie pojawia się, gdy wartość to `null`. Opcja na adnotacji klasy (np. `@JsonSerializable(fieldRename: FieldRename.none)`) ma pierwszeństwo przed `build.yaml`, co sprawdza moduł [1.2](02-gotowe-generatory.md).

</details>

---

**Następny moduł:** [1.2 Gotowe generatory w praktyce: json_serializable i freezed](02-gotowe-generatory.md)
**Poprzedni moduł:** [0.1 Generowanie kodu w Dart w pigułce](../00-start/01-generowanie-kodu-w-pigulce.md)
