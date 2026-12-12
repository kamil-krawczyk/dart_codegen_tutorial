---
id: "2.4"
title: "package:analyzer w generatorze — model elementów i typów"
difficulty: "advanced"
section: "02-wlasne-generatory"
prerequisites:
  - "source_gen i adnotacje"
  - "Klasy zapieczętowane, generyki, null safety"
---

# 2.4 `package:analyzer` w generatorze — model elementów i typów

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [2.3 source_gen i adnotacje](03-source-gen-adnotacje.md), [Klasy zapieczętowane](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/05-oop/05-class-modifiers.md), [Klasy generyczne](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/06-generics/01-generic-classes.md), [Null safety](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/01-basics/03-null-safety.md)
- **Cele nauki:**
  1. Poruszać się po modelu elementów `analyzer` 14.x: biblioteka, klasa, pole, konstruktor, parametr, adnotacja — i wiedzieć, czym różni się **element** od **fragmentu**.
  2. Pracować na **typach** (`DartType`), a nie na napisach: nullability, argumenty typu, parametry typu z ograniczeniem, relacja podtypu.
  3. Rozwiązywać typy z **innych bibliotek** (`buildStep.resolver.libraryFor`, `exportNamespace`) i poprawnie zapisywać ich nazwy w generowanym kodzie (prefiksy importów).
  4. Używać analizatora **bez `build_runner`** (`AnalysisContextCollection`) do narzędzi raportujących i do eksperymentów z API.

---

Generator z modułu [2.3](03-source-gen-adnotacje.md) dostaje `Element` i `ConstantReader`. Cała wiedza o kodzie wejściowym pochodzi z **modelu elementów** pakietu `analyzer`: tego samego, którego używa `dart analyze` i serwer analizy w edytorze. Model jest w pełni rozwiązany (*resolved*). Typy pól są już obiektami `DartType` z informacją o `?` i argumentach typu, a adnotacje dają się obliczyć do stałych.

Wersje użyte w module: `analyzer` 14.7.0, `source_gen` 4.3.1, `build` 5.0.0, `build_runner` 2.17.1, Dart 3.14.2.

---

## 1. Krótka historia: „element2” i powrót do `Element`

Jeśli szukasz przykładów w sieci, trafisz na trzy generacje API — i większość z nich już się nie kompiluje:

| Okres | API | Typowe nazwy |
|-------|-----|--------------|
| do 2025 | model V1 | `ClassElement`, `FieldElement`, `element.enclosingElement`, `CompilationUnitElement` |
| przejście (analyzer 7.x, source_gen 3.0) | nowy model w `element2.dart` | `ClassElement2`, `FieldElement2`, `LibraryElement2`, fragmenty (`ClassFragment`) |
| analyzer 8.0+ | V1 usunięty, nowy model pod starymi nazwami | `ClassElement`, `FieldElement` — ale **to już inne interfejsy** niż w V1 |

Potwierdzają to dzienniki zmian. `source_gen` 3.0.0: *„Breaking Change: use the new `element2` APIs in `analyzer`”*. `analyzer` 8.0.0: *„Remove deprecated element model V1”*, *„Deprecate `element2.dart` library; import `element.dart`”*, *„Deprecate `XyzElement2` classes; use `XyzElement` instead”*. W 14.7.0 pliku `element2.dart` już nie ma:

```console
$ ls ~/.pub-cache/hosted/pub.dev/analyzer-14.7.0/lib/dart/element/
element.dart
nullability_suffix.dart
scope.dart
type.dart
type_provider.dart
type_system.dart
type_visitor.dart
visitor2.dart
```

Nazwy wróciły, ale semantyka jest nowa. Kod z poradników sprzed 2025 roku często używa `element.isSynthetic`, `field.isSynthetic` czy `CompilationUnitElement`, a w 14.x tych członków już nie ma. `isSynthetic` zastąpiono w 10.0 rodziną `isOrigin…` i usunięto w 11.0 (sekcja 3).

> **Pułapka:** `source_gen` 4.3 wymaga `analyzer: '>=14.0.0 <15.0.0'`, a `analyzer` co kilka miesięcy wydaje wersję główną z usunięciami w API. Generator to pakiet, który **musi** nadążać za analyzerem. W `pubspec.yaml` generatora trzymaj ograniczenie w obrębie jednej wersji głównej (`^14.7.0`), a podbijaj je świadomie, czytając CHANGELOG.

---

## 2. Przykład przewodni: getter `dzieci` dla węzłów AST

Parser wyrażeń (temat tutorialu o parsowaniu) produkuje drzewo węzłów. Prawie każdy przebieg po drzewie — wypisywanie, liczenie, wyszukiwanie — potrzebuje listy **bezpośrednich dzieci** węzła. Pisanie jej ręcznie dla każdej klasy jest nudne i łatwo zapomnieć o nowym polu. To dobre zadanie dla generatora, bo wymaga prawdziwej pracy na typach:

- pole typu węzła (`Wyrazenie lewa`) → dziecko,
- pole nullable (`Wyrazenie? warunek`) → dziecko, jeśli nie `null`,
- lista węzłów (`List<Wyrazenie>`, także `List<T>` z `T extends Wyrazenie`) → wszystkie elementy,
- podtyp węzła z **innej rodziny** (`Zmienna`) → też dziecko,
- pole z adnotacją `@Pomin` (np. wskaźnik do definicji) → pomiń, inaczej przejście się zapętli,
- dane (`String`, `List<String>`, gettery) → pomiń.

Układ pakietów jest taki jak w [2.3](03-source-gen-adnotacje.md): adnotacje i typy wykonawcze w zwykłej zależności, generator w `dev_dependencies`.

```yaml
# Plik: wezly/pubspec.yaml
name: wezly
publish_to: none
environment:
  sdk: ^3.14.0
```

```dart
// Plik: wezly/lib/wezly.dart
/// Wspólny znacznik wszystkich węzłów drzewa składniowego.
abstract interface class Wezel {}

/// Na zapieczętowanej klasie bazowej: wygeneruj getter `dzieci`.
class GenerujDzieci {
  const GenerujDzieci();
}

/// Na polu: nie traktuj jako dziecka (np. odwołanie wsteczne do rodzica).
class Pomin {
  final String powod;
  const Pomin(this.powod);
}
```

```yaml
# Plik: wezly_gen/pubspec.yaml
name: wezly_gen
publish_to: none
environment:
  sdk: ^3.14.0
dependencies:
  analyzer: ^14.7.0
  build: ^5.0.0
  source_gen: ^4.3.1
  wezly:
    path: ../wezly
```

```yaml
# Plik: wezly_gen/build.yaml
builders:
  dzieci:
    import: "package:wezly_gen/builder.dart"
    builder_factories: ["dzieciBuilder"]
    build_extensions: {".dart": [".dzieci.g.part"]}
    auto_apply: dependents
    build_to: cache
    applies_builders: ["source_gen|combining_builder"]
```

```dart
// Plik: wezly_gen/lib/builder.dart
import 'package:build/build.dart';
import 'package:source_gen/source_gen.dart';

import 'src/dzieci_generator.dart';

Builder dzieciBuilder(BuilderOptions options) =>
    SharedPartBuilder([DzieciGenerator()], 'dzieci');
```

Sam generator — każdą linię omawiają kolejne sekcje:

