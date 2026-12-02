# Pactum_Public
Weryfikacja wersji programu Pactum

## Czym jest Pactum

Pactum to program na Windows (Python, interfejs PySide6) do przygotowywania porozumień z właścicielami nieruchomości. Wczytuje wypisy z rejestru gruntów w formacie PDF, zamienia je w edytowalną tabelę do przeglądu i generuje porozumienia oraz pisma przewodnie jako pliki .docx i PDF.

To repozytorium zawiera opis programu, mapę obsługiwanych wypisów i plik z numerem wersji. Kodu tu nie ma.

## Jak to działa

1. Ustawienia startowe i dane projektu.
2. Wskazanie folderu z wypisami albo pojedynczych plików PDF.
3. Odczyt warstwy tekstowej PDF (pdfplumber). Dla każdego znanego układu wydruku jest osobny parser oparty na regułach; plik czyta pierwszy parser, który go rozpozna.
4. Podział wypisów zbiorczych na jednostki rejestrowe i połączenie osób w strony porozumień. Małżonkowie we wspólności ustawowej pod tym samym adresem dostają jedno wspólne porozumienie.
5. Przegląd w edytowalnej tabeli, z ostrzeżeniami przy wierszach. Rejestr projektu można wyeksportować do Excela i zaimportować z powrotem.
6. Generowanie dokumentów z szablonów Worda (.docx): wbudowanych albo własnych, wskazanych przez użytkownika. Powstają pliki .docx i PDF, zbiorczy PDF do druku i opcjonalnie zbiorczy .docx. PDF-y program robi przez Worda zainstalowanego na komputerze. Bez Worda zapisuje same pliki .docx i odnotowuje to w raporcie z przebiegu (`_raport.txt`).

```
wypisy PDF -> tekst z PDF -> parser układu -> tabela do przeglądu -> szablon Worda -> .docx / PDF + raport
```

## Kontrole

- Odczyt jest oparty na regułach. W kodzie nie ma OCR ani uczenia maszynowego. Plik bez warstwy tekstowej daje wiersz oznaczony do ręcznego uzupełnienia.
- Udziały w jednostce rejestrowej muszą sumować się do całości. Jeśli nie, wiersz dostaje ostrzeżenie. Wyjątek: wypis częściowy, w którym brakuje udziałów innych władających.
- Gdy z tekstu wypadają osoby, program w jednym z układów wypisu czyta blok osób ponownie, po liniach tabeli narysowanych w PDF. Poprawka jest przyjmowana tylko wtedy, gdy liczba wpisów zgadza się z deklarowaną w wypisie.
- Wiersz ma stan Gotowy, Uzupełnij albo Pominięty. Brak właściciela, działki lub obrębu blokuje dokument. Brak numeru księgi, brak adresu, błędna suma kontrolna PESEL i flagi z odczytu są ostrzeżeniami.
- Ostrzeżenia z odczytu wskazują plik, stronę i jednostkę. Uszkodzony PDF daje wiersz z błędem odczytu i nie zatrzymuje wczytywania pozostałych plików.
- Przy nierozpoznanym układzie program podaje krótki odcisk układu (skrót z nazw etykiet, bez danych osób).
- PESEL i imiona rodziców służą do rozpoznawania osób i grupowania, ale nie trafiają do wygenerowanych dokumentów. Dziennik programu nie zapisuje danych rekordów.
- Program sam łączy się z siecią tylko po informację o nowej wersji. Pobrane aktualizacje są sprawdzane podpisem cyfrowym. Zgłoszenie nierozpoznanego wypisu program przygotowuje jako szkic wiadomości z fragmentami problematycznych wypisów (do 10 stron z pliku); użytkownik sprawdza go i wysyła sam.
- Ponad 2000 funkcji testowych (liczone statycznie w kodzie). Kontrola CI uruchamia lint i testy na Windows.

Znane ograniczenia (według dokumentacji autora): brak OCR dla skanów, brak automatycznego pobierania wypisów z portali powiatowych, brak eksportu rysunków CAD, edycja jednoosobowa. Nowy układ wypisu wymaga nowego parsera i nowego wydania.

## Gdzie Pactum czyta wypisy

![Mapa powiatów, z których urzędów Pactum czyta wypisy z rejestru gruntów](mapa/mapa-powiatow.svg)

Na pomarańczowo — powiaty, z których urzędów program wczytał już prawdziwe wypisy
z rejestru gruntów. Mapę można też [przybliżać i klikać](mapa/mapa-powiatow.geojson).

| Województwo | Urząd wydający wypis |
|---|---|
| dolnośląskie | Starosta Bolesławiecki |
| dolnośląskie | Starosta Jaworski |
| dolnośląskie | Starosta Lubiński |
| dolnośląskie | Starosta Polkowicki |
| dolnośląskie | Starosta Powiatu Wrocławskiego |
| dolnośląskie | Starosta Ząbkowicki |
| dolnośląskie | Starosta Złotoryjski |
| dolnośląskie | Prezydent Wrocławia |
| dolnośląskie | Prezydent Miasta Wałbrzycha |
| zachodniopomorskie | Starosta Koszaliński |
| zachodniopomorskie | Starosta Szczecinecki |
| zachodniopomorskie | Prezydent Miasta Szczecin |

Szary powiat nie znaczy, że wypis się nie wczyta. Program rozpoznaje **układ wydruku**,
a nie nazwę urzędu, a wiele starostw drukuje wypisy tym samym oprogramowaniem.
Jeśli wypis się nie wczyta, program pokaże w Uwagach „Nie rozpoznano układu wypisu” —
wtedy wystarczy dać znać autorowi programu, a nowy urząd trafi na tę mapę.

<sub>Stan na wersję 1.4.2 (10.10.2026). Granice powiatów: Państwowy Rejestr Granic,
Główny Urząd Geodezji i Kartografii, w przeliczeniu z
[ppatrzyk/polska-geojson](https://github.com/ppatrzyk/polska-geojson) (MIT).</sub>

## Technologia

Python 3.11+, PySide6 (interfejs), pdfplumber (odczyt PDF), docxtpl (szablony Worda), openpyxl (rejestr w Excelu), pypdf (składanie PDF), pywin32 (Word przez COM, tylko do PDF). Instalator i aktualizacje w tle: Velopack. Budowa przez PyInstaller, kontrola jakości w GitHub Actions (ruff, pytest) na Windows.

## Status

Aktualna wersja programu: 1.6.1 (26.10.2026). Plik `wydanie.json` w tym repozytorium służy starszym wersjom do sprawdzania aktualizacji i nie należy go zmieniać.

Do zgłoszeń służą formularze Issues. Nie dołączaj do nich wypisów ani danych osób.

## Kod źródłowy

Kod źródłowy jest prywatny. Przejście po programie i kodzie na żywo jest możliwe na prośbę.

## In English

Pactum is a Windows desktop application (Python, PySide6) that reads land-registry extract PDFs, turns them into an editable review table and generates agreements with property owners plus cover letters as .docx and PDF from Word templates. Extraction is rule-based, one parser per extract layout; the code contains no OCR or ML. Results are checked by share-balance and record-validation rules, and warnings point to file, page and unit. PDF output goes through the user's local Microsoft Word. The source code is private; a walkthrough is available on request. The Polish sections above describe the pipeline, checks, stack and status (version 1.6.1).
