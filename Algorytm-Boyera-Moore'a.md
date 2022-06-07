## Algorytm Boyera-Moore'a

### Implementacja
> Implementację tego algorytmu można znaleźć w repozytorium GitHub, pod linkiem [BoyerMooreSearch.cs](https://github.com/danrog303/search-algorithms/blob/main/src/SearchAlgorithms.Core/Algorithms/BoyerMooreSearch.cs). Kod źródłowy zawiera komentarze, które umożliwiają łatwiejsze zinterpretowanie działania kodu.

**Algorytm działa poprawnie dla:**  
- łańcuchów o długości do 2147483648 (rozmiar zmiennej typu Int32)

**Algorytm nie działa poprawnie dla:**  
- znaków spoza tabeli ASCII, na przykład polskich znaków

### Opis algorytmu
Algorytm Boyera-Moore'a Jest to schemat szukający danego ciągu znaków w innym zbiorze.

Zbór A musi posiadać więcej symboli niż zbór B, którego szukamy. Zbór A czytany jest od lewej a Zbór B jest czytany i porównywany od prawej. 

Łańcuch, który szukamy jest porównywany z początkiem zbioru A, po czym porównuje fragment wybranego ciągu ze zbioru B i sprawdza ostatni znak czy jest taki sam. Równocześnie gdy nie zgadza się znak kończący, przesuwa zbór B o jedno w prawo. Jeżeli znak kończący jest identyczny, dokonuje porównania następnych znaku zbioru B z kolejnym elementem zbioru A.

Gdy porówna cały zbór B i pojawi się nie pasujący element w zbiorze A, przesuwamy zbór B o długość fragmentu szukanego względem zbioru A.

W przypadku, którym w zborze B znajduję się identyczne elementy jest przesuwany tylko o długość nie psujących znaków. Jeżeli zbiór B nie może wykonać przesunięcia bądź przeskoku względem zboru A algorytm przestaje przeszukiwać.

### Uproszczone wyszukiwanie
![image](https://user-images.githubusercontent.com/57272901/169762420-536e2ab9-2b3a-4773-bd28-4c2ecf575336.png)

### Heurystyki good-suffix shift
W poniższym przypadku szukamy ciągu znaków ZCTAZTZXT i fragment ZXT pojawia się we wzorcu dwa razy oraz został dopasowany na samym początku. Kolejno przesuwamy szukany ciąg, aż do drugiego fragmentu ZXT. Spowoduje to przeskok o sześć znaków i wyszukanie wszystkich pasujących znaków.

![image](https://user-images.githubusercontent.com/57272901/169762460-0ace68e7-7757-489d-9efd-cb683b3fccea.png)

### Heurystyki bad-character shift
Przykład poniżej składa się z tekstu ASDDSDASDWSSDDDDASi szukanego wzorca SSDDDDAS.

W pierwszym kroku pasuje do siebie fragment DAS. Nie powtarza się on jednak we wzorcu. Pierwszą niepasującą literą w tekście jest S, dlatego we wzorze szukamy pierwszej napotkanej litery S. Znajduje się ona na drugim miejscu, licząc od lewej strony. Przesuwamy więc wzorzec do tej litery w prawo i sprawdzamy, ile pierwszych znaków pokrywa się z tekstem. Jest to tylko pierwsza litera. Kolejną literą, która nie znalazła pokrycia ze wzorcem, jest litera numer 10, czyli W.

Następnie sprawdzamy czy litera W znajduje się we wzorcu. Nie ma jej, więc przesuwamy o całą długość wzorzec, czyli w przypadku poniżej do końca tekstu. Wszystkie litery znalazły pokrycie, więc algorytm znalazł pasujący tekst.

![image](https://user-images.githubusercontent.com/57272901/169762547-22ba072d-f651-407d-8408-3dda2da8e896.png)

Oczekiwany czas działania: `I(p + T / p)`

Gdzie:
- I – indeks pierwszego wystąpienia znaku I we wzorcu p od prawej strony
- p - ilość znaków wzorca
- T- ilość znaków tekstu przeszukiwanego

### Plusy algorytmu:
- Przeskakiwanie o długość szukanego słowa,
- Nie cofamy się w przeszukiwanym tekście w przypadku stwierdzenia niezgodności ze wzorcem,
- Podczas dopasowywania szukanego ciągu nie pomija żadnego pasującego fragmentu tekstu.
### Minusy algorytmu:
- Duża złożoność obliczeniowa i pamięciowa,
- Im więcej jest znaków w łańcuch tekstu przeszukiwanego i wzorca tym dłuższy jest czas znalezienie wyniku.
- Działa tylko dla znaków z tabeli ASCII

### Źródła:
- https://mateuszrus.pl/algorytm-boyera-moorea/
- https://home.math.uni.lodz.pl/horzel/wp-content/uploads/sites/3/2017/04/poszukiwanie_wzorca_nowy.pdf
- https://eduinf.waw.pl/inf/alg/001_search/0051.php
- https://eduinf.waw.pl/inf/alg/001_search/0050.php