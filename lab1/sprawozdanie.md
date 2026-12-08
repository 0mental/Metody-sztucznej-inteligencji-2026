# Laboratorium 1 – Pierwsze uruchomienie projektu z agentem

- **Repozytorium** — [0mental/Metody-sztucznej-inteligencji-2026](https://github.com/0mental/Metody-sztucznej-inteligencji-2026)
- **Aplikacja** — Codex (aplikacja desktopowa)
- **Model** — GPT-6.2 Sol
- **Poziom rozumowania** — Medium

## 1. Jaki wynik zlecono, jakie zmiany były dozwolone i o jakie informacje do odbioru poproszono agenta?

Zleciłem wygenerowanie raportu `results/exercise-summary.json` dla `data/exercise.csv` i uruchomienie gotowego testu. W Etapie 1 dopuściłem sprawdzenie środowiska, uruchomienie skryptu, odczyt raportu i wykonanie testu. Kod, dane i testy miały pozostać bez zmian. W Etapie 2 dopuściłem zmianę jednej etykiety z `ham` na `spam`, a następnie ponowne wygenerowanie raportu przez skrypt. Poprosiłem o ścieżkę wejścia, dokładne polecenia, narzędzie i środowisko wykonania, wyjście procesów i kody zakończenia, pełną treść raportu, wynik testu oraz informacje o ewentualnych błędach lub niewykonanych krokach.

## 2. Jak powstał raport?

Agent użył narzędzia `exec_command` w PowerShell na moim komputerze z Windows, z katalogu `lab1/project`. `python --version` zwróciło `Python 3.14.5`, co spełnia wymaganie README (Python 3.10 lub nowszy). Próba uruchomienia przez `py -3` zwróciła `No installed Python found!`, więc agent wykonał polecenie przez dostępny interpreter:

```powershell
python describe_data.py --data data/exercise.csv --out results/exercise-summary.json
```

W Etapie 1 skrypt zakończył się kodem `0`, zapisał nowy raport i wypisał `Messages: 8; labels: {'ham': 5, 'spam': 3}`. Po ponownym uruchomieniu w Etapie 2 [końcowy raport](project/results/exercise-summary.json) wykazał **8 wiadomości**, w tym **4 z etykietą `ham`** i **4 z etykietą `spam`**. Pole `input_file` wskazuje bezwzględną ścieżkę do użytego `data/exercise.csv`.

## 3. Który fragment dokumentacji lub kodu wyjaśniłeś?

W [wierszu 29 `describe_data.py`](project/describe_data.py#L29) program sprawdza, czy wiadomość ma etykietę `ham` czy `spam`, i zwiększa odpowiedni licznik o 1. W [wierszu 37](project/describe_data.py#L37) sumuje oba liczniki, żeby obliczyć liczbę wszystkich wiadomości.

Dla przykładu `ham`, `spam`, `ham` moje przewidywanie po zmianie trzeciej etykiety na `spam` to **1 `ham` i 2 `spam`**. Liczba wszystkich wiadomości pozostanie równa 3. Sprawdziliśmy to w kodzie, śledząc, który licznik zwiększa się dla każdej z trzech wiadomości.

## 4. Jak uruchomiono gotowy test, jaki był wynik i czego dotyczyło sprawdzenie?

Po błędzie launchera `py -3` agent wykonał w katalogu `lab1/project` polecenie `python -m unittest discover -s tests -v`. Wynik to **1 test, `OK`, kod zakończenia `0`**.

Test sprawdzał działanie programu na trzech osobnych wiadomościach z pliku `tests/fixtures/messages.csv`. Z góry było wiadomo, że powinien uzyskać **3 wiadomości, w tym 2 `ham` i 1 `spam`**. Test porównał zapisany wynik z oczekiwanym i zakończył się poprawnie. Aktualność `results/exercise-summary.json` trzeba było sprawdzić osobno, ponieważ test korzystał z innych danych i tworzył własny raport.

## 5. Jaką etykietę zmieniono w Etapie 2 i jak porównano wyniki?

W `data/exercise.csv` zmieniono etykietę wiadomości `exercise-001` z `ham` na `spam`. Przewidziałem spadek `ham` z 5 do 4, wzrost `spam` z 3 do 4 i stałą łączną liczbę 8 wiadomości, ponieważ zmieniła się jedna etykieta. Porównanie pliku przed edycją i po niej potwierdziło zakres zmiany.

Zleciłem sprawdzenie etykiety w CSV, ponowne wykonanie polecenia z punktu 2 i porównanie raportu z przewidywaniem oraz niezależnym zliczeniem etykiet w CSV. Nowe uruchomienie zakończyło się kodem `0`. Wynik zmienił się z **8 wiadomości, 5 `ham`, 3 `spam`** na **8 wiadomości, 4 `ham`, 4 `spam`**. `input_file` pozostało takie samo, a nowy `input_sha256` zgadza się z sumą aktualnego CSV. Zmiana czasu modyfikacji i sumy kontrolnej raportu potwierdziła jego ponowny zapis.
