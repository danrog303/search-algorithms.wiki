## Algorytm Rabina-Karpa
### Implementacja
> Implementację tego algorytmu można znaleźć w repozytorium GitHub, pod linkiem [RabinKarpSearch.cs](https://github.com/danrog303/search-algorithms/blob/main/src/SearchAlgorithms.Core/Algorithms/RabinKarpSearch.cs). Kod źródłowy zawiera komentarze, które umożliwiają łatwiejsze zinterpretowanie działania kodu.

**Algorytm działa poprawnie dla:**  
- znaków niestandardowych, na przykład polskich znaków
- łańcuchów o długości do 2147483648 (rozmiar zmiennej typu Int32)

**Algorytm nie działa poprawnie dla:**  
- _nie wykryto przypadków nieprawidłowego działania algorytmu_

### Opis algorytmu


Algorytm Rabina-Karpa to algorytm, który umożliwia wyszukiwanie lub dopasowywanie łańcuchów poszczególnych wzorców w tekście za pomocą funkcji skrótu, czyli tak zwanego hashing-u. Jego charakterystyczny sposób działania opiera się na filtrowaniu znaków w ciągu. Podobnie jak algorytm dopasowania ciągów naiwnych, algorytm Rabina-Karpa również przesuwa się po kolejnych “elementach” wzoru (filtracja znaków). Jednakże w przeciwieństwie do algorytmu naiwnego, algorytm Rabina Karpa dopasowuje wartość skrótu wzorca do wartości skrótu bieżącego podciągu tekstu ( funkcja hashująca ). Jeśli wartość skrótu pokrywa się z wybranym podciągiem, to dopiero algorytm rozpoczyna dopasowywanie poszczególnych znaków. Z powyższego opisu można wywnioskować, że algorytm Rabina Karpa oblicza wartości skrótów dla następujących ciągów : 
1) Samego wzoru (patternu). 
2) Wszystkich podciągów tekstu o długości m. 

Jego główna zasada działania opiera się na wyżej wspomnianej funkcji Hashowania czyli porównywaniu wartości ciągu przeszukiwanego z ciągiem poszukiwanym. Dopiero po zwróceniu takiej samej sumy wartości sprawdza czy ciąg jest identyczny.   

Przyjmujemy, że: `|wzorzec|=m, |tekst|=n oraz n>=m`.  

Funkcja mieszająca (haszująca) umożliwia bowiem obliczanie pewnej wartości (kodu) podciągu teksti=tekst[i..i+m-1] tekstu wejściowego. Efektywność algorytmu wynika z możliwości szybkiego obliczenia wartości h(teksti+1), jeżeli wartość h(teksti) jest już znana.  Jeśli h(teksti)=h(wzorzec), to z bardzo dużym prawdopodobieństwem wzorzec występuje w tekście na i-tym miejscu.  

 
Warto zaznaczyć, że funkcja haszująca sugerowana przez Rabina i Karpa oblicza wartość całkowitą (typ danych int). 
Na przykład, jeśli wszystkie możliwe znaki mają wartość od 1 do 10, wartość numeryczna „122” wyniesie 122. Liczba możliwych znaków jest większa niż 10 (dokładnie 256), a długość wzoru może być duża. Tak więc wartości liczbowe nie mogą być przechowywane jako liczby całkowite. Dlatego wartość liczbowa jest obliczana za pomocą arytmetyki modularnej, aby upewnić się, że wartość skrótu może być przechowywana w zmiennej całkowitej. Aby wykonać ponowne hashowanie, musimy usunąć najbardziej znaczącą cyfrę, a następnie dodać nową, najmniej znaczącą cyfrę dla wartości hash. Rehashowanie odbywa się według następującego wzoru: 
 
```
hash (txt [s + 1 .. s + m]) = (d (hash (txt [s .. s + m-1]) - txt [s] * h) + txt ([s + m]) mod q 

hash (txt [s .. s + m-1]): Wartość hashu przy zmianie s. 

hash (txt [s + 1 .. s + m]): Wartość hashu przy następnej zmianie (lub Shift s + 1) 

d: Liczba znaków w alfabecie 

q: liczba pierwsza 

h: d ^ (m-1)
```
 

**Jak działa powyższe wyrażenie?**
 
Obliczamy wartość dziesiętną bieżącego podciągu wykorzystując wartość poprzedniego. 
Dla przykładu załóżmy, że długość podciągu (wzoru) wynosi 3, a ciąg to „23456”. 
Obliczamy wartość pierwszego podciągu (czyli „234”) jako 234. 
Wykonujemy następujące obliczenia, posługując się wyżej wspomnianym wzorem, w celu otrzymania następnego podciągu jakim jest “345”: 
 
```(234 - 2 * 100) * 10 + 5 = 345```

 