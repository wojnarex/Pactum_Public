# Pactum_Public

Opis modułu Pactum w portalu Ordo

## Czym jest Pactum

Pactum to moduł Ordo, portalu w przeglądarce dla biur projektowych sieci elektroenergetycznych. Ordo ma jedno logowanie i konto firmy, a moduły włącza się osobno dla każdej firmy. Pactum zamienia wypisy z rejestru gruntów w PDF w edytowalną tabelę, generuje z niej porozumienia z właścicielami nieruchomości i pisma przewodnie oraz prowadzi rejestr projektu. Obsługuje dwa warianty dokumentów, zależnie od operatora sieci dystrybucyjnej.

To repozytorium zawiera tylko opis modułu. Kod jest prywatny.

## Jak to działa

1. Użytkownik wybiera oddział na górnym pasku (firma z jednym oddziałem pomija ten krok) i wchodzi do projektu. Projekt prowadzi użytkownika przez kroki po kolei. Wyróżniona karta pokazuje, który krok jest następny.
2. Ustawienia startowe: imię i nazwisko, telefon i e-mail do podpisu pism. Wpisuje się je raz na osobę.
3. Dane projektu: operator sieci, rodzaj prac (budowa lub demontaż), dane Inwestora, pełnomocnictwo, temat zadania, zakres prac, miejscowość. Moduł pokazuje, ilu pól jeszcze brakuje. Kapitał zakładowy Inwestora jest pobierany z publicznego API KRS, chyba że użytkownik wpisze go ręcznie.
4. Wypisy: wskazanie plików PDF albo ZIP, do 500 MB i 1000 plików na jedno wgranie. Przeglądarka wysyła pliki wprost do magazynu plików, a serwer analizuje je w tle.
5. Analiza: serwer rozpakowuje archiwa, pomija PDF-y o identycznej treści i czyta pozostałe parserami opartymi na regułach. Dla każdego znanego układu wydruku jest osobny parser. Pactum rozpoznaje układ wydruku, a nie nazwę urzędu, więc ten sam parser może obsłużyć wypisy z różnych urzędów. Jeśli układ nie zostanie rozpoznany, Pactum zaznaczy to w kolumnie Uwagi. Wypisy zbiorcze są dzielone na jednostki rejestrowe, a osoby łączone w strony porozumień. Poprawki ręczne z poprzedniej analizy zostają zachowane.
6. Przegląd: edytowalna tabela z filtrami, stanem wiersza i ostrzeżeniami. Wiersze można pomijać i dopisywać ręcznie.
7. Generowanie: wybór formatu (PDF osobno dla każdego właściciela, Word osobno dla każdego właściciela, wszystko w jednym PDF do druku, wszystko w jednym pliku Word; nie łączy się z pismem przewodnim, wtedy komplet do druku powstaje w PDF), opcjonalnie pismo przewodnie i załączniki graficzne. Wynik to jeden ZIP z raportem `_raport.txt`.
8. Rejestr porozumień: jeden wpis na wiersz tabeli, ze statusem, telefonem, datami, ważnością wypisu i notatką. Podsumowanie pokazuje, ile porozumień jest zdobytych, a ile brakuje. Excel służy tylko do eksportu wykazu. Import wykazu jest jednorazowy i działa tylko do pustego rejestru.

```
przeglądarka -> wypisy PDF/ZIP w magazynie -> zadanie w tle: parser układu -> tabela -> szablon firmy -> .docx / PDF + raport (ZIP)
```

Zadania w tle zapisują stan i postęp w bazie, a strona sprawdza je co 3 sekundy. Zamknięcie karty nie przerywa zadania.

PDF-y powstają w LibreOffice, nie w Wordzie. Układ stron PDF może się różnić od wydruku z Worda. Pliki .docx zawsze trafiają do ZIP-a. Układ stron .docx zależy od szablonu firmy. Gdy LibreOffice jest niedostępny, powstają same pliki .docx, a raport to odnotowuje.

## Co pilnuje poprawności

- Odczyt jest oparty na regułach. W Pactum nie ma OCR ani uczenia maszynowego. Plik bez warstwy tekstowej daje wiersz do ręcznego uzupełnienia.
- Wiersz ma stan Gotowy, Uzupełnij albo Pominięty. Brak właściciela, działki lub obrębu albo wszystkie strony nieżyjące blokują dokument.
- Ostrzeżenia dotyczą: braku numeru księgi wieczystej, błędnej sumy kontrolnej PESEL, braku adresu osoby oraz problemów zgłoszonych przy odczycie pliku.
- Udziały w jednostce rejestrowej powinny sumować się do całości. Jeśli nie, wiersz dostaje ostrzeżenie.
- Po analizie moduł wskazuje pliki, których odczyt wygląda podejrzanie.
- PESEL służy do rozpoznawania osób, ale nie trafia do wygenerowanych dokumentów.
- Projekt edytuje jedna osoba naraz. Pozostali widzą go do odczytu z etykietą „Edytuje …”. Blokada wygasa po 30 minutach bez zapisu, a zapis bez ważnej blokady odrzuca baza i API.
- Dane każdej firmy są odizolowane w bazie (polityki RLS Postgresa). Pliki leżą pod osobnym prefiksem firmy. Testy izolacji działają na prawdziwym Postgresie.
- Logowanie odbywa się jednorazowym linkiem wysyłanym e-mailem, bez haseł i bez samodzielnej rejestracji. Sesja trwa 14 dni.
- Wgrane wypisy, rysunki i wygenerowane komplety to pliki tymczasowe. Nocne zadanie usuwa je po 30 dniach. Tabela i rejestr zostają, dopóki moduł jest ważny, a po jego wygaśnięciu przez 30 dni są dostępne tylko do odczytu. Potem są usuwane.
- Każdy wgrany szablon firmy przechodzi kontrolę znaczników w osobnym procesie z limitami zasobów. Archiwum .docx jest sprawdzane (bez makr, z limitem rozmiaru po rozpakowaniu), a szablon renderuje się w piaskownicy.
- Archiwa ZIP są rozpakowywane bezpiecznie: odrzucane są ścieżki bezwzględne i `..`, a liczba wpisów i rozmiar mają limity.

Ograniczenia: brak OCR dla skanów, jedno trwające zadanie danego rodzaju na projekt, zadania wymagają ważnej sesji, a o końcu zadania portal nie wysyła e-maila. Pismo przewodnie wymaga własnego szablonu firmy. Dla jednego z operatorów firma musi wgrać własne szablony dokumentów. Nowy układ wypisu wymaga nowego parsera w Pactum.

## Gdzie Pactum czyta wypisy

![Mapa powiatów, z których urzędów Pactum czyta wypisy z rejestru gruntów](mapa/mapa-powiatow.svg)

Na pomarańczowo — powiaty, z których urzędów Pactum wczytał już prawdziwe wypisy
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

Szary powiat nie znaczy, że wypis się nie wczyta. Pactum rozpoznaje **układ wydruku**,
a nie nazwę urzędu, a wiele starostw drukuje wypisy tym samym oprogramowaniem.
Jeśli układ nie zostanie rozpoznany, Pactum zaznaczy to w kolumnie Uwagi —
wtedy wystarczy dać znać autorowi, a nowy urząd trafi na tę mapę.

<sub>Granice powiatów: Państwowy Rejestr Granic,
Główny Urząd Geodezji i Kartografii, w przeliczeniu z
[ppatrzyk/polska-geojson](https://github.com/ppatrzyk/polska-geojson) (MIT).</sub>

## Technologia

Interfejs: React, TypeScript i Vite, strona statyczna w Cloudflare Pages. Serwer: Python 3.12 i FastAPI w obrazie Dockera uruchamianym w Google Cloud Run. Zadania w tle to Cloud Run Jobs z tego samego obrazu. Dane, logowanie i pliki: Supabase (Postgres z RLS, Auth, Storage). Poczta: Resend. Dokumenty: docxtpl (szablony .docx), LibreOffice w trybie bez interfejsu (PDF), pdfplumber (odczyt PDF), openpyxl (eksport do Excela), pypdf (składanie PDF).

Logika Pactum (parsery wypisów, model danych, kontrole, generator) jest osobną biblioteką. Ordo instaluje ją z prywatnego repozytorium jako zależność przypiętą do konkretnego commitu, a nie jako kopię kodu. Serwer działa bez interfejsu graficznego i bez Worda, pilnuje tego test automatyczny. Zmiana parsera wchodzi do portalu przez podniesienie przypiętego commitu i nowe wdrożenie. Zależności Pythona są przypięte z hashami, a CI sprawdza je narzędziami pip-audit i npm audit.

## Kod źródłowy

Kod źródłowy jest prywatny. Kod można omówić z autorem na prośbę, np. podczas spotkania. Do zgłoszeń służą Issues tego repozytorium. Nie dołączaj do nich wypisów ani danych osób.

Plik `wydanie.json` jest odczytywany przez wcześniejsze instalacje Pactum i nie należy go zmieniać.
