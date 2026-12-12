---
id: "1.2"
title: "Gotowe generatory w praktyce: json_serializable i freezed"
difficulty: "intermediate"
section: "01-build-runner"
prerequisites:
  - "Jak działa build_runner"
  - "Modele i JSON (dart_backend_tutorial 2.2)"
---

# 1.2 Gotowe generatory w praktyce: json_serializable i freezed

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [1.1 Jak działa build_runner](01-jak-dziala-build-runner.md), [Modele i JSON we wspólnym pakiecie](https://github.com/kamil-krawczyk/dart_backend_tutorial/blob/main/02-rest/02-modele-json.md), [dart:convert — JSON i kodowania](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/10-standard-library/05-dart-convert.md), [Klasy zapieczętowane](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/05-oop/05-class-modifiers.md)
- **Cele nauki:**
  1. Używać zaawansowanych opcji `json_serializable`: konwerterów (`JsonConverter`), `fieldRename`, `checked`, `genericArgumentFactories`, `explicit_to_json` w `build.yaml`.
  2. Wiedzieć, czego `json_serializable` **nie** umie (klasy `sealed`) i jak to obejść.
  3. Modelować dane sceny przez `freezed` 4: unie z dyskryminatorem, głęboki `copyWith`, równość kolekcji, konstruktory główne.
  4. Oszacować koszt generowanego kodu i rozpoznać pułapki migracji między wersjami.

---

Podstawy `json_serializable` (adnotacja, `part`, `_$XFromJson`) znasz z [modułu 2.2 tutorialu backendowego](https://github.com/kamil-krawczyk/dart_backend_tutorial/blob/main/02-rest/02-modele-json.md) i z [9.1](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/09-libraries/01-libraries-packages.md). Tu interesuje nas to, co pojawia się dopiero przy prawdziwym modelu dokumentu graficznego: własne typy (kolor jako `int`, punkt jako `[x, y]`), hierarchie kształtów, niezmienne drzewa sceny z wygodną modyfikacją.

Wersje użyte w tym module (najnowsze w chwili pisania, zainstalowane przez `dart pub add`):

```yaml
dependencies:
  json_annotation: ^4.12.0
  freezed_annotation: ^3.1.0
dev_dependencies:
  build_runner: ^2.17.1
  json_serializable: ^6.15.2
  freezed: ^4.0.3
```

---

## 1. Konwertery: własne typy w JSON-ie

Silnik rysujący trzyma kolor jako jeden `int` w formacie ARGB, a plik dokumentu — jako czytelny napis `#RRGGBBAA`. Typ `Kolor` to typ rozszerzający (*extension type*, zob. [9.2](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/09-libraries/02-extensions.md)), więc w pamięci jest zwykłym `int`. Konwerter implementuje `JsonConverter<TypDarta, TypJson>`:

```dart
// lib/kolor.dart
import 'package:json_annotation/json_annotation.dart';

/// Kolor ARGB w jednym int — tak, jak trzyma go silnik rysujący.
extension type const Kolor(int argb) {}

/// W JSON-ie kolor to napis "#RRGGBBAA" — czytelny dla człowieka.
class KolorConverter implements JsonConverter<Kolor, String> {
  const KolorConverter();

  @override
  Kolor fromJson(String hex) {
    final v = int.parse(hex.substring(1), radix: 16); // RRGGBBAA
    return Kolor(((v & 0xFF) << 24) | (v >> 8));
  }

  @override
  String toJson(Kolor k) {
    final rgba = ((k.argb & 0xFFFFFF) << 8) | (k.argb >>> 24);
    return '#${rgba.toRadixString(16).padLeft(8, '0').toUpperCase()}';
  }
}
```

Konwerter musi mieć konstruktor `const`, bo używasz go jako adnotacji. Można go położyć na polu (`@KolorConverter() final Kolor tlo;`) albo — jak niżej — na całej klasie: wtedy generator stosuje go do **każdego** pola typu `Kolor`, także do elementów `List<Kolor>` (zob. ćwiczenie 4).

### `fieldRename`, `checked`, `unknownEnumValue`

```dart
// lib/warstwa.dart
import 'package:json_annotation/json_annotation.dart';

import 'kolor.dart';

part 'warstwa.g.dart';

enum TrybMieszania { normalny, mnozenie, ekran }

@JsonSerializable(fieldRename: FieldRename.snake, checked: true)
@KolorConverter()
class Warstwa {
  final String nazwa;
  final double kryciePct;
  final bool czyWidoczna;
  final Kolor kolorTla;
  @JsonKey(unknownEnumValue: TrybMieszania.normalny)
  final TrybMieszania trybMieszania;

  Warstwa({
    required this.nazwa,
    this.kryciePct = 100,
    this.czyWidoczna = true,
    required this.kolorTla,
    this.trybMieszania = TrybMieszania.normalny,
  });

  factory Warstwa.fromJson(Map<String, dynamic> json) =>
      _$WarstwaFromJson(json);
  Map<String, dynamic> toJson() => _$WarstwaToJson(this);
}

/// Strona wyników z serwera zasobów — generyczna po typie elementu.
@JsonSerializable(genericArgumentFactories: true)
class Strona<T> {
  final List<T> elementy;
  final int? nastepna;

  Strona(this.elementy, this.nastepna);

  factory Strona.fromJson(
    Map<String, dynamic> json,
    T Function(Object? json) fromJsonT,
  ) => _$StronaFromJson(json, fromJsonT);

  Map<String, dynamic> toJson(Object? Function(T value) toJsonT) =>
      _$StronaToJson(this, toJsonT);
}
```

Po `dart run build_runner build` powstaje (plik w całości, bez zmian):

```dart
// lib/warstwa.g.dart — WYGENEROWANY
// GENERATED CODE - DO NOT MODIFY BY HAND

part of 'warstwa.dart';

// **************************************************************************
// JsonSerializableGenerator
// **************************************************************************

Warstwa _$WarstwaFromJson(Map<String, dynamic> json) => $checkedCreate(
  'Warstwa',
  json,
  ($checkedConvert) {
    final val = Warstwa(
      nazwa: $checkedConvert('nazwa', (v) => v as String),
      kryciePct: $checkedConvert(
        'krycie_pct',
        (v) => (v as num?)?.toDouble() ?? 100,
      ),
      czyWidoczna: $checkedConvert('czy_widoczna', (v) => v as bool? ?? true),
      kolorTla: $checkedConvert(
        'kolor_tla',
        (v) => const KolorConverter().fromJson(v as String),
      ),
      trybMieszania: $checkedConvert(
        'tryb_mieszania',
        (v) =>
            $enumDecodeNullable(
              _$TrybMieszaniaEnumMap,
              v,
              unknownValue: TrybMieszania.normalny,
            ) ??
            TrybMieszania.normalny,
      ),
    );
    return val;
  },
  fieldKeyMap: const {
    'kryciePct': 'krycie_pct',
    'czyWidoczna': 'czy_widoczna',
    'kolorTla': 'kolor_tla',
    'trybMieszania': 'tryb_mieszania',
  },
);

Map<String, dynamic> _$WarstwaToJson(Warstwa instance) => <String, dynamic>{
  'nazwa': instance.nazwa,
  'krycie_pct': instance.kryciePct,
  'czy_widoczna': instance.czyWidoczna,
  'kolor_tla': const KolorConverter().toJson(instance.kolorTla),
  'tryb_mieszania': _$TrybMieszaniaEnumMap[instance.trybMieszania]!,
};

const _$TrybMieszaniaEnumMap = {
  TrybMieszania.normalny: 'normalny',
  TrybMieszania.mnozenie: 'mnozenie',
  TrybMieszania.ekran: 'ekran',
};

Strona<T> _$StronaFromJson<T>(
  Map<String, dynamic> json,
  T Function(Object? json) fromJsonT,
) => Strona<T>(
  (json['elementy'] as List<dynamic>).map(fromJsonT).toList(),
  (json['nastepna'] as num?)?.toInt(),
);

Map<String, dynamic> _$StronaToJson<T>(
  Strona<T> instance,
  Object? Function(T value) toJsonT,
) => <String, dynamic>{
  'elementy': instance.elementy.map(toJsonT).toList(),
  'nastepna': instance.nastepna,
};
```

Warto przeczytać wygenerowany kod przynajmniej raz — widać w nim całą semantykę opcji:

- **Wartości domyślne konstruktora** (`this.kryciePct = 100`) trafiają do `fromJson` jako `?? 100`. Brak klucza nie jest błędem.
- **`checked: true`** owija każde pole w `$checkedConvert`, który łapie `TypeError` i zamienia go w `CheckedFromJsonException` z nazwą klucza. Kosztem jest jedno domknięcie na pole — przy milionach obiektów to mierzalne, przy pliku dokumentu nie.
- **`unknownEnumValue`** sprawia, że nieznana wartość (plik zapisany nowszą wersją programu) nie wywraca odczytu.
- **`genericArgumentFactories`** dokłada do sygnatur funkcje `fromJsonT`/`toJsonT` — generator nie wie, czym jest `T`, więc oczekuje, że mu to powiesz.

```dart
// bin/warstwy.dart
import 'dart:convert';

import 'package:json_annotation/json_annotation.dart';
import 'package:m12/kolor.dart';
import 'package:m12/warstwa.dart';

void main() {
  final w = Warstwa.fromJson(
    jsonDecode('''{"nazwa": "Cienie", "krycie_pct": 40,
      "kolor_tla": "#10203080", "tryb_mieszania": "nakladka"}''')
        as Map<String, dynamic>,
  );
  print('${w.nazwa} ${w.kryciePct} ${w.trybMieszania.name}');
  print('argb: 0x${w.kolorTla.argb.toRadixString(16)}');
  print(jsonEncode(w.toJson()));

  try {
    Warstwa.fromJson({'nazwa': 'X', 'krycie_pct': '40', 'kolor_tla': '#000000FF'});
  } on CheckedFromJsonException catch (e) {
    print('klucz: ${e.key}, klasa: ${e.className}');
    print('przyczyna: ${e.innerError}');
  }

  final strona = Strona<Warstwa>.fromJson(
    {
      'elementy': [
        {'nazwa': 'Tło', 'kolor_tla': '#FFFFFFFF'},
      ],
      'nastepna': 2,
    },
    (j) => Warstwa.fromJson(j as Map<String, dynamic>),
  );
  print('${strona.elementy.single.nazwa}, następna: ${strona.nastepna}');
  print(jsonEncode(strona.toJson((w) => w.toJson())));
  print(const KolorConverter().toJson(const Kolor(0xFF336699)));
}
// Oczekiwane wyjście:
// Cienie 40.0 normalny
// argb: 0x80102030
// {"nazwa":"Cienie","krycie_pct":40.0,"czy_widoczna":true,"kolor_tla":"#10203080","tryb_mieszania":"normalny"}
// klucz: krycie_pct, klasa: Warstwa
// przyczyna: type 'String' is not a subtype of type 'num?' in type cast
// Tło, następna: 2
// {"elementy":[{"nazwa":"Tło","krycie_pct":100.0,"czy_widoczna":true,"kolor_tla":"#FFFFFFFF","tryb_mieszania":"normalny"}],"nastepna":2}
// #336699FF
```

> **Pułapka:** `krycie_pct: 40` zapisało się z powrotem jako `40.0`. Generator robi `(v as num).toDouble()`, a `jsonEncode` zapisuje `double` zawsze z częścią ułamkową. Jeśli test porównuje plik wejściowy z wyjściowym bajt w bajt, to się nie zgodzi — porównuj zdekodowane struktury.

### Opcje globalne w `build.yaml`

Każdą opcję adnotacji możesz ustawić dla całego pakietu w `build.yaml` (mechanizm opcji builderów opisuje [1.1](01-jak-dziala-build-runner.md)). Nazwy są w `snake_case`:

```yaml
# build.yaml
targets:
  $default:
    builders:
      json_serializable:
        options:
          explicit_to_json: true
          # field_rename: snake
          # checked: true
```

Opcja z adnotacji wygrywa z opcją z `build.yaml`. Zmiana `build.yaml` unieważnia wszystkie wyjścia buildera — `build_runner` sam przebuduje wszystkie pliki `.g.dart`.

---

## 2. Czego `json_serializable` nie umie: klasy `sealed`

Hierarchia kształtów czy pędzli to naturalnie klasa `sealed` (zob. [5.5](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/05-oop/05-class-modifiers.md)). Intuicja podpowiada, żeby oznaczyć adnotacją bazę. Generator nie obsługuje jednak dyskryminatora typu i nie wie nic o podklasach — wygeneruje konstruktor bazy:

```dart
// lib/proba_sealed.g.dart — WYGENEROWANY dla @JsonSerializable() na `sealed class Pedzel`
Pedzel _$PedzelFromJson(Map<String, dynamic> json) => Pedzel();
```

Sam generator kończy się sukcesem. Błąd wychodzi dopiero przy kompilacji:

```console
$ dart run bin/ps.dart
lib/proba_sealed.g.dart:9:55: Error: The class 'Pedzel' is abstract and can't be instantiated.
Pedzel _$PedzelFromJson(Map<String, dynamic> json) => Pedzel();
                                                      ^^^^^^
```

Rozwiązania są dwa: `freezed` z unią (sekcja 4) albo krótki ręczny `switch` w bazie i generator tylko dla podklas. Drugie jest przejrzyste i nie wymaga kolejnej zależności:

```dart
// lib/pedzel.dart
import 'package:json_annotation/json_annotation.dart';

part 'pedzel.g.dart';

// Na klasie sealed NIE ma @JsonSerializable — dyspozycję piszemy sami.
sealed class Pedzel {
  const Pedzel();

  factory Pedzel.fromJson(Map<String, dynamic> json) => switch (json['typ']) {
    'okragly' => Okragly.fromJson(json),
    'tekstura' => Teksturowy.fromJson(json),
    final typ => throw FormatException('Nieznany pędzel: $typ'),
  };

  Map<String, dynamic> toJson();
}

@JsonSerializable()
class Okragly extends Pedzel {
  final double promien;
  const Okragly(this.promien);

  factory Okragly.fromJson(Map<String, dynamic> json) =>
      _$OkraglyFromJson(json);
  @override
  Map<String, dynamic> toJson() => {'typ': 'okragly', ..._$OkraglyToJson(this)};
}

@JsonSerializable()
class Teksturowy extends Pedzel {
  final String plik;
  final double skala;
  const Teksturowy(this.plik, {this.skala = 1});

  factory Teksturowy.fromJson(Map<String, dynamic> json) =>
      _$TeksturowyFromJson(json);
  @override
  Map<String, dynamic> toJson() =>
      {'typ': 'tekstura', ..._$TeksturowyToJson(this)};
}
```

```dart
// lib/main.dart
import 'pedzel.dart';

void main() {
  final pedzle = [
    for (final j in [
      {'typ': 'okragly', 'promien': 4},
      {'typ': 'tekstura', 'plik': 'kreda.png'},
    ])
      Pedzel.fromJson(j),
  ];
  for (final p in pedzle) {
    final opis = switch (p) {
      Okragly(:final promien) => 'okrągły r=$promien',
      Teksturowy(:final plik, :final skala) => 'tekstura $plik x$skala',
    };
    print('$opis -> ${p.toJson()}');
  }
}
// Oczekiwane wyjście:
// okrągły r=4.0 -> {typ: okragly, promien: 4.0}
// tekstura kreda.png x1.0 -> {typ: tekstura, plik: kreda.png, skala: 1.0}
```

`switch` po wzorcach w `main` jest wyczerpujący — dodanie trzeciego pędzla zgłosi błąd kompilacji we wszystkich miejscach, które go nie obsługują. Ręczne pozostaje tylko mapowanie `'typ'` ↔ klasa (dwie linie na podklasę).

### `json_serializable` i konstruktory główne

Od Dart 3.13 klasa może mieć konstruktor główny (zob. [5.1](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/05-oop/01-classes-constructors.md)). `json_serializable` 6.15 go rozumie:

```dart
// lib/w.dart
import 'package:json_annotation/json_annotation.dart';

part 'w.g.dart';

@JsonSerializable()
class Wierzcholek(final double x, final double y, {final double? z}) {
  factory Wierzcholek.fromJson(Map<String, dynamic> json) =>
      _$WierzcholekFromJson(json);
  Map<String, dynamic> toJson() => _$WierzcholekToJson(this);
}
```

```dart
// lib/main2.dart
import 'w.dart';

void main() {
  final w = Wierzcholek.fromJson({'x': 1, 'y': 2});
  print(w.toJson());
}
// Oczekiwane wyjście:
// {x: 1.0, y: 2.0, z: null}
```

Wygenerowany kod:

```dart
// lib/w.g.dart — WYGENEROWANY (fragment pod nagłówkiem)
Wierzcholek _$WierzcholekFromJson(Map<String, dynamic> json) => Wierzcholek(
  (json['x'] as num).toDouble(),
  (json['y'] as num).toDouble(),
  z: (json['z'] as num?)?.toDouble(),
);

Map<String, dynamic> _$WierzcholekToJson(Wierzcholek instance) =>
    <String, dynamic>{'x': instance.x, 'y': instance.y, 'z': instance.z};
```

---

## 3. `freezed` 4 — co się zmieniło

`freezed` generuje dla klasy: pola, `==`/`hashCode` (z głęboką równością kolekcji), `toString`, `copyWith` (także zagnieżdżony) i — we współpracy z `json_serializable` — `fromJson`/`toJson` z dyskryminatorem unii. W tutorialach, które czytałeś, pojawiał się tylko z nazwy, a w sieci przeważają przykłady sprzed wersji 3. Najważniejsze różnice, sprawdzone na `freezed` 4.0.3:

| Wersja | Zmiana | Skutek dla starego kodu |
|--------|--------|-------------------------|
| 3.0 | klasa musi być `abstract` lub `sealed` (albo „klasyczna” z własnym konstruktorem) | `@freezed class X with _$X` przestaje się kompilować |
| 3.0 | metody `when`/`map` przeniesione do rozszerzenia `XPatterns`, zalecane wzorce Darta | stary kod z `when` dalej działa, ale to „legacy” |
| 4.0 | obsługa konstruktorów głównych Darta 3.13 | dużo mniej wygenerowanego kodu |
| 4.0 | `final` w parametrze konstruktora `factory` niedozwolone | `@unfreezed` nie zrobi już pól niemutowalnych |
| 4.x | domyślnie **bez formatowania** (`// dart format off`) | wygenerowany plik ma „dziwne” wcięcia — to celowe, dla szybkości |

### Pułapka migracji: brak `abstract`

```dart
// lib/p.dart
// ❌ BŁĄD KOMPILACJI
import 'package:freezed_annotation/freezed_annotation.dart';

part 'p.freezed.dart';

@freezed
class Punkt with _$Punkt {
  const factory Punkt(double x, double y) = _Punkt;
}
```

`build_runner` **nie** zgłasza błędu — generator kończy się sukcesem. Błąd pokazuje dopiero analizator:

```console
$ dart analyze
Analyzing m12b...

  error - lib/p.dart:6:7 - Missing concrete implementations of 'getter _$Punkt.x' and 'getter _$Punkt.y'. Try implementing the missing methods, or make the class abstract. - non_abstract_class_inherits_abstract_member

1 issue found.
```

Mixin `_$Punkt` deklaruje abstrakcyjne gettery `x`, `y`, a implementuje je dopiero klasa `_Punkt`. Poprawka: `abstract class Punkt with _$Punkt` (albo `sealed class`, jeśli konstruktorów jest kilka).

---

## 4. Scena w `freezed`: unia, `copyWith`, równość

```dart
// lib/scena.dart
import 'package:freezed_annotation/freezed_annotation.dart';

part 'scena.freezed.dart';
part 'scena.g.dart';

@freezed
abstract class Punkt with _$Punkt {
  const factory Punkt(double x, double y) = _Punkt;
  factory Punkt.fromJson(Map<String, dynamic> json) => _$PunktFromJson(json);
}

@Freezed(unionKey: 'typ')
sealed class Ksztalt with _$Ksztalt {
  const factory Ksztalt.prostokat({
    required Punkt rog,
    required double szer,
    required double wys,
  }) = Prostokat;

  const factory Ksztalt.kolo({required Punkt srodek, required double r}) =
      Kolo;

  @FreezedUnionValue('linia')
  const factory Ksztalt.sciezka({required List<Punkt> punkty}) = Sciezka;

  factory Ksztalt.fromJson(Map<String, dynamic> json) =>
      _$KsztaltFromJson(json);
}

@freezed
abstract class Scena with _$Scena {
  const factory Scena({
    required String tytul,
    required Ksztalt zaznaczony,
    @Default([]) List<Ksztalt> ksztalty,
  }) = _Scena;

  factory Scena.fromJson(Map<String, dynamic> json) => _$ScenaFromJson(json);
}
```

Dwie dyrektywy `part`: `scena.freezed.dart` pisze builder `freezed`, a `scena.g.dart` — `json_serializable`. `freezed` deklaruje w swoim `build.yaml` `runs_before: ["json_serializable|json_serializable"]`, więc kolejność faz jest właściwa bez twojej konfiguracji (fazy omawia [1.1](01-jak-dziala-build-runner.md)).

Nazwy po `=` (`Prostokat`, `Kolo`, `Sciezka`) są publiczne — to prawdziwe podklasy `Ksztalt`, po których dopasujesz wzorce. Dyspozycja po kluczu `typ` z wygenerowanego `scena.freezed.dart` (formatowanie oryginalne):

```dart
// lib/scena.freezed.dart — WYGENEROWANY, fragment
Ksztalt _$KsztaltFromJson(
  Map<String, dynamic> json
) {
        switch (json['typ']) {
                  case 'prostokat':
          return Prostokat.fromJson(
            json
          );
                case 'kolo':
          return Kolo.fromJson(
            json
          );
                case 'linia':
          return Sciezka.fromJson(
            json
          );
        
          default:
            throw CheckedFromJsonException(
  json,
  'typ',
  'Ksztalt',
  'Invalid union type "${json['typ']}"!'
```

Oraz równość dla `_Scena` — lista porównywana głęboko, a sama lista opakowana w niemodyfikowalny widok:

```dart
// lib/scena.freezed.dart — WYGENEROWANY, fragmenty klasy _Scena
  const _Scena({required this.tytul, required this.zaznaczony,  List<Ksztalt> ksztalty = const []}): _ksztalty = ksztalty;
 final  List<Ksztalt> _ksztalty;
  if (_ksztalty is EqualUnmodifiableListView) return _ksztalty;
  return EqualUnmodifiableListView(_ksztalty);
bool operator ==(Object other) {
    return identical(this, other) || (other.runtimeType == runtimeType&&other is _Scena&&(identical(other.tytul, tytul) || other.tytul == tytul)&&(identical(other.zaznaczony, zaznaczony) || other.zaznaczony == zaznaczony)&&const DeepCollectionEquality().equals(other.ksztalty, _ksztalty));
int get hashCode {
    return Object.hash(runtimeType,tytul,zaznaczony,const DeepCollectionEquality().hash(_ksztalty));
```

Użycie:

```dart
// bin/scena.dart
import 'dart:convert';

import 'package:m12/scena.dart';

double pole(Ksztalt k) => switch (k) {
  Prostokat(:final szer, :final wys) => szer * wys,
  Kolo(:final r) => 3.14159 * r * r,
  Sciezka() => 0,
};

void main() {
  final s = Scena(
    tytul: 'Szkic',
    zaznaczony: const Ksztalt.kolo(srodek: Punkt(10, 10), r: 5),
    ksztalty: [
      const Ksztalt.prostokat(rog: Punkt(0, 0), szer: 4, wys: 3),
      const Ksztalt.sciezka(punkty: [Punkt(0, 0), Punkt(1, 1)]),
    ],
  );

  // Równość wartościowa, także dla list.
  final kopia = Scena.fromJson(
    jsonDecode(jsonEncode(s.toJson())) as Map<String, dynamic>,
  );
  print(kopia == s);
  print(identical(kopia, s));

  // Głęboki copyWith: przesuwamy środek koła bez ręcznego składania obiektów.
  final kolo = s.zaznaczony as Kolo;
  final przesuniete = kolo.copyWith.srodek(x: 20);
  print(przesuniete);
  final s2 = s.copyWith(zaznaczony: przesuniete);
  print(s2 == s);

  print(jsonEncode(s.toJson()));
  print(s.ksztalty.map(pole).toList());

  try {
    s.ksztalty.add(const Ksztalt.kolo(srodek: Punkt(0, 0), r: 1));
  } on UnsupportedError catch (e) {
    print('UnsupportedError: ${e.message}');
  }

  try {
    Ksztalt.fromJson({'typ': 'trojkat'});
  } on Exception catch (e) {
    print(e);
  }
}
// Oczekiwane wyjście:
// true
// false
// Ksztalt.kolo(srodek: Punkt(x: 20.0, y: 10.0), r: 5.0)
// false
// {"tytul":"Szkic","zaznaczony":{"srodek":{"x":10.0,"y":10.0},"r":5.0,"typ":"kolo"},"ksztalty":[{"rog":{"x":0.0,"y":0.0},"szer":4.0,"wys":3.0,"typ":"prostokat"},{"punkty":[{"x":0.0,"y":0.0},{"x":1.0,"y":1.0}],"typ":"linia"}]}
// [12.0, 0.0]
// UnsupportedError: Cannot add to an unmodifiable list
// CheckedFromJsonException
// Could not create `Ksztalt`.
// There is a problem with "typ".
// Invalid union type "trojkat"!
```

Co tu się dzieje:

- **`kopia == s`** po pełnej podróży przez JSON — bo `==` porównuje pola, a listy przez `DeepCollectionEquality`. To jest dokładnie to, czego potrzebujesz do wykrywania „czy dokument się zmienił” (np. czy zapisać, czy przerysować).
- **`kolo.copyWith.srodek(x: 20)`** — głęboki `copyWith`: zmienia jedno pole zagnieżdżonego obiektu i zwraca nowy obiekt **zewnętrzny**. Działa dla pól, których typ też jest klasą `freezed`.
- **Lista jest niemodyfikowalna** — `freezed` opakowuje ją w `EqualUnmodifiableListView`. Opcja `makeCollectionsUnmodifiable: false` to wyłącza.

> **W aplikacji graficznej:** niezmienne drzewo sceny z tanią równością i `copyWith` to fundament historii cofania (*undo*): każdy krok to nowy obiekt `Scena`, a niezmienione poddrzewa są **współdzielone** między wersjami (kopiuje się tylko ścieżka od korzenia do zmienionego węzła). Pamiętaj jednak, że `==` z `DeepCollectionEquality` jest O(n) — dla dużej sceny porównuj najpierw `identical`, który wygenerowany kod i tak sprawdza w pierwszej kolejności.

### Opcje `@Freezed`

`@freezed` to `const Freezed()`. Pełna adnotacja ma m.in. pola (sprawdzone w `freezed_annotation` 3.1.0): `unionKey`, `unionValueCase` (np. `FreezedUnionCase.snake`), `fallbackUnion` (konstruktor użyty dla nieznanego `typ`), `makeCollectionsUnmodifiable`, `copyWith`, `equal`, `toStringOverride`, `fromJson`, `toJson`, `genericArgumentFactories`, `map`, `when`. Te same opcje (w `snake_case`) można ustawić globalnie w `build.yaml` pod kluczem `freezed`, tak jak opcje `json_serializable`.

---

## 5. Koszt: ile kodu generuje się naprawdę

Pliki z sekcji 4 i 1 po zbudowaniu:

```console
$ wc -l lib/*.dart
      21 lib/kolor.dart
      39 lib/scena.dart
    1039 lib/scena.freezed.dart
      69 lib/scena.g.dart
      47 lib/warstwa.dart
      73 lib/warstwa.g.dart
    1288 total
```

39 linii modelu sceny dało ponad tysiąc linii `freezed`. Większość to rozszerzenia `XPatterns` (`map`, `maybeMap`, `when`, `whenOrNull`… — „legacy” wobec wzorców Darta) i klasy `copyWith` dla każdego konstruktora. Kod ten jest kompilowany, analizowany i indeksowany przez IDE przy każdym otwarciu projektu.

Konstruktory główne z `freezed` 4 tną to drastycznie. Ta sama klasa pędzla w dwóch stylach:

```dart
// lib/p.dart — styl factory (klasyczny)
import 'package:freezed_annotation/freezed_annotation.dart';

part 'p.freezed.dart';

@freezed
abstract class Pedzel with _$Pedzel {
  const factory Pedzel({required double rozmiar, @Default(0.5) double twardosc}) = _Pedzel;
}
```

```dart
// lib/p.dart — styl konstruktora głównego (Dart 3.13+, freezed 4)
import 'package:freezed_annotation/freezed_annotation.dart';

part 'p.freezed.dart';

@freezed
class Pedzel({required final double rozmiar, final double twardosc = 0.5})
    with _$Pedzel;
```

```dart
// lib/main.dart — działa z obiema wersjami
import 'p.dart';

void main() {
  final p = Pedzel(rozmiar: 12);
  print(p);
  print(p.copyWith(twardosc: 1) == Pedzel(rozmiar: 12, twardosc: 1));
}
// Oczekiwane wyjście:
// Pedzel(rozmiar: 12.0, twardosc: 0.5)
// true
```

| Styl | `p.freezed.dart` |
|------|------------------|
| `abstract class` + `factory` | 282 linie |
| konstruktor główny | 83 linie |

W stylu konstruktora głównego nie ma klasy `_Pedzel` ani rozszerzenia `PedzelPatterns` — pola deklaruje sam Dart, a `freezed` dopisuje tylko `==`, `hashCode`, `toString` i `copyWith`. Do unii (`sealed` z wieloma konstruktorami `factory`) nadal potrzebny jest styl klasyczny.

Czas: pierwszy pełny build tego pakietu (po `rm -rf .dart_tool/build`, z kompilacją builderów AOT) trwał u mnie ponad minutę, kolejny bez zmian — około 2 sekund łącznie z uruchomieniem `dart run`. Przy dziesiątkach modeli koszt pierwszego buildu rośnie wolno, ale koszt **zmiany** jednego pliku pozostaje niski — o ile modele nie importują się nawzajem w długich łańcuchach (szczegóły w [3.2](../03-testy-i-debugowanie/02-debugowanie-wydajnosc.md)).

> **Pułapka:** `freezed` 4 domyślnie nie formatuje wyjścia (opcja `format: false` w jego `build.yaml`, w pliku pojawia się `// dart format off`). Jeśli w CI uruchamiasz `dart format --set-exit-if-changed .`, wygenerowane pliki przejdą, bo formatter respektuje ten znacznik. Nie „poprawiaj” ich ręcznie — `build_runner` 2.16+ i tak przywróci wygenerowaną treść przy następnym buildzie.

## Ściągawka

| Potrzeba | Narzędzie | Na co uważać |
|----------|-----------|--------------|
| własny format pola (kolor `#RRGGBBAA`) | `JsonConverter<T, J>` na klasie lub polu | konwerter działa też na elementach list |
| `snake_case` w JSON-ie | `fieldRename: FieldRename.snake` | albo globalnie `field_rename: snake` w `build.yaml` |
| czytelny błąd danych | `checked: true` | wyjątek `CheckedFromJsonException` z kluczem |
| klasa generyczna `Strona<T>` | `genericArgumentFactories: true` | `fromJson`/`toJson` dostają dodatkowe funkcje |
| zagnieżdżone obiekty w `toJson()` | `explicit_to_json: true` | domyślnie mapa zawiera **obiekty**, nie mapy |
| hierarchia `sealed` | `freezed` z `unionKey` albo ręczny `switch` | `json_serializable` generuje `Baza()` — błąd kompilacji |
| niezmienne modele z `copyWith`, `==` | `freezed` 4 | klasa musi być `abstract`/`sealed` albo mieć konstruktor główny |
| rozmiar wygenerowanego kodu | konstruktor główny zamiast `factory` | ~80 zamiast ~280 linii na prostą klasę |

---

## Podsumowanie

1. `JsonConverter` z konstruktorem `const` mapuje własne typy (także typy rozszerzające) na format JSON; na klasie działa dla wszystkich pól danego typu, również w listach.
2. `checked: true` daje `CheckedFromJsonException` z nazwą klucza; `unknownEnumValue` chroni przed plikami z nowszej wersji programu; `genericArgumentFactories` wymaga podania funkcji dla `T`.
3. Bez `explicit_to_json` metoda `toJson()` zwraca mapę z **obiektami** w środku — `jsonEncode` to ukrywa, ale kod operujący na mapie się zdziwi.
4. `json_serializable` nie obsługuje klas `sealed`: generuje konstruktor bazy, co kończy się błędem kompilacji. Użyj ręcznego `switch` po dyskryminatorze albo unii `freezed`.
5. `freezed` 3+/4 wymaga `abstract`/`sealed` (albo konstruktora głównego); brak `abstract` to błąd analizatora, nie generatora.
6. Unia `freezed` z `unionKey` generuje dyspozycję po kluczu i `CheckedFromJsonException` dla nieznanego typu; głęboki `copyWith` i głęboka równość list to podstawa niezmiennej historii cofania.
7. Generowany kod jest duży (39 → ~1100 linii); konstruktory główne w `freezed` 4 zmniejszają go kilkukrotnie dla prostych klas.

---

## Ćwiczenia

### Ćwiczenie 1: Co jest w mapie? (Przewidź wynik)

Pakiet z sekcji 4 (`Scena`, `Ksztalt`, `Punkt`) zbudowano **bez** pliku `build.yaml`. Co wypisze program? A co po dodaniu `build.yaml` z `explicit_to_json: true` i ponownym buildzie?

```dart
// bin/jawne.dart
import 'package:m12/scena.dart';
void main() {
  final s = Scena(tytul: 't', zaznaczony: const Ksztalt.kolo(srodek: Punkt(1, 2), r: 3));
  print(s.toJson()['zaznaczony'].runtimeType);
}
```

<details><summary>Odpowiedź</summary>

```dart
// Oczekiwane wyjście (bez build.yaml):
// Kolo
// Oczekiwane wyjście (z explicit_to_json: true):
// _Map<String, dynamic>
```

Bez opcji wygenerowane `toJson` wstawia `'zaznaczony': instance.zaznaczony` — sam obiekt. `jsonEncode` poradzi sobie, bo wywołuje `toJson()` rekurencyjnie, ale jeśli mapę wysyłasz do isolate'a, porównujesz albo zapisujesz innym enkoderem (np. MessagePack), dostaniesz obiekt zamiast mapy. Po włączeniu opcji wygenerowana linia to `'zaznaczony': instance.zaznaczony.toJson(),`.

</details>

### Ćwiczenie 2: Model, który się nie kompiluje (Znajdź błąd)

Kod skopiowany z bloga o `freezed` 2. `dart run build_runner build` kończy się sukcesem, ale projekt się nie kompiluje. Dlaczego?

```dart
// lib/p.dart
import 'package:freezed_annotation/freezed_annotation.dart';

part 'p.freezed.dart';

@freezed
class Punkt with _$Punkt {
  const factory Punkt(double x, double y) = _Punkt;
}
```

<details><summary>Odpowiedź</summary>

Od `freezed` 3 klasa z konstruktorami `factory` musi być `abstract` (albo `sealed` dla unii). Mixin `_$Punkt` deklaruje abstrakcyjne gettery `x` i `y`, a nieabstrakcyjna klasa `Punkt` ich nie implementuje:

```console
$ dart analyze
  error - lib/p.dart:6:7 - Missing concrete implementations of 'getter _$Punkt.x' and 'getter _$Punkt.y'. Try implementing the missing methods, or make the class abstract. - non_abstract_class_inherits_abstract_member
```

Poprawka: `abstract class Punkt with _$Punkt { ... }`. Generator nie zgłasza błędu, bo nie wie, czy klasa się skompiluje — dlatego w CI po `build_runner` zawsze uruchamiaj `dart analyze`.

</details>

### Ćwiczenie 3: Mniej generowanego kodu (Przepisz idiomatycznie)

Pakiet ma SDK `^3.14.0`. Przepisz model tak, żeby `freezed` wygenerował jak najmniej kodu, zachowując `copyWith`, `==` i wartość domyślną `twardosc`:

```dart
@freezed
abstract class Pedzel with _$Pedzel {
  const factory Pedzel({required double rozmiar, @Default(0.5) double twardosc}) = _Pedzel;
}
```

<details><summary>Rozwiązanie referencyjne</summary>

```dart
// lib/p.dart
import 'package:freezed_annotation/freezed_annotation.dart';

part 'p.freezed.dart';

@freezed
class Pedzel({required final double rozmiar, final double twardosc = 0.5})
    with _$Pedzel;
```

```dart
// lib/main.dart
import 'p.dart';

void main() {
  final p = Pedzel(rozmiar: 12);
  print(p);
  print(p.copyWith(twardosc: 1) == Pedzel(rozmiar: 12, twardosc: 1));
}
// Oczekiwane wyjście:
// Pedzel(rozmiar: 12.0, twardosc: 0.5)
// true
```

Plik `p.freezed.dart` zmalał z 282 do 83 linii. `@Default` zastępuje zwykła wartość domyślna parametru, a klasa nie musi być `abstract`, bo pola deklaruje konstruktor główny.

</details>

### Ćwiczenie 4: Punkty jako pary liczb (Zadanie)

Ścieżki w dokumencie mają tysiące punktów; format `{"x": .., "y": ..}` jest rozwlekły. Napisz klasę `Polilinia` (`json_serializable`, `checked: true`) z polami `List<Punkt> punkty` i `bool zamknieta = false`, gdzie `Punkt` (klasa `freezed` z sekcji 4) jest w JSON-ie zapisywany jako `[x, y]`. Niepoprawna para (np. `[1, 2, 3]`) ma kończyć się wyjątkiem z czytelnym komunikatem.

| Wejście | Wynik |
|---------|-------|
| `{"punkty": [[0, 0], [10, 0], [10, 5]], "zamknieta": true}` | 3 punkty, `toJson` → `{"punkty":[[0.0,0.0],[10.0,0.0],[10.0,5.0]],"zamknieta":true}` |
| `{"punkty": [[1, 2, 3]]}` | `CheckedFromJsonException` dla klucza `punkty` |

<details><summary>Rozwiązanie referencyjne</summary>

```dart
// lib/polilinia.dart
import 'package:json_annotation/json_annotation.dart';

import 'scena.dart';

part 'polilinia.g.dart';

class PunktJakoLista implements JsonConverter<Punkt, List<Object?>> {
  const PunktJakoLista();

  @override
  Punkt fromJson(List<Object?> json) => switch (json) {
    [num x, num y] => Punkt(x.toDouble(), y.toDouble()),
    _ => throw FormatException('Oczekiwano [x, y], jest $json'),
  };

  @override
  List<Object?> toJson(Punkt p) => [p.x, p.y];
}

@JsonSerializable(checked: true)
@PunktJakoLista()
class Polilinia {
  final List<Punkt> punkty;
  final bool zamknieta;

  Polilinia(this.punkty, {this.zamknieta = false});

  factory Polilinia.fromJson(Map<String, dynamic> json) =>
      _$PoliliniaFromJson(json);
  Map<String, dynamic> toJson() => _$PoliliniaToJson(this);
}
```

```dart
// bin/polilinia.dart
import 'dart:convert';

import 'package:json_annotation/json_annotation.dart';
import 'package:m12/polilinia.dart';

void main() {
  final p = Polilinia.fromJson(
    jsonDecode('{"punkty": [[0, 0], [10, 0], [10, 5]], "zamknieta": true}')
        as Map<String, dynamic>,
  );
  print(p.punkty);
  print(jsonEncode(p.toJson()));
  try {
    Polilinia.fromJson({'punkty': [[1, 2, 3]]});
  } on CheckedFromJsonException catch (e) {
    print('${e.key}: ${e.innerError}');
  }
}
// Oczekiwane wyjście:
// [Punkt(x: 0.0, y: 0.0), Punkt(x: 10.0, y: 0.0), Punkt(x: 10.0, y: 5.0)]
// {"punkty":[[0.0,0.0],[10.0,0.0],[10.0,5.0]],"zamknieta":true}
// punkty: FormatException: Oczekiwano [x, y], jest [1, 2, 3]
```

Wygenerowany kod stosuje konwerter do każdego elementu listy:

```dart
// lib/polilinia.g.dart — WYGENEROWANY, fragment
          (v) => (v as List<dynamic>)
              .map((e) => const PunktJakoLista().fromJson(e as List))
              .toList(),
// ...
  'punkty': instance.punkty.map(const PunktJakoLista().toJson).toList(),
```

`checked: true` łapie dowolny wyjątek z konwertera (tu `FormatException`) i opakowuje go z nazwą klucza. Typ JSON konwertera to `List<Object?>`, a nie `List<double>` — `jsonDecode` zwraca `List<dynamic>`, którego nie da się bezpiecznie rzutować na `List<double>`.

</details>

---

**Następny moduł:** [2.1 Najprostszy generator: skrypt w tool/](../02-wlasne-generatory/01-skrypt-generujacy.md)
**Poprzedni moduł:** [1.1 Jak działa build_runner](01-jak-dziala-build-runner.md)
