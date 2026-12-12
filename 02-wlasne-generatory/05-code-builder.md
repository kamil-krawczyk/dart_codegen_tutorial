---
id: "2.5"
title: "code_builder i dart_style — kod jako drzewo, nie napis"
difficulty: "advanced"
section: "02-wlasne-generatory"
prerequisites:
  - "Najprostszy generator: skrypt"
  - "source_gen i adnotacje"
  - "package:analyzer w generatorze"
---

# 2.5 `code_builder` i `dart_style` — kod jako drzewo, nie napis

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [2.1 Skrypt generujący](01-skrypt-generujacy.md), [2.3 source_gen i adnotacje](03-source-gen-adnotacje.md), [2.4 package:analyzer w generatorze](04-analyzer-elementy.md)
- **Cele nauki:**
  1. Budować deklaracje (`Library`, `Class`, `Field`, `Constructor`, `Method`, `Extension`) i wyrażenia (`refer`, `call`, `property`, `SwitchExpression`, `Pattern`) z `code_builder` 4.13.
  2. Rozumieć trzy tryby emitera — bez alokatora, `Allocator()`, `DartEmitter.scoped()` — oraz wpływ `useNullSafetySyntax` i `orderDirectives`.
  3. Formatować wynik przez `DartFormatter` z `dart_style` 3.x i interpretować `FormatterException`.
  4. Wpinać `code_builder` w generator `source_gen`: emiter bez importów dla `SharedPartBuilder`, osobna biblioteka z importami dla `LibraryBuilder`.

---

Dotąd generatory sklejały kod w `StringBuffer`. To działa, dopóki generowany kod jest mały i nie importuje niczego nowego. `code_builder` zastępuje napisy drzewem **specyfikacji** (*specs*): niezmiennych obiektów opisujących klasy, metody i wyrażenia. Emiter zamienia drzewo na tekst, a `dart_style` formatuje go jak `dart format`.

Wersje: `code_builder` 4.13.0, `dart_style` 3.1.14, `source_gen` 4.3.1, Dart 3.14.2.

---

## 1. Pierwsza klasa: specyfikacje, emiter, formatter

Każda specyfikacja ma konstruktor przyjmujący funkcję, która wypełnia **builder** (wzorzec z `built_value`). Kaskada `..` jest tu naturalna:

```yaml
# Plik: proby/pubspec.yaml
name: proby
publish_to: none
environment:
  sdk: ^3.14.0
dependencies:
  code_builder: ^4.13.0
  dart_style: ^3.1.14
```

```dart
// Plik: proby/bin/p1_podstawy.dart
import 'package:code_builder/code_builder.dart';
import 'package:dart_style/dart_style.dart';

void main() {
  final klasa = Class(
    (c) => c
      ..name = 'Liczba'
      ..extend = refer('Wyrazenie')
      ..fields.add(
        Field(
          (f) => f
            ..name = 'wartosc'
            ..modifier = FieldModifier.final$
            ..type = refer('double'),
        ),
      )
      ..constructors.add(
        Constructor(
          (k) => k
            ..constant = true
            ..requiredParameters.add(
              Parameter(
                (p) => p
                  ..name = 'wartosc'
                  ..toThis = true,
              ),
            ),
        ),
      )
      ..methods.add(
        Method(
          (m) => m
            ..name = 'toString'
            ..annotations.add(refer('override'))
            ..returns = refer('String')
            ..lambda = true
            ..body = literalString(r'Liczba($wartosc)').code,
        ),
      ),
  );

  final surowy = '${klasa.accept(DartEmitter())}';
  print(surowy);
  print('--- po dart_style ---');
  final formatter = DartFormatter(
    languageVersion: DartFormatter.latestLanguageVersion,
  );
  print(formatter.format(surowy));
}
// Oczekiwane wyjście:
// class Liczba extends Wyrazenie {const Liczba(this.wartosc);
//
// final double wartosc;
//
// @override String toString() => 'Liczba($wartosc)';
//
// }
//
// --- po dart_style ---
// class Liczba extends Wyrazenie {
//   const Liczba(this.wartosc);
//
//   final double wartosc;
//
//   @override
//   String toString() => 'Liczba($wartosc)';
// }
//
```

Obserwacje:

