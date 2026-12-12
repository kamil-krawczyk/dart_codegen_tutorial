---
id: "2.1"
title: "Najprostszy generator: skrypt w tool/"
difficulty: "intermediate"
section: "02-wlasne-generatory"
prerequisites:
  - "Generowanie kodu w pigułce"
  - "dart:math i dart:typed_data"
  - "Testowanie z package:test"
---

# 2.1 Najprostszy generator: skrypt w tool/

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [0.1 Generowanie kodu w pigułce](../00-start/01-generowanie-kodu-w-pigulce.md), [dart:math i dart:typed_data](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/10-standard-library/06-dart-math-typed.md), [Testowanie z package:test](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/11-testing/01-testing.md)
- **Cele nauki:**
  1. Napisać generator jako zwykły program `tool/generate.dart`, bez `build_runner`, czytający opis w prostym DSL.
  2. Formatować wynik przez `package:dart_style` (`DartFormatter` z obowiązkowym `languageVersion`) i świadomie wyłączać formatowanie dla tablic.
  3. Generować tablice przeglądowe (*lookup tables*, LUT) i uczciwie zmierzyć, ile to daje w porównaniu z obliczeniem w czasie wykonania.
  4. Pilnować aktualności wygenerowanych plików testem i trybem `--check` w CI.

---

Nie każdy generator potrzebuje `build_runner`. Jeśli wejściem **nie jest kod Darta** (plik opisu, tabela, specyfikacja formatu) albo wejście zmienia się rzadko, najprostszy jest zwykły skrypt: czyta opis, składa tekst, formatuje go i zapisuje do `lib/`. Wynik commitujesz jak zwykły kod. Nie ma faz, cache'u ani zależności od analizatora w projekcie — jest za to jedna nowa odpowiedzialność: ktoś musi pamiętać, żeby skrypt uruchomić. Tę odpowiedzialność przejmuje test.

---

## 1. Kiedy skrypt, a kiedy `build_runner`

| Wejście | Lepszy wybór | Dlaczego |
|---------|--------------|----------|
| plik opisu (DSL, JSON, YAML, CSV), zmieniany rzadko | skrypt w `tool/` | brak kosztu `build_runner` w każdym buildzie, wynik czytelny w przeglądzie kodu |
| dane zewnętrzne (tabele Unicode, profil kolorów, specyfikacja opkodów) | skrypt w `tool/` | często pobierane z sieci — tego nie chcesz w każdym buildzie |
| stałe matematyczne (CRC, sinus, gamma) | skrypt albo… nic (sekcja 4) | wynik nigdy się nie zmienia |
| adnotacje na klasach Darta | `build_runner` + `source_gen` (moduły [2.2](02-pierwszy-builder.md)–[2.3](03-source-gen-adnotacje.md)) | potrzebujesz rozwiązanych typów z analizatora |
| kod zależny od wielu plików Darta, zmieniany co chwilę | `build_runner` | inkrementalność i `watch` |

Nasz przykład: backend renderujący odbiera od interfejsu graficznego **strumień poleceń rysowania** w formacie binarnym: bajt opkodu, potem argumenty. Lista opkodów żyje w jednym pliku tekstowym, z którego generujemy kod Darta — a w realnym projekcie także nagłówek C dla drugiej strony (o tej stronie opowiada równoległy tutorial o integracji FFI).

---

## 2. Opis w DSL i generator

Plik opisu — tak prosty, żeby edytował go każdy w zespole:

```text
# tool/opkody.txt
# Strumień poleceń rysowania: kod  nazwa  argumenty
0x01  przesun   f32 x, f32 y
0x02  linia     f32 x, f32 y
0x03  krzywa    f32 c1x, f32 c1y, f32 c2x, f32 c2y, f32 x, f32 y
0x10  kolor     u32 argb
0x11  grubosc   f32 szerokosc
0xFF  koniec
```

Zależności generatora są tylko deweloperskie:

```yaml
# pubspec.yaml
name: rysunek
publish_to: none
environment:
  sdk: ^3.14.0
dev_dependencies:
  dart_style: ^3.1.14
  pub_semver: ^2.2.0
  test: ^1.25.0
```

Logikę generowania trzymamy w osobnej bibliotece `tool/generatory.dart` — tak, żeby skrypt i test mogły jej użyć bez uruchamiania `main`. Każdy generator to **czysta funkcja**: tekst wejściowy → tekst wyjściowy. Nie czyta plików, nie zna czasu ani katalogu roboczego — dzięki temu daje się testować i porównywać.

