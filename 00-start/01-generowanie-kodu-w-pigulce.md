---
id: "0.1"
title: "Generowanie kodu w Dart w pigułce"
difficulty: "intermediate"
section: "00-start"
prerequisites:
  - "Biblioteki, pakiety i widoczność (part / part of, adnotacje)"
  - "Klasy zapieczętowane"
---

# 0.1 Generowanie kodu w Dart w pigułce

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Biblioteki, pakiety i widoczność](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/09-libraries/01-libraries-packages.md) (zwłaszcza „Adnotacje a refleksja” i `part`/`part of`), [Modyfikatory klas i klasy zapieczętowane](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/05-oop/05-class-modifiers.md)
- **Cele nauki:**
  1. Rozumieć, dlaczego Dart polega na generowaniu kodu tam, gdzie inne języki mają refleksję albo makra.
  2. Znać cztery drogi: kod ręczny, skrypt generujący, `build_runner` i mechanizmy języka (makra porzucone, augmentacje za flagą eksperymentu). Umieć wybrać jedną z nich.
  3. Oszacować koszt i zysk generatora oraz zdecydować, co commitować do repozytorium.
  4. Znać mapę tego tutorialu i wersje narzędzi, na których go sprawdzono.

---

## Najważniejsze w jednej tabeli

Dart nie ma refleksji w czasie wykonania w kodzie AOT. `dart:mirrors` działa tylko w JIT, a od 3.14 jest przestarzałe. Nie ma też makr: prace nad nimi porzucono na początku 2025 roku. Typowe zadania, które gdzie indziej robi refleksja albo makro, w Darcie robi się więc **przed kompilacją**: program czyta opis (adnotacje w kodzie, plik JSON, DSL) i zapisuje zwykły plik `.dart`. Kompilator widzi potem tylko normalny, statycznie typowany kod.

| Droga | Narzędzie | Kiedy | Na co uważać |
|-------|-----------|-------|--------------|
| kod ręczny | — | kilka klas, format „pod kontrolą” | rośnie liniowo z liczbą modeli, literówki w kluczach |
| opis interpretowany w runtime | lista deskryptorów, domknięcia | szybki prototyp, dane zmienne w czasie działania | brak sprawdzania typów, wolniej przy pracy na bajtach |
| skrypt generujący | `dart run tool/generate.dart` | wejście **nie jest** kodem Darta (DSL, JSON, tablice liczb) | trzeba pilnować, by wynik był aktualny (test w CI) |
| `build_runner` + builder | `build`, `source_gen`, `analyzer` | wejściem jest **kod Darta z adnotacjami** | pierwszy build kompiluje buildery (u mnie 13–50 s) |
| gotowe generatory | `json_serializable`, `freezed`, `drift` | standardowe problemy (JSON, `copyWith`, SQL) | pułapki wersji, dużo wygenerowanego kodu |
| makra (`macro class`) | — | **nie istnieją** w Dart 3.14 | flaga `--enable-experiment=macros` jest przyjmowana, ale nic nie włącza |
| augmentacje (`augment class`) | flagi `augmentations`, `enhanced-parts` | eksperymenty | nie do publikowanych pakietów, `build_runner` ich nie wymaga |

Najważniejsza zasada tego tutorialu: **generator ma zastąpić kod, który i tak napisałbyś ręcznie, i to w taki sam sposób**. Jeśli wygenerowanego pliku nie potrafisz przeczytać i zrozumieć, generator jest za sprytny.

---

## 1. Dlaczego Dart generuje kod

W Javie czy C# serializator przegląda pola obiektu w czasie działania programu (refleksja). W Rust robi to makro `#[derive]` w czasie kompilacji. Dart nie ma żadnego z tych mechanizmów w użytecznej formie:

- **Refleksja** (`dart:mirrors`) wymaga zachowania w programie pełnych metadanych, co wyklucza tree shaking. Dlatego nie ma jej w `dart compile exe`, we Flutterze ani na webie. Szczegóły i komunikat kompilatora znajdziesz w [9.1](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/09-libraries/01-libraries-packages.md) i w projekcie końcowym [4.1](../04-projekt/01-generator-dekoderow-binarnych.md).
- **Makra statyczne** (`macro class`, pakiet `json` z `@JsonCodable`) przez dwa lata były eksperymentem. Na początku 2025 roku zespół Darta zrezygnował z nich: kosztowały za dużo wydajności analizatora i kompilatora. Z projektu zostały **augmentacje** (sekcja 4).

Zostaje generowanie kodu źródłowego. Ma ono zalety, które łatwo przeoczyć:

1. Wygenerowany kod jest **zwykłym Dartem**. Można go czytać, debugować krok po kroku i profilować, a kompilator AOT optymalizuje go jak każdy inny kod.
2. Błąd w opisie (zły typ pola, brak adnotacji) wychodzi **w czasie budowania**, a nie u użytkownika.
3. Nie płacisz za metadane w binarce.

Kosztem jest dodatkowy krok budowania, dodatkowe pliki i narzędzia, które trzeba znać. Tego dotyczy ten tutorial.

> **W aplikacji graficznej:** backend obliczeniowy w Darcie zwykle ma trzy rodzaje „powtarzalnego” kodu: modele dokumentu i ich serializację (JSON, format pliku projektu), klasy węzłów AST z wizytatorami (parser formuł, shaderów, ścieżek SVG) oraz dekodery formatów binarnych (siatki, tekstury, nagłówki plików). W każdym z tych miejsc ręczny kod rośnie liniowo z liczbą typów i łatwo w nim o błąd przesunięcia o kilka bajtów. Generator robi to raz i dobrze.

---

## 2. Co zastępuje generator: opis w runtime kontra jawny kod

Zamiast generatora można zapisać opis struktury jako **dane** i interpretować go w czasie działania. To w zasadzie refleksja zrobiona ręcznie:

```dart
// Wariant „bez generatora”: opis pól jako dane interpretowane w runtime.
class Pole<T> {
  final String klucz;
  final Object? Function(T) pobierz;
  const Pole(this.klucz, this.pobierz);
}

class Punkt {
  final double x, y;
  const Punkt(this.x, this.y);
}

final opisPunktu = <Pole<Punkt>>[
  Pole('x', (p) => p.x),
  Pole('y', (p) => p.y),
];

Map<String, Object?> doJson<T>(T obiekt, List<Pole<T>> opis) => {
  for (final pole in opis) pole.klucz: pole.pobierz(obiekt),
};

// Wariant „jak z generatora”: zwykły, jawny kod.
Map<String, Object?> punktDoJson(Punkt p) => {'x': p.x, 'y': p.y};

void main() {
  const p = Punkt(1.5, -2);
  print(doJson(p, opisPunktu));
  print(punktDoJson(p));

  final sw = Stopwatch()..start();
  var n = 0;
  for (var i = 0; i < 2000000; i++) {
    n += doJson(p, opisPunktu).length;
  }
  final tOpis = sw.elapsedMilliseconds;
  sw.reset();
  for (var i = 0; i < 2000000; i++) {
    n += punktDoJson(p).length;
  }
  final tJawny = sw.elapsedMilliseconds;
  print('opis: $tOpis ms, jawny kod: $tJawny ms ($n)');
}
// Przykładowe wyjście (zależy od maszyny):
// {x: 1.5, y: -2.0}
// {x: 1.5, y: -2.0}
// opis: 246 ms, jawny kod: 275 ms (8000000)
```

