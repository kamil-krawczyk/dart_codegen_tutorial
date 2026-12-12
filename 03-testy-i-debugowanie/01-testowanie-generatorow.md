---
id: "3.1"
title: "Testowanie generatorów"
difficulty: "advanced"
section: "03-testy-i-debugowanie"
prerequisites:
  - "source_gen i adnotacje"
  - "package:analyzer w generatorze"
  - "Testowanie z package:test"
---

# 3.1 Testowanie generatorów

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [source_gen i adnotacje](../02-wlasne-generatory/03-source-gen-adnotacje.md), [package:analyzer w generatorze](../02-wlasne-generatory/04-analyzer-elementy.md), [Testowanie z package:test](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/11-testing/01-testing.md)
- **Cele nauki:**
  1. Uruchamiać builder w pamięci przez `testBuilder`/`testBuilders` z `build_test` i sprawdzać wyjście dokładnie albo fragmentami (`decodedMatches`).
  2. Testować ścieżki błędów: `InvalidGenerationSource`, `succeeded`, `errors`, logi.
  3. Testować logikę na elementach analizatora bez uruchamiania buildera (`resolveSource`, `resolveSources`).
  4. Sprawdzać, że wygenerowany kod **kompiluje się** — przez analizator w pamięci, testy golden i test w pakiecie użytkownika.

---

Generator to program, który pisze program. Błąd w nim wychodzi dopiero wtedy, gdy ktoś skompiluje wygenerowany plik — często w innym pakiecie i po kilku dniach. Dlatego testy generatora sprawdzają trzy poziomy: **logikę** (czy dobrze czyta elementy), **tekst** (czy pisze to, co trzeba) i **kompilowalność** (czy ten tekst jest poprawnym Dartem w kontekście biblioteki użytkownika).

Wersje użyte w module: `build_test: ^3.5.23`, `build: ^5.0.0`, `source_gen: ^4.3.1`, `analyzer: ^14.7.0`, `test: ^1.25.0`, Dart SDK 3.14.2.

---

## 1. Testowany generator

Generator wizytatorów z modułu [2.3](../02-wlasne-generatory/03-source-gen-adnotacje.md): adnotacja `@GenerujWizytatora()` na zapieczętowanej klasie bazowej węzłów AST daje interfejs `<Baza>Wizytator<R>` z metodą na każdy konkretny węzeł oraz rozszerzenie `<Baza>Akceptuj` z metodą `akceptuj`, która rozdziela wywołanie `switch`em. Układ pakietów:

```
wizytator_annotation/   # klasa GenerujWizytatora (zwykła zależność aplikacji)
wizytator_gen/          # generator (dev_dependency aplikacji)
  lib/builder.dart      # wizytatorBuilder → SharedPartBuilder(..., 'wizytator')
  lib/src/generator.dart
  lib/src/hierarchia.dart
  test/
app/                    # użytkownik: lib/wyrazenie.dart + wygenerowany wyrazenie.g.dart
```

Zależności testowe generatora:

```yaml
# Plik: wizytator_gen/pubspec.yaml
name: wizytator_gen
publish_to: none
environment:
  sdk: ^3.14.0
dependencies:
  analyzer: ^14.7.0
  build: ^5.0.0
  source_gen: ^4.3.1
  wizytator_annotation:
    path: ../wizytator_annotation
dev_dependencies:
  build_test: ^3.5.23
  logging: ^1.3.0
  test: ^1.25.0
```

Logikę wyszukiwania węzłów wydzieliłem do osobnej funkcji — dzięki temu da się ją testować bez buildera (sekcja 5):

```dart nocheck
// Plik: wizytator_gen/lib/src/hierarchia.dart
import 'package:analyzer/dart/element/element.dart';
import 'package:source_gen/source_gen.dart';

/// Konkretne klasy, które `switch` w `akceptuj` musi obsłużyć.
///
/// Pośrednie klasy `sealed` pomija (pokrywają je ich liście), a abstrakcyjną
/// klasę, która nie jest `sealed`, odrzuca: `switch` nie byłby wyczerpujący.
List<ClassElement> liscieHierarchii(ClassElement baza) {
  final liscie = <ClassElement>[];
  for (final c in baza.library.classes) {
    if (c == baza || !c.allSupertypes.any((t) => t.element == baza)) continue;
    if (c.isSealed) continue;
    if (c.isAbstract) {
      throw InvalidGenerationSource(
        'Klasa ${c.name} jest abstrakcyjna, ale nie sealed — '
        'oznacz ją jako sealed albo usuń abstract.',
        element: c,
      );
    }
    liscie.add(c);
  }
  return liscie;
}
```

```dart nocheck
// Plik: wizytator_gen/lib/src/generator.dart
import 'package:analyzer/dart/element/element.dart';
import 'package:build/build.dart';
import 'package:source_gen/source_gen.dart';
import 'package:wizytator_annotation/wizytator_annotation.dart';

import 'hierarchia.dart';

class WizytatorGenerator extends GeneratorForAnnotation<GenerujWizytatora> {
  WizytatorGenerator() : super(inPackage: 'wizytator_annotation');

  @override
  String generateForAnnotatedElement(
    Element element,
    ConstantReader annotation,
    BuildStep buildStep,
  ) {
    if (element is! ClassElement || !element.isSealed) {
      throw InvalidGenerationSource(
        '@GenerujWizytatora wymaga klasy sealed.',
        element: element,
      );
    }
    final przedrostek = annotation.read('przedrostek').stringValue;
    final baza = element.name!;
    final podklasy = [for (final c in liscieHierarchii(element)) c.name!];
    log.fine('$baza: ${podklasy.length} węzłów');
    final b = StringBuffer()
      ..writeln('abstract interface class ${baza}Wizytator<R> {');
    for (final p in podklasy) {
      b.writeln('  R $przedrostek$p($p wezel);');
    }
    b
      ..writeln('}')
      ..writeln()
      ..writeln('extension ${baza}Akceptuj on $baza {')
      ..writeln('  R akceptuj<R>(${baza}Wizytator<R> w) => switch (this) {');
    for (final p in podklasy) {
      b.writeln('    final $p x => w.$przedrostek$p(x),');
    }
    b..writeln('  };')..writeln('}');
    return b.toString();
  }
}
```

