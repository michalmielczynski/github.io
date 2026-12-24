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
