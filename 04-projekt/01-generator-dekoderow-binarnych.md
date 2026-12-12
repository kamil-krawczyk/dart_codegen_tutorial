---
id: "4.1"
title: "Projekt końcowy: generator dekoderów i enkoderów binarnych"
difficulty: "advanced"
section: "04-projekt"
prerequisites:
  - "source_gen i adnotacje"
  - "package:analyzer w generatorze"
  - "Testowanie generatorów"
  - "Debugowanie i wydajność generatorów"
---

# 4.1 Projekt końcowy: generator dekoderów i enkoderów binarnych

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [source_gen i adnotacje](../02-wlasne-generatory/03-source-gen-adnotacje.md), [package:analyzer w generatorze](../02-wlasne-generatory/04-analyzer-elementy.md), [Testowanie generatorów](../03-testy-i-debugowanie/01-testowanie-generatorow.md), [Debugowanie i wydajność generatorów](../03-testy-i-debugowanie/02-debugowanie-wydajnosc.md); `ByteData` i kolejność bajtów z modułu [10.6 samouczka języka](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/10-standard-library/06-dart-math-typed.md)
- **Cele nauki:**
  1. Zaprojektować kompletny generator: pakiet adnotacji, pakiet generatora i pakiet, który go używa.
  2. Przełożyć elementy analizatora (klasy, pola, typy, konstruktory, adnotacje) na model układu pamięci z przesunięciami i rozmiarami.
  3. Odrzucać błędne deklaracje już w czasie generowania, z komunikatem wskazującym linię i kolumnę.
  4. Przetestować generator przez `build_test`, a wygenerowany kod testami zapisu i odczytu.
  5. Zmierzyć, ile kosztuje kod generowany, pisany ręcznie i dynamiczny (interpretowany w czasie wykonania).

---

Budujemy generator `binstruct_gen`. Na klasie piszesz `@BinaryStruct()`, na polach adnotacje typów binarnych (`@U16()`, `@F32()`, `@Array(3)`). Generator wytwarza trzy rzeczy: stałą z rozmiarem w bajtach, funkcję czytającą obiekt z `ByteData` i funkcję zapisującą go z powrotem. Przykład dziedzinowy to prosty format siatki 3D: nagłówek pliku w big-endian i wierzchołki w little-endian, gotowe do wysłania do GPU.

Wszystko w tym module zostało uruchomione na Dart SDK 3.14.2 z pakietami `build` 5.0.0, `build_runner` 2.17.1, `source_gen` 4.3.1, `analyzer` 14.7.0 i `build_test` 3.5.23.

---

## 1. Cel: format siatki i co ma powstać

Aplikacja graficzna wczytuje siatkę z pliku binarnego. Format jest prosty:

| Przesunięcie | Rozmiar | Pole | Kolejność bajtów |
|--------------|---------|------|------------------|
| 0 | 4 | `magic` = `'MESH'` (`0x4D455348`) | big-endian |
| 4 | 2 | `wersja` | big-endian |
| 6 | 2 | `flagi` | big-endian |
| 8 | 4 | `liczbaWierzcholkow` | big-endian |
| 12 | 36 × n | wierzchołki | little-endian |

Wierzchołek ma 36 bajtów: pozycja (3 × `f32`), normalna (3 × `f32`), współrzędne tekstury UV (2 × `f32`) i kolor RGBA (4 × `u8`). To typowy układ bufora wierzchołków (*vertex buffer*), który backend przekazuje dalej do warstwy rysującej.

Ręczny dekoder takiego rekordu to kilkanaście wywołań `getFloat32(offset + 12, Endian.little)`, a każde przesunięcie trzeba policzyć samemu. Błąd o 4 bajty nie powoduje wyjątku. Odczytasz po prostu inne liczby. Jak taki kod pisać ręcznie, opisuje moduł [10.6](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/10-standard-library/06-dart-math-typed.md) (sekcja „`ByteData` i kolejność bajtów”). Tutaj chcemy, żeby przesunięcia liczył generator, a pomyłki w deklaracji kończyły build.

W Javie czy C# taki „opis pól” czytałaby refleksja w czasie wykonania. W Darcie `dart:mirrors` jest w 3.14 oznaczone jako przestarzałe i **nie istnieje** w kompilacji AOT. Sprawdźmy to na krótkim programie:

```dart
// Plik: m.dart
import 'dart:mirrors';

class P {
  final int x = 1;
}

void main() {
  final pola = reflectClass(P).declarations.keys.map(MirrorSystem.getName);
  print(pola.toList());
}
// Oczekiwane wyjście (dart run m.dart, JIT):
// [x, P]
```

```console
$ dart compile exe m.dart -o m
m.dart:1:8: Error: Dart library 'dart:mirrors' is not available on this platform.
import 'dart:mirrors';
       ^
Error: AOT compilation failed
Bad state: Generating AOT kernel dill failed!
```

W pakiecie z `pubspec.yaml` analizator zgłasza dodatkowo `'dart:mirrors' is deprecated and shouldn't be used` (`deprecated_member_use`). Zostają więc dwie drogi: generator kodu albo interpreter opisu pól napisany ręcznie. Porównamy obie w sekcji 9.

---

## 2. Trzy pakiety

```
m41/
  binstruct_annotation/   # adnotacje — zwykła zależność aplikacji
    pubspec.yaml
    lib/binstruct_annotation.dart
  binstruct_gen/          # generator — dev_dependency aplikacji
    pubspec.yaml
    build.yaml
    lib/builder.dart
    lib/src/uklad.dart      # analiza: elementy → przesunięcia i rozmiary
    lib/src/generator.dart  # emisja kodu
    test/generator_test.dart
  siatka/                 # pakiet używający generatora
    pubspec.yaml
    lib/kolor.dart, lib/siatka.dart (+ wygenerowane *.g.dart)
    bin/main.dart, bin/benchmark.dart
    test/siatka_test.dart
```

Podział jest taki sam jak w modułach [2.3](../02-wlasne-generatory/03-source-gen-adnotacje.md) i [2.2](../02-wlasne-generatory/02-pierwszy-builder.md). Aplikacja w czasie wykonania potrzebuje tylko lekkiego pakietu adnotacji. Generator ciągnie za sobą `analyzer` i `build`, więc trafia do `dev_dependencies`.

```yaml
# Plik: binstruct_annotation/pubspec.yaml
name: binstruct_annotation
publish_to: none
environment:
  sdk: ^3.14.0
```

```yaml
# Plik: binstruct_gen/pubspec.yaml
name: binstruct_gen
publish_to: none
environment:
  sdk: ^3.14.0
dependencies:
  analyzer: ^14.7.0
  build: ^5.0.0
  source_gen: ^4.3.1
  binstruct_annotation:
    path: ../binstruct_annotation
dev_dependencies:
  build_test: ^3.5.23
  test: ^1.25.0
```

```yaml
# Plik: binstruct_gen/build.yaml
builders:
  binstruct:
    import: "package:binstruct_gen/builder.dart"
    builder_factories: ["binstructBuilder"]
    build_extensions: {".dart": [".binstruct.g.part"]}
    auto_apply: dependents
    build_to: cache
    applies_builders: ["source_gen|combining_builder"]
```

```yaml
# Plik: siatka/pubspec.yaml
name: siatka
publish_to: none
environment:
  sdk: ^3.14.0
dependencies:
  binstruct_annotation:
    path: ../binstruct_annotation
dev_dependencies:
  build_runner: ^2.17.1
  binstruct_gen:
    path: ../binstruct_gen
  test: ^1.25.0
```

`SharedPartBuilder` zapisuje fragment `*.binstruct.g.part` do pamięci podręcznej. `combining_builder` z `source_gen` skleja fragmenty wszystkich generatorów w jeden plik `*.g.dart`. Dlatego `build_to: cache` i `applies_builders` (szczegóły w module [2.3](../02-wlasne-generatory/03-source-gen-adnotacje.md)).

---

## 3. Pakiet adnotacji

```dart
// Plik: binstruct_annotation/lib/binstruct_annotation.dart
/// Adnotacje dla generatora `binstruct_gen`.
library;

// Wygenerowany kod trafia do pliku `part`, który nie ma własnych importów.
// Eksport `dart:typed_data` gwarantuje, że `ByteData` i `Endian` będą widoczne.
export 'dart:typed_data';

/// Kolejność bajtów całej struktury.
enum ByteOrder { little, big }

/// Oznacza klasę, dla której generator wytworzy dekoder i enkoder.
class BinaryStruct {
  final ByteOrder endian;

  /// Oczekiwany rozmiar w bajtach. Generator przerwie build, gdy się nie zgadza.
  final int? size;

  /// Czy każde pole musi leżeć pod przesunięciem podzielnym przez swój rozmiar.
  final bool aligned;

  const BinaryStruct({
    this.endian = ByteOrder.little,
    this.size,
    this.aligned = false,
  });
}

/// Wspólna nadklasa adnotacji pól.
abstract class BinaryField {
  const BinaryField();
}

class U8 extends BinaryField {
  const U8();
}

class U16 extends BinaryField {
  const U16();
}

class U32 extends BinaryField {
  const U32();
}

class I16 extends BinaryField {
  const I16();
}

class I32 extends BinaryField {
  const I32();
}

class F32 extends BinaryField {
  const F32();
}

class F64 extends BinaryField {
  const F64();
}

/// Tablica o stałej długości. Typ elementu wynika z typu pola
/// (`Float32List`, `Uint16List`, ...).
class Array extends BinaryField {
  final int length;
  const Array(this.length);
}
```

Trzy decyzje projektowe:

- **`export 'dart:typed_data'`.** Wygenerowany kod używa `ByteData`, `Endian` i `Float32List`, a trafia do pliku `part`, który nie może mieć własnych importów. Zależy więc od importów biblioteki użytkownika. Eksport z pakietu adnotacji sprawia, że `import 'package:binstruct_annotation/...'` wystarcza. Bez tego zapomniany import `dart:typed_data` dałby błąd kompilacji w pliku, którego użytkownik nie pisał.
- **Wspólna nadklasa `BinaryField`.** Generator szuka jednej adnotacji „typu binarnego” na polu przez `TypeChecker` dla nadklasy. Po typie znalezionego obiektu rozpoznaje konkretną adnotację (`U16`, `Array`).
- **Typ elementu tablicy wynika z typu pola.** `@Array(3) final Float32List pozycja` nie powtarza `F32`. Dzięki temu nie da się zadeklarować sprzecznie, np. `@Array(3, F32())` na `Uint16List`.