> **Pułapka:** `InvalidGenerationSource` ma parametr `todo`, ale `source_gen` 4.3.1 **nigdy go nie wypisuje** — `toString()` składa się z `message` i fragmentu kodu z pozycją. Wskazówkę naprawy wpisz do samego komunikatu, jak wyżej.

Wszystkie testy dzielą źródło adnotacji. Test nie czyta pakietu `wizytator_annotation` z dysku — podajemy go jako zasób w pamięci:

```dart nocheck
// Plik: wizytator_gen/test/wspolne.dart
/// Źródło pakietu z adnotacją — test nie czyta go z dysku.
const zrodloAdnotacji = {
  'wizytator_annotation|lib/wizytator_annotation.dart': '''
class GenerujWizytatora {
  final String przedrostek;
  const GenerujWizytatora({this.przedrostek = 'odwiedz'});
}
''',
};

const naglowek = '''
import 'package:wizytator_annotation/wizytator_annotation.dart';
part 'figura.g.dart';
''';
```

Działa to dlatego, że `GeneratorForAnnotation` rozpoznaje adnotację przez `TypeChecker.typeNamed(T, inPackage: ...)` — po **nazwie typu i pakiecie**, a nie po tożsamości klasy w pamięci (od `source_gen` 4.0 bez `dart:mirrors`). Wystarczy więc, że w teście istnieje klasa `GenerujWizytatora` w bibliotece pakietu `wizytator_annotation`.

---

## 2. `testBuilder`: builder w pamięci

Sygnatura w `build_test` 3.5.23 (skrócona):

```dart nocheck
Future<TestBuilderResult> testBuilder(
  Builder builder,
  Map<String, Object> sourceAssets, {   // 'pakiet|ścieżka' → String albo List<int>
  Set<String>? generateFor,             // które zasoby są wejściami
  bool Function(String assetId)? isInput,
  String? rootPackage,
  Map<String, Object>? outputs,         // String | List<int> | Matcher
  void Function(LogRecord log)? onLog,
  PackageConfig? packageConfig,
  Resolvers? resolvers,
  TestReaderWriter? readerWriter,
  bool verbose = false,
  bool flattenOutput = false,
});
```

`testBuilder` buduje w pamięci prawdziwy graf `build_runner` (ten sam kod co przy `dart run build_runner build`), tylko z systemem plików `TestReaderWriter` zamiast dysku. Builder uruchamia się w procesie testu w trybie JIT — w logu zobaczysz `build_runner/jit`.

### Dokładne wyjście

```dart nocheck
// Plik: wizytator_gen/test/wizytator_test.dart (pierwszy test)
import 'package:build/build.dart';
import 'package:build_test/build_test.dart';
import 'package:test/test.dart';
import 'package:wizytator_gen/builder.dart';

import 'wspolne.dart';

void main() {
  final builder = wizytatorBuilder(BuilderOptions.empty);

  test('dokładne wyjście dla dwóch węzłów', () async {
    await testBuilder(
      builder,
      {
        ...zrodloAdnotacji,
        'app|lib/figura.dart':
            '''
$naglowek
@GenerujWizytatora(przedrostek: 'na')
sealed class Figura {}
class Kolo extends Figura {}
class Kwadrat extends Figura {}
''',
      },
      rootPackage: 'app',
      generateFor: {'app|lib/figura.dart'},
      outputs: {
        'app|lib/figura.wizytator.g.part': '''
// **************************************************************************
// WizytatorGenerator
// **************************************************************************

abstract interface class FiguraWizytator<R> {
  R naKolo(Kolo wezel);
  R naKwadrat(Kwadrat wezel);
}

extension FiguraAkceptuj on Figura {
  R akceptuj<R>(FiguraWizytator<R> w) => switch (this) {
    final Kolo x => w.naKolo(x),
    final Kwadrat x => w.naKwadrat(x),
  };
}
''',
      },
    );
  });
  // ... drugi test niżej
}
```

Trzy rzeczy w tym teście nie są oczywiste:

1. **Klucz wyjścia to logiczny `AssetId`**, czyli `app|lib/figura.wizytator.g.part`, choć builder z `build_to: cache` naprawdę pisze do `.dart_tool/build/generated/app/lib/...`. `checkOutputs` sam tłumaczy jedno na drugie.
2. **Plik `.g.part` nie ma nagłówka ani `part of`.** To surowy fragment od `SharedPartBuilder` (plus baner z nazwą generatora, który dopisuje `source_gen`). Nagłówek `// GENERATED CODE` i `part of` dokłada dopiero `combining_builder` (sekcja 6).
3. **`outputs` sprawdza zbiór wyjść w obie strony.** Jeśli builder zapisze plik, którego nie ma w mapie, test padnie z `Unexpected outputs found`.

### Fragmenty: `decodedMatches`

Porównanie całego tekstu jest kruche — zmiana banera albo formatowania psuje każdy test. Do sprawdzania „czy jest tam to, czego szukam” służy `decodedMatches`, który dekoduje bajty z UTF-8 i przekazuje napis do zwykłego matchera:

```dart nocheck
// Plik: wizytator_gen/test/wizytator_test.dart (drugi test)
  test('fragmenty wyjścia: decodedMatches', () async {
    final wynik = await testBuilder(
      builder,
      {
        ...zrodloAdnotacji,
        'app|lib/figura.dart':
            '''
$naglowek
@GenerujWizytatora()
sealed class Figura {}
sealed class Wielokat extends Figura {}
class Kolo extends Figura {}
class Kwadrat extends Wielokat {}
''',
      },
      rootPackage: 'app',
      generateFor: {'app|lib/figura.dart'},
      outputs: {
        'app|lib/figura.wizytator.g.part': decodedMatches(
          allOf(
            contains('R odwiedzKwadrat(Kwadrat wezel);'),
            isNot(contains('Wielokat wezel')),
          ),
        ),
      },
    );
    print('succeeded: ${wynik.succeeded}');
    print('outputs: ${wynik.outputs}');
    print('pliki: ${wynik.readerWriter.testing.assets.toList()}');
  });
```

```console
$ dart test test/wizytator_test.dart
+0: dokładne wyjście dla dwóch węzłów
+1: fragmenty wyjścia: decodedMatches
succeeded: true
outputs: [app|lib/figura.wizytator.g.part]
pliki: [wizytator_annotation|lib/wizytator_annotation.dart, app|lib/figura.dart, app|.dart_tool/build/generated/app/lib/figura.wizytator.g.part, app|.dart_tool/build/asset_graph.json]
+2: All tests passed!
```

`TestBuilderResult` ma trzy pola, z których korzystasz na co dzień: `succeeded`, `outputs` (zapisane `AssetId`) i `errors` (komunikaty błędów). Pole `buildResult` jest przestarzałe. `readerWriter.testing` daje dostęp do wirtualnego systemu plików: `assets`, `readString`, `exists`, a nawet `inputsTracked` — listę zasobów, które builder przeczytał (przydaje się przy testach inkrementalności).

> **Pułapka:** bez `rootPackage` korzeniem builda zostaje **pierwszy pakiet z mapy** `sourceAssets`. Gdy na początku stoi `...zrodloAdnotacji`, korzeniem jest `wizytator_annotation`, a wyjście ląduje pod `wizytator_annotation|.dart_tool/build/generated/app/lib/figura.wizytator.g.part`. Test z `outputs` nadal przejdzie, ale `readString(AssetId('app', '.dart_tool/...'))` rzuci wyjątek. Podawaj `rootPackage` jawnie.

`generateFor` ogranicza wejścia. Bez niego builder uruchomi się także na `wizytator_annotation.dart` — tutaj nieszkodliwie, bo nie ma tam adnotacji, ale przy builderach na `.yaml` czy `.json` łatwo o nieoczekiwane wyjścia.

---

## 3. Testowanie błędów

Generator, który dla złego wejścia rzuca czytelny błąd z pozycją, jest wart tyle samo co generator, który dobrze generuje. `InvalidGenerationSource` rzucony z `generateForAnnotatedElement` nie wylatuje z `testBuilder` jako wyjątek — `build_runner` łapie go, loguje na poziomie `SEVERE` i oznacza krok jako nieudany:

```dart nocheck
// Plik: wizytator_gen/test/bledy_test.dart
import 'package:build/build.dart';
import 'package:build_test/build_test.dart';
import 'package:logging/logging.dart';
import 'package:test/test.dart';
import 'package:wizytator_gen/builder.dart';

import 'wspolne.dart';

void main() {
  test('klasa bez sealed: build kończy się błędem', () async {
    final logi = <LogRecord>[];
    final wynik = await testBuilder(
      wizytatorBuilder(BuilderOptions.empty),
      {
        ...zrodloAdnotacji,
        'app|lib/figura.dart':
            '''
$naglowek
@GenerujWizytatora()
abstract class Figura {}
''',
      },
      rootPackage: 'app',
      generateFor: {'app|lib/figura.dart'},
      onLog: logi.add,
    );

    expect(wynik.succeeded, isFalse);
    expect(wynik.outputs, isEmpty);
    expect(wynik.errors.single, contains('wymaga klasy sealed'));
    print(wynik.errors.single);
    print('---');
    for (final r in logi.where((r) => r.level >= Level.WARNING)) {
      print('${r.level}: ${r.message.split('\n').first}');
    }
  });
}
```

```console
$ dart test test/bledy_test.dart
+0: klasa bez sealed: build kończy się błędem
@GenerujWizytatora wymaga klasy sealed.
package:app/figura.dart:5:16
  ╷
5 │ abstract class Figura {}
  │                ^^^^^^
  ╵
---
SEVERE: Generating .wizytator.g.part: WizytatorGenerator on lib/figura.dart:
+1: All tests passed!
```

Dlaczego tak, a nie `expect(() => ..., throwsA(...))`:

- `errors` zawiera dokładnie ten tekst, który zobaczy użytkownik w terminalu — z pozycją `plik:linia:kolumna` i podkreśleniem. Testujesz więc **komunikat dla człowieka**, a nie wewnętrzny wyjątek.
- Linia 5: Dart pomija znak nowej linii tuż po otwierającym `'''`, więc zasób zaczyna się od importu (1), `part` (2), pustej linii (3) i adnotacji (4). Pozycja liczy się od początku zasobu w pamięci.
- `onLog` zbiera wszystkie rekordy, także `log.fine`/`log.info` z generatora. Domyślnie (`onLog` = `null`) `build_test` wypisuje logi tylko przy porażce testu (`printOnFailure`).