```dart
// Plik: wezly_gen/lib/src/dzieci_generator.dart
import 'package:analyzer/dart/element/element.dart';
import 'package:analyzer/dart/element/nullability_suffix.dart';
import 'package:analyzer/dart/element/type.dart';
import 'package:analyzer/dart/element/type_system.dart';
import 'package:build/build.dart';
import 'package:source_gen/source_gen.dart';
import 'package:wezly/wezly.dart';

const _pomin = TypeChecker.typeNamed(Pomin, inPackage: 'wezly');

class DzieciGenerator extends GeneratorForAnnotation<GenerujDzieci> {
  DzieciGenerator() : super(inPackage: 'wezly');

  @override
  Future<String> generateForAnnotatedElement(
    Element element,
    ConstantReader annotation,
    BuildStep buildStep,
  ) async {
    if (element is! ClassElement || !element.isSealed) {
      throw InvalidGenerationSource(
        '@GenerujDzieci wymaga klasy sealed.',
        element: element,
      );
    }
    // Typ `Wezel` z INNEJ biblioteki: prosimy resolver o jej element.
    final wezlyLib = await buildStep.resolver.libraryFor(
      AssetId.resolve(Uri.parse('package:wezly/wezly.dart')),
    );
    final wezelKlasa = wezlyLib.getClass('Wezel')!;
    final wezel = wezelKlasa.thisType;
    final wezelWKodzie = nazwaWBibliotece(wezelKlasa, element.library);
    final ts = element.library.typeSystem;

    final baza = element.name!;
    final b = StringBuffer()
      ..writeln('extension ${baza}Dzieci on $baza {')
      ..writeln('  /// Bezpośredni potomkowie węzła, w kolejności pól.')
      ..writeln('  List<$wezelWKodzie> get dzieci => switch (this) {');
    for (final klasa in element.library.classes) {
      if (klasa.supertype?.element != element || klasa.isAbstract) continue;
      final elementy = <String>[];
      for (final pole in klasa.fields) {
        if (pole.isStatic || !pole.isOriginDeclaration) continue;
        if (_pomin.hasAnnotationOf(pole)) continue;
        final nazwa = pole.name!;
        final typ = pole.type;
        if (_jestWezlem(typ, wezel, ts)) {
          elementy.add(
            typ.nullabilitySuffix == NullabilitySuffix.question
                ? '?w.$nazwa'
                : 'w.$nazwa',
          );
        } else if (typ is InterfaceType &&
            typ.isDartCoreList &&
            _jestWezlem(typ.typeArguments.single, wezel, ts)) {
          elementy.add('...w.$nazwa');
        }
      }
      b.writeln(
        elementy.isEmpty
            // Wzorzec bez zmiennej: brak ostrzeżenia unused_local_variable.
            ? '    ${klasa.name}() => const [],'
            : '    final ${klasa.name} w => [${elementy.join(', ')}],',
      );
    }
    b
      ..writeln('  };')
      ..writeln('}');
    return b.toString();
  }

  // `Wyrazenie?` nie jest podtypem `Wezel`, więc najpierw zdejmujemy `?`.
  bool _jestWezlem(DartType typ, DartType wezel, TypeSystem ts) =>
      ts.isSubtypeOf(ts.promoteToNonNull(typ), wezel);
}

/// Jak napisać nazwę [typ] w kodzie biblioteki [lib]: z prefiksem importu,
/// jeśli biblioteka importuje go jako `import '...' as w;`.
String nazwaWBibliotece(InterfaceElement typ, LibraryElement lib) {
  final nazwa = typ.name!;
  if (typ.library == lib) return nazwa;
  for (final imp in lib.firstFragment.libraryImports) {
    if (imp.importedLibrary?.exportNamespace.get2(nazwa) == typ) {
      final prefiks = imp.prefix?.name;
      return prefiks == null ? nazwa : '$prefiks.$nazwa';
    }
  }
  throw InvalidGenerationSource(
    'Biblioteka ${lib.uri} musi importować ${typ.library.uri}.',
  );
}
```

Aplikacja z drzewem wyrażeń:

```yaml
# Plik: app/pubspec.yaml
name: app
publish_to: none
environment:
  sdk: ^3.14.0
dependencies:
  wezly:
    path: ../wezly
dev_dependencies:
  build_runner: ^2.17.1
  wezly_gen:
    path: ../wezly_gen
```

```dart
// Plik: app/lib/ast.dart
import 'package:wezly/wezly.dart';

part 'ast.g.dart';

@GenerujDzieci()
sealed class Wyrazenie implements Wezel {}

class Liczba extends Wyrazenie {
  final double wartosc;
  Liczba(this.wartosc);
}

class Zmienna extends Wyrazenie {
  final String nazwa;
  @Pomin('odwołanie do deklaracji, nie poddrzewo')
  Wyrazenie? definicja;
  Zmienna(this.nazwa);
}

class Dzialanie extends Wyrazenie {
  final String op;
  final Wyrazenie lewa, prawa;
  Dzialanie(this.op, this.lewa, this.prawa);
}

class Wywolanie extends Wyrazenie {
  final Zmienna funkcja;
  final List<Wyrazenie> argumenty;
  final Wyrazenie? warunek; // opcjonalne dziecko
  Wywolanie(this.funkcja, this.argumenty, {this.warunek});
}

/// Lista wyrażeń jednego rodzaju, np. `(1, 2, 3)`.
class Grupa<T extends Wyrazenie> extends Wyrazenie {
  final List<T> elementy;
  int get rozmiar => elementy.length;
  final List<String> etykiety; // dane, nie dzieci
  Grupa(this.elementy, this.etykiety);
}
```

```console
$ cd app && dart run build_runner build
...
  Built with build_runner/aot in 27s; wrote 2 outputs.
```

Wygenerowany plik (prawdziwy, bez zmian):

```dart
// Plik: app/lib/ast.g.dart
// GENERATED CODE - DO NOT MODIFY BY HAND

part of 'ast.dart';

// **************************************************************************
// DzieciGenerator
// **************************************************************************

extension WyrazenieDzieci on Wyrazenie {
  /// Bezpośredni potomkowie węzła, w kolejności pól.
  List<Wezel> get dzieci => switch (this) {
    Liczba() => const [],
    Zmienna() => const [],
    final Dzialanie w => [w.lewa, w.prawa],
    final Wywolanie w => [w.funkcja, ...w.argumenty, ?w.warunek],
    final Grupa w => [...w.elementy],
  };
}
```

Generator poradził sobie z każdym przypadkiem z listy. `Zmienna.definicja` pominął dzięki `@Pomin`. `Wywolanie.funkcja` typu `Zmienna` rozpoznał jako dziecko, bo `Zmienna` jest podtypem `Wezel`. Pole `warunek` dostało element null-aware `?w.warunek` (Dart 3.8+). `Grupa.elementy` typu `List<T>` też trafiło na listę, bo ograniczenie `T extends Wyrazenie` czyni `T` podtypem `Wezel`. Pominął za to `etykiety` i getter `rozmiar`.