- **Emiter nie formatuje.** Surowy wynik jest poprawnym Dartem, ale nieczytelnym. W skryptach formatujesz sam, a w `source_gen` robi to builder (sekcja 6).
- **Kolejność członków ustala emiter**: konstruktory, potem pola, potem metody — niezależnie od kolejności dodawania.
- `.code` zamienia wyrażenie na `Code` (ciało `=>`). `.statement` daje instrukcję z `;`, a `.returned.statement` — `return ...;`.
- `DartFormatter` w `dart_style` 3.x **wymaga** `languageVersion`. Od wersji języka zależy m.in. styl „tall” (przecinki końcowe) — szczegóły w [dart_cli_tutorial 4.2](https://github.com/kamil-krawczyk/dart_cli_tutorial/blob/main/04-jakosc-kodu/02-dart-format.md). `DartFormatter.latestLanguageVersion` w 3.1.14 to `3.14.0`.

---

## 2. `refer` z URL i trzy emitery

`refer(symbol, url)` tworzy odwołanie do nazwy z konkretnej biblioteki. Co się stanie z `url`, zależy od **alokatora** emitera:

```dart
// Plik: proby/bin/p2_importy.dart
import 'package:code_builder/code_builder.dart';

void main() {
  final biblioteka = Library(
    (l) => l
      ..body.add(
        Method(
          (m) => m
            ..name = 'odczytajNaglowek'
            ..returns = refer('Naglowek', 'package:formaty/naglowek.dart')
            ..requiredParameters.add(
              Parameter(
                (p) => p
                  ..name = 'dane'
                  ..type = refer('ByteData', 'dart:typed_data'),
              ),
            )
            ..lambda = true
            ..body = refer('Naglowek', 'package:formaty/naglowek.dart')
                .call([
                  refer('dane').property('getUint16').call([
                    literalNum(0),
                    refer('Endian', 'dart:typed_data').property('little'),
                  ]),
                ])
                .code,
        ),
      ),
  );

  for (final (nazwa, emiter) in [
    ('DartEmitter()', DartEmitter()),
    ('DartEmitter(allocator: Allocator())', DartEmitter(allocator: Allocator())),
    ('DartEmitter.scoped()', DartEmitter.scoped()),
  ]) {
    print('=== $nazwa');
    print(biblioteka.accept(emiter));
  }
}
// Oczekiwane wyjście:
// === DartEmitter()
// Naglowek odczytajNaglowek(ByteData dane) => Naglowek(dane.getUint16(0, Endian.little, ));
// === DartEmitter(allocator: Allocator())
// import 'package:formaty/naglowek.dart';import 'dart:typed_data';Naglowek odczytajNaglowek(ByteData dane) => Naglowek(dane.getUint16(0, Endian.little, ));
// === DartEmitter.scoped()
// // ignore_for_file: no_leading_underscores_for_library_prefixes
//
// import 'package:formaty/naglowek.dart' as _i1;import 'dart:typed_data' as _i2;_i1.Naglowek odczytajNaglowek(_i2.ByteData dane) => _i1.Naglowek(dane.getUint16(0, _i2.Endian.little, ));
```

| Emiter | Co robi z `url` | Kiedy |
|--------|-----------------|-------|
| `DartEmitter()` | ignoruje (alokator „none”) | fragmenty kodu wklejane tam, gdzie importy już są — **plik `part`** |
| `DartEmitter(allocator: Allocator())` | dodaje `import` bez prefiksu | małe biblioteki bez ryzyka kolizji nazw |
| `DartEmitter.scoped()` | dodaje `import ... as _iN` i prefiksuje każde użycie | samodzielne biblioteki generowane — **zawsze bezpieczne** |

`scoped` rozwiązuje problem z [2.4](04-analyzer-elementy.md#nazwa-typu-w-generowanym-kodzie): nie trzeba wiedzieć, jak użytkownik zaimportował typ, bo generowana biblioteka importuje go sama, z własnym prefiksem. Dodaje też `// ignore_for_file: no_leading_underscores_for_library_prefixes`, żeby lint nie zgłaszał prefiksów `_i1`.

> **Pułapka:** prefiksy i importy powstają przy emisji **całej `Library`**. Emisja samej `Class` emiterem `scoped` daje prefiksy bez importów — kod, który się nie skompiluje:

```dart
// Plik: proby/bin/p5_scoped_bez_library.dart
import 'package:code_builder/code_builder.dart';

void main() {
  final klasa = Class(
    (c) => c
      ..name = 'Bufor'
      ..fields.add(
        Field(
          (f) => f
            ..name = 'dane'
            ..type = refer('Uint8List', 'dart:typed_data'),
        ),
      ),
  );
  // Sam Class, bez Library: prefiks jest, importu brak.
  print(klasa.accept(DartEmitter.scoped()));
}
// Oczekiwane wyjście:
// class Bufor {_i1.Uint8List dane;
//
// }
```

---

## 3. Typy nullable, `dart:core` i kolejność dyrektyw

```dart
// Plik: proby/bin/p3_nullable.dart
import 'package:code_builder/code_builder.dart';

void main() {
  final pole = Field(
    (f) => f
      ..name = 'warunek'
      ..modifier = FieldModifier.final$
      ..type = TypeReference(
        (t) => t
          ..symbol = 'Wyrazenie'
          ..isNullable = true,
      ),
  );
  final lista = TypeReference(
    (t) => t
      ..symbol = 'List'
      ..url = 'dart:core'
      ..types.add(refer('Wyrazenie')),
  );
  final importy = Library(
    (l) => l
      ..body.add(Field((f) => f..name = 'x'..type = lista))
      ..directives.add(Directive.import('package:b/b.dart'))
      ..directives.add(Directive.import('dart:math')),
  );
  print(pole.accept(DartEmitter()));
  print(pole.accept(DartEmitter(useNullSafetySyntax: true)));
  print(importy.accept(DartEmitter.scoped(orderDirectives: true)));
  print(literalString(r'koszt: $cena').accept(DartEmitter()));
  print(literalString(r'koszt: \$cena').accept(DartEmitter()));
}
// Oczekiwane wyjście:
// final Wyrazenie warunek;
//
// final Wyrazenie? warunek;
//
// import 'dart:math';
//
// import 'package:b/b.dart';List<Wyrazenie> x;
//
// 'koszt: $cena'
// 'koszt: \$cena'
```

1. **`useNullSafetySyntax` domyślnie jest `false`** — spuścizna sprzed null safety. Bez tej flagi `isNullable = true` zostaje **zignorowane bez ostrzeżenia**, a pole `Wyrazenie?` staje się `Wyrazenie`. W nowym kodzie zawsze ustawiaj `true` (dotyczy też `late`, `required`).
2. Symbole z `dart:core` nie dostają importu ani prefiksu nawet w trybie `scoped`.
3. `orderDirectives: true` sortuje importy (`dart:` przed `package:`) i rozdziela grupy pustą linią, tak jak oczekuje lint `directives_ordering`.

### `literalString` nie jest uniwersalnym escaperem

```dart
// Plik: proby/bin/p4_napisy.dart
import 'package:code_builder/code_builder.dart';

void main() {
  for (final tekst in ['cena: \$5', "it's", 'a\nb', r'C:\temp']) {
    print(literalString(tekst).accept(DartEmitter()));
  }
  print(literalString('cena: \$5', raw: true).accept(DartEmitter()));
}
// Oczekiwane wyjście:
// 'cena: $5'
// 'it\'s'
// 'a\nb'
// 'C:\temp'
// r'cena: $5'
```

`literalString` ucieka apostrof i znak nowej linii, ale **nie** `$` ani `\`. Wygenerowane `'cena: $5'` to błąd kompilacji (interpolacja `$5`), a `'C:\temp'` w czasie wykonania zawiera tabulator. W 99% przypadków generator wstawia napisy, które sam kontroluje (nazwy pól), i to nie przeszkadza. Kiedy jednak treść pochodzi z pliku opisu, adnotacji albo danych użytkownika, użyj `raw: true` albo własnej funkcji uciekającej. Ten sam problem dotyczy skryptów z [2.1](01-skrypt-generujacy.md), które sklejają kod z napisów.

---

## 4. Wyrażenia, `switch` i wzorce

Najczęściej używane konstrukcje wyrażeń:

| Kod Dart | `code_builder` |
|----------|----------------|
| `a.b` | `refer('a').property('b')` |
| `f(x, nazwa: y)` | `refer('f').call([x], {'nazwa': y})` |
| `Foo<int>()` | `refer('Foo').call([], {}, [refer('int')])` |
| `...lista` | `refer('lista').spread` |
| `[a, b]`, `const []` | `literalList([a, b])`, `literalConstList([])` |
| `return x;` | `x.returned.statement` |
| `final y = x;` | `declareFinal('y').assign(x).statement` |
| surowy kod | `Code('...')`, `CodeExpression(Code('...'))` |
| `switch (v) { P => e, }` | `SwitchExpression((s) => s..value = v..cases.add(CaseExpression(...)))` |
| wzorzec `final Foo w` | `Pattern.declareFinal('w', type: refer('Foo'))` |
| wzorzec `Foo()` | `Pattern.object(refer('Foo'))` |

`SwitchExpression`, `CaseExpression` i klasy `Pattern` doszły w `code_builder` 4.12.0 („Add `SwitchExpression` and `CaseExpression` for switch expressions. Add `Pattern` AST…”). Wcześniej `switch` trzeba było wstawiać jako surowy `Code`.

`Code` to furtka awaryjna: wstawia tekst bez żadnej analizy. Przydaje się dla konstrukcji, których `code_builder` nie zna — w 4.13 nie ma np. elementu kolekcji null-aware `?x` (Dart 3.8). `CodeExpression(Code('?w.warunek'))` wstawia go wprost. Ceną jest to, że prefiksy alokatora wewnątrz `Code` nie działają. Do odwołań z URL w surowym kodzie służy `ScopedCode`.

---

## 5. Pełny skrypt: klasy węzłów AST i wizytator z opisu

Skrypt w stylu [2.1](01-skrypt-generujacy.md): opis drzewa (tu stała w kodzie, w praktyce plik YAML/JSON) → biblioteka z klasą bazową `sealed`, klasami węzłów, interfejsem wizytatora i getterem `dzieci`. To ten sam kod, który w [2.3](03-source-gen-adnotacje.md) i [2.4](04-analyzer-elementy.md) generowaliśmy z adnotacji, tyle że tym razem źródłem prawdy jest opis, a nie ręcznie pisane klasy.

```yaml
# Plik: ast_demo/pubspec.yaml
name: ast_demo
publish_to: none
environment:
  sdk: ^3.14.0
dependencies:
  meta: ^1.16.0
dev_dependencies:
  code_builder: ^4.13.0
  dart_style: ^3.1.14
```

`code_builder` i `dart_style` są w `dev_dependencies`: potrzebuje ich tylko skrypt, a nie aplikacja. `meta` jest zwykłą zależnością, bo wygenerowany kod importuje `@immutable`.

Skrypt ma 200 linii, ale jest zbudowany z małych funkcji. Każda zwraca jedną specyfikację `code_builder`: klasę, metodę albo typ. `main` składa je w bibliotekę i wypisuje. Dane płyną tak:

```mermaid
flowchart LR
    O["opis drzewa<br/>(mapa węzłów i pól)"] --> F["funkcje budujące<br/>Class, Method, Extension"] --> LIB["Library"] --> E["DartEmitter.scoped<br/>(importy i prefiksy)"] --> D["DartFormatter"] --> P["lib/src/ast.g.dart"]
```

Najpierw opis. To jedyne miejsce, które zmieniasz, żeby dodać węzeł albo pole:

```dart nocheck
/// Opis drzewa: klasa bazowa, węzły i ich pola (nazwa -> typ).
const baza = 'Wyrazenie';
const wezly = <String, Map<String, String>>{
  'Liczba': {'wartosc': 'double'},
  'Zmienna': {'nazwa': 'String'},
  'Dzialanie': {'op': 'String', 'lewa': 'Wyrazenie', 'prawa': 'Wyrazenie'},
  'Wywolanie': {
    'funkcja': 'Zmienna',
    'argumenty': 'List<Wyrazenie>',
    'warunek': 'Wyrazenie?',
  },
};
```

Typy pól są w opisie napisami, więc trzeba je zamienić na `TypeReference`. Funkcja `typ` rozpoznaje `?` i `List<...>`, a argument typu buduje rekurencyjnie:

```dart nocheck
/// 'List<Wyrazenie>?' -> TypeReference z argumentem typu i `?`.
TypeReference typ(String opis) {
  final nullable = opis.endsWith('?');
  final bez = nullable ? opis.substring(0, opis.length - 1) : opis;
  final lista = RegExp(r'^List<(.+)>$').firstMatch(bez);
  return TypeReference(
    (t) => t
      ..symbol = lista == null ? bez : 'List'
      ..isNullable = nullable
      ..types.addAll([if (lista != null) typ(lista[1]!)]),
  );
}
```

Ta sama funkcja `akceptuj` buduje metodę abstrakcyjną w klasie bazowej (bez ciała) i jej nadpisania w węzłach (z ciałem, adnotacją `@override` i zapisem strzałkowym). Jeden parametr decyduje o wszystkich trzech różnicach:

```dart nocheck
Method akceptuj({Code? cialo}) => Method(
  (m) => m
    ..name = 'akceptuj'
    ..types.add(refer('R'))
    ..returns = refer('R')
    ..requiredParameters.add(
      Parameter(
        (p) => p
          ..name = 'w'
          ..type = wizytatorR(),
      ),
    )
    ..annotations.addAll([if (cialo != null) refer('override')])
    ..lambda = cialo != null
    ..body = cialo,
);
```

Getter `dzieci` zwraca listę węzłów potomnych. Pole typu węzła trafia do listy wprost, lista węzłów przez spread, a pole opcjonalne przez element `?x` z Dart 3.8. `code_builder` nie ma jeszcze specyfikacji dla `?x`, więc skrypt korzysta z furtki: surowego kodu w `CodeExpression`:

```dart nocheck
/// Wyrażenia budujące listę dzieci węzła o polach [pola].
List<Expression> dzieciWezla(Map<String, String> pola) => [
  for (final MapEntry(key: p, value: t) in pola.entries)
    if (wezly.containsKey(t) || t == baza)
      refer('w').property(p)
    else if (t == 'List<$baza>')
      refer('w').property(p).spread
    else if (t == '$baza?')
      // code_builder nie ma elementu `?x` (Dart 3.8) — furtka: surowy kod.
      CodeExpression(Code('?w.$p')),
];
```

`main` składa bibliotekę, emituje ją emiterem z zakresem, który sam dopisze import `package:meta` z prefiksem, i formatuje wynik:

```dart nocheck
void main() {
  final biblioteka = Library(
    (l) => l
      ..comments.add('WYGENEROWANE przez tool/generuj_ast.dart — nie edytuj.')
      ..body.addAll([
        klasaBazowa(),
        for (final MapEntry(:key, :value) in wezly.entries)
          klasaWezla(key, value),
        interfejsWizytatora(),
        rozszerzenieDzieci(),
      ]),
  );
  final emiter = DartEmitter.scoped(
    useNullSafetySyntax: true,
    orderDirectives: true,
  );
  final kod = DartFormatter(
    languageVersion: DartFormatter.latestLanguageVersion,
  ).format('${biblioteka.accept(emiter)}');
  File('lib/src/ast.g.dart').writeAsStringSync(kod);
  print('zapisano lib/src/ast.g.dart (${kod.split('\n').length} linii)');
}
```

<details><summary>Pełny plik: <code>ast_demo/tool/generuj_ast.dart</code> (200 linii)</summary>

```dart
// Plik: ast_demo/tool/generuj_ast.dart
import 'dart:io';

import 'package:code_builder/code_builder.dart';
import 'package:dart_style/dart_style.dart';

/// Opis drzewa: klasa bazowa, węzły i ich pola (nazwa -> typ).
const baza = 'Wyrazenie';
const wezly = <String, Map<String, String>>{
  'Liczba': {'wartosc': 'double'},
  'Zmienna': {'nazwa': 'String'},
  'Dzialanie': {'op': 'String', 'lewa': 'Wyrazenie', 'prawa': 'Wyrazenie'},
  'Wywolanie': {
    'funkcja': 'Zmienna',
    'argumenty': 'List<Wyrazenie>',
    'warunek': 'Wyrazenie?',
  },
};

const _meta = 'package:meta/meta.dart';

/// 'List<Wyrazenie>?' -> TypeReference z argumentem typu i `?`.
TypeReference typ(String opis) {
  final nullable = opis.endsWith('?');
  final bez = nullable ? opis.substring(0, opis.length - 1) : opis;
  final lista = RegExp(r'^List<(.+)>$').firstMatch(bez);
  return TypeReference(
    (t) => t
      ..symbol = lista == null ? bez : 'List'
      ..isNullable = nullable
      ..types.addAll([if (lista != null) typ(lista[1]!)]),
  );
}

TypeReference wizytatorR() => TypeReference(
  (t) => t
    ..symbol = '${baza}Wizytator'
    ..types.add(refer('R')),
);

Method akceptuj({Code? cialo}) => Method(
  (m) => m
    ..name = 'akceptuj'
    ..types.add(refer('R'))
    ..returns = refer('R')
    ..requiredParameters.add(
      Parameter(
        (p) => p
          ..name = 'w'
          ..type = wizytatorR(),
      ),
    )
    ..annotations.addAll([if (cialo != null) refer('override')])
    ..lambda = cialo != null
    ..body = cialo,
);

Class klasaBazowa() => Class(
  (c) => c
    ..name = baza
    ..sealed = true
    ..annotations.add(refer('immutable', _meta))
    ..constructors.add(Constructor((k) => k..constant = true))
    ..methods.add(akceptuj()),
);

Class klasaWezla(String nazwa, Map<String, String> pola) => Class(
  (c) => c
    ..name = nazwa
    ..modifier = ClassModifier.final$
    ..extend = refer(baza)
    ..constructors.add(
      Constructor(
        (k) => k
          ..constant = true
          ..requiredParameters.addAll([
            for (final p in pola.keys)
              Parameter(
                (b) => b
                  ..name = p
                  ..toThis = true,
              ),
          ]),
      ),
    )
    ..fields.addAll([
      for (final MapEntry(key: p, value: t) in pola.entries)
        Field(
          (f) => f
            ..name = p
            ..modifier = FieldModifier.final$
            ..type = typ(t),
        ),
    ])
    ..methods.add(
      akceptuj(
        cialo: refer('w').property('odwiedz$nazwa').call([refer('this')]).code,
      ),
    ),
);

Class interfejsWizytatora() => Class(
  (c) => c
    ..name = '${baza}Wizytator'
    ..abstract = true
    ..modifier = ClassModifier.interface
    ..types.add(refer('R'))
    ..methods.addAll([
      for (final w in wezly.keys)
        Method(
          (m) => m
            ..name = 'odwiedz$w'
            ..returns = refer('R')
            ..requiredParameters.add(
              Parameter(
                (p) => p
                  ..name = 'wezel'
                  ..type = refer(w),
              ),
            ),
        ),
    ]),
);

/// Wyrażenia budujące listę dzieci węzła o polach [pola].
List<Expression> dzieciWezla(Map<String, String> pola) => [
  for (final MapEntry(key: p, value: t) in pola.entries)
    if (wezly.containsKey(t) || t == baza)
      refer('w').property(p)
    else if (t == 'List<$baza>')
      refer('w').property(p).spread
    else if (t == '$baza?')
      // code_builder nie ma elementu `?x` (Dart 3.8) — furtka: surowy kod.
      CodeExpression(Code('?w.$p')),
];

/// `Liczba() => const []` albo `final Dzialanie w => [w.lewa, w.prawa]`.
CaseExpression przypadek(String nazwa, Map<String, String> pola) {
  final dzieci = dzieciWezla(pola);
  return CaseExpression(
    (c) => dzieci.isEmpty
        ? (c
            // Wzorzec obiektowy bez zmiennej: brak ostrzeżenia o nieużytym `w`.
            ..pattern = Pattern.object(refer(nazwa))
            ..body = literalConstList([]))
        : (c
            ..pattern = Pattern.declareFinal('w', type: refer(nazwa))
            ..body = literalList(dzieci)),
  );
}

Extension rozszerzenieDzieci() => Extension(
  (e) => e
    ..name = '${baza}Dzieci'
    ..on = refer(baza)
    ..methods.add(
      Method(
        (m) => m
          ..name = 'dzieci'
          ..type = MethodType.getter
          ..returns = TypeReference(
            (t) => t
              ..symbol = 'List'
              ..types.add(refer(baza)),
          )
          ..lambda = true
          ..body = SwitchExpression(
            (s) => s
              ..value = refer('this')
              ..cases.addAll([
                for (final MapEntry(key: nazwa, value: pola) in wezly.entries)
                  przypadek(nazwa, pola),
              ]),
          ).code,
      ),
    ),
);

void main() {
  final biblioteka = Library(
    (l) => l
      ..comments.add('WYGENEROWANE przez tool/generuj_ast.dart — nie edytuj.')
      ..body.addAll([
        klasaBazowa(),
        for (final MapEntry(:key, :value) in wezly.entries)
          klasaWezla(key, value),
        interfejsWizytatora(),
        rozszerzenieDzieci(),
      ]),
  );
  final emiter = DartEmitter.scoped(
    useNullSafetySyntax: true,
    orderDirectives: true,
  );
  final kod = DartFormatter(
    languageVersion: DartFormatter.latestLanguageVersion,
  ).format('${biblioteka.accept(emiter)}');
  File('lib/src/ast.g.dart').writeAsStringSync(kod);
  print('zapisano lib/src/ast.g.dart (${kod.split('\n').length} linii)');
}
```

</details>

```console
$ dart run tool/generuj_ast.dart
zapisano lib/src/ast.g.dart (73 linii)
```

Wynik (prawdziwy plik, bez zmian):

```dart
// Plik: ast_demo/lib/src/ast.g.dart
// WYGENEROWANE przez tool/generuj_ast.dart — nie edytuj.

// ignore_for_file: no_leading_underscores_for_library_prefixes

import 'package:meta/meta.dart' as _i1;

@_i1.immutable
sealed class Wyrazenie {
  const Wyrazenie();

  R akceptuj<R>(WyrazenieWizytator<R> w);
}

final class Liczba extends Wyrazenie {
  const Liczba(this.wartosc);

  final double wartosc;

  @override
  R akceptuj<R>(WyrazenieWizytator<R> w) => w.odwiedzLiczba(this);
}

final class Zmienna extends Wyrazenie {
  const Zmienna(this.nazwa);

  final String nazwa;

  @override
  R akceptuj<R>(WyrazenieWizytator<R> w) => w.odwiedzZmienna(this);
}

final class Dzialanie extends Wyrazenie {
  const Dzialanie(this.op, this.lewa, this.prawa);

  final String op;

  final Wyrazenie lewa;

  final Wyrazenie prawa;

  @override
  R akceptuj<R>(WyrazenieWizytator<R> w) => w.odwiedzDzialanie(this);
}

final class Wywolanie extends Wyrazenie {
  const Wywolanie(this.funkcja, this.argumenty, this.warunek);

  final Zmienna funkcja;

  final List<Wyrazenie> argumenty;

  final Wyrazenie? warunek;

  @override
  R akceptuj<R>(WyrazenieWizytator<R> w) => w.odwiedzWywolanie(this);
}

abstract interface class WyrazenieWizytator<R> {
  R odwiedzLiczba(Liczba wezel);
  R odwiedzZmienna(Zmienna wezel);
  R odwiedzDzialanie(Dzialanie wezel);
  R odwiedzWywolanie(Wywolanie wezel);
}

extension WyrazenieDzieci on Wyrazenie {
  List<Wyrazenie> get dzieci => switch (this) {
    Liczba() => const [],
    Zmienna() => const [],
    final Dzialanie w => [w.lewa, w.prawa],
    final Wywolanie w => [w.funkcja, ...w.argumenty, ?w.warunek],
  };
}
```

W tym wariancie `akceptuj` jest metodą klasy, a nie rozszerzeniem z `switch` jak w [2.3](03-source-gen-adnotacje.md). Skoro skrypt generuje również same klasy węzłów, może dopisać im metodę. Generator z adnotacji takiej możliwości nie ma: klas użytkownika nie zmodyfikuje, więc dokłada rozszerzenie.

Użycie:

```dart
// Plik: ast_demo/lib/ast.dart
export 'src/ast.g.dart';
```

```dart
// Plik: ast_demo/bin/main.dart
import 'package:ast_demo/ast.dart';

class Wypisz implements WyrazenieWizytator<String> {
  @override
  String odwiedzLiczba(Liczba w) => '${w.wartosc}';
  @override
  String odwiedzZmienna(Zmienna w) => w.nazwa;
  @override
  String odwiedzDzialanie(Dzialanie w) =>
      '(${w.lewa.akceptuj(this)} ${w.op} ${w.prawa.akceptuj(this)})';
  @override
  String odwiedzWywolanie(Wywolanie w) =>
      '${w.funkcja.nazwa}(${w.argumenty.map((a) => a.akceptuj(this)).join(', ')})'
      '${w.warunek == null ? '' : ' gdy ${w.warunek!.akceptuj(this)}'}';
}

int policzWezly(Wyrazenie w) =>
    1 + w.dzieci.fold(0, (suma, d) => suma + policzWezly(d));

void main() {
  const e = Wywolanie(
    Zmienna('max'),
    [Liczba(1), Dzialanie('*', Zmienna('x'), Liczba(2))],
    Dzialanie('>', Zmienna('x'), Liczba(0)),
  );
  print(e.akceptuj(Wypisz()));
  print('węzłów: ${policzWezly(e)}');
}
// Oczekiwane wyjście:
// max(1.0, (x * 2.0)) gdy (x > 0.0)
// węzłów: 9
```

Dzięki konstruktorom `const` całe drzewo może być stałą czasu kompilacji. To wygodne np. w tablicach reguł upraszczania wyrażeń.

> **W aplikacji graficznej:** generator z opisu to dobra droga dla **protokołu** między backendem obliczeniowym a interfejsem: komunikatów, komend edycji i zdarzeń. Jeden plik opisu może zasilać generator Darta i generator dla drugiej strony (np. C przez FFI — zob. tutorial o integracji FFI), a obie strony pozostają zgodne.

### Sklejanie napisów — dla porównania

```dart
// Plik: proby/bin/p6_sklejanie.dart
// Ta sama klasa węzła, sklejana z napisów.
String klasaWezla(String nazwa, Map<String, String> pola) {
  final b = StringBuffer('final class $nazwa extends Wyrazenie {\n');
  b.writeln('  const $nazwa(${pola.keys.map((p) => 'this.$p').join(', ')});');
  for (final MapEntry(key: p, value: t) in pola.entries) {
    b.writeln('  final $t $p;');
  }
  b.writeln('  @override');
  b.writeln('  R akceptuj<R>(WyrazenieWizytator<R> w) => w.odwiedz$nazwa(this);');
  b.writeln('}');
  return b.toString();
}

void main() {
  print(klasaWezla('Dzialanie', {'op': 'String', 'lewa': 'Wyrazenie'}));
}
// Oczekiwane wyjście:
// final class Dzialanie extends Wyrazenie {
//   const Dzialanie(this.op, this.lewa);
//   final String op;
//   final Wyrazenie lewa;
//   @override
//   R akceptuj<R>(WyrazenieWizytator<R> w) => w.odwiedzDzialanie(this);
// }
```

| Kryterium | Napisy | `code_builder` |
|-----------|--------|----------------|
| objętość kodu generatora | mała | 2–3 razy większa |
| czytelność szablonu | widać docelowy kod | trzeba „tłumaczyć” w głowie |
| importy i prefiksy | ręcznie, łatwo o błąd | automatycznie (`scoped`) |
| składnia (przecinki, `?`, `const`) | ręcznie | z konstrukcji (z zastrzeżeniem `useNullSafetySyntax`) |
| ponowne użycie fragmentów | funkcje zwracające napisy | funkcje zwracające `Spec`, łatwe do składania |
| zależność | brak | `code_builder` (+ `built_value`, `built_collection`) |

Rozsądna reguła: małe, płaskie wyjście bez nowych importów (jak `dzieci` w [2.4](04-analyzer-elementy.md)) — napisy. Samodzielna biblioteka z importami albo kod składany z wielu kawałków (warunkowo dodawane metody, wspólne fragmenty dla kilku builderów) — `code_builder`.

---

## 6. `code_builder` w generatorze `source_gen`

### Wariant A: `SharedPartBuilder` — emiter bez alokatora

Plik `part` nie może mieć własnych importów (bez eksperymentu `enhanced-parts`), a `source_gen` łączy wyjścia wielu generatorów w jeden `.g.dart`. Generator zwraca więc **fragment** emitowany przez `DartEmitter()` bez alokatora i opiera się na importach biblioteki-gospodarza. Specyfikacje warto wydzielić, żeby mógł ich użyć też wariant B:

```dart
// Plik: wizytator_gen/lib/src/specs.dart
import 'package:code_builder/code_builder.dart';

/// Wspólne dla obu builderów: interfejs wizytatora i rozszerzenie `akceptuj`.
List<Spec> specyWizytatora({
  required Reference baza,
  required List<Reference> podklasy,
  required String przedrostek,
}) {
  final nazwa = baza.symbol!;
  final r = refer('R');
  TypeReference wizytatorR() => TypeReference(
    (t) => t
      ..symbol = '${nazwa}Wizytator'
      ..types.add(r),
  );
  return [
    Class(
      (c) => c
        ..name = '${nazwa}Wizytator'
        ..abstract = true
        ..modifier = ClassModifier.interface
        ..types.add(r)
        ..methods.addAll([
          for (final p in podklasy)
            Method(
              (m) => m
                ..name = '$przedrostek${p.symbol}'
                ..returns = r
                ..requiredParameters.add(
                  Parameter(
                    (b) => b
                      ..name = 'wezel'
                      ..type = p,
                  ),
                ),
            ),
        ]),
    ),
    Extension(
      (e) => e
        ..name = '${nazwa}Akceptuj'
        ..on = baza
        ..methods.add(
          Method(
            (m) => m
              ..name = 'akceptuj'
              ..types.add(r)
              ..returns = r
              ..requiredParameters.add(
                Parameter(
                  (b) => b
                    ..name = 'w'
                    ..type = wizytatorR(),
                ),
              )
              ..lambda = true
              ..body = SwitchExpression(
                (s) => s
                  ..value = refer('this')
                  ..cases.addAll([
                    for (final p in podklasy)
                      CaseExpression(
                        (c) => c
                          ..pattern = Pattern.declareFinal('x', type: p)
                          ..body = refer('w')
                              .property('$przedrostek${p.symbol}')
                              .call([refer('x')]),
                      ),
                  ]),
              ).code,
          ),
        ),
    ),
  ];
}
```

```dart
// Plik: wizytator_gen/lib/src/generator.dart
import 'package:analyzer/dart/element/element.dart';
import 'package:build/build.dart';
import 'package:code_builder/code_builder.dart';
import 'package:source_gen/source_gen.dart';
import 'package:wizytator_annotation/wizytator_annotation.dart';

import 'specs.dart';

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
    final specy = specyWizytatora(
      baza: refer(element.name!),
      podklasy: [
        for (final c in element.library.classes)
          if (c.supertype?.element == element && !c.isAbstract) refer(c.name!),
      ],
      przedrostek: annotation.read('przedrostek').stringValue,
    );
    // Część (part) nie może mieć importów: emiter BEZ alokatora,
    // a nazwy muszą być widoczne przez importy biblioteki-gospodarza.
    final emiter = DartEmitter(useNullSafetySyntax: true);
    return specy.map((s) => '${s.accept(emiter)}').join('\n\n');
  }
}
```

Generator nie formatuje: `SharedPartBuilder` (i `PartBuilder`, `LibraryBuilder`) mają parametr `formatOutput` z domyślnym formatowaniem przez `dart_style`. Builder i `build.yaml` są takie jak w [2.3](03-source-gen-adnotacje.md). Na aplikacji z tamtego modułu (`Wyrazenie`, `Liczba`, `Suma`) wynik jest identyczny z wersją sklejaną z napisów:

```dart
// Plik: app/lib/wyrazenie.g.dart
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