> **Pułapka:** sama obecność logu `SEVERE` oznacza porażkę builda, nawet jeśli generator nie rzucił wyjątku i zwrócił poprawny kod. Szczegóły i konsekwencje — w module [3.2](02-debugowanie-wydajnosc.md).

---

## 4. `resolveSource`: logika bez buildera

Najwięcej błędów kryje się w odczycie modelu elementów: dziedziczenie, typy generyczne, nullowalność, adnotacje na polach. Uruchamianie całego buildera i parsowanie tekstu wyjścia, żeby to sprawdzić, jest okrężną drogą. `resolveSource` daje `Resolver` dla źródła w pamięci, a dalej pracujesz na zwykłych elementach `package:analyzer` (moduł [2.4](../02-wlasne-generatory/04-analyzer-elementy.md)):

```dart nocheck
// Plik: wizytator_gen/test/hierarchia_test.dart
import 'package:analyzer/dart/element/element.dart';
import 'package:build/build.dart';
import 'package:build_test/build_test.dart';
import 'package:source_gen/source_gen.dart';
import 'package:test/test.dart';
import 'package:wizytator_gen/src/hierarchia.dart';

/// Rozwiązuje [zrodlo] i zwraca klasę o nazwie [nazwa].
Future<ClassElement> klasa(String zrodlo, String nazwa) =>
    resolveSource(zrodlo, (resolver) async {
      final lib = await resolver.libraryFor(
        AssetId('_resolve_source', 'lib/_resolve_source.dart'),
      );
      return lib.getClass(nazwa)!;
    });

void main() {
  test(
    'pomija pośrednie sealed, zwraca liście w kolejności deklaracji',
    () async {
      final baza = await klasa('''
sealed class Wezel {}
sealed class Wyrazenie extends Wezel {}
class Liczba extends Wyrazenie {}
class Instrukcja extends Wezel {}
class Suma extends Wyrazenie {}
class Obca {}
''', 'Wezel');
      final nazwy = liscieHierarchii(baza).map((c) => c.name).toList();
      print(nazwy);
      expect(nazwy, ['Liczba', 'Instrukcja', 'Suma']);
    },
  );

  test('abstrakcyjna klasa pośrednia bez sealed to błąd', () async {
    final baza = await klasa('''
sealed class Wezel {}
abstract class Lisc extends Wezel {}
''', 'Wezel');
    expect(
      () => liscieHierarchii(baza),
      throwsA(
        isA<InvalidGenerationSource>().having(
          (e) => e.message,
          'message',
          startsWith('Klasa Lisc jest abstrakcyjna'),
        ),
      ),
    );
  });
}
```

```console
$ dart test test/hierarchia_test.dart
+0: pomija pośrednie sealed, zwraca liście w kolejności deklaracji
[Liczba, Instrukcja, Suma]
+2: All tests passed!
```

- `resolveSource` umieszcza źródło pod `_resolve_source|lib/_resolve_source.dart` (można to zmienić parametrem `inputId`).
- `AssetId` **nie jest** eksportowany przez `build_test` — bez `import 'package:build/build.dart'` dostaniesz `Error: Method not found: 'AssetId'`.
- Elementy żyją tylko w czasie callbacku i chwilę po nim, dopóki trwa sesja analizy. Wynik (tu `ClassElement`) wolno zwrócić i użyć w teście, ale nie trzymaj go między testami.
- Gdy źródło importuje inne biblioteki, użyj `resolveSources({'pakiet|ścieżka': źródło, ...}, akcja, resolverFor: ...)`.

---

## 5. Czy wygenerowany kod się kompiluje?

Testy z sekcji 2 sprawdzają tekst. Nie powiedzą, że tekst jest poprawnym Dartem w kontekście biblioteki użytkownika. Najszybciej sprawdza to analizator w pamięci: generujemy pełny `figura.g.dart` (generator + `combining_builder`), wkładamy go obok źródła i prosimy o diagnostyki **całej biblioteki**.

```dart nocheck
// Plik: wizytator_gen/test/kompilacja_test.dart
import 'package:analyzer/dart/analysis/results.dart';
import 'package:build/build.dart';
import 'package:build_test/build_test.dart';
import 'package:source_gen/builder.dart';
import 'package:test/test.dart';
import 'package:wizytator_gen/builder.dart';

import 'wspolne.dart';

/// Uruchamia generator i combining_builder, zwraca treść figura.g.dart.
Future<String> wygeneruj(String zrodlo) async {
  final wynik = await testBuilders(
    [
      wizytatorBuilder(BuilderOptions.empty),
      combiningBuilder(BuilderOptions.empty),
    ],
    {...zrodloAdnotacji, 'app|lib/figura.dart': zrodlo},
    rootPackage: 'app',
    generateFor: {'app|lib/figura.dart'},
    flattenOutput: true, // wyjścia obok źródeł, nie w .dart_tool
  );
  expect(wynik.succeeded, isTrue, reason: wynik.errors.join('\n'));
  return wynik.readerWriter.testing.readString(
    AssetId('app', 'lib/figura.g.dart'),
  );
}

/// Analizuje bibliotekę razem z wygenerowanym partem; zwraca diagnostyki.
Future<List<String>> diagnostyki(String zrodlo, String wygenerowany) =>
    resolveSources(
      {
        ...zrodloAdnotacji,
        'app|lib/figura.dart': zrodlo,
        'app|lib/figura.g.dart': wygenerowany,
      },
      resolverFor: 'app|lib/figura.dart',
      (resolver) async {
        final lib = await resolver.libraryFor(
          AssetId('app', 'lib/figura.dart'),
        );
        final wynik = await lib.session.getResolvedLibraryByElement(lib);
        return [
          for (final unit in (wynik as ResolvedLibraryResult).units)
            for (final d in unit.diagnostics)
              '${d.diagnosticCode.lowerCaseName}: ${d.message}',
        ];
      },
    );

void main() {
  test('wygenerowany kod kompiluje się bez błędów', () async {
    const zrodlo =
        '''
$naglowek
@GenerujWizytatora()
sealed class Figura {}
sealed class Wielokat extends Figura {}
class Kolo extends Figura {}
class Kwadrat extends Wielokat {}
class Trojkat extends Wielokat {}
''';
    final kod = await wygeneruj(zrodlo);
    expect(kod, contains('R odwiedzTrojkat(Trojkat wezel);'));
    expect(await diagnostyki(zrodlo, kod), isEmpty);
  });
}
```

