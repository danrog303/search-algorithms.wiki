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


## POGLĄDOWE DZIAŁANIE ALGORYTMU  

Pobierana jest sekwencja znaków i sprawdzana pod kątem obecności wymaganego ciągu. Jeśli taka możliwość zostanie znaleziona, wykonywane jest dopasowywanie znaków.

### KROK 1 

Niech nasz tekst wygląda następująco:
![](https://cdn.programiz.com/sites/tutorial2program/files/rc-text.png)



A ciąg do wyszukania w powyższym tekście to:

![](https://cdn.programiz.com/sites/tutorial2program/files/rc-pattern.png)



### KROK 2 

Przypisujemy wartość liczbową/wagę znakom, których będziemy używać w zadaniu. W wybranym przykładzie znajduję się tylko dziesięć pierwszych liter alfabetu (tj. A do J).

![](https://cdn.programiz.com/sites/tutorial2program/files/rc-text-wieghts.png)
 

### KROK 3 

ZMIENNE:
n - długość wzoru,
m - długość tekstu,
d - liczba znaków w pliku wejściowym
W naszym przypadku przypisujemy tym zmiennym następujące wartości:
```
m = 10,
n = 3,
d = 10
```
 
### KROK 4 

Obliczanie wartości hash naszego wzorca za pomocą wzoru.

```
hash value for pattern(p) = Σ(v * dm-1) mod 13 
                      = ((3 * 102) + (4 * 101) + (4 * 100)) mod 13 
                      = 344 mod 13 
                      = 6
```
Wybór wartości modulo równego 13 związany jest ściśle z arytmetyką modularną, która umożliwia nam wykonywanie wszystkich obliczeń co do pojedynczej precyzji.

![](https://cdn.programiz.com/sites/tutorial2program/files/rc-mod-pattern.png)

### KROK 5 

Następnie obliczamy wartość skrótu dla okna tekstowego o rozmiarze m.

```
Dla pierwszego okna "ABC",
hash value for text(t) = Σ(v * dn-1) mod 13 
                  = ((1 * 102) + (2 * 101) + (3 * 100)) mod 13 
                  = 123 mod 13  
                  = 6   
```

### KROK 6 

Kolejnym krokiem jest porównywanie wartości skrótu wzorca z wartością skrótu tekstu. Jeśli pasują, to wykonywane jest dopasowywanie znaków.
W powyższych przykładach wartość skrótu pierwszego okna (tj. t) pasuje do p, więc następuję przejście do dopasowania znaków między ABC i CDD. 
Ponieważ nie pasują do siebie, przechodzimy do następnego okna (przesuwamy nasz index znaków o +1).
 
### KROK 7 
Obliczamy wartość skrótu następnego okna, poprzez odjęcie pierwszego elementu okna i dodanie następnego, jak pokazano poniżej.
  
```
t = ((1 * 102) + ((2 * 101) + (3 * 100)) * 10 + (3 * 100)) mod 13 
  = 233 mod 13  
  = 12
``` 
W celu zoptymalizowania procesu obliczania wartości hash dla kolejnego okna możemy wykorzystać poprzednią  wartość skrótu w następujący sposób. 

```
t = ((d * (t - v[character to be removed] * h) + v[character to be added] ) mod 13  
  = ((10 * (6 - 1 * 9) + 3 )mod 13  
  = 12
gdzie, h = dm-1 = 103-1 = 100
```

### KROK 8

Dla BCC t = 12 (≠6). Dlatego następuje przejście do kolejnego okna.
W dalszym wyszukiwaniu otrzymamy w tekście dopasowanie do okna CDA.

![](https://cdn.programiz.com/sites/tutorial2program/files/rc-mod-txt.png)
 
## PSEUDOKOD
```
n = t.length
m = p.length
h = dm-1 mod q
p = 0
t0 = 0
for i = 1 to m
    p = (dp + p[i]) mod q
    t0 = (dt0 + t[i]) mod q
for s = 0 to n - m
    if p = ts
        if p[1.....m] = t[s + 1..... s + m]
            print "pattern found at position" s
    If s < n-m
        ts + 1 = (d (ts - t[s + 1]h) + t[s + m + 1]) mod q
```

 
## Zalety  

* Dobrze przemyślana funkcja hashujaca może być efektywna i łatwa do implementacji.  
* Znakomity w wyszukiwaniu wielowzorcowym. Jeżeli chcemy wyszukać w tekście wielokrotnie powtarzający się wzorzec, wystarczy stworzyć prostą wersję algorytmu Rabina-Karpa używającą filtru Blooma do sprawdzania czy skrót sprawdzanego podciągu jest równy skrótowi podciągu przez nas poszukiwanego.  

## Wady  

* Istnieje znacznie więcej szybszych algorytmów dopasowujących wzorzec do podanego łańcucha znaków.  
* Algorytm Rabina-Karpa jest gorszy w wyszukiwaniu pojedynczego wzorca od algorytmów takich jak Knutha-Morrisa-Pratta czy Boyer’a-Moore’a, ponieważ jest najwolniejszy w przypadku pesymistycznego ułożenia ciągu.  

  
   

### Źródła:

* https://www.tutorialcup.com/pl/wywiad/ci%C4%85g/algorytm-rabin-karp.htm  
* https://www.geeksforgeeks.org/rabin-karp-algorithm-for-pattern-searching/  
* https://pl.wiki-base.com/7779856-rabin-karp-algorithm  
* https://www.youtube.com/watch?v=oxd_Z1osgCk  
* https://academy.binance.com/pl/articles/what-is-hashing  
* https://www.programiz.com/dsa/rabin-karp-algorithm#limitations

  