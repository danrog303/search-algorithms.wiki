## Algorytmy wyszukiwania
Algorytmy wyszukiwania zaimplementowane w naszym projekcie umożliwiają podanie dwóch łańcuchów znaków, a jako wynik zwracana jest lista wszystkich wystąpień jednego podłańcucha w drugim.

Indeksy są numerowane od zera, dlatego szukając napis "ab" w napisie "abcd" (`Search("ab", "abcd")`), wynikiem tego wyszukiwania będzie [0], a nie [1].

Ważnym jest, aby pamiętać, że algorytmy starają się wykonać możliwie największą ilość dopasowań. Na przykład dla wyszukiwania `Search("oo", "ooo")` zostaną zwrócone wartości [0, 1], gdyż wzorzec `oo` można dopasować zarówno zaczynając od znaku zerowego, jak i od znaku pierwszego.

## Strona programistyczna

Algorytm wyszukiwania to klasa implementująca interfejs **SearchAlgorithms.Core.Algorithms.ISearchAlgorithm**. Taki interfejs musi implementować dwie metody: 
- `Name()`: zwraca nazwę algorytmu
- `Search(lookingString, longString)`: zwraca listę pozycji, na których `lookingString` wystąpił w `longStringu`