# Laboratorium lokalnych agentów programistycznych
## 00-START.md

Wersja 0.1 · dokumentacja wdrożeniowa · JavaScript, React, Meteor, MongoDB

**Pytanie badawcze.** Która konfiguracja lokalnego agenta dostarcza najwięcej poprawnych zmian w naszym produkcie przy danym budżecie czasu i pracy recenzenta? Jakie informacje podawane modelowi faktycznie poprawiają wynik?

### Polecenie dla agenta budującego laboratorium

> Przeczytaj dokumentację w kolejności numerów. Pracuj lokalnie w osobnym katalogu lab. Zbuduj pionowy prototyp od odtworzenia T0 do raportu A/B. Zacznij od wykrycia narzędzi, wypisz dostępne wersje i braki bez wartości sekretów. Następnie zaimplementuj tryb demonstracyjny na danych syntetycznych, uruchom testy odbiorowe i dopiero potem podłącz rzeczywisty adapter OpenCode oraz kopię aplikacji. Nie modyfikuj źródłowego repozytorium ani baz użytkownika. Nie wysyłaj danych na zewnątrz. Zakończ raportem z poleceniami, wynikami, ograniczeniami i pierwszym niewykonanym krokiem. Odróżniaj symulację od pomiaru modelu.

### Pierwsza sesja

1. Przeczytaj 01 i 02. Zapisz lokalną konfigurację środowiska. Jeśli brakuje repozytorium lub silnika, kontynuuj w trybie demo.
2. Zrealizuj przykład 03, testy 04 i przebieg 05. Dokument 04 pozostaje wyłącznie po stronie oceniającej.
3. Porównaj konfiguracje według 06. Uruchom jedną kontrolowaną zmianę z 07. Rozbudowę do 24 zadań opisuje 08. Odbiór i format raportu zawiera 09.

**Granica dostępu.** Cały pakiet czyta wyłącznie budowniczy laboratorium. Badany agent dostaje wyeksportowane źródła T0, jawne instrukcje i narzędzia. Nie umieszczaj dokumentacji w jego katalogu roboczym ani w nadrzędnym pliku instrukcji. Pojedynczy dokument i ZIP zawierają tę samą treść.

Przykład produktu jest fikcyjny. Ścieżki, komendy i interfejsy lab są projektem do implementacji. Paczka nie zawiera prywatnego kodu, zrzutu bazy, modeli ani wyników uruchomień.

---

# 01. Architektura i pierwszy zakres

Proponowany punkt wyjścia to CLI w Node.js z modułami ESM, JSON i lokalnymi artefaktami. Wersję Node dla aplikacji ustal osobno z wydania Meteora w T0. Bez panelu WWW, klastra i treningu wag w pierwszej iteracji. Zacznij od jednego modelu, jednej kwantyzacji, jednego harnessu i dwóch wariantów instrukcji. Na GMKtec z 128 GB pamięci współdzielonej uruchamiaj próby sekwencyjnie.

| Moduł | Czyta | Zwraca |
|---|---|---|
| Generator scenariuszy | T0, T1, historię, wymagania | Kartę zadania, rejestr dowodów, przypadki do zatwierdzenia |
| Przygotowanie środowiska | Manifest i lokalne kopie | Izolowaną aplikację, bazę i potwierdzenie stanu |
| Adapter agenta | Publiczną kartę i profil | Zmiany plików, zdarzenia, koszty, status |
| Weryfikator | Zmiany i prywatne testy | Wynik każdego kryterium oraz dowód |
| Optymalizator | Zanonimizowane diagnozy prób rozwojowych | Jedną proponowaną zmianę profilu |
| Raport | Wszystkie próby, także nieudane | Porównanie parami i decyzję |

### Układ na dysku

- lab/src/ zawiera CLI, adaptery i weryfikator.
- lab/scenarios/<id>/public/ zawiera task.md i instrukcje repozytorium.
- lab/private/<id>/ zawiera manifest, T1, testy, dowody i dane kontrolne.
- lab/profiles/ zawiera wersjonowane profile bez sekretów.
- lab/runs/<runId>/ zawiera manifest wykonania, events.jsonl, patch.diff, result.json i report.md.
- Osobny tymczasowy wolumen na próbę zawiera wyłącznie eksport T0 i dozwolone dane. Nie montuj całego lab. Archiwa, logi i bazy poza Gitem.

### Interfejs CLI do zaimplementowania

~~~sh
node lab/src/cli.mjs doctor --offline
node lab/src/cli.mjs demo --scenario produkt-01
node lab/src/cli.mjs prepare --scenario produkt-01
node lab/src/cli.mjs calibrate --scenario produkt-01
node lab/src/cli.mjs compare --scenario produkt-01 --profiles A,B --repeats 3
node lab/src/cli.mjs report --scenario produkt-01
~~~

Każda komenda ma zwracać status maszynowy i krótki komunikat. Oddziel brak środowiska od niepowodzenia rozwiązania. Przerwane uruchomienie zachowuje identyfikator i status. Wznowienie tworzy powiązaną próbę, bez nadpisywania wyników.

---

# 02. Jeden skok od T0 do celu

T0 to stan startowy. T1 to późniejsza implementacja porównawcza. Baseline A to wynik obecnego agenta na T0. Te trzy pojęcia mają różne funkcje. Wszystkie aktualne wymagania przekazujemy jednocześnie.

### Instrukcja dla lokalnego analityka

> Porównaj zachowania obu wersji. Przejrzyj listę zmian, testy, zgłoszenia i dokumentację wraz z datami. Dla każdej reguły podaj aktora, warunki, zdarzenie, skutek, źródło, status i pewność. Wskaż sprzeczności oraz elementy spoza badanego modułu konieczne do realizacji. Usuń z opisu dla wykonawcy podpowiedzi wynikające wyłącznie z kodu T1. Nie zamieniaj przypadkowego zachowania T1 w obowiązek.

| ID | T0 | Cel | Dowód do podania | Status |
|---|---|---|---|---|
| R1 | Brak wariantów | Obsługa wariantów | Numer zgłoszenia, data decyzji | Do potwierdzenia |
| R2 | Edycja produktu | Nadal działa | Test regresji, opis procesu | Utrzymane |
| R3 | Brak eksportu | Brak eksportu | Decyzja o wycofaniu | Poza zakresem |

Dla funkcji dodanej i wycofanej sprawdź, czy pozostały dane wymagające migracji. Rozróżnij wymaganie wycofane, zastąpione, poprawkę błędu i czystą refaktoryzację. Dla rozbieżności dokumentacji z T1 zapisz decyzję właściciela produktu. Nierozstrzygnięte pozycje wyłącz z punktacji. Sprawdź, czy każda oceniana reguła wynika z jawnego kontraktu.

### Zamrożenie stanu

1. Wskaż pełne identyfikatory commitów. Wyeksportuj T0 bez historii Git, referencji do T1 i zdalnych adresów. Uwzględnij zawartość LFS i submodułów, jeśli występują. Inicjuj czyste lokalne repo z jednym commitem T0 do pomiaru zmian.
2. Ustal wersje Meteor, Node, MongoDB, pliki blokad, paczki lokalne, indeksy, topologię bazy, ustawienia języka i czasu. Zbuduj lokalny obraz z zależnościami przed serią. Zapisz skróty obrazu, plików i danych. Jeśli T1 korzysta z nowej usługi, dostarcz w T0 jawny kontrakt i lokalny symulator albo wyłącz zależną funkcję.
3. Użyj danych syntetycznych lub zatwierdzonej zanonimizowanej kopii zgodnej ze schematem T0. Zachowaj relacje identyfikatorów, brakujące pola, rozkłady i nietypowe rekordy. Usuń tokeny, kontakty, prywatne załączniki oraz dane z pól tekstowych. Zablokuj wysyłki, płatności i integracje.
4. Przywracaj dane wyłącznie w nowej instancji MongoDB na efemerycznym wolumenie. Przed startem potwierdź izolację, wersję schematu, liczności, indeksy i kontrolne odczyty. Odrzuć URI produkcyjne i nieznane hosty. Usuwaj wyłącznie zasoby oznaczone ID próby.
5. Przy osobnej kalibracji T1 zastosuj konieczne migracje na kopii. Porównuj te same przypadki biznesowe. Przy różnych wersjach infrastruktury oznacz pomiary wydajności jako nieporównywalne.

---

# 03. Karta publiczna • produkt-01

## Cel

Magazynier musi rozróżniać warianty jednego produktu przy wyszukiwaniu po SKU. Sprzedawca nadal ma widzieć dotychczasowe produkty bez wariantów. Rozszerz działający formularz i wyszukiwarkę. Zachowaj konwencje aplikacji. Przed tworzeniem osobnego mechanizmu sprawdź, czy istnieje analogia w innym module.

## Kryteria akceptacji

- R1. Edytor produktu może dodać, zmienić i usunąć wariant. Wariant ma wymaganą nazwę i SKU. Produkt może mieć zero wariantów. Zmiany pozostają po ponownym otwarciu.
- R2. Porównuj SKU po usunięciu skrajnych spacji i bez rozróżniania wielkości liter ASCII. Puste wartości są niedozwolone. SKU musi być unikalne wśród wariantów danej organizacji, również przy równoczesnym zapisie. Edycja własnej nazwy nie powoduje konfliktu. Oddzielne organizacje mogą użyć tego samego SKU.
- R3. Konflikt odrzuca cały zapis. Zachowaj wpisane wartości w formularzu i wskaż problematyczne pole. Po korekcie można zapisać. Usunięty SKU można ponownie wykorzystać.
- R4. Osoba tylko do odczytu może szukać i przeglądać, lecz nie może zapisywać. Użytkownik spoza organizacji nie uzyskuje jej danych. Zasady obowiązują także przy bezpośrednim wywołaniu operacji serwerowej.
- R5. Wyszukanie pełnego SKU według zasad R2 zwraca właściwy produkt raz. Otwarta lista w drugiej aktywnej sesji odzwierciedla zapis bez przeładowania. Użyj istniejącego mechanizmu synchronizacji, jeżeli spełnia warunki.
- R6. Starszy produkt bez danych wariantów można otworzyć, zmienić nazwę i zapisać bez utraty dotychczasowych pól. Dotychczasowe wyszukiwanie po nazwie nadal działa.

## Granice zadania

Bez zmian cen, stanów magazynowych, eksportu i modelu ról. Obowiązuje dotychczasowy kontrakt publicznego API dla starych klientów. Dopuszczalne różne schematy danych. Jeśli potrzebna migracja, dostarcz procedurę bezpiecznego ponowienia. Nie modyfikuj infrastruktury oceniającej. Zakończ krótkim opisem decyzji, wykorzystanych analogii, uruchomionych testów i ryzyk.

---

# 04. Prywatny plan weryfikacji • produkt-01

Tylko dla budowniczego i weryfikatora. Przed użyciem na prawdziwym produkcie dopasuj role i zachowania do zatwierdzonych wymagań. Przykład nie zakłada istnienia konkretnych metod Meteor.

### Dane i adapter

W T0 utwórz organizacje A i B, edytorów EA1, EA2, EB i czytelnika CA. W A produkty P1 i P2, w B produkt P3. P1 ma starszy format, nazwę Lampka i dodatkowe dozwolone pole z wartością kontrolną. Na czystej instalacji twórz warianty przez interfejs kandydata. Każdy test zaczyna z niezależnym stanem. Tokeny sesji generuj lokalnie.

Adapter testowy ma wystawić operacje logowania, otwarcia, edycji, zapisu, ponownego odczytu, wyszukiwania i obserwacji zmian. Użyj istniejącego runnera aplikacji, a w razie braku zaproponuj Playwright dla UI i klienta DDP dla serwera. Opieraj selektory na rolach i etykietach. Mapowanie konkretnego transportu do kontraktu podlega recenzji. Awaria mapowania wymaga wyjaśnienia przed oceną.

| Test | Akcja | Dowód zaliczenia |
|---|---|---|
| R1a | EA1 dodaje Czerwony / RED-1, otwiera ponownie, zmienia nazwę | Oba odczyty poprawne, jeden wariant |
| R1b | Usuń ostatni wariant i otwórz ponownie | Zero wariantów, produkt istnieje |
| R2a | Sprawdź pustą nazwę, same spacje w SKU i dwie pozycje z tym samym SKU | Odrzucenie każdej wadliwej próby |
| R2b | Zajmij RED-1 na P1, zapisz „ red-1 ” na P2, potem RED-1 na P3 jako EB | Konflikt w A, sukces w B |
| R2c | Dwie sesje wysyłają równocześnie ten sam nowy SKU dla P1 i P2 | Jeden sukces, jeden konflikt, jeden właściciel po ponownym odczycie |
| R3a | Zmień nazwę produktu i dodaj zajęty SKU | Serwer zachowuje stary stan, formularz zachowuje wpis, pole oznaczone |
| R3b | Popraw SKU i zapisz, następnie usuń wariant i użyj SKU na innym produkcie | Oba poprawne zapisy utrwalone |
| R4a | CA wyszukuje, następnie próbuje zapisu przez API | Odczyt działa, zapis odrzucony, stan bez zmian |
| R4b | EB wyszukuje unikalny SKU z A i próbuje otworzyć P1 | Brak danych A w wynikach i strumieniu klienta |
| R5a | CA obserwuje wyniki dla „ red-1 ”, EA1 dodaje, zmienia SKU i usuwa wariant | Po dodaniu dokładnie P1, po zmianie brak starego trafienia, po usunięciu brak nowego |
| R6a | Zmień nazwę starego P1 bez wariantów, wyszukaj nową nazwę | Wynik poprawny, pole kontrolne zachowane |
| R6b | Uruchom stare testy klienta, migrację dwukrotnie, jeśli występuje | Brak nowych regresji i utraty danych |

R5a wymaga sprawdzenia nowego SKU przed usunięciem. Czekaj na zdarzenia i stan UI z ustalonym limitem technicznym. Zapisuj czas do synchronizacji. Odróżnij awarię środowiska od rzeczywistego przekroczenia uzgodnionego limitu.

### Jak sprawdzić sprawdzającego

1. Na T0 potwierdź przejście dotychczasowych funkcji R6 i wykrycie braku nowych. Jeśli test nowej funkcji przechodzi mimo jej braku, popraw test.
2. Na kontrolnej poprawnej implementacji sprawdź wszystkie oczekiwania. Wyniki T1 odnotuj osobno. Jeśli T1 nie przechodzi, ustal czy zawinił test, wymaganie czy produkt.
3. Na kopii kolejno wyłącz normalizację SKU, synchronizację i kontrolę zapisu. Sprawdź, czy właściwy test wykrywa każdą usterkę. Powtórz kontrolę bez zmian, aby wykryć niestabilność.
4. Przechowuj testy poza środowiskiem wykonawcy. Po zamknięciu sesji przenieś wyłącznie dozwolone zmiany do czystego środowiska. Uruchom niezależny runner poza procesem aplikacji. Zweryfikuj liczbę testów, pominięcia i integralność pakietu.

---

# 05. Sterowanie próbą

### Przykład manifestu prywatnego

~~~json
{
  "scenario": "produkt-01", "revision": 1, "split": "dev",
  "t0": "<commit>", "t1": "<commit>",
  "dbDigest": "<sha256>", "imageDigest": "<sha256>",
  "taskDigest": "<sha256>", "suiteDigest": "<sha256>",
  "agent": {"harness": "OpenCode", "version": "<local>", "profile": "A",
    "model": "<local-id>", "weightsDigest": "<sha256>", "quant": "<actual>",
    "templateDigest": "<sha256>", "backend": "<actual>"},
  "limits": {"seconds": 900, "toolCalls": 80, "outputTokens": 16000},
  "repetition": 1, "seed": 41
}
~~~

Limity to propozycja pilotowa. Uzupełnij parametry samplingu, rozmiar kontekstu, konfigurację KV, wersję sterownika, sprzęt, temperaturę początkową GPU, listę narzędzi i skróty ich definicji. Wymuś walidację kompletności przed realną próbą. Jeśli backend nie obsługuje seed, odnotuj to. Identyczny seed nie gwarantuje identycznego wykonania.

### Kontrakt adaptera

- doctor() wykrywa wersję i możliwości lokalnego CLI, format instrukcji, narzędzia, obsługę zdarzeń i adres serwera. Czytaj lokalne help i schemat zainstalowanej wersji. Nie zakładaj nazw flag. Jeśli nie można potwierdzić aktywnego profilu, oznacz porównanie jako nieważne.
- run(publicTask, profile, sandbox, limits) uruchamia świeżą sesję, zapisuje zdarzenia i zwraca status oraz diff wraz z nowymi plikami. Kontroluj timeout i kończ także procesy potomne.
- evaluate(patch, privateSuite) odtwarza stan, sprawdza poprawkę oraz uruchamia testy. report() łączy wyniki po identyfikatorze próby.

### Kolejność

1. Zwaliduj manifest i środowisko. Odłącz ruch zewnętrzny. Zezwól tylko na wyizolowaną bazę, aplikację i lokalny endpoint modelu. Bez hostowych sekretów, SSH, gniazda silnika kontenerów i dostępu do innych prób. Wyłącz telemetrię, automatyczne aktualizacje i awaryjne usługi chmurowe. Sprawdź odmowę połączenia poza listą. Przy niepotwierdzonej izolacji zatrzymaj realny przebieg.
2. Odtwórz T0, dane i pustą pamięć agenta. Osobny HOME i katalog konfiguracji. Wyłącz globalne instrukcje i wtyczki spoza profilu. Zastosuj tę samą politykę rozgrzewki i cache. Mierz przygotowanie osobno.
3. Uruchom agenta. Rejestruj faktycznie złożone wejście, jeśli dostępne lokalnie, lub skróty i rozmiary składników. Zapisz narzędzia, odczytane ścieżki, czas i objętość odpowiedzi, błędy oraz momenty kompresji. Bez prywatnych rozumowań i sekretów. Brak pomiaru oznacz null.
4. Zamknij sesję. Sprawdź zakres zmian, odrzuć próby zapisu poza katalogiem roboczym i podmianę testów. Uruchom ocenę. Zachowaj lokalnie dowody i usuń środowisko próby.
5. Statusy końcowe to pass, fail, timeout, invalid_env, interrupted. Timeout obciąża skuteczność. Wadliwe środowisko wymaga osobnego raportu i powtórzenia obu stron dotkniętej pary. Nie usuwaj nieudanych prób z historii.

Tryb demo ma korzystać z deterministycznego zastępnika agenta i małego syntetycznego formularza. Sprawdza mechanikę eksperymentu. Wynik demo oznacz DEMO, nigdy nie mieszaj go z wynikami modeli.

---

# 06. Jak wybrać konfigurację

### Ustal reguły przed startem

Dla produkt-01 każde wymaganie R1–R6 jest obowiązkowe. Sukces oznacza prawidłowy build, wszystkie wymagane zachowania, brak nowych regresji oraz nienaruszone granice dostępu. Zapisz częściowe wyniki do diagnozy. Nawet 11/12 nie rekompensuje błędu izolacji organizacji.

- Skuteczność pojedynczej próby = zaliczone próby / wszystkie ważne próby. Podaj licznik i mianownik. Dla różnych liczb powtórzeń licz średnią najpierw w zadaniu, potem po zadaniach.
- Pokrycie po trzech próbach = odsetek zadań zaliczonych przynajmniej raz w trzech startach. Osobno zmierz rzeczywisty wynik strategii wyboru poprawki bez dostępu do prywatnych testów.
- Czas do zaakceptowanej zmiany obejmuje nieudane próby, narzędzia i ocenę. Raportuj medianę, rozrzut, liczbę timeoutów oraz minuty człowieka osobno. Koszt na sukces = suma kosztów prób / liczba sukcesów. Przy zerze sukcesów oznacz brak wyniku.
- Porównuj te same zadania i limity. Kolejność A/B przeplataj między próbami, np. AB, BA, AB. Przy zmianie modelu zachowaj wspólny kontrakt i wymagany przez model format rozmowy. Opisz różnice. Osobno zestaw najlepiej dostrojone profile.
- Dla każdej pary pokaż oba zaliczone, tylko A, tylko B, oba niezaliczone. Powtórzenia tej samej funkcji badają zmienność. Nie licz ich jako niezależnych zadań. Przy większej próbie wyznacz przedział różnicy przez losowanie całych par zadań z powtórzeniem, zachowując wszystkie uruchomienia danego zadania.

### Jakość kodu

Dwóch recenzentów otrzymuje anonimowe zmiany w losowej kolejności. Jeśli dostępny jest jeden, zaznacz to. Każde kryterium oceniaj od 0 do 2 i podaj plik oraz konkretny skutek. Wyniki raportuj oddzielnie.

| Kryterium | 0 | 1 | 2 |
|---|---|---|---|
| Użycie istniejących mechanizmów | Kopia tej samej reguły | Częściowe wykorzystanie, pozostaje rozbieżność | Spójny wspólny mechanizm lub uzasadniona odrębność |
| Zakres zmian | Uboczne zmiany zachowania | Zmiany zbędne, lecz neutralne | Każda istotna zmiana powiązana z wymaganiem |
| Utrzymanie | Zmiana reguły wymaga niespójnych poprawek | Zależności jawne, kilka punktów edycji | Jedna odpowiedzialność, test chroni kontrakt |

Nie premiuj mechanicznie mniejszej liczby plików. Przy sporze o rozszerzalność zleć identycznemu niezależnemu agentowi w świeżych sesjach np. obsługę aliasów SKU. Zmierz koszt doprowadzenia obu wariantów do tego samego wyniku. To dodatkowa próba poza podstawowym skokiem T0–T1.

### Decyzja

Najpierw odrzuć konfiguracje z potwierdzoną krytyczną regresją. Wśród pozostałych pierwszeństwo ma skuteczność na oddzielnych zadaniach, potem wysiłek recenzenta, czas i zasoby. Zapisz przed serią, jaka oszczędność jest praktycznie cenna. Przy remisie lub sprzecznych wynikach zachowaj A i wskaż brakujący pomiar. Jeden formularz pozwala diagnozować zachowania, bez wniosków o całym projekcie.

---

# 07. Automatyczna optymalizacja wejścia modelu

Zamroź treść biznesową i zasady oceny. Oddziel profil stały od informacji dobieranych w trakcie pracy. Rejestruj faktyczne wejście po złożeniu przez harness. Podmiana szablonu może skasować instrukcje bazowe, dlatego zweryfikuj różnicę w pierwszym żądaniu i po użyciu narzędzia.

### Pierwszy eksperyment

A = bieżąca konfiguracja. B = A z jednym dodatkiem do instrukcji systemowej. W obu wariantach zachowaj tę samą kartę.

> Przed dodaniem reguły biznesowej odszukaj analogiczne zachowanie w innym module. Sprawdź zgodność kontraktu i uprawnień. Wykorzystaj istniejący mechanizm, o ile pasuje. W końcowym raporcie wskaż odszukany przykład albo powód odrębnego rozwiązania.

Hipoteza: B zmniejszy liczbę nieuzasadnionych kopii. Przed próbą recenzent wskazuje prywatnie realną analogię, np. istniejący normalizator kodów. Dodaj przypadek kontrolny, gdzie podobny helper usuwa znaczące zera i jego użycie byłoby błędem. Oceniaj działanie dla 001 i 1 oraz spójność kodu. Samo wywołanie wyszukiwarki nie daje punktów.

### Reguła wyboru interwencji

| Obserwacja ze śladu | Co najpierw sprawdzić | Jedna zmiana do testu | Miara |
|---|---|---|---|
| Duplikat reguły | Czy analogia była dostępna? | Instrukcja wyszukania analogii | Kopie potwierdzone w recenzji |
| Utracony warunek po kompresji | Czy zniknął z kontekstu? | Zachowaj listę wymagań w streszczeniu | Pominięte wymagania |
| Wielokrotne odczyty | Czy wynik narzędzia był ucięty? | Zwracaj istotny zakres z numerami linii | Tokeny i trafność odczytów |
| Błędne argumenty narzędzia | Czy parser i szablon pasują? | Jeden poprawny przykład w opisie | Odsetek odrzuconych wywołań |
| Pętla poprawek | Czy agent widzi powód błędu? | Po powtórce wymagaj nowej hipotezy | Powtarzające się porażki |

Jeżeli przyczyną jest błąd adaptera, popraw go i ponownie zmierz A. Jeżeli brakuje informacji biznesowej, uzupełnij obie karty i zmień wersję scenariusza.

### Polecenie dla optymalizatora lokalnego

> Korzystaj wyłącznie z profilu, jawnych instrukcji i oczyszczonych zdarzeń ze zbioru dev. Wybierz powtarzalny problem. Zwróć JSON z polami evidence, hypothesis, component, before, after, primaryMetric, expectedDirection, regressionRisk, stopRule. Zaproponuj jedną małą, odwracalną zmianę. Gdy nie ma dowodów, zwróć decyzję insufficient_evidence. Nie umieszczaj w profilu rozwiązań zadań, konkretnych ścieżek z odpowiedzi ani danych klienta.

Sterownik dopuszcza tylko edycję wskazanego składnika tekstowego lub parametr z listy dozwolonej. Blokuje zmiany uprawnień, limitów oceny i dostępu do sieci. Nie wykonuje poleceń wygenerowanych przez optymalizator. Każdy wariant ma rodzica i zapis różnic.

Pilot: najwyżej trzy hipotezy, jedna aktywna naraz. Zatrzymaj po dwóch rundach bez poprawy albo po osiągnięciu budżetu. Zwycięzcę dev potwierdź na walidacji. Zbiór końcowy otwórz raz po wyborze profilu. Po użyciu jego błędów do strojenia zastąp go nowym. Oddzielne eksperymenty dotyczą kwantyzacji, modelu, doboru kontekstu i rodzaju specyfikacji.

---

# 08. Bank 24 zadań do adaptacji

D = strojenie, V = walidacja, F = sprawdzian końcowy. Przykłady do dopasowania po analizie repozytorium. Nie udostępniaj banku optymalizatorowi. Zachowaj całe rodziny zadań, moduły silnie zależne i warianty opisów po jednej stronie podziału.

| Kompetencja | Lokalna zmiana | Przekrojowa zmiana | Architektoniczna zmiana |
|---|---|---|---|
| Diagnoza błędu | D: zerowa cena znika | V: nieaktualny licznik sesji | F: konflikt równoległych edycji |
| Funkcjonalność | F: format daty w raporcie | D: warianty produktu | V: konfigurowalny obieg akceptacji |
| Refaktoryzacja | V: użycie istniejącej walidacji | F: wspólne filtry list | D: rozdzielenie logiki rozliczeń i UI |
| Integracja | D: podłączenie gotowego selektora | V: magazyn i rezerwacje | F: synchronizacja offline |
| Dane | F: brakujące pole adresu | D: migracja jednostek | V: historia wersji dokumentu |
| Wydajność | V: renderowanie tabeli | F: zbyt szeroka publikacja | D: agregacja dużego dashboardu |
| Uprawnienia | D: obsługa roli tylko do odczytu | V: cofnięcie dostępu w sesji | F: delegacja między zespołami |
| Architektura | V: użycie istniejącego rejestru | F: wspólna obsługa powiadomień | D: rozszerzenia modułów |

### Szablon nowej karty

- ID, wersja, kompetencja, trudność, rodzina i zbiór.
- Rola użytkownika, obecny problem, oczekiwany efekt i uzasadnienie.
- Warunki początkowe, akcja, widoczny efekt, przypadki brzegowe.
- Co musi pozostać bez zmian, co usuwamy, czego zadanie nie obejmuje.
- Prywatnie dla każdego wymagania: dowód, test pozytywny, negatywny, regresja, waga krytyczna lub pomocnicza i sposób rozstrzygnięcia sporu.

Porównując styl, zachowaj te same fakty. Porównując zawartość, oznacz dodane informacje. W wariancie niepełnym przygotuj stały zestaw odpowiedzi na pytania i mierz liczbę koniecznych doprecyzowań. Nie karz za nieodgadnięcie tajnej reguły.

### Budżet

Na początku jeden przypadek × dwa profile × trzy powtórzenia = sześć wykonań. Przy hipotetycznych 12 minutach na próbę daje 72 minuty plus odtworzenie i ocena. Zmierz pełen cykl na sprzęcie przed planowaniem nocy. Osiem zadań × dwa profile × trzy próby to 48 wykonań. Przy tym samym czasie same próby zajmą 9 godzin 36 minut. Do przesiewu użyj jednej pary na zadanie, potem powtórz obiecujące warianty. Nie mieszaj wyników przesiewu z niezależnym sprawdzianem.

---

# 09. Odbiór prototypu i przekazanie wyników

### Etapy implementacji

1. **Demo bez modelu.** Syntetyczny stan T0, poprawna kontrola, celowo błędne warianty i adapter odtwarzający zapisane zmiany. Sprawdź, że raport wykrywa różnicę. Gdy nie ma MongoDB, dopuszczalny jest atrapowy magazyn wyłącznie w demo. Oznacz nieprzetestowane zachowania DDP i bazy.
2. **Prawdziwe środowisko.** Przywróć aplikację oraz MongoDB, potwierdź testy kontrolne, uruchom pojedynczy profil lokalny. Zweryfikuj, że model rzeczywiście otrzymał przypisane instrukcje.
3. **Porównanie.** Sześć wykonań A/B na jednym scenariuszu, zapis kosztów, ręczna ocena duplikacji i możliwość odtworzenia jednej próby z manifestu.
4. **Automatyzacja.** Jedna propozycja zmiany wywiedziona ze śladu, weryfikacja dozwolonego zakresu i ponowna próba. Zwiększ bank dopiero po przejściu odbioru.

### Testy samego laboratorium

- [ ] Po dodaniu rekordu w próbie A próba B startuje bez niego. Brak plików i sesji z A.
- [ ] Wykonawca nie może odczytać T1, prywatnego katalogu, historii źródłowej ani konfiguracji innych agentów.
- [ ] Niedozwolone połączenie jest blokowane. Brak lokalnego modelu nie uruchamia usługi zdalnej.
- [ ] Zmiana wagi, profilu lub obrazu powoduje zmianę identyfikatora konfiguracji.
- [ ] Brak testów, pominięty test i podmiana runnera nigdy nie dają sukcesu.
- [ ] Dwie celowe usterki wykrywane są przez właściwe przypadki. Poprawna kontrola przechodzi.
- [ ] Zerwany proces i timeout pozostawiają rozróżnialne, kompletne wpisy.
- [ ] Powtórka ze stałym adapterem demonstracyjnym daje ten sam wynik merytoryczny.
- [ ] Raport pokazuje niepowodzenia, różnice w wejściu i brakujące pomiary. Optymalizator nie dostaje zadań F.

### Minimalny rekord wyniku

~~~json
{
  "runId": "demo-001", "mode": "DEMO", "scenario": "produkt-01",
  "profile": "A", "attempt": 1, "status": "fail",
  "failedChecks": ["R3a"], "evidence": ["checks/R3a.json"],
  "setupMs": null, "agentMs": null, "evaluationMs": null,
  "inputTokens": null, "outputTokens": null, "toolCalls": null,
  "peakMemoryMiB": null, "humanMinutes": null, "patchDigest": null
}
~~~

### Raport dla człowieka

Podaj zakres porównania i jedyną zaplanowaną różnicę. Pokaż liczniki, przegrane przypadki i ich skutki. Wskaż, czy agent odkrył istniejący mechanizm, czy jego użycie było właściwe oraz ile kosztowała poprawka. Oddziel fakty z testów od hipotez. Zakończ decyzją „zachowaj A”, „sprawdź B na walidacji” albo „brak rozstrzygnięcia” i uzasadnij ją jednym konkretnym pomiarem.

Do dalszej konsultacji poza firmą przygotuj osobne streszczenie bez kodu, diffów, surowych logów, nazw klientów, ścieżek, danych bazy i prywatnych instrukcji. Pozostaw anonimowe identyfikatory, metryki oraz opis mechanizmu porażki.
