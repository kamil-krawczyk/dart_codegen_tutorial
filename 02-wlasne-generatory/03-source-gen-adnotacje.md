---
id: "2.3"
title: "source_gen i adnotacje"
difficulty: "advanced"
section: "02-wlasne-generatory"
prerequisites:
  - "Pierwszy własny builder bez source_gen"
  - "Modyfikatory klas i klasy zapieczętowane"
---

# 2.3 source_gen i adnotacje

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [2.2 Pierwszy własny builder bez source_gen](02-pierwszy-builder.md), [Modyfikatory klas i klasy zapieczętowane](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/05-oop/05-class-modifiers.md), [Biblioteki, pakiety i widoczność](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/09-libraries/01-libraries-packages.md) (adnotacje, `part`)
- **Cele nauki:**
  1. Napisać generator sterowany adnotacją (`GeneratorForAnnotation`) i zrozumieć, po co mu `inPackage`.
  2. Wybrać właściwy builder: `SharedPartBuilder`, `PartBuilder` albo `LibraryBuilder` — i wiedzieć, co każdy produkuje.
  3. Czytać argumenty adnotacji przez `ConstantReader` (napisy, `null`, enumy, `revive`) i wyszukiwać adnotacje przez `TypeChecker`.
  4. Zgłaszać błędy użytkownika przez `InvalidGenerationSource`, z pozycją w kodzie źródłowym.

---

Builder z modułu [2.2](02-pierwszy-builder.md) czytał tekst. Generator z adnotacjami czyta **rozwiązany model programu**: klasy, ich nadtypy, pola i wartości stałych w adnotacjach. Pakiet `source_gen` dokłada nad `package:build` trzy rzeczy: gotowe buildery, które piszą pliki `part`, klasę `GeneratorForAnnotation`, która znajduje elementy oznaczone adnotacją, oraz narzędzia do czytania stałych (`ConstantReader`, `TypeChecker`). Analizę elementów (`ClassElement`, typy, pola) rozwija moduł [2.4](04-analyzer-elementy.md).

Przykład przewodni to generator **wizytatorów** dla hierarchii węzłów AST — wzorzec, który przyda się w każdym parserze (por. równolegle powstający tutorial o parsowaniu w Darcie). Z klasy oznaczonej `@GenerujWizytatora()` generator tworzy interfejs `<Baza>Wizytator<R>` z jedną metodą na każdy konkretny węzeł oraz rozszerzenie z metodą `akceptuj`, która rozdziela wywołania przez wyczerpujący `switch`.

Wersje: Dart SDK 3.14.2, `source_gen` 4.3.1, `analyzer` 14.7.0, `build` 5.0.0, `build_runner` 2.17.1, `build_test` 3.5.23, `json_serializable` 6.15.2.

---

## 1. Trzy pakiety: adnotacje, generator, aplikacja

Generator z adnotacjami prawie zawsze dzieli się na **dwa** pakiety:

| Pakiet | Zależność u użytkownika | Zawartość | Zależności |
|--------|------------------------|-----------|------------|
| `wizytator_annotation` | `dependencies` | klasy adnotacji (`const`) | żadne |
| `wizytator_gen` | `dev_dependencies` | generator, `build.yaml` | `analyzer`, `build`, `source_gen`, `wizytator_annotation` |

Adnotacje są potrzebne w czasie kompilacji programu (kod je importuje), więc muszą być zwykłą zależnością — i dlatego nie mogą ciągnąć za sobą `analyzer`a (kilkadziesiąt tysięcy linii, niedostępny we Flutter web). Generator jest potrzebny tylko w czasie budowania. Tak samo dzielą się `json_annotation`/`json_serializable` i `freezed_annotation`/`freezed`.

```dart
// Plik: wizytator_annotation/lib/wizytator_annotation.dart
/// Jak wygenerować wizytator.
enum TrybWizytatora {
  /// Tylko interfejs: każdą metodę trzeba zaimplementować.
  interfejs,

  /// Dodatkowo klasa bazowa, której metody wołają `domyslnie`.
  zDomyslna,
}

/// Oznacza zapieczętowaną klasę bazową węzłów AST.
class GenerujWizytatora {
  /// Przedrostek nazw metod: `odwiedz` -> `odwiedzSuma`.
  final String przedrostek;
  final TrybWizytatora tryb;

  const GenerujWizytatora({
    this.przedrostek = 'odwiedz',
    this.tryb = TrybWizytatora.interfejs,
  });
}

/// Opcjonalna adnotacja na klasie węzła: zmienia nazwę metody wizytatora.
class Wezel {
  final String? nazwa;
  const Wezel({this.nazwa});
}
```

```yaml
# Plik: wizytator_annotation/pubspec.yaml
name: wizytator_annotation
publish_to: none
environment:
  sdk: ^3.14.0
```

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
  test: ^1.25.0
```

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
```

Generator zależy od pakietu adnotacji, bo nazwa `GenerujWizytatora` pojawia się w jego kodzie jako argument typu (sekcja 2). Nie oznacza to, że generator *tworzy* obiekty adnotacji — w czasie generowania adnotacja istnieje tylko jako stała w modelu analizatora (`DartObject`), nie jako obiekt Darta.

---

## 2. `GeneratorForAnnotation`

```dart
// Plik: wizytator_gen/lib/src/generator.dart
import 'package:analyzer/dart/element/element.dart';
import 'package:build/build.dart';
import 'package:source_gen/source_gen.dart';
import 'package:wizytator_annotation/wizytator_annotation.dart';

const _wezel = TypeChecker.typeNamed(Wezel, inPackage: 'wizytator_annotation');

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
    final tryb = annotation.read('tryb').objectValue.variable!.name!;
    final baza = element.name!;

    // Wszystkie konkretne podtypy z tej samej biblioteki (sealed to gwarantuje).
    final wezly = [
      for (final c in element.library.classes)
        if (!c.isAbstract &&
            c.allSupertypes.any((t) => t.element == element))
          (klasa: c.name!, metoda: '$przedrostek${_nazwaWezla(c)}'),
    ];
    if (wezly.isEmpty) {
      throw InvalidGenerationSource(
        'Klasa $baza nie ma żadnych konkretnych podklas.',
        element: element,
      );
    }

    final b = StringBuffer()
      ..writeln('abstract interface class ${baza}Wizytator<R> {');
    for (final w in wezly) {
      b.writeln('  R ${w.metoda}(${w.klasa} wezel);');
    }
    b.writeln('}');

    if (tryb == 'zDomyslna') {
      b
        ..writeln()
        ..writeln('abstract class ${baza}WizytatorDomyslny<R>')
        ..writeln('    implements ${baza}Wizytator<R> {')
        ..writeln('  R domyslnie($baza wezel);');
      for (final w in wezly) {
        b
          ..writeln()
          ..writeln('  @override')
          ..writeln('  R ${w.metoda}(${w.klasa} wezel) => domyslnie(wezel);');
      }
      b.writeln('}');
    }

    b
      ..writeln()
      ..writeln('extension ${baza}Akceptuj on $baza {')
      ..writeln('  R akceptuj<R>(${baza}Wizytator<R> w) => switch (this) {');
    for (final w in wezly) {
      b.writeln('    final ${w.klasa} x => w.${w.metoda}(x),');
    }
    b
      ..writeln('  };')
      ..writeln('}');
    return b.toString();
  }

  /// Nazwa z `@Wezel(nazwa: ...)` albo nazwa klasy.
  String _nazwaWezla(ClassElement klasa) {
    final adnotacja = _wezel.firstAnnotationOf(klasa);
    // peek zwraca null, gdy pola nie ma albo ma wartość null.
    return ConstantReader(adnotacja).peek('nazwa')?.stringValue ?? klasa.name!;
  }
}
```