Wynik po `dart compile exe` może zaskoczyć: przy budowaniu map **nie ma różnicy**, bo czas zjada alokacja mapy, a nie wywołanie domknięcia. Pod JIT (`dart run`) u mnie było 655 ms kontra 517 ms. To ważna lekcja: **generowanie kodu nie jest przede wszystkim optymalizacją wydajności**. Daje typy sprawdzane przez kompilator, czytelne błędy i kod, który da się debugować. Różnica w czasie pojawia się dopiero w gorących pętlach na danych binarnych. W projekcie końcowym [4.1](../04-projekt/01-generator-dekoderow-binarnych.md) dekoder interpretujący opis pól jest 5–12 razy wolniejszy od wygenerowanego.

> **Pułapka:** opis w runtime nie zgłosi literówki ani zduplikowanego klucza. Sprawdzisz to w ćwiczeniu 1. Generator może taki błąd wykryć i przerwać budowanie.

---

## 3. Cztery drogi i jak wybrać

### Skrypt generujący

Skrypt to zwykły program w `tool/`: czyta plik opisu, buduje tekst Darta, formatuje go `dart_style` i zapisuje. Nie potrzeba `build_runner`, analizatora ani konfiguracji. To najlepsza droga, gdy wejście **nie jest kodem Darta**: tabela opkodów, specyfikacja formatu w JSON-ie, tablice CRC, gamma czy sinusów. Omawia ją moduł [2.1](../02-wlasne-generatory/01-skrypt-generujacy.md).

### `build_runner` i buildery

`build_runner` uruchamia **buildery**, czyli klasy, które dla pliku wejściowego (asset) zapisują pliki wyjściowe. Dostają przy tym w pełni rozwiązany model elementów z `package:analyzer`: typy, adnotacje, hierarchię klas. Ta droga jest potrzebna, gdy wejściem jest kod Darta z adnotacjami, np. `@JsonSerializable()` albo `@BinaryStruct()`. Działanie `build_runner` opisuje [1.1](../01-build-runner/01-jak-dziala-build-runner.md), a pisanie własnych builderów sekcja 2.

### Gotowe generatory