---

## 4. Model układu: od elementów analizatora do przesunięć

Generator rozdzielamy na dwie warstwy. `uklad.dart` przekłada elementy analizatora na prosty model: listę pól z przesunięciem, rozmiarem i rodzajem. `generator.dart` emituje z tego modelu tekst. Walidacja dzieje się w pierwszej warstwie, więc emisja pracuje już na poprawnych danych. Ten sam model posłuży innemu emiterowi, np. opartemu na `code_builder` z modułu [2.5](../02-wlasne-generatory/05-code-builder.md).

Plik ma 204 linie, z czego większość to komunikaty błędów. Logikę widać w kilku fragmentach (API elementów omawia moduł [2.4](../02-wlasne-generatory/04-analyzer-elementy.md)).

**Model.** Pole jest jednym z trzech wariantów klasy `sealed`: liczbą, tablicą liczb albo zagnieżdżoną strukturą. Każde zna swoje przesunięcie, rozmiar i wymagane wyrównanie. `Uklad` to lista pól klasy, a jego rozmiar wynika z ostatniego pola:

```dart nocheck
/// Jedno pole struktury po rozmieszczeniu w pamięci.
sealed class Pole {
  final String nazwa;
  final int przesuniecie;
  Pole(this.nazwa, this.przesuniecie);
  int get rozmiar;
  int get wyrownanie;
}
```

```dart nocheck
/// Wynik analizy klasy: pola w kolejności deklaracji i łączny rozmiar.
class Uklad {
  final String klasa;
  final bool bigEndian;
  final List<Pole> pola;
  Uklad(this.klasa, this.bigEndian, this.pola);

  int get rozmiar =>
      pola.isEmpty ? 0 : pola.last.przesuniecie + pola.last.rozmiar;
  int get wyrownanie =>
      pola.fold(1, (m, p) => p.wyrownanie > m ? p.wyrownanie : m);
}
```

**Rozpoznawanie adnotacji.** `TypeChecker.typeNamedLiterally` porównuje nazwę typu i pakiet bez importowania typu. `GeneratorForAnnotation<BinaryStruct>` robi to samo przez `TypeChecker.typeNamed(T, inPackage: ...)`. Od `source_gen` 4.0 nie ma już `TypeChecker.fromRuntime`, który wymagał `dart:mirrors`:

```dart nocheck
const _binaryStruct = TypeChecker.typeNamedLiterally(
  'BinaryStruct',
  inPackage: 'binstruct_annotation',
);
const _binaryField = TypeChecker.typeNamedLiterally(
  'BinaryField',
  inPackage: 'binstruct_annotation',
);
```

**Enum z adnotacji.** `adnotacja.read('endian').objectValue` to `DartObject` stałej `ByteOrder.big`. `variable` wskazuje element stałej enuma, więc `variable?.name` daje `'big'`:

```dart nocheck
  final adnotacja = ConstantReader(_binaryStruct.firstAnnotationOf(klasa));
  final bigEndian =
      adnotacja.read('endian').objectValue.variable?.name == 'big';
  final wymagajWyrownania = adnotacja.read('aligned').boolValue;
```

**Przesunięcia liczymy ciasno, bez wypełnienia.** To świadoma decyzja dla formatów plików. Opcja `aligned: true` nie wstawia wypełnienia (*padding*). Tylko **sprawdza**, czy każde pole leży pod przesunięciem podzielnym przez swoje wyrównanie. Wypełnienie musi być jawne w formacie.

W tej samej pętli jest `f.isOriginDeclaration`. `klasa.fields` zawiera też pola, których nie ma w kodzie źródłowym, np. pola utworzone przez analizator dla getterów i setterów. W `analyzer` 14 nie ma już `isSynthetic`. Zamiast niego są właściwości `isOriginXyz`, a `isOriginDeclaration` oznacza „pole zadeklarowane w kodzie”. Pola `static` (jak `magicMesh` w nagłówku) pomijamy jawnie:

```dart nocheck
  final pola = <Pole>[];
  var przesuniecie = 0;
  for (final f in klasa.fields) {
    if (f.isStatic || !f.isOriginDeclaration) continue;
    final pole = _analizujPole(f, przesuniecie, wTrakcie);
    if (wymagajWyrownania && pole.przesuniecie % pole.wyrownanie != 0) {
      throw InvalidGenerationSource(
        'Pole `${pole.nazwa}` leży pod przesunięciem ${pole.przesuniecie}, '
        'które nie jest wielokrotnością ${pole.wyrownanie}. '
        'Przestaw pola albo dodaj wypełnienie.',
        element: f,
      );
    }
    pola.add(pole);
    przesuniecie += pole.rozmiar;
  }
```

**Zagnieżdżone struktury bez adnotacji pola.** Gdy pole nie ma adnotacji `BinaryField`, sprawdzamy, czy jego typ to klasa z `@BinaryStruct`. Jeśli tak, analizujemy ją rekurencyjnie. Generator ma dostęp do elementów z innych bibliotek, więc rozmiar `Kolor` zna nawet wtedy, gdy `Kolor` leży w innym pliku. Zbiór `wTrakcie` wykrywa cykl: struktura zawierająca samą siebie miałaby nieskończony rozmiar:

```dart nocheck
  final obiekt = _binaryField.firstAnnotationOf(f);
  if (obiekt == null) {
    // Bez adnotacji dopuszczamy tylko zagnieżdżoną strukturę.
    final el = typ is InterfaceType ? typ.element : null;
    if (el is ClassElement && _binaryStruct.hasAnnotationOf(el)) {
      return PoleStruktura(
        nazwa,
        przesuniecie,
        el.name!,
        analizujKlase(el, wTrakcie),
      );
    }
```

<details><summary>Pełny plik: <code>binstruct_gen/lib/src/uklad.dart</code> (204 linie)</summary>

```dart
// Plik: binstruct_gen/lib/src/uklad.dart
import 'package:analyzer/dart/element/element.dart';
import 'package:analyzer/dart/element/nullability_suffix.dart';
import 'package:analyzer/dart/element/type.dart';
import 'package:source_gen/source_gen.dart';

/// Typ prymitywny: nazwa adnotacji, rozmiar i rdzeń nazw metod `ByteData`.
class Prymityw {
  final String adnotacja; // 'U16'
  final int rozmiar; // w bajtach
  final String rdzen; // 'Uint16' -> getUint16, setUint16, Uint16List
  final bool calkowity; // int czy double
  const Prymityw(this.adnotacja, this.rozmiar, this.rdzen, this.calkowity);

  String get odczyt => 'get$rdzen';
  String get zapis => 'set$rdzen';
  String get lista => '${rdzen}List';
}

const prymitywy = [
  Prymityw('U8', 1, 'Uint8', true),
  Prymityw('U16', 2, 'Uint16', true),
  Prymityw('U32', 4, 'Uint32', true),
  Prymityw('I16', 2, 'Int16', true),
  Prymityw('I32', 4, 'Int32', true),
  Prymityw('F32', 4, 'Float32', false),
  Prymityw('F64', 8, 'Float64', false),
];

/// Jedno pole struktury po rozmieszczeniu w pamięci.
sealed class Pole {
  final String nazwa;
  final int przesuniecie;
  Pole(this.nazwa, this.przesuniecie);
  int get rozmiar;
  int get wyrownanie;
}

class PolePrymitywne extends Pole {
  final Prymityw typ;
  PolePrymitywne(super.nazwa, super.przesuniecie, this.typ);
  @override
  int get rozmiar => typ.rozmiar;
  @override
  int get wyrownanie => typ.rozmiar;
}

class PoleTablica extends Pole {
  final Prymityw element;
  final int dlugosc;
  PoleTablica(super.nazwa, super.przesuniecie, this.element, this.dlugosc);
  @override
  int get rozmiar => element.rozmiar * dlugosc;
  @override
  int get wyrownanie => element.rozmiar;
}

class PoleStruktura extends Pole {
  final String klasa;
  final Uklad uklad;
  PoleStruktura(super.nazwa, super.przesuniecie, this.klasa, this.uklad);
  @override
  int get rozmiar => uklad.rozmiar;
  @override
  int get wyrownanie => uklad.wyrownanie;
}

/// Wynik analizy klasy: pola w kolejności deklaracji i łączny rozmiar.
class Uklad {
  final String klasa;
  final bool bigEndian;
  final List<Pole> pola;
  Uklad(this.klasa, this.bigEndian, this.pola);

  int get rozmiar =>
      pola.isEmpty ? 0 : pola.last.przesuniecie + pola.last.rozmiar;
  int get wyrownanie =>
      pola.fold(1, (m, p) => p.wyrownanie > m ? p.wyrownanie : m);
}

const _binaryStruct = TypeChecker.typeNamedLiterally(
  'BinaryStruct',
  inPackage: 'binstruct_annotation',
);
const _binaryField = TypeChecker.typeNamedLiterally(
  'BinaryField',
  inPackage: 'binstruct_annotation',
);

/// Analizuje klasę oznaczoną `@BinaryStruct`. [wTrakcie] wykrywa cykle
/// (struktura, która zawiera samą siebie, miałaby nieskończony rozmiar).
Uklad analizujKlase(ClassElement klasa, [Set<ClassElement>? wTrakcie]) {
  wTrakcie ??= {};
  if (!wTrakcie.add(klasa)) {
    throw InvalidGenerationSource(
      'Struktura `${klasa.name}` zawiera samą siebie.',
      element: klasa,
    );
  }
  final adnotacja = ConstantReader(_binaryStruct.firstAnnotationOf(klasa));
  final bigEndian =
      adnotacja.read('endian').objectValue.variable?.name == 'big';
  final wymagajWyrownania = adnotacja.read('aligned').boolValue;

  final pola = <Pole>[];
  var przesuniecie = 0;
  for (final f in klasa.fields) {
    if (f.isStatic || !f.isOriginDeclaration) continue;
    final pole = _analizujPole(f, przesuniecie, wTrakcie);
    if (wymagajWyrownania && pole.przesuniecie % pole.wyrownanie != 0) {
      throw InvalidGenerationSource(
        'Pole `${pole.nazwa}` leży pod przesunięciem ${pole.przesuniecie}, '
        'które nie jest wielokrotnością ${pole.wyrownanie}. '
        'Przestaw pola albo dodaj wypełnienie.',
        element: f,
      );
    }
    pola.add(pole);
    przesuniecie += pole.rozmiar;
  }
  wTrakcie.remove(klasa);

  final uklad = Uklad(klasa.name!, bigEndian, pola);
  final oczekiwany = adnotacja.read('size');
  if (!oczekiwany.isNull && oczekiwany.intValue != uklad.rozmiar) {
    throw InvalidGenerationSource(
      'Struktura `${klasa.name}` ma ${uklad.rozmiar} B, '
      'a adnotacja deklaruje size: ${oczekiwany.intValue}.',
      element: klasa,
    );
  }
  return uklad;
}

Pole _analizujPole(
  FieldElement f,
  int przesuniecie,
  Set<ClassElement> wTrakcie,
) {
  final nazwa = f.name!;
  if (!f.isFinal) {
    throw InvalidGenerationSource('Pole `$nazwa` musi być final.', element: f);
  }
  final typ = f.type;
  if (typ.nullabilitySuffix == NullabilitySuffix.question) {
    throw InvalidGenerationSource(
      'Pole `$nazwa` nie może być nullable: format binarny nie ma wartości null.',
      element: f,
    );
  }

  final obiekt = _binaryField.firstAnnotationOf(f);
  if (obiekt == null) {
    // Bez adnotacji dopuszczamy tylko zagnieżdżoną strukturę.
    final el = typ is InterfaceType ? typ.element : null;
    if (el is ClassElement && _binaryStruct.hasAnnotationOf(el)) {
      return PoleStruktura(
        nazwa,
        przesuniecie,
        el.name!,
        analizujKlase(el, wTrakcie),
      );
    }
    throw InvalidGenerationSource(
      'Pole `$nazwa` nie ma adnotacji typu binarnego (np. @U16(), @F32()) '
      'i nie jest strukturą @BinaryStruct.',
      element: f,
    );
  }

  final rodzaj = obiekt.type!.element!.name!;
  if (rodzaj == 'Array') {
    final dlugosc = obiekt.getField('length')!.toIntValue()!;
    final nazwaListy = typ.element?.name;
    final element = prymitywy.where((p) => p.lista == nazwaListy).firstOrNull;
    if (element == null ||
        typ.element?.library?.uri.toString() != 'dart:typed_data') {
      throw InvalidGenerationSource(
        '@Array wymaga pola typu Uint8List, Uint16List, Uint32List, '
        'Int16List, Int32List, Float32List albo Float64List, '
        'a `$nazwa` ma typ ${typ.getDisplayString()}.',
        element: f,
      );
    }
    if (dlugosc <= 0) {
      throw InvalidGenerationSource(
        '@Array($dlugosc): długość musi być dodatnia.',
        element: f,
      );
    }
    return PoleTablica(nazwa, przesuniecie, element, dlugosc);
  }

  final prymityw = prymitywy.firstWhere((p) => p.adnotacja == rodzaj);
  final pasuje = prymityw.calkowity ? typ.isDartCoreInt : typ.isDartCoreDouble;
  if (!pasuje) {
    throw InvalidGenerationSource(
      '@$rodzaj wymaga pola typu ${prymityw.calkowity ? 'int' : 'double'}, '
      'a `$nazwa` ma typ ${typ.getDisplayString()}.',
      element: f,
    );
  }
  return PolePrymitywne(nazwa, przesuniecie, prymityw);
}
```

