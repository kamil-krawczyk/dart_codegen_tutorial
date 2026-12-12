---
id: "3.2"
title: "Debugowanie i wydajność generatorów"
difficulty: "advanced"
section: "03-testy-i-debugowanie"
prerequisites:
  - "Jak działa build_runner"
  - "Testowanie generatorów"
---

# 3.2 Debugowanie i wydajność generatorów

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [Jak działa build_runner](../01-build-runner/01-jak-dziala-build-runner.md), [3.1 Testowanie generatorów](01-testowanie-generatorow.md), [Narzędzia diagnostyczne — dart info i dart devtools](https://github.com/kamil-krawczyk/dart_cli_tutorial/blob/main/06-narzedzia-deweloperskie/02-dart-info-devtools.md)
- **Cele nauki:**
  1. Logować z generatora przez `log` z `package:build` i rozumieć, co robi każdy poziom — `SEVERE` kończy build porażką.
  2. Rozumieć, jak `build_runner` uruchamia buildery (skrypt `entrypoint/build.dart`, kompilacja AOT lub JIT) i co z tego wynika dla czasu buildu.
  3. Zatrzymać generator na breakpoincie: przez `--force-jit --dart-jit-vm-arg=...` albo przez test `build_test` pod zwykłym debugerem.
  4. Mierzyć i skracać buildy: `--verbose-durations`, `generate_for`, wyzwalacze (`triggers`), `--build-filter`.
  5. Pilnować aktualności wygenerowanych plików w CI przez `--only-check`.

> **Środowisko:** przykłady uruchomione na macOS (Apple Silicon). Profilowanie przez `perf` (sekcja 4.3) i polecenia CI (sekcja 7) sprawdzono w kontenerze Linux arm64: `podman run --platform linux/arm64 ... docker.io/library/dart:stable` (Dart 3.14.3), `perf` z pakietu `linux-perf`.

---

`dart run build_runner build` nie wykonuje generatorów we własnym procesie. Generuje skrypt `.dart_tool/build/entrypoint/build.dart`, który importuje fabryki wszystkich builderów, kompiluje go (domyślnie **AOT** od `build_runner` 2.14) i uruchamia jako proces potomny. Prawie każda niespodzianka przy debugowaniu i pomiarach wynika z tego układu.

Wersje: `build_runner: ^2.17.1`, `build: ^5.0.0`, `source_gen: ^4.3.1`, `vm_service: ^15.4.0`, Dart SDK 3.14.2 (macOS arm64). Pakiety przykładowe to generator wizytatorów z modułów [2.3](../02-wlasne-generatory/03-source-gen-adnotacje.md) i [3.1](01-testowanie-generatorow.md): `wizytator_annotation`, `wizytator_gen`, `app`.

---

## 1. Logowanie z generatora

`package:build` eksportuje getter `log` — `Logger` z `package:logging` przypisany do bieżącego kroku builda. Nie używaj `print`. W procesie potomnym `build_runner` jego wyjście nie trafia w przewidywalne miejsce i nie jest powiązane z plikiem wejściowym. `log` dopisuje do każdej wiadomości nazwę buildera i plik.

Dodajmy do generatora trzy poziomy logów:

```dart nocheck
// Plik: wizytator_gen/lib/src/generator.dart (fragment generateForAnnotatedElement)
    final przedrostek = annotation.read('przedrostek').stringValue;
    final baza = element.name!;
    final podklasy = [for (final c in liscieHierarchii(element)) c.name!];
    log.fine('fine: $baza');
    log.info('$baza: ${podklasy.length} węzłów');
    if (przedrostek.isEmpty) {
      log.warning('$baza: pusty przedrostek — metody nazywają się jak klasy');
    }
```

W `app/lib/wyrazenie.dart` ustawiamy `@GenerujWizytatora(przedrostek: '')`:

```console
$ dart run build_runner build
  ...
  0s wizytator_gen:wizytator on 3 inputs; bin/main.dart
W wizytator_gen:wizytator on lib/wyrazenie.dart:
  Wyrazenie: pusty przedrostek — metody nazywają się jak klasy
  0s wizytator_gen:wizytator on 3 inputs: 1 output, 2 no-op
  0s source_gen:combining_builder on 3 inputs; bin/main.dart
  0s source_gen:combining_builder on 3 inputs: 1 output, 2 no-op
  Built with build_runner/aot in 44s; wrote 2 outputs.
```

Domyślnie widać tylko ostrzeżenia i błędy. `-v` (`--verbose`) pokazuje też `info` i `fine`, a dodatkowo komunikat `source_gen` o uruchomieniu generatora. Przed tym buildem dopisałem komentarz do `wyrazenie.dart` — bez zmiany wejścia krok byłby `skipped` i generator nie wypisałby niczego:

```console
$ dart run build_runner build -v
  0s wizytator_gen:wizytator on 3 inputs; bin/main.dart
  wizytator_gen:wizytator on lib/wyrazenie.dart:
  Running WizytatorGenerator
  wizytator_gen:wizytator on lib/wyrazenie.dart:
  fine: Wyrazenie
  wizytator_gen:wizytator on lib/wyrazenie.dart:
  Wyrazenie: 2 węzłów
W wizytator_gen:wizytator on lib/wyrazenie.dart:
  Wyrazenie: pusty przedrostek — metody nazywają się jak klasy
  0s wizytator_gen:wizytator on 3 inputs: 2 skipped, 1 same
  0s source_gen:combining_builder on 3 inputs; bin/main.dart
  0s source_gen:combining_builder on 3 inputs: 2 skipped, 1 same
  Built with build_runner/aot in 0s; wrote 2 outputs.
```

Liczniki w linii kroku mówią o inkrementalności:

| Licznik | Znaczenie |
|---------|-----------|
| `output` | krok wykonany, wyjście zapisane |
| `same` | krok wykonany, wyjście **identyczne** z poprzednim |
| `no-op` | krok wykonany, nic nie zapisał (brak adnotacji w pliku) |
| `skipped` | kroku nie wykonano — wejścia się nie zmieniły |
| `not triggered` | kroku nie wykonano — plik nie spełnia wyzwalacza (sekcja 6) |
| `fixed` | wyjście na dysku różniło się od oczekiwanego i zostało poprawione |

### `severe` kończy build

Zamieńmy `log.warning` na `log.severe` — bez rzucania wyjątku, generator dalej zwraca poprawny kod:

```console
$ dart run build_runner build
  0s wizytator_gen:wizytator on 3 inputs; bin/main.dart
E wizytator_gen:wizytator on lib/wyrazenie.dart:
  Wyrazenie: pusty przedrostek — metody nazywają się jak klasy
  0s wizytator_gen:wizytator on 3 inputs: 1 output, 2 no-op
  0s source_gen:combining_builder on 3 inputs; bin/main.dart
  0s source_gen:combining_builder on 3 inputs: 3 no-op
  Failed to build with build_runner/aot in 33s; wrote 1 output.
$ echo $?
1
$ ls lib
wyrazenie.dart
```

Build zakończył się kodem 1, `combining_builder` potraktował nieudany krok jak brak wejścia, a **istniejący wcześniej `wyrazenie.g.dart` zniknął**. Od wersji 0.8 `build_runner` każdy log `SEVERE` oznacza porażkę — dawną flagę `--fail-on-severe` usunięto, bo stała się zachowaniem domyślnym.

> **Pułapka:** `log.severe` to nie „głośniejsze ostrzeżenie”. Używaj go tylko wtedy, gdy wyjście naprawdę jest bezużyteczne. Wtedy lepiej rzucić `InvalidGenerationSource` z elementem — da pozycję w kodzie, a skutek jest ten sam.

---

## 2. Skrypt `entrypoint/build.dart`

Po pierwszym buildzie w pakiecie `app` leży wygenerowany skrypt:

```dart nocheck
// Plik: app/.dart_tool/build/entrypoint/build.dart (wygenerowany przez build_runner 2.17.1)
// @dart=3.6
// ignore_for_file: type=lint
// build_runner >=2.4.16
import 'dart:io' as _io;
import 'package:build_runner/src/build_plan/builder_factories.dart'
    as _build_runner;
import 'package:build_runner/src/bootstrap/processes.dart' as _build_runner;
import 'package:source_gen/builder.dart' as _i1;
import 'package:wizytator_gen/builder.dart' as _i2;

final _builderFactories = _build_runner.BuilderFactories(
  {
    'source_gen:combining_builder': [_i1.combiningBuilder],
    'wizytator_gen:wizytator': [_i2.wizytatorBuilder],
  },
  postProcessBuilderFactories: {
    'source_gen:part_cleanup': _i1.partCleanup,
  },
);
void main(List<String> args) async {
  _io.exitCode = await _build_runner.ChildProcess.run(
    args,
    _builderFactories,
  )!;
}
```

Obok leżą `build.dart.aot` (skompilowany program), `build.dart.aot.deps` i `build.dart.aot.digest`. Z tego wynikają trzy fakty:

1. **Kod buildera to zwykły program Darta.** Każda zmiana w `wizytator_gen` **albo w jego zależnościach**, także w `wizytator_annotation`, wymusza ponowną kompilację skryptu (`compiling builders/aot`) i pełny build, bo zmienił się builder.
2. **Builder działa w osobnym procesie.** Flagi VM dla `dart run build_runner` nie dotyczą generatora. Trzeba je przekazać przez `--dart-jit-vm-arg` (sekcja 4).
3. **`dart run build_runner clean` usuwa `.dart_tool/build`** (z wyjątkiem pliku blokady), czyli także skompilowany skrypt. Następny build zaczyna od kompilacji. Pliki wygenerowane do źródeł (`build_to: source`, tu `wyrazenie.g.dart`) zostają na miejscu.

---

## 3. AOT czy JIT?

Od `build_runner` 2.14 skrypt kompiluje się domyślnie do kodu maszynowego (AOT), z wyjątkiem polecenia `run`. Gdy kompilacja AOT się nie uda, bo builder używa `dart:mirrors`, następuje powrót do JIT. `--force-aot` wyłącza ten powrót, a `--force-jit` wymusza JIT.

Pomiar na pakiecie `app` z 403 plikami (200 plików z adnotacją, 200 bez, plus trzy z poprzednich sekcji), po zmianie kodu generatora:

```console
$ dart run build_runner build --verbose-durations          # AOT (domyślnie)
  compiling builders/aot
  25.85s compiling builders/aot
  0.18s wizytator_gen:wizytator on 403 inputs: 201 output, 202 no-op; spent 0.08s building, 0.07s analyzing, 0.02s resolving
  0.04s source_gen:combining_builder on 403 inputs: 201 output, 202 no-op; spent 0.03s building
  Built with build_runner/aot in 26.97s; wrote 402 outputs.
$ dart run build_runner build --verbose-durations --force-jit   # po kolejnej zmianie generatora
  compiling builders/jit
  3.96s compiling builders/jit
  ...
  1.59s wizytator_gen:wizytator on 403 inputs: 201 output, 202 no-op; spent 0.87s analyzing, 0.55s building, 0.10s resolving, 0.03s tracking
  0.21s source_gen:combining_builder on 403 inputs: 201 output, 202 no-op; spent 0.13s building, 0.04s analyzing, 0.03s tracking
  Built with build_runner/jit in 6.91s; wrote 402 outputs.
```

(Przykładowe wyjście, zależy od maszyny. Na tej samej maszynie kompilacja AOT wahała się od 24 do 61 s, zależnie od obciążenia).

| | AOT | JIT |
|-|-----|-----|
| kompilacja builderów | ~26 s | ~4 s |
| praca generatora na 403 plikach | 0,18 s | 1,59 s |
| najlepszy do | buildów, gdy generator się nie zmienia (użytkownicy, CI) | pracy **nad generatorem** i debugowania |

Przełączanie trybów też kosztuje. Po buildzie z `--force-jit` zwykły build kompiluje AOT od nowa, nawet bez zmian w kodzie:

```console
$ dart run build_runner build --verbose-durations
  compiling builders/aot
  34.05s compiling builders/aot
  0.01s wizytator_gen:wizytator on 403 inputs: 403 skipped
  0.01s source_gen:combining_builder on 403 inputs: 403 skipped; spent 0.01s tracking
  Built with build_runner/aot in 35.00s; wrote 0 outputs.
```

> **W aplikacji graficznej:** jeśli generujesz dekodery formatów i wizytatory dla backendu obliczeniowego, generator zmienia się często na początku projektu, a potem rzadko. Na etapie pisania generatora pracuj z `--force-jit` albo — jeszcze lepiej — z testami `build_test` (moduł [3.1](01-testowanie-generatorow.md)), które nie kompilują niczego poza testem. Domyślny AOT zostaw użytkownikom generatora.

---

## 4. Debugowanie: breakpoint w generatorze

### 4.1. Przez `build_runner`

README `build_runner` podaje przepis z `--dart-jit-vm-arg`. Sprawdźmy go najpierw bez `--force-jit`:

```console
$ dart run build_runner build --dart-jit-vm-arg=--observe
  0s wizytator_gen:wizytator on 3 inputs; bin/main.dart
  0s wizytator_gen:wizytator on 3 inputs: 2 skipped, 1 same
  0s source_gen:combining_builder on 3 inputs; bin/main.dart
  0s source_gen:combining_builder on 3 inputs: 2 skipped, 1 same
  Built with build_runner/aot in 0s; wrote 2 outputs.
```

Brak adresu VM Service i brak ostrzeżenia. Skrypt jest skompilowany AOT, więc „argumenty dla JIT VM” nie mają czego skonfigurować. Z `--force-jit` działa:

```console
$ dart run build_runner build --force-jit --dart-jit-vm-arg=--observe
  compiling builders/jit
  5s compiling builders/jit
The Dart VM service is listening on http://127.0.0.1:8181/<TOKEN>/
The Dart DevTools debugger and profiler is available at: http://127.0.0.1:8181/<TOKEN>/devtools/?uri=ws://127.0.0.1:8181/<TOKEN>/ws
  0s wizytator_gen:wizytator on 3 inputs; bin/main.dart
  ...
  Built with build_runner/jit in 7s; wrote 2 outputs.
```

Do debugowania dodaj `--dart-jit-vm-arg=--pause-isolates-on-start`. Proces potomny czeka wtedy na debuger, a ty podłączasz się z IDE („Debug: Attach to Dart Process” w VS Code, z adresem z logu) albo z DevTools (zob. [6.2 w dart_cli_tutorial](https://github.com/kamil-krawczyk/dart_cli_tutorial/blob/main/06-narzedzia-deweloperskie/02-dart-info-devtools.md)).

Kliknięć w IDE nie da się zweryfikować automatycznie, ale protokół pod spodem — VM Service — tak. Poniższy program robi to, co IDE: uruchamia build, podłącza się, ustawia breakpoint w generatorze, czyta stos i zmienne, oblicza wyrażenie w ramce i wznawia build.

```dart nocheck
// Plik: debuger/bin/debuger.dart   (pubspec: vm_service: ^15.4.0)
// Uruchamia build_runner w trybie JIT z VM Service, zatrzymuje się na linii
// generatora, wypisuje stos i zmienne, po czym wznawia build.
import 'dart:async';
import 'dart:convert';
import 'dart:io';

import 'package:vm_service/vm_service.dart';
import 'package:vm_service/vm_service_io.dart';

const skrypt = 'package:wizytator_gen/src/generator.dart';
const linia = 27; // log.info('$baza: ...')

Future<void> main(List<String> args) async {
  final katalogApp = args.single;
  final proces = await Process.start('dart', [
    'run',
    'build_runner',
    'build',
    '--force-jit',
    '--dart-jit-vm-arg=--observe=0',
    '--dart-jit-vm-arg=--pause-isolates-on-start',
  ], workingDirectory: katalogApp);
  proces.stderr.transform(utf8.decoder).listen(stderr.write);

  final adres = Completer<Uri>();
  proces.stdout.transform(utf8.decoder).transform(const LineSplitter()).listen((
    l,
  ) {
    print('[build_runner] $l');
    final m = RegExp(r'listening on (http://\S+)').firstMatch(l);
    if (m != null && !adres.isCompleted) adres.complete(Uri.parse(m[1]!));
  });

  final http = await adres.future;
  final ws = http.replace(scheme: 'ws', path: '${http.path}ws');
  final vm = await vmServiceConnectUri(ws.toString());
  final izolat = (await vm.getVM()).isolates!.first;
  print('[debuger] izolat: ${izolat.name}');
  // Izolat musi być „runnable”, zanim przyjmie breakpoint.
  while ((await vm.getIsolate(izolat.id!)).runnable != true) {
    await Future<void>.delayed(const Duration(milliseconds: 50));
  }

  await vm.streamListen(EventStreams.kDebug);
  final pauza = Completer<Event>();
  vm.onDebugEvent.listen((e) {
    if (e.kind == EventKind.kPauseBreakpoint && !pauza.isCompleted) {
      pauza.complete(e);
    }
  });

  // Breakpoint po URI pakietu — tak jak w IDE.
  final bp = await vm.addBreakpointWithScriptUri(izolat.id!, skrypt, linia);
  print('[debuger] breakpoint ${bp.id}, rozwiązany: ${bp.resolved}');
  await vm.resume(izolat.id!);

  await pauza.future;
  final stos = await vm.getStack(izolat.id!);
  print('[debuger] zatrzymano, górne ramki:');
  for (final ramka in stos.frames!.take(3)) {
    print(
      '  ${ramka.code?.name} (${ramka.location?.script?.uri}:${ramka.location?.line})',
    );
  }
  print('[debuger] zmienne lokalne:');
  for (final v in stos.frames!.first.vars!) {
    final wartosc = v.value;
    final tekst = wartosc is InstanceRef
        ? (wartosc.valueAsString ?? wartosc.classRef?.name)
        : wartosc;
    print('  ${v.name} = $tekst');
  }
  final wynik = await vm.evaluateInFrame(izolat.id!, 0, 'podklasy.join(", ")');
  print(
    '[debuger] podklasy.join(", ") = ${(wynik as InstanceRef).valueAsString}',
  );

  await vm.resume(izolat.id!);
  await vm.dispose();
  print('[debuger] build_runner zakończył się kodem ${await proces.exitCode}');
}
```

Przed uruchomieniem zmieniłem `app/lib/wyrazenie.dart`, żeby generator miał co robić:

```console
$ dart run bin/debuger.dart ../app
[build_runner]   compiling builders/jit
[build_runner]   4s compiling builders/jit
vm-service: isolate(5219026328807243) 'main' has no debugger attached and is paused at start.  Connect to the Dart VM service to debug.
[build_runner] The Dart VM service is listening on http://127.0.0.1:57777/<TOKEN>/
[build_runner] The Dart DevTools debugger and profiler is available at: http://127.0.0.1:57777/<TOKEN>/devtools/?uri=ws://127.0.0.1:57777/<TOKEN>/ws
[debuger] izolat: main
[debuger] breakpoint breakpoints/1, rozwiązany: true
[build_runner]   0s wizytator_gen:wizytator on 403 inputs; bin/main.dart
vm-service: isolate (5219026328807243) 'main' has no debugger attached and is paused.  Connect to the Dart VM service at http://127.0.0.1:57777/<TOKEN>/ to debug.
[debuger] zatrzymano, górne ramki:
  [Unoptimized] WizytatorGenerator.generateForAnnotatedElement (package:wizytator_gen/src/generator.dart:27)
  [Unoptimized] GeneratorForAnnotation.generate (package:source_gen/src/generator_for_annotation.dart:93)
  [Unoptimized] _generate (package:source_gen/src/builder.dart:373)
[debuger] zmienne lokalne:
  this = WizytatorGenerator
  element = ClassElementImpl
  annotation = _DartObjectConstant
  buildStep = BuildStepImpl
  przedrostek = odwiedz
  baza = Wyrazenie
  podklasy = _GrowableList
[debuger] podklasy.join(", ") = Liczba, Suma, Iloczyn, Roznica
[build_runner]   1s wizytator_gen:wizytator on 403 inputs: 401 skipped, 1 same; test/wyrazenie_test.dart
[build_runner]   1s wizytator_gen:wizytator on 403 inputs: 402 skipped, 1 same
[build_runner]   0s source_gen:combining_builder on 403 inputs; bin/main.dart
[build_runner]   0s source_gen:combining_builder on 403 inputs: 402 skipped, 1 same
[build_runner]   Built with build_runner/jit in 5s; wrote 2 outputs.
[debuger] build_runner zakończył się kodem 0
```

Wnioski:

- Generator działa w **głównym izolacie** procesu potomnego (`main`), więc breakpoint po URI `package:wizytator_gen/src/generator.dart` od razu się rozwiązuje.
- Stos pokazuje drogę od `source_gen` do twojej metody. Kiedy generator „nie widzi” klasy, często szybciej jest postawić breakpoint w `GeneratorForAnnotation.generate` niż dodawać logi.
- `evaluateInFrame` działa na obiektach analizatora: w ramce generatora można obliczyć np. `element.allSupertypes` czy `element.library.uri`.
- Przy kolejnym zatrzymaniu (kolejny plik z adnotacją) build stoi, dopóki ktoś nie wznowi izolatu. Program powyżej odłącza się po pierwszym trafieniu, co wystarcza dla jednego zmienionego pliku.

> **Pułapka:** `addBreakpointWithScriptUri` wywołane, zanim izolat stanie się *runnable*, kończy się błędem `(105) Isolate must be runnable`. Stąd pętla z `getIsolate(...).runnable`. IDE robi to samo za ciebie.

### 4.2. Przez test `build_test`

Prościej jest w ogóle nie debugować `build_runner`. `testBuilder` z `build_test` uruchamia builder **w procesie testu** (w logu widać `build_runner/jit`), więc wystarcza zwykłe „Debug test” w IDE albo:

```console
$ dart test --help
...
    --pause-after-load                 Pause for debugging before any tests execute.
                                       Implies --concurrency=1, --debug, and --ignore-timeouts.
...
```

Wariant tego samego programu z VM Service, uruchomiony na pliku testu (`dart run --observe=0 --pause-isolates-on-start test/hierarchia_test.dart` — plik testu ma `main`, więc da się go uruchomić bezpośrednio) i z breakpointem w `package:wizytator_gen/src/hierarchia.dart:20` (`liscie.add(c);`), zatrzymał się tak:

```console
[debuger] zatrzymano, górne ramki:
  [Unoptimized] liscieHierarchii (package:wizytator_gen/src/hierarchia.dart:20)
  [Unoptimized] main.<anonymous closure> (file:///sciezka/wizytator_gen/test/hierarchia_test.dart:29)
  [Unoptimized] Future._propagateToListeners.handleValueCallback (dart:async/future_impl.dart:961)
[debuger] zmienne lokalne:
  baza = ClassElementImpl
  liscie = _GrowableList
  c = ClassElementImpl
[debuger] c.name = Liczba
```

Breakpoint na linii 19 (zamykający `}` bloku `if (c.isAbstract) { throw ... }`) dał natomiast `Cannot add breakpoint at line 19 ... No debuggable code where breakpoint was requested`. Debuger przyjmuje tylko linie, w których jest wykonywalny kod. IDE w takiej sytuacji przesuwa breakpoint, a surowy protokół zgłasza błąd.

| | `build_runner --force-jit` + VM Service | test `build_test` |
|-|------------------------------------------|-------------------|
| start | kompilacja skryptu (~4 s JIT) | start testu (~1–2 s) |
| dane wejściowe | prawdziwy projekt | źródła w pamięci, dokładnie te, które psują generator |
| powtarzalność | zależy od stanu cache (`skipped`!) | pełna |
| kiedy | problem widać tylko w prawdziwym projekcie (konfiguracja, inne buildery) | prawie zawsze |

> **Pułapka:** przy debugowaniu przez `build_runner` breakpoint nie zadziała, jeśli krok zostanie pominięty (`skipped`), bo wejście się nie zmieniło. Zmień plik wejściowy albo usuń cache (`dart run build_runner clean`). Pamiętaj, że po `clean` cały skrypt kompiluje się od nowa.

### 4.3. Profilowanie

`--dart-aot-perf` uruchamia skompilowane AOT buildery pod `perf record -g`. `build_runner` rejestruje tę flagę w parserze argumentów **tylko na Linuksie** (`if (Platform.isLinux)` w `build_runner_command_line.dart`), więc na macOS jej nie ma:

```console
$ dart run build_runner build --force-aot --dart-aot-perf
Could not find an option named "--dart-aot-perf".

Usage: build_runner build [arguments] [directories]
...
```

Na Linuksie działa. Sprawdziłem to w kontenerze Linux arm64 (Podman, obraz `docker.io/library/dart:stable` z Dartem 3.14.3, `perf` z pakietu `linux-perf`, kontener z `--privileged`, bo `perf` potrzebuje dostępu do zdarzeń jądra) na pakiecie `app` z 403 plikami z sekcji 5–6:

```console
$ podman run --rm -it --platform linux/arm64 --privileged -v "$PWD":/w:Z docker.io/library/dart:stable bash
# apt-get update && apt-get install -y linux-perf
# cd /w/app && dart pub get
# dart run build_runner build --help | grep -A1 perf
    --dart-aot-perf            Run AOT-compiled builders under the `perf`
                               profiling tool.
# dart run build_runner build --force-aot --dart-aot-perf
  compiling builders/aot
  18s compiling builders/aot
  0s wizytator_gen:wizytator on 403 inputs; bin/main.dart
  1s wizytator_gen:wizytator on 403 inputs: 202 not triggered, 201 output
  0s source_gen:combining_builder on 403 inputs; bin/main.dart
  0s source_gen:combining_builder on 403 inputs: 201 output, 202 no-op
  Built with build_runner/aot in 19s; wrote 402 outputs.
[ perf record: Woken up 7 times to write data ]
[ perf record: Captured and wrote 1.750 MB perf.data (3797 samples) ]
```

(Przykładowe wyjście, zależy od maszyny; nagłówki raportów pominięte.) `perf.data` ląduje w katalogu pakietu. `perf` mierzy tylko proces z builderami — kompilacja skryptu i proces nadrzędny `build_runner` są poza profilem:

```console
# perf report --stdio --no-children -g none --sort dso
    60.92%  build.dart.aot
    35.87%  dartaotruntime
     2.98%  libc.so.6
     0.21%  [vdso]
     0.03%  ld-linux-aarch64.so.1
# perf report --stdio --no-children -g none --dsos build.dart.aot --sort sym
     1.98%  [.] _MD5Sink.updateHash
     1.79%  [.] _LinkedHashMapMixin._getValueOrData
     1.40%  [.] _LinkedHashMapMixin._getValueOrData
     1.16%  [.] stub AllocateObject
     1.05%  [.] _StringCanonicalizer.canonicalizeSubString
     0.97%  [.] ListIterator.moveNext
     0.82%  [.] AbstractScanner.bigSwitch
     0.82%  [.] stub AllocateObjectParameterized
     0.74%  [.] BinaryWriter.writeList
     0.74%  [.] DocCommentBuilder._parseReferences
...
```

Co z tego wynika:

- **Nazwy funkcji Darta są widoczne bez dodatkowej symbolizacji.** Skompilowany skrypt `.dart_tool/build/entrypoint/build.dart.aot` to biblioteka ELF z tablicą symboli (`file` pokazuje `ELF 64-bit LSB shared object, ARM aarch64 ... with debug_info, not stripped`), a `dartaotruntime` ładuje ją tak, że `perf` ją widzi. Próbki z samego środowiska uruchomieniowego (`dartaotruntime`: GC, alokacja) zostają adresami.
- **Twojego generatora prawie nie widać.** Na górze są skróty MD5 (śledzenie zmian zasobów), mapy, skaner i parser analizatora. Przy 201 plikach z adnotacją praca `WizytatorGenerator` to ułamek procenta — dokładnie to, co pokazało `--verbose-durations` w sekcji 5. `perf` przydaje się, gdy generator robi coś naprawdę ciężkiego (duże tablice, złożone obliczenia na typach), a nie do sprawdzania, czy „generator jest wolny”.

Na macOS profilujesz generator w trybie JIT: `--force-jit --dart-jit-vm-arg=--observe` i zakładka CPU Profiler w DevTools pod wypisanym adresem. Albo — znowu prościej — w teście `build_test` uruchomionym z `--observe`. Pamiętaj, że profil JIT zawiera kompilację i rozgrzewanie kodu. Z tabeli w sekcji 3 widać, że ten sam builder w JIT jest wielokrotnie wolniejszy niż w AOT.

---

## 5. Gdzie idzie czas: `--verbose-durations` i inkrementalność

`--verbose-durations` podaje czasy z dokładnością do setnych sekundy i rozbija pracę kroku na `building` (twój kod), `analyzing`/`resolving` (analizator) i `tracking` (rejestracja zależności). Pomiary na pakiecie z 403 plikami po kompilacji builderów (przykładowe wyjście, zależy od maszyny):

```console
$ dart run build_runner build --verbose-durations      # pełny build po clean
  compiling builders/aot
  24.35s compiling builders/aot
  ...
  Built with build_runner/aot in 25.01s; wrote 2 outputs.
$ dart run build_runner build --verbose-durations      # bez zmian
  0.00s wizytator_gen:wizytator on 3 inputs: 3 skipped
  ...
  Built with build_runner/aot in 0.11s; wrote 0 outputs.
```

Następnie dodałem 200 plików z adnotacją (`lib/wezly/w1.dart` … `w200.dart`, każdy z zapieczętowaną klasą i dwiema podklasami) oraz 200 plików bez adnotacji (`lib/inne/i1.dart` …):

```console
$ dart run build_runner build --verbose-durations      # 400 nowych plików
  0.13s wizytator_gen:wizytator on 403 inputs: 3 skipped, 200 output, 200 no-op; spent 0.06s building, 0.05s analyzing, 0.01s resolving
  0.03s source_gen:combining_builder on 403 inputs: 3 skipped, 200 output, 200 no-op; spent 0.02s building
  Built with build_runner/aot in 0.33s; wrote 400 outputs.
$ echo "int dodatkowa2 = 1;" >> lib/inne/i8.dart && dart run build_runner build --verbose-durations
  0.01s wizytator_gen:wizytator on 403 inputs: 402 skipped, 1 no-op
  0.01s source_gen:combining_builder on 403 inputs: 403 skipped
  Built with build_runner/aot in 0.20s; wrote 0 outputs.
$ echo "class D7 extends Wezel7 {}" >> lib/wezly/w7.dart && dart run build_runner build --verbose-durations
  0.01s wizytator_gen:wizytator on 403 inputs: 402 skipped, 1 output
  0.01s source_gen:combining_builder on 403 inputs: 402 skipped, 1 output; spent 0.01s tracking
  Built with build_runner/aot in 0.19s; wrote 2 outputs.
$ echo "// zmiana2" >> ../wizytator_annotation/lib/wizytator_annotation.dart && dart run build_runner build --verbose-durations
  compiling builders/aot
  28.05s compiling builders/aot
  0.13s wizytator_gen:wizytator on 403 inputs: 201 output, 202 no-op; spent 0.06s building, 0.05s analyzing, 0.01s resolving
  0.03s source_gen:combining_builder on 403 inputs: 201 output, 202 no-op; spent 0.02s building
  Built with build_runner/aot in 28.06s; wrote 402 outputs.
```

| Zmiana | Czas | Co się dzieje |
|--------|------|---------------|
| nic | 0,11 s | wszystko `skipped` |
| plik bez adnotacji | 0,20 s | jeden krok `no-op`, `combining_builder` pominięty |
| plik z adnotacją | 0,19 s | jeden krok `output`, jeden plik `.g.dart` |
| pakiet z adnotacją (zależność buildera) | 28 s | **rekompilacja builderów** + pełny build |

Wnioski dla projektu:

1. Sama praca generatora na setkach plików to ułamki sekundy. Dominuje **kompilacja builderów** po każdej zmianie kodu buildera lub jego zależności.
2. Pakiet adnotacji jest zależnością generatora. Zmiana komentarza w adnotacji oznacza rekompilację i przebudowę wszystkiego. Trzymaj adnotacje w małym, stabilnym pakiecie.
3. Plik, który tylko importuje zmieniony plik, też bywa przebudowywany: wynik generatora `GeneratorForAnnotation` zależy od rozwiązanej biblioteki. Licznik `same` mówi, że krok się wykonał, ale wyjście się nie zmieniło, więc kolejne kroki go pomijają.

---

## 6. Ograniczanie zakresu buildu

### `generate_for`

Linie `on 3 inputs` powyżej pokazują, że builder z `auto_apply: dependents` uruchamia się także na `bin/main.dart` i `test/*.dart`. W pakiecie użytkownika można to zawęzić:

```yaml
# Plik: app/build.yaml
targets:
  $default:
    builders:
      wizytator_gen:wizytator:
        generate_for:
          include:
            - lib/**.dart
          exclude:
            - lib/inne/**
```

```console
$ dart run build_runner build --verbose-durations
  0.22s wizytator_gen:wizytator on 201 inputs: 201 output; spent 0.10s analyzing, 0.09s building, 0.02s resolving
  0.07s source_gen:combining_builder on 403 inputs: 201 output, 202 no-op; spent 0.05s building, 0.01s analyzing
  Built with build_runner/aot in 0.91s; wrote 402 outputs.
```

Generator ma teraz 201 wejść zamiast 403. Zmiana konfiguracji wymusiła pełny przebieg (`201 output`), ale bez rekompilacji builderów.

> **Pułapka:** listy z `exclude:` nie można wpisać jako elementu listy `generate_for`. Zapis `generate_for: [lib/**.dart, {exclude: lib/inne/**}]` nie daje czytelnego błędu konfiguracji, tylko wywala `build_runner` ze stosem:
>
> ```console
> $ dart run build_runner build
> Unhandled exception:
> type '_Map<String, List<dynamic>>' is not a subtype of type 'YamlMap' in type cast
> #0      toParsedYamlException (package:checked_yaml/checked_yaml.dart:59:49)
> #1      checkedYamlDecode (package:checked_yaml/checked_yaml.dart:47:11)
> #2      new BuildConfig.parse (package:build_config/src/build_config.dart:125:14)
> ...
> ```
>
> Gdy `build_runner` pada w `BuildConfig.parse`, najpierw sprawdź składnię `build.yaml`. Poprawna forma to mapa z kluczami `include` i `exclude`.

### Wyzwalacze: `triggers` i `run_only_if_triggered`

`generate_for` ustawia użytkownik. Autor generatora może dodać tanią heurystykę „nie uruchamiaj mnie, jeśli plik na pewno nie ma mojej adnotacji”. Takie sprawdzenie odbywa się bez rozwiązywania typów (`build_config` 1.4.0):

```yaml
# Plik: wizytator_gen/build.yaml
builders:
  wizytator:
    import: "package:wizytator_gen/builder.dart"
    builder_factories: ["wizytatorBuilder"]
    build_extensions: {".dart": [".wizytator.g.part"]}
    auto_apply: dependents
    build_to: cache
    applies_builders: ["source_gen|combining_builder"]
    defaults:
      options:
        run_only_if_triggered: true

triggers:
  wizytator_gen:wizytator:
    - annotation GenerujWizytatora
```

Po usunięciu `app/build.yaml`:

```console
$ dart run build_runner build --verbose-durations
  0.23s wizytator_gen:wizytator on 403 inputs: 202 not triggered, 201 output; spent 0.09s building, 0.08s analyzing, 0.03s resolving
  0.04s source_gen:combining_builder on 403 inputs: 201 output, 202 no-op; spent 0.03s building, 0.01s analyzing
  Built with build_runner/aot in 0.74s; wrote 402 outputs.
```

202 pliki bez `@GenerujWizytatora` nie przeszły nawet przez analizator. Wyzwalacz `annotation X` sprawdza też party dołączone do biblioteki. Drugi rodzaj, `import pakiet/plik.dart`, odpala builder, gdy plik bezpośrednio importuje wskazaną bibliotekę. Wyzwalacze zbiera się ze wszystkich pakietów, więc pakiet, który reeksportuje twoją adnotację pod inną nazwą, może dopisać własny wyzwalacz. Użytkownik może je wyłączyć opcją `run_only_if_triggered: false` w swoim `build.yaml`.

> **Pułapka:** wyzwalacz sprawdza **nazwę** adnotacji w tekście. Jeśli użytkownik użyje stałej, np. `const wizytator = GenerujWizytatora();` i `@wizytator`, plik nie zostanie wyzwolony, a generator po cichu nic nie wygeneruje. Dokumentuj to albo dopisz `- annotation wizytator`.

### `--build-filter`

`--build-filter` ogranicza build do wskazanych **wyjść** (ścieżka względna, globy, `package:` lub `asset:`):

```console
$ echo "class G7 extends Wezel7 {}" >> lib/wezly/w7.dart
$ echo "class G8 extends Wezel8 {}" >> lib/wezly/w8.dart
$ dart run build_runner build --build-filter="lib/wezly/w7.g.dart"
  ...
  Built with build_runner/aot in 0s; wrote 2 outputs.
$ grep -c G8 lib/wezly/w8.g.dart
0
$ dart run build_runner build
  ...
  Built with build_runner/aot in 0s; wrote 400 outputs.
```

Zbudował się tylko `w7.g.dart`. `w8.g.dart` został **nieaktualny**, a następny zwykły build przepisał wszystkie 400 wyjść. W jednym z moich przebiegów (bezpośrednio po zmianie `generate_for`) po buildzie z filtrem plik `w8.g.dart` w ogóle zniknął z dysku. Traktuj `--build-filter` jako narzędzie do szybkiej iteracji nad jednym plikiem, nigdy jako stan do zatwierdzenia.

---

## 7. Ręczne zmiany, `--only-check` i CI

Od `build_runner` 2.16 każdy build **naprawia** wygenerowane pliki, które ktoś zmienił ręcznie (licznik `fixed`). Stare zachowanie — zostawić ręczne zmiany, dopóki nie zmieni się wejście — włącza `--keep-modified-outputs`:

```console
$ echo "// ręczna poprawka" >> lib/wyrazenie.g.dart
$ dart run build_runner build --keep-modified-outputs
  Built with build_runner/aot in 0s; wrote 0 outputs.
$ tail -1 lib/wyrazenie.g.dart
// ręczna poprawka
$ dart run build_runner build
  Built with build_runner/aot in 0s; wrote 1 output.
$ tail -1 lib/wyrazenie.g.dart
}
```

`--only-check` niczego nie zapisuje ani nie usuwa: buduje w pamięci, porównuje z dyskiem i kończy się kodem 1 przy różnicy. Litery w raporcie: `I` — *Incorrect* (inna treść), `M` — *Missing* (brak pliku), `U` — *Unexpected* (plik, który nie powinien istnieć).

```console
$ cat >> lib/wyrazenie.dart <<'EOF'

class Iloraz extends Wyrazenie {
  final Wyrazenie lewa, prawa;
  Iloraz(this.lewa, this.prawa);
}
EOF
$ dart run build_runner build --only-check
  0s wizytator_gen:wizytator on 403 inputs; bin/main.dart
  0s wizytator_gen:wizytator on 403 inputs: 402 skipped, 1 output
  0s source_gen:combining_builder on 403 inputs; bin/main.dart
  0s source_gen:combining_builder on 403 inputs: 402 skipped, 1 output
E Verify failed due to Incorrect|Missing|Unexpected:
  
  I lib/wyrazenie.g.dart
  Failed to build with build_runner/aot in 0s; wrote 2 outputs.
$ echo $?
1
$ grep -c Iloraz lib/wyrazenie.g.dart
0
$ rm lib/wezly/w3.g.dart && dart run build_runner build --only-check
  ...
E Verify failed due to Incorrect|Missing|Unexpected:
  
  I lib/wyrazenie.g.dart
  M lib/wezly/w3.g.dart
  Failed to build with build_runner/aot in 0s; wrote 3 outputs.
```

Wbrew „wrote N outputs” w ostatniej linii pliki źródłowe zostają nietknięte — liczba dotyczy cache w `.dart_tool`. Dlatego w drugim raporcie wciąż jest `I lib/wyrazenie.g.dart`: `--only-check` niczego nie naprawił, a raport opisuje wszystkie różnice, nie tylko te od ostatniego uruchomienia.

### Bramka w CI

Jeśli zatwierdzasz `*.g.dart` (zob. moduł [0.1](../00-start/01-generowanie-kodu-w-pigulce.md)), CI powinien sprawdzać, że są aktualne. Wcześniej robiło się to przez `build` + `git diff --exit-code`. `--only-check` robi to bez zapisu i bez gita. Minimalny zestaw poleceń (każde sprawdzone lokalnie):

```console
$ dart pub get
$ dart run build_runner build --only-check
$ dart test
```

Na czystej maszynie (bez `.dart_tool/build`) `--only-check` też działa poprawnie, tylko płaci za kompilację builderów:

```console
$ rm -rf .dart_tool/build && dart run build_runner build --only-check
  compiling builders/aot
  17s compiling builders/aot
  ...
  0s wizytator_gen:wizytator on 403 inputs: 202 not triggered, 201 output
  0s source_gen:combining_builder on 403 inputs: 201 output, 202 no-op
E Verify failed due to Incorrect|Missing|Unexpected:
  
  I lib/wyrazenie.g.dart
  M lib/wezly/w3.g.dart
  Failed to build with build_runner/aot in 17s; wrote 402 outputs.
```

Runnery CI to zwykle Linux, a pliki `.g.dart` często zatwierdzasz z macOS. Wygenerowany kod nie zależy od platformy: w kontenerze Linux arm64 (Podman, `docker.io/library/dart:stable`, Dart 3.14.3) pakiet `app` z modułu 3.1, z `wyrazenie.g.dart` wygenerowanym na macOS, przeszedł bramkę bez różnic:

```console
$ podman run --rm --platform linux/arm64 -v "$PWD":/w:Z docker.io/library/dart:stable \
    bash -c 'cd /w/app && dart pub get && dart run build_runner build --only-check && dart test'
...
  compiling builders/aot
  18s compiling builders/aot
  ...
  1s wizytator_gen:wizytator on 2 inputs: 1 output, 1 no-op
  0s source_gen:combining_builder on 2 inputs: 1 output, 1 no-op
  Built with build_runner/aot in 19s; wrote 2 outputs.
00:00 +1: All tests passed!
```

Przykładowy job GitHub Actions (samego pliku workflow nie uruchamiano na serwerze CI; polecenia jak wyżej):

```yaml
# Plik: .github/workflows/codegen.yml
jobs:
  codegen:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: dart-lang/setup-dart@v1
      - run: dart pub get
      - run: dart run build_runner build --only-check
      - run: dart test
```

Zostaje pytanie, czy cache'ować `.dart_tool/build` między przebiegami. Zysk to głównie te kilkanaście–kilkadziesiąt sekund kompilacji AOT. Koszt to ryzyko nieaktualnego stanu, a `build_runner` sam wykrywa zmiany builderów po skrótach (`build.dart.aot.digest`). Jeśli cache'ujesz, kluczem niech będzie `pubspec.lock` (plus wersja SDK). Przy niewielu generatorach zwykle wystarcza cache `~/.pub-cache`. Na Linuksie w CI możesz dodatkowo profilować buildery przez `--force-aot --dart-aot-perf` (sekcja 4.3) — wynik trafia do `perf.data`.

### Usunięte flagi

Stare instrukcje (także w wielu README pakietów) wciąż każą pisać `--delete-conflicting-outputs`. Od 2.7 `build_runner` zawsze usuwa kolidujące pliki, a obecnie flaga jest tylko akceptowana z ostrzeżeniem:

```console
$ dart run build_runner build --delete-conflicting-outputs
W These options have been removed and were ignored: --delete-conflicting-outputs
  ...
```

Tak samo traktowane są `--fail-on-severe`, `--log-performance`, `--low-resources-mode` i `--track-performance`. `--log-performance` nadal wymaga wartości (`--log-performance=katalog`) — bez niej parser kończy się błędem `Missing argument for "--log-performance".`, zanim wypisze ostrzeżenie. Usuń je ze skryptów, żeby ostrzeżenie nie zasłaniało prawdziwych.

## Ściągawka

| Zagadnienie | W `build_runner` 2.17.1 | Na co uważać |
|-------------|-------------------------|--------------|
| logi generatora | `log.fine/info/warning/severe` z `package:build` | `fine`/`info` widać tylko z `-v`; `severe` = **porażka buildu** |
| kompilacja builderów | domyślnie AOT, `--force-jit`, `--force-aot` | AOT: ~15–60 s po każdej zmianie kodu buildera; JIT: ~3–4 s |
| debugowanie | `--force-jit --dart-jit-vm-arg=--observe` | bez `--force-jit` flaga `--dart-jit-vm-arg` jest **po cichu ignorowana** |
| debugowanie przez testy | `dart test --pause-after-load` lub „Debug” w IDE | `build_test` uruchamia builder w procesie testu — zwykły breakpoint działa |
| pomiary | `--verbose-durations` | pierwsza liczba to czas od startu fazy, nie czas kroku |
| zakres buildu | `generate_for`, `triggers` + `run_only_if_triggered`, `--build-filter` | `--build-filter` zostawia resztę wyjść nieaktualną |
| CI | `--only-check` (od 2.16) | nic nie zapisuje, a każda różnica kończy build kodem 1 |
| ręczne poprawki w `.g.dart` | domyślnie **cofane**, `--keep-modified-outputs` je zostawia | zachowanie zmienione w 2.16 |
| usunięte flagi | `--delete-conflicting-outputs`/`-d`, `--low-resources-mode`, `--log-performance` | ostrzeżenie „These options have been removed and were ignored” |
| profil `perf` | `--force-aot --dart-aot-perf` | flaga istnieje **tylko na Linuksie**; wynik w `perf.data` w katalogu pakietu |

---

## Podsumowanie

1. Loguj przez `log` z `package:build`: `fine`/`info` widać z `-v`, `warning` zawsze, a `severe` kończy build porażką i usuwa zależne wyjścia — nawet bez wyjątku.
2. `build_runner` generuje `.dart_tool/build/entrypoint/build.dart` z fabrykami builderów i uruchamia go jako proces potomny, domyślnie skompilowany AOT.
3. Każda zmiana kodu buildera lub jego zależności (także pakietu adnotacji) oznacza rekompilację (AOT ~15–60 s, JIT ~3–4 s) i pełny build. Przy pracy nad generatorem używaj `--force-jit` albo testów.
4. `--dart-jit-vm-arg` działa tylko z `--force-jit`. Bez niego jest po cichu ignorowane.
5. Breakpoint w generatorze: `--force-jit --dart-jit-vm-arg=--observe --dart-jit-vm-arg=--pause-isolates-on-start` + „attach” w IDE. Częściej wygodniej debugować test `build_test`, bo builder działa w procesie testu.
6. Krok `skipped` nie wykona twojego kodu — breakpoint nie zadziała, dopóki nie zmienisz wejścia.
7. `--verbose-durations` rozbija czas na budowanie, analizę i śledzenie. Sam generator to zwykle ułamki sekundy, a dominuje kompilacja builderów.
8. Zakres zawężasz przez `generate_for` (użytkownik, mapa `include`/`exclude`), `triggers` + `run_only_if_triggered` (autor generatora) i `--build-filter` (tylko do iteracji).
9. W CI: `dart run build_runner build --only-check` (I/M/U, kod 1). Ręczne zmiany w `.g.dart` są cofane od 2.16, chyba że użyjesz `--keep-modified-outputs`.
10. `--delete-conflicting-outputs` i spółka to usunięte flagi. `--dart-aot-perf` istnieje tylko na Linuksie; profil z `perf` pokazuje nazwy funkcji Darta, bo skrypt AOT to ELF z symbolami.

---

## Ćwiczenia

### Ćwiczenie 1: Poprawka komentarza w adnotacji (Przewidź wynik)

Pakiet `app` ma 403 pliki, z czego 201 z `@GenerujWizytatora`. Ostatni build zakończył się sukcesem, nic się nie zmieniło. Dopisujesz komentarz `// zmiana2` na końcu `wizytator_annotation/lib/wizytator_annotation.dart` i uruchamiasz `dart run build_runner build --verbose-durations`. Ile mniej więcej potrwa build i ile plików zostanie zapisanych?

<details><summary>Odpowiedź</summary>

```console
  compiling builders/aot
  28.05s compiling builders/aot
  0.13s wizytator_gen:wizytator on 403 inputs: 201 output, 202 no-op; ...
  0.03s source_gen:combining_builder on 403 inputs: 201 output, 202 no-op; ...
  Built with build_runner/aot in 28.06s; wrote 402 outputs.
```

Kilkadziesiąt sekund i 402 zapisane pliki (201 `.g.part` w cache + 201 `.g.dart`). `wizytator_gen` importuje `wizytator_annotation`, więc dla `build_runner` zmienił się kod buildera. Skrypt `entrypoint/build.dart` jest kompilowany AOT od nowa, a wszystkie kroki tego buildera są unieważniane, bo nowy builder mógłby generować coś innego. Treść wyjść się nie zmieniła, ale `build_runner` dowie się o tym dopiero po wykonaniu kroków.

</details>

### Ćwiczenie 2: Debuger, który się nie odzywa (Znajdź błąd)

Skrypt `debug.sh` miał uruchamiać build z debugerem:

```console
$ dart run build_runner build --dart-jit-vm-arg=--observe --dart-jit-vm-arg=--pause-isolates-on-start
  0s wizytator_gen:wizytator on 3 inputs; bin/main.dart
  0s wizytator_gen:wizytator on 3 inputs: 2 skipped, 1 same
  ...
  Built with build_runner/aot in 0s; wrote 2 outputs.
```

Nie pojawił się adres VM Service, a build nie zatrzymał się na starcie. Co jest nie tak?

<details><summary>Odpowiedź</summary>

W ostatniej linii stoi `build_runner/aot`. Od wersji 2.14 buildery kompilują się domyślnie do AOT, a `--dart-jit-vm-arg` dotyczy wyłącznie uruchomienia JIT — w trybie AOT jest ignorowane bez ostrzeżenia. Poprawnie:

```console
$ dart run build_runner build --force-jit --dart-jit-vm-arg=--observe --dart-jit-vm-arg=--pause-isolates-on-start
  compiling builders/jit
  5s compiling builders/jit
The Dart VM service is listening on http://127.0.0.1:8181/<TOKEN>/
...
```

Dodatkowo, gdy krok jest `skipped` (wejście bez zmian), generator się nie wykona i breakpoint nie zadziała. Przed debugowaniem zmień plik wejściowy.

</details>

### Ćwiczenie 3: Bramka „czy .g.dart są aktualne” (Przepisz idiomatycznie)

Skrypt CI z czasów sprzed `build_runner` 2.16:

```console
$ dart run build_runner build --delete-conflicting-outputs
$ git diff --exit-code -- '*.g.dart'
```

Przepisz go na obecne `build_runner` i wyjaśnij, co zyskujesz.

<details><summary>Rozwiązanie referencyjne</summary>

```console
$ dart run build_runner build --only-check
```

- `--delete-conflicting-outputs` jest usunięte. Daje tylko ostrzeżenie `These options have been removed and were ignored`, które zaśmieca log.
- `--only-check` nie zapisuje niczego na dysk, więc CI nie zostawia zmienionego drzewa roboczego. Nie potrzebuje gita ani wzorca `*.g.dart` — wie, które pliki są wyjściami, także te z innymi rozszerzeniami.
- Raport rozróżnia `I` (nieaktualna treść), `M` (brak pliku) i `U` (plik nadmiarowy). Wariant z `git diff` nie wykrywa pliku, którego nikt nie dodał do repozytorium — a to jest typowy błąd przy nowym modelu.
- Kod wyjścia 1 przy jakiejkolwiek różnicy.

</details>

### Ćwiczenie 4: Tylko `lib/wezly` (Zadanie)

W pakiecie `app` generator ma działać wyłącznie na plikach w `lib/wezly/`. Testy (`test/`), `bin/` i `lib/inne/` mają być pomijane. Napisz `app/build.yaml` i sprawdź w `--verbose-durations`, ilu wejść dotyczy krok generatora.

<details><summary>Rozwiązanie referencyjne</summary>

```yaml
# Plik: app/build.yaml
targets:
  $default:
    builders:
      wizytator_gen:wizytator:
        generate_for:
          include:
            - lib/wezly/**.dart
```

Linia kroku powinna zaczynać się od `wizytator_gen:wizytator on 200 inputs`. Uwaga: `lib/wyrazenie.dart` też ma adnotację. Jeśli go nie dopiszesz do `include`, jego `.g.dart` przestanie być wyjściem. `build_runner` usunie wtedy wygenerowany plik, a biblioteka z `part 'wyrazenie.g.dart';` przestanie się kompilować. Wersja z sekcji 6 (`include: [lib/**.dart]`, `exclude: [lib/inne/**]`) daje 201 wejść i zachowuje `wyrazenie.dart`.

Nie zapisuj `exclude` jako elementu listy (`- exclude: lib/inne/**`). `build_runner` 2.17.1 kończy się wtedy wyjątkiem `type '_Map<String, List<dynamic>>' is not a subtype of type 'YamlMap'` z `BuildConfig.parse`, a nie komunikatem o błędzie konfiguracji.

</details>

---

**Następny moduł:** [4.1 Projekt końcowy: generator dekoderów i enkoderów binarnych](../04-projekt/01-generator-dekoderow-binarnych.md)
**Poprzedni moduł:** [3.1 Testowanie generatorów](01-testowanie-generatorow.md)