```console
$ dart run bin/main.dart
9.0
```

### Wariant B: `LibraryBuilder` — osobna biblioteka z importami

Gdy generowany kod potrzebuje importów, których biblioteka użytkownika nie ma (np. `dart:typed_data` w dekoderze binarnym z [4.1](../04-projekt/01-generator-dekoderow-binarnych.md)), lepiej wygenerować **osobną bibliotekę**. Odwołania do klas użytkownika dostają wtedy URL biblioteki wejściowej (`element.library.uri`), a emiter `scoped` dopisuje import.

> **Pułapka:** `source_gen` i `code_builder` eksportują klasę o tej samej nazwie `LibraryBuilder`. Plik importujący oba pakiety bez `hide` się nie kompiluje:
>
> ```console
> $ dart analyze
>   error - lib/builder.dart:11:5 - 'LibraryBuilder' isn't a function. Try correcting the name to match an existing function, or define a method or function named 'LibraryBuilder'. - invocation_of_non_function
>   error - lib/builder.dart:11:5 - The name 'LibraryBuilder' is defined in the libraries 'package:code_builder/src/specs/library.dart (via package:code_builder/code_builder.dart)' and 'package:source_gen/src/builder.dart (via package:source_gen/source_gen.dart)'. Try using 'as prefix' for one of the import directives, or hiding the name from all but one of the imports. - ambiguous_import
> ```
>
> Rozwiązanie: `import 'package:code_builder/code_builder.dart' hide LibraryBuilder;` w generatorze, a w `builder.dart` nie importuj `code_builder` wcale. Podobne kolizje grożą z `analyzer` (`FunctionType`, `RecordType` są w obu pakietach).

Pierwsze podejście to ten sam `GeneratorForAnnotation`, tylko z `Library` i emiterem `scoped`:

```dart
// Plik: wizytator_gen/lib/src/generator_lib.dart (pierwsza wersja)
import 'package:analyzer/dart/element/element.dart';
import 'package:build/build.dart';
import 'package:code_builder/code_builder.dart' hide LibraryBuilder;
import 'package:source_gen/source_gen.dart';
import 'package:wizytator_annotation/wizytator_annotation.dart';

import 'specs.dart';

/// Wersja dla `LibraryBuilder`: osobna biblioteka z własnymi importami.
class WizytatorLibGenerator extends GeneratorForAnnotation<GenerujWizytatora> {
  WizytatorLibGenerator() : super(inPackage: 'wizytator_annotation');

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
    // URL biblioteki wejściowej, np. package:app/wyrazenie.dart.
    final url = element.library.uri.toString();
    final specy = specyWizytatora(
      baza: refer(element.name!, url),
      podklasy: [
        for (final c in element.library.classes)
          if (c.supertype?.element == element && !c.isAbstract)
            refer(c.name!, url),
      ],
      przedrostek: annotation.read('przedrostek').stringValue,
    );
    final biblioteka = Library((l) => l..body.addAll(specy));
    return '${biblioteka.accept(DartEmitter.scoped(useNullSafetySyntax: true))}';
  }
}
```

```dart
// Plik: wizytator_gen/lib/builder.dart
import 'package:build/build.dart';
import 'package:source_gen/source_gen.dart';

import 'src/generator.dart';
import 'src/generator_lib.dart';

Builder wizytatorBuilder(BuilderOptions options) =>
    SharedPartBuilder([WizytatorGenerator()], 'wizytator');

Builder wizytatorLibBuilder(BuilderOptions options) => LibraryBuilder(
  WizytatorLibGenerator(),
  generatedExtension: '.wizytator.dart',
);
```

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
  wizytator_lib:
    import: "package:wizytator_gen/builder.dart"
    builder_factories: ["wizytatorLibBuilder"]
    build_extensions: {".dart": [".wizytator.dart"]}
    auto_apply: none
    build_to: source
```

Drugi builder ma `auto_apply: none`, więc pakiet, który go chce, włącza go jawnie (i wyłącza wariant `part`):

```yaml
# Plik: app2/build.yaml
targets:
  $default:
    builders:
      wizytator_gen:wizytator:
        enabled: false
      wizytator_gen:wizytator_lib:
        enabled: true
```

```dart
// Plik: app2/lib/wyrazenie.dart
import 'package:wizytator_annotation/wizytator_annotation.dart';

@GenerujWizytatora(przedrostek: 'na')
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

Plik nie ma dyrektywy `part` — wynik jest osobną biblioteką:

```console
$ dart run build_runner build
...
  1s wizytator_gen:wizytator_lib on 2 inputs: 1 output, 1 no-op
  Built with build_runner/aot in 40s; wrote 1 output.
```

```dart
// Plik: app2/lib/wyrazenie.wizytator.dart
// GENERATED CODE - DO NOT MODIFY BY HAND
// dart format width=80

// **************************************************************************
// WizytatorLibGenerator
// **************************************************************************

// ignore_for_file: no_leading_underscores_for_library_prefixes

import 'package:app2/wyrazenie.dart' as _i1;

abstract interface class WyrazenieWizytator<R> {
  R naLiczba(_i1.Liczba wezel);
  R naSuma(_i1.Suma wezel);
}

extension WyrazenieAkceptuj on _i1.Wyrazenie {
  R akceptuj<R>(WyrazenieWizytator<R> w) => switch (this) {
    final _i1.Liczba x => w.naLiczba(x),
    final _i1.Suma x => w.naSuma(x),
  };
}
```

```dart
// Plik: app2/bin/main.dart
import 'package:app2/wyrazenie.dart';
import 'package:app2/wyrazenie.wizytator.dart';

class Ewaluator implements WyrazenieWizytator<double> {
  @override
  double naLiczba(Liczba w) => w.wartosc;
  @override
  double naSuma(Suma w) => w.lewa.akceptuj(this) + w.prawa.akceptuj(this);
}

void main() => print(Suma(Liczba(2), Liczba(5)).akceptuj(Ewaluator()));
// Oczekiwane wyjście:
// 7.0
```

`LibraryBuilder` dopisał nagłówek `// dart format width=80`. Dzięki niemu `dart format` uruchomione na całym projekcie nie przeformatuje pliku inaczej, niż zrobił to generator (a test „kod jest aktualny” z [2.1](01-skrypt-generujacy.md) nie zgłasza różnic).

| | `SharedPartBuilder` + `DartEmitter()` | `LibraryBuilder` + `DartEmitter.scoped()` |
|-|---------------------------------------|-------------------------------------------|
| importy | tylko te z biblioteki użytkownika | własne, automatyczne |
| dostęp do prywatnych `_` | tak (ta sama biblioteka) | nie |
| użytkownik dopisuje | `part 'x.g.dart';` | `import 'x.wizytator.dart';` |
| łączenie z innymi generatorami | jeden `.g.dart` przez `combining_builder` | osobny plik na builder |
| kilka adnotacji w jednym pliku | działa | wymaga jednej `Library` na plik (ćwiczenie 4) |