</details>

---

## 5. Emisja kodu

Emiter jest drugą warstwą generatora. Dostaje gotowy `Uklad` i składa z niego tekst dwóch funkcji: `_$XFromBytes` czyta pola spod wyliczonych przesunięć, a `_$XWriteTo` je zapisuje. Walidację zrobiła już pierwsza warstwa, więc tutaj nie ma już decyzji, tylko składanie napisów.

Trzy lokalne funkcje ukrywają szczegóły `ByteData`: adres pola względem `offset` i to, że metody dla jednego bajtu nie przyjmują kolejności bajtów:

```dart nocheck
    String adres(int przesuniecie) =>
        przesuniecie == 0 ? 'offset' : 'offset + $przesuniecie';
    String odczyt(Prymityw p, String gdzie) => p.rozmiar == 1
        ? 'd.${p.odczyt}($gdzie)'
        : 'd.${p.odczyt}($gdzie, $endian)';
    String zapis(Prymityw p, String gdzie, String co) => p.rozmiar == 1
        ? 'd.${p.zapis}($gdzie, $co);'
        : 'd.${p.zapis}($gdzie, $co, $endian);';
```

Tablice trzeba odczytać przed wywołaniem konstruktora, do zmiennych lokalnych. Ich nazwy mają prefiks `$`, żeby pole o nazwie `d` albo `offset` nie przesłoniło parametru funkcji (ćwiczenie 2). To ogólna zasada: w generowanym kodzie każda nazwa wprowadzona przez generator może zderzyć się z nazwą użytkownika:

```dart nocheck
    // Tablice odczytujemy do zmiennych lokalnych przed wywołaniem konstruktora.
    // Prefiks `$` chroni przed kolizją z parametrami `d` i `offset`.
    for (final p in uklad.pola.whereType<PoleTablica>()) {
      final e = p.element;
      b
        ..writeln('  final \$${p.nazwa} = ${e.lista}(${p.dlugosc});')
        ..writeln('  for (var i = 0; i < ${p.dlugosc}; i++) {')
        ..writeln(
          '    \$${p.nazwa}[i] = '
          '${odczyt(e, '${adres(p.przesuniecie)} + ${e.rozmiar} * i')};',
        )
        ..writeln('  }');
    }
```

Wartość każdego argumentu konstruktora wybiera `switch` po klasie `sealed`. Gdy dodasz nowy rodzaj pola, analizator wskaże każde takie miejsce emitera (ćwiczenie 4):

```dart nocheck
    b.writeln('  return $k(');
    for (final p in uklad.pola) {
      final wartosc = switch (p) {
        PolePrymitywne() => odczyt(p.typ, adres(p.przesuniecie)),
        PoleTablica() => '\$${p.nazwa}',
        PoleStruktura() => '${p.klasa}.fromBytes(d, ${adres(p.przesuniecie)})',
      };
      b.writeln('    ${_argument(element, p.nazwa)}$wartosc,');
    }
```

Reszta pliku to symetryczna funkcja zapisu i dwie kontrole konstruktora: czy przyjmuje dokładnie pola struktury i czy zagnieżdżona struktura ma publiczne `fromBytes` i `writeTo`.

<details><summary>Pełny plik: <code>binstruct_gen/lib/src/generator.dart</code> (154 linii)</summary>

```dart
// Plik: binstruct_gen/lib/src/generator.dart
import 'package:analyzer/dart/element/element.dart';
import 'package:binstruct_annotation/binstruct_annotation.dart';
import 'package:build/build.dart';
import 'package:source_gen/source_gen.dart';

import 'uklad.dart';

class BinStructGenerator extends GeneratorForAnnotation<BinaryStruct> {
  BinStructGenerator() : super(inPackage: 'binstruct_annotation');

  @override
  String generateForAnnotatedElement(
    Element element,
    ConstantReader annotation,
    BuildStep buildStep,
  ) {
    if (element is! ClassElement) {
      throw InvalidGenerationSource(
        '@BinaryStruct można umieścić tylko na klasie.',
        element: element,
      );
    }
    final uklad = analizujKlase(element);
    _sprawdzKonstruktor(element, uklad);
    final k = uklad.klasa;
    final endian = uklad.bigEndian ? 'Endian.big' : 'Endian.little';

    String adres(int przesuniecie) =>
        przesuniecie == 0 ? 'offset' : 'offset + $przesuniecie';
    String odczyt(Prymityw p, String gdzie) => p.rozmiar == 1
        ? 'd.${p.odczyt}($gdzie)'
        : 'd.${p.odczyt}($gdzie, $endian)';
    String zapis(Prymityw p, String gdzie, String co) => p.rozmiar == 1
        ? 'd.${p.zapis}($gdzie, $co);'
        : 'd.${p.zapis}($gdzie, $co, $endian);';

    final b = StringBuffer()
      ..writeln('const int _\$${k}SizeInBytes = ${uklad.rozmiar};')
      ..writeln()
      ..writeln('$k _\$${k}FromBytes(ByteData d, int offset) {');

    // Tablice odczytujemy do zmiennych lokalnych przed wywołaniem konstruktora.
    // Prefiks `$` chroni przed kolizją z parametrami `d` i `offset`.
    for (final p in uklad.pola.whereType<PoleTablica>()) {
      final e = p.element;
      b
        ..writeln('  final \$${p.nazwa} = ${e.lista}(${p.dlugosc});')
        ..writeln('  for (var i = 0; i < ${p.dlugosc}; i++) {')
        ..writeln(
          '    \$${p.nazwa}[i] = '
          '${odczyt(e, '${adres(p.przesuniecie)} + ${e.rozmiar} * i')};',
        )
        ..writeln('  }');
    }
    b.writeln('  return $k(');
    for (final p in uklad.pola) {
      final wartosc = switch (p) {
        PolePrymitywne() => odczyt(p.typ, adres(p.przesuniecie)),
        PoleTablica() => '\$${p.nazwa}',
        PoleStruktura() => '${p.klasa}.fromBytes(d, ${adres(p.przesuniecie)})',
      };
      b.writeln('    ${_argument(element, p.nazwa)}$wartosc,');
    }
    b
      ..writeln('  );')
      ..writeln('}')
      ..writeln()
      ..writeln('void _\$${k}WriteTo($k v, ByteData d, int offset) {');
    for (final p in uklad.pola) {
      switch (p) {
        case PolePrymitywne():
          b.writeln('  ${zapis(p.typ, adres(p.przesuniecie), 'v.${p.nazwa}')}');
        case PoleTablica():
          final e = p.element;
          b
            ..writeln('  if (v.${p.nazwa}.length != ${p.dlugosc}) {')
            ..writeln(
              "    throw ArgumentError.value(v.${p.nazwa}.length, "
              "'${p.nazwa}.length', 'oczekiwano ${p.dlugosc}');",
            )
            ..writeln('  }')
            ..writeln('  for (var i = 0; i < ${p.dlugosc}; i++) {')
            ..writeln(
              '    ${zapis(e, '${adres(p.przesuniecie)} + ${e.rozmiar} * i', 'v.${p.nazwa}[i]')}',
            )
            ..writeln('  }');
        case PoleStruktura():
          b.writeln('  v.${p.nazwa}.writeTo(d, ${adres(p.przesuniecie)});');
      }
    }
    b.writeln('}');
    return b.toString();
  }

  /// Prefiks argumentu: `nazwa: ` dla parametru nazwanego, pusty dla pozycyjnego.
  String _argument(ClassElement klasa, String pole) {
    final parametr = klasa.unnamedConstructor!.formalParameters.firstWhere(
      (p) => p.name == pole,
    );
    return parametr.isNamed ? '$pole: ' : '';
  }

  /// Konstruktor bez nazwy musi przyjmować dokładnie pola struktury,
  /// a parametry pozycyjne muszą iść w kolejności pól.
  void _sprawdzKonstruktor(ClassElement klasa, Uklad uklad) {
    final konstruktor = klasa.unnamedConstructor;
    if (konstruktor == null) {
      throw InvalidGenerationSource(
        'Klasa `${uklad.klasa}` potrzebuje konstruktora bez nazwy.',
        element: klasa,
      );
    }
    final nazwyPol = [for (final p in uklad.pola) p.nazwa];
    final parametry = konstruktor.formalParameters;
    final nazwyParametrow = {for (final p in parametry) p.name};
    final brakujace = nazwyPol.where((n) => !nazwyParametrow.contains(n));
    final nadmiarowe = parametry.where(
      (p) => p.isRequired && !nazwyPol.contains(p.name),
    );
    final pozycyjne = [
      for (final p in parametry)
        if (p.isPositional) p.name,
    ];
    final kolejnosc = nazwyPol.where(pozycyjne.contains).toList();
    if (brakujace.isNotEmpty ||
        nadmiarowe.isNotEmpty ||
        pozycyjne.join(',') != kolejnosc.join(',')) {
      throw InvalidGenerationSource(
        'Konstruktor `${uklad.klasa}` musi przyjmować pola struktury '
        '(${nazwyPol.join(', ')}); parametry pozycyjne w kolejności pól.',
        // Konstruktor bez nazwy nie ma nazwy, z której source_gen policzyłby
        // pozycję; fragment wskazuje miejsce jego deklaracji.
        fragment: konstruktor.firstFragment,
      );
    }
    for (final p in uklad.pola.whereType<PoleStruktura>()) {
      _sprawdzApiZagniezdzonej(klasa, p);
    }
  }

  void _sprawdzApiZagniezdzonej(ClassElement klasa, PoleStruktura p) {
    final zagniezdzona = klasa.fields.firstWhere((f) => f.name == p.nazwa);
    final el = (zagniezdzona.type.element! as ClassElement);
    if (el.getNamedConstructor('fromBytes') == null ||
        el.getMethod('writeTo') == null) {
      throw InvalidGenerationSource(
        'Zagnieżdżona struktura `${p.klasa}` musi mieć '
        '`fromBytes(ByteData, [int])` i `writeTo(ByteData, [int])`.',
        element: zagniezdzona,
      );
    }
  }
}
```