```dart
// Plik: app/bin/main.dart
import 'package:app/ast.dart';
import 'package:wezly/wezly.dart';

String drzewo(Wezel w, [String wciecie = '']) {
  final b = StringBuffer('$wciecie${w.runtimeType}\n');
  if (w is Wyrazenie) {
    for (final d in w.dzieci) {
      b.write(drzewo(d, '$wciecie  '));
    }
  }
  return b.toString();
}

void main() {
  final x = Zmienna('x');
  final e = Wywolanie(
    Zmienna('max'),
    [Liczba(1), Dzialanie('+', x, Liczba(2))],
    warunek: Grupa<Liczba>([Liczba(3)], ['a']),
  );
  x.definicja = e; // cykl — dzięki @Pomin nie zapętli przejścia
  print(drzewo(e).trimRight());
}
// Oczekiwane wyjście:
// Wywolanie
//   Zmienna
//   Liczba
//   Dzialanie
//     Zmienna
//     Liczba
//   Grupa<Liczba>
//     Liczba
```

> **Pułapka:** pierwsza wersja generatora emitowała `final Liczba w => []` także dla węzłów bez dzieci. Kod się kompilował, ale `dart analyze` zgłaszał w pliku `.g.dart` ostrzeżenie: `warning - lib/ast.g.dart:12:18 - The value of the local variable 'w' isn't used. Try removing the variable or using it. - unused_local_variable`. Generowany kod też przechodzi przez analizę. Jeśli projekt ma w CI `dart analyze --fatal-warnings`, takie ostrzeżenie blokuje budowanie. Stąd wzorzec obiektowy `Liczba()` bez zmiennej.

> **W aplikacji graficznej:** ten sam schemat sprawdza się dla grafu sceny (węzły `Grupa`, `Transformacja`, `Siatka`) albo dokumentu wektorowego. Getter `dzieci` z generatora daje jedno miejsce prawdy dla przejść: liczenia prostokątów ograniczających, serializacji czy wyszukiwania węzła pod kursorem.

---

## 3. Elementy: biblioteka, klasa, pole, konstruktor, parametr

