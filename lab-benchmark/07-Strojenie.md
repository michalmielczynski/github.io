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
