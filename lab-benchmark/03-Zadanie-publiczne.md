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