Jak to działa:

- `GeneratorForAnnotation<T>.generate` przegląda bibliotekę wejściową (`LibraryReader`) i dla **każdego** elementu najwyższego poziomu oznaczonego adnotacją typu `T` woła `generateForAnnotatedElement`. Wyniki z wielu elementów skleja pustą linią. Zwrócenie pustego napisu albo `null` oznacza „nic do dodania”.
- `element` to element analizatora: klasa, funkcja, zmienna najwyższego poziomu, enum… Generator **musi** sprawdzić rodzaj, bo adnotację da się postawić na czymkolwiek.
- `annotation` to `ConstantReader` nad *wartością* adnotacji (sekcja 5).
- Dlaczego `sealed` i `element.library.classes`? Klasę zapieczętowaną wolno rozszerzać **tylko w jej własnej bibliotece** (w tym w jej plikach `part`), więc lista podklas widziana przez generator jest pełna. Analizator to egzekwuje:

```console
$ dart analyze lib/obce.dart
  error - obce.dart:3:23 - The class 'Wyrazenie' can't be extended, implemented, or mixed in outside of its library because it's a sealed class. - invalid_use_of_type_outside_library
```

- `c.allSupertypes.any((t) => t.element == element)` łapie także podklasy pośrednie (np. przez zapieczętowaną `Ksztalt extends Polecenie`), a `!c.isAbstract` odrzuca klasy abstrakcyjne — klasy `sealed` są w analizatorze abstrakcyjne, więc pośrednie poziomy hierarchii nie dostają własnej metody.

### `inPackage` — dlaczego to ważne

`T` w `GeneratorForAnnotation<T>` jest zamieniany na `TypeChecker.typeNamed(T, inPackage: ..., inSdk: ...)`. Ten `TypeChecker` porównuje **nazwę** klasy adnotacji (z `T.toString()`), a pakiet — tylko jeśli go podasz. Do 3.x `source_gen` używał `dart:mirrors` (`TypeChecker.fromRuntime`), co blokowało kompilację builderów do AOT; w 4.0.0 usunięto `fromRuntime`, a nowy mechanizm opiera się na nazwie.

Eksperyment: w aplikacji ktoś ma własną klasę o tej samej nazwie.

```dart
// Plik: app/lib/podrobka.dart
part 'podrobka.g.dart';

/// Własna klasa o tej samej nazwie co adnotacja z wizytator_annotation.
class GenerujWizytatora {
  const GenerujWizytatora();
}

@GenerujWizytatora()
sealed class Polecenie {}

class Stop extends Polecenie {}
```

Z `super(inPackage: 'wizytator_annotation')` generator ignoruje ten plik (build przechodzi, `wrote 0 outputs`). Po usunięciu `inPackage`:

```console
$ dart run build_runner build
  compiling builders/aot
  41s compiling builders/aot
  0s wizytator_gen:wizytator on 3 inputs; bin/main.dart
E wizytator_gen:wizytator on lib/podrobka.dart:
  FormatException: Class GenerujWizytatora does not have field "przedrostek".
  Fields: 
    - hashCode
    - runtimeType
  0s wizytator_gen:wizytator on 3 inputs: 1 output, 2 no-op
  ...
  Failed to build with build_runner/aot in 43s; wrote 2 outputs.
```

Generator wziął obcą klasę za swoją adnotację. Tu skończyło się głośnym błędem; gdyby obca klasa miała pole `przedrostek`, wygenerowałby kod po cichu. **Zawsze podawaj `inPackage`** (albo `inSdk: true` dla adnotacji z SDK).

---

## 3. `SharedPartBuilder` i `combining_builder`

Fabryka i rejestracja domyślnego wariantu:

```dart
// Plik: wizytator_gen/lib/builder.dart (fragment)
import 'package:build/build.dart';
import 'package:source_gen/source_gen.dart';

import 'src/generator.dart';

/// Domyślny: fragment do wspólnego pliku .g.dart (sklejanego przez
/// source_gen:combining_builder).
Builder wizytatorBuilder(BuilderOptions options) =>
    SharedPartBuilder([WizytatorGenerator()], 'wizytator');
```

```yaml
# Plik: wizytator_gen/build.yaml (fragment)
builders:
  wizytator:
    import: "package:wizytator_gen/builder.dart"
    builder_factories: ["wizytatorBuilder"]
    build_extensions: {".dart": [".wizytator.g.part"]}
    auto_apply: dependents
    build_to: cache
    applies_builders: ["source_gen|combining_builder"]
```

`SharedPartBuilder` nie pisze `.g.dart`. Pisze **fragment** `<plik>.<partId>.g.part` do cache (`build_to: cache`), a `applies_builders` dołącza do buildu `source_gen|combining_builder`, który zbiera wszystkie `*.g.part` danego pliku, skleja je, formatuje i zapisuje jako `<plik>.g.dart` w źródłach. Dzięki temu wiele generatorów (`json_serializable`, twój, `freezed` w trybie `.g.dart`…) dzieli **jeden** plik `part` i użytkownik pisze jedną dyrektywę `part 'x.g.dart';`.

Użycie:

```dart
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

```console
$ dart run build_runner build
  compiling builders/aot
  13s compiling builders/aot
  0s wizytator_gen:wizytator on 2 inputs; bin/main.dart
  1s wizytator_gen:wizytator on 2 inputs: 1 output, 1 no-op
  0s source_gen:combining_builder on 2 inputs; bin/main.dart
  0s source_gen:combining_builder on 2 inputs: 1 output, 1 no-op
  Built with build_runner/aot in 14s; wrote 2 outputs.
