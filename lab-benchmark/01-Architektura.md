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