```console
$ dart test test/kompilacja_test.dart
+0: wygenerowany kod kompiluje się bez błędów
+1: All tests passed!
```

`testBuilders` przyjmuje listę builderów i uruchamia je w kolejności wynikającej z wejść i wyjść, jak prawdziwy `build_runner`. `combiningBuilder` z `package:source_gen/builder.dart` to ten sam builder, który `build.yaml` generatora włącza przez `applies_builders: ["source_gen|combining_builder"]`. Zbiera wszystkie `*.g.part` danej biblioteki w jeden `*.g.dart` z nagłówkiem i `part of`.

### Ten test znalazł prawdziwy błąd

Pierwsza wersja generatora (ze spike'a do modułu 2.3) szukała podklas tak:

```dart nocheck
final podklasy = [
  for (final c in element.library.classes)
    if (c.supertype?.element == element && !c.isAbstract) c.name!,
];
```

Testy tekstowe przechodziły — sprawdzały tylko płaskie hierarchie. Test kompilacji na hierarchii z pośrednią klasą `sealed class Wielokat extends Figura` — w pierwszej wersji, jeszcze bez `expect(kod, contains('R odwiedzTrojkat...'))` — zwrócił:

```console
$ dart test test/kompilacja_test.dart
+0 -1: wygenerowany kod kompiluje się bez błędów [E]
  Expected: empty
    Actual: [
              'non_exhaustive_switch_expression: The type \'Figura\' isn\'t exhaustively matched by the switch cases since it doesn\'t match the pattern \'Kwadrat()\'.'
            ]
...
```

(Z testem w obecnej postaci stara wersja generatora pada wcześniej, na `Expected: contains 'R odwiedzTrojkat(Trojkat wezel);'` — w wyjściu jest tylko `odwiedzKolo`.)

`c.supertype` to tylko **bezpośrednia** nadklasa. `Kwadrat extends Wielokat` nie trafił do listy, a `switch` w `akceptuj` przestał być wyczerpujący. Poprawka to `allSupertypes` i pomijanie pośrednich `sealed` — funkcja `liscieHierarchii` z sekcji 1. Taki błąd użytkownik zobaczyłby dopiero przy `dart analyze` własnego projektu, w pliku, którego „nie wolno edytować”.

> **Pułapka:** `lib.session.getErrors(ścieżka)` zwraca diagnostyki **jednego pliku**. Dla `figura.dart` wynik był pusty, choć błąd siedział w `figura.g.dart`. Zawsze zbieraj diagnostyki ze wszystkich `units` wyniku `getResolvedLibraryByElement`.

---

## 6. Testy golden

Gdy wejść jest dużo, trzymanie oczekiwanego wyjścia w napisach w kodzie testu robi się nieczytelne. Testy golden trzymają pary plików: wejście i zatwierdzone wyjście. Przy zmianie generatora diff golden pokazuje w recenzji kodu dokładnie, co zmieni się u użytkowników.

```
wizytator_gen/test/golden/
  punkt.zrodlo        # wejście (nie .dart — dart analyze by je analizował)
  punkt.golden        # zatwierdzone wyjście figura.g.dart
  wyrazenie.zrodlo
  wyrazenie.golden
```

```dart nocheck
// Plik: wizytator_gen/test/golden/wyrazenie.zrodlo
import 'package:wizytator_annotation/wizytator_annotation.dart';
part 'figura.g.dart';

@GenerujWizytatora(przedrostek: 'visit')
sealed class Wyrazenie {}
class Liczba extends Wyrazenie {}
sealed class Binarne extends Wyrazenie {}
class Suma extends Binarne {}
class Iloczyn extends Binarne {}
```

```dart nocheck
// Plik: wizytator_gen/test/golden_test.dart
import 'dart:io';

import 'package:build/build.dart';
import 'package:build_test/build_test.dart';
import 'package:source_gen/builder.dart';
import 'package:test/test.dart';
import 'package:wizytator_gen/builder.dart';

import 'wspolne.dart';

// AKTUALIZUJ_GOLDENY=1 dart test test/golden_test.dart
final aktualizuj = Platform.environment['AKTUALIZUJ_GOLDENY'] == '1';

void main() {
  final wejscia =
      Directory('test/golden')
          .listSync()
          .whereType<File>()
          .where((f) => f.path.endsWith('.zrodlo'))
          .toList()
        ..sort((a, b) => a.path.compareTo(b.path));

  for (final wejscie in wejscia) {
    final golden = File(wejscie.path.replaceFirst('.zrodlo', '.golden'));
    test(wejscie.uri.pathSegments.last, () async {
      final wynik = await testBuilders(
        [
          wizytatorBuilder(BuilderOptions.empty),
          combiningBuilder(BuilderOptions.empty),
        ],
        {...zrodloAdnotacji, 'app|lib/figura.dart': wejscie.readAsStringSync()},
        rootPackage: 'app',
        generateFor: {'app|lib/figura.dart'},
        flattenOutput: true,
      );
      final kod = wynik.readerWriter.testing.readString(
        AssetId('app', 'lib/figura.g.dart'),
      );
      if (aktualizuj || !golden.existsSync()) {
        golden.writeAsStringSync(kod);
        markTestSkipped('zapisano ${golden.path}');
        return;
      }
      expect(kod, golden.readAsStringSync());
    });
  }
}
```

Pierwsze uruchomienie tworzy pliki golden i oznacza testy jako pominięte (nie zaliczone — świadomie, żeby nikt nie uznał nowego goldena za sprawdzony):

```console
$ dart test test/golden_test.dart
+0: punkt.zrodlo
zapisano test/golden/punkt.golden
+0 ~1: wyrazenie.zrodlo
zapisano test/golden/wyrazenie.golden
+0 ~2: All tests skipped.
$ dart test test/golden_test.dart
+2: All tests passed!
```

Zawartość `wyrazenie.golden` — prawdziwy plik, jaki `build_runner` zapisałby jako `wyrazenie.g.dart` (w teście biblioteka nazywa się `figura.dart`):

```dart nocheck
// GENERATED CODE - DO NOT MODIFY BY HAND

part of 'figura.dart';

// **************************************************************************
// WizytatorGenerator
// **************************************************************************

abstract interface class WyrazenieWizytator<R> {
  R visitLiczba(Liczba wezel);
  R visitSuma(Suma wezel);
  R visitIloczyn(Iloczyn wezel);
}

extension WyrazenieAkceptuj on Wyrazenie {
  R akceptuj<R>(WyrazenieWizytator<R> w) => switch (this) {
    final Liczba x => w.visitLiczba(x),
    final Suma x => w.visitSuma(x),
    final Iloczyn x => w.visitIloczyn(x),
  };
}
```

Gdy w generatorze zmieniłem nazwę parametru z `wezel` na `node`, test pokazał miejsce różnicy:

```console
$ dart test test/golden_test.dart
+0 -1: punkt.zrodlo [E]
  Expected: '// GENERATED CODE - DO NOT MODIFY BY HAND\n'
  ...
     Which: is different.
            Expected: ... t2(Punkt2 wezel);\n} ...
              Actual: ... t2(Punkt2 node);\n}\ ...
                                    ^
             Differ at offset 325
```

Jeśli zmiana jest zamierzona: `AKTUALIZUJ_GOLDENY=1 dart test test/golden_test.dart`, przejrzyj `git diff test/golden` i zatwierdź pliki razem ze zmianą generatora.

> **Pułapka:** nie nadawaj plikom wejściowym rozszerzenia `.dart`. Leżą w `test/`, więc `dart analyze` (i IDE) analizowałby je i zgłaszał brak `figura.g.dart`. To samo dotyczy pliku golden — to nie jest kompletna biblioteka.

---

## 7. Test w pakiecie użytkownika

Ostatni poziom to prawdziwy `build_runner` w pakiecie, który używa generatora, i zwykły test działający na wygenerowanym kodzie. Wykrywa problemy, których nie złapie test w pamięci: zły `build.yaml` (rozszerzenia, `auto_apply`, `applies_builders`), brak zależności, konflikt z innymi generatorami.

```yaml
# Plik: app/pubspec.yaml
name: app
publish_to: none
environment:
  sdk: ^3.14.0
dependencies:
  wizytator_annotation:
    path: ../wizytator_annotation
dev_dependencies:
  build_runner: ^2.17.1
  wizytator_gen:
    path: ../wizytator_gen
  test: ^1.25.0
```

```dart nocheck
// Plik: app/lib/wyrazenie.dart
import 'package:wizytator_annotation/wizytator_annotation.dart';

part 'wyrazenie.g.dart';

@GenerujWizytatora()
sealed class Wyrazenie {}

class Liczba extends Wyrazenie {
  final double wartosc;
  Liczba(this.wartosc);
}

class Suma extends Wyrazenie {
  final Wyrazenie lewa, prawa;
  Suma(this.lewa, this.prawa);
}
```

```dart nocheck
// Plik: app/test/wyrazenie_test.dart
import 'package:app/wyrazenie.dart';
import 'package:test/test.dart';

class Drukarka implements WyrazenieWizytator<String> {
  @override
  String odwiedzLiczba(Liczba w) => '${w.wartosc}';
  @override
  String odwiedzSuma(Suma w) =>
      '(${w.lewa.akceptuj(this)} + ${w.prawa.akceptuj(this)})';
}

void main() {
  test('wizytator przechodzi całe drzewo', () {
    final e = Suma(Liczba(1), Suma(Liczba(2), Liczba(3)));
    expect(e.akceptuj(Drukarka()), '(1.0 + (2.0 + 3.0))');
  });
}
```

```console
$ dart run build_runner build
  compiling builders/aot
  ...
  Built with build_runner/aot in 43s; wrote 2 outputs.
$ dart test
+1: All tests passed!
```

Czas 43 s to głównie jednorazowa kompilacja AOT builderów — kolejne buildy trwają ułamki sekundy (moduł [3.2](02-debugowanie-wydajnosc.md)). Polecenie `dart run build_runner test` istnieje, ale wymaga `build_test` w `dev_dependencies` pakietu użytkownika (bez niego wypisuje instrukcję dodania zależności). Do zwykłych testów VM wystarczy `build` + `dart test`. W CI dołóż `dart run build_runner build --only-check`, żeby wychwycić nieaktualne zatwierdzone pliki `.g.dart`.

> **W aplikacji graficznej:** jeśli backend obliczeniowy ma generowane dekodery formatów czy wizytatory AST, to test w pakiecie użytkownika uruchom na **prawdziwych danych** — małym pliku sceny czy próbce binarnej. Test w pamięci generatora sprawdza kształt kodu, a ten test sprawdza, że wygenerowany dekoder czyta to, co zapisuje twój edytor.

### Piramida testów generatora

Czasy z mojej maszyny, dla całego `dart test plik` razem ze startem (przykładowe, zależą od maszyny): `hierarchia_test` 1,8 s, `wizytator_test` 2,3 s, `kompilacja_test` 2,0 s.

| Poziom | Koszt | Co łapie |
|--------|-------|----------|
| `resolveSource` + funkcja na elementach | najtańszy | błędy odczytu modelu (dziedziczenie, typy, adnotacje) |
| `testBuilder` + `decodedMatches` / błędy | tani | treść wyjścia, komunikaty błędów z pozycją |
| `testBuilders` + analizator / golden | tani | kompilowalność, regresje formatu |
| `build_runner` w pakiecie użytkownika | drogi (kompilacja builderów) | konfigurację `build.yaml`, integrację z innymi builderami |

## Ściągawka

| Co testujesz | Narzędzie | Na co uważać |
|--------------|-----------|--------------|
| cały builder w pamięci | `testBuilder(builder, sourceAssets, outputs: ...)` | bez `rootPackage` korzeniem jest **pierwszy** pakiet z mapy |
| kilka builderów (np. z `combining_builder`) | `testBuilders([...])` | wyjścia `build_to: cache` lądują w `.dart_tool/build/generated/...`; `flattenOutput: true` kładzie je obok źródeł |
| fragment wyjścia | `decodedMatches(matcher)` | `outputs` porównuje **bajty**; bez `decodedMatches` matcher dostaje `List<int>` |
| błąd generatora | `TestBuilderResult.succeeded`, `.errors`, `onLog` | `outputs` sprawdza też, że **nie ma** innych wyjść |
| logika na elementach | `resolveSource` / `resolveSources` | `AssetId` trzeba importować z `package:build` |
| kompilowalność | `session.getResolvedLibraryByElement` → diagnostyki każdej części | `getErrors(ścieżka)` zwraca diagnostyki **jednego pliku**, nie partów |
| regresje formatu | testy golden + zmienna środowiskowa do aktualizacji | plik golden nie może mieć rozszerzenia `.dart`, inaczej analizuje go `dart analyze` |

---

## Podsumowanie

1. `testBuilder`/`testBuilders` uruchamiają prawdziwy silnik `build_runner` w pamięci (JIT, w procesie testu). Zasoby podajesz jako `'pakiet|ścieżka'`.
2. Podawaj `rootPackage` — domyślnie korzeniem jest pierwszy pakiet z mapy. `generateFor` ogranicza wejścia.
3. Klucze `outputs` to logiczne `AssetId` (`app|lib/x.wizytator.g.part`). Wartość to `String` (dokładnie), `List<int>` albo `decodedMatches(matcher)`. Nadmiarowe wyjścia też psują test.
4. `.g.part` z `SharedPartBuilder` nie ma nagłówka ani `part of` — dopisuje je `combining_builder`.
5. Błędy testuj przez `succeeded`, `errors` i `onLog`. Treść `errors` to dokładnie to, co zobaczy użytkownik. `todo` z `InvalidGenerationSource` nie jest wypisywane.
6. Logikę na elementach testuj osobno przez `resolveSource`/`resolveSources` (`AssetId` z `package:build`).
7. Kompilowalność sprawdzaj diagnostykami wszystkich części biblioteki (`getResolvedLibraryByElement`). `getErrors` jednego pliku nie widzi błędów w parcie.
8. Testy golden z przełącznikiem w zmiennej środowiskowej dają czytelne diffy zmian wyjścia. Wejścia nie mogą mieć rozszerzenia `.dart`.
9. Ostatni poziom to `build_runner` + `dart test` w pakiecie użytkownika i `--only-check` w CI.

---

## Ćwiczenia

### Ćwiczenie 1: Gdzie jest plik? (Przewidź wynik)

Test pominął `rootPackage`:

```dart nocheck
final wynik = await testBuilder(
  wizytatorBuilder(BuilderOptions.empty),
  {
    ...zrodloAdnotacji, // 'wizytator_annotation|lib/wizytator_annotation.dart'
    'app|lib/figura.dart': '''
$naglowek
@GenerujWizytatora()
sealed class Figura {}
class Kolo extends Figura {}
''',
  },
  generateFor: {'app|lib/figura.dart'},
);
print(wynik.outputs);
print(wynik.readerWriter.testing.assets.toList());
```

Co wypiszą oba `print`?

<details><summary>Odpowiedź</summary>

```
[app|lib/figura.wizytator.g.part]
[wizytator_annotation|lib/wizytator_annotation.dart, app|lib/figura.dart, wizytator_annotation|.dart_tool/build/generated/app/lib/figura.wizytator.g.part, wizytator_annotation|.dart_tool/build/asset_graph.json]
```

`outputs` zawiera logiczny identyfikator wyjścia, więc wygląda tak samo jak zwykle. Fizycznie plik leży jednak w drzewie artefaktów **pakietu korzenia**, a korzeniem został pierwszy pakiet z mapy, czyli `wizytator_annotation`. Odczyt `readString(AssetId('app', '.dart_tool/build/generated/app/lib/figura.wizytator.g.part'))` zakończyłby się błędem. Lekarstwo: `rootPackage: 'app'` albo `flattenOutput: true`.

</details>

### Ćwiczenie 2: Nagłówek, którego nie ma (Znajdź błąd)

```dart nocheck
test('nagłówek i part of', () async {
  await testBuilder(
    wizytatorBuilder(BuilderOptions.empty),
    {
      ...zrodloAdnotacji,
      'app|lib/figura.dart': '''
$naglowek
@GenerujWizytatora()
sealed class Figura {}
class Kolo extends Figura {}
''',
    },
    rootPackage: 'app',
    outputs: {
      'app|lib/figura.wizytator.g.part': decodedMatches(
        startsWith("// GENERATED CODE - DO NOT MODIFY BY HAND\n\npart of 'figura.dart';"),
      ),
    },
  );
});
```

Test pada:

```console
+0 -1: nagłówek i part of [E]
  Expected: <Instance of 'List<int>'> with `utf-8 decoded bytes`: a string starting with '// GENERATED CODE - DO NOT MODIFY BY HAND\n'
              '\n'
              'part of \'figura.dart\';'
  ...
     Which: has `utf-8 decoded bytes` with value '// **************************************************************************\n'
              '// WizytatorGenerator\n'
```

Dlaczego i jak to naprawić?

<details><summary>Odpowiedź</summary>

`SharedPartBuilder` zapisuje tylko **fragment** `.wizytator.g.part`: baner z nazwą generatora i kod. Nagłówek `// GENERATED CODE` i `part of` dokłada `combining_builder`, gdy skleja fragmenty wszystkich generatorów w `figura.g.dart`. Są dwie poprawne wersje testu:

- sprawdzać `.g.part` bez nagłówka (np. `startsWith('// ****')` albo `contains(...)`),
- uruchomić `testBuilders([wizytatorBuilder(...), combiningBuilder(BuilderOptions.empty)], ..., flattenOutput: true)` i sprawdzić `app|lib/figura.g.dart` — tak jak w sekcji 5 i w testach golden.

</details>

### Ćwiczenie 3: Ręczne grzebanie w wyjściu (Przepisz idiomatycznie)

```dart nocheck
test('przed', () async {
  final wynik = await testBuilder(
    wizytatorBuilder(BuilderOptions.empty),
    {...zrodloAdnotacji, 'app|lib/figura.dart': zrodlo},
    rootPackage: 'app',
  );
  final kod = wynik.readerWriter.testing.readString(
    AssetId('app', '.dart_tool/build/generated/app/lib/figura.wizytator.g.part'),
  );
  expect(kod.contains('R odwiedzKolo(Kolo wezel);'), true);
  expect(kod.contains('final Kolo x => w.odwiedzKolo(x),'), true);
});
```

Test przechodzi, ale zależy od wewnętrznej ścieżki `.dart_tool/...`, a przy porażce mówi tylko `Expected: true Actual: <false>`. Przepisz go.

<details><summary>Rozwiązanie referencyjne</summary>

```dart nocheck
test('po', () async {
  await testBuilder(
    wizytatorBuilder(BuilderOptions.empty),
    {...zrodloAdnotacji, 'app|lib/figura.dart': zrodlo},
    rootPackage: 'app',
    outputs: {
      'app|lib/figura.wizytator.g.part': decodedMatches(
        allOf(
          contains('R odwiedzKolo(Kolo wezel);'),
          contains('final Kolo x => w.odwiedzKolo(x),'),
        ),
      ),
    },
  );
});
```

Używa logicznego `AssetId`, niezależnego od miejsca w drzewie artefaktów. Przy porażce matcher wypisze cały zdekodowany tekst. Do tego `outputs` sprawdza, że builder nie zapisał niczego więcej. Obie wersje przechodzą (`+2: All tests passed!`).

</details>

### Ćwiczenie 4: Adnotacja na funkcji (Zadanie)

Napisz test, który sprawdza, że `@GenerujWizytatora()` postawione na funkcji najwyższego poziomu:

- kończy build porażką,
- daje komunikat zawierający `wymaga klasy sealed`,
- wskazuje pozycję nazwy funkcji (`package:app/figura.dart:5:6`).

<details><summary>Rozwiązanie referencyjne</summary>

```dart nocheck
// Plik: wizytator_gen/test/cw4_test.dart
import 'package:build/build.dart';
import 'package:build_test/build_test.dart';
import 'package:test/test.dart';
import 'package:wizytator_gen/builder.dart';

import 'wspolne.dart';

void main() {
  test('adnotacja na funkcji to błąd z pozycją', () async {
    final wynik = await testBuilder(
      wizytatorBuilder(BuilderOptions.empty),
      {
        ...zrodloAdnotacji,
        'app|lib/figura.dart': '''
$naglowek
@GenerujWizytatora()
void rysuj() {}
''',
      },
      rootPackage: 'app',
    );
    expect(wynik.succeeded, isFalse);
    final blad = wynik.errors.single;
    expect(blad, contains('wymaga klasy sealed'));
    expect(blad, contains('package:app/figura.dart:5:6'));
    print(blad);
  });
}
```

```console
$ dart test test/cw4_test.dart
+0: adnotacja na funkcji to błąd z pozycją
@GenerujWizytatora wymaga klasy sealed.
package:app/figura.dart:5:6
  ╷
5 │ void rysuj() {}
  │      ^^^^^
  ╵
+1: All tests passed!
```

Generator nie potrzebuje osobnej gałęzi dla funkcji: warunek `element is! ClassElement || !element.isSealed` obejmuje oba przypadki, a `element: element` daje pozycję nazwy deklaracji. Gdybyś chciał rozróżnić komunikaty („adnotacja dotyczy klas”), ten test pilnuje, że pozycja zostanie poprawna.

</details>

---

**Następny moduł:** [3.2 Debugowanie i wydajność generatorów](02-debugowanie-wydajnosc.md)
**Poprzedni moduł:** [2.5 code_builder i dart_style](../02-wlasne-generatory/05-code-builder.md)