$ find .dart_tool/build/generated -type f
.dart_tool/build/generated/app/lib/wyrazenie.wizytator.g.part
```

Dwa buildery, dwa wyjścia: fragment w cache i sklejony plik w źródłach.

```dart
// Plik: app/lib/wyrazenie.g.dart (wygenerowany)
// GENERATED CODE - DO NOT MODIFY BY HAND

part of 'wyrazenie.dart';

// **************************************************************************
// WizytatorGenerator
// **************************************************************************

abstract interface class WyrazenieWizytator<R> {
  R odwiedzLiczba(Liczba wezel);
  R odwiedzSuma(Suma wezel);
}

extension WyrazenieAkceptuj on Wyrazenie {
  R akceptuj<R>(WyrazenieWizytator<R> w) => switch (this) {
    final Liczba x => w.odwiedzLiczba(x),
    final Suma x => w.odwiedzSuma(x),
  };
}
```

```dart
// Plik: app/bin/main.dart
import 'package:app/wyrazenie.dart';

class Ewaluator implements WyrazenieWizytator<double> {
  @override
  double odwiedzLiczba(Liczba w) => w.wartosc;
  @override
  double odwiedzSuma(Suma w) => w.lewa.akceptuj(this) + w.prawa.akceptuj(this);
}

void main() {
  final e = Suma(Liczba(2), Suma(Liczba(3), Liczba(4)));
  print(e.akceptuj(Ewaluator()));
}
// Oczekiwane wyjście:
// 9.0
```

Po co wizytator, skoro Dart 3 ma `switch` po typach zapieczętowanych? Bo zbiera wszystkie przypadki jednej operacji (ewaluacja, wypisywanie, optymalizacja) w jednej klasie z nazwanymi metodami, a kompilator pilnuje kompletności **w miejscu implementacji**. Dodajmy węzeł `Iloczyn` i przebudujmy:

```console
$ dart analyze
Analyzing app...
  error - bin/main.dart:3:7 - Missing concrete implementation of 'WyrazenieWizytator.odwiedzIloczyn'. Try implementing the missing method, or make the class abstract. - non_abstract_class_inherits_abstract_member
1 issue found.
```

Każda operacja na AST, która nie obsługuje nowego węzła, zgłasza błąd kompilacji — dokładnie tego chcesz w parserze, który rośnie.

### Wspólny plik z kilku generatorów

Ta sama biblioteka może używać kilku generatorów `SharedPartBuilder`. Dodajmy do aplikacji `json_annotation` i `json_serializable` (szczegóły tego pakietu w module [1.2](../01-build-runner/02-gotowe-generatory.md)):

```dart
// Plik: app/lib/ustawienia.dart
import 'package:json_annotation/json_annotation.dart';
import 'package:wizytator_annotation/wizytator_annotation.dart';

part 'ustawienia.g.dart';

@GenerujWizytatora()
sealed class Ustawienie {}

@JsonSerializable()
class Rozdzielczosc extends Ustawienie {
  final int szer, wys;
  Rozdzielczosc(this.szer, this.wys);
  factory Rozdzielczosc.fromJson(Map<String, dynamic> json) =>
      _$RozdzielczoscFromJson(json);
  Map<String, dynamic> toJson() => _$RozdzielczoscToJson(this);
}
```

```console
$ dart run build_runner build
  49s compiling builders/aot
  0s wizytator_gen:wizytator on 6 inputs; bin/main.dart
  0s wizytator_gen:wizytator on 6 inputs: 3 output, 3 no-op
  0s json_serializable on 6 inputs; bin/main.dart
  0s json_serializable on 6 inputs: 1 output, 5 no-op
  0s source_gen:combining_builder on 6 inputs; bin/main.dart
  0s source_gen:combining_builder on 6 inputs: 3 output, 3 no-op
  Built with build_runner/aot in 50s; wrote 7 outputs.
$ find .dart_tool/build/generated -name "ustawienia*"
.dart_tool/build/generated/app/lib/ustawienia.json_serializable.g.part
.dart_tool/build/generated/app/lib/ustawienia.wizytator.g.part
```

```dart
// Plik: app/lib/ustawienia.g.dart (wygenerowany)
// GENERATED CODE - DO NOT MODIFY BY HAND

part of 'ustawienia.dart';

// **************************************************************************
// JsonSerializableGenerator
// **************************************************************************

Rozdzielczosc _$RozdzielczoscFromJson(Map<String, dynamic> json) =>
    Rozdzielczosc((json['szer'] as num).toInt(), (json['wys'] as num).toInt());

Map<String, dynamic> _$RozdzielczoscToJson(Rozdzielczosc instance) =>
    <String, dynamic>{'szer': instance.szer, 'wys': instance.wys};

// **************************************************************************
// WizytatorGenerator
// **************************************************************************

abstract interface class UstawienieWizytator<R> {
  R odwiedzRozdzielczosc(Rozdzielczosc wezel);
}

extension UstawienieAkceptuj on Ustawienie {
  R akceptuj<R>(UstawienieWizytator<R> w) => switch (this) {
    final Rozdzielczosc x => w.odwiedzRozdzielczosc(x),
  };
}
```

Sekcje są posortowane według nazw fragmentów (`json_serializable` przed `wizytator`), a nagłówek każdej to nazwa klasy generatora. Konwencja `_$Nazwa` w kodzie `json_serializable` nie jest przypadkowa: plik `part` widzi prywatne nazwy biblioteki, a przedrostek `_$` praktycznie wyklucza kolizję z kodem użytkownika. Twój generator też powinien tak nazywać prywatne pomocnicze deklaracje.

> **Pułapka:** `partId` (drugi argument `SharedPartBuilder`) musi być unikalny w całym buildzie i może zawierać tylko litery, cyfry, `_` i `.`. Dwa generatory z tym samym `partId` nadpiszą sobie fragmenty.

---

## 4. `PartBuilder` i `LibraryBuilder`

Ten sam generator można opakować w dwa inne buildery:

```dart
// Plik: wizytator_gen/lib/builder.dart (dalszy ciąg)
/// Wariant: własny plik `part` o rozszerzeniu .wizytator.dart.
Builder wizytatorPartBuilder(BuilderOptions options) =>
    PartBuilder([WizytatorGenerator()], '.wizytator.dart');

/// Wariant: osobna biblioteka .wizytator.dart.
Builder wizytatorLibraryBuilder(BuilderOptions options) => LibraryBuilder(
  _ZImportemZrodla(WizytatorGenerator()),
  generatedExtension: '.wizytator.dart',
);

