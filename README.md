# Notatnik-v2 (Zadanie 4.2)

Repozytorium rozpoczęte przed napisaniem pierwszej linijki kodu od [konstytucja.md](./konstytucja.md) oraz pierwszej decyzji projektowej [decyzje/0001-format-pliku-notatek.md](./decyzje/0001-format-pliku-notatek.md) (pierwszy commit: `konstytucja i pierwsza decyzja`).

---

## Rozsortowanie 12 zdań do czterech miejsc

### 1. Plik reguł (`AGENTS.md`)

- *„Metoda nie może być dłuższa niż dwadzieścia linii.”* — mówi wprost, jak ma być napisany kod.
- *„Nie zmieniaj plików, o które nie było prośby.”* — określa sposób pracy agenta przy edycji repozytorium.
- **[Dwuznaczne]** *„Wszystkie pliki w UTF-8.”* — trafia do **pliku reguł**, jeśli dotyczy sposobu zapisu plików źródłowych i konfiguracyjnych w repozytorium podczas pisania kodu; zależy to od tego, czy zdanie mówi o kodzie w projekcie (wtedy plik reguł), czy o plikach danych użytkownika (wtedy konstytucja, aby polskie znaki nigdy nie zginęły niezależnie od funkcji).

### 2. Specyfikacja

- *„Kiedy tytuł notatki jest pusty, przycisk zapisu jest nieaktywny.”* — opisuje konkretne, sprawdzalne uruchomieniem zachowanie formularza danej funkcji.
- *„Notatki sortujemy od najnowszej.”* — opisuje zachowanie funkcji wyświetlania/zapisu listy notatek.
- *„Program uruchamia się w mniej niż dwie sekundy.”* — mierzalne wymaganie odbioru dla konkretnego wdrożenia.

### 3. Konstytucja (`konstytucja.md`)

- *„Program nie wymaga połączenia z internetem.”* — pozostaje prawdą dla całego programu niezależnie od dopisywanych funkcji.
- *„Program jest dla jednej osoby na jednym komputerze.”* — wyznacza stały charakter produktu, którego żadna funkcja nie może złamać.
- *„Dane nigdy nie opuszczają komputera użytkownika.”* — nienaruszalna zasada prywatności dla całego życia projektu.
- **[Dwuznaczne]** *„Komunikaty o błędach są po polsku.”* — trafia do **konstytucji**, jeśli traktujemy je jako stałą obietnicę językową produktu dla użytkownika niezależnie od funkcji; zależy to od intencji — jeśli ma jedynie instruować agenta, w jakim języku pisać stringi w kodzie (obok angielskich nazw zmiennych), wtedy jego miejscem jest **plik reguł**.

### 4. Zapis decyzji (`decyzje/*.md`)

- *„Wybraliśmy Markdown zamiast JSON, bo plik ma być czytelny w edytorze.”* — zawiera wybór, odrzuconą alternatywę i uzasadnienie.
- *„Zrezygnowaliśmy z wyszukiwania w tej wersji, bo wydłużyłoby tydzień o drugi.”* — utrwala decyzję o zakresie wraz z jej powodem, żeby nie wrócić do niej w ciemno.

---

## Zasada z szablonu konstytucji Spec Kit

- **Wybrana zasada:** `I. Library-First` (*„Every feature starts as a standalone library; Libraries must be self-contained, independently testable, documented; Clear purpose required - no organizational-only libraries”*)
- **Link do szablonu:** https://raw.githubusercontent.com/github/spec-kit/main/templates/constitution-template.md
- **Data odczytania:** `2026-12-17`
- **Dlaczego dla notatnika byłaby bez sensu:** Wydzielanie każdej drobnej funkcji prostego, lokalnego notatnika jako osobnej, samodzielnej i niezależnie dokumentowanej biblioteki wprowadziłoby zbędną architektoniczną biurokrację zamiast jednego prostego programu.

---

# Zadanie 4.3 — Specyfikacja notatnika (`specs/001-notatnik/spec.md`)

Specyfikacja powstała w dwóch commitach w [specs/001-notatnik/spec.md](./specs/001-notatnik/spec.md): pierwsza wersja z formatem z Budowy 2 (`notatki.json` + `.bak` + eksport `notatki.md`), a następnie druga wersja po przeglądzie w świeżej sesji podagenta czytającego wyłącznie `konstytucja.md` i `spec.md`.

## Pięć zdań przepisanych na kryteria akceptacji

1. **„Program obsługuje polskie znaki.”**
   - *Kryterium:* Kiedy zapiszę notatkę z tytułem „Zażółć gęślą jaźń” i tagiem „pomysł”, to zarówno w `notatki.json`, na liście w programie, jak i w `notatki.md` widać dokładnie „Zażółć gęślą jaźń” i „pomysł” bez zniekształceń.
   - *Sprawdzenie:* otworzyć oba pliki w edytorze i porównać z widokiem listy w programie.

