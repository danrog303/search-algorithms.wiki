## Metoda Knutha-Morrisa-Pratta
### Implementacja
> Implementację tego algorytmu można znaleźć w repozytorium GitHub, pod linkiem [KMPSearch.cs](https://github.com/danrog303/search-algorithms/blob/main/src/SearchAlgorithms.Core/Algorithms/KMPSearch.cs). Kod źródłowy zawiera komentarze, które umożliwiają łatwiejsze zinterpretowanie działania kodu.

**Algorytm działa poprawnie dla:**  
- znaków niestandardowych, na przykład polskich znaków
- łańcuchów o długości do 2147483648 (rozmiar zmiennej typu Int32)

**Algorytm nie działa poprawnie dla:**  
- _nie wykryto przypadków nieprawidłowego działania algorytmu_
### Opis algorytmu
Algorytm KMP działa według zasady, że po wystąpieniu niezgodności ze wzorcem, wzorzec sam w sobie zawiera informację, gdzie rozpocząć kolejną próbę dopasowania. Oznacza to, że omija on już dopasowane znaki. Dzięki temu algorytm działa liniowo względem długości przeszukiwanego tekstu i wzorca. Występuje wtedy oszczędność czasu przeszukiwania szczególnie przy większych wzorcach.

### Plusy algorytmu:
- krótszy czas przeszukiwania
- łatwy do zrozumienia
### Minusy algorytmu:
- dłuższy czas obliczania tablicy
- istnieją wyjątki, kiedy nie jest zbyt efektywny

### Źródła:
- http://www.algorytm.org/przetwarzanie-tekstu/algorytm-kmp-knutha-morrisa-pratta/kmp-c.html
- https://pl.wikipedia.org/wiki/Algorytm_Knutha-Morrisa-Pratta
- https://blog.robertolechowski.com/algorytm-knuth-morris-pratt/
- math.uni.lodz.pl/~horzel/ZA_2008/6_poszukiwanie_wzorca.pdf