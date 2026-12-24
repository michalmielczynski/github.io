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