</details>

```dart
// Plik: binstruct_gen/lib/builder.dart
import 'package:build/build.dart';
import 'package:source_gen/source_gen.dart';

import 'src/generator.dart';

Builder binstructBuilder(BuilderOptions options) =>
    SharedPartBuilder([BinStructGenerator()], 'binstruct');
```

Generator nie dopisuje metod do klasy, bo plik `part` może dodawać tylko deklaracje najwyższego poziomu. Na stabilnym Darcie 3.14 nie ma rozszerzania klas z innego pliku: augmentacje są dostępne wyłącznie za flagą eksperymentu (moduł [0.1](../00-start/01-generowanie-kodu-w-pigulce.md)). Stosujemy więc konwencję znaną z `json_serializable`. Generator tworzy prywatne `_$XFromBytes`, `_$XWriteTo` i `_$XSizeInBytes`, a klasa udostępnia je jedną linią.

> **Pułapka:** `SharedPartBuilder` przepuszcza wynik przez formater (`dart_style`, parametr `formatOutput`). Gdy emiter wytworzy niepoprawny składniowo tekst, nie dostaniesz czytelnego kodu do obejrzenia, tylko błąd `An error ... occurred while formatting the generated source` (tak wynika ze źródeł `source_gen` 4.3.1). Dlatego w testach z modułu [3.1](../03-testy-i-debugowanie/01-testowanie-generatorow.md) porównujesz zawsze kod **po** sformatowaniu.

---

## 6. Użycie w pakiecie `siatka`

```dart
// Plik: siatka/lib/kolor.dart
import 'package:binstruct_annotation/binstruct_annotation.dart';

part 'kolor.g.dart';

@BinaryStruct(size: 4)
class Kolor {
  @U8()
  final int r, g, b, a;

  const Kolor(this.r, this.g, this.b, this.a);

  static const sizeInBytes = _$KolorSizeInBytes;
  factory Kolor.fromBytes(ByteData d, [int offset = 0]) =>
      _$KolorFromBytes(d, offset);
  void writeTo(ByteData d, [int offset = 0]) => _$KolorWriteTo(this, d, offset);
}
```

```dart
// Plik: siatka/lib/siatka.dart
import 'package:binstruct_annotation/binstruct_annotation.dart';

import 'kolor.dart';

export 'kolor.dart';

part 'siatka.g.dart';

/// Nagłówek pliku siatki: big-endian, jak w wielu formatach sieciowych.
@BinaryStruct(endian: ByteOrder.big, size: 12)
class NaglowekSiatki {
  static const magicMesh = 0x4D455348; // 'MESH'

  @U32()
  final int magic;
  @U16()
  final int wersja;
  @U16()
  final int flagi;
  @U32()
  final int liczbaWierzcholkow;

  NaglowekSiatki({
    required this.magic,
    required this.wersja,
    required this.flagi,
    required this.liczbaWierzcholkow,
  });

  static const sizeInBytes = _$NaglowekSiatkiSizeInBytes;
  factory NaglowekSiatki.fromBytes(ByteData d, [int offset = 0]) =>
      _$NaglowekSiatkiFromBytes(d, offset);
  void writeTo(ByteData d, [int offset = 0]) =>
      _$NaglowekSiatkiWriteTo(this, d, offset);
}

/// Wierzchołek w formacie gotowym do wysłania do GPU (little-endian, 36 B).
@BinaryStruct(size: 36, aligned: true)
class Wierzcholek {
  @Array(3)
  final Float32List pozycja;
  @Array(3)
  final Float32List normalna;
  @Array(2)
  final Float32List uv;
  final Kolor kolor;

  Wierzcholek(this.pozycja, this.normalna, this.uv, this.kolor);

  static const sizeInBytes = _$WierzcholekSizeInBytes;
  factory Wierzcholek.fromBytes(ByteData d, [int offset = 0]) =>
      _$WierzcholekFromBytes(d, offset);
  void writeTo(ByteData d, [int offset = 0]) =>
      _$WierzcholekWriteTo(this, d, offset);
}
```

`Wierzcholek` ma konstruktor z parametrami pozycyjnymi, a `NaglowekSiatki` z nazwanymi. Generator obsługuje oba warianty: sprawdza w `formalParameters`, czy parametr jest nazwany. Pierwszy build kompiluje builder do kodu natywnego (AOT), co trwa kilkadziesiąt sekund. Kolejne buildy trwają ułamek sekundy:

```console
$ dart run build_runner build
  compiling builders/aot
  33s compiling builders/aot
  0s binstruct_gen:binstruct on 6 inputs; bin/benchmark.dart
  0s binstruct_gen:binstruct on 6 inputs: 2 output, 4 no-op
  0s source_gen:combining_builder on 6 inputs; bin/benchmark.dart
  0s source_gen:combining_builder on 6 inputs: 2 output, 4 no-op
  Built with build_runner/aot in 34s; wrote 4 outputs.
$ dart run build_runner build
  ...
  0s source_gen:combining_builder on 6 inputs: 6 skipped
  Built with build_runner/aot in 0s; wrote 0 outputs.
```

(Czasy w przykładowym wyjściu zależą od maszyny.) Cztery wyjścia to dwa fragmenty `.binstruct.g.part` w pamięci podręcznej i dwa pliki `.g.dart` obok źródeł. Oto wygenerowany kod, bez żadnych zmian:

```dart
// Plik: siatka/lib/kolor.g.dart
// GENERATED CODE - DO NOT MODIFY BY HAND

part of 'kolor.dart';

// **************************************************************************
// BinStructGenerator
// **************************************************************************

const int _$KolorSizeInBytes = 4;

Kolor _$KolorFromBytes(ByteData d, int offset) {
  return Kolor(
    d.getUint8(offset),
    d.getUint8(offset + 1),
    d.getUint8(offset + 2),
    d.getUint8(offset + 3),
  );
}

void _$KolorWriteTo(Kolor v, ByteData d, int offset) {
  d.setUint8(offset, v.r);
  d.setUint8(offset + 1, v.g);
  d.setUint8(offset + 2, v.b);
  d.setUint8(offset + 3, v.a);
}
```

```dart
// Plik: siatka/lib/siatka.g.dart
// GENERATED CODE - DO NOT MODIFY BY HAND

part of 'siatka.dart';

// **************************************************************************
// BinStructGenerator
// **************************************************************************

const int _$NaglowekSiatkiSizeInBytes = 12;

NaglowekSiatki _$NaglowekSiatkiFromBytes(ByteData d, int offset) {
  return NaglowekSiatki(
    magic: d.getUint32(offset, Endian.big),
    wersja: d.getUint16(offset + 4, Endian.big),
    flagi: d.getUint16(offset + 6, Endian.big),
    liczbaWierzcholkow: d.getUint32(offset + 8, Endian.big),
  );
}

void _$NaglowekSiatkiWriteTo(NaglowekSiatki v, ByteData d, int offset) {
  d.setUint32(offset, v.magic, Endian.big);
  d.setUint16(offset + 4, v.wersja, Endian.big);
  d.setUint16(offset + 6, v.flagi, Endian.big);
  d.setUint32(offset + 8, v.liczbaWierzcholkow, Endian.big);
}

const int _$WierzcholekSizeInBytes = 36;

Wierzcholek _$WierzcholekFromBytes(ByteData d, int offset) {
  final $pozycja = Float32List(3);
  for (var i = 0; i < 3; i++) {
    $pozycja[i] = d.getFloat32(offset + 4 * i, Endian.little);
  }
  final $normalna = Float32List(3);
  for (var i = 0; i < 3; i++) {
    $normalna[i] = d.getFloat32(offset + 12 + 4 * i, Endian.little);
  }
  final $uv = Float32List(2);
  for (var i = 0; i < 2; i++) {
    $uv[i] = d.getFloat32(offset + 24 + 4 * i, Endian.little);
  }
  return Wierzcholek($pozycja, $normalna, $uv, Kolor.fromBytes(d, offset + 32));
}

void _$WierzcholekWriteTo(Wierzcholek v, ByteData d, int offset) {
  if (v.pozycja.length != 3) {
    throw ArgumentError.value(
      v.pozycja.length,
      'pozycja.length',
      'oczekiwano 3',
    );
  }
  for (var i = 0; i < 3; i++) {
    d.setFloat32(offset + 4 * i, v.pozycja[i], Endian.little);
  }
  if (v.normalna.length != 3) {
    throw ArgumentError.value(
      v.normalna.length,
      'normalna.length',
      'oczekiwano 3',
    );
  }
  for (var i = 0; i < 3; i++) {
    d.setFloat32(offset + 12 + 4 * i, v.normalna[i], Endian.little);
  }
  if (v.uv.length != 2) {
    throw ArgumentError.value(v.uv.length, 'uv.length', 'oczekiwano 2');
  }
  for (var i = 0; i < 2; i++) {
    d.setFloat32(offset + 24 + 4 * i, v.uv[i], Endian.little);
  }
  v.kolor.writeTo(d, offset + 32);
}
```

