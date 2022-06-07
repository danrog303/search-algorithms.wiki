## Wyszukiwanie Sekwencyjne
### Implementacja
> Implementację tego algorytmu można znaleźć w repozytorium GitHub, pod linkiem [SequenceSearch.cs](https://github.com/danrog303/search-algorithms/blob/main/src/SearchAlgorithms.Core/Algorithms/SequenceSearch.cs). Kod źródłowy zawiera komentarze, które umożliwiają łatwiejsze zinterpretowanie działania kodu.

**Algorytm działa poprawnie dla:**  
- znaków niestandardowych, na przykład polskich znaków
- łańcuchów o długości do 2147483648 (rozmiar zmiennej typu Int32)

**Algorytm nie działa poprawnie dla:**  
- _nie wykryto przypadków nieprawidłowego działania algorytmu_

### Opis algorytmu
Algorytm wyszukiwania sekwencyjnego przechodzi przez każdy element zbioru danych po kolei i sprawdza czy pasuje do klucza. W przypadku, gdy odnaleziono dopasowanie to zwraca on indeks miejsca, w którym je odnaleziono i kończy działanie. W przypadku nie znalezienia dopasowania kończy działanie bez zwracania.

### Plusy algorytmu:
- Stosunkowo prosty w implementacji.

### Minusy algorytmu:
- Nieefektywny dla dużych zbiorów danych.

### Źródła:
- https://eduinf.waw.pl/inf/alg/001_search/0030.php
- https://strefainzyniera.pl/artykul/1066/wyszukiwanie-liniowe