> **Pułapka:** pierwsza wersja `WizytatorLibGenerator` padła, gdy w pliku pojawiła się druga klasa z adnotacją. `GeneratorForAnnotation` skleja wyniki dla kolejnych elementów, więc druga `Library` wnosi swój `import` w środek pliku:
>
> ```console
>   Could not format because the source could not be parsed:
>
>   line 23, column 1 of .: Directives must appear before any declarations.
>      ╷
>   23 │ import 'package:app2/wyrazenie.dart' as _i1;abstract interface class TypWizytator<R> {R odwiedzTypLiczbowy(_i1.TypLiczbowy wezel);
>      │ ^^^^^^
>      ╵
>   0s wizytator_gen:wizytator_lib on 2 inputs: 1 skipped, 1 output
>   Failed to build with build_runner/aot in 0s; wrote 1 output.
> ```
>
> Komunikat pochodzi z `dart_style`, a nie z generatora. Ten sam wyjątek (`FormatterException`) dostaniesz w skrypcie dla każdego niepoprawnego składniowo wyniku:

```dart
// Plik: proby/bin/p7_blad_formatu.dart
import 'package:dart_style/dart_style.dart';

void main() {
  final f = DartFormatter(languageVersion: DartFormatter.latestLanguageVersion);
  try {
    f.format('class A { int x = ; }', uri: 'ast.g.dart');
  } on FormatterException catch (e) {
    print(e.message());
  }
  print(DartFormatter.latestLanguageVersion);
}
// Oczekiwane wyjście:
// Could not format because the source could not be parsed:
//
// line 1, column 19 of ast.g.dart: Expected an identifier.
//   ╷
// 1 │ class A { int x = ; }
//   │                   ^
//   ╵
// 3.14.0
```

Formatter jest więc tanim pierwszym testem składni wyniku. Testy treści (`build_test`) opisuje [3.1](../03-testy-i-debugowanie/01-testowanie-generatorow.md).

## Ściągawka

| Problem przy sklejaniu napisów | W `code_builder` | Na co uważać |
|--------------------------------|------------------|--------------|
| importy i prefiksy (`_i1.Foo`) | `refer('Foo', 'package:x/x.dart')` + `DartEmitter.scoped()` | importy pojawiają się **tylko** przy emisji całej `Library` |
| przecinki, nawiasy, `;` | builder `..requiredParameters.add(...)` | brak sprawdzania typów — błędny kod też się wyemituje |
| `?` przy typach | `TypeReference(..isNullable = true)` | bez `useNullSafetySyntax: true` znak `?` **znika** po cichu |
| formatowanie | `DartFormatter(languageVersion: ...).format(...)` | `languageVersion` jest wymagane; zły kod → `FormatterException` |
| `switch` z wzorcami | `SwitchExpression`, `CaseExpression`, `Pattern.object/declareFinal` | nowość 4.12; nie ma elementu null-aware `?x` |
| literały napisów | `literalString(tekst)` | **nie** ucieka `$` ani `\` — dane z zewnątrz uciekaj sam |
| kolizja nazw z `source_gen` | `LibraryBuilder` jest w obu pakietach | `import 'package:code_builder/...' hide LibraryBuilder;` |

---

## Podsumowanie

1. `code_builder` buduje kod z niezmiennych specyfikacji (`Library`, `Class`, `Method`, `Field`, `Extension`, wyrażenia). Emiter zamienia je na tekst, a `DartFormatter` formatuje.
2. `refer(symbol, url)` z emiterem `DartEmitter.scoped()` daje automatyczne importy z prefiksami `_iN`, ale tylko przy emisji całej `Library`.
3. Dla plików `part` używaj `DartEmitter()` bez alokatora — nazwy muszą być dostępne przez importy biblioteki użytkownika.
4. `useNullSafetySyntax: true` ustawiaj zawsze, bo bez niego `?` znika bez ostrzeżenia. `orderDirectives: true` sortuje importy.
5. `literalString` nie ucieka `$` ani `\`. Dane spoza generatora wstawiaj jako `raw: true` albo przez własny escaper.
6. Od 4.12 są `SwitchExpression`, `CaseExpression` i `Pattern`. Brakujące konstrukcje (np. `?x`) wstawisz przez `Code`/`CodeExpression`.
7. `DartFormatter` wymaga `languageVersion`. Niepoprawny wynik kończy się `FormatterException` z pozycją — to pierwszy test składni.
8. `LibraryBuilder` z `source_gen` koliduje z `LibraryBuilder` z `code_builder` (`hide`). Generator dla osobnej biblioteki powinien zwracać **jedną** `Library` na plik wejściowy.

---

## Ćwiczenia

### Ćwiczenie 1: Co wyemituje emiter? (Przewidź wynik)

Bez uruchamiania: co wypisze `p3_nullable.dart` z sekcji 3 w każdej z pięciu linii `print`? Zwróć uwagę na `?`, import `dart:core` i kolejność dyrektyw.

<details><summary>Odpowiedź</summary>

```
final Wyrazenie warunek;

final Wyrazenie? warunek;

import 'dart:math';

import 'package:b/b.dart';List<Wyrazenie> x;

'koszt: $cena'
'koszt: \$cena'
```

1. Bez `useNullSafetySyntax` znak `?` znika.
2. Z flagą — jest.
3. `List` z `dart:core` nie dostaje importu ani prefiksu. `orderDirectives` stawia `dart:math` przed `package:b` (emiter nie formatuje, stąd `;List` w jednej linii).
4. `literalString` przepisuje tekst jak leci: pierwszy literał w wygenerowanym kodzie to interpolacja zmiennej `cena`, drugi — dosłowny `$cena`.

</details>

### Ćwiczenie 2: Spread, który nie jest listą (Znajdź błąd)

Pierwsza wersja `dzieciWezla` i `przypadek` w skrypcie z sekcji 5 wyglądała tak:

<!-- pomin -->
```dart
List<Expression> dzieciWezla(Map<String, String> pola) => [
  for (final MapEntry(key: p, value: t) in pola.entries)
    if (wezly.containsKey(t) || t == baza)
      refer('w').property(p)
    else if (t == 'List<$baza>')
      refer('w').property(p).spread
    else if (t == '$baza?')
      refer('w').property(p).nullSafeSpread, // ...?w.p — lista bez nulla
];

// w rozszerzeniu:
CaseExpression(
  (c) => c
    ..pattern = Pattern.declareFinal('w', type: refer(nazwa))
    ..body = literalList(dzieciWezla(pola)),
),
```

Skrypt wykonał się bez błędu i zapisał plik. Co zgłosi `dart analyze` i dlaczego `code_builder` tego nie wyłapał?

<details><summary>Odpowiedź</summary>

```console
$ dart analyze
Analyzing ast_demo...
  error - lib/src/ast.g.dart:70:58 - Spread elements in list or set literals must implement 'Iterable'. - not_iterable_spread
warning - lib/src/ast.g.dart:67:18 - The value of the local variable 'w' isn't used. Try removing the variable or using it. - unused_local_variable
warning - lib/src/ast.g.dart:68:19 - The value of the local variable 'w' isn't used. Try removing the variable or using it. - unused_local_variable