```dart
// tool/generatory.dart (część 1: wspólne i opkody)
import 'dart:math' as math;

import 'package:dart_style/dart_style.dart';
import 'package:pub_semver/pub_semver.dart';

const naglowek =
    '// GENERATED CODE - DO NOT MODIFY BY HAND\n'
    '// Wygeneruj ponownie: dart run tool/generate.dart\n';

final _formatter = DartFormatter(languageVersion: Version(3, 14, 0));

String sformatuj(String kod, String nazwa) =>
    _formatter.format(kod, uri: nazwa);

// ---------------------------------------------------------------- opkody (DSL)

const _rozmiary = {'u8': 1, 'u16': 2, 'u32': 4, 'f32': 4};

class BladOpisu implements Exception {
  final String plik;
  final int linia;
  final String komunikat;
  BladOpisu(this.plik, this.linia, this.komunikat);
  @override
  String toString() => '$plik:$linia: $komunikat';
}

String generujOpkody(String opis, {String plik = 'tool/opkody.txt'}) {
  final wpisy = <({int kod, String nazwa, List<(String, String)> argumenty})>[];
  final linie = opis.split('\n');
  for (var i = 0; i < linie.length; i++) {
    final linia = linie[i].trim();
    if (linia.isEmpty || linia.startsWith('#')) continue;
    final m = RegExp(r'^(0x[0-9A-Fa-f]{2})\s+([a-z][a-zA-Z0-9]*)\s*(.*)$')
        .firstMatch(linia);
    if (m == null) throw BladOpisu(plik, i + 1, 'niepoprawna linia: $linia');
    final kod = int.parse(m[1]!);
    if (wpisy.any((w) => w.kod == kod)) {
      throw BladOpisu(plik, i + 1, 'powtórzony kod ${m[1]}');
    }
    final argumenty = <(String, String)>[];
    for (final a in m[3]!.split(',').where((s) => s.trim().isNotEmpty)) {
      final [typ, nazwa] = a.trim().split(RegExp(r'\s+'));
      if (!_rozmiary.containsKey(typ)) {
        throw BladOpisu(plik, i + 1, "nieznany typ '$typ'");
      }
      argumenty.add((typ, nazwa));
    }
    wpisy.add((kod: kod, nazwa: m[2]!, argumenty: argumenty));
  }

  String hex(int k) => '0x${k.toRadixString(16).padLeft(2, '0').toUpperCase()}';
  final b = StringBuffer(naglowek)
    ..writeln('// Źródło: $plik')
    ..writeln()
    ..writeln('enum Opkod {');
  for (final w in wpisy) {
    final rozmiar = w.argumenty.fold(0, (s, a) => s + _rozmiary[a.$1]!);
    final opisArg = w.argumenty.map((a) => '${a.$1} ${a.$2}').join(', ');
    b
      ..writeln(
        '  /// `${hex(w.kod)}` ${opisArg.isEmpty ? '(bez argumentów)' : opisArg}',
      )
      ..writeln('  ${w.nazwa}(${hex(w.kod)}, $rozmiar),');
  }
  b
    ..writeln(';')
    ..writeln('const Opkod(this.kod, this.rozmiarArgumentow);')
    ..writeln('final int kod;')
    ..writeln('/// Liczba bajtów argumentów po bajcie opkodu.')
    ..writeln('final int rozmiarArgumentow;')
    ..writeln('static Opkod? zKodu(int kod) => switch (kod) {');
  for (final w in wpisy) {
    b.writeln('${hex(w.kod)} => ${w.nazwa},');
  }
  b
    ..writeln('_ => null,')
    ..writeln('};')
    ..writeln('}');
  return sformatuj(b.toString(), 'opkody.g.dart');
}
```

Zwróć uwagę na trzy decyzje:

- **Walidacja w czasie generowania.** Powtórzony kod albo nieznany typ to `BladOpisu` z numerem linii — błąd wychodzi u autora opisu, a nie jako tajemniczy błąd dekodowania w aplikacji.
- **Wcięcia nie mają znaczenia.** Tekst składany w `StringBuffer` jest „brzydki” (część linii bez wcięcia), bo i tak przechodzi przez formatter. Generator zajmuje się treścią, formatter wyglądem.
- **`zKodu` jako `switch`, nie lista 256 elementów.** Kompilator i tak zamienia gęsty `switch` po stałych `int` na skok przez tablicę, a wygenerowany kod pozostaje krótki i czytelny.

Wynik (plik w całości):

```dart
// lib/src/generated/opkody.g.dart — WYGENEROWANY
// GENERATED CODE - DO NOT MODIFY BY HAND
// Wygeneruj ponownie: dart run tool/generate.dart
// Źródło: tool/opkody.txt

enum Opkod {
  /// `0x01` f32 x, f32 y
  przesun(0x01, 8),

  /// `0x02` f32 x, f32 y
  linia(0x02, 8),

  /// `0x03` f32 c1x, f32 c1y, f32 c2x, f32 c2y, f32 x, f32 y
  krzywa(0x03, 24),

  /// `0x10` u32 argb
  kolor(0x10, 4),

  /// `0x11` f32 szerokosc
  grubosc(0x11, 4),

  /// `0xFF` (bez argumentów)
  koniec(0xFF, 0);

  const Opkod(this.kod, this.rozmiarArgumentow);
  final int kod;

  /// Liczba bajtów argumentów po bajcie opkodu.
  final int rozmiarArgumentow;
  static Opkod? zKodu(int kod) => switch (kod) {
    0x01 => przesun,
    0x02 => linia,
    0x03 => krzywa,
    0x10 => kolor,
    0x11 => grubosc,
    0xFF => koniec,
    _ => null,
  };
}
```

Komentarze `///` z opisem argumentów to nie ozdoba: IDE pokaże je po najechaniu na `Opkod.krzywa`, więc nikt nie musi otwierać pliku opisu.

---

## 3. `dart_style`: formatowanie wygenerowanego kodu

Formatter, którego używa `dart format`, jest zwykłym pakietem `dart_style`. W wersji 3.x konstruktor `DartFormatter` **wymaga** wersji języka:

```dart
// probe/brak.dart
// ❌ BŁĄD KOMPILACJI
import 'package:dart_style/dart_style.dart';

final f = DartFormatter();
void main() {}
```

```console
$ dart run probe/brak.dart
probe/brak.dart:3:24: Error: Required named parameter 'languageVersion' must be provided.
final f = DartFormatter();
                       ^
~/.pub-cache/hosted/pub.dev/dart_style-3.1.14/lib/src/dart_formatter.dart:101:3: Context: Found this candidate, but the arguments don't match.
  DartFormatter({
```