/// Osobna biblioteka nie widzi deklaracji z wejścia — trzeba je zaimportować.
class _ZImportemZrodla extends Generator {
  final Generator wewnetrzny;
  _ZImportemZrodla(this.wewnetrzny);

  @override
  Future<String?> generate(LibraryReader library, BuildStep buildStep) async {
    final kod = await wewnetrzny.generate(library, buildStep);
    if (kod == null || kod.isEmpty) return null;
    return "import '${library.element.uri}';\n\n$kod";
  }
}
```

```yaml
# Plik: wizytator_gen/build.yaml (dalszy ciąg)
  wizytator_part:
    import: "package:wizytator_gen/builder.dart"
    builder_factories: ["wizytatorPartBuilder"]
    build_extensions: {".dart": [".wizytator.dart"]}
    auto_apply: none
    build_to: source
  wizytator_library:
    import: "package:wizytator_gen/builder.dart"
    builder_factories: ["wizytatorLibraryBuilder"]
    build_extensions: {".dart": [".wizytator.dart"]}
    auto_apply: none
    build_to: source
```

`auto_apply: none` — warianty trzeba włączyć jawnie. W osobnym pakiecie `app2` (kopia `wyrazenie.dart` i `main.dart`) wyłączamy domyślny i włączamy `PartBuilder`:

```yaml
# Plik: app2/build.yaml
targets:
  $default:
    builders:
      wizytator_gen:wizytator:
        enabled: false
      wizytator_gen:wizytator_part:
        enabled: true
```

Plik źródłowy deklaruje `part 'wyrazenie.wizytator.dart';` zamiast `.g.dart`. Wynik:

```dart
// Plik: app2/lib/wyrazenie.wizytator.dart (wygenerowany przez PartBuilder)
// GENERATED CODE - DO NOT MODIFY BY HAND
// dart format width=80

part of 'wyrazenie.dart';

// **************************************************************************
// WizytatorGenerator
// **************************************************************************

abstract interface class WyrazenieWizytator<R> {
  R odwiedzLiczba(Liczba wezel);
  R odwiedzSuma(Suma wezel);
}

extension WyrazenieAkceptuj on Wyrazenie {
  R akceptuj<R>(WyrazenieWizytator<R> w) => switch (this) {
    final Liczba x => w.odwiedzLiczba(x),
    final Suma x => w.odwiedzSuma(x),
  };
}
```

Bez dyrektywy `part` w źródle `PartBuilder` nie zapisze pliku i tylko ostrzeże:

```console
$ dart run build_runner build
  0s wizytator_gen:wizytator_part on 2 inputs; bin/main.dart
W wizytator_gen:wizytator_part on lib/wyrazenie.dart:
  wyrazenie.wizytator.dart must be included as a part directive in the input library with:
      part 'wyrazenie.wizytator.dart';
  0s wizytator_gen:wizytator_part on 2 inputs: 1 skipped, 1 no-op
  Built with build_runner/aot in 0s; wrote 0 outputs.
```

Build „się udał”, a program się nie skompiluje — warto o tym pamiętać w CI.

`LibraryBuilder` produkuje **samodzielną bibliotekę**. Pierwsza wersja (z gołym `WizytatorGenerator()`) wygenerowała ten sam kod bez `part of` — i bez importu:

```console
$ dart analyze lib
Analyzing lib...

  error - wyrazenie.wizytator.dart:9:19 - Undefined class 'Liczba'. Try changing the name to the name of an existing class, or creating a class with the name 'Liczba'. - undefined_class
  error - wyrazenie.wizytator.dart:10:17 - Undefined class 'Suma'. Try changing the name to the name of an existing class, or creating a class with the name 'Suma'. - undefined_class
```

Dlatego w wariancie bibliotecznym generator jest opakowany w `_ZImportemZrodla`, który dopisuje import wejścia. Wynik:

```dart nocheck
// Plik: app2/lib/wyrazenie.wizytator.dart (wygenerowany przez LibraryBuilder, początek)
// GENERATED CODE - DO NOT MODIFY BY HAND
// dart format width=80

// **************************************************************************
// Generator: _ZImportemZrodla
// **************************************************************************

import 'package:app2/wyrazenie.dart';

abstract interface class WyrazenieWizytator<R> {
  R odwiedzLiczba(Liczba wezel);
  R odwiedzSuma(Suma wezel);
// ... reszta jak wyżej
```

Użytkownik musi teraz importować dwie biblioteki (`wyrazenie.dart` i `wyrazenie.wizytator.dart`); po tej zmianie `bin/main.dart` w `app2` wypisuje `9.0`.

| | `SharedPartBuilder` | `PartBuilder` | `LibraryBuilder` |
|-|---------------------|---------------|------------------|
| plik wynikowy | wspólny `x.g.dart` (przez `combining_builder`) | własny `x.<ext>` jako `part` | własna biblioteka `x.<ext>` |
| dyrektywa w źródle | `part 'x.g.dart';` | `part 'x.<ext>';` | brak; `import` u użytkownika |
| prywatne nazwy wejścia | widzi | widzi | **nie widzi** |
| importy w wyniku | niemożliwe (części nie mają importów) | niemożliwe | możliwe i konieczne |
| kilka generatorów, jeden plik | tak | nie | nie |
| kiedy | domyślny wybór dla generatorów „dopisujących” do klasy | gdy wynik ma być osobno widoczny (np. inny `build_to`, osobne ignorowanie w lintach) | kod niezależny od prywatnych nazw: rejestry, fabryki, wiązania używane z wielu miejsc |

> **Pułapka:** część (`part`) nie może mieć własnych importów — wszystkie typy, których używa wygenerowany kod, musi zaimportować *plik źródłowy użytkownika*. Jeśli generator emituje np. `ByteData`, użytkownik musi mieć `import 'dart:typed_data';`, nawet jeśli sam go nie używa. Udokumentuj to albo sprawdzaj importy biblioteki w generatorze (`element.library` zna swoje importy — moduł [2.4](04-analyzer-elementy.md)) i zgłaszaj czytelny błąd. Eksperymentalne „części z importami” (`enhanced-parts`) nie są włączone w stabilnym Darcie 3.14.

---

## 5. `ConstantReader`: czytanie argumentów adnotacji

Adnotacja to wyrażenie stałe. Analizator oblicza je do `DartObject`, a `ConstantReader` daje wygodne API:

| Metoda | Działanie |
|--------|-----------|
| `read('pole')` | pole obiektu (także z nadklas); brak pola → `FormatException` |
| `peek('pole')` | jak `read`, ale `null`, gdy pola nie ma **albo ma wartość `null`** |
| `isNull`, `isString`, `isInt`, `isList`, `isType`… | sprawdzenie rodzaju wartości |
| `stringValue`, `intValue`, `boolValue`, `listValue`, `typeValue`… | wartość; zły rodzaj → `FormatException` |
| `objectValue` | surowy `DartObject` (np. `.variable` dla stałej enuma, `.type`) |
| `literalValue` | wartość dla literałów (`String`, `int`, `bool`, `null`…) jako `Object?` |
| `revive()` | jak odtworzyć tę stałą w kodzie: `source` (URI#nazwa), `accessor`, argumenty |
| `instanceOf(TypeChecker)` | czy wartość jest instancją danego typu |

Pole, którego użytkownik nie podał, i tak ma wartość — domyślną z konstruktora. `annotation.read('przedrostek')` dla `@GenerujWizytatora()` zwraca `'odwiedz'`.

Wartość enuma czyta się przez `objectValue.variable` (stała `TrybWizytatora.zDomyslna` jest zmienną statyczną enuma) albo przez pole `index`. Poniższy test (z `package:build_test`; testowanie generatorów rozwija moduł [3.1](../03-testy-i-debugowanie/01-testowanie-generatorow.md)) rozwiązuje mały kod źródłowy i wypisuje, co widać przez `ConstantReader` i `TypeChecker`:

```dart
// Plik: wizytator_gen/test/sprawdz_constant_reader_test.dart
import 'package:build/build.dart';
import 'package:build_test/build_test.dart';
import 'package:source_gen/source_gen.dart';
import 'package:test/test.dart';
import 'package:wizytator_annotation/wizytator_annotation.dart';

void main() {
  test('ConstantReader i TypeChecker', () async {
    final wynik = <String>[];
    await resolveSources(
      {
        'wizytator_annotation|lib/wizytator_annotation.dart':
            useAssetReader,
        'app|lib/a.dart': '''
import 'package:wizytator_annotation/wizytator_annotation.dart';

@GenerujWizytatora(przedrostek: 'na', tryb: TrybWizytatora.zDomyslna)
sealed class A {}

@Wezel()
class B extends A {}
''',
      },
      (resolver) async {
        final lib = await resolver.libraryFor(
          AssetId('app', 'lib/a.dart'),
        );
        final a = lib.getClass('A')!;
        final b = lib.getClass('B')!;

        const poTypie = TypeChecker.typeNamed(
          GenerujWizytatora,
          inPackage: 'wizytator_annotation',
        );
        const poNapisie = TypeChecker.typeNamedLiterally(
          'GenerujWizytatora',
          inPackage: 'wizytator_annotation',
        );
        const poUrl = TypeChecker.fromUrl(
          'package:wizytator_annotation/wizytator_annotation.dart'
          '#GenerujWizytatora',
        );
        for (final c in [poTypie, poNapisie, poUrl]) {
          wynik.add('$c: ${c.hasAnnotationOf(a)} ${c.hasAnnotationOf(b)}');
        }

        final r = ConstantReader(poTypie.firstAnnotationOf(a));
        wynik.add('przedrostek: ${r.read('przedrostek').stringValue}');
        final tryb = r.read('tryb');
        wynik.add('tryb.variable: ${tryb.objectValue.variable?.name}');
        wynik.add('tryb.index: ${tryb.read('index').intValue}');
        wynik.add('peek(nieMa): ${r.peek('nieMa')}');

        final rev = r.revive();
        wynik.add('revive.source: ${rev.source}');
        wynik.add('revive.accessor: "${rev.accessor}"');
        wynik.add('revive.named: ${rev.namedArguments.keys.toList()}');

        const wezel = TypeChecker.typeNamed(
          Wezel,
          inPackage: 'wizytator_annotation',
        );
        final w = ConstantReader(wezel.firstAnnotationOf(b));
        final nazwa = w.peek('nazwa');
        wynik.add('nazwa: $nazwa, read.isNull: ${w.read('nazwa').isNull}');
      },
    );
    wynik.forEach(print);
  });
}
// Oczekiwane wyjście (dart test -r expanded):
// 00:00 +0: loading test/sprawdz_constant_reader_test.dart
// 00:00 +0: ConstantReader i TypeChecker
// wizytator_annotation#GenerujWizytatora: true false
// wizytator_annotation#GenerujWizytatora: true false
// asset:wizytator_annotation/lib/wizytator_annotation.dart#GenerujWizytatora: true false
// przedrostek: na
// tryb.variable: zDomyslna
// tryb.index: 1
// peek(nieMa): null
// revive.source: asset:wizytator_annotation/lib/wizytator_annotation.dart#GenerujWizytatora
// revive.accessor: ""
// revive.named: [przedrostek, tryb]
// nazwa: null, read.isNull: true
// 00:01 +1: All tests passed!
```

Wyniki zbieramy do listy i wypisujemy na końcu, bo `print` wywołany wewnątrz akcji `resolveSources` nie pojawił się na wyjściu testu (`build_test` przechwytuje go w swojej strefie). Wnioski:

- `peek('nazwa')` przy `@Wezel()` zwraca `null`, bo wartość pola to `null` — stąd jednolinijkowe `peek('nazwa')?.stringValue ?? klasa.name!` w generatorze. `read('nazwa')` zwraca czytnik z `isNull == true`, a `stringValue` na nim rzuca wyjątek (ćwiczenie 2).
- `revive()` mówi, *jak* odtworzyć stałą w kodzie: wywołanie konstruktora (`accessor` pusty = konstruktor domyślny) z argumentami nazwanymi. Przydaje się, gdy generator ma przepisać do wyniku wartość podaną przez użytkownika, np. obiekt konfiguracji czy stałą enuma (`accessor` wskazałby wtedy nazwę stałej). URI ma schemat `asset:` — `fromUrl` i `revive` normalizują `package:` do tej postaci.

---

## 6. `TypeChecker`: szukanie adnotacji i typów

`TypeChecker` odpowiada na pytania „czy ten element ma adnotację typu X” i „czy ten typ to X”:

| Konstruktor | Dopasowanie | Uwagi |
|-------------|-------------|-------|
| `TypeChecker.typeNamed(Wezel, inPackage: 'p')` | nazwa z `Type` + pakiet | zalecany; generator zależy od pakietu z typem |
| `TypeChecker.typeNamedLiterally('Wezel', inPackage: 'p')` | nazwa jako napis | gdy generator **nie** chce zależeć od pakietu z typem (od 4.1.0) |
| `TypeChecker.fromUrl('package:p/p.dart#Wezel')` | dokładna biblioteka deklarująca | wrażliwy na przeniesienie klasy do innego pliku w `src/` |
| `TypeChecker.fromStatic(dartType)` | konkretny `DartType` z analizatora | gdy typ masz już z modelu |
| `TypeChecker.any([...])` | którykolwiek z listy | np. dwie wersje adnotacji |
| ~~`TypeChecker.fromRuntime(Wezel)`~~ | — | **usunięte w 4.0.0** (używało `dart:mirrors`) |

Najczęstsze metody: `hasAnnotationOf(element)`, `firstAnnotationOf(element)` (zwraca `DartObject?`), `annotationsOf(element)`, `isExactlyType(dartType)`, `isAssignableFromType(dartType)`, `isSuperTypeOf(dartType)`. Wariant `...Exact` (`firstAnnotationOfExact`) nie akceptuje podklas adnotacji.

> **Pułapka:** `typeNamed` porównuje `Type.toString()` klasy w działającym builderze. Kompilacja builderów z `--obfuscate` zmieniłaby nazwy — `build_runner` tego nie robi, ale nie kombinuj z własnymi skryptami kompilującymi generator.

---

## 7. Rozbudowany przykład: tryby, nazwy węzłów, `part`

Pełny generator z sekcji 2 obsługuje już `tryb: TrybWizytatora.zDomyslna`, `@Wezel(nazwa: ...)` i hierarchie wielopoziomowe. Biblioteka z poleceniami rysowania, podzielona na dwa pliki:

```dart
// Plik: app/lib/polecenia.dart
import 'package:wizytator_annotation/wizytator_annotation.dart';

part 'polecenia.g.dart';
part 'polecenia_ksztalty.dart';

@GenerujWizytatora(przedrostek: 'na', tryb: TrybWizytatora.zDomyslna)
sealed class Polecenie {}

/// Pośrednia, też zapieczętowana — sama nie dostaje metody.
sealed class Ksztalt extends Polecenie {}

class Wyczysc extends Polecenie {}

@Wezel(nazwa: 'UstawKolor')
class Kolor extends Polecenie {
  final int argb;
  Kolor(this.argb);
}
```

```dart
// Plik: app/lib/polecenia_ksztalty.dart
part of 'polecenia.dart';

class Prostokat extends Ksztalt {
  final double x, y, w, h;
  Prostokat(this.x, this.y, this.w, this.h);
}

class Kolo extends Ksztalt {
  final double x, y, r;
  Kolo(this.x, this.y, this.r);
}
```

`element.library.classes` obejmuje klasy ze wszystkich części biblioteki, więc węzły z `polecenia_ksztalty.dart` też trafiają do wizytatora:

```dart
// Plik: app/lib/polecenia.g.dart (wygenerowany)
// GENERATED CODE - DO NOT MODIFY BY HAND

part of 'polecenia.dart';

// **************************************************************************
// WizytatorGenerator
// **************************************************************************

abstract interface class PolecenieWizytator<R> {
  R naWyczysc(Wyczysc wezel);
  R naUstawKolor(Kolor wezel);
  R naProstokat(Prostokat wezel);
  R naKolo(Kolo wezel);
}

abstract class PolecenieWizytatorDomyslny<R> implements PolecenieWizytator<R> {
  R domyslnie(Polecenie wezel);

