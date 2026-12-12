---
id: "2.2"
title: "Pierwszy własny builder bez source_gen"
difficulty: "advanced"
section: "02-wlasne-generatory"
prerequisites:
  - "Jak działa build_runner"
  - "Najprostszy generator bez build_runner"
---

# 2.2 Pierwszy własny builder bez source_gen

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [Jak działa build_runner](../01-build-runner/01-jak-dziala-build-runner.md), [Najprostszy generator bez build_runner](01-skrypt-generujacy.md), [dart:math i dart:typed_data](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/10-standard-library/06-dart-math-typed.md)
- **Cele nauki:**
  1. Napisać klasę implementującą `Builder`: zadeklarować `buildExtensions`, czytać wejście i zapisywać wyjście przez `BuildStep`.
  2. Udostępnić builder innym pakietom: sekcja `builders:` w `build.yaml`, fabryka z `BuilderOptions`, `auto_apply`, `build_to`.
  3. Rozumieć dopasowywanie `buildExtensions`: sufiksy, grupy przechwytujące `{{}}`, `^` i wejścia syntetyczne `$lib$`.
  4. Wiedzieć, czemu builder nie może czytać plików przez `dart:io` i jak raportować postęp oraz błędy (`log`, wyjątki).

---

W module [2.1](01-skrypt-generujacy.md) generator był zwykłym skryptem: sam czytał pliki, sam je zapisywał, a o tym, kiedy go uruchomić, decydowałeś ty albo CI. **Builder** to ten sam pomysł opakowany w interfejs, który rozumie `build_runner`. W zamian za trzymanie się kilku reguł dostajesz inkrementalność (przebudowa tylko tego, co się zmieniło), tryb `watch`, kolejność faz i możliwość użycia generatora w dowolnym pakiecie przez samą zależność w `pubspec.yaml`.

Ten moduł celowo **nie używa `source_gen` ani analizatora**: wejściem jest własny, nie-dartowy format (opis kodów operacji strumienia poleceń rysowania), a wyjściem plik `.dart` z typem `enum` i funkcją dekodującą. Takie buildery (DSL → Dart) są najprostsze i dla backendu aplikacji graficznej bardzo praktyczne: tabele opkodów, palety, opisy formatów plików, shadery jako stałe napisowe.

Wersje użyte w module: Dart SDK 3.14.2, `build` 5.0.0, `build_runner` 2.17.1, `build_config` 1.4.0, `glob` 2.2.0.

---

## 1. Dwa pakiety: generator i użytkownik

Generator żyje w osobnym pakiecie, a pakiet, który z niego korzysta, dodaje go jako **`dev_dependency`** — generator jest potrzebny w czasie budowania, nie w działającym programie. W przykładzie oba pakiety leżą obok siebie i łączy je zależność `path:`:

```text
m22/
  opkody_gen/            # pakiet z builderem
    pubspec.yaml
    build.yaml
    lib/builder.dart
    lib/src/opkody_builder.dart
  maszyna/               # pakiet, który go używa
    pubspec.yaml
    lib/rysowanie.opcodes
    lib/dekoder.dart
    bin/main.dart
```

```yaml
# Plik: opkody_gen/pubspec.yaml
name: opkody_gen
publish_to: none
environment:
  sdk: ^3.14.0
dependencies:
  build: ^5.0.0
```

Generator zależy wyłącznie od `package:build` (interfejsy). Nie zależy od `build_runner` — to narzędzie, które uruchamia buildery, i dodaje je użytkownik.

```yaml
# Plik: maszyna/pubspec.yaml
name: maszyna
publish_to: none
environment:
  sdk: ^3.14.0
dev_dependencies:
  build_runner: ^2.17.1
  opkody_gen:
    path: ../opkody_gen
```

> **Pułapka:** `build` 5.0.0 to ponownie opublikowane, wycofane `build` 4.1.0. Nowy członek `BuildStep.librarySourceSink` zepsuł pakiety implementujące `BuildStep`, więc `build_runner` 2.17.1 akceptuje **tylko** `build` 5.0.x. Generator z ograniczeniem `build: ^4.0.0` nie da się rozwiązać razem z najnowszym `build_runner` — przy aktualizacji podnieś oba.

---

## 2. Wejście: mały DSL zamiast Darta

Strumień poleceń rysowania to ciąg bajtów: kod operacji i stała liczba bajtów argumentów. Opis kodów trzymamy w pliku tekstowym, który łatwo przejrzeć w code review:

```text
# Plik: maszyna/lib/rysowanie.opcodes
# Strumień poleceń rysowania: mnemonik, kod, liczba operandów (bajtów)
NOP      0x00  0
MOVE_TO  0x01  4
LINE_TO  0x02  4
COLOR    0x10  4
FILL     0x20  0
END      0xFF  0
```

Z tego pliku builder ma wygenerować `rysowanie.opcodes.dart` z typem `enum` i funkcją `dekoduj(int bajt)`. Pisanie tej tabeli ręcznie w dwóch miejscach (enum i `switch`) to przepis na rozjazd: dodasz opkod do enuma i zapomnisz o `switch`. Generator robi obie rzeczy z jednego źródła.

---

## 3. Klasa `Builder`

Interfejs `Builder` ma dwa elementy: mapę `buildExtensions` i metodę `build`.