Do JSON-a, niezmiennych modeli i SQL-a istnieją dojrzałe generatory. Ich podstawy znasz z [tutorialu backendowego](https://github.com/kamil-krawczyk/dart_backend_tutorial/blob/main/02-rest/02-modele-json.md) i z [drift](https://github.com/kamil-krawczyk/dart_backend_tutorial/blob/main/03-sqlite/06-drift.md). Moduł [1.2](../01-build-runner/02-gotowe-generatory.md) pokazuje zaawansowane opcje i pułapki wersji.

### Mechanizmy języka

Tu stan na Dart 3.14.2 jest prosty: **makr nie ma**. Flaga eksperymentu `macros` jest przyjmowana bez błędu (w odróżnieniu od nieistniejącej flagi), ale nie włącza żadnej składni:

```console
$ dart --enable-experiment=foobar run a.dart
Unknown experiment: foobar
$ cat macro.dart
macro class M {}
void main() {}
$ dart --enable-experiment=macros run macro.dart
macro.dart:1:1: Error: Variables must be declared using the keywords 'const', 'final', 'var' or a type name.
Try adding the name of the type of the variable or the keyword 'var'.
macro class M {}
^^^^^
macro.dart:1:1: Error: Expected ';' after this.
macro class M {}
^^^^^
```

W `dart` nie ma też wbudowanego mechanizmu generowania kodu. `dart --help` wymienia `build`, `compile`, `create`, `pub`, `run` i `test`, ale żadnej komendy do generowania. Z kolei `dart build` ma jedną podkomendę, `cli`, która buduje aplikację razem z zasobami kodu (*code assets*) z haków `hook/build.dart` (zob. [dart build w tutorialu CLI](https://github.com/kamil-krawczyk/dart_cli_tutorial/blob/main/03-uruchamianie-kompilacja/03-dart-build.md)). Haki budują biblioteki natywne dla FFI i nie generują kodu Darta. Generowanie kodu to w praktyce wciąż `dart run build_runner build`.

---

## 4. Augmentacje — co zostało z makr

Augmentacja (*augmentation*) pozwala dopisać do klasy członków w **innym** miejscu niż jej deklaracja. Generator mógłby wtedy dodawać metody wprost do klasy, zamiast tworzyć funkcje `_$XFromJson` i wymagać ręcznie napisanego „przekaźnika” `factory X.fromJson(...) => _$XFromJson(json)`. W 3.14.2 to wciąż eksperyment, który trzeba włączyć dwiema flagami:

```dart
// Plik: b.dart
part 'b.g.dart';

class Punkt {
  final double x, y;
  Punkt(this.x, this.y);
}

void main() => print(Punkt(3, 4).dlugosc);
```

```dart
// Plik: b.g.dart — w przyszłości mógłby go zapisać generator
part of 'b.dart';

import 'dart:math' as math; // własne importy w części: eksperyment enhanced-parts

augment class Punkt {
  double get dlugosc => math.sqrt(x * x + y * y);
}
```

```console
$ dart run b.dart 2>&1 | head -4
b.g.dart:4:1: Error: The part-of directive must be the only directive in a part.
Try removing the other directives, or moving them to the library for which this is a part.
import 'dart:math' as math; // własne importy w części: eksperyment enhanced-parts
^^^^^^
$ dart run b.dart 2>&1 | grep -c Error
8
$ dart run --enable-experiment=augmentations,enhanced-parts b.dart
5.0
```

`dart analyze` przyjmuje ten kod, jeśli w `analysis_options.yaml` są wpisane te same eksperymenty (`analyzer: enable-experiment: [augmentations, enhanced-parts]`). `dart compile exe` też go kompiluje, gdy dostanie te same flagi.

> **Pułapka:** pakiet, który wymaga flagi eksperymentu, nie nadaje się do publikacji. Każdy jego użytkownik musiałby przekazywać flagę do każdego narzędzia. Żaden z generatorów w tym tutorialu (ani `json_serializable`, ani `freezed`) augmentacji nie używa. Traktuj je jako kierunek rozwoju, nie jako narzędzie do produkcji.

---

## 5. Koszt i zysk, co commitować

| Koszt | Zysk |
|-------|------|
| `build_runner` w `dev_dependencies`, pierwszy build kompiluje buildery (u mnie 13–50 s, AOT) | kolejne buildy inkrementalne poniżej sekundy |
| pliki `*.g.dart` w drzewie źródeł | kod czytelny, debugowalny, sprawdzany przez kompilator |
| zależność od wersji `analyzer` (generatory często blokują się nawzajem) | błędy opisu wykrywane w czasie budowania |
| nauka API (`build`, `source_gen`, `analyzer`) | jedno źródło prawdy dla wielu powtarzalnych plików |

**Co commitować?** W ekosystemie Darta przyjęło się commitować wygenerowane pliki `*.g.dart` (i `*.freezed.dart`). Powody są praktyczne:

- `dart pub get` u użytkownika pakietu **nie uruchamia** generatorów. Pakiet opublikowany bez `*.g.dart` się nie skompiluje.
- Przegląd kodu (*code review*) pokazuje, jak zmiana adnotacji zmienia wygenerowany kod.
- Na CI nie trzeba kompilować builderów przy każdym uruchomieniu.

Warunek jest jeden: CI musi sprawdzać, że pliki są **aktualne**. `build_runner` 2.16+ ma do tego flagę `--only-check` ([1.1](../01-build-runner/01-jak-dziala-build-runner.md), [3.2](../03-testy-i-debugowanie/02-debugowanie-wydajnosc.md)). Dla skryptów robi się to testem porównującym wynik z plikiem na dysku ([2.1](../02-wlasne-generatory/01-skrypt-generujacy.md)). Nigdy nie commituj `.dart_tool/`, bo tam leży cache `build_runner` i skompilowane buildery.

Wygenerowany plik zostawia się w spokoju również w edytorze. `build_runner` od 2.16 sam przywraca zmodyfikowany ręcznie plik przy następnym buildzie.

---

## 6. Mapa tutorialu i wersje narzędzi

| Sekcja | Moduły | Co z tego masz |
|--------|--------|----------------|
| 1. `build_runner` | 1.1, 1.2 | rozumiesz buildy, `build.yaml`, gotowe generatory |
| 2. Własne generatory | 2.1–2.5 | skrypt, builder, `source_gen`, `analyzer`, `code_builder` |
| 3. Testy i debugowanie | 3.1, 3.2 | `build_test`, debugger, czasy buildów, CI |
| 4. Projekt | 4.1 | generator dekoderów binarnych z adnotacji |

Wszystkie przykłady sprawdzono na Dart SDK 3.14.2 (macOS arm64) z najnowszymi wersjami pakietów, jakie zainstalował `dart pub add` (`dart pub outdated` nie zgłaszał nowszych):

| Pakiet | Wersja | Rola |
|--------|--------|------|
| `build` | 5.0.0 | interfejsy `Builder`, `BuildStep`, `AssetId` |
| `build_runner` | 2.17.1 | uruchamia buildery |
| `build_test` | 3.5.23 | testy builderów |
| `source_gen` | 4.3.1 | `GeneratorForAnnotation`, `SharedPartBuilder` |
| `analyzer` | 14.7.0 | model elementów i typów |
| `code_builder` | 4.13.0 | budowanie kodu jako drzewa |
| `dart_style` | 3.1.14 | formatowanie wygenerowanego kodu |
| `json_serializable` / `json_annotation` | 6.15.2 / 4.12.0 | JSON |
| `freezed` / `freezed_annotation` | 4.0.3 / 3.1.0 | niezmienne modele, unie |

> **Pułapka:** API `analyzer` zmienia się szybko. W ciągu ostatnich wersji przemianowano cały model elementów („element2” wróciło do nazw bez „2”) i usunięto `isSynthetic`. Z kolei `source_gen` 4.0 usunął `TypeChecker.fromRuntime`. Przykłady z internetu sprzed 2025 roku często się nie kompilują. Szczegóły są w [2.3](../02-wlasne-generatory/03-source-gen-adnotacje.md) i [2.4](../02-wlasne-generatory/04-analyzer-elementy.md).

Równolegle powstają tutoriale o parsowaniu w Darcie i o integracji przez FFI. Generatory z tego tutorialu (klasy węzłów AST, wizytatory, dekodery binarne) są dla nich naturalnym uzupełnieniem.

---

## Podsumowanie

1. Dart nie ma refleksji w AOT ani makr, więc powtarzalny kod **generuje się przed kompilacją** do zwykłych plików `.dart`.
2. Makra porzucono. W 3.14.2 flaga `macros` niczego nie włącza, a augmentacje (`augmentations`, `enhanced-parts`) działają tylko jako eksperyment.
3. Wejście nie jest kodem Darta? Wybierz skrypt w `tool/`. Wejściem jest kod z adnotacjami? Wybierz builder dla `build_runner`.
4. Generowanie kodu daje przede wszystkim typy, wczesne błędy i czytelność. Wydajność zyskujesz głównie w gorących pętlach na danych binarnych. Mierz, zanim założysz.
5. Pliki `*.g.dart` commituj, a ich aktualność sprawdzaj w CI. `.dart_tool/` zostaw poza repozytorium.

---

## Ćwiczenia

### Ćwiczenie 1: Skopiowany deskryptor (Przewidź wynik)

```dart
class Pole<T> {
  final String klucz;
  final Object? Function(T) pobierz;
  const Pole(this.klucz, this.pobierz);
}

class Punkt {
  final double x, y;
  const Punkt(this.x, this.y);
}

final opisPunktu = <Pole<Punkt>>[
  Pole('x', (p) => p.x),
  Pole('x', (p) => p.y), // skopiowane i niedokończone
];

Map<String, Object?> doJson<T>(T obiekt, List<Pole<T>> opis) => {
  for (final pole in opis) pole.klucz: pole.pobierz(obiekt),
};

void main() {
  print(doJson(const Punkt(1, 2), opisPunktu));
  print(opisPunktu.length);
}
```

Co wypisze program? Czy coś ostrzeże przed błędem?

<details><summary>Odpowiedź</summary>

```
{x: 2.0}
2
```

Drugi wpis nadpisuje w mapie pierwszy pod tym samym kluczem `x`, więc w mapie zostaje wartość pola `y` (`2.0` — literał `2` trafił do pola typu `double`). Nic nie ostrzega: ani analizator (klucze to wartości w czasie działania), ani program. Generator czytający pola klasy nie zrobiłby tego błędu, bo klucz bierze z nazwy pola. Gdyby dwa pola dostały ten sam `@JsonKey(name:)`, mógłby przerwać build z komunikatem i pozycją w pliku. Tak robi generator w [4.1](../04-projekt/01-generator-dekoderow-binarnych.md).

</details>

### Ćwiczenie 2: Augmentacja bez flagi (Znajdź błąd)

Kolega skopiował z dokumentacji eksperymentu przykład i uruchomił go zwykłym `dart run a.dart`:

```dart
class A {
  int x = 1;
}
augment class A {
  int y = 2;
}
void main() => print('${A().x} ${A().y}');
```

```console
$ dart run a.dart
a.dart:4:1: Error: Variables must be declared using the keywords 'const', 'final', 'var' or a type name.
Try adding the name of the type of the variable or the keyword 'var'.
augment class A {
^^^^^^^
a.dart:4:1: Error: Expected ';' after this.
augment class A {
^^^^^^^
a.dart:4:15: Error: 'A' is already declared in this scope.
augment class A {
              ^
a.dart:1:7: Context: Previous declaration of 'A'.
class A {
      ^
```

Dlaczego komunikat mówi o zmiennych, a nie o augmentacji? Jak to uruchomić? Czy dodanie `--enable-experiment=macros` pomoże?

<details><summary>Odpowiedź</summary>

Bez flagi `augment` nie jest słowem kluczowym, tylko zwykłym identyfikatorem. Parser czyta `augment class` jako początek deklaracji zmiennej typu `augment` i się gubi. Augmentacje są za flagą `augmentations`:

```console
$ dart --enable-experiment=augmentations run a.dart
1 2
```

Flaga `macros` nic nie zmieni: jest przyjmowana bez błędu, ale komunikat jest identyczny jak bez flag. Makra nie istnieją w 3.14.2. Do kodu produkcyjnego i tak lepiej użyć zwykłego `part` z funkcjami albo rozszerzeniem (*extension*), jak robią to generatory w tym tutorialu.

</details>

### Ćwiczenie 3: Tablica liczona przy każdym odczycie (Przepisz idiomatycznie)

Zanim sięgniesz po generator tablic, upewnij się, że wartości liczone w runtime liczą się tylko raz:

```dart
import 'dart:math' as math;

// Tablica gamma 2.2: 256 wpisów.
List<int> get tablicaGamma => [
  for (var i = 0; i < 256; i++) (math.pow(i / 255, 1 / 2.2) * 255).round(),
];

int korygujGamma(int kanal) => tablicaGamma[kanal];

void main() {
  final sw = Stopwatch()..start();
  var suma = 0;
  for (var i = 0; i < 100000; i++) {
    suma += korygujGamma(i & 0xff);
  }
  print('suma=$suma, ${sw.elapsedMilliseconds} ms');
}
// Przykładowe wyjście (zależy od maszyny):
// suma=17503948, 374 ms
```

Przepisz tak, żeby tablica liczyła się raz i zajmowała 256 bajtów.

<details><summary>Rozwiązanie referencyjne</summary>

```dart
import 'dart:math' as math;
import 'dart:typed_data';

// Zmienna globalna `final` jest inicjalizowana leniwie, przy pierwszym użyciu — raz.
final Uint8List tablicaGamma = Uint8List.fromList([
  for (var i = 0; i < 256; i++) (math.pow(i / 255, 1 / 2.2) * 255).round(),
]);

int korygujGamma(int kanal) => tablicaGamma[kanal];

void main() {
  final sw = Stopwatch()..start();
  var suma = 0;
  for (var i = 0; i < 100000; i++) {
    suma += korygujGamma(i & 0xff);
  }
  print('suma=$suma, ${sw.elapsedMilliseconds} ms');
}
// Przykładowe wyjście (zależy od maszyny):
// suma=17503948, 2 ms
```

Getter `=>` budował nową listę przy **każdym** odczycie, czyli 100 000 razy. Leniwa zmienna globalna liczy ją raz. Taka tablica to często wystarczająca alternatywa dla generowania. Generator tablic (moduł [2.1](../02-wlasne-generatory/01-skrypt-generujacy.md)) opłaca się dopiero wtedy, gdy potrzebujesz `const`, chcesz uniknąć zależności od `dart:math` w czasie startu albo tablica pochodzi z zewnętrznej specyfikacji.

</details>

### Ćwiczenie 4: Pierwszy generator w 30 liniach (Zadanie)

Napisz skrypt `tool/generuj_tryby.dart`, który z listy nazw trybów mieszania (`normalny`, `mnozenie`, `ekran`, `nakladka`) wygeneruje plik `lib/tryb_mieszania.g.dart` z enumem `TrybMieszania`, w którym każdy tryb ma pole `kod` równe swojej pozycji. Plik ma zaczynać się od komentarza `// GENERATED CODE - DO NOT MODIFY BY HAND`.

<details><summary>Rozwiązanie referencyjne</summary>

```dart
// Plik: tool/generuj_tryby.dart
import 'dart:io';

const tryby = ['normalny', 'mnozenie', 'ekran', 'nakladka'];

String generuj(List<String> nazwy) {
  final b = StringBuffer()
    ..writeln('// GENERATED CODE - DO NOT MODIFY BY HAND')
    ..writeln('// Źródło: tool/generuj_tryby.dart')
    ..writeln()
    ..writeln('enum TrybMieszania {');
  for (final (i, n) in nazwy.indexed) {
    b.writeln('  $n($i),');
  }
  b
    ..writeln('  ;')
    ..writeln()
    ..writeln('  final int kod;')
    ..writeln('  const TrybMieszania(this.kod);')
    ..writeln('}');
  return b.toString();
}

void main() {
  File('lib/tryb_mieszania.g.dart').writeAsStringSync(generuj(tryby));
  print('zapisano ${tryby.length} trybów');
}
```

```console
$ dart run tool/generuj_tryby.dart
zapisano 4 trybów
$ dart format lib/tryb_mieszania.g.dart
Formatted lib/tryb_mieszania.g.dart
Formatted 1 file (1 changed) in 0.00 seconds.
```

Program sprawdzający:

```dart
import 'lib/tryb_mieszania.g.dart';

void main() {
  print(TrybMieszania.values.map((t) => '${t.name}=${t.kod}').join(', '));
}
// Oczekiwane wyjście:
// normalny=0, mnozenie=1, ekran=2, nakladka=3
```

Zwróć uwagę, że `dart format` zmienił plik („1 changed”), czyli wynik skryptu nie był sformatowany. Test aktualności, który porównuje wynik skryptu z plikiem na dysku, od razu by się wtedy nie zgadzał. Dlatego w module [2.1](../02-wlasne-generatory/01-skrypt-generujacy.md) generator formatuje wynik sam, przez `DartFormatter` z `package:dart_style`.

</details>

---

**Następny moduł:** [1.1 Jak działa build_runner](../01-build-runner/01-jak-dziala-build-runner.md)
