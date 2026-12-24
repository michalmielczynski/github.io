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