```dart
// Plik: opkody_gen/lib/src/opkody_builder.dart
import 'package:build/build.dart';

/// Jedna linia pliku .opcodes: `MNEMONIK  0xKOD  LICZBA_OPERANDOW`.
typedef Instrukcja = ({String mnemonik, int kod, int operandy});

class OpkodyBuilder implements Builder {
  final String nazwaTypu;
  OpkodyBuilder({required this.nazwaTypu});

  @override
  Map<String, List<String>> get buildExtensions => const {
    '.opcodes': ['.opcodes.dart'],
  };

  @override
  Future<void> build(BuildStep buildStep) async {
    final wejscie = buildStep.inputId;
    final tekst = await buildStep.readAsString(wejscie);
    final instrukcje = parsuj(tekst, wejscie.path);

    final wyjscie = wejscie.addExtension('.dart');
    await buildStep.writeAsString(wyjscie, generuj(instrukcje, wejscie));
    log.info('${wejscie.path}: ${instrukcje.length} instrukcji');
  }

  List<Instrukcja> parsuj(String tekst, String plik) {
    final wynik = <Instrukcja>[];
    final kody = <int, String>{};
    final linie = tekst.split('\n');
    for (var i = 0; i < linie.length; i++) {
      final linia = linie[i].split('#').first.trim();
      if (linia.isEmpty) continue;
      final czesci = linia.split(RegExp(r'\s+'));
      if (czesci.length != 3) {
        throw FormatException('$plik:${i + 1}: oczekiwano 3 kolumn: "$linia"');
      }
      final kod = int.parse(czesci[1]);
      if (kod < 0 || kod > 0xFF) {
        throw FormatException('$plik:${i + 1}: kod poza zakresem bajtu: $kod');
      }
      if (kody[kod] case final inny?) {
        throw FormatException(
          '$plik:${i + 1}: kod 0x${kod.toRadixString(16)} zajęty przez $inny',
        );
      }
      kody[kod] = czesci[0];
      wynik.add((
        mnemonik: czesci[0],
        kod: kod,
        operandy: int.parse(czesci[2]),
      ));
    }
    return wynik;
  }

  /// MOVE_TO -> moveTo
  static String nazwa(String mnemonik) {
    final czesci = mnemonik.toLowerCase().split('_');
    return czesci.first +
        czesci.skip(1).map((c) => c[0].toUpperCase() + c.substring(1)).join();
  }

  String generuj(List<Instrukcja> instrukcje, AssetId zrodlo) {
    String hex(int k) => '0x${k.toRadixString(16).padLeft(2, '0')}';
    final b = StringBuffer()
      ..writeln('// GENERATED CODE - DO NOT MODIFY BY HAND')
      ..writeln('// Źródło: ${zrodlo.path}')
      ..writeln()
      ..writeln('enum $nazwaTypu {');
    for (final i in instrukcje) {
      b.writeln(
        '  ${nazwa(i.mnemonik)}(${hex(i.kod)}, ${i.operandy}),',
      );
    }
    b
      ..writeln('  ;')
      ..writeln()
      ..writeln('  final int kod;')
      ..writeln('  final int operandy;')
      ..writeln('  const $nazwaTypu(this.kod, this.operandy);')
      ..writeln()
      ..writeln('  /// Dekoduje bajt kodu operacji; null dla nieznanego kodu.')
      ..writeln('  static $nazwaTypu? dekoduj(int bajt) => switch (bajt) {');
    for (final i in instrukcje) {
      b.writeln('    ${hex(i.kod)} => ${nazwa(i.mnemonik)},');
    }
    b
      ..writeln('    _ => null,')
      ..writeln('  };')
      ..writeln('}');
    return b.toString();
  }
}
```

Najważniejsze elementy:

- **`buildExtensions`** mówi `build_runner`owi z góry, *jakie pliki* builder może wyprodukować z *jakiego* wejścia. Na tej podstawie `build_runner` układa graf zależności, zanim cokolwiek uruchomi. Builder, który chciałby „zobaczyć wejście i zdecydować, ile plików wypluć”, w tym modelu nie istnieje: każde wyjście musi być znane przed uruchomieniem (może jednak **nie zostać zapisane** — wtedy po prostu go nie ma).
- **`buildStep.inputId`** to `AssetId` — para *pakiet + ścieżka względna wobec katalogu pakietu* (`maszyna|lib/rysowanie.opcodes`). Nie jest to ścieżka w systemie plików; ten sam kod działa dla plików w zależnościach z `~/.pub-cache`.
- **`readAsString` / `writeAsString`** idą przez `build_runner`, który przy okazji zapisuje, *co* builder przeczytał. Dzięki temu wie, kiedy wynik się zdezaktualizował (sekcja 7).
- `AssetId` ma `addExtension` (`rysowanie.opcodes` → `rysowanie.opcodes.dart`) i `changeExtension` (zamienia ostatnie rozszerzenie: `rysowanie.dart`). Tu potrzebny jest `addExtension`, bo tak brzmi deklaracja — ćwiczenie 2 pokazuje, co się dzieje przy pomyłce.

Generowany kod piszemy przez `StringBuffer`. Dla tak prostego wyjścia to wystarczy. Jak zastąpić sklejanie napisów drzewem składni i sformatować wynik przez `dart_style`, pokazuje moduł [2.5](05-code-builder.md).

---

## 4. Fabryka i `build.yaml` generatora

`build_runner` nie tworzy builderów sam. Wywołuje **fabrykę** — funkcję najwyższego poziomu o sygnaturze `Builder Function(BuilderOptions)`:

```dart
// Plik: opkody_gen/lib/builder.dart
import 'package:build/build.dart';

import 'src/opkody_builder.dart';

/// Fabryka wskazana w build.yaml (`builder_factories`).
Builder opkodyBuilder(BuilderOptions options) => OpkodyBuilder(
  nazwaTypu: options.config['nazwa_typu'] as String? ?? 'Opkod',
);
```

Fabrykę i jej metadane opisuje sekcja `builders:` w `build.yaml` **pakietu generatora**:

```yaml
# Plik: opkody_gen/build.yaml
builders:
  opkody:
    import: "package:opkody_gen/builder.dart"
    builder_factories: ["opkodyBuilder"]
    build_extensions: {".opcodes": [".opcodes.dart"]}
    auto_apply: dependents
    build_to: source
    defaults:
      options:
        nazwa_typu: Opkod
```

| Klucz | Znaczenie |
|-------|-----------|
| `opkody` | nazwa buildera; pełny klucz to `opkody_gen:opkody` (pakiet:nazwa) |
| `import` | biblioteka z fabryką — zawsze `package:` URI |
| `builder_factories` | lista nazw fabryk; zwykle jedna |
| `build_extensions` | musi być zgodne z `buildExtensions` klasy (scalonym dla wszystkich fabryk) |
| `auto_apply` | `none` (domyślnie), `dependents`, `all_packages`, `root_package` |
| `build_to` | `cache` (domyślnie) albo `source` |
| `defaults.options` | domyślna zawartość `BuilderOptions.config`; są też `dev_options` i `release_options` |

`auto_apply: dependents` znaczy: uruchom ten builder w każdym pakiecie, który **bezpośrednio** zależy od `opkody_gen`. Dzięki temu użytkownik nie musi niczego wpisywać do swojego `build.yaml` — wystarcza `dev_dependency`.

Uruchomienie w pakiecie `maszyna`:

```console
$ cd maszyna
$ dart pub get
Changed 46 dependencies!
$ dart run build_runner build
  compiling builders/aot
  12s compiling builders/aot
  0s opkody_gen:opkody on 1 input; lib/rysowanie.opcodes
  0s opkody_gen:opkody on 1 input: 1 output
  Built with build_runner/aot in 12s; wrote 1 output.
```

