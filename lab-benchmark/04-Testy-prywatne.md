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