2. **„Lista notatek jest zawsze aktualna.”**
   - *Nie da się przepisać bez decyzji:* najpierw trzeba rozstrzygnąć, czy „zawsze aktualna” dotyczy tylko zmian wykonanych w samym programie, czy także zewnętrznej edycji pliku `notatki.json` w edytorze podczas działania aplikacji (pytanie przeniesione do sekcji `Do ustalenia` w `spec.md`).
   - *Kryterium po przyjęciu zakresu w obrębie programu:* Kiedy dodam lub usunę notatkę w programie, to od razu po zakończeniu operacji lista wyświetla zaktualizowaną liczbę i kolejność wpisów bez restartu programu. *Sprawdzenie:* wykonać dodanie i usunięcie oraz policzyć elementy listy przed i po operacji.

3. **„Zapis jest bezpieczny.”**
   - *Nie da się przepisać bez decyzji:* „bezpieczny” może oznaczać kopię `.bak` przy uszkodzonym JSON-ie, zapis atomowy bez ucięcia przy przerwaniu albo zachowanie przy zablokowaniu pliku przez inny program / braku uprawnień (pytanie przeniesione do sekcji `Do ustalenia` w `spec.md`).
   - *Kryterium dla uszkodzonego pliku:* Kiedy `notatki.json` zawiera uszkodzony JSON i uruchomię odczyt lub zapis, to program nie nadpisuje go pustą listą, lecz tworzy kopię zapasową `.bak` i wyświetla polski komunikat błędu. *Sprawdzenie:* uszkodzić ręcznie `notatki.json`, uruchomić program i sprawdzić obecność pliku `.bak`.

4. **„Pusta notatka nie jest zapisywana.”**
   - *Nie da się przepisać bez decyzji:* trzeba zdecydować, czy „pusta notatka” oznacza brak samej treści (przy dozwolonym braku tytułu jako „Bez tytułu”), czy brak obu pól naraz (pytanie przeniesione do sekcji `Do ustalenia` w `spec.md`).
   - *Kryterium dla pustej treści:* Kiedy spróbuję zapisać notatkę z pustą treścią (lub samymi białymi znakami), to program odrzuca zapis, pokazuje komunikat po polsku i nie modyfikuje `notatki.json`. *Sprawdzenie:* wywołać zapis pustej treści i porównać zawartość oraz datę modyfikacji `notatki.json`.

5. **„Program działa po ponownym uruchomieniu.”**
   - *Kryterium:* Kiedy dodam trzy notatki, zamknę program i uruchomię go ponownie, to wszystkie trzy notatki nadal są widoczne na liście w kolejności od najnowszej.
   - *Sprawdzenie:* zamknąć aplikację, uruchomić ponownie i porównać listę z wpisami w `notatki.json`.

---

## Prompt z pokazu rozsortowany do czterech plików pętli

Rozsortowanie promptu `prompt.txt` z lekcji pokazowej (*Na żywo: agent buduje aplikację* — „Fiszki”) do czterech plików:

- **Konstytucja (`konstytucja.md`):**
  - `All UI text is in Polish, with correct diacritics (ą ć ę ł ń ó ś ź ż), wherever Polish spelling requires them.`
  - `No external NuGet packages unless you decide one is truly necessary. If you add one, record why in DECISIONS.md.`
  - `Do not ask questions. When something is unspecified, decide yourself and record the decision in DECISIONS.md in the project directory — one line per decision, each naming the alternative you rejected.`
- **Specyfikacja (`spec.md`):**
  - `Build a desktop flashcard application called "Fiszki" for learning vocabulary.`
  - Wszystkie wymagania funkcjonalne `1–8` (`Functional requirements`: zestawy, fiszki przód/tył, tryb powtórek ze „Sprawdź” / „Umiem” / „Nie umiem”, trwałość danych, licznik fiszek na dziś, 3 przykładowe zestawy na starcie, przycisk „Instrukcja”, polski UI).
  - Kryterium końca z sekcji `Rules`: `The task is done when dotnet build finishes with no errors and dotnet run starts the application. Verify this yourself before you finish; you may close the window afterwards.`
- **Plan (`plan.md`):**
  - `Stack — fixed, do not change it: C# on .NET 8, WPF, Windows.`
  - `Create the project in the current directory (it is already created and empty). The project name is Fiszki.`
  - `At the end, write README.md in Polish: how to run the application, and what you did not manage to do.`
- **Zadania (`tasks.md`):**
  - **Brak** — prompt nie zawierał żadnego podziału na małe zadania z osobnym warunkiem „gotowe, gdy”.

Prompt nie miał wcale pliku **zadań (`tasks.md`)**, przez co wszyscy trzej agenci budowali aplikację jednym ciągiem bez pośrednich bramek weryfikacji i musieli sami dopowiedzieć w swoich plikach `DECISIONS.md` pominięte szczegóły (format zapisu danych, algorytm powtórek dla „Nie umiem” vs „Umiem” oraz surowość porównywania odpowiedzi).

