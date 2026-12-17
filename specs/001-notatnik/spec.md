# 001 — Notatnik: zapis, przegląd i eksport notatek

## Cel

Jedna osoba zapisuje krótkie notatki z opcjonalnym tytułem i tagami oraz wraca do nich później na tym samym komputerze, bez utraty danych przy wielokrotnych zapisach i z możliwością eksportu do czytelnego pliku Markdown.

## Dla kogo

Dla pojedynczego użytkownika pracującego lokalnie w języku polskim, który zapisuje kilka–kilkanaście krótkich notatek dziennie i potrzebuje szybkiego dostępu oraz prostego filtrowania po tagach lub treści.

## Co robi

1. Program pozwala dodać nową notatkę z wymaganą treścią oraz opcjonalnym tytułem i tagami, nadając jej unikalny identyfikator numeryczny i aktualny znacznik czasu.
2. Program zapisuje wszystkie notatki w jawnym pliku `notatki.json` zgodnie z decyzją 0001 (UTF-8, najnowsza notatka na górze), bez żadnego limitu ucinającego starsze wpisy.
3. Program wyświetla listę zapisanych notatek w kolejności od najnowszej oraz pokazuje pełną treść wybranej notatki w formacie blokowym (`[#ID] YYYY-MM-DD HH:MM | Tytuł`, `Tagi: ...`, treść).
4. Program pozwala filtrować listę po tagu, wyszukiwać notatki po fragmencie tekstu oraz usuwać wybraną notatkę po identyfikatorze.
5. Program pozwala wyeksportować wszystkie zapisane notatki do czytelnego pliku `notatki.md` w formacie blokowym.
6. Przy uszkodzonym pliku `notatki.json` program tworzy jego kopię zapasową `.bak` i informuje użytkownika po polsku zamiast po cichu nadpisywać dane.

## Czego nie robi

- Nie wysyła żadnych danych poza komputer użytkownika i nie wymaga połączenia z internetem.
- Nie edytuje w miejscu treści już zapisanej notatki (ewentualną ręczną poprawkę wykonuje się w edytorze tekstu).
- Nie obsługuje wielu kont, logowania ani synchronizacji między urządzeniami.
- Nie ogranicza liczby przechowywanych notatek.

## Kryteria akceptacji

K1. Kiedy dodam kolejno siedem notatek (z polskimi znakami „Zażółć gęślą jaźń”, tytułem i tagami), to w `notatki.json` znajduje się pełne siedem wpisów, a pierwszy od góry to siódma (najnowsza) notatka. Sprawdzenie: otworzyć `notatki.json`, policzyć wpisy i sprawdzić kolejność od najnowszego.

K2. Kiedy zapiszę notatkę z polskimi znakami „Żółć” i tagiem „pomysł”, to zarówno w `notatki.json`, na liście w programie, jak i w wyeksportowanym pliku `notatki.md` widać dokładnie „Żółć” i „pomysł” bez zniekształceń. Sprawdzenie: otworzyć oba pliki w edytorze oraz sprawdzić widok listy w programie.

K3. Kiedy zamknę program i uruchomię go ponownie, to lista pokazuje tyle samo notatek w tej samej kolejności, ile znajduje się w `notatki.json`. Sprawdzenie: policzyć wpisy na liście po restarcie i porównać z liczbą obiektów w `notatki.json`.

K4. Kiedy spróbuję zapisać notatkę z pustą treścią (lub samymi białymi znakami), to program odrzuca zapis, wyświetla polski komunikat błędu i nie modyfikuje `notatki.json`. Sprawdzenie: wywołać zapis z pustą treścią i sprawdzić brak zmian w `notatki.json`.

K5. Kiedy `notatki.json` nie istnieje, to program uruchamia się z pustą listą i tworzy plik dopiero przy pierwszym poprawnym zapisie notatki. Sprawdzenie: usunąć `notatki.json`, uruchomić program, sprawdzić listę, następnie dodać notatkę i sprawdzić powstanie pliku.

K6. Kiedy plik `notatki.json` zawiera niepoprawny JSON, to program nie nadpisuje go pustą listą, lecz zachowuje uszkodzony plik jako kopię zapasową `.bak` i zgłasza czytelny komunikat po polsku. Sprawdzenie: wpisać uszkodzony tekst do `notatki.json`, uruchomić odczyt/zapis i sprawdzić obecność pliku `.bak`.

K7. `dotnet build` kończy się bez błędów. Sprawdzenie: uruchomić polecenie i sprawdzić kod wyjścia 0.

## Do ustalenia

- [DO USTALENIA] Czy pierwsza wersja `notatnik-v2` ma mieć interfejs konsolowy (CLI), czy okienkowy (GUI)?
- [DO USTALENIA] W jakim katalogu mają być zapisywane `notatki.json`, kopia `.bak` i `notatki.md` (bieżący katalog roboczy, katalog aplikacji czy katalog danych użytkownika)?
- [DO USTALENIA] Czy lista notatek w uruchomionym programie ma się odświeżać wyłącznie po akcjach użytkownika w programie, czy także automatycznie po zewnętrznej edycji pliku `notatki.json` w edytorze?
- [DO USTALENIA] Co ma się stać, gdy w chwili zapisu plik `notatki.json` jest zablokowany przez inny program lub brakuje uprawnień do zapisu (czy program ma ponowić próbę, czy od razu przerwać i pokazać komunikat po polsku)?
- [DO USTALENIA] Czy wyszukiwanie po wielu tagach naraz ma wymagać spełnienia wszystkich podanych tagów (AND), czy wystarczy dowolny z nich (OR), oraz czy wyszukiwanie ma ignorować wielkość liter?
- [DO USTALENIA] Czy pusta notatka oznacza wyłącznie brak treści (przy dozwolonym braku tytułu jako „Bez tytułu”), czy oba pola muszą być niepuste?
- [DO USTALENIA] Czy usunięcie notatki po identyfikatorze ma wymagać potwierdzenia i czy eksport `notatki.md` ma nadpisywać poprzedni plik bez pytania?

## Przegląd w świeżej sesji (2026-12-17)

Przegląd wykonany przez świeżą sesję podagenta mającą dostęp wyłącznie do `konstytucja.md` oraz `specs/001-notatnik/spec.md`:

- **Pliki zaproponowane dla C# / .NET:** `Notatnik.csproj`, `Program.cs`, `Models/Notatka.cs`, `Storage/MagazynNotatek.cs`, `Services/SerwisNotatek.cs`, `Services/FormatterNotatek.cs`, `Notatnik.Tests/NotatnikTests.cs`.
- **Wykryte wycieki i braki:** brak jawnych nazw plików kodu w `spec.md`, ale pojawiły się drobne szczegóły implementacyjne („tablica obiektów”, „najwyższe ID”) oraz brakowało kryterium kompilacji (`dotnet build`) — poprawiono w niniejszej wersji.
- **Nowe pytania dodane do „Do ustalenia”:** typ interfejsu (CLI vs GUI), katalog zapisu plików, wielkość liter w wyszukiwaniu oraz potwierdzenie usunięcia i nadpisywania eksportu `notatki.md`.

