## Drzewo binarne
### Implementacja
> Implementację tego algorytmu można znaleźć w repozytorium GitHub, pod linkiem [BinarySearch.cs](https://github.com/danrog303/search-algorithms/blob/main/src/SearchAlgorithms.Core/Algorithms/BinarySearch.cs). Kod źródłowy zawiera komentarze, które umożliwiają łatwiejsze zinterpretowanie działania kodu.

**Algorytm działa poprawnie dla:**  
- znaków niestandardowych, na przykład polskich znaków

**Algorytm nie działa poprawnie dla:**  
- łańcuchów o długości powyżej 10000 znaków (program wchodzi wtedy w zbyt głęboką rekurencję, co doprowadza w konsekwencji do krytycznego błędu przepełnienia stosu)
- łańcuchów nieposortowanych (wyszukanie litery "a" we wzorcu "aabb" jest możliwe, ale we wzorcu "bbaa" zwrócone indeksy nie będą poprawne)
- łańcuchów, w których szukany wzorzec ma więcej niż jeden znak (na przykład nie można wyszukać wzorca "ab" w tekście "abcabc", gdyż "ab" składa się z dwóch liter, a dopuszczalny jest wyłącznie jeden znak)

### Opis algorytmu
Algorytm KMP działa według zasady, że po wystąpieniu niezgodności ze wzorcem, wzorzec sam w sobie zawiera informację, gdzie rozpocząć kolejną próbę dopasowania. Oznacza to, że omija on już dopasowane znaki. Dzięki temu algorytm działa liniowo względem długości przeszukiwanego tekstu i wzorca. Występuje wtedy oszczędność czasu przeszukiwania szczególnie przy większych wzorcach.

### Czym jest drzewo binarne?

Drzewo binarne – drzewo, w którym stopień każdego wierzchołka jest nie większy od 3. Ukorzenione drzewo binarne to drzewo binarne, w którym wyróżniono jeden z wierzchołków (zwany korzeniem) stopnia najwyżej 2. W informatyce drzewo binarne to jeden z rodzajów drzewa (struktury danych), w którym liczba synów każdego wierzchołka wynosi nie więcej niż dwa. Wyróżnia się wtedy lewego syna i prawego syna danego wierzchołka. Drzewo binarne, w którym liczba synów każdego wierzchołka wynosi albo zero albo dwa, nazywane jest drzewem regularnym. Przykładem takich drzew są drzewa Huffmana. Szczególnymi odmianami drzew binarnych są drzewa BST, drzewa BSP oraz kopce binarne.

![image](https://user-images.githubusercontent.com/57272901/169759765-13fc5a60-f70f-4513-99bf-bf9ed4586e14.png)

![image](https://user-images.githubusercontent.com/57272901/169759780-e9e020c8-b51c-44ab-980c-9d7f91bf70f2.png)

Dla n węzłów drzewo powinno się składać z tylu poziomów, żeby

![image](https://user-images.githubusercontent.com/57272901/169759962-2c703cdb-966b-422c-900d-28f0d987b070.png)

Gdzie k to liczba poziomów.

Kompletne drzewo binarne posiada zapełnione węzłami wszystkie poziomy z wyjątkiem ostatniego, jednakże na ostatnim poziomie węzły są zapełnione począwszy od lewej strony.

![image](https://user-images.githubusercontent.com/57272901/169760055-c03bc714-ea02-4012-a1a9-ae11c5b505b5.png)

### Struktura drzewa ścieżki, zależności ojciec syn

![image](https://user-images.githubusercontent.com/57272901/169760089-e999c568-d3a9-438f-8f38-0d2136ab12b4.png)

Przeszukiwanie drzewa binarnego. Jest to proces „odwiedzenia” każdego węzła struktury danych jaką jest drzewo binarne.

### Rekursywne metody przeszukiwania drzewa binarnego:
- VLR – pre-order, przejście wzdłużne

![image](https://user-images.githubusercontent.com/57272901/169760192-b49558ee-36dc-4418-a873-0fb451f171bf.png)

![image](https://user-images.githubusercontent.com/57272901/169760213-e342fe05-57e3-4194-9795-28d810f3532b.png)

- LVR – in-order, przejście poprzeczne

![image](https://user-images.githubusercontent.com/57272901/169760237-8b8ecf3a-308a-4d14-b392-45ff80cd6ee3.png)

![image](https://user-images.githubusercontent.com/57272901/169760249-a51b916e-f93d-4aef-858b-b9248104cf9b.png)

- LRV – post-order, przejście wsteczne

![image](https://user-images.githubusercontent.com/57272901/169760319-805bee62-ca73-484d-a875-d872acf25466.png)

![image](https://user-images.githubusercontent.com/57272901/169760330-6a14b8cb-499a-4c4a-b186-69aa19a839ae.png)

Znaczenie: Visit – „odwiedź”, Left – przejdź na lewe poddrzewo, Right – przejdź na prawo poddrzewo. Przykład:

![image](https://user-images.githubusercontent.com/57272901/169760461-be0a376c-b6d1-40fd-a4a3-93e605f0a14f.png)

## Działanie programu:
Program ma za zadanie wyszukać wystąpienia podanego krótkiego łańcucha znaków (needle) w długim łańcuchu znaków (haystack). 

![image](https://user-images.githubusercontent.com/97958715/172072587-3e574603-dc80-42be-b96b-fd0cd924a7d6.png)

Długi łańcuch jest rozbijany na poszczególne znaki...

![image](https://user-images.githubusercontent.com/97958715/172072597-c7a25850-7f83-44dc-a6ea-713b31f40bb6.png)

 
...które umieszczane są w drzewie binarnym za pomocą kodu umieszczonego w pliku BinaryTree.cs.
Z tego względu program działa poprawnie tylko dla posortowanego łańcucha. Następnie z gotowego drzewa binarnego wyszukiwany jest łańcuch krótki, który musi być jednym znakiem, ze względu na to, że węzły drzewa binarnego odpowiadają konkretnym znakom.



## Pseudokod:


Każdy węzeł drzewa to obiekt:

```
public BinaryTreeNode(char data, int elemNumber)
{
   this.Data = data;
   this.ElemNumber = elemNumber;
}
```


Tworzenie drzewa:
Wstawianie węzła
```
Wstaw(Drzewo, nowyWezel)
1. If (Drzewo.korzen==null)
1. Drzewo.korzen = nowyWezel,
2. return
2. wezel = Drzewo.korzen
3. While (wezel != null)
1. Ojciec = wezel
2. Jeśli (wezel.wartosc > nowyWezel.wartosc)
1. wezel = wezel.lewy
3. else
1. wezel = wezel.prawy
4. nowyWezel.ojciec = Ojciec
5. If (Ojciec.wartosc > nowyWezel.wartosc)
1. Ojciec.lewy= nowyWezel
1. else
1. Ojciec.prawy = nowyWezel
```
Wyszukiwanie rekurencja:
```
wezel = Znajdz(wezel, wartosc)
1. Jeśli (wezel == null || wezel.wartosc = wartosc) return wezel
2. Jeśli (wezel.wartosc < wartosc)
1. return Znajdz (wezel.lewy, wartosc)
3. else
1. return Znajdz (wezel.prawy, wartosc)
```

Wyszukiwanie iteracja:
```
wezel = Znajdz(wezel, wartosc)
1. While (wezel != null && wezel.wartosc !=wartosc)
1. Jeśli (wezel.wartosc > wartosc)
1. wezel = wezel.lewy
2. else
1. wezel = wezel.prawy
2. return wezel
```

## Ważne informacje o algorytmie:
Algorytm działa wyłącznie na posortowanych łańcuchach znaków i zwraca poprawne dane tylko wtedy, gdy szukamy wyłącznie jednego znaku.

### Plusy:
- Algorytm wyszukuje znaki również spoza tabeli ASCII.

### Minusy:
- Długi czas wykonywania się względem innych algorytmów:
- Program działa tylko dla bardzo wąskiej grupy przypadków (mały rozmiar łańcucha źródłowego i możliwość szukania wyłącznie pojedynczych znaków)




### Źródła:
- https://informatyka.2ap.pl/ftp/3d/algorytmy/podr%C4%99cznik_algorytmy.pdf
- https://cezarywalenciuk.pl/blog/programing/tworzenie-klasy-generycznej-i-drzewa-binarne
- https://pl.wikipedia.org/wiki/Przechodzenie_drzewa
- https://pl.wikipedia.org/wiki/Drzewo_binarne
- https://pl.wikipedia.org/wiki/Binarne_drzewo_poszukiwa%C5%84
- http://mblachnik.pl/lib/exe/fetch.php/dydaktyka/zajecia/asd/w/3_w_drzewa.pdf
- https://docplayer.pl/67087240-Podstawowe-pojecia-dotyczace-drzew-podstawowe-pojecia-dotyczace-grafow-przyklady-drzew-i-grafow.html
- https://www.youtube.com/watch?v=ERdgwm7Whwo&t=356s
- https://slideplayer.pl/slide/817615/2/images/8/DRZEWA+BINARNE+Drzewo+binarne+w+teorii+graf%C3%B3w+to+drzewo%2C+w+kt%C3%B3rym+stopie%C5%84+ka%C5%BCdego+wierzcho%C5%82ka+jest+nie+wi%C4%99kszy+od+3..jpg
- https://eduinf.waw.pl/inf/alg/001_search/0108.php



