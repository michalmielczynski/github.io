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