Pierwsze uruchomienie to głównie kompilacja skryptu buildu — od `build_runner` 2.14 domyślnie w trybie AOT (szczegóły w module [1.1](../01-build-runner/01-jak-dziala-build-runner.md)). Każda zmiana kodu generatora wymusza ponowną kompilację, więc kolejne iteracje nad builderem kosztują kilkanaście sekund, a nie ułamek sekundy. Jak to skrócić i jak debugować builder, opisuje moduł [3.2](../03-testy-i-debugowanie/02-debugowanie-wydajnosc.md); jak testować go bez `build_runner` w ogóle — moduł [3.1](../03-testy-i-debugowanie/01-testowanie-generatorow.md).

Wygenerowany plik (prawdziwy wynik):

```dart
// Plik: maszyna/lib/rysowanie.opcodes.dart
// GENERATED CODE - DO NOT MODIFY BY HAND
// Źródło: lib/rysowanie.opcodes

enum Opkod {
  nop(0x00, 0),
  moveTo(0x01, 4),
  lineTo(0x02, 4),
  color(0x10, 4),
  fill(0x20, 0),
  end(0xff, 0),
  ;

  final int kod;
  final int operandy;
  const Opkod(this.kod, this.operandy);

  /// Dekoduje bajt kodu operacji; null dla nieznanego kodu.
  static Opkod? dekoduj(int bajt) => switch (bajt) {
    0x00 => nop,
    0x01 => moveTo,
    0x02 => lineTo,
    0x10 => color,
    0x20 => fill,
    0xff => end,
    _ => null,
  };
}
```

Wygenerowany plik jest zwykłą biblioteką (nie `part`) — wejście nie jest Dartem, więc nie ma do czego go dołączać. Używamy go jak każdego innego pliku:

```dart
// Plik: maszyna/lib/dekoder.dart
import 'dart:typed_data';

import 'rysowanie.opcodes.dart';

/// Dekoduje strumień poleceń: bajt kodu + `operandy` bajtów argumentów.
Iterable<(Opkod, Uint8List)> dekoduj(Uint8List bajty) sync* {
  var i = 0;
  while (i < bajty.length) {
    final op = Opkod.dekoduj(bajty[i]);
    if (op == null) {
      throw FormatException('nieznany kod operacji', bajty, i);
    }
    final argumenty = Uint8List.sublistView(bajty, i + 1, i + 1 + op.operandy);
    yield (op, argumenty);
    i += 1 + op.operandy;
    if (op == Opkod.end) return;
  }
}
```

```dart
// Plik: maszyna/bin/main.dart
import 'dart:typed_data';

import 'package:maszyna/dekoder.dart';

void main() {
  final strumien = Uint8List.fromList([
    0x10, 255, 0, 0, 255, // COLOR r g b a
    0x01, 0, 10, 0, 20, //   MOVE_TO x=10 y=20 (u16 big-endian)
    0x02, 0, 30, 0, 40, //   LINE_TO
    0x20, //                 FILL
    0xFF, //                 END
  ]);
  for (final (op, argumenty) in dekoduj(strumien)) {
    print('${op.name.padRight(7)} $argumenty');
  }
}
// Oczekiwane wyjście:
// color   [255, 0, 0, 255]
// moveTo  [0, 10, 0, 20]
// lineTo  [0, 30, 0, 40]
// fill    []
// end     []
```

`Uint8List.sublistView` tworzy widok bez kopiowania — więcej o widokach w module [10.6](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/10-standard-library/06-dart-math-typed.md).

> **W aplikacji graficznej:** tak wygląda typowy most między warstwą UI a backendem obliczeniowym: UI (albo silnik renderujący w C przez FFI) wysyła zwarty strumień poleceń, backend go dekoduje. Opis opkodów w jednym pliku `.opcodes` może generować kod po obu stronach — tu Darta, a drugi builder albo skrypt może z tego samego pliku wygenerować nagłówek C.

---

## 5. Opcje: `BuilderOptions` z trzech źródeł

`options.config` to mapa zbudowana z warstw, od najsłabszej:

1. `defaults.options` w `build.yaml` generatora (u nas `nazwa_typu: Opkod`),
2. `dev_options` albo `release_options` (zależnie od `--release`),
3. opcje użytkownika w jego `build.yaml`, w sekcji `targets:`,
4. `--define` z wiersza poleceń.

Użytkownik nadpisuje opcję we **własnym** `build.yaml`:

```yaml
# Plik: maszyna/build.yaml
targets:
  $default:
    builders:
      opkody_gen:opkody:
        options:
          nazwa_typu: Polecenie
```

```console
$ dart run build_runner build
  0s opkody_gen:opkody on 1 input; lib/rysowanie.opcodes
  0s opkody_gen:opkody on 1 input: 1 output
  Built with build_runner/aot in 0s; wrote 1 output.
$ grep -n "enum\|static" lib/rysowanie.opcodes.dart
4:enum Polecenie {
18:  static Polecenie? dekoduj(int bajt) => switch (bajt) {
```

Zmiana konfiguracji wystarczyła, żeby `build_runner` przebudował wyjście — opcje są częścią „wejść” kroku buildu. To samo jednorazowo z wiersza poleceń (bez pliku `build.yaml`):

```console
$ dart run build_runner build --define "opkody_gen:opkody=nazwa_typu=Instr"
...
  Built with build_runner/aot in 0s; wrote 1 output.
$ grep -n "^enum" lib/rysowanie.opcodes.dart
4:enum Instr {
```

> **Pułapka:** `options.config` to `Map<String, dynamic>` z YAML-a — bez typów i bez walidacji. Literówka w nazwie klucza (`nazwaTypu` zamiast `nazwa_typu`) po cichu da wartość domyślną. W poważnym generatorze sprawdzaj w fabryce, czy nie ma nieznanych kluczy, i rzucaj `ArgumentError` z listą dozwolonych.

---

## 6. `build_to: source` kontra `cache`

Przy `build_to: source` wynik ląduje obok wejścia, w drzewie pakietu: widzi go edytor, `dart run`, `dart test`, git. Przy `build_to: cache` (wartość **domyślna**) — w tzw. drzewie artefaktów `.dart_tool/build/generated/<pakiet>/`.

Sprawdźmy, co się stanie, gdy w `opkody_gen/build.yaml` zmienimy `build_to` na `cache`:

```console
$ dart run build_runner build
  0s opkody_gen:opkody on 1 input; lib/rysowanie.opcodes
  0s opkody_gen:opkody on 1 input: 1 output
  Built with build_runner/aot in 0s; wrote 1 output.
$ ls lib
dekoder.dart
rysowanie.opcodes
$ find .dart_tool/build/generated -type f
.dart_tool/build/generated/maszyna/lib/rysowanie.opcodes.dart
$ dart run bin/main.dart
lib/dekoder.dart:3:8: Error: Error when reading 'lib/rysowanie.opcodes.dart': No such file or directory
import 'rysowanie.opcodes.dart';
       ^
lib/dekoder.dart:6:11: Error: Type 'Opkod' not found.
...
$ dart run build_runner run bin/main.dart
  0s opkody_gen:opkody on 1 input: 1 skipped
  Built with build_runner/jit in 6s; wrote 0 outputs.
color   [255, 0, 0, 255]
moveTo  [0, 10, 0, 20]
lineTo  [0, 30, 0, 40]
fill    []
end     []
```

`build_runner` przy okazji **usunął** stary `lib/rysowanie.opcodes.dart` ze źródeł — wynik ma żyć w jednym miejscu. Zwykłe `dart run` pliku już nie widzi; programy trzeba uruchamiać przez `build_runner run` (albo `build_runner test`), który składa drzewo źródeł i artefaktów. Ciekawostka: `dart analyze` w tym stanie zgłosił `No issues found!` — analizator rozpoznaje układ `build_runner` i zagląda do `.dart_tool/build/generated`. Edytor nie pokaże więc błędu, który pokaże kompilator.

| | `source` | `cache` |
|-|----------|---------|
| gdzie | obok wejścia, w pakiecie | `.dart_tool/build/generated/` |
| `dart run` / `dart test` / Flutter | widzą plik | nie widzą — `build_runner run`/`test` |
| commit do repozytorium | możliwy (i częsty) | nie |
| publikacja na pub.dev | trafia do paczki | nie trafia |
| na jakich pakietach | **tylko** pakiet główny (*root*) | także zależności |
| typowe użycie | `.g.dart`, kod dla aplikacji | pliki pośrednie (np. `.g.part` dla `source_gen`, moduł [2.3](03-source-gen-adnotacje.md)) |

Builder z `build_to: source` uruchomiony „w zależności” zostanie odfiltrowany: nie wolno pisać do cudzego pakietu w `~/.pub-cache`. Dlatego biblioteki, które publikujesz, muszą mieć wygenerowane pliki **w paczce** — użytkownik ich nie wygeneruje.

---

## 7. Dlaczego nie `dart:io`: śledzenie zależności

`build_runner` wie, co przebudować, bo **każde** czytanie przechodzi przez `BuildStep`. Kiedy builder sięgnie po plik obok, przez `File`, ta zależność jest niewidoczna. Eksperyment: builder dokleja na początek wyniku nagłówek z `lib/naglowek.txt`, czytany przez `dart:io`:

```dart nocheck
// ❌ fragment build() — czytanie z pominięciem BuildStep
final naglowek = File('lib/naglowek.txt').readAsStringSync();
```

```console
$ echo "Licencja v1" > lib/naglowek.txt
$ dart run build_runner build
  Built with build_runner/aot in 36s; wrote 2 outputs.
$ head -1 lib/src/gen/obrazy.dart
// Licencja v1
$ echo "Licencja v2" > lib/naglowek.txt
$ dart run build_runner build
  0s opkody_gen_cap:opkody on 2 inputs; lib/opcodes/obrazy.opcodes
  0s opkody_gen_cap:opkody on 2 inputs: 2 skipped
  Built with build_runner/aot in 0s; wrote 0 outputs.
$ head -1 lib/src/gen/obrazy.dart
// Licencja v1
```

`2 skipped` — z punktu widzenia `build_runner` nic się nie zmieniło. Wynik jest nieaktualny, dopóki ktoś nie zrobi `build_runner clean`. Poprawka to jedna linia: czytaj przez `buildStep`.

```dart nocheck
// ✅ zależność zarejestrowana w grafie buildu
final naglowek = await buildStep.readAsString(
  AssetId(wejscie.package, 'lib/naglowek.txt'),
);
```

```console
$ echo "Licencja v3" > lib/naglowek.txt
$ dart run build_runner build
  0s opkody_gen_cap:opkody on 2 inputs; lib/opcodes/obrazy.opcodes
  0s opkody_gen_cap:opkody on 2 inputs: 2 output
  Built with build_runner/aot in 0s; wrote 2 outputs.
$ head -1 lib/src/gen/obrazy.dart
// Licencja v3
```

(Ten eksperyment działa na wariancie generatora z sekcji 8 — z wejściami w `lib/opcodes/` — stąd inne nazwy plików.)

Reguła: **każdy plik, który wpływa na wynik, czytaj przez `BuildStep`** — także pliki z innych pakietów (`AssetId('inny_pakiet', 'lib/x.yaml')`). Zmienne środowiskowe, czas, sieć i losowość też są niewidocznymi wejściami: wynik buildu powinien być czystą funkcją wejść.

---

## 8. Dopasowanie wejść: sufiks, `{{}}`, `^` i `$lib$`

Klucze `buildExtensions` mają cztery formy:

| Klucz | Przykład | Działanie |
|-------|----------|-----------|
| sufiks | `'.opcodes'` | pasuje do każdej ścieżki kończącej się sufiksem; wyjście = ścieżka z podmienionym sufiksem |
| grupa przechwytująca | `'lib/opcodes/{{nazwa}}.opcodes'` | `{{x}}` dopasowuje `.+` (także `/`); każde wyjście musi użyć każdej grupy dokładnie raz |
| pełna ścieżka | `'^lib/{{}}.opcodes'` | `^` kotwiczy dopasowanie na początku ścieżki |
| wejście syntetyczne | `r'$lib$'`, `r'$package$'` | builder uruchamia się **raz** na pakiet; wejście nie istnieje jako plik |

Grupy przechwytujące pozwalają pisać wyniki do innego katalogu niż wejście. Wariant generatora:

```yaml
# Plik: opkody_gen_cap/build.yaml (fragment)
    build_extensions: {"lib/opcodes/{{nazwa}}.opcodes": ["lib/src/gen/{{nazwa}}.dart"]}
```

```dart nocheck
// Plik: opkody_gen_cap/lib/src/opkody_builder.dart (fragment)
  @override
  Map<String, List<String>> get buildExtensions => const {
    'lib/opcodes/{{nazwa}}.opcodes': ['lib/src/gen/{{nazwa}}.dart'],
  };

  @override
  Future<void> build(BuildStep buildStep) async {
    // ...
    final wyjscie = buildStep.allowedOutputs.single; // zamiast składać ścieżkę
    // ...
  }
```

```console
$ find lib -type f | sort
lib/opcodes/obrazy.opcodes
lib/opcodes/rysowanie.opcodes
$ dart run build_runner build
  0s opkody_gen_cap:opkody on 2 inputs; lib/opcodes/obrazy.opcodes
  0s opkody_gen_cap:opkody on 2 inputs: 2 output
  Built with build_runner/aot in 15s; wrote 2 outputs.
$ find lib -type f | sort
lib/opcodes/obrazy.opcodes
lib/opcodes/rysowanie.opcodes
lib/src/gen/obrazy.dart
lib/src/gen/rysowanie.dart
```

`buildStep.allowedOutputs` to wyjścia, które `build_runner` wyliczył dla tego wejścia z deklaracji. Branie ich stamtąd zamiast składania ścieżki ręcznie usuwa całą klasę błędów (ćwiczenie 2). Funkcja `expectedOutputs(builder, assetId)` z `package:build` liczy to samo poza buildem — przydaje się w testach i w ćwiczeniu 1.

### Builder agregujący: `$lib$` i `findAssets`

Czasem potrzebny jest jeden plik z wielu wejść — np. biblioteka eksportująca wszystkie wygenerowane tabele. Wejściem jest wtedy syntetyczny `$lib$`, a pliki znajduje się globem:

```dart
// Plik: opkody_gen/lib/src/indeks_builder.dart
import 'package:build/build.dart';
import 'package:glob/glob.dart';

/// Builder agregujący: jedno wyjście z wielu wejść.
class IndeksBuilder implements Builder {
  @override
  Map<String, List<String>> get buildExtensions => const {
    r'$lib$': ['opkody.dart'],
  };

  @override
  Future<void> build(BuildStep buildStep) async {
    final pliki = await buildStep
        .findAssets(Glob('lib/**.opcodes'))
        .map((id) => id.path.substring('lib/'.length))
        .toList();
    pliki.sort(); // findAssets nie gwarantuje kolejności
    final b = StringBuffer('// GENERATED CODE - DO NOT MODIFY BY HAND\n\n');
    for (final p in pliki) {
      b.writeln("export '$p.dart';");
    }
    await buildStep.writeAsString(
      AssetId(buildStep.inputId.package, 'lib/opkody.dart'),
      b.toString(),
    );
  }
}
```

Dla `$lib$` wyjścia podaje się względem `lib/`. `Glob` pochodzi z pakietu `glob` (`dart pub add glob` w generatorze — u mnie `glob: ^2.2.0`). Rejestracja to drugi wpis w `builders:` i druga fabryka:

```yaml
# Plik: opkody_gen/build.yaml (dopisane)
  indeks:
    import: "package:opkody_gen/builder.dart"
    builder_factories: ["indeksBuilder"]
    build_extensions: {"$lib$": ["opkody.dart"]}
    auto_apply: dependents
    build_to: source
```

```dart nocheck
// Plik: opkody_gen/lib/builder.dart (dopisane)
Builder indeksBuilder(BuilderOptions options) => IndeksBuilder();
```

Po dodaniu drugiego pliku `lib/obrazy.opcodes`:

```console
$ dart run build_runner build
  0s opkody_gen:opkody on 2 inputs; lib/obrazy.opcodes
  0s opkody_gen:opkody on 2 inputs: 1 skipped, 1 output
  0s opkody_gen:indeks on 1 input; lib/$lib$
  0s opkody_gen:indeks on 1 input: 1 output
  Built with build_runner/aot in 0s; wrote 2 outputs.
$ cat lib/opkody.dart
// GENERATED CODE - DO NOT MODIFY BY HAND

export 'obrazy.opcodes.dart';
export 'rysowanie.opcodes.dart';

$ dart analyze
...
  error - lib/opkody.dart:4:8 - The name 'Opkod' is defined in the libraries 'package:maszyna/obrazy.opcodes.dart' and 'package:maszyna/rysowanie.opcodes.dart'. Try removing the export of one of the libraries, or explicitly hiding the name in one of the export directives. - ambiguous_export

1 issue found.
```

`findAssets` też jest śledzone: nowy plik pasujący do globu wywołał ponowne uruchomienie `indeks`. Błąd analizatora jest za to błędem projektowym generatora — dwa pliki `.opcodes` produkują typ o tej samej nazwie. Generator powinien wyprowadzać nazwę typu z nazwy pliku (`RysowanieOpkod`) albo indeks nie powinien eksportować wszystkiego hurtem.

> **Pułapka:** builder `$lib$` z `findAssets` czyta wszystkie pasujące pliki, więc przebudowuje się przy każdej ich zmianie. Używaj go do lekkich indeksów; ciężką pracę rób w builderach „jeden plik → jeden plik”.

---

## 9. Logowanie i błędy

Globalny `log` z `package:build` to `Logger` z pakietu `logging`, przypięty do bieżącego kroku buildu:

| Wywołanie | Widoczność | Skutek |
|-----------|------------|--------|
| `log.fine(...)`, `log.info(...)` | tylko z `-v` / `--verbose` | brak |
| `log.warning(...)` | zawsze, prefiks `W` | build się udaje |
| `log.severe(...)` | zawsze, prefiks `E` | **build się nie udaje** (kod wyjścia 1), ale wyjście zostaje zapisane |
| wyjątek z `build` | zawsze, prefiks `E` | build się nie udaje, wyjście **nie** zostaje zapisane |

Nasze `log.info` z sekcji 3 widać dopiero z `-v`:

```console
$ dart run build_runner build -v
  ...
  0s opkody_gen:opkody on 1 input; lib/rysowanie.opcodes
  opkody_gen:opkody on lib/rysowanie.opcodes:
  lib/rysowanie.opcodes: 6 instrukcji
  0s opkody_gen:opkody on 1 input: 1 output
  Built with build_runner/aot in 14s; wrote 1 output.
```

Ostrzeżenie i błąd przez `log` (dopisane na próbę w generatorze palet z ćwiczenia 4):

```console
$ dart run build_runner build
  0s paleta_gen:paleta on 1 input; lib/ciemna.paleta
W paleta_gen:paleta on lib/ciemna.paleta:
  ostrzeżenie testowe
E paleta_gen:paleta on lib/ciemna.paleta:
  błąd testowy
  0s paleta_gen:paleta on 1 input: 1 output
  Failed to build with build_runner/aot in 18s; wrote 1 output.
$ echo $?
1
```

Błąd w danych wejściowych najczytelniej zgłosić wyjątkiem z pozycją `plik:linia`. Dopisujemy do `rysowanie.opcodes` linię `MOVE_TO2 0x01 4` (kod już zajęty):

```console
$ dart run build_runner build
  0s opkody_gen:opkody on 1 input; lib/rysowanie.opcodes
E opkody_gen:opkody on lib/rysowanie.opcodes:
  FormatException: lib/rysowanie.opcodes:8: kod 0x1 zajęty przez MOVE_TO
  0s opkody_gen:opkody on 1 input: 1 no-op
  Failed to build with build_runner/aot in 0s; wrote 0 outputs.
$ echo $?
1
$ ls lib
dekoder.dart
rysowanie.opcodes
```

> **Pułapka:** po nieudanym kroku `build_runner` **usuwa** wcześniejszy wynik (`rysowanie.opcodes.dart` zniknął). Nagle masz dziesiątki błędów kompilacji w kodzie, który go importuje. Pierwszy błąd do przeczytania to zawsze ten z logu `build_runner`, nie z analizatora.

Wyjątek z innym `FormatException` (np. `int.parse` na `0xZZ`) da komunikat bez numeru linii — dlatego parser sam łapie problemy i buduje komunikat. To samo dotyczy generatorów z adnotacjami, gdzie `source_gen` daje gotowy mechanizm wskazywania miejsca w kodzie ([2.3](03-source-gen-adnotacje.md)).

---

## 10. Eksperyment: `librarySourceSink` i `adds_to_library`

`build` 5.0.0 i `build_runner` 2.17 wprowadziły nowy, **eksperymentalny** mechanizm dla builderów, które dopisują kod do istniejącej biblioteki Darta. Zamiast deklarować własny plik `part`, builder dostaje `LibrarySourceSink` i dodaje do niego fragmenty; `build_runner` zbiera wkłady wszystkich takich builderów w **jeden** wspólny plik części na bibliotekę i sam dopisuje brakującą dyrektywę `part`.

```yaml
# Plik: sink_gen/build.yaml
builders:
  liczniki:
    import: "package:sink_gen/builder.dart"
    builder_factories: ["licznikiBuilder"]
    build_extensions: {".dart": []}
    auto_apply: dependents
    build_to: source
    adds_to_library: true
```

```dart
// Plik: sink_gen/lib/builder.dart
import 'package:build/build.dart';

Builder licznikiBuilder(BuilderOptions options) => LicznikiBuilder();

/// Dopisuje do każdej biblioteki z klasami stałą z ich liczbą.
class LicznikiBuilder implements Builder {
  @override
  Map<String, List<String>> get buildExtensions => const {'.dart': []};

  @override
  Future<void> build(BuildStep buildStep) async {
    final sink = await buildStep.librarySourceSink;
    if (sink == null) return; // plik `part of`, nie biblioteka
    final biblioteka = await buildStep.inputLibrary;
    final ile = biblioteka.classes.length;
    if (ile == 0) return;
    sink.add('const int liczbaKlas = $ile;');
  }
}
```

Zauważ pustą listę wyjść (`{'.dart': []}`) — od `build_runner` 2.15.1 builder bez zadeklarowanych wyjść jest dozwolony. `buildStep.inputLibrary` daje rozwiązany element biblioteki z analizatora (to temat modułu [2.4](04-analyzer-elementy.md)).

Pierwszy build w pakiecie z plikiem `lib/figury.dart` (dwie klasy, bez żadnej dyrektywy `part`):

```console
$ dart run build_runner build
  0s sink_gen:liczniki on 1 input: 1 no-op
E Added missing `part` directives for generated code:

  lib/figury.dart: part '_br_/figury.part.dart';
  Failed to build with build_runner/aot in 0s; wrote 1 output.

Starting build #2.

  0s sink_gen:liczniki on 1 input; lib/figury.dart
  0s sink_gen:liczniki on 1 input: 1 no-op
  Built with build_runner/aot in 0s; wrote 1 output.
$ echo $?
0
$ cat lib/figury.dart
part '_br_/figury.part.dart';

class Kolo {}

class Kwadrat {}
$ cat lib/_br_/figury.part.dart
// dart format off
part of '../figury.dart';

// === sink_gen:liczniki contribution.
const int liczbaKlas = 2;
```

`build_runner` **zmodyfikował plik źródłowy** (dopisał `part`) i sam uruchomił drugi build. Wspólny plik ma stałą nazwę `_br_/<biblioteka>.part.dart`, a gdyby żaden builder niczego nie dopisał, `build_runner` usunąłby dyrektywę. Z `--only-check` zamiast zmieniać pliki tylko raportuje.

Stan na `build` 5.0.0: mechanizm jest opisany jako eksperymentalny („may change following feedback”), `source_gen` 4.3.1 go jeszcze nie używa (`SharedPartBuilder` działa po staremu), a `LibrarySourceSink.addImport` wymaga eksperymentu języka `enhanced-parts` (części z własnymi importami), którego nie ma w stabilnym Darcie 3.14 bez flagi. Do własnych projektów: warto obserwować, na produkcję — jeszcze nie.

## Ściągawka

| Element | W Dart (`package:build` 5.0.0) | Na co uważać |
|---------|-------------------------------|--------------|
| builder | `class X implements Builder` z `build(BuildStep)` i `buildExtensions` | `buildExtensions` musi zgadzać się z `build_extensions` w `build.yaml` |
| wejście | `buildStep.inputId` + `readAsString` / `readAsBytes` | jeden przebieg `build` = jedno **główne wejście** |
| wyjście | `writeAsString(id, ...)` | wolno zapisać **tylko** zadeklarowane wyjścia (`allowedOutputs`) |
| inne pliki | `buildStep.readAsString(innyId)`, `findAssets(Glob)` | `dart:io` omija śledzenie zależności — brak przebudowy |
| konfiguracja | fabryka `Builder f(BuilderOptions o)`, `o.config` | opcje z `defaults`, z `targets:` użytkownika i z `--define` |
| logowanie | `log` z `package:build` | `info` widać dopiero z `-v`; `severe` oblewa build |
| błąd | zwykły wyjątek z `build` | wyjście z poprzedniego buildu zostaje **usunięte** |
| zapis do drzewa | `build_to: source` | `cache` trafia do `.dart_tool/build/generated` i `dart run` go nie widzi |
| eksperyment | `BuildStep.librarySourceSink` + `adds_to_library: true` | nowość `build` 5.0.0; API może się zmienić |

---

## Podsumowanie

1. Builder to klasa z `buildExtensions` i `build(BuildStep)`. Wyjścia deklaruje się **z góry**; zapis czegokolwiek spoza `allowedOutputs` kończy się `UnexpectedOutputException`.
2. Generator to osobny pakiet zależny tylko od `package:build`; użytkownik dodaje go jako `dev_dependency` obok `build_runner`. Przy `auto_apply: dependents` nic więcej nie trzeba.
3. `build.yaml` generatora (`builders:`) i klasa muszą deklarować **te same** rozszerzenia. Opcje przychodzą w `BuilderOptions.config` — z `defaults`, z `targets:` użytkownika i z `--define`; nie są typowane, waliduj je.
4. `build_to: source` pisze obok wejścia i działa tylko w pakiecie głównym; `cache` pisze do `.dart_tool/build/generated`, czego nie widzi `dart run`.
5. Każde wejście czytaj przez `BuildStep` (`readAsString`, `findAssets`). `dart:io` omija graf zależności i daje nieaktualne wyniki.
6. Klucze `buildExtensions`: sufiks, `{{grupa}}`, `^` i syntetyczne `$lib$`/`$package$` dla builderów agregujących. Biorąc wyjście z `buildStep.allowedOutputs`, nie pomylisz ścieżki.
7. Błędy danych zgłaszaj wyjątkiem z pozycją. Nieudany krok usuwa stary wynik; `log.severe` oblewa build, ale zapisuje wynik; `log.info` widać tylko z `-v`.
8. `librarySourceSink` + `adds_to_library` to nowy, eksperymentalny sposób na wspólny plik części; na razie do eksperymentów.

---

## Ćwiczenia

### Ćwiczenie 1: Jakie wyjścia? (Przewidź wynik)

Trzy buildery mają takie `buildExtensions`:

```dart nocheck
final sufiks = B({'.opcodes': ['.opcodes.dart', '.opcodes.json']});
final przechwyt = B({'lib/opcodes/{{}}.opcodes': ['lib/src/gen/{{}}.dart']});
final pelny = B({'^lib/{{}}.opcodes': ['lib/gen/{{}}.dart']});
```

Jakie wyjścia (`expectedOutputs`) zadeklaruje każdy z nich dla wejść: `lib/a.opcodes`, `lib/opcodes/x/c.opcodes`, `test/opcodes/d.opcodes`, `lib/e.opcodes.txt`?

<details><summary>Odpowiedź</summary>

Program, który to sprawdza (w pakiecie zależnym od `build`):

```dart
import 'package:build/build.dart';

class B implements Builder {
  @override
  final Map<String, List<String>> buildExtensions;
  B(this.buildExtensions);
  @override
  Future<void> build(BuildStep buildStep) async {}
}

void main() {
  final sufiks = B({'.opcodes': ['.opcodes.dart', '.opcodes.json']});
  final przechwyt = B({
    'lib/opcodes/{{}}.opcodes': ['lib/src/gen/{{}}.dart'],
  });
  final pelny = B({
    '^lib/{{}}.opcodes': ['lib/gen/{{}}.dart'],
  });
  for (final sciezka in [
    'lib/a.opcodes',
    'lib/opcodes/b.opcodes',
    'lib/opcodes/x/c.opcodes',
    'test/opcodes/d.opcodes',
    'lib/e.opcodes.txt',
  ]) {
    final id = AssetId('p', sciezka);
    print('$sciezka');
    print('  sufiks:    ${expectedOutputs(sufiks, id).map((o) => o.path).toList()}');
    print('  przechwyt: ${expectedOutputs(przechwyt, id).map((o) => o.path).toList()}');
    print('  pelny:     ${expectedOutputs(pelny, id).map((o) => o.path).toList()}');
  }
}
// Oczekiwane wyjście:
// lib/a.opcodes
//   sufiks:    [lib/a.opcodes.dart, lib/a.opcodes.json]
//   przechwyt: []
//   pelny:     [lib/gen/a.dart]
// lib/opcodes/b.opcodes
//   sufiks:    [lib/opcodes/b.opcodes.dart, lib/opcodes/b.opcodes.json]
//   przechwyt: [lib/src/gen/b.dart]
//   pelny:     [lib/gen/opcodes/b.dart]
// lib/opcodes/x/c.opcodes
//   sufiks:    [lib/opcodes/x/c.opcodes.dart, lib/opcodes/x/c.opcodes.json]
//   przechwyt: [lib/src/gen/x/c.dart]
//   pelny:     [lib/gen/opcodes/x/c.dart]
// test/opcodes/d.opcodes
//   sufiks:    [test/opcodes/d.opcodes.dart, test/opcodes/d.opcodes.json]
//   przechwyt: []
//   pelny:     []
// lib/e.opcodes.txt
//   sufiks:    []
//   przechwyt: []
//   pelny:     []
```

Wnioski: sufiks pasuje w każdym katalogu (także `test/`), ale `lib/e.opcodes.txt` już nie, bo ścieżka nie *kończy się* na `.opcodes`. Grupa `{{}}` łapie `.+`, więc także podkatalogi (`x/c`) — wyjście odtwarza strukturę katalogów. `^` przypina dopasowanie do początku ścieżki, więc `test/...` odpada.

</details>

### Ćwiczenie 2: Zła ścieżka wyjścia (Znajdź błąd)

Ktoś „uprościł” builder z sekcji 3:

```dart nocheck
final wyjscie = wejscie.changeExtension('.dart');
await buildStep.writeAsString(wyjscie, generuj(instrukcje, wejscie));
```

Build kończy się błędem. Jakim i dlaczego? Jak napisać to tak, żeby błąd był niemożliwy?

<details><summary>Odpowiedź</summary>

```console
$ dart run build_runner build
  0s opkody_gen:opkody on 1 input; lib/rysowanie.opcodes
E opkody_gen:opkody on lib/rysowanie.opcodes:
  UnexpectedOutputException: maszyna|lib/rysowanie.dart
  Expected only: {maszyna|lib/rysowanie.opcodes.dart}
  0s opkody_gen:opkody on 1 input: 1 no-op
  ...
  Failed to build with build_runner/aot in 36s; wrote 1 output.
```

`changeExtension` podmienia ostatnie rozszerzenie: `rysowanie.opcodes` → `rysowanie.dart`. Deklaracja `{'.opcodes': ['.opcodes.dart']}` *dokleja* `.dart`, więc dozwolone jest tylko `rysowanie.opcodes.dart`. `build_runner` odrzuca każdy zapis spoza zadeklarowanych wyjść.

Najpewniej nie wyliczać ścieżki w ogóle:

```dart nocheck
final wyjscie = buildStep.allowedOutputs.single;
```

Wtedy deklaracja jest jedynym źródłem prawdy, a zmiana `buildExtensions` (np. na grupę przechwytującą) nie wymaga zmian w `build`.

</details>

### Ćwiczenie 3: Nagłówek licencji (Przepisz idiomatycznie)

Fragment buildera dokleja do każdego wyniku treść pliku z licencją:

```dart nocheck
import 'dart:io';
// ...
  @override
  Future<void> build(BuildStep buildStep) async {
    final wejscie = buildStep.inputId;
    final tekst = await buildStep.readAsString(wejscie);
    final instrukcje = parsuj(tekst, wejscie.path);
    final wyjscie = buildStep.allowedOutputs.single;
    final naglowek = File('lib/naglowek.txt').readAsStringSync();
    await buildStep.writeAsString(
      wyjscie,
      '// $naglowek\n${generuj(instrukcje, wejscie)}',
    );
  }
```

Działa — dopóki ktoś nie zmieni `naglowek.txt`. Przepisz tak, żeby zmiana nagłówka przebudowywała wyniki, i usuń przy okazji zbędny pusty wiersz po nagłówku.

<details><summary>Rozwiązanie referencyjne</summary>

```dart nocheck
  @override
  Future<void> build(BuildStep buildStep) async {
    final wejscie = buildStep.inputId;
    final tekst = await buildStep.readAsString(wejscie);
    final instrukcje = parsuj(tekst, wejscie.path);
    final wyjscie = buildStep.allowedOutputs.single;
    final naglowek = await buildStep.readAsString(
      AssetId(wejscie.package, 'lib/naglowek.txt'),
    );
    await buildStep.writeAsString(
      wyjscie,
      '// ${naglowek.trim()}\n${generuj(instrukcje, wejscie)}',
    );
  }
```

Zweryfikowane w sekcji 7: po zmianie `naglowek.txt` build raportuje `2 output` zamiast `2 skipped`. `readAsString` z pliku samego pakietu działa także wtedy, gdy plik jest w innym pakiecie — wystarczy inna nazwa pakietu w `AssetId`. `File(...)` z kolei zależy od katalogu roboczego procesu, który nie musi być katalogiem pakietu.

</details>

### Ćwiczenie 4: Generator palet (Zadanie)

Napisz pakiet `paleta_gen` z builderem dla plików `*.paleta`:

```text
# Plik: paleta_app/lib/ciemna.paleta
# nazwa     kolor RGB
tlo         #1E1E2E
akcent      #F38BA8
tekst       #CDD6F4
```

Wynik `ciemna.paleta.dart` ma zawierać klasę `PaletaCiemna` (nazwa z nazwy pliku) ze stałymi `int` w formacie ARGB (pełna nieprzezroczystość) i mapą `wszystkie`. Błędna linia albo powtórzona nazwa → wyjątek z `plik:linia`.

<details><summary>Rozwiązanie referencyjne</summary>

```yaml
# Plik: paleta_gen/pubspec.yaml
name: paleta_gen
publish_to: none
environment:
  sdk: ^3.14.0
dependencies:
  build: ^5.0.0
```

```yaml
# Plik: paleta_gen/build.yaml
builders:
  paleta:
    import: "package:paleta_gen/paleta_gen.dart"
    builder_factories: ["paletaBuilder"]
    build_extensions: {".paleta": [".paleta.dart"]}
    auto_apply: dependents
    build_to: source
```

```dart
// Plik: paleta_gen/lib/paleta_gen.dart
import 'package:build/build.dart';

Builder paletaBuilder(BuilderOptions options) => PaletaBuilder();

class PaletaBuilder implements Builder {
  @override
  Map<String, List<String>> get buildExtensions => const {
    '.paleta': ['.paleta.dart'],
  };

  static final _linia = RegExp(r'^([a-z][a-zA-Z0-9]*)\s+#([0-9a-fA-F]{6})$');

  @override
  Future<void> build(BuildStep buildStep) async {
    final id = buildStep.inputId;
    final kolory = <String, int>{};
    final linie = (await buildStep.readAsString(id)).split('\n');
    for (var i = 0; i < linie.length; i++) {
      final linia = linie[i].trim();
      if (linia.isEmpty || linia.startsWith('#')) continue;
      final m = _linia.firstMatch(linia);
      if (m == null) {
        throw FormatException('${id.path}:${i + 1}: niepoprawna linia "$linia"');
      }
      if (kolory.containsKey(m[1])) {
        throw FormatException('${id.path}:${i + 1}: powtórzona nazwa ${m[1]}');
      }
      kolory[m[1]!] = 0xFF000000 | int.parse(m[2]!, radix: 16);
    }

    // lib/ciemna.paleta -> PaletaCiemna
    final plik = id.pathSegments.last.split('.').first;
    final klasa = 'Paleta${plik[0].toUpperCase()}${plik.substring(1)}';
    String hex(int v) => '0x${v.toRadixString(16).toUpperCase()}';

    final b = StringBuffer()
      ..writeln('// GENERATED CODE - DO NOT MODIFY BY HAND')
      ..writeln()
      ..writeln('abstract final class $klasa {');
    kolory.forEach((nazwa, argb) {
      b.writeln('  static const int $nazwa = ${hex(argb)};');
    });
    b
      ..writeln()
      ..writeln('  static const Map<String, int> wszystkie = {');
    for (final nazwa in kolory.keys) {
      b.writeln("    '$nazwa': $nazwa,");
    }
    b
      ..writeln('  };')
      ..writeln('}');
    await buildStep.writeAsString(id.addExtension('.dart'), b.toString());
  }
}
```

Pakiet użytkownika (`paleta_app`) ma `build_runner` i `paleta_gen` (przez `path:`) w `dev_dependencies`. Wynik:

```dart
// Plik: paleta_app/lib/ciemna.paleta.dart
// GENERATED CODE - DO NOT MODIFY BY HAND

abstract final class PaletaCiemna {
  static const int tlo = 0xFF1E1E2E;
  static const int akcent = 0xFFF38BA8;
  static const int tekst = 0xFFCDD6F4;

  static const Map<String, int> wszystkie = {
    'tlo': tlo,
    'akcent': akcent,
    'tekst': tekst,
  };
}
```

```dart
// Plik: paleta_app/bin/main.dart
import 'package:paleta_app/ciemna.paleta.dart';

void main() {
  print(PaletaCiemna.akcent.toRadixString(16));
  print(PaletaCiemna.wszystkie.keys.toList());
}
// Oczekiwane wyjście:
// fff38ba8
// [tlo, akcent, tekst]
```

`abstract final class` z samymi stałymi statycznymi to idiomatyczna „przestrzeń nazw” — nie da się jej utworzyć ani rozszerzyć. Stałe `int` są `const`, więc kompilator AOT wstawia je bezpośrednio w miejsce użycia.

</details>

---

**Następny moduł:** [2.3 source_gen i adnotacje](03-source-gen-adnotacje.md)
**Poprzedni moduł:** [2.1 Najprostszy generator: skrypt w tool/](01-skrypt-generujacy.md)