Wygenerowany kod nie ma żadnych zależności poza `dart:typed_data`. Nie ma w nim map ani refleksji, są stałe przesunięcia. Program, który zapisuje i odczytuje trójkąt:

```dart
// Plik: siatka/bin/main.dart
import 'dart:typed_data';

import 'package:siatka/siatka.dart';

Wierzcholek wierzcholek(double x, double y, Kolor kolor) => Wierzcholek(
  Float32List.fromList([x, y, 0]),
  Float32List.fromList([0, 0, 1]),
  Float32List.fromList([x, y]),
  kolor,
);

void main() {
  final trojkat = [
    wierzcholek(0, 0, const Kolor(255, 0, 0, 255)),
    wierzcholek(1, 0, const Kolor(0, 255, 0, 255)),
    wierzcholek(0, 1, const Kolor(0, 0, 255, 255)),
  ];
  final naglowek = NaglowekSiatki(
    magic: NaglowekSiatki.magicMesh,
    wersja: 2,
    flagi: 0,
    liczbaWierzcholkow: trojkat.length,
  );

  // Zapis: nagłówek, a za nim wierzchołki ciasno jeden za drugim.
  final rozmiar =
      NaglowekSiatki.sizeInBytes + trojkat.length * Wierzcholek.sizeInBytes;
  final bajty = ByteData(rozmiar);
  naglowek.writeTo(bajty);
  for (final (i, w) in trojkat.indexed) {
    w.writeTo(bajty, NaglowekSiatki.sizeInBytes + i * Wierzcholek.sizeInBytes);
  }
  print('rozmiar: $rozmiar B');
  final hex = bajty.buffer.asUint8List(0, 12);
  print('nagłówek: ${hex.map((b) => b.toRadixString(16).padLeft(2, '0')).join(' ')}');

  // Odczyt.
  final n = NaglowekSiatki.fromBytes(bajty);
  print('magic OK: ${n.magic == NaglowekSiatki.magicMesh}, '
      'wersja ${n.wersja}, wierzchołków ${n.liczbaWierzcholkow}');
  final drugi = Wierzcholek.fromBytes(
    bajty,
    NaglowekSiatki.sizeInBytes + 1 * Wierzcholek.sizeInBytes,
  );
  final k = drugi.kolor;
  print('drugi: pozycja ${drugi.pozycja}, kolor (${k.r}, ${k.g}, ${k.b}, ${k.a})');
}
// Oczekiwane wyjście:
// rozmiar: 120 B
// nagłówek: 4d 45 53 48 00 02 00 00 00 00 00 03
// magic OK: true, wersja 2, wierzchołków 3
// drugi: pozycja [1.0, 0.0, 0.0], kolor (0, 255, 0, 255)
```

Bajty nagłówka to dosłownie `MESH` w ASCII, a potem liczby big-endian. Taki zrzut łatwo porównać z dokumentacją formatu albo z wyjściem `xxd`.

> **W aplikacji graficznej:** dekodowanie do obiektów `Wierzcholek` przydaje się, gdy backend przetwarza wierzchołki (np. przelicza normalne). Gdy dane mają tylko przejść do warstwy rysującej, nie twórz obiektów. Użyj widoku `bajty.buffer.asFloat32List(...)` albo przekaż cały bufor przez FFI. Wygenerowana stała `sizeInBytes` przyda się wtedy jako krok (*stride*) bufora wierzchołków. O przekazywaniu buforów przez FFI i o parserach formatów opowiadają osobne, równolegle powstające tutoriale o integracji przez FFI i o parsowaniu w Darcie.

---

## 7. Walidacja w czasie generowania

Każda reguła z `uklad.dart` i `generator.dart` kończy build komunikatem z pozycją. Poniżej prawdziwe wyjścia `dart run build_runner build` dla pliku `lib/blad.dart`. Każdy zaczyna się od:

```dart
import 'package:binstruct_annotation/binstruct_annotation.dart';

part 'blad.g.dart';
```

**Adnotacja niezgodna z typem pola:**

```dart
@BinaryStruct()
class Probka {
  @F32()
  final int wartosc;
  Probka(this.wartosc);
}
```

```console
$ dart run build_runner build
E binstruct_gen:binstruct on lib/blad.dart:
  @F32 wymaga pola typu double, a `wartosc` ma typ int.
  package:siatka/blad.dart:8:13
    ╷
  8 │   final int wartosc;
    │             ^^^^^^^
    ╵
  Failed to build with build_runner/aot in 0s; wrote 0 outputs.
```

**Brak adnotacji:**

```dart
@BinaryStruct()
class Probka {
  @U16()
  final int id;
  final int wartosc;
  Probka(this.id, this.wartosc);
}
```

```console
E binstruct_gen:binstruct on lib/blad.dart:
  Pole `wartosc` nie ma adnotacji typu binarnego (np. @U16(), @F32()) i nie jest strukturą @BinaryStruct.
  package:siatka/blad.dart:9:13
    ╷
  9 │   final int wartosc;
    │             ^^^^^^^
    ╵
```

**Pole, które nie jest `final`, i pole nullable:**

```console
E binstruct_gen:binstruct on lib/blad.dart:
  Pole `id` musi być final.
  package:siatka/blad.dart:8:7
    ╷
  8 │   int id;
    │       ^^
    ╵
```

```console
E binstruct_gen:binstruct on lib/blad.dart:
  Pole `id` nie może być nullable: format binarny nie ma wartości null.
  package:siatka/blad.dart:8:14
    ╷
  8 │   final int? id;
    │              ^^
    ╵
```

**Rozmiar niezgodny z deklaracją** (`@BinaryStruct(size: 8)` przy polach `@U16() id` i `@F32() wartosc`):

```console
E binstruct_gen:binstruct on lib/blad.dart:
  Struktura `Probka` ma 6 B, a adnotacja deklaruje size: 8.
  package:siatka/blad.dart:6:7
    ╷
  6 │ class Probka {
    │       ^^^^^^
    ╵
```

**Złe wyrównanie** (te same pola, `@BinaryStruct(aligned: true)`):

```console
E binstruct_gen:binstruct on lib/blad.dart:
  Pole `wartosc` leży pod przesunięciem 2, które nie jest wielokrotnością 4. Przestaw pola albo dodaj wypełnienie.
  package:siatka/blad.dart:10:16
     ╷
  10 │   final double wartosc;
     │                ^^^^^^^
     ╵
```

**`@Array` na zwykłej liście** (`@Array(4) final List<double> wartosci;`):

```console
E binstruct_gen:binstruct on lib/blad.dart:
  @Array wymaga pola typu Uint8List, Uint16List, Uint32List, Int16List, Int32List, Float32List albo Float64List, a `wartosci` ma typ List<double>.
  package:siatka/blad.dart:8:22
    ╷
  8 │   final List<double> wartosci;
    │                      ^^^^^^^^
    ╵
```

**Struktura zawierająca samą siebie** (`class Wezel` z polem `final Wezel nastepny;`):

```console
E binstruct_gen:binstruct on lib/blad.dart:
  Struktura `Wezel` zawiera samą siebie.
  package:siatka/blad.dart:6:7
    ╷
  6 │ class Wezel {
    │       ^^^^^
    ╵
```

**Konstruktor z parametrami w innej kolejności niż pola** (pola `a`, `b`, konstruktor `Probka(this.b, this.a)`):

```console
E binstruct_gen:binstruct on lib/blad.dart:
  Konstruktor `Probka` musi przyjmować pola struktury (a, b); parametry pozycyjne w kolejności pól.
  package:siatka/blad.dart:11:3
     ╷
  11 │   Probka(this.b, this.a);
     │   ^
     ╵
```

Ostatni przypadek kryje pułapkę. W pierwszej wersji generator przekazywał `element: konstruktor` i wyjście wyglądało tak:

```console
E binstruct_gen:binstruct on lib/blad.dart:
  Konstruktor `Probka` musi przyjmować pola struktury (a, b); parametry pozycyjne w kolejności pól.
  Cause: Probka(int b, int a)
```

> **Pułapka:** `InvalidGenerationSource` oblicza pozycję z **nazwy** elementu. Konstruktor bez nazwy jej nie ma, więc `source_gen` zamiast pozycji wypisuje tylko `Cause:`. Pomaga `fragment: konstruktor.firstFragment`, bo fragment zna miejsce deklaracji w pliku.

> **Pułapka:** konstruktor `InvalidGenerationSource` ma parametr `todo`, ale `toString()` w `source_gen` 4.3.1 go **nie wypisuje**. Wskazówka przekazana tylko w `todo` nie trafi do użytkownika `build_runner`. Dlatego w naszym generatorze rada („Przestaw pola albo dodaj wypełnienie”) jest częścią komunikatu.

Walidacja w czasie generowania ma jeszcze jedną zaletę. Rozmiar 36 B dla `Wierzcholek` to teraz **sprawdzany fakt**, a nie komentarz w kodzie. Jeśli ktoś doda pole, build się nie powiedzie. Bez tej kontroli rozjechałby się format plików albo układ bufora po stronie GPU.

---

## 8. Testy generatora (`build_test`)

Testy generatora uruchamiają go w pamięci, bez `build_runner` i bez zapisywania plików (technikę omawia moduł [3.1](../03-testy-i-debugowanie/01-testowanie-generatorow.md)). Kod testowy importuje prawdziwy `binstruct_annotation`, więc `TestReaderWriter` musi znać źródła pakietów z bieżącego `package_config`. Służy do tego `loadIsolateSources()`.

```dart
// Plik: binstruct_gen/test/generator_test.dart
import 'package:binstruct_gen/builder.dart';
import 'package:build/build.dart';
import 'package:build_test/build_test.dart';
import 'package:test/test.dart';

const _naglowek = '''
import 'package:binstruct_annotation/binstruct_annotation.dart';

part 'probka.g.dart';
''';

Future<TestBuilderResult> generuj(
  String kod, {
  Map<String, Object>? outputs,
}) async {
  // Czytniko-pisarz z prawdziwymi źródłami pakietów (m.in. binstruct_annotation).
  final rw = TestReaderWriter(rootPackage: 'pkg');
  await rw.testing.loadIsolateSources();
  return testBuilder(
    binstructBuilder(BuilderOptions.empty),
    {'pkg|lib/probka.dart': '$_naglowek\n$kod'},
    readerWriter: rw,
    outputs: outputs,
  );
}

void main() {
  test('generuje dekoder i enkoder dla big-endian', () async {
    await generuj(
      '''
@BinaryStruct(endian: ByteOrder.big)
class Probka {
  @U16()
  final int id;
  @F32()
  final double x;
  Probka(this.id, this.x);
}
''',
      outputs: {
        'pkg|lib/probka.binstruct.g.part': '''
// **************************************************************************
// BinStructGenerator
// **************************************************************************

const int _\$ProbkaSizeInBytes = 6;

Probka _\$ProbkaFromBytes(ByteData d, int offset) {
  return Probka(
    d.getUint16(offset, Endian.big),
    d.getFloat32(offset + 2, Endian.big),
  );
}

void _\$ProbkaWriteTo(Probka v, ByteData d, int offset) {
  d.setUint16(offset, v.id, Endian.big);
  d.setFloat32(offset + 2, v.x, Endian.big);
}
''',
      },
    );
  });

  test('zła adnotacja kończy build błędem z pozycją', () async {
    final wynik = await generuj('''
@BinaryStruct()
class Probka {
  @F32()
  final int x;
  Probka(this.x);
}
''');
    expect(wynik.succeeded, isFalse);
    expect(wynik.errors.single, contains('@F32 wymaga pola typu double'));
    expect(wynik.errors.single, contains('package:pkg/probka.dart:8:13'));
  });
}
```

```console
$ dart test -r expanded
+0: loading test/generator_test.dart
+0: test/generator_test.dart: generuje dekoder i enkoder dla big-endian
+1: test/generator_test.dart: zła adnotacja kończy build błędem z pozycją
+2: All tests passed!
```

Trzy obserwacje z pisania tego testu:

- Klucz wyjścia to `pkg|lib/probka.binstruct.g.part`, czyli fragment z `SharedPartBuilder`, a nie `.g.dart`. W teście nie działa `combining_builder`, więc fragment nie ma nagłówka `part of`.
- Oczekiwany kod musi być **sformatowany**. Pierwsza wersja testu miała wywołanie konstruktora w jednej linii i nie przeszła, bo `dart_style` łamie je na kilka linii z przecinkiem na końcu.
- `wynik.errors` zawiera pełny komunikat z pozycją (`package:pkg/probka.dart:8:13`). Linia uwzględnia trzy linie nagłówka i pustą linię, którą test dokleja przed kodem.

---

## 9. Testy wygenerowanego kodu

Drugi poziom testów sprawdza zachowanie, a nie tekst. Najcenniejszy jest test „złotych bajtów” (*golden bytes*). Porównuje zapis z ręcznie rozpisaną specyfikacją formatu. Testy zapisu i odczytu (*round-trip*) wykryją niespójność między `fromBytes` a `writeTo`. Nie wykryją za to błędu popełnionego symetrycznie w obu funkcjach, np. złej kolejności bajtów.

```dart
// Plik: siatka/test/siatka_test.dart
import 'dart:typed_data';

import 'package:siatka/siatka.dart';
import 'package:test/test.dart';

void main() {
  test('nagłówek ma bajty zgodne ze specyfikacją formatu', () {
    final d = ByteData(NaglowekSiatki.sizeInBytes);
    NaglowekSiatki(
      magic: NaglowekSiatki.magicMesh,
      wersja: 2,
      flagi: 1,
      liczbaWierzcholkow: 258,
    ).writeTo(d);
    expect(d.buffer.asUint8List(), [
      0x4D, 0x45, 0x53, 0x48, // 'MESH'
      0x00, 0x02, // wersja, big-endian
      0x00, 0x01, // flagi
      0x00, 0x00, 0x01, 0x02, // 258
    ]);
  });

  test('wierzchołek przechodzi zapis i odczyt bez zmian', () {
    final w = Wierzcholek(
      Float32List.fromList([1.5, -2, 3]),
      Float32List.fromList([0, 1, 0]),
      Float32List.fromList([0.25, 0.75]),
      const Kolor(10, 20, 30, 40),
    );
    final d = ByteData(8 + Wierzcholek.sizeInBytes);
    w.writeTo(d, 8); // z przesunięciem, żeby wyłapać zapomniane `offset +`
    final o = Wierzcholek.fromBytes(d, 8);
    expect(o.pozycja, w.pozycja);
    expect(o.normalna, w.normalna);
    expect(o.uv, w.uv);
    expect([o.kolor.r, o.kolor.g, o.kolor.b, o.kolor.a], [10, 20, 30, 40]);
  });

  test('tablica o złej długości jest odrzucana przy zapisie', () {
    final w = Wierzcholek(
      Float32List(2), // powinno być 3
      Float32List(3),
      Float32List(2),
      const Kolor(0, 0, 0, 0),
    );
    expect(
      () => w.writeTo(ByteData(Wierzcholek.sizeInBytes)),
      throwsArgumentError,
    );
  });

  test('odczyt poza buforem rzuca RangeError', () {
    expect(
      () => Wierzcholek.fromBytes(ByteData(Wierzcholek.sizeInBytes), 1),
      throwsRangeError,
    );
  });
}
```

```console
$ dart test -r expanded
+0: loading test/siatka_test.dart
+0: test/siatka_test.dart: nagłówek ma bajty zgodne ze specyfikacją formatu
+1: test/siatka_test.dart: wierzchołek przechodzi zapis i odczyt bez zmian
+2: test/siatka_test.dart: tablica o złej długości jest odrzucana przy zapisie
+3: test/siatka_test.dart: odczyt poza buforem rzuca RangeError
+4: All tests passed!
```

Test zapisu i odczytu używa przesunięcia 8, a nie 0. Generator, który zapomniałby o `offset +` w jednym polu, przy przesunięciu 0 przeszedłby test.

---

## 10. Wydajność: generowany, ręczny, dynamiczny

Porównujemy trzy dekodery wierzchołka:

1. **generowany:** `Wierzcholek.fromBytes` z sekcji 6 (tablice w pętlach),
2. **ręczny:** ten sam odczyt napisany ręcznie, bez pętli,
3. **dynamiczny:** opis pól jako lista rekordów interpretowana w czasie wykonania, z wynikiem w `Map<String, Object>`. Tak działa „refleksyjny” serializator, gdy refleksji nie ma.

```dart
// Plik: siatka/bin/benchmark.dart
import 'dart:typed_data';

import 'package:siatka/siatka.dart';

// --- Wariant 2: kod pisany ręcznie, bez pętli ---------------------------------
Wierzcholek recznie(ByteData d, int o) {
  const le = Endian.little;
  return Wierzcholek(
    Float32List(3)
      ..[0] = d.getFloat32(o, le)
      ..[1] = d.getFloat32(o + 4, le)
      ..[2] = d.getFloat32(o + 8, le),
    Float32List(3)
      ..[0] = d.getFloat32(o + 12, le)
      ..[1] = d.getFloat32(o + 16, le)
      ..[2] = d.getFloat32(o + 20, le),
    Float32List(2)
      ..[0] = d.getFloat32(o + 24, le)
      ..[1] = d.getFloat32(o + 28, le),
    Kolor(
      d.getUint8(o + 32),
      d.getUint8(o + 33),
      d.getUint8(o + 34),
      d.getUint8(o + 35),
    ),
  );
}

// --- Wariant 3: opis pól interpretowany w czasie wykonania --------------------
enum Typ { f32, u8 }

typedef OpisPola = ({String nazwa, Typ typ, int dlugosc});

const List<OpisPola> opisWierzcholka = [
  (nazwa: 'pozycja', typ: Typ.f32, dlugosc: 3),
  (nazwa: 'normalna', typ: Typ.f32, dlugosc: 3),
  (nazwa: 'uv', typ: Typ.f32, dlugosc: 2),
  (nazwa: 'kolor', typ: Typ.u8, dlugosc: 4),
];

Map<String, Object> dekodujOpis(List<OpisPola> opis, ByteData d, int o) {
  final wynik = <String, Object>{};
  for (final p in opis) {
    switch (p.typ) {
      case Typ.f32:
        final l = Float32List(p.dlugosc);
        for (var i = 0; i < p.dlugosc; i++) {
          l[i] = d.getFloat32(o, Endian.little);
          o += 4;
        }
        wynik[p.nazwa] = l;
      case Typ.u8:
        final l = Uint8List(p.dlugosc);
        for (var i = 0; i < p.dlugosc; i++) {
          l[i] = d.getUint8(o++);
        }
        wynik[p.nazwa] = l;
    }
  }
  return wynik;
}

Wierzcholek dynamicznie(ByteData d, int o) {
  final m = dekodujOpis(opisWierzcholka, d, o);
  final k = m['kolor'] as Uint8List;
  return Wierzcholek(
    m['pozycja'] as Float32List,
    m['normalna'] as Float32List,
    m['uv'] as Float32List,
    Kolor(k[0], k[1], k[2], k[3]),
  );
}

// --- Pomiar -------------------------------------------------------------------
const n = 200000;
const powtorzenia = 20;

double zmierz(String nazwa, Wierzcholek Function(ByteData, int) dekoder, ByteData d) {
  var suma = 0.0;
  // Rozgrzewka: w JIT daje czas kompilatorowi, w AOT niczego nie zmienia.
  for (var i = 0; i < n; i++) {
    suma += dekoder(d, i * Wierzcholek.sizeInBytes).pozycja[0];
  }
  final sw = Stopwatch()..start();
  for (var r = 0; r < powtorzenia; r++) {
    for (var i = 0; i < n; i++) {
      final w = dekoder(d, i * Wierzcholek.sizeInBytes);
      suma += w.pozycja[0] + w.kolor.r;
    }
  }
  sw.stop();
  final nsNaWierzcholek = sw.elapsedMicroseconds * 1000 / (n * powtorzenia);
  print('${nazwa.padRight(12)} ${sw.elapsedMilliseconds.toString().padLeft(5)} ms'
      '  ${nsNaWierzcholek.toStringAsFixed(1).padLeft(6)} ns/wierzchołek');
  return suma;
}

void main() {
  final d = ByteData(n * Wierzcholek.sizeInBytes);
  for (var i = 0; i < n; i++) {
    Wierzcholek(
      Float32List.fromList([i.toDouble(), 1, 2]),
      Float32List.fromList([0, 0, 1]),
      Float32List.fromList([0.5, 0.5]),
      Kolor(i % 256, 0, 0, 255),
    ).writeTo(d, i * Wierzcholek.sizeInBytes);
  }
  final sumy = [
    zmierz('generowany', Wierzcholek.fromBytes, d),
    zmierz('ręczny', recznie, d),
    zmierz('dynamiczny', dynamicznie, d),
  ];
  print('sumy zgodne: ${sumy.toSet().length == 1}');
}
```

