# Laboratorium lokalnych agentów programistycznych

Jak sprawdzić, czy zmiana modelu, instrukcji lub narzędzi rzeczywiście pomaga agentowi rozwijać dużą aplikację? Projekt opisuje powtarzalne eksperymenty na lokalnych modelach z otwartymi wagami. Przykłady dotyczą JavaScriptu, Reacta, Meteora i MongoDB.

**Stan projektu** — dostępna jest specyfikacja wdrożeniowa v0.1. Uruchamianie eksperymentów i obsługa webhooków są w planach. Polecenia CLI w dokumentacji opisują projektowany interfejs.

[Zacznij od instrukcji dla agenta](lab-benchmark/00-START.md) · [Przeczytaj całość w jednym pliku](lab-benchmark/Laboratorium.md)

## Pierwszy eksperyment

Sprawdź, czy krótka instrukcja wyszukania podobnej funkcji w projekcie ogranicza duplikowanie kodu.

1. Przygotuj dwie konfiguracje tego samego lokalnego modelu w OpenCode. W wariancie B zmień tylko instrukcję dotyczącą wyszukiwania istniejących rozwiązań.
2. Przed każdą próbą przywróć ten sam kod i stan MongoDB (T0). Obu wariantom przekaż identyczne wymagania dotyczące formularza produktu.
3. Uruchom po trzy próby. Sprawdź poprawność, regresje, wykorzystanie istniejącego kodu, czas, liczbę tokenów i nakład pracy recenzenta.
4. Porównaj wyniki z późniejszą implementacją (T1), którą również poddaj testom. Przed przyjęciem nowej instrukcji sprawdź jej działanie na innych zadaniach.

## Dokumentacja

| Etap | Materiały |
| --- | --- |
| Budowa prototypu | [Architektura i CLI](lab-benchmark/01-Architektura.md) · [Odtworzenie T0 i analiza T1](lab-benchmark/02-T0-T1.md) |
| Przykład formularza produktu | [Karta zadania](lab-benchmark/03-Zadanie-publiczne.md) · [12 przypadków testowych](lab-benchmark/04-Testy-prywatne.md) |
| Wykonanie i ocena | [Sterowanie próbą](lab-benchmark/05-Runner.md) · [Metryki i recenzja kodu](lab-benchmark/06-Pomiar.md) |
| Optymalizacja | [Strojenie kontekstu](lab-benchmark/07-Strojenie.md) · [Bank 24 zadań](lab-benchmark/08-Zadania.md) |
| Odbiór | [Testy laboratorium i raport](lab-benchmark/09-Odbior.md) |

Pełny pakiet jest przeznaczony dla agenta budującego laboratorium. Badany agent powinien dostać wyłącznie T0, jawne wymagania i dozwolone narzędzia. Przykładowe testy są publiczne. W rzeczywistym eksperymencie trzymaj testy oceniające poza środowiskiem badanego agenta.

## Planowana komunikacja przez GitHub

Podczas rozmowy głosowej użytkownik będzie mógł poprosić ChatGPT o przekazanie zadania do laboratorium i później o odczytanie odpowiedzi.

1. ChatGPT zapisuje uzgodnione polecenie w GitHub Issues.
2. GitHub wysyła webhook do stale dostępnego odbiornika. Odbiornik sprawdza podpis, uprawnienia nadawcy, dozwolony typ operacji i identyfikator dostawy.
3. Odbiornik uruchamia lokalnego agenta. Po wykonaniu zadania agent publikuje dopuszczone do udostępnienia podsumowanie w komentarzu.
4. Na prośbę użytkownika ChatGPT odczytuje odpowiedź w tym samym wątku.

**Repozytorium jest publiczne.** Publikuj tu tylko materiały przeznaczone do publicznego wglądu. Do rzeczywistych zleceń użyj osobnego prywatnego repozytorium z ograniczonym dostępem. Kod klientów, zrzuty baz, sekrety i surowe logi pozostają w laboratorium. Odbiornik nie powinien wykonywać treści zgłoszeń jako poleceń powłoki.
