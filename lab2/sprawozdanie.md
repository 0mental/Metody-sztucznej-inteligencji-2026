# Laboratorium 2 – Od problemu do planu rozwiązania

- **Repozytorium** — [0mental/Metody-sztucznej-inteligencji-2026](https://github.com/0mental/Metody-sztucznej-inteligencji-2026)
- **Aplikacja** — Codex (aplikacja desktopowa)
- **Model** — GPT-6.2 Sol
- **Poziom rozumowania** — Medium

## 1. Cel i zakres

Prototyp ma lokalnie przypisywać tekstowi wiadomości etykietę `ham` (prawidłowa poczta) albo `spam`. Wejściem jest temat i treść wiadomości. Prototyp ma zwracać przewidywaną etykietę, bez podłączania się do skrzynki ani usuwania wiadomości. W tym laboratorium sprawdziliśmy dane i przygotowaliśmy plan. Implementacja, uczenie i pomiar skuteczności to przyszłe kroki.

## 2. Wybrane podejście i uzasadnienie

W `train.csv` sprawdziliśmy 180 wiadomości (120 `ham`, 60 `spam`), a w `validation.csv` 60 wiadomości (40 `ham`, 20 `spam`). W obu plikach są `message_id`, `text` i `label`. Nie znaleźliśmy pustych pól, powtórzonych identyfikatorów ani identycznych treści po ujednoliceniu wielkości liter i odstępów, także między zbiorami. Zachowamy dostarczone pliki i podział. Do reprezentacji użyjemy pola `text`. `message_id` posłuży do powiązania wyników z rekordami, a `label` dostarczy odpowiedzi do uczenia i oceny. [Opis danych](https://agents-ml-course-2026.czuba-przemyslaw.chatgpt.site/lab-2-data.html)

Wybraliśmy **zliczanie wystąpień słów i wielomianowy naiwny Bayes**. Na fragmentach wiadomości `ham` `bac28e58c42fa5f6` i `spam` `3b72fc89f045b050` pokazaliśmy, jak dla słów `cvs`, `write`, `free`, `offer` powstają liczniki odpowiednio `[2, 2, 0, 0]` i `[0, 0, 2, 1]`. Taka reprezentacja zachowuje częstość występowania słów i pomija ich kolejność. Łatwo sprawdzić, skąd bierze się każda liczba. Naiwny Bayes pasuje do tych liczników i jest punktem wyjścia przy małym zbiorze. Zakłada niezależność cech przy danej klasie, więc powiązane słowa mogą wzmacniać tę samą wskazówkę. Alternatywą jest **regresja logistyczna** na tych samych licznikach. Dopasowuje wagi cech bez tego założenia, a wspólna reprezentacja pozwoli porównać wpływ wyboru modelu. [Reprezentacja tekstu](https://scikit-learn.org/stable/modules/feature_extraction.html#text-feature-extraction) · [Wielomianowy naiwny Bayes](https://scikit-learn.org/stable/modules/naive_bayes.html#multinomial-naive-bayes)

## 3. Kroki i ich zależności

1. Z tekstów w `train.csv` utworzymy słownik i wektory liczników. Słownik określi, które słowo odpowiada każdej pozycji wektora.
2. Na wektorach treningowych i ich etykietach dopasujemy model. Wektoryzator i model zachowamy razem do późniejszego użycia.
3. Ten sam wektoryzator przekształci nowe wiadomości, pomijając słowa spoza słownika. Model przypisze klasę na podstawie tekstu. Zapis przewidywań z `message_id` pozwoli porównać je z etykietami właściwych rekordów.

## 4. Planowana ocena

Na `validation.csv` porównamy przewidywania z etykietami według `message_id`. Dane walidacyjne pozostaną poza dopasowaniem słownika i modelu. Macierz pomyłek pokaże m.in. liczbę przeoczonych spamów (`spam` przewidziany jako `ham`) i fałszywych alarmów (`ham` przewidziany jako `spam`). Czułość dla spamu pokaże, jaką część spośród 20 wiadomości spamowych wykryto. Odsetek fałszywych alarmów pokaże, jaką część spośród 40 wiadomości `ham` błędnie uznano za spam. Dla porównania reguła odpowiadająca zawsze `ham` dałaby 40 poprawnych odpowiedzi na 60, choć przeoczyłaby cały spam. To wyliczenie dla reguły odniesienia, bez pomiaru jakości modelu.

## 5. Niewiadome i możliwe korekty

- Jeśli analiza błędów wykaże, że zmieniona pisownia sprzyja przeoczeniom, rozważymy fragmenty znaków. Jeśli kolejność słów okaże się istotna, sprawdzimy pary sąsiednich słów. Dobór wariantu odbędzie się w obrębie `train.csv`, a `validation.csv` posłuży do oceny wybranego rozwiązania.
- Jeśli powiązane słowa będą regularnie prowadzić do fałszywych alarmów, porównamy naiwnego Bayesa z regresją logistyczną na tej samej reprezentacji. Sprawdzimy, czy spadek liczby alarmów nie odbywa się kosztem wyraźnego wzrostu przeoczeń.
- Brak identycznych wiadomości nie rozstrzyga, czy podobne wątki występują po obu stronach podziału. W razie ich wykrycia zaplanujemy dodatkową ocenę na niezależnych wiadomościach. Zbiór jest mały i historyczny. Zmiana przewidywania dla jednej z 20 wiadomości spamowych zmienia czułość dla spamu o 5 punktów procentowych. Przed użyciem prototypu na współczesnej poczcie potrzebna byłaby ocena na aktualnych danych.