Najszybciej poznasz model, gdy wypiszesz go dla prawdziwego pliku. W generatorze można logować przez `log.info`, ale do eksperymentów wygodniejszy jest osobny skrypt, który uruchamia analizator bez `build_runner`. Mechanizm `AnalysisContextCollection` omawia [sekcja 7](#7-analyzer-bez-build_runner-analysiscontextcollection). Tu ważne jest tylko to, że `wynik.element` to **ten sam** `LibraryElement`, który generator dostaje jako `element.library`.

```yaml
# Plik: lab/pubspec.yaml
name: lab
publish_to: none
environment:
  sdk: ^3.14.0
dependencies:
  analyzer: ^14.7.0
  path: ^1.9.1
  source_gen: ^4.3.1
  wezly:
    path: ../wezly
```

```dart
// Plik: lab/bin/elementy.dart
import 'package:analyzer/dart/analysis/analysis_context_collection.dart';
import 'package:analyzer/dart/analysis/results.dart';
import 'package:analyzer/dart/element/element.dart';
import 'package:analyzer/dart/element/nullability_suffix.dart';
import 'package:path/path.dart' as p;

Future<void> main(List<String> args) async {
  // Analyzer przyjmuje tylko ścieżki bezwzględne i znormalizowane.
  final plik = p.normalize(p.absolute(args.single));
  final kolekcja = AnalysisContextCollection(includedPaths: [plik]);
  final sesja = kolekcja.contextFor(plik).currentSession;
  final wynik = await sesja.getResolvedLibrary(plik);
  if (wynik is! ResolvedLibraryResult) throw StateError('$wynik');
  final lib = wynik.element;

  for (final k in lib.classes) {
    print(
      'klasa ${k.name}  sealed=${k.isSealed} '
      'nadtyp=${k.supertype?.getDisplayString()}',
    );
    for (final tp in k.typeParameters) {
      print(
        '  parametr typu ${tp.name} extends ${tp.bound?.getDisplayString()}',
      );
    }
    if (k.documentationComment case final doc?) print('  doc: $doc');
    for (final f in k.fields) {
      final t = f.type;
      print(
        '  pole ${f.name}: ${t.getDisplayString()}'
        '${t.nullabilitySuffix == NullabilitySuffix.question ? ' (nullable)' : ''}'
        ' deklaracja=${f.isOriginDeclaration}'
        ' getter/setter=${f.isOriginGetterSetter}',
      );
      for (final a in f.metadata.annotations) {
        final wartosc = a.computeConstantValue();
        print(
          '    adnotacja ${a.toSource()} -> '
          '${wartosc?.type?.getDisplayString()}'
          '(powod: ${wartosc?.getField('powod')?.toStringValue()})',
        );
      }
    }
    for (final c in k.constructors) {
      final params = [
        for (final par in c.formalParameters)
          '${par.name}${par.isNamed ? '{named}' : ''}'
              '${par is FieldFormalParameterElement ? '{this.}' : ''}',
      ];
      print(
        '  konstruktor "${c.name}" ($params) jawny=${c.isOriginDeclaration}',
      );
    }
  }
  await kolekcja.dispose();
}
```

```console
$ dart run bin/elementy.dart ../app/lib/ast.dart
klasa Wyrazenie  sealed=true nadtyp=Object
  konstruktor "new" ([]) jawny=false
klasa Liczba  sealed=false nadtyp=Wyrazenie
  pole wartosc: double deklaracja=true getter/setter=false
  konstruktor "new" ([wartosc{this.}]) jawny=true
klasa Zmienna  sealed=false nadtyp=Wyrazenie
  pole nazwa: String deklaracja=true getter/setter=false
  pole definicja: Wyrazenie? (nullable) deklaracja=true getter/setter=false
    adnotacja @Pomin('odwołanie do deklaracji, nie poddrzewo') -> Pomin(powod: odwołanie do deklaracji, nie poddrzewo)
  konstruktor "new" ([nazwa{this.}]) jawny=true
klasa Dzialanie  sealed=false nadtyp=Wyrazenie
  pole op: String deklaracja=true getter/setter=false
  pole lewa: Wyrazenie deklaracja=true getter/setter=false
  pole prawa: Wyrazenie deklaracja=true getter/setter=false
  konstruktor "new" ([op{this.}, lewa{this.}, prawa{this.}]) jawny=true
klasa Wywolanie  sealed=false nadtyp=Wyrazenie
  pole funkcja: Zmienna deklaracja=true getter/setter=false
  pole argumenty: List<Wyrazenie> deklaracja=true getter/setter=false
  pole warunek: Wyrazenie? (nullable) deklaracja=true getter/setter=false
  konstruktor "new" ([funkcja{this.}, argumenty{this.}, warunek{named}{this.}]) jawny=true
klasa Grupa  sealed=false nadtyp=Wyrazenie
  parametr typu T extends Wyrazenie
  doc: /// Lista wyrażeń jednego rodzaju, np. `(1, 2, 3)`.
  pole elementy: List<T> deklaracja=true getter/setter=false
  pole rozmiar: int deklaracja=false getter/setter=true
  pole etykiety: List<String> deklaracja=true getter/setter=false
  konstruktor "new" ([elementy{this.}, etykiety{this.}]) jawny=true
```

Co z tego wynika dla autora generatora:

1. **`supertype` to klasa z `extends`**. `Wyrazenie implements Wezel` ma nadtyp `Object`, a `Wezel` jest w `interfaces`. Pełną listę nadtypów daje `allSupertypes`.
2. **`fields` to nie tylko pola z kodu.** Getter `int get rozmiar` tworzy w modelu pole `rozmiar` z `isOriginGetterSetter == true`. Bez filtra `isOriginDeclaration` generator potraktowałby go jak dane do serializacji. Do analyzera 10 służyło do tego `isSynthetic`. Dziś są osobne flagi: `isOriginDeclaration`, `isOriginGetterSetter`, `isOriginDeclaringFormalParameter` (pola z konstruktorów głównych) i `isOriginEnumValues`.
3. **Nienazwany konstruktor ma nazwę `new`**, a nie `''` (dokumentacja `ConstructorElement.name`: *„The name of the unnamed constructor is `new`”*). Konstruktor domyślny, którego nie napisano, istnieje w modelu z `isOriginDeclaration == false` (i `isOriginImplicitDefault == true`).
4. **Parametry `this.x` to `FieldFormalParameterElement`.** Flagę `isInitializingFormal` usunięto w 14.0 i zastąpiono sprawdzaniem typu (`par is FieldFormalParameterElement`). Analogicznie `super.x` to `SuperFormalParameterElement`.
5. **`documentationComment` to surowy tekst razem z `///`.** Jeśli przenosisz dokumentację do generowanego kodu, możesz go wkleić wprost.
6. **`element.name` ma typ `String?`.** Dla klas i pól praktycznie zawsze jest wypełnione, ale typ zmusza do `!` albo obsługi `null`. Kiedy naprawdę wynosi `null`, pokazuje ćwiczenie 1 — warto to wiedzieć, zanim wstawisz `!` w generatorze.

### Elementy a fragmenty

Każdy `Element` ma `firstFragment` i listę `fragments`. **Fragment** to fizyczny kawałek deklaracji w konkretnym pliku: ma `offset`, `nameOffset` i `libraryFragment` (plik). **Element** to logiczna całość, która łączy wszystkie fragmenty. Dziś niemal zawsze jest jeden fragment na element. Kilka fragmentów pojawia się przy **augmentacjach**, które w Dart 3.14.2 nadal są eksperymentem, ale już działają (zob. [0.1](../00-start/01-generowanie-kodu-w-pigulce.md)):

```dart
// Plik: frag/punkt.dart
part 'punkt.g.dart';

class Punkt {
  final double x, y;
  Punkt(this.x, this.y);
}
```

```dart
// Plik: frag/punkt.g.dart
part of 'punkt.dart';

import 'dart:math' as math;

augment class Punkt {
  double get dlugosc => math.sqrt(x * x + y * y);
}
```

Plik `part` z własnym importem wymaga eksperymentu `enhanced-parts`, a `augment` — eksperymentu `augmentations`. Analizator przyjmuje je w parametrze `enabledExperiments`:

```dart
// Plik: lab/bin/fragmenty.dart
import 'package:analyzer/dart/analysis/analysis_context_collection.dart';
import 'package:analyzer/dart/analysis/results.dart';
import 'package:path/path.dart' as p;

Future<void> main(List<String> args) async {
  final plik = p.normalize(p.absolute(args.first));
  final eksperymenty = args.skip(1).toList();
  final kolekcja = AnalysisContextCollection(
    includedPaths: [plik],
    enabledExperiments: eksperymenty,
  );
  final sesja = kolekcja.contextFor(plik).currentSession;

  print('eksperymenty: $eksperymenty');
  final czesc = p.setExtension(plik, '.g.dart');
  final bledy = await sesja.getErrors(czesc) as ErrorsResult;
  for (final d in bledy.diagnostics.take(2)) {
    print('  ${d.diagnosticCode.lowerCaseName}: ${d.message}');
  }

  final wynik = await sesja.getResolvedLibrary(plik) as ResolvedLibraryResult;
  final punkt = wynik.element.getClass('Punkt')!;
  print('fragmentów klasy Punkt: ${punkt.fragments.length}');
  for (final f in punkt.fragments) {
    final plikFragmentu = p.basename(f.libraryFragment.source.fullName);
    print(
      '  $plikFragmentu offset=${f.nameOffset} '
      'getterów we fragmencie: ${f.getters.length}',
    );
  }
  print('getter z elementu: ${punkt.getGetter('dlugosc')?.name}');
  await kolekcja.dispose();
}
```

```console
$ dart run bin/fragmenty.dart ../frag/punkt.dart augmentations enhanced-parts
eksperymenty: [augmentations, enhanced-parts]
fragmentów klasy Punkt: 2
  punkt.dart offset=28 getterów we fragmencie: 2
  punkt.g.dart offset=66 getterów we fragmencie: 1
getter z elementu: dlugosc
$ dart run bin/fragmenty.dart ../frag/punkt.dart
eksperymenty: []
  non_part_of_directive_in_part: The part-of directive must be the only directive in a part.
  missing_const_final_var_or_type: Variables must be declared using the keywords 'const', 'final', 'var' or a type name.
fragmentów klasy Punkt: 1
  punkt.dart offset=28 getterów we fragmencie: 2
getter z elementu: null
```

Pierwszy fragment ma dwa gettery: niejawne `x` i `y`. Drugi wnosi `dlugosc`. Element `Punkt` łączy wszystko, więc `getGetter('dlugosc')` działa bez względu na to, w którym pliku leży deklaracja. Generator, który chce raportować błąd z pozycją, potrzebuje **fragmentu**: `InvalidGenerationSource` przyjmuje `element:` albo `fragment:` i sam wylicza zakres w pliku.

---

## 4. Typy: `DartType`, nullability, generyki, relacja podtypu

`FieldElement.type` jest typu `DartType`, a w praktyce jedną z podklas:

| Klasa | Przykład | Przydatne członki |
|-------|----------|-------------------|
| `InterfaceType` | `Wyrazenie`, `List<T>`, `Map<String, int>?` | `element` (klasa), `typeArguments`, `isDartCoreList`, `isDartCoreMap`… |
| `TypeParameterType` | `T` | `bound` (ograniczenie albo `Object?`) |
| `RecordType` | `(int, {double y})` | `positionalFields`, `namedFields` |
| `FunctionType` | `int Function(String)` | `returnType`, `formalParameters` |
| `DynamicType`, `VoidType`, `NeverType`, `InvalidType` | | `InvalidType` oznacza nierozwiązany typ, np. brak importu |

Każdy `DartType` ma `nullabilitySuffix` (`none` albo `question`) i `getDisplayString()`. Ten ostatni służy **do komunikatów**, a nie do decyzji ani do wstawiania w kod (sekcja 5).

Do decyzji służy `TypeSystem`, dostępny jako `element.library.typeSystem`:

- `isSubtypeOf(a, b)` — relacja podtypu zgodna z językiem. Uwzględnia podklasy, interfejsy i ograniczenia parametrów typu: `T extends Wyrazenie` jest podtypem `Wezel`.
- `promoteToNonNull(t)` — `Wyrazenie?` → `Wyrazenie`. Bez tego `isSubtypeOf(Wyrazenie?, Wezel)` zwraca `false`, bo `null` nie jest `Wezel`.
- `isAssignableTo`, `leastUpperBound`, `instantiateInterfaceToBounds` i inne — przydatne np. przy unifikacji typów pól w unii.

> **Pułapka:** `typeArguments.single` w generatorze jest bezpieczne tylko dlatego, że wcześniej sprawdziliśmy `isDartCoreList`. Własna klasa `class Lista<A, B> implements List<A>` **nie** ma `isDartCoreList == true`. Jeśli chcesz obsłużyć „wszystko, co jest listą”, zapytaj o nadtyp: `typ.asInstanceOf(typeProvider.listElement)` daje `List<A>` z właściwym argumentem.

---

## 5. Typy z innych bibliotek i zapisywanie ich w kodzie

### Pobranie elementu z innej biblioteki

Generator potrzebował `Wezel` jako **typu analizatora**, żeby wywołać `isSubtypeOf`. Klasa leży w `package:wezly`, a nie w pliku wejściowym. Zwróć też uwagę, że klasa runtime `Wezel` w generatorze to coś zupełnie innego — to typ Darta z procesu generatora, a nie element analizy. Właściwy element daje resolver kroku budowania:

<!-- pomin -->
```dart
final wezlyLib = await buildStep.resolver.libraryFor(
  AssetId.resolve(Uri.parse('package:wezly/wezly.dart')),
);
final wezel = wezlyLib.getClass('Wezel')!.thisType;
```

`Resolver` w `build` 5.0.0 udostępnia między innymi `libraryFor(AssetId)`, `isLibrary`, `findLibraryByName`, `astNodeFor(Fragment)` (gdy potrzebujesz składni, np. tekstu inicjalizatora) oraz `assetIdForElement`. Odczyt przez resolver jest **śledzony**: `build_runner` zapisuje, że wynik kroku zależy od `wezly.dart`, i przebuduje go po zmianie tego pliku.

> **Pułapka:** `LibraryElement.getClass(nazwa)` widzi wyłącznie klasy **zadeklarowane** w tej bibliotece. Pakiety zwykle mają cienki plik publiczny z `export 'src/...';`. Dla takiego pliku `getClass` zwraca `null`, a klasę znajdziesz w `exportNamespace`. Sprawdzone na `package:path`, którego `path.dart` eksportuje `Context` z `src/context.dart`:

```dart
// Plik: lab/bin/eksport.dart
import 'package:analyzer/dart/analysis/analysis_context_collection.dart';
import 'package:analyzer/dart/analysis/results.dart';
import 'package:path/path.dart' as p;

Future<void> main() async {
  final katalog = p.normalize(p.absolute('.'));
  final kolekcja = AnalysisContextCollection(includedPaths: [katalog]);
  final sesja = kolekcja.contextFor(katalog).currentSession;
  final wynik =
      await sesja.getLibraryByUri('package:path/path.dart')
          as LibraryElementResult;
  final lib = wynik.element;
  print('getClass: ${lib.getClass('Context')}');
  final e = lib.exportNamespace.get2('Context');
  print('exportNamespace: ${e?.name} z ${e?.library?.uri}');
  await kolekcja.dispose();
}
// Oczekiwane wyjście:
// getClass: null
// exportNamespace: Context z package:path/src/context.dart
```

(Nazwa `get2` to pozostałość po migracji API. Klasa `Namespace` nie jest eksportowana publicznie, ale jej metody są dostępne przez `exportNamespace`).

### Nazwa typu w generowanym kodzie

Plik `part` dzieli importy z biblioteką-gospodarzem, więc nazwy w nim muszą być zapisane **tak jak w tej bibliotece**. Pierwsza wersja generatora wpisywała na sztywno `List<Wezel>`. Dla pliku, który importuje pakiet z prefiksem…

```dart
// Plik: app/lib/prefiks.dart
import 'package:wezly/wezly.dart' as w;

part 'prefiks.g.dart';

@w.GenerujDzieci()
sealed class Typ implements w.Wezel {}

class Nazwany extends Typ {
  final Typ? rodzic;
  Nazwany(this.rodzic);
}
```

…`build_runner` kończy się sukcesem, a błąd wychodzi dopiero w analizie całego pakietu:

```console
$ dart analyze
Analyzing app...
  error - lib/prefiks.g.dart:11:8 - The name 'Wezel' isn't a type, so it can't be used as a type argument. Try correcting the name to an existing type, or defining a type named 'Wezel'. - non_type_as_type_argument

1 issue found.
```

> **Pułapka:** `dart analyze lib/prefiks.dart` (sam plik biblioteki) zwrócił „No issues found!”, bo błąd leży w pliku `part`. Analizuj cały pakiet albo wskaż plik `.g.dart`.

Funkcja `nazwaWBibliotece` z generatora przegląda `lib.firstFragment.libraryImports` i dla importu, który udostępnia szukaną klasę, dokleja `imp.prefix?.name`. Po poprawce:

```dart
// Plik: app/lib/prefiks.g.dart (fragment)
extension TypDzieci on Typ {
  /// Bezpośredni potomkowie węzła, w kolejności pól.
  List<w.Wezel> get dzieci => switch (this) {
    final Nazwany w => [?w.rodzic],
  };
}
```

Uproszczenie: funkcja ignoruje kombinatory `show`/`hide`. Prefiks `w` koliduje też z nazwą zmiennej `w` we wzorcu. Tutaj to nie szkodzi, bo prefiks występuje tylko w typie zwracanym, poza `switch`. Generator, który wstawia nazwy typów **wewnątrz** przypadków, powinien używać zmiennych, które nie mogą kolidować, np. `$w`. Pełne, automatyczne rozwiązanie to osobna biblioteka z własnymi importami (`LibraryBuilder` + emiter z alokatorem), opisana w [2.5](05-code-builder.md).

---

## 6. Adnotacje: `ElementAnnotation` kontra `TypeChecker`

Surowe API to `element.metadata.annotations`: lista `ElementAnnotation` z `toSource()`, `element` (konstruktor lub zmienna const) i `computeConstantValue()`, które zwraca `DartObject?`. `DartObject` czyta się polami: `getField('powod')?.toStringValue()`. To niskopoziomowe i podatne na błędy. W generatorach używaj warstwy z `source_gen`:

- `TypeChecker.typeNamed(Pomin, inPackage: 'wezly')` — porównuje **nazwę typu i pakiet** (od `source_gen` 4.0 bez `dart:mirrors`, więc builder może być kompilowany AOT),
- `hasAnnotationOf(element)`, `firstAnnotationOf(element)`, `annotationsOf(element)`,
- `ConstantReader(obiekt).read('powod').stringValue` — czytelny odczyt z wyjątkiem przy złym typie.

Różnicę widać w ćwiczeniu 3: adnotacja zapisana z prefiksem (`@w.Pomin(...)`) albo przez stałą (`const rodzic = Pomin(...); @rodzic`) wymyka się dopasowaniu tekstu, ale nie `TypeChecker`owi.

> **Pułapka:** `annotationsOf` i `firstAnnotationOf` rzucają `UnresolvedAnnotationException` („Could not resolve annotation for `Object? definicja`”), gdy adnotacji nie da się rozwiązać — np. plik używa pakietu, którego nie ma w zależnościach. To zwykle dobrze, bo cicho pominięta adnotacja jest gorsza. Pamiętaj tylko, że komunikat dotyczy **kodu użytkownika**, a nie generatora.

---

## 7. Analyzer bez `build_runner`: `AnalysisContextCollection`

Nie każde narzędzie, które czyta kod, musi go generować. Linter projektu, raport pokrycia wizytatorów, eksport schematu węzłów do dokumentacji — to zwykłe programy CLI na tym samym modelu elementów. Schemat:

1. `AnalysisContextCollection(includedPaths: [...])` — znajduje `pubspec.yaml`/`package_config.json` i `analysis_options.yaml`, po czym tworzy konteksty (jeden na pakiet),
2. `kontekst.contextRoot.analyzedFiles()` — pliki do analizy (z uwzględnieniem `exclude:`),
3. `kontekst.currentSession.getResolvedLibrary(ścieżka)` — `ResolvedLibraryResult` z `element` (model elementów) i `units` (AST). Dla pliku `part` dostaniesz `NotLibraryButPartResult`, dlatego sprawdzaj typ wyniku,
4. `getResolvedUnit(ścieżka)` — gdy potrzebujesz AST jednego pliku; `getErrors(ścieżka)` — diagnostyki; `getLibraryByUri('package:...')` — element dowolnej biblioteki,
5. `await kolekcja.dispose()` na końcu.

Narzędzie poniżej łapie klasę błędów, której generator z sekcji 2 nie zgłasza: pola, które **zawierają** węzły (np. `Map<String, Wyrazenie>`), ale nie są ani węzłem, ani `List<węzeł>`. Generator pomija je bez słowa, więc przejście po drzewie gubi poddrzewa. Do aplikacji dochodzi druga rodzina węzłów:

```dart
// Plik: app/lib/instrukcje.dart
import 'package:wezly/wezly.dart';

import 'ast.dart';

part 'instrukcje.g.dart';

@GenerujDzieci()
sealed class Instrukcja implements Wezel {}

class Przypisanie extends Instrukcja {
  final Zmienna cel;
  final Wyrazenie wartosc;
  Przypisanie(this.cel, this.wartosc);
}

class Blok extends Instrukcja {
  final List<Instrukcja> instrukcje;
  final Map<String, Wyrazenie> stale; // generator tego nie obsługuje!
  Blok(this.instrukcje, this.stale);
}
```

Wygenerowany `instrukcje.g.dart` rzeczywiście gubi `stale`:

```dart
// Plik: app/lib/instrukcje.g.dart (fragment)
extension InstrukcjaDzieci on Instrukcja {
  /// Bezpośredni potomkowie węzła, w kolejności pól.
  List<Wezel> get dzieci => switch (this) {
    final Przypisanie w => [w.cel, w.wartosc],
    final Blok w => [...w.instrukcje],
  };
}
```

Raport:

```dart
// Plik: lab/bin/raport.dart
import 'dart:io';

import 'package:analyzer/dart/analysis/analysis_context_collection.dart';
import 'package:analyzer/dart/analysis/results.dart';
import 'package:analyzer/dart/element/type.dart';
import 'package:analyzer/dart/element/type_system.dart';
import 'package:path/path.dart' as p;

Future<void> main(List<String> args) async {
  final katalog = p.normalize(p.absolute(args.single));
  final kolekcja = AnalysisContextCollection(
    includedPaths: [katalog],
    // Skompilowany program nie wie, gdzie jest SDK — trzeba mu powiedzieć.
    sdkPath: Platform.environment['DART_SDK'],
  );
  var wezlow = 0;
  final ostrzezenia = <String>[];

  for (final kontekst in kolekcja.contexts) {
    final sesja = kontekst.currentSession;
    // Typ z innej biblioteki: pytamy sesję o bibliotekę po URI.
    final wezly = await sesja.getLibraryByUri('package:wezly/wezly.dart');
    if (wezly is! LibraryElementResult) continue; // pakiet nie używa wezly
    final wezel = wezly.element.getClass('Wezel')!.thisType;
    final TypeSystem ts = wezly.element.typeSystem;

    bool jestWezlem(DartType t) =>
        ts.isSubtypeOf(ts.promoteToNonNull(t), wezel);

    // Czy węzeł siedzi gdzieś głębiej: w argumentach typu, w rekordzie?
    bool zawieraWezel(DartType t) => switch (t) {
      _ when jestWezlem(t) => true,
      InterfaceType(:final typeArguments) => typeArguments.any(zawieraWezel),
      RecordType(:final positionalFields, :final namedFields) =>
        positionalFields.any((f) => zawieraWezel(f.type)) ||
            namedFields.any((f) => zawieraWezel(f.type)),
      _ => false,
    };

    final pliki =
        kontekst.contextRoot
            .analyzedFiles()
            .where((f) => f.endsWith('.dart') && !f.endsWith('.g.dart'))
            .toList()
          ..sort();
    for (final plik in pliki) {
      final wynik = await sesja.getResolvedLibrary(plik);
      if (wynik is! ResolvedLibraryResult) continue; // np. plik `part`
      for (final k in wynik.element.classes) {
        if (!jestWezlem(k.thisType) || k.isAbstract) continue;
        wezlow++;
        for (final f in k.fields.where((f) => f.isOriginDeclaration)) {
          final t = f.type;
          final obslugiwany =
              jestWezlem(t) ||
              (t is InterfaceType &&
                  t.isDartCoreList &&
                  jestWezlem(t.typeArguments.single));
          if (zawieraWezel(t) && !obslugiwany) {
            ostrzezenia.add(
              '${p.relative(plik, from: katalog)}: '
              '${k.name}.${f.name} (${t.getDisplayString()})',
            );
          }
        }
      }
    }
  }
  await kolekcja.dispose();
  print('klas węzłów: $wezlow');
  print('pól z węzłami, których generator nie przejdzie: ${ostrzezenia.length}');
  ostrzezenia.forEach(print);
}
```

```console
$ dart run bin/raport.dart ../app
klas węzłów: 7
pól z węzłami, których generator nie przejdzie: 1
lib/instrukcje.dart: Blok.stale (Map<String, Wyrazenie>)
```

`Grupa.elementy` (`List<T>`) nie trafiło do raportu, bo `isSubtypeOf` uwzględnia ograniczenie `T extends Wyrazenie`. Wcześniejsza wersja narzędzia porównywała `element.allSupertypes` po nazwie i fałszywie zgłaszała właśnie to pole. To drugi argument za relacją podtypu zamiast własnej logiki.

> **Pułapka:** `AnalysisContextCollection` przyjmuje **wyłącznie** ścieżki bezwzględne i znormalizowane. Wywołanie z `File('../app/lib/ast.dart').absolute.path` kończy się wyjątkiem: `Invalid argument(s): Only absolute normalized paths are supported: /sciezka/m24/lab/../app/lib/ast.dart`. Stąd `p.normalize(p.absolute(...))` z `package:path`.

### Narzędzie skompilowane do pliku wykonywalnego

Analiza w `dart run` jest wolna, bo cały analizator kompiluje się w trybie JIT przy każdym uruchomieniu. Program skompilowany przez `dart compile exe` ([dart_cli_tutorial 3.2](https://github.com/kamil-krawczyk/dart_cli_tutorial/blob/main/03-uruchamianie-kompilacja/02-dart-compile.md)) startuje natychmiast, ale nie wie, gdzie leży SDK. Analizator szuka go względem pliku wykonywalnego:

```console
$ dart compile exe bin/raport.dart -o ../out/raport
Generated: /sciezka/m24/out/raport
$ ../out/raport ../app      # bez sdkPath, przed dodaniem parametru
Unhandled exception:
PathNotFoundException(path=/private/version; message=Cannot open file)
#0      _PhysicalFile.readAsStringSync (package:analyzer/file_system/physical_file_system.dart:155)
#1      FolderBasedDartSdk.languageVersion (package:analyzer/src/dart/sdk/sdk.dart:420)
...
$ DART_SDK=/opt/homebrew/share/flutter/bin/cache/dart-sdk ../out/raport ../app
klas węzłów: 7
pól z węzłami, których generator nie przejdzie: 1
lib/instrukcje.dart: Blok.stale (Map<String, Wyrazenie>)
```

Przykładowe czasy (zależą od maszyny): `dart run bin/raport.dart ../app` — 14,2 s, skompilowany `raport` — 0,79 s.

> **W aplikacji graficznej:** taki raport warto podpiąć w CI obok testów ([3.1](../03-testy-i-debugowanie/01-testowanie-generatorow.md)). Jeśli backend obliczeniowy ma dziesiątki typów węzłów sceny albo komunikatów protokołu, raport „czego generator nie obsłuży” wyłapie błędy, zanim pojawią się jako brakujący obiekt na ekranie.

## Ściągawka

| Pytanie generatora | W `analyzer` 14.7 | Na co uważać |
|--------------------|-------------------|--------------|
| jakie klasy są w pliku? | `LibraryElement.classes` | tylko **zadeklarowane** w tej bibliotece, bez eksportowanych |
| jakie pola ma klasa? | `ClassElement.fields` | zawiera też pola „wywiedzione” z getterów — filtruj `isOriginDeclaration` |
| typ pola | `FieldElement.type` (`DartType`) | `getDisplayString()` to tekst **bez prefiksu importu** |
| czy nullable? | `type.nullabilitySuffix == NullabilitySuffix.question` | `T?` nie jest podtypem `T` — przed `isSubtypeOf` zdejmij `?` |
| argumenty typu | `(type as InterfaceType).typeArguments` | parametr typu (`T`) to `TypeParameterType`, nie `InterfaceType` |
| czy to podtyp X? | `library.typeSystem.isSubtypeOf(a, b)` | porównywanie nazw zawodzi przy prefiksach i podklasach |
| adnotacje | `element.metadata.annotations` + `computeConstantValue()` | wygodniej: `TypeChecker` + `ConstantReader` (source_gen) |
| dokumentacja | `element.documentationComment` | surowy tekst z `///` |
| nazwa | `element.name` — **`String?`** | `null` m.in. dla rozszerzeń bez nazwy; nienazwany konstruktor ma nazwę `new` |
| typ z innego pakietu | `buildStep.resolver.libraryFor(AssetId)` | `getClass` nie widzi klas **re-eksportowanych** — użyj `exportNamespace` |
| deklaracja w kilku plikach | `element.fragments` | pojawia się przy augmentacjach (eksperyment) |
| analiza bez build_runner | `AnalysisContextCollection` | tylko ścieżki **bezwzględne i znormalizowane**; po `dart compile exe` podaj `sdkPath` |

---

## Podsumowanie

1. `analyzer` 8+ używa nowego modelu elementów pod **starymi nazwami** (`ClassElement`, `FieldElement`…). Kod sprzed 2025 r. i przykłady z `Element2`/`element2.dart` są nieaktualne. W 14.x nie ma też `isSynthetic` — używaj `isOrigin…`.
2. `ClassElement.fields` zawiera pola wywiedzione z getterów i setterów. Filtruj `isOriginDeclaration` i `!isStatic`.
3. Nienazwany konstruktor ma `name == 'new'`. `this.x` rozpoznasz po typie `FieldFormalParameterElement`, a `element.name` jest `String?`.
4. Decyzje podejmuj na `DartType` i `TypeSystem` (`isSubtypeOf`, `promoteToNonNull`). Napis z `getDisplayString()` służy do komunikatów.
5. Element z innej biblioteki pobierzesz przez `buildStep.resolver.libraryFor(...)`, a zależność zostaje zarejestrowana. Klasy re-eksportowane znajdziesz w `exportNamespace`.
6. Nazwy typów w pliku `part` muszą uwzględniać prefiksy importów biblioteki-gospodarza. Do automatycznego zarządzania importami służy `code_builder` ([2.5](05-code-builder.md)).
7. Element może mieć wiele **fragmentów** (augmentacje — eksperyment). Pozycje w pliku i błędy z lokalizacją dotyczą fragmentów.
8. `AnalysisContextCollection` daje ten sam model poza `build_runner`: przyjmuje ścieżki bezwzględne i znormalizowane, `enabledExperiments` dla eksperymentów, a po `dart compile exe` potrzebuje `sdkPath`.

---

## Ćwiczenia

### Ćwiczenie 1: Co jest polem? (Przewidź wynik)

Narzędzie `lab/bin/elementy.dart` z sekcji 3 uruchomiono na poniższym pliku. Ile pól wypisze, które z nich będą miały `deklaracja=true`, jak wyświetli się typ `y` i jak nazywa się konstruktor? Druga część: jaka będzie wartość `name` dla rozszerzenia bez nazwy (`extension on int {...}`) i parametru `_`?

```dart
// Plik: cw/cw1.dart
class Probka {
  static const wersja = 2;
  final int? x;
  late final List<int?>? y;
  int get z => 1;
  set w(int v) {}
  Probka(this.x);
}
```

<details><summary>Odpowiedź</summary>

```console
$ dart run bin/elementy.dart ../cw/cw1.dart
klasa Probka  sealed=false nadtyp=Object
  pole wersja: int deklaracja=true getter/setter=false
  pole x: int? (nullable) deklaracja=true getter/setter=false
  pole y: List<int?>? (nullable) deklaracja=true getter/setter=false
  pole z: int deklaracja=false getter/setter=true
  pole w: int deklaracja=false getter/setter=true
  konstruktor "new" ([x{this.}]) jawny=true
```

Pięć „pól”, w tym `z` i `w`, które powstały z getter/settera (`isOriginGetterSetter`). `wersja` jest prawdziwą deklaracją, ale **statyczną** — generator serializacji musi ją odrzucić osobnym warunkiem `isStatic`. `getDisplayString()` zachowuje obie nullowalności: `List<int?>?`. Konstruktor nienazwany nazywa się `new`.

Druga część, sprawdzona skryptem `lab/bin/nazwy.dart` na pliku z `extension on int` i `void f(int _, [String? __])`:

```console
$ dart run bin/nazwy.dart
rozszerzenie: name=null displayName=""
parametr: name=_
parametr: name=__
```

Rozszerzenie bez nazwy ma `name == null` — dlatego typ to `String?`. Parametr wieloznaczny `_` nadal ma nazwę `_`.

</details>

### Ćwiczenie 2: Napisy zamiast typów (Znajdź błąd)

Kolega uprościł `_jestWezlem` z generatora:

<!-- pomin -->
```dart
// ❌ fragment generatora z błędem
if (typ.getDisplayString() == 'Wyrazenie') {
  elementy.add('w.$nazwa');
} else if (typ.getDisplayString() == 'List<Wyrazenie>') {
  elementy.add('...w.$nazwa');
}
```

Które dzieci węzłów `Wywolanie` i `Grupa` z sekcji 2 zgubi ta wersja? Wymień co najmniej trzy powody, dla których porównanie napisów jest złe.

<details><summary>Odpowiedź</summary>

Porównanie obu predykatów na polach z `ast.dart` (skrypt `lab/bin/cw2.dart` liczy oba warunki dla każdego pola):

```console
$ dart run bin/cw2.dart
Wywolanie.funkcja: napis=false typ=true
Wywolanie.argumenty: napis=true typ=true
Wywolanie.warunek: napis=false typ=true
Grupa.elementy: napis=false typ=true
Grupa.etykiety: napis=false typ=false
```

Wersja napisowa gubi `funkcja` (podtyp `Zmienna`), `warunek` (`Wyrazenie?` — inny napis) i `elementy` (`List<T>`). Powody:

1. podtypy mają inne nazwy,
2. `?` zmienia napis,
3. parametry typu wyświetlają się jako `T`,
4. `getDisplayString()` nie zna prefiksów importu, więc ta sama klasa z innej biblioteki pod tą samą nazwą da fałszywe trafienie.

Poprawka to `ts.isSubtypeOf(ts.promoteToNonNull(typ), wezel)` jak w sekcji 2.

</details>

### Ćwiczenie 3: Adnotacja odczytana z tekstu (Przepisz idiomatycznie)

<!-- pomin -->
```dart
// Odczyt powodu z @Pomin — wersja „przed”
String? powodPrzed(FieldElement pole) {
  for (final a in pole.metadata.annotations) {
    if (a.toSource().startsWith('@Pomin(')) {
      return a.computeConstantValue()!.getField('powod')!.toStringValue()!;
    }
  }
  return null;
}
```

Przepisz funkcję z użyciem `TypeChecker` i `ConstantReader`. Sprawdź obie wersje na pliku:

```dart
// Plik: lab/lib/cw3_wejscie.dart
import 'package:wezly/wezly.dart' as w;

const rodzic = w.Pomin('wskaźnik w górę drzewa');

class Zmienna {
  @w.Pomin('odwołanie do deklaracji')
  Object? definicja;
  @rodzic
  Object? wlasciciel;
}
```

<details><summary>Rozwiązanie referencyjne</summary>

```dart
// Plik: lab/bin/cw3.dart
import 'package:analyzer/dart/analysis/analysis_context_collection.dart';
import 'package:analyzer/dart/analysis/results.dart';
import 'package:analyzer/dart/element/element.dart';
import 'package:path/path.dart' as p;
import 'package:source_gen/source_gen.dart';
import 'package:wezly/wezly.dart';

// Przed: dopasowanie tekstu adnotacji i ręczne wykopywanie pól.
String? powodPrzed(FieldElement pole) {
  for (final a in pole.metadata.annotations) {
    if (a.toSource().startsWith('@Pomin(')) {
      return a.computeConstantValue()!.getField('powod')!.toStringValue()!;
    }
  }
  return null;
}

// Po: TypeChecker + ConstantReader.
const _pomin = TypeChecker.typeNamed(Pomin, inPackage: 'wezly');

String? powodPo(FieldElement pole) {
  final obiekt = _pomin.firstAnnotationOf(pole);
  if (obiekt == null) return null;
  return ConstantReader(obiekt).read('powod').stringValue;
}

Future<void> main() async {
  final plik = p.normalize(p.absolute('lib/cw3_wejscie.dart'));
  final kolekcja = AnalysisContextCollection(includedPaths: [plik]);
  final sesja = kolekcja.contextFor(plik).currentSession;
  final lib = (await sesja.getResolvedLibrary(plik) as ResolvedLibraryResult)
      .element;
  for (final f in lib.getClass('Zmienna')!.fields) {
    print('${f.name}: przed=${powodPrzed(f)} po=${powodPo(f)}');
  }
  await kolekcja.dispose();
}
// Oczekiwane wyjście:
// definicja: przed=null po=odwołanie do deklaracji
// wlasciciel: przed=null po=wskaźnik w górę drzewa
```

Dopasowanie tekstu zawodzi w obu przypadkach: przy prefiksie (`@w.Pomin(`) i przy stałej (`@rodzic`). `TypeChecker` sprawdza typ obliczonej wartości stałej, więc forma zapisu nie ma znaczenia.

Uwaga praktyczna: plik wejściowy musi leżeć w pakiecie, który ma `wezly` w zależnościach. Pierwsza próba z plikiem poza pakietem skończyła się wyjątkiem `Could not resolve annotation for 'Object? definicja'.` — `TypeChecker` nie zgaduje, czym jest nierozwiązana adnotacja.

</details>

### Ćwiczenie 4: Ostrzeżenie zamiast ciszy (Zadanie)

Raport z sekcji 7 wykrywa pola typu `Map<String, Wyrazenie>`, ale to osobne narzędzie. Zmień generator tak, żeby sam zgłaszał takie pole przez `log.warning` z `package:build`, a mimo to wygenerował kod dla pozostałych pól. Uruchom `build_runner` na aplikacji z `instrukcje.dart` i sprawdź, co się stanie przy drugim uruchomieniu bez zmian w plikach.

<details><summary>Rozwiązanie referencyjne</summary>

W pętli po polach dochodzi trzecia gałąź, a w klasie generatora — pomocnicza metoda:

```dart
// Plik: wezly_gen/lib/src/dzieci_generator.dart (zmienione fragmenty)
        } else if (typ is InterfaceType &&
            typ.isDartCoreList &&
            _jestWezlem(typ.typeArguments.single, wezel, ts)) {
          elementy.add('...w.$nazwa');
        } else if (_zawieraWezel(typ, wezel, ts)) {
          log.warning(
            '${klasa.name}.$nazwa: typ ${typ.getDisplayString()} zawiera '
            'węzły, ale generator obsługuje tylko pola węzłów i List<węzeł>. '
            'Pole pominięto — dodaj @Pomin albo zmień typ.',
          );
        }

  // ...

  bool _zawieraWezel(DartType typ, DartType wezel, TypeSystem ts) =>
      _jestWezlem(typ, wezel, ts) ||
      (typ is InterfaceType &&
          typ.typeArguments.any((a) => _zawieraWezel(a, wezel, ts)));
```

```console
$ dart run build_runner build
  26s compiling builders/aot
  0s wezly_gen:dzieci on 4 inputs; bin/main.dart
W wezly_gen:dzieci on lib/instrukcje.dart:
  Blok.stale: typ Map<String, Wyrazenie> zawiera węzły, ale generator obsługuje tylko pola węzłów i List<węzeł>. Pole pominięto — dodaj @Pomin albo zmień typ.
  0s wezly_gen:dzieci on 4 inputs: 3 output, 1 no-op
  0s source_gen:combining_builder on 4 inputs; bin/main.dart
  0s source_gen:combining_builder on 4 inputs: 3 output, 1 no-op
  Built with build_runner/aot in 27s; wrote 6 outputs.
$ dart run build_runner build
...
  0s wezly_gen:dzieci on 4 inputs: 4 skipped
  0s source_gen:combining_builder on 4 inputs; bin/main.dart
  0s source_gen:combining_builder on 4 inputs: 4 skipped
  Built with build_runner/aot in 0s; wrote 0 outputs.
```

Zmiana kodu generatora wymusiła ponowną kompilację AOT builderów (26 s) i przebudowę wszystkich wejść. Ważniejsza obserwacja dotyczy drugiego uruchomienia: **ostrzeżenie zniknęło**, bo krok został pominięty (`skipped`) i nie wykonał się ponownie. Ostrzeżenia generatora są ulotne. Jeśli coś ma blokować CI, rzuć `InvalidGenerationSource` (błąd zatrzymuje build) albo trzymaj osobny raport jak w sekcji 7. Więcej o logowaniu i inkrementalności: [3.2](../03-testy-i-debugowanie/02-debugowanie-wydajnosc.md).

</details>

---

**Następny moduł:** [2.5 code_builder i dart_style — kod jako drzewo, nie napis](05-code-builder.md)
**Poprzedni moduł:** [2.3 source_gen i adnotacje](03-source-gen-adnotacje.md)