Pomiar w kodzie natywnym (AOT), tak jak będzie działał backend wydany jako plik wykonywalny:

```console
$ dart compile exe bin/benchmark.dart -o bench
Generated: /sciezka/m41/bench
$ ./bench
generowany     132 ms    33.0 ns/wierzchołek
ręczny          99 ms    24.9 ns/wierzchołek
dynamiczny     668 ms   167.1 ns/wierzchołek
sumy zgodne: true
$ ./bench
generowany     119 ms    29.8 ns/wierzchołek
ręczny         129 ms    32.4 ns/wierzchołek
dynamiczny    1389 ms   347.4 ns/wierzchołek
sumy zgodne: true
```

Dla porównania `dart run` (JIT), z rozgrzewką:

```console
$ dart run bin/benchmark.dart
generowany     539 ms   135.0 ns/wierzchołek
ręczny         372 ms    93.1 ns/wierzchołek
dynamiczny    2456 ms   614.1 ns/wierzchołek
sumy zgodne: true
```

(Przykładowe wyjście, zależy od maszyny. Pomiary na MacBooku z Apple Silicon, w czasie gdy w tle działały inne procesy, więc rozrzut między uruchomieniami sięga kilkunastu procent.)

Wnioski:

- **Kod generowany i ręczny są w granicach szumu.** Generator nie dodaje warstwy pośredniej. Wytwarza ten sam kod, który napisałbyś sam. Różnica pętla kontra rozwinięcie nie wychodzi ponad rozrzut pomiaru (ćwiczenie 3).
- **Wersja dynamiczna jest kilka razy wolniejsza** (w tych pomiarach 5–12×, z dużym rozrzutem). Płaci za mapę na każdy rekord, `switch` po opisie, rzutowania `as` i brak stałych przesunięć, które kompilator mógłby zwinąć.
- **Większość czasu to alokacje.** Każdy wierzchołek to pięć obiektów: wierzchołek, trzy `Float32List` i `Kolor`. Przy milionach wierzchołków szybsze od każdego dekodera jest niedekodowanie: widok na bufor (sekcja 6, ramka „W aplikacji graficznej”).
- **JIT jest tu wolniejszy od AOT**, mimo rozgrzewki. Backend obliczeniowy mierz w tej formie, w jakiej go wydajesz.

Jak profilować sam generator (czas buildu, `--verbose-durations`), opisuje moduł [3.2](../03-testy-i-debugowanie/02-debugowanie-wydajnosc.md).

---

## 11. Co dalej z tym generatorem

- **Emiter na `code_builder`.** Model `Uklad` nie wie nic o tekście, więc emiter z modułu [2.5](../02-wlasne-generatory/05-code-builder.md) można podmienić bez dotykania walidacji.
- **Enumy.** Pole `final Prymityw tryb` z adnotacją `@U8()` wymaga zapisu `tryb.index` i odczytu `Tryb.values[...]`. Dochodzi kontrola, czy liczba wartości mieści się w typie.
- **Tablice struktur** (`@Array(16) final List<Kolor> paleta`), pola o zmiennej długości (długość z innego pola) i walidacja `magic` w `fromBytes`. Na tym etapie generator zaczyna przypominać parser opisany deklaratywnie. Szerzej o parserach formatów binarnych opowiada osobny tutorial o parsowaniu w Darcie.
- **Wspólny plik dla wielu generatorów.** `build` 5.0 i `build_runner` 2.17 dodały eksperymentalny `BuildStep.librarySourceSink` (`adds_to_library: true` w `build.yaml`), w którym `build_runner` sam dopisuje brakującą dyrektywę `part`. `source_gen` 4.3.1 jeszcze z niego nie korzysta, więc projekt zostaje przy `SharedPartBuilder`.

## Ściągawka

| Element | Rozwiązanie w projekcie | Na co uważać |
|---------|-------------------------|--------------|
| adnotacje | osobny pakiet `binstruct_annotation`, zwykła zależność | generator zależy od niego, aplikacja nie zależy od generatora |
| importy w pliku `part` | pakiet adnotacji eksportuje `dart:typed_data` | plik `part` nie może mieć własnych importów |
| kolejność bajtów | `ByteOrder` w `@BinaryStruct(endian: ...)` | odczyt enuma z `DartObject` przez `variable?.name` |
| typ elementu tablicy | wynika z typu pola (`Float32List` → `F32`) | `@Array` na `List<double>` to błąd generowania |
| struktury zagnieżdżone | pole typu innej klasy `@BinaryStruct` | wywołujemy jej publiczne `fromBytes`/`writeTo`, bo `_$...` jest prywatne w jej bibliotece |
| kontrola rozmiaru | `@BinaryStruct(size: 36)` | odpowiednik `static_assert` z C — błąd buildu zamiast błędu formatu |
| wyrównanie | `@BinaryStruct(aligned: true)` | `ByteData` czyta też niewyrównane dane, ale GPU i FFI tego zwykle nie lubią |
| błędy | `InvalidGenerationSource(element: ...)` | pole `todo` **nie** pojawia się w wyjściu `build_runner` |
| wydajność | kod generowany ≈ ręczny | wersja interpretowana w czasie wykonania jest kilka razy wolniejsza |

---

## Podsumowanie

1. Generator dzieli się na trzy pakiety: lekkie adnotacje (zwykła zależność), generator (`dev_dependency`) i kod użytkownika. Pakiet adnotacji może eksportować biblioteki, których potrzebuje wygenerowany plik `part`.
2. Warto oddzielić analizę od emisji. Analiza zamienia elementy analizatora na prosty model (pola, przesunięcia, rozmiary) i waliduje deklaracje. Emisja zamienia model na tekst.
3. W `analyzer` 14 pola z kodu źródłowego rozpoznajesz przez `isOriginDeclaration` (`isSynthetic` usunięto), enum z adnotacji przez `DartObject.variable?.name`, a typy adnotacji przez `TypeChecker.typeNamed`/`typeNamedLiterally`.
4. Każdy błąd deklaracji kończy build komunikatem z linią i kolumną. Dla konstruktora bez nazwy pozycję daje `fragment:`, nie `element:`. Wskazówki wpisuj do komunikatu, bo `todo` nie jest wypisywane.
5. `@BinaryStruct(size: ...)` i `aligned: true` zamieniają założenia o formacie w kontrole czasu buildu.
6. Testuj na dwóch poziomach. `build_test` sprawdza tekst wyjścia i błędy, a testy wygenerowanego kodu sprawdzają złote bajty i zapis z odczytem przy niezerowym przesunięciu.
7. Kod generowany jest tak szybki jak ręczny. Interpretacja opisu pól w czasie wykonania jest kilka razy wolniejsza, a `dart:mirrors` w AOT nie istnieje.
8. W generowanym kodzie dbaj o higienę nazw. Każdy identyfikator wprowadzony przez generator może zderzyć się z nazwą użytkownika.

---

## Ćwiczenia

### Ćwiczenie 1: Kolor spoza zakresu (Przewidź wynik)

Co wypisze program? `Kolor` to struktura z sekcji 6 (cztery pola `@U8()`).

```dart
// Plik: siatka/bin/obciecie.dart
import 'dart:typed_data';

import 'package:siatka/siatka.dart';

void main() {
  final d = ByteData(Kolor.sizeInBytes);
  const Kolor(300, -1, 128, 255).writeTo(d);
  final k = Kolor.fromBytes(d);
  print('(${k.r}, ${k.g}, ${k.b}, ${k.a})');
}
```

<details><summary>Odpowiedź</summary>

```
(44, 255, 128, 255)
```

Wygenerowany `writeTo` wywołuje `d.setUint8(offset, v.r)`, a `ByteData.setUint8` zapisuje tylko 8 najmłodszych bitów, bez wyjątku. 300 = 0x12C, więc zostaje 0x2C = 44. −1 w uzupełnieniu do dwóch to same jedynki, czyli 255. Generator nie sprawdza zakresu, bo pole jest typu `int`. Jeśli format tego wymaga, emiter może dopisać `RangeError.checkValueInInterval(v.r, 0, 255, 'r')` w `writeTo`. Kosztuje to jedno porównanie na pole.

</details>

### Ćwiczenie 2: Pole o nazwie `d` (Znajdź błąd)

Pierwsza wersja emitera tablic wyglądała tak:

```dart
    for (final p in uklad.pola.whereType<PoleTablica>()) {
      final e = p.element;
      b
        ..writeln('  final ${p.nazwa} = ${e.lista}(${p.dlugosc});')
        ..writeln('  for (var i = 0; i < ${p.dlugosc}; i++) {')
        ..writeln('    ${p.nazwa}[i] = '
            '${odczyt(e, '${adres(p.przesuniecie)} + ${e.rozmiar} * i')};')
        ..writeln('  }');
    }
```

Dla struktury Wierzcholek działała poprawnie. Ktoś zadeklarował jednak:

```dart
@BinaryStruct()
class Probka {
  @Array(2)
  final Uint16List d;
  Probka(this.d);
  factory Probka.fromBytes(ByteData b) => _$ProbkaFromBytes(b, 0);
}
```

`build_runner` kończy się sukcesem, a mimo to pakiet się nie kompiluje. Co jest nie tak i jak to naprawić w generatorze?

<details><summary>Odpowiedź</summary>

Wygenerowana funkcja:

```dart
Probka _$ProbkaFromBytes(ByteData d, int offset) {
  final d = Uint16List(2);
  for (var i = 0; i < 2; i++) {
    d[i] = d.getUint16(offset + 2 * i, Endian.little);
  }
  return Probka(d);
}
```

Zmienna lokalna `d` przesłania parametr `ByteData d`. Kod jest składniowo poprawny, więc `dart_style` go formatuje i `build_runner` zapisuje plik. Błąd zgłasza dopiero analizator:

```console
$ dart analyze lib
  error - blad.g.dart:14:14 - The method 'getUint16' isn't defined for the type 'Uint16List'. Try correcting the name to the name of an existing method, or defining a method named 'getUint16'. - undefined_method
```

To błąd **higieny nazw** w generatorze, nie w kodzie użytkownika. Poprawka w wersji z sekcji 5: zmienne lokalne mają prefiks `$` (`final $d = Uint16List(2);`), którego użytkownik praktycznie nie używa w nazwach pól. Pewniejsze, ale mniej czytelne rozwiązania to unikalne nazwy z licznikiem albo walidacja, która odrzuca pola o nazwach zarezerwowanych (`d`, `offset`, `v`, `i`). Wersja z rozwiniętymi tablicami z ćwiczenia 3 w ogóle nie tworzy zmiennych lokalnych.

</details>

### Ćwiczenie 3: Krótkie tablice bez pętli (Przepisz idiomatycznie)

Dla `@Array(3)` generator emituje zmienną lokalną i pętlę `for`. Kod ręczny z sekcji 10 tworzy tablicę jednym wyrażeniem z kaskadą `..[0] = ...`. Przepisz emiter tak, żeby tablice do 4 elementów były rozwijane w miejscu argumentu konstruktora (bez zmiennej lokalnej), a w `writeTo` zapisywane osobnymi wywołaniami `set...`. Dłuższe tablice niech zostaną przy pętli.

<details><summary>Rozwiązanie referencyjne</summary>

W `generator.dart`:

```dart
/// Tablice do tej długości generator rozwija bez pętli.
const maksRozwiniecie = 4;
```

Zmienne lokalne tworzymy tylko dla długich tablic:

```dart
    for (final p in uklad.pola.whereType<PoleTablica>()) {
      if (p.dlugosc <= maksRozwiniecie) continue;
      // ... dalej jak w sekcji 5
```

W wyrażeniu `switch` dochodzi przypadek z wzorcem relacyjnym na polu `dlugosc`, umieszczony **przed** ogólnym `PoleTablica()`:

```dart
        PoleTablica(dlugosc: <= maksRozwiniecie) => [
          '${p.element.lista}(${p.dlugosc})',
          for (var i = 0; i < p.dlugosc; i++)
            '..[$i] = '
                '${odczyt(p.element, adres(p.przesuniecie + i * p.element.rozmiar))}',
        ].join(),
        PoleTablica() => '\$${p.nazwa}',
```

W `writeTo` po kontroli długości:

```dart
          if (p.dlugosc <= maksRozwiniecie) {
            for (var i = 0; i < p.dlugosc; i++) {
              final gdzie = adres(p.przesuniecie + i * e.rozmiar);
              b.writeln('  ${zapis(e, gdzie, 'v.${p.nazwa}[$i]')}');
            }
          } else {
            b
              ..writeln('  for (var i = 0; i < ${p.dlugosc}; i++) {')
              ..writeln(
                '    ${zapis(e, '${adres(p.przesuniecie)} + ${e.rozmiar} * i', 'v.${p.nazwa}[i]')}',
              )
              ..writeln('  }');
          }
```

Wygenerowany dekoder wierzchołka:

```dart
Wierzcholek _$WierzcholekFromBytes(ByteData d, int offset) {
  return Wierzcholek(
    Float32List(3)
      ..[0] = d.getFloat32(offset, Endian.little)
      ..[1] = d.getFloat32(offset + 4, Endian.little)
      ..[2] = d.getFloat32(offset + 8, Endian.little),
    Float32List(3)
      ..[0] = d.getFloat32(offset + 12, Endian.little)
      ..[1] = d.getFloat32(offset + 16, Endian.little)
      ..[2] = d.getFloat32(offset + 20, Endian.little),
    Float32List(2)
      ..[0] = d.getFloat32(offset + 24, Endian.little)
      ..[1] = d.getFloat32(offset + 28, Endian.little),
    Kolor.fromBytes(d, offset + 32),
  );
}
```

Testy z sekcji 8 nadal przechodzą: test generatora używa tylko pól prymitywnych. Testy z sekcji 9 też, bo zachowanie się nie zmieniło. W moich pomiarach AOT obie wersje mieściły się w rozrzucie pomiaru:

```console
$ ./bench_cw
generowany     148 ms    37.1 ns/wierzchołek
ręczny         116 ms    29.0 ns/wierzchołek
dynamiczny     619 ms   155.0 ns/wierzchołek
sumy zgodne: true
$ ./bench_cw
generowany     153 ms    38.4 ns/wierzchołek
ręczny         146 ms    36.5 ns/wierzchołek
dynamiczny     903 ms   225.8 ns/wierzchołek
sumy zgodne: true
```

(Przykładowe wyjście, zależy od maszyny.) Zysk dotyczy więc głównie czytelności wygenerowanego kodu i higieny nazw. Kompilator AOT dobrze radzi sobie z krótkimi pętlami o stałej liczbie obrotów. Decyzji o rozwijaniu pętli nie podejmuj bez pomiaru.

</details>

### Ćwiczenie 4: Adnotacja `@Bool()` (Zadanie)

Dodaj adnotację `@Bool()`: pole typu `bool` zapisane na jednym bajcie (0 albo 1, przy odczycie każda wartość różna od 0 to `true`). Zastosowanie `@Bool()` na polu innego typu ma kończyć build błędem z pozycją. Sprawdź na strukturze materiału:

```dart
@BinaryStruct(size: 6)
class Material {
  @U16()
  final int tekstura;
  @Bool()
  final bool dwustronny;
  @Bool()
  final bool przezroczysty;
  @U16()
  final int shader;
  // konstruktor, fromBytes, writeTo jak w Kolor
}
```

| Wywołanie | Wynik |
|-----------|-------|
| `Material(7, true, false, 513).writeTo(d)` | bajty `[7, 0, 1, 0, 1, 2]` |
| `Material.fromBytes(d)` | `7 true false 513` |

Wskazówka: zacznij od nowej podklasy `Pole` i uruchom `dart analyze` na generatorze.

<details><summary>Rozwiązanie referencyjne</summary>

W pakiecie adnotacji:

```dart
/// Wartość logiczna zapisana na jednym bajcie (0 albo 1).
class Bool extends BinaryField {
  const Bool();
}
```

W `uklad.dart` dochodzi nowy rodzaj pola:

```dart
class PoleLogiczne extends Pole {
  PoleLogiczne(super.nazwa, super.przesuniecie);
  @override
  int get rozmiar => 1;
  @override
  int get wyrownanie => 1;
}
```

Zaraz po dodaniu tej klasy analizator wskazuje oba miejsca w emiterze, bo `Pole` jest `sealed`:

```console
$ dart analyze
  error - lib/src/generator.dart:59:23 - The type 'Pole' isn't exhaustively matched by the switch cases since it doesn't match the pattern 'PoleLogiczne()'. Try adding a wildcard pattern or cases that match 'PoleLogiczne()'. - non_exhaustive_switch_expression
  error - lib/src/generator.dart:78:7 - The type 'Pole' isn't exhaustively matched by the switch cases since it doesn't match the pattern 'PoleLogiczne()'. Try adding a default case or cases that match 'PoleLogiczne()'. - non_exhaustive_switch_statement

2 issues found.
```

W `_analizujPole`, zaraz po odczytaniu `rodzaj`:

```dart
  if (rodzaj == 'Bool') {
    if (!typ.isDartCoreBool) {
      throw InvalidGenerationSource(
        '@Bool wymaga pola typu bool, a `$nazwa` ma typ ${typ.getDisplayString()}.',
        element: f,
      );
    }
    return PoleLogiczne(nazwa, przesuniecie);
  }
```

W emiterze dwa nowe przypadki:

```dart
        PoleLogiczne() => 'd.getUint8(${adres(p.przesuniecie)}) != 0',
```

```dart
        case PoleLogiczne():
          b.writeln(
            '  d.setUint8(${adres(p.przesuniecie)}, v.${p.nazwa} ? 1 : 0);',
          );
```

Wygenerowany kod:

```dart
const int _$MaterialSizeInBytes = 6;

Material _$MaterialFromBytes(ByteData d, int offset) {
  return Material(
    d.getUint16(offset, Endian.little),
    d.getUint8(offset + 2) != 0,
    d.getUint8(offset + 3) != 0,
    d.getUint16(offset + 4, Endian.little),
  );
}

void _$MaterialWriteTo(Material v, ByteData d, int offset) {
  d.setUint16(offset, v.tekstura, Endian.little);
  d.setUint8(offset + 2, v.dwustronny ? 1 : 0);
  d.setUint8(offset + 3, v.przezroczysty ? 1 : 0);
  d.setUint16(offset + 4, v.shader, Endian.little);
}
```

Program sprawdzający:

```dart
// Plik: siatka/bin/material.dart
import 'dart:typed_data';

import 'package:siatka/material.dart';

void main() {
  final d = ByteData(6);
  Material(7, true, false, 513).writeTo(d);
  print(d.buffer.asUint8List());
  final m = Material.fromBytes(d);
  print('${m.tekstura} ${m.dwustronny} ${m.przezroczysty} ${m.shader}');
}
// Oczekiwane wyjście:
// [7, 0, 1, 0, 1, 2]
// 7 true false 513
```

</details>

---

**Poprzedni moduł:** [3.2 Debugowanie i wydajność generatorów](../03-testy-i-debugowanie/02-debugowanie-wydajnosc.md)
**Spis treści:** [README](../README.md)