3 issues found.
```

`nullSafeSpread` emituje `...?w.warunek`, czyli spread **kolekcji** nullable. Pole `warunek` ma typ `Wyrazenie?`, a nie listę. Właściwa konstrukcja to element null-aware `?w.warunek`, którego `code_builder` 4.13 nie ma — stąd `CodeExpression(Code('?w.$p'))`. Ostrzeżenia dotyczą `final Liczba w => []` dla węzłów bez dzieci. Poprawka: `Pattern.object(refer(nazwa))` i `literalConstList([])`.

`code_builder` operuje na **składni**, nie na typach. Nie wie, czym jest `w.warunek`, więc wyemituje każdą składniowo poprawną konstrukcję. Dlatego wynik generatora zawsze przepuszczaj przez `dart analyze` (w CI — razem z testem aktualności).

</details>

### Ćwiczenie 3: Z napisów do specyfikacji (Przepisz idiomatycznie)

Przepisz `klasaWezla` z `p6_sklejanie.dart` (sekcja 5) na `code_builder` tak, żeby wynik po formatowaniu był poprawną klasą z konstruktorem `const`.

<details><summary>Rozwiązanie referencyjne</summary>

```dart
// Plik: proby/bin/p8_cw3.dart
import 'package:code_builder/code_builder.dart';
import 'package:dart_style/dart_style.dart';

Class klasaWezla(String nazwa, Map<String, String> pola) => Class(
  (c) => c
    ..name = nazwa
    ..modifier = ClassModifier.final$
    ..extend = refer('Wyrazenie')
    ..constructors.add(
      Constructor(
        (k) => k
          ..constant = true
          ..requiredParameters.addAll([
            for (final p in pola.keys)
              Parameter(
                (b) => b
                  ..name = p
                  ..toThis = true,
              ),
          ]),
      ),
    )
    ..fields.addAll([
      for (final MapEntry(key: p, value: t) in pola.entries)
        Field(
          (f) => f
            ..name = p
            ..modifier = FieldModifier.final$
            ..type = refer(t),
        ),
    ])
    ..methods.add(
      Method(
        (m) => m
          ..name = 'akceptuj'
          ..annotations.add(refer('override'))
          ..types.add(refer('R'))
          ..returns = refer('R')
          ..requiredParameters.add(
            Parameter(
              (b) => b
                ..name = 'w'
                ..type = refer('WyrazenieWizytator<R>'),
            ),
          )
          ..lambda = true
          ..body = refer(
            'w',
          ).property('odwiedz$nazwa').call([refer('this')]).code,
      ),
    ),
);

void main() {
  final kod = klasaWezla('Dzialanie', {'op': 'String', 'lewa': 'Wyrazenie'})
      .accept(DartEmitter(useNullSafetySyntax: true));
  print(
    DartFormatter(
      languageVersion: DartFormatter.latestLanguageVersion,
    ).format('$kod').trimRight(),
  );
}
// Oczekiwane wyjście:
// final class Dzialanie extends Wyrazenie {
//   const Dzialanie(this.op, this.lewa);
//
//   final String op;
//
//   final Wyrazenie lewa;
//
//   @override
//   R akceptuj<R>(WyrazenieWizytator<R> w) => w.odwiedzDzialanie(this);
// }
```

`refer('WyrazenieWizytator<R>')` to skrót: symbol z argumentem typu zapisanym jako tekst działa, bo emiter wstawia symbol dosłownie. Jeśli typ ma mieć URL (import), użyj `TypeReference` z `types.add(...)` jak w `wizytatorR()` z sekcji 5. Inaczej alokator dostanie „nazwę” `WyrazenieWizytator<R>` i nie rozdzieli jej poprawnie.

</details>

### Ćwiczenie 4: Jedna biblioteka na plik (Zadanie)

Popraw `WizytatorLibGenerator` z sekcji 6 tak, żeby plik z dwiema klasami `@GenerujWizytatora()` dawał jedną poprawną bibliotekę z jednym importem. Wskazówka: zamiast `GeneratorForAnnotation` rozszerz zwykły `Generator` i przejdź po `library.annotatedWith(...)`. Przetestuj, dopisując do `app2/lib/wyrazenie.dart`:

<!-- pomin -->
```dart
@GenerujWizytatora()
sealed class Typ {}

class TypLiczbowy extends Typ {}
```

<details><summary>Rozwiązanie referencyjne</summary>

```dart
// Plik: wizytator_gen/lib/src/generator_lib.dart
import 'package:analyzer/dart/element/element.dart';
import 'package:build/build.dart';
import 'package:code_builder/code_builder.dart' hide LibraryBuilder;
import 'package:source_gen/source_gen.dart';
import 'package:wizytator_annotation/wizytator_annotation.dart';

import 'specs.dart';

/// Jedna biblioteka wyjściowa na plik wejściowy — niezależnie od tego,
/// ile klas ma adnotację. Importy zbiera wspólny emiter.
class WizytatorLibGenerator extends Generator {
  static const _adnotacja = TypeChecker.typeNamed(
    GenerujWizytatora,
    inPackage: 'wizytator_annotation',
  );

  @override
  String? generate(LibraryReader library, BuildStep buildStep) {
    final specy = <Spec>[];
    for (final AnnotatedElement(:element, :annotation)
        in library.annotatedWith(_adnotacja)) {
      if (element is! ClassElement || !element.isSealed) {
        throw InvalidGenerationSource(
          '@GenerujWizytatora wymaga klasy sealed.',
          element: element,
        );
      }
      final url = element.library.uri.toString();
      specy.addAll(
        specyWizytatora(
          baza: refer(element.name!, url),
          podklasy: [
            for (final c in element.library.classes)
              if (c.supertype?.element == element && !c.isAbstract)
                refer(c.name!, url),
          ],
          przedrostek: annotation.read('przedrostek').stringValue,
        ),
      );
    }
    if (specy.isEmpty) return null; // brak adnotacji — brak pliku
    final biblioteka = Library((l) => l..body.addAll(specy));
    return '${biblioteka.accept(DartEmitter.scoped(useNullSafetySyntax: true))}';
  }
}
```

```console
$ dart run build_runner build
...
  Built with build_runner/aot in 45s; wrote 1 output.
```

```dart
// Plik: app2/lib/wyrazenie.wizytator.dart (od linii z ignore_for_file)
// ignore_for_file: no_leading_underscores_for_library_prefixes

import 'package:app2/wyrazenie.dart' as _i1;

abstract interface class WyrazenieWizytator<R> {
  R naLiczba(_i1.Liczba wezel);
  R naSuma(_i1.Suma wezel);
}

extension WyrazenieAkceptuj on _i1.Wyrazenie {
  R akceptuj<R>(WyrazenieWizytator<R> w) => switch (this) {
    final _i1.Liczba x => w.naLiczba(x),
    final _i1.Suma x => w.naSuma(x),
  };
}

abstract interface class TypWizytator<R> {
  R odwiedzTypLiczbowy(_i1.TypLiczbowy wezel);
}

extension TypAkceptuj on _i1.Typ {
  R akceptuj<R>(TypWizytator<R> w) => switch (this) {
    final _i1.TypLiczbowy x => w.odwiedzTypLiczbowy(x),
  };
}
```

`dart analyze` zwraca „No issues found!”, a `dart run bin/main.dart` nadal wypisuje `7.0`. Jeden emiter `scoped` na całą bibliotekę gwarantuje jeden import na URL i spójne prefiksy. `return null` sprawia, że pliki bez adnotacji nie dostają pustego wyjścia.

</details>

---

**Następny moduł:** [3.1 Testowanie generatorów](../03-testy-i-debugowanie/01-testowanie-generatorow.md)
**Poprzedni moduł:** [2.4 package:analyzer w generatorze](04-analyzer-elementy.md)