Wersja języka decyduje o **stylu**: do 3.6 włącznie formatter używa starego stylu „short”, od 3.7 — stylu „tall” z automatycznymi przecinkami końcowymi (szczegóły w [module o `dart format`](https://github.com/kamil-krawczyk/dart_cli_tutorial/blob/main/04-jakosc-kodu/02-dart-format.md)). Podaj tę samą wersję, co dolne ograniczenie `sdk:` w `pubspec.yaml` pakietu, który dostanie wygenerowany plik — wtedy `dart format` w CI niczego w nim nie zmieni. Masz też do dyspozycji `DartFormatter.latestLanguageVersion` (dla `dart_style` 3.1.14 to `3.14.0`), ale ta wartość zmienia się razem z wersją pakietu, a więc wygenerowany plik może się zmienić po samym `dart pub upgrade`.

```dart
// probe/fmt.dart
import 'package:dart_style/dart_style.dart';
import 'package:pub_semver/pub_semver.dart';

const kod = 'final punkty = [Punkt(1, 2), Punkt(3, 4), Punkt(5, 6), Punkt(7, 8), Punkt(9, 10)];';

void main() {
  for (final v in [Version(3, 6, 0), Version(3, 14, 0)]) {
    print('--- $v');
    print(DartFormatter(languageVersion: v).format(kod));
  }
  try {
    DartFormatter(languageVersion: Version(3, 14, 0)).format('void main() {');
  } on FormatterException catch (e) {
    print(e.message());
  }
}
// Oczekiwane wyjście:
// --- 3.6.0
// final punkty = [
//   Punkt(1, 2),
//   Punkt(3, 4),
//   Punkt(5, 6),
//   Punkt(7, 8),
//   Punkt(9, 10)
// ];
//
// --- 3.14.0
// final punkty = [
//   Punkt(1, 2),
//   Punkt(3, 4),
//   Punkt(5, 6),
//   Punkt(7, 8),
//   Punkt(9, 10),
// ];
//
// Could not format because the source could not be parsed:
//
// line 1, column 14 of .: Expected to find '}'.
//   ╷
// 1 │ void main() {
//   │              ^
//   ╵
```

Formatter jest też **pierwszym testem generatora**: musi sparsować kod, więc niedomknięty nawias czy brakujący średnik w szablonie kończy się `FormatterException` z pozycją, zanim cokolwiek trafi na dysk. Parametr `uri:` w `format` trafia do komunikatu zamiast kropki — dlatego `sformatuj` przekazuje nazwę pliku.

> **Pułapka:** formatter sprawdza tylko składnię, nie typy. Odwołanie do nieistniejącej klasy przejdzie przez generator i wyjdzie dopiero w `dart analyze`. Dlatego w CI po generowaniu zawsze uruchamiaj analizator.

### Tablice: `// dart format off`

Formatter w stylu „tall” rozbija długą listę na jeden element w linii — 256 wartości CRC dałoby 256 linii. Komentarze `// dart format off` / `// dart format on` (obsługiwane od stylu 3.7) wyłączają formatowanie fragmentu, więc generator sam układa wartości po 8 w wierszu:

```dart
// tool/generatory.dart (część 2: tablice)
/// Zapisuje listę liczb po [naWiersz] w wierszu, poza kontrolą formatera.
String _tablica(
  String nazwa,
  String typ,
  List<int> wartosci, {
  int naWiersz = 8,
  int cyfry = 8,
}) {
  final b = StringBuffer()
    ..writeln('// dart format off')
    ..writeln('const List<$typ> $nazwa = [');
  for (var i = 0; i < wartosci.length; i += naWiersz) {
    final wiersz = wartosci
        .skip(i)
        .take(naWiersz)
        .map((v) => '0x${v.toRadixString(16).padLeft(cyfry, '0')}');
    b.writeln('  ${wiersz.join(', ')},');
  }
  b
    ..writeln('];')
    ..writeln('// dart format on');
  return b.toString();
}

List<int> tablicaCrc32() => [
  for (var n = 0; n < 256; n++)
    () {
      var c = n;
      for (var k = 0; k < 8; k++) {
        c = (c & 1) != 0 ? 0xEDB88320 ^ (c >>> 1) : c >>> 1;
      }
      return c;
    }(),
];

/// sRGB (8 bitów) -> jasność liniowa w 16 bitach.
List<int> tablicaGamma() => [
  for (var i = 0; i < 256; i++)
    () {
      final s = i / 255;
      final lin = s <= 0.04045
          ? s / 12.92
          : math.pow((s + 0.055) / 1.055, 2.4).toDouble();
      return (lin * 65535).round();
    }(),
];

String generujTablice() {
  final b = StringBuffer(naglowek)
    ..writeln()
    ..writeln('/// Tablica CRC-32 (wielomian 0xEDB88320).')
    ..write(_tablica('crc32Tablica', 'int', tablicaCrc32()))
    ..writeln()
    ..writeln('/// sRGB 0..255 -> liniowo 0..65535.')
    ..write(_tablica('srgbDoLiniowego', 'int', tablicaGamma(), cyfry: 4));
  return sformatuj(b.toString(), 'tablice.g.dart');
}
```

Fragment wyniku (78 linii zamiast ponad 500):

```dart
// lib/src/generated/tablice.g.dart — WYGENEROWANY, początek i koniec
// GENERATED CODE - DO NOT MODIFY BY HAND
// Wygeneruj ponownie: dart run tool/generate.dart

/// Tablica CRC-32 (wielomian 0xEDB88320).
// dart format off
const List<int> crc32Tablica = [
  0x00000000, 0x77073096, 0xee0e612c, 0x990951ba, 0x076dc419, 0x706af48f, 0xe963a535, 0x9e6495a3,
  0x0edb8832, 0x79dcb8a4, 0xe0d5e91e, 0x97d2d988, 0x09b64c2b, 0x7eb17cbd, 0xe7b82d07, 0x90bf1d91,
  // ... 30 kolejnych wierszy ...
];
// dart format on

/// sRGB 0..255 -> liniowo 0..65535.
// dart format off
const List<int> srgbDoLiniowego = [
  0x0000, 0x0014, 0x0028, 0x003c, 0x0050, 0x0063, 0x0077, 0x008b,
  0x009f, 0x00b3, 0x00c7, 0x00db, 0x00f1, 0x0108, 0x0120, 0x0139,
  // ... 28 kolejnych wierszy ...
  0xdf11, 0xe12e, 0xe34e, 0xe571, 0xe797, 0xe9c0, 0xebec, 0xee1b,
  0xf04d, 0xf282, 0xf4ba, 0xf6f5, 0xf933, 0xfb74, 0xfdb8, 0xffff,
];
// dart format on
```

Plik przechodzi kontrolę formatowania SDK bez zmian — znaczniki respektuje zarówno pakiet, jak i `dart format`:

```console
$ dart format --output=none --set-exit-if-changed lib
Formatted 2 files (0 changed) in 0.01 seconds.
```

---

## 4. Tablice przeglądowe: czy to się w ogóle opłaca?

Biblioteka pakietu korzysta z wygenerowanego kodu jak z każdego innego:

```dart
// lib/rysunek.dart
import 'dart:typed_data';

import 'src/generated/tablice.g.dart';

export 'src/generated/opkody.g.dart';

/// CRC-32 z wygenerowanej tablicy `const`.
int crc32(Uint8List dane) {
  var c = 0xFFFFFFFF;
  for (final b in dane) {
    c = crc32Tablica[(c ^ b) & 0xFF] ^ (c >>> 8);
  }
  return c ^ 0xFFFFFFFF;
}

/// Linearyzacja kanału sRGB przez wygenerowaną tablicę.
int srgbNaLiniowy(int s) => srgbDoLiniowego[s];
```

```dart
// bin/polecenia.dart
import 'dart:typed_data';

import 'package:rysunek/rysunek.dart';

/// Dekoduje strumień poleceń, używając wygenerowanego `Opkod`.
void wypisz(ByteData bd) {
  var i = 0;
  while (i < bd.lengthInBytes) {
    final op = Opkod.zKodu(bd.getUint8(i));
    if (op == null) {
      print('nieznany opkod 0x${bd.getUint8(i).toRadixString(16)} @ $i');
      return;
    }
    print('${op.name.padRight(8)} ${op.rozmiarArgumentow} B argumentów');
    if (op == Opkod.koniec) return;
    i += 1 + op.rozmiarArgumentow;
  }
}

void main() {
  final b = BytesBuilder()
    ..addByte(Opkod.przesun.kod)
    ..add(Uint8List(8))
    ..addByte(Opkod.kolor.kod)
    ..add(Uint8List(4))
    ..addByte(Opkod.koniec.kod);
  final dane = b.toBytes();
  wypisz(ByteData.sublistView(dane));
  print('crc32: 0x${crc32(dane).toRadixString(16)}');
  print(
    'crc32("123456789"): 0x${crc32(Uint8List.fromList('123456789'.codeUnits)).toRadixString(16)}',
  );
  print('srgb 128 -> ${srgbNaLiniowy(128)} / 65535');
}
// Oczekiwane wyjście:
// przesun  8 B argumentów
// kolor    4 B argumentów
// koniec   0 B argumentów
// crc32: 0x40fc3519
// crc32("123456789"): 0xcbf43926
// srgb 128 -> 14146 / 65535
```

`0xcbf43926` to standardowa wartość kontrolna CRC-32 dla `"123456789"` — tablica jest poprawna.

Teraz pomiar. Porównujemy trzy warianty CRC-32 (tablica `const` z generatora, ta sama tablica liczona przy pierwszym użyciu, brak tablicy) i dwa warianty gammy (LUT kontra `math.pow` na każdym pikselu):

```dart
// bin/porownanie.dart
import 'dart:math' as math;
import 'dart:typed_data';

import 'package:rysunek/rysunek.dart';

// Wariant B: ta sama tablica liczona w czasie wykonania, przy pierwszym użyciu.
final Uint32List _tablicaRuntime = () {
  final t = Uint32List(256);
  for (var n = 0; n < 256; n++) {
    var c = n;
    for (var k = 0; k < 8; k++) {
      c = (c & 1) != 0 ? 0xEDB88320 ^ (c >>> 1) : c >>> 1;
    }
    t[n] = c;
  }
  return t;
}();

int crc32Runtime(Uint8List dane) {
  var c = 0xFFFFFFFF;
  for (final b in dane) {
    c = _tablicaRuntime[(c ^ b) & 0xFF] ^ (c >>> 8);
  }
  return c ^ 0xFFFFFFFF;
}

// Wariant C: bez tablicy, bit po bicie.
int crc32BezTablicy(Uint8List dane) {
  var c = 0xFFFFFFFF;
  for (final b in dane) {
    c ^= b;
    for (var k = 0; k < 8; k++) {
      c = (c & 1) != 0 ? 0xEDB88320 ^ (c >>> 1) : c >>> 1;
    }
  }
  return c ^ 0xFFFFFFFF;
}

int srgbPow(int s) {
  final x = s / 255;
  final lin = x <= 0.04045 ? x / 12.92 : math.pow((x + 0.055) / 1.055, 2.4);
  return (lin * 65535).round();
}

void zmierz(String nazwa, int Function() f) {
  f(); // rozgrzewka (JIT)
  final sw = Stopwatch()..start();
  final wynik = f();
  print(
    '${nazwa.padRight(22)} ${sw.elapsedMilliseconds.toString().padLeft(5)} ms  ($wynik)',
  );
}

void main() {
  final sw = Stopwatch()..start();
  _tablicaRuntime.length; // wymusza inicjalizację
  print('budowa tablicy w runtime: ${sw.elapsedMicroseconds} µs');

  final dane = Uint8List(16 << 20); // 16 MiB
  for (var i = 0; i < dane.length; i++) {
    dane[i] = i * 31;
  }
  zmierz('crc32 tablica const', () => crc32(dane));
  zmierz('crc32 tablica runtime', () => crc32Runtime(dane));
  zmierz('crc32 bez tablicy', () => crc32BezTablicy(dane));

  final piksele = Uint8List(4 << 20); // 4 Mi kanałów
  for (var i = 0; i < piksele.length; i++) {
    piksele[i] = i * 7;
  }
  zmierz('gamma LUT', () {
    var s = 0;
    for (final p in piksele) {
      s += srgbNaLiniowy(p);
    }
    return s;
  });
  zmierz('gamma math.pow', () {
    var s = 0;
    for (final p in piksele) {
      s += srgbPow(p);
    }
    return s;
  });
}
// Przykładowe wyjście (zależy od maszyny) — dart run (JIT):
// budowa tablicy w runtime: 468 µs
// crc32 tablica const       99 ms  (840789857)
// crc32 tablica runtime    223 ms  (840789857)
// crc32 bez tablicy        866 ms  (840789857)
// gamma LUT                 13 ms  (85489467392)
// gamma math.pow            93 ms  (85489467392)
```

Ten sam program skompilowany AOT (`dart compile exe bin/porownanie.dart -o porownanie`):

```console
$ ./porownanie
budowa tablicy w runtime: 10 µs
crc32 tablica const       91 ms  (840789857)
crc32 tablica runtime     93 ms  (840789857)
crc32 bez tablicy        621 ms  (840789857)
gamma LUT                  2 ms  (85489467392)
gamma math.pow            84 ms  (85489467392)
```

Wnioski są mniej oczywiste, niż sugeruje hasło „generuj tablice”:

1. **Tablica w ogóle** daje 6–9× (CRC) i 7–40× (gamma) — to jest właściwa optymalizacja.
2. **Wygenerowana** tablica wobec tablicy policzonej przy starcie: w AOT różnica mieści się w szumie, a budowa trwa 10 µs. W JIT wariant `const` wygrał wyraźniej, bo kod inicjalizujący i dostęp przez `Uint32List` jeszcze nie były zoptymalizowane — ale to efekt rozgrzewki, nie przewaga, która przetrwa w produkcji.
3. Generowanie tablicy matematycznej opłaca się więc z **innych** powodów: gdy obliczenie jest drogie (dziesiątki tysięcy wpisów, iteracyjne dopasowania, krzywe Béziera aproksymowane offline), gdy wynik ma być **bitowo identyczny** na każdej platformie (wynik `math.pow` może się różnić w ostatnim bicie między implementacjami, a tablica w repozytorium — nie), gdy potrzebujesz wartości w kontekście `const` albo gdy dane pochodzą z zewnątrz (tabele Unicode, profile ICC).

> **W aplikacji graficznej:** LUT gammy, tablice sinusa w stałym przecinku i palety to klasyka potoków pikselowych. Pamiętaj tylko, że `const List<int>` w Darcie to lista elementów `int` o rozmiarze słowa maszynowego, a nie zwarta `Uint16List` z dwoma bajtami na element. Przy tablicach liczonych w megabajtach rozważ wygenerowanie danych jako zasobu binarnego i wczytanie ich do `Uint16List.view` (zob. [10.6](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/10-standard-library/06-dart-math-typed.md)).

---

## 5. Skrypt, tryb `--check` i test aktualności

Skrypt to cienka warstwa nad czystymi funkcjami: jedna mapa „plik → generator”, zapis tylko przy zmianie, tryb sprawdzania dla CI:

```dart
// tool/generate.dart
import 'dart:io';

import 'generatory.dart';

/// Mapa: plik docelowy -> funkcja produkująca jego treść.
final Map<String, String Function()> wyjscia = {
  'lib/src/generated/opkody.g.dart': () =>
      generujOpkody(File('tool/opkody.txt').readAsStringSync()),
  'lib/src/generated/tablice.g.dart': generujTablice,
};

void main(List<String> args) {
  final tylkoSprawdz = args.contains('--check');
  var nieaktualne = 0;
  for (final MapEntry(key: sciezka, value: generuj) in wyjscia.entries) {
    final String nowa;
    try {
      nowa = generuj();
    } on BladOpisu catch (e) {
      stderr.writeln('błąd: $e');
      exit(65); // EX_DATAERR
    }
    final plik = File(sciezka);
    final stara = plik.existsSync() ? plik.readAsStringSync() : null;
    if (stara == nowa) {
      print('aktualny   $sciezka');
      continue;
    }
    nieaktualne++;
    if (tylkoSprawdz) {
      print('NIEAKTUALNY $sciezka');
    } else {
      plik
        ..createSync(recursive: true)
        ..writeAsStringSync(nowa);
      print('zapisano   $sciezka');
    }
  }
  if (tylkoSprawdz && nieaktualne > 0) exit(1);
}
```

```console
$ dart run tool/generate.dart
zapisano   lib/src/generated/opkody.g.dart
zapisano   lib/src/generated/tablice.g.dart
$ dart run tool/generate.dart
aktualny   lib/src/generated/opkody.g.dart
aktualny   lib/src/generated/tablice.g.dart
```

Ścieżki są względne, więc skrypt uruchamiasz z katalogu głównego pakietu — tak samo działa `dart test`, który ustawia katalog roboczy na korzeń pakietu.

Błąd w opisie zatrzymuje generator, zanim cokolwiek zapisze:

```console
$ echo "0x13  cien  f16 rozmycie" >> tool/opkody.txt
$ dart run tool/generate.dart
błąd: tool/opkody.txt:8: nieznany typ 'f16'
$ echo "kod wyjścia: $?"
kod wyjścia: 65
```

### Test „wygenerowany kod jest aktualny”

Ktoś zmienił `opkody.txt` i zapomniał uruchomić skryptu. Test używa **tej samej mapy** co skrypt, więc nowe wyjście automatycznie dostaje swój test:

```dart
// test/wygenerowane_aktualne_test.dart
import 'dart:io';

import 'package:test/test.dart';

import '../tool/generate.dart' show wyjscia;

void main() {
  for (final MapEntry(key: sciezka, value: generuj) in wyjscia.entries) {
    test('$sciezka jest aktualny', () {
      final naDysku = File(sciezka).readAsStringSync();
      expect(
        naDysku,
        generuj(),
        reason: 'Plik jest nieaktualny. Uruchom: dart run tool/generate.dart',
      );
    });
  }
}
```

Testy jednostkowe samego generatora sprawdzają funkcje, nie pliki:

```dart
// test/opkody_test.dart
import 'package:test/test.dart';

import '../tool/generatory.dart';

void main() {
  test('nieznany typ argumentu wskazuje linię', () {
    expect(
      () => generujOpkody('0x01 a f32 x\n0x02 b f16 y\n', plik: 'x.txt'),
      throwsA(
        isA<BladOpisu>().having(
          (e) => '$e',
          'opis',
          "x.txt:2: nieznany typ 'f16'",
        ),
      ),
    );
  });

  test('crc32Tablica zgadza się ze wzorcem', () {
    expect(tablicaCrc32()[1], 0x77073096);
  });
}
```

Import względny `../tool/...` z katalogu `test/` jest dozwolony — oba katalogi leżą w tym samym pakiecie, poza `lib/`. Po dopisaniu do opisu linii `0x12  przezroczystosc  f32 alfa` bez uruchomienia generatora:

```console
$ dart test test/wygenerowane_aktualne_test.dart
+0 -1: lib/src/generated/opkody.g.dart jest aktualny [E]
  Expected: '// GENERATED CODE - DO NOT MODIFY BY HAND\n'
  ...
    Actual: '// GENERATED CODE - DO NOT MODIFY BY HAND\n'
  ...
     Which: is different.
            Expected: ... c(0xFF, 0),\n\n  /// ...
              Actual: ... c(0xFF, 0);\n\n  con ...
                                    ^
             Differ at offset 466
  Plik jest nieaktualny. Uruchom: dart run tool/generate.dart
  
  package:matcher                            expect
  test/wygenerowane_aktualne_test.dart 11:7  main.<fn>
  
+1 -1: Some tests failed.
```

(Pełne napisy `Expected`/`Actual` skróciłem — `matcher` wypisuje oba pliki w całości.) Najważniejsza jest linia z `reason`: mówi, **co zrobić**, a nie tylko, że coś jest nie tak.

Ten sam przypadek w trybie `--check`:

```console
$ dart run tool/generate.dart --check
NIEAKTUALNY lib/src/generated/opkody.g.dart
aktualny   lib/src/generated/tablice.g.dart
$ echo "kod wyjścia: $?"
kod wyjścia: 1
```

### W CI

Wystarczą trzy kroki, w tej kolejności (każde polecenie zwraca niezerowy kod wyjścia przy problemie):

```console
$ dart run tool/generate.dart --check
$ dart format --output=none --set-exit-if-changed .
$ dart analyze
```

plus `dart test`, który i tak uruchamiasz. Test aktualności i `--check` dublują się celowo: test łapie problem lokalnie, zanim ktoś wypchnie zmianę, a `--check` daje w logu CI czytelną listę plików bez kilometrowego diffu. Alternatywą jest „wygeneruj i sprawdź `git diff --exit-code`” — działa z każdym generatorem, ale wymaga repozytorium w CI i nie mówi, który generator zawiódł. Odpowiednikiem `--check` dla `build_runner` jest `dart run build_runner build --only-check` (zob. [3.2](../03-testy-i-debugowanie/02-debugowanie-wydajnosc.md)).

> **Pułapka:** pierwsze `dart run tool/generate.dart` w czystym środowisku CI kompiluje skrypt wraz z `dart_style` i analizatorem, od którego `dart_style` zależy. U mnie trwało to ok. 6 s (zmierzone `time`). Jeśli generatorów jest wiele, trzymaj je w jednym skrypcie, a nie w osobnych programach.

## Ściągawka

| Element | W Dart | Na co uważać |
|---------|--------|--------------|
| miejsce skryptu | `tool/generate.dart`, uruchamiany `dart run tool/generate.dart` | `tool/` nie jest częścią publicznego API pakietu |
| zależności generatora | `dev_dependencies` (`dart_style`, `pub_semver`) | aplikacja ich nie potrzebuje w czasie wykonania |
| formatowanie | `DartFormatter(languageVersion: ...).format(kod)` | `languageVersion` jest **wymagany**; < 3.7 to stary styl „short” |
| duże tablice | `// dart format off` … `// dart format on` | bez tego formatter da jedną liczbę na linię |
| błąd w opisie | własny wyjątek z `plik:linia` | nie zostawiaj pół-zapisanych plików |
| zapis | tylko gdy treść się zmieniła | zbędny zapis budzi watchery, IDE, `build_runner watch` |
| aktualność | test porównujący wynik generatora z plikiem + `--check` | znacznik czasu w nagłówku psuje porównanie |
| LUT vs obliczenie | `const List<int>` z generatora | tablica policzona przy starcie często jest równie szybka |

---

## Podsumowanie

1. Gdy wejściem jest plik opisu, a nie kod Darta, zwykły skrypt `tool/generate.dart` jest prostszy od `build_runner`: zero kosztu w każdym buildzie, wynik commitowany i przeglądany jak zwykły kod.
2. Generator pisz jako czyste funkcje „tekst → tekst”; skrypt tylko czyta pliki i zapisuje wyniki. To umożliwia testy i tryb `--check`.
3. `DartFormatter` z `dart_style` 3.x wymaga `languageVersion`; ustaw ją na wersję z `pubspec.yaml` docelowego pakietu, żeby `dart format` w CI nic nie zmieniał. `FormatterException` wyłapuje błędy składni w szablonach.
4. `// dart format off`/`on` pozwala zachować zwarty układ dużych tablic.
5. Waliduj opis w czasie generowania i zgłaszaj błędy z `plik:linia`; nie zapisuj częściowych wyników.
6. Sama tablica przeglądowa daje kilkukrotne przyspieszenie, ale tablica **wygenerowana** zwykle nie jest szybsza od policzonej przy starcie. Generuj ją, gdy obliczenie jest drogie, ma być bitowo powtarzalne, potrzebne w `const` albo pochodzi z danych zewnętrznych.
7. Aktualność pilnuj testem korzystającym z tej samej mapy co skrypt oraz trybem `--check` w CI; zapisuj pliki tylko wtedy, gdy treść się zmieniła.

---

## Ćwiczenia

### Ćwiczenie 1: Wersja języka a wynik (Przewidź wynik)

Generator tworzy kod przez `DartFormatter(languageVersion: Version(3, 6, 0))`, a pakiet docelowy ma `sdk: ^3.14.0`. Czym będzie się różnić sformatowana lista z sekcji 3 od wyniku dla `Version(3, 14, 0)`? Co pokaże `dart format --set-exit-if-changed` w CI?

<details><summary>Odpowiedź</summary>

Dla 3.6.0 formatter używa stylu „short”: lista jest rozbita na linie, ale **bez przecinka końcowego** po `Punkt(9, 10)`. Dla 3.14.0 (styl „tall”) przecinek końcowy jest dodawany automatycznie (wynik programu `probe/fmt.dart` z sekcji 3). Ponieważ pakiet docelowy ma wersję języka 3.14, `dart format` sformatuje plik w stylu „tall”, czyli doda przecinek, a `--set-exit-if-changed` zakończy się kodem 1. Generator i `dart format` muszą używać tej samej wersji języka.

</details>

### Ćwiczenie 2: Test, który zawsze pada (Znajdź błąd)

Ktoś dodał do nagłówka informację, kiedy plik wygenerowano. Od tej pory `--check` w CI zawsze zgłasza nieaktualny plik, nawet zaraz po uruchomieniu generatora. Dlaczego?

```dart
// probe/znacznik.dart
import 'dart:io';

String generuj() =>
    '// GENERATED CODE - DO NOT MODIFY BY HAND\n'
    '// Wygenerowano: ${DateTime.now().toIso8601String()}\n'
    'const wersjaFormatu = 3;\n';

void main(List<String> args) {
  final plik = File('probe/wersja.g.dart');
  final nowa = generuj();
  if (args.contains('--check')) {
    final aktualny = plik.existsSync() && plik.readAsStringSync() == nowa;
    print(aktualny ? 'aktualny' : 'NIEAKTUALNY');
    exit(aktualny ? 0 : 1);
  }
  plik.writeAsStringSync(nowa);
  print('zapisano');
}
```

```console
$ dart run probe/znacznik.dart
zapisano
$ dart run probe/znacznik.dart --check
NIEAKTUALNY
$ echo "kod wyjścia: $?"
kod wyjścia: 1
```

<details><summary>Odpowiedź</summary>

Generator przestał być czystą funkcją: wynik zależy od czasu, więc dwa uruchomienia nigdy nie dają tego samego tekstu. Do tego każda regeneracja zmienia plik w repozytorium, choć nic istotnego się nie zmieniło (szum w przeglądzie kodu i konflikty przy scalaniu). Usuń znacznik czasu. Jeśli potrzebujesz śladu pochodzenia, zapisz w nagłówku **skrót treści wejścia** (np. SHA-256 pliku opisu) albo wersję generatora — to wartości deterministyczne. To samo dotyczy kolejności: iterowanie po `Set` czy wyniku `Directory.list()` bez sortowania też potrafi zmieniać wynik między maszynami.

</details>

### Ćwiczenie 3: Jedno źródło prawdy (Przepisz idiomatycznie)

Pierwsza wersja skryptu i testu wyglądała tak. Przepisz ją, żeby dodanie trzeciego pliku wymagało zmiany w jednym miejscu, a ponowne uruchomienie bez zmian w opisie nie zmieniało plików na dysku.

```dart
// probe/generate_stary.dart
import 'dart:io';

import '../tool/generatory.dart';

void main() {
  final opis = File('tool/opkody.txt').readAsStringSync();
  File('lib/src/generated/opkody.g.dart').writeAsStringSync(generujOpkody(opis));
  File('lib/src/generated/tablice.g.dart').writeAsStringSync(generujTablice());
  print('gotowe');
}
// Oczekiwane wyjście:
// gotowe
```

```dart
// test (stary) — osobno powtórzone ścieżki i wywołania
test('opkody aktualne', () {
  final opis = File('tool/opkody.txt').readAsStringSync();
  expect(File('lib/src/generated/opkody.g.dart').readAsStringSync(), generujOpkody(opis));
});
test('tablice aktualne', () {
  expect(File('lib/src/generated/tablice.g.dart').readAsStringSync(), generujTablice());
});
```

<details><summary>Rozwiązanie referencyjne</summary>

Rozwiązaniem jest skrypt z sekcji 5: mapa `wyjscia` (plik → funkcja) jest jedynym miejscem, które zna ścieżki, a test iteruje po niej (`import '../tool/generate.dart' show wyjscia;`). Zapis odbywa się tylko wtedy, gdy `stara != nowa`. Różnicę widać po czasie modyfikacji pliku:

```console
$ stat -f %m lib/src/generated/tablice.g.dart
1796910957
$ dart run probe/generate_stary.dart
gotowe
$ stat -f %m lib/src/generated/tablice.g.dart
1796911347
$ dart run tool/generate.dart
aktualny   lib/src/generated/opkody.g.dart
aktualny   lib/src/generated/tablice.g.dart
$ stat -f %m lib/src/generated/tablice.g.dart
1796911347
```

Stary skrypt „dotyka” plików przy każdym uruchomieniu, nawet gdy treść jest identyczna. To budzi wszystko, co obserwuje system plików: analizator w IDE, `build_runner watch`, `dart run --watch`-podobne narzędzia. Nowy zostawia je w spokoju.

</details>

### Ćwiczenie 4: Sinus w stałym przecinku (Zadanie)

Dodaj do generatora plik `lib/src/generated/sinus.g.dart` z tablicą ćwiartki sinusa w formacie Q15 (`sin * 32767`, 257 wartości dla kątów 0…90°) oraz funkcją `int sinQ15(int kat)`, gdzie kąt podawany jest w jednostkach 1/1024 obrotu (1024 = 360°) i może być dowolną liczbą całkowitą, także ujemną. Pełny okres odtwórz z jednej ćwiartki przez symetrię.

| Wywołanie | Wynik |
|-----------|-------|
| `sinQ15(0)` | `0` |
| `sinQ15(128)` (45°) | `23170` |
| `sinQ15(256)` (90°) | `32767` |
| `sinQ15(768)` (270°) | `-32767` |
| `sinQ15(-256)` | `-32767` |

<details><summary>Rozwiązanie referencyjne</summary>

```dart
// tool/generatory.dart — dopisane na końcu pliku
// ---------------------------------------------------------------- ćwiczenie 4

/// Ćwiartka sinusa: 257 wartości dla kątów 0..256 (256 = 90°), w Q15.
List<int> tablicaSinusa() => [
  for (var i = 0; i <= 256; i++)
    (math.sin(i / 256 * math.pi / 2) * 32767).round(),
];

String generujSinus() {
  final b = StringBuffer(naglowek)
    ..writeln()
    ..writeln('/// sin(i/256 * 90°) * 32767, i = 0..256.')
    ..write(_tablica('cwiartkaSinusa', 'int', tablicaSinusa(), cyfry: 4))
    ..writeln()
    ..writeln('''
/// Sinus kąta w jednostkach 1/1024 obrotu, wynik w Q15.
int sinQ15(int kat) {
  final k = kat & 1023;
  final cw = k >> 8;
  final i = k & 255;
  return switch (cw) {
    0 => cwiartkaSinusa[i],
    1 => cwiartkaSinusa[256 - i],
    2 => -cwiartkaSinusa[i],
    _ => -cwiartkaSinusa[256 - i],
  };
}''');
  return sformatuj(b.toString(), 'sinus.g.dart');
}
```

W `tool/generate.dart` wystarczy jedna nowa linia w mapie — test aktualności obejmie nowy plik sam:

```dart
  'lib/src/generated/sinus.g.dart': generujSinus,
```

```console
$ dart run tool/generate.dart
aktualny   lib/src/generated/opkody.g.dart
aktualny   lib/src/generated/tablice.g.dart
zapisano   lib/src/generated/sinus.g.dart
$ dart test
+5: All tests passed!
```

```dart
// bin/sinus.dart
import 'dart:math' as math;

import 'package:rysunek/src/generated/sinus.g.dart';

void main() {
  for (final kat in [0, 128, 256, 512, 768, 1024 + 256, -256]) {
    final dokladny = math.sin(kat / 1024 * 2 * math.pi);
    print(
      '$kat: ${sinQ15(kat)} '
      '(${(sinQ15(kat) / 32767).toStringAsFixed(4)} vs ${dokladny.toStringAsFixed(4)})',
    );
  }
}
// Oczekiwane wyjście:
// 0: 0 (0.0000 vs 0.0000)
// 128: 23170 (0.7071 vs 0.7071)
// 256: 32767 (1.0000 vs 1.0000)
// 512: 0 (0.0000 vs 0.0000)
// 768: -32767 (-1.0000 vs -1.0000)
// 1280: 32767 (1.0000 vs 1.0000)
// -256: -32767 (-1.0000 vs -1.0000)
```

`kat & 1023` działa także dla liczb ujemnych, bo `int` w Darcie to liczba w kodzie uzupełnień do dwóch: `-256 & 1023 == 768`. Tablica ma 257, a nie 256 wpisów, żeby `cwiartkaSinusa[256 - i]` dla `i == 0` miało poprawną wartość (sin 90°). Funkcja `sinQ15` jest w generowanym pliku jako zwykły tekst w `'''…'''` — to też generowanie kodu, tylko bez parametrów. Formatter sprawdzi jej składnię.

</details>

---

**Następny moduł:** [2.2 Pierwszy własny builder](02-pierwszy-builder.md)
**Poprzedni moduł:** [1.2 Gotowe generatory w praktyce: json_serializable i freezed](../01-build-runner/02-gotowe-generatory.md)