  @override
  R naWyczysc(Wyczysc wezel) => domyslnie(wezel);

  @override
  R naUstawKolor(Kolor wezel) => domyslnie(wezel);

  @override
  R naProstokat(Prostokat wezel) => domyslnie(wezel);

  @override
  R naKolo(Kolo wezel) => domyslnie(wezel);
}

extension PolecenieAkceptuj on Polecenie {
  R akceptuj<R>(PolecenieWizytator<R> w) => switch (this) {
    final Wyczysc x => w.naWyczysc(x),
    final Kolor x => w.naUstawKolor(x),
    final Prostokat x => w.naProstokat(x),
    final Kolo x => w.naKolo(x),
  };
}
```

Generator wypisał nagłówek klasy w dwóch liniach, a w pliku jest jedna: `SharedPartBuilder` formatuje wynik przez `dart_style`, więc nie musisz dbać o wcięcia (ale kod musi być składniowo poprawny — inaczej formatowanie się nie uda).

```dart
// Plik: app/bin/polecenia.dart
import 'package:app/polecenia.dart';

/// Liczy tylko kształty; resztę obsługuje `domyslnie`.
class LicznikKsztaltow extends PolecenieWizytatorDomyslny<int> {
  @override
  int domyslnie(Polecenie wezel) => 0;
  @override
  int naProstokat(Prostokat wezel) => 1;
  @override
  int naKolo(Kolo wezel) => 1;
}

void main() {
  final lista = <Polecenie>[
    Wyczysc(),
    Kolor(0xFF00FF00),
    Prostokat(0, 0, 10, 10),
    Kolo(5, 5, 2),
  ];
  final licznik = LicznikKsztaltow();
  print(lista.map((p) => p.akceptuj(licznik)).toList());
  print(lista.fold<int>(0, (s, p) => s + p.akceptuj(licznik)));
}
// Oczekiwane wyjście:
// [0, 0, 1, 1]
// 2
```

Wizytator z domyślną implementacją świadomie rezygnuje z części bezpieczeństwa: nowy węzeł trafi do `domyslnie` bez błędu kompilacji. To dobry wybór dla przebiegów „interesują mnie tylko niektóre węzły” (zbieranie identyfikatorów, liczenie), zły dla ewaluatora.

> **W aplikacji graficznej:** ten sam generator obsłuży zarówno AST wyrażeń (np. formuł w arkuszu czy parametrów shaderów), jak i listę poleceń rysowania, którą backend przygotowuje dla warstwy renderującej. Rozdział „jeden przebieg = jedna klasa wizytatora” dobrze się profiluje: w profilu CPU widzisz `RasteryzatorWizytator.naProstokat`, a nie anonimowe ramię wielkiego `switch`.

---

## 8. Błędy: `InvalidGenerationSource`

Generator ma dwóch odbiorców błędów: siebie (błąd w generatorze — zwykły wyjątek) i użytkownika (zły kod źródłowy). Dla drugiego przypadku jest `InvalidGenerationSource` (alias `InvalidGenerationSourceError` to `typedef` tej samej klasy, zachowany dla zgodności). Konstruktor przyjmuje komunikat, opcjonalny `todo` i jedno z: `element`, `elementDirective`, `fragment`, `node` — z nich wyliczana jest pozycja.

Klasa `abstract` (nie `sealed`) z adnotacją:

```dart
// Plik: app/lib/figura.dart
import 'package:wizytator_annotation/wizytator_annotation.dart';

part 'figura.g.dart';

@GenerujWizytatora()
abstract class Figura {}

@GenerujWizytatora()
sealed class Pusta {}

class Kolo extends Figura {}
```

```console
$ dart run build_runner build
  compiling builders/aot
E wizytator_gen:wizytator on lib/figura.dart:
  @GenerujWizytatora wymaga klasy sealed.
  package:app/figura.dart:6:16
    ╷
  6 │ abstract class Figura {}
    │                ^^^^^^
    ╵
  Failed to build with build_runner/aot in 34s; wrote 7 outputs.
$ echo $?
1
```

Po zmianie `abstract` na `sealed`:

```console
$ dart run build_runner build
E wizytator_gen:wizytator on lib/figura.dart:
  Klasa Pusta nie ma żadnych konkretnych podklas.
  package:app/figura.dart:9:14
    ╷
  9 │ sealed class Pusta {}
    │              ^^^^^
    ╵
  Failed to build with build_runner/aot in 0s; wrote 0 outputs.
```

Trzy obserwacje:

1. Pozycja (`plik:linia:kolumna`) i podkreślenie nazwy pochodzą z `element:` — bez niego użytkownik dostaje sam komunikat. W terminalu ścieżki są klikalne.
2. **Pierwszy** wyjątek przerywa generowanie dla całej biblioteki — błąd w `Pusta` pojawił się dopiero po poprawieniu `Figura`. Jeśli chcesz zgłosić wszystkie problemy naraz, zbierz je i rzuć jeden wyjątek (albo loguj `log.severe` dla każdego i rzuć na końcu).
3. Parametr `todo` w `source_gen` 4.3.1 **nie jest wypisywany** (`toString()` używa tylko komunikatu i pozycji). Wskazówkę naprawy umieść w samym komunikacie.

Błąd „techniczny”, np. `FormatException` z `ConstantReader`, nie ma pozycji (ćwiczenie 2). Dlatego warto walidować wejście wcześnie i zamieniać takie problemy na `InvalidGenerationSource`.

## Ściągawka

| Element | W `source_gen` 4.3.1 | Na co uważać |
|---------|----------------------|--------------|
| generator dla adnotacji | `GeneratorForAnnotation<T>` + `generateForAnnotatedElement` | bez `inPackage` dopasowanie jest **tylko po nazwie** klasy |
| wspólny `.g.dart` | `SharedPartBuilder(generatory, 'partId')` + `source_gen:combining_builder` | wynik pośredni `.g.part` w cache; sklejaniem zajmuje się osobny builder |
| własny `part` | `PartBuilder(generatory, '.x.dart')` | bez dyrektywy `part` tylko ostrzeżenie i brak pliku |
| osobna biblioteka | `LibraryBuilder(generator, generatedExtension: ...)` | brak dostępu do prywatnych nazw, importy dopisujesz sam |
| argumenty adnotacji | `ConstantReader`: `read`, `peek`, `isNull`, `objectValue`, `revive` | `read` na brakującym polu rzuca `FormatException` |
| szukanie adnotacji | `TypeChecker.typeNamed` / `typeNamedLiterally` / `fromUrl` / `any` | `TypeChecker.fromRuntime` **usunięto** w 4.0.0 |
| błąd użytkownika | `throw InvalidGenerationSource(msg, element: e)` | parametr `todo` nie trafia do komunikatu |

---

## Podsumowanie

1. Generator z adnotacjami to dwa pakiety: lekki pakiet adnotacji (`dependencies` użytkownika) i generator z `analyzer`/`source_gen` (`dev_dependencies`).
2. `GeneratorForAnnotation<T>` znajduje elementy najwyższego poziomu z adnotacją `T` i woła `generateForAnnotatedElement` dla każdego. Zawsze podawaj `inPackage`, bo dopasowanie odbywa się po nazwie.
3. `SharedPartBuilder` pisze fragment `.g.part` do cache, a `source_gen:combining_builder` skleja fragmenty wszystkich generatorów w jeden sformatowany `.g.dart`. `PartBuilder` daje własny plik `part`, `LibraryBuilder` — osobną bibliotekę bez dostępu do prywatnych nazw i z importami dopisanymi przez generator.
4. Klasa `sealed` gwarantuje, że wszystkie podklasy są w tej samej bibliotece, więc generator widzi pełną hierarchię (także w plikach `part`).
5. `ConstantReader`: `read` rzuca przy braku pola, `peek` zwraca `null` także dla wartości `null`; enum czytasz przez `objectValue.variable` albo `index`; `revive()` mówi, jak odtworzyć stałą w kodzie.
6. `TypeChecker.typeNamed`/`typeNamedLiterally`/`fromUrl`/`any` zastąpiły usunięte w 4.0.0 `fromRuntime`.
7. Błędy użytkownika zgłaszaj przez `InvalidGenerationSource(..., element: e)` — dostaje pozycję i podkreślenie. Pierwszy wyjątek przerywa generowanie biblioteki, a `todo` nie jest wyświetlane.

---

## Ćwiczenia

### Ćwiczenie 1: Hierarchia instrukcji (Przewidź wynik)

Generator z sekcji 2 dostaje taki plik:

```dart nocheck
import 'package:wizytator_annotation/wizytator_annotation.dart';

part 'instr.g.dart';

@GenerujWizytatora(przedrostek: 'przy')
sealed class Instr {}

abstract class Skok extends Instr {}

class SkokBezwarunkowy extends Skok {}

@Wezel()
class Nop extends Instr {}

sealed class Arytm extends Instr {}

@Wezel(nazwa: 'Plus')
class Dodaj extends Arytm {}
```

Jakie metody będzie miał `InstrWizytator<R>`? Czy `dart analyze` przejdzie bez błędów?

<details><summary>Odpowiedź</summary>

Build się udaje, a interfejs ma trzy metody (`Skok` i `Arytm` są abstrakcyjne, więc pominięte; `@Wezel()` bez nazwy zostawia nazwę klasy):

```dart nocheck
abstract interface class InstrWizytator<R> {
  R przySkokBezwarunkowy(SkokBezwarunkowy wezel);
  R przyNop(Nop wezel);
  R przyPlus(Dodaj wezel);
}
```

Ale analizator zgłasza błąd w wygenerowanym kodzie:

```console
$ dart analyze
Analyzing app...
  error - lib/instr.g.dart:16:41 - The type 'Instr' isn't exhaustively matched by the switch cases since it doesn't match the pattern 'Skok()'. Try adding a wildcard pattern or cases that match 'Skok()'. - non_exhaustive_switch_expression
1 issue found.
```

`Skok` jest abstrakcyjny, ale **nie** zapieczętowany — inna biblioteka może go rozszerzyć (zakaz dotyczy tylko bezpośredniego rozszerzania klasy `sealed`). Kompilator nie może więc uznać, że `SkokBezwarunkowy` wyczerpuje `Skok`. Poprawka w kodzie użytkownika: `sealed class Skok`. Poprawka w generatorze — ćwiczenie 4.

</details>

### Ćwiczenie 2: Nazwa węzła (Znajdź błąd)

Ktoś napisał `_nazwaWezla` tak:

```dart nocheck
String _nazwaWezla(ClassElement klasa) {
  final adnotacja = _wezel.firstAnnotationOf(klasa);
  if (adnotacja == null) return klasa.name!;
  return ConstantReader(adnotacja).read('nazwa').stringValue;
}
```

Dla `@Wezel(nazwa: 'Plus')` działa. Co się stanie dla `@Wezel()` i dlaczego komunikat jest tak mało pomocny?

<details><summary>Odpowiedź</summary>

```console
$ dart run build_runner build
  compiling builders/aot
E wizytator_gen:wizytator on lib/instr.dart:
  FormatException: Not an instance of String.
  Failed to build with build_runner/aot in 39s; wrote 7 outputs.
```

`@Wezel()` ma pole `nazwa` o wartości `null`. `read('nazwa')` zwraca czytnik z `isNull == true`, a `stringValue` na nim rzuca `FormatException`. To wyjątek „techniczny”, bez elementu — więc bez pliku, linii i podkreślenia; użytkownik nie wie, którą klasę poprawić.

Poprawnie — `peek` zwraca `null` zarówno dla brakującego pola, jak i dla wartości `null`, a `ConstantReader(null)` jest bezpieczny:

```dart nocheck
String _nazwaWezla(ClassElement klasa) {
  final adnotacja = _wezel.firstAnnotationOf(klasa);
  return ConstantReader(adnotacja).peek('nazwa')?.stringValue ?? klasa.name!;
}
```

Gdyby `nazwa` mogła mieć zły typ, sprawdź `isString` i rzuć `InvalidGenerationSource(..., element: klasa)`.

</details>

### Ćwiczenie 3: Ręczne przeglądanie metadanych (Przepisz idiomatycznie)

Ta wersja działa (zweryfikowana — daje ten sam wynik co wersja z sekcji 2), ale przepisz ją z użyciem `TypeChecker` i `ConstantReader`. Wskaż, jakie dwa błędy w niej czyhają.

```dart nocheck
String _nazwaWezla(ClassElement klasa) {
  for (final a in klasa.metadata.annotations) {
    final konstruktor = a.element;
    if (konstruktor is ConstructorElement &&
        konstruktor.enclosingElement.name == 'Wezel') {
      final nazwa = a.computeConstantValue()?.getField('nazwa');
      if (nazwa != null && !nazwa.isNull) return nazwa.toStringValue()!;
    }
  }
  return klasa.name!;
}
```

<details><summary>Rozwiązanie referencyjne</summary>

```dart nocheck
const _wezel = TypeChecker.typeNamed(Wezel, inPackage: 'wizytator_annotation');

String _nazwaWezla(ClassElement klasa) {
  final adnotacja = _wezel.firstAnnotationOf(klasa);
  // peek zwraca null, gdy pola nie ma albo ma wartość null.
  return ConstantReader(adnotacja).peek('nazwa')?.stringValue ?? klasa.name!;
}
```

Problemy wersji ręcznej:

1. Porównanie samej nazwy (`== 'Wezel'`) to ten sam błąd co brak `inPackage` z sekcji 2 — dowolna klasa `Wezel` z dowolnego pakietu zostanie uznana za adnotację.
2. Sprawdzanie tylko `ConstructorElement` pomija adnotacje-stałe (`const wezel = Wezel();` użyte jako `@wezel` — wtedy `a.element` to getter zmiennej). `TypeChecker` patrzy na **typ obliczonej wartości**, więc obsługuje oba zapisy, a także podklasy adnotacji.

Przy okazji: `getField` nie szuka w nadklasach, a `ConstantReader.read`/`peek` — tak.

</details>

### Ćwiczenie 4: Dziura w wyczerpywalności (Zadanie)

Rozbuduj `WizytatorGenerator` tak, żeby sytuację z ćwiczenia 1 zgłaszał jako błąd **generowania**, wskazujący klasę `Skok`, zamiast produkować kod, który się nie kompiluje.

<details><summary>Rozwiązanie referencyjne</summary>

Przed zbieraniem `wezly` w `generateForAnnotatedElement`:

```dart nocheck
    // Abstrakcyjny, ale niezapieczętowany podtyp to dziura w wyczerpywalności:
    // poza biblioteką wolno go rozszerzyć, więc `switch` nie byłby pełny.
    for (final c in element.library.classes) {
      if (c.isAbstract &&
          !c.isSealed &&
          c.allSupertypes.any((t) => t.element == element)) {
        throw InvalidGenerationSource(
          'Podtyp ${c.name} klasy $baza jest abstrakcyjny, ale nie sealed.',
          element: c,
        );
      }
    }
```

Wynik dla pliku z ćwiczenia 1:

```console
$ dart run build_runner build
  compiling builders/aot
E wizytator_gen:wizytator on lib/instr.dart:
  Podtyp Skok klasy Instr jest abstrakcyjny, ale nie sealed.
  package:app/instr.dart:8:16
    ╷
  8 │ abstract class Skok extends Instr {}
    │                ^^^^
    ╵
  Failed to build with build_runner/aot in 30s; wrote 7 outputs.
```

Po zmianie na `sealed class Skok` build przechodzi, wizytator ma metody `przySkokBezwarunkowy`, `przyNop`, `przyPlus`, a `dart analyze` zgłasza `No issues found!`. Zauważ, że błąd wskazuje **podklasę** (`element: c`), a nie klasę z adnotacją — pozycja powinna prowadzić tam, gdzie trzeba coś zmienić.

Konkretne, niefinalne podklasy (np. `class Nop extends Instr`) nie są problemem: wzorzec `final Nop x` pasuje też do ich podklas z innych bibliotek.

</details>

---

**Następny moduł:** [2.4 package:analyzer w generatorze](04-analyzer-elementy.md)
**Poprzedni moduł:** [2.2 Pierwszy własny builder bez source_gen](02-pierwszy-builder.md)
