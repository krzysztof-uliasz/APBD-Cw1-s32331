# Wypożyczalnia sprzętu – APBD, Ćwiczenia 2

Aplikacja konsolowa w C# obsługująca uczelnianą wypożyczalnię sprzętu: rejestrowanie sprzętu, wypożyczenia, zwroty z naliczaniem kary za opóźnienie, oznaczanie sprzętu jako niedostępnego oraz krótki raport stanu wypożyczalni.

## Uruchomienie

Wymagania: .NET 10 SDK.

```
dotnet run --project ConsoleApp1
```

Można też otworzyć rozwiązanie w Riderze / Visual Studio i uruchomić projekt `ConsoleApp1`.

Program wykonuje scenariusz demonstracyjny z `Program.cs`: dodanie użytkowników i sprzętu, poprawne wypożyczenia, odrzucone operacje (sprzęt niedostępny, przekroczony limit, podwójny zwrot), zwrot w terminie, zwrot opóźniony z karą i raport końcowy. Daty w scenariuszu są stałe, dzięki czemu można pokazać przeterminowane wypożyczenie bez czekania, a wynik jest za każdym razem taki sam.

## Struktura projektu

```
ConsoleApp1/
├── Enums/              EquipmentStatus (Available, Rented, Unavailable), UserType
├── Equipment/          EquipmentItem (klasa abstrakcyjna) + Laptop, Projector, TV, Smartboard
├── Users/              Person (klasa abstrakcyjna) + Student, Employee
├── Rentals/            Rental – jedno wypożyczenie i jego cykl życia
├── Exceptions/         RentalSystemException i wyjątki dziedziczące po nim
├── Policies/           IRentalPolicy, RentalPolicy – limity wypożyczeń i kary
├── EquipmentServices/  IEquipmentService, EquipmentService – rejestr sprzętu
├── RentalServices/     IRentalService, RentalService – wypożyczenia i zwroty
└── Program.cs          tworzenie obiektów i scenariusz demonstracyjny
```

Podział odpowiada trzem warstwom:

| Warstwa | Foldery | Zależy od |
|---|---|---|
| Model domenowy | `Equipment`, `Users`, `Rentals`, `Enums`, `Exceptions` | tylko od siebie |
| Logika | `EquipmentServices`, `RentalServices`, `Policies` | modelu domenowego |
| Interfejs konsolowy | `Program.cs` | logiki i modelu |

Zależności idą w jedną stronę. Klasy domenowe nie znają serwisów, a `Console` pojawia się wyłącznie w `Program.cs`.

## Reguły biznesowe

Wszystkie reguły, które mogą się zmieniać, są w jednym pliku – `Policies/RentalPolicy.cs`:

- Student: maksymalnie 2 aktywne wypożyczenia.
- Pracownik: maksymalnie 5 aktywnych wypożyczeń.
- Kara: 5,00 PLN za każdy rozpoczęty dzień opóźnienia.

Zmiana limitu albo stawki to zmiana jednej wartości w tym pliku.

## Decyzje projektowe

**Dziedziczenie tam, gdzie wynika z domeny.** Laptop, projektor, telewizor i tablica są sprzętem: mają wspólny identyfikator, nazwę, producenta i status, a każdy typ dodaje własne pola (np. RAM laptopa, jasność projektora). To samo dotyczy `Student` (numer indeksu) i `Employee` (dział). `EquipmentItem` i `Person` są abstrakcyjne, bo nie istnieje „sprzęt w ogóle” ani „osoba w ogóle”.

**Wypożyczenie jako obiekt z cyklem życia.** `Rental` przy utworzeniu dostaje datę i liczbę dni (więc nie da się podać odwróconego zakresu dat). Data zwrotu (`ReturnedAt`) jest `null`, dopóki sprzęt nie wróci. Zwrot jest możliwy tylko przez metodę `MarkReturned`, która blokuje m.in. podwójny zwrot. `Rental` przechowuje karę, ale jej nie oblicza – to robi polityka.

**Sprzęt pilnuje swojego statusu.** `Status` ma prywatny setter, a zmiany przechodzą przez metody `MarkRented`, `MarkReturned`, `MarkUnavailable`, `MarkAvailable`. Każda sprawdza, czy przejście jest dozwolone. Na przykład wypożyczonego sprzętu nie można oznaczyć jako dostępnego, więc nie da się go wypożyczyć dwa razy.

**Jawna obsługa błędów.** Odrzucenia wynikające z reguł biznesowych (sprzęt niedostępny, przekroczony limit, nieistniejące wypożyczenie, podwójny zwrot) to wyjątki dziedziczące po `RentalSystemException`. `Program.cs` łapie tylko ten typ, więc błędy programistyczne nie są po cichu ukrywane.

**Czas jako parametr.** Metody zależne od czasu (`IsOverdue`, `ReturnEquipment`, `GetOverdueRentals`) dostają datę w parametrze zamiast czytać `DateTime.Now`. Dzięki temu scenariusz może „przesunąć czas” do przodu.

**Interfejsy tam, gdzie mają sens.** `IRentalPolicy` – reguły to najbardziej prawdopodobny element do podmiany (np. inna polityka w wakacje). `IEquipmentService` i `IRentalService` – `Program.cs` i inne klasy zależą od kontraktu, a nie od konkretnej implementacji przechowywania danych.

**Co świadomie pominąłem.** Nie ma osobnego serwisu użytkowników – użytkownicy są tworzeni w scenariuszu, a żadna operacja nie wymaga ich wyszukiwania. Usunąłem też anulowanie i sprawdzanie nakładających się terminów (pozostałości po systemie rezerwacji sal), bo wypożyczalnia ich nie potrzebuje: status `Rented` sam blokuje ponowne wypożyczenie.

## Kohezja, coupling i odpowiedzialności – gdzie to widać

**Kohezja:**
- `RentalPolicy` zawiera wyłącznie reguły wypożyczalni (limity, kary) – nie ma tam przechowywania danych ani wypisywania.
- `Rental` zna fakty o jednym wypożyczeniu (np. ile dni opóźnienia), ale nie wie, ile kosztuje dzień opóźnienia.
- Klasy użytkowników zawierają dane osoby, a nie zasady wypożyczania – limit studenta nie siedzi w klasie `Student`, tylko w polityce.

**Coupling:**
- `RentalService` dostaje `IRentalPolicy` przez konstruktor, więc nie zależy od konkretnej polityki.
- `RentalService` nie zna `EquipmentService` – operuje bezpośrednio na obiekcie sprzętu, który sam pilnuje swojego statusu. Każdy z serwisów można zmienić bez ruszania drugiego.
- Serwisy zwracają `IReadOnlyList`, więc nikt z zewnątrz nie może ominąć reguł, dopisując coś do wewnętrznej listy.
- `Program.cs` jest jedynym miejscem, które tworzy konkretne implementacje serwisów i polityki.

**Odpowiedzialności:**

| Klasa | Odpowiada za |
|---|---|
| `EquipmentItem` i podklasy | dane sprzętu i dozwolone zmiany statusu |
| `Person` i podklasy | dane użytkownika i jego typ |
| `Rental` | kto, co, kiedy, na ile; zwrot i zapisana kara |
| `RentalPolicy` | limity i sposób liczenia kary |
| `EquipmentService` | rejestr sprzętu, wyszukiwanie, oznaczanie dostępności |
| `RentalService` | koordynacja wypożyczeń i zwrotów, listy aktywnych i przeterminowanych |
| `Program.cs` | złożenie obiektów i scenariusz demonstracyjny |
