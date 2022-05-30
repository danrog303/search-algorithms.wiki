## Drzewo binarne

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

*Drzewo składniowe, AST jest to drzewo składni abstrakcyjnej, każdy węzeł tego drzewa reprezentują jakąś konstrukcje języka, jego synowie natomiast to znaczące składowe tej konstrukcji. Drzewa składniowe dla wyrażeń arytmetycznych zapisują w węzłach wewnętrznych operatory, a w liściach stałe oraz identyfikatory zmiennych.

![image](https://user-images.githubusercontent.com/57272901/169760484-2be10cb0-8d1b-4193-9054-1fe7aa9d1d07.png)

W przypadku takiego drzewa przejścia określa się również:
- pre-order – prefiksowym, wynik odwiedzania poszczególnych węzłów jest trawestacją wyrażenia zawartego w strukturze AST do postaci przedrostkowej (Polish notation, notacja Łukasiewicza),
- in-order – infiksowym, gdyż trawestuje wyrażenie do postaci wrostkowej,
- post-order – postfiksowym, gdyż trawestuje wyrażenie do postaci przyrostkowej (odwrotna notacja polska).

*TRAWESTACJA – synonim do przeróbki

*POSTAĆ PRZEDSTROSTKOWA – sposób zapisu wyrażeń logicznych (a później arytmetycznych), podający najpierw operator, a potem operandy (argumenty). Według Jana Woleńskiego, notacja ta pozwala na łatwiejsze przeprowadzanie operacji na formułach o znacznej długości; formuły krótsze wydają się tu jednak mniej intuicyjne niż w notacji nawiasowej, stąd notacja Łukasiewicza jest rzadko spotykana w dydaktyce.

N – negacja (Np, 'nieprawda, że p')

C – implikacja (Cpq, 'jeżeli p, to q')

A – alternatywa (Apq, 'p lub q')

D – dysjunkcja (Dpq, 'p albo q')

K – koniunkcja (Kpq, 'p i q')

E – równoważność (Epq, 'p wtedy, i tylko wtedy, gdy q')

Notacja Łukasiewicza:
/ 7 + 2 3

Notacja wrostkowa:
7 / (2 + 3)

*POSTAĆ WROSTKOWA – Zapis infiksowy (zapis wrostkowy) – klasyczny sposób zapisywania wyrażeń z binarnymi (dwuargumentowymi) operacjami arytmetycznymi (dodawanie, mnożenie, potęgowanie, itd.).

### Schemat ogólny

<arg_A> <operator> <arg_B>
1 + 2
7 / (2 + 3)

*POSTAĆ PRZYROSTKOWA – Odwrotna notacja polska (ONP, ang. reverse Polish notation, RPN) – sposób zapisu wyrażeń arytmetycznych, w którym znak wykonywanej operacji umieszczony jest po operandach (zapis postfiksowy), a nie pomiędzy nimi jak w konwencjonalnym zapisie algebraicznym (zapis infiksowy) lub przed operandami jak w zwykłej notacji polskiej (zapis prefiksowy). Zapis ten pozwala na całkowitą rezygnację z użycia nawiasów w wyrażeniach, jako że jednoznacznie określa kolejność wykonywanych działań.

Przykładowy konwencjonalny zapis:
(2+3)×5
w ONP wygląda tak:
2 3 + 5 ×

### Kodowanie Huffmana
Dany jest alfabet źródłowy (zbiór symboli) 𝑆 = {𝑥1, ... , 𝑥𝑛} oraz zbiór stowarzyszonych z nim prawdopodobieństw 𝑃 = {𝑝1, ... , 𝑝𝑛} Symbolami są najczęściej bajty, choć nie ma żadnych przeszkód żeby było nimi coś innego (np. pary znaków). Prawdopodobieństwa mogą zostać z góry określone dla danego zestawu danych, np. poprzez wyznaczenie częstotliwości występowania znaków w tekstach danego języka. Częściej jednak wyznacza się je indywidualnie dla każdego zestawu danych. 

Kodowanie Huffmana polega na utworzeniu słów kodowych (ciągów bitowych), których długość jest odwrotnie proporcjonalna do prawdopodobieństwa 𝑝𝑖 Tzn. im częściej dany symbol występuje (może wystąpić) w ciągu danych, tym mniej zajmie bitów.

### Własności kodu Huffmana są następujące
a) jest kodem prefiksowym; oznacza to, że żadne słowo kodowe nie jest początkiem
innego słowa;

b) średnia długość słowa kodowego jest najmniejsza spośród kodów prefiksowych;

c) jeśli prawdopodobieństwa są różne, tzn. 𝑝𝑗 > 𝑝𝑖 to długość kodu dla symbolu 𝑥𝑗 jest
nie większa od kodu dla symbolu 𝑥𝑖

d) słowa kodu dwóch najmniej prawdopodobnych symboli mają równą długość.

e) Kompresja polega na zastąpieniu symboli otrzymanymi kodami.

![image](https://user-images.githubusercontent.com/57272901/169760983-2a14f9e6-f2ac-4c11-9fe6-41a94db0e90a.png)

### Pseudokod
Każdy węzeł drzewa to struktura

![image](https://user-images.githubusercontent.com/57272901/169761030-ee3215d6-9833-48f0-8ceb-80d813188295.png)

Gdzie:
- up - wskazuje ojca danego węzła (dla korzenia pole to zawiera wskazanie puste)
- left - wskazuje lewego syna
- right - wskazuje prawego syna
- data - dane dowolnego typu przechowywane przez węzeł

### Tworzenie drzewa
`Wstawianie węzła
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
  2. else
    1. Ojciec.prawy = nowyWezel
`

### Wyszukiwanie rekurencja

`wezel = Znajdz(wezel, wartosc)
1. Jeśli (wezel == null || wezel.wartosc = wartosc) return wezel

2. Jeśli (wezel.wartosc < wartosc)
  1. return Znajdz (wezel.lewy, wartosc)

3. else
  1. return Znajdz (wezel.prawy, wartosc)
`

### Wyszukiwanie iteracja

`wezel = Znajdz(wezel, wartosc)
1. While (wezel != null && wezel.wartosc !=wartosc)
  1. Jeśli (wezel.wartosc > wartosc)
    1. wezel = wezel.lewy

2. else
  1. wezel = wezel.prawy
2. return wezel
`
