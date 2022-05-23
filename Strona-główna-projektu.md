# Dokumentacja projektu

## Opis ogólny
Projekt obejmuje opracowanie kilku popularnych algorytmów wyszukiwania. Algorytmy
te są w stanie rozwiązać problem szukania jakichś danych, poprzez odnalezienie
odpowiednich elementów czy informacji przechowywanych w konkretnej strukturze
danych.

Algorytmy wyszukiwania mogą być sklasyfikowane przez ich mechanizm działania,
można je podzielić w 3 główne kategorie: wyszukiwanie liniowe, wyszukiwanie binarne
oraz wyszukiwanie przez hashowanie. W projekcie porównujemy działanie wszystkich
tych kategorii.

Opracowane zostały następujące algorytmy:
* sortowanie przez wstawianie
* wyszukiwanie z hashowaniem
* drzewo binarne
* metoda Knutha-Morrisa-Pratta
* algorytm Boyera Moore’a
* algorytm Rabina-Karpa

Ponadto, do wizualizacji rezultatów sprawdzonych algorytmów został przygotowany
interfejs użytkownika, a stworzone testy jednostkowe czuwają nad poprawnością ich
działania.

Wszystkie algorytmy, interfejs użytkownika oraz testy jednostkowe realizowane są w
języku C#, a kody źródłowe znajdują się w repozytorium projektu.

## Testy jednostkowe

### Informacje na temat testów jednostkowych i integracyjnych w C#

Testy jednostkowe odbędą się poprzez zaimplementowanie osobnej funkcji, w której
poszczególne algorytmy zostaną wyodrębnione z głównej części programu. Testy będą
miały na celu sprawdzenie działania algorytmów sortujących (zwracanie oczekiwanych
wyników przy wprowadzeniu ustalonych wartości), wykrycie ewentualnych błędów, jak i
sprawdzenie wydajności algorytmów za pomocą funkcji mierzącej czas wykonania.

Testy integracyjne obejmą testowanie programu ze wszystkimi zaimplementowanymi
algorytmami i interfejsem użytkownika pod względem wspólnego funkcjonowania
algorytmów, przyjmowania danych przez funkcje sortujące dane i zwracania
oczekiwanych rezultatów.

### Informacje na temat testowania interfejsu

W testach interfejsu przewidywane jest sprawdzenie poprawności działania interfejsu
(działanie przycisków, wprowadzanie i przechwytywanie danych) i zwracanie wyników
przez testowane algorytmy (prawidłowe wyświetlanie wyników).
Testy odbędą się za poprzez porównywanie wyników otrzymywanych podczas testów
jednostkowych, z wynikami otrzymywanymi w interfejsie graficznym aplikacji przy
wprowadzaniu do programu identycznego zestawy danych.

### Informacje na temat testowania algorytmów

Podczas testowania algorytmów przewidywane jest testowanie poprawności
zwracanych przez algorytmy rezultatów (poprawnego funkcjonowania) oraz testowanie
algorytmów pod względem wydajności (testowanie czasu wykonania algorytmów).
Algorytmy sortowania testowane będą za pomocą funkcji zwracającej czas wykonania
(sortowania i zwracania wprowadzonych danych) poszczególnych algorytmów, a
testowanie poprawności działania, odbędzie się poprzez przeprowadzenie testów
jednostkowych dla każdego z algorytmów.

## Interfejs użytkownika

### Wymienienie oraz opis wykorzystywanych bibliotek wraz z uzasadnieniem

Do wykonania Interfejsu wykorzystamy język C# z frameworkiem .NET Framework 4.8,
wykorzystując kontrolki z biblioteki System.Windows.Forms.

Biblioteka ta posiada szereg przydatnych klas oraz funkcji do tworzenia i zarządzania
komunikacją z użytkownikiem. Wykorzystanie powyższych narzędzi podyktowane jest
prostotą, wydajnością oraz umiarkowanym stopniem skomplikowalności programowania
założeń projektowych. Dodatkową zaletą jest możliwość skorzystania z gotowych
rozwiązań dostarczanych za pomocą istniejących bibliotek. Dzięki takim narzędziom
tworzenie interfejsu będzie efektywne jak i efektowne.

### Ogólny opis interfejsu, jego przeznaczenia i elementów

Projekt interfejsu będzie opierał się na kilku podstawowych założeniach projektowych,
mianowicie prostocie, przejrzystości, niewielkim czasie odpowiedzi na akcję
użytkownika oraz intuicyjności podczas pracy z nim.
Interfejs będzie składał się z takich elementów jak: pasek narzędzi, pola tekstowe do
wpisywania tekstu szukanego i tekstu do przeszukania oraz wykresu zestawiającego
wydajność poszczególnych algorytmów. Planowana jest również funkcja wczytania
danych do przeszukania z pliku. Zaprogramowane zostaną odpowiednie metody
obsługujące interakcję na poszczególne żądania użytkownika oraz prezentujące
określone wyniki poszukiwań. Dołączona zostanie dodatkowo funkcjonalność
umożliwiająca wyszukiwanie danych w określonym pliku.

# Algorytmy

## Sortowanie przez wstawianie

### Opis algorytmu

Algorytm sortowania przez wstawianie(insertion sort) przechodzi przez każdy element tablicy i porównuje je z kluczem. Jeżeli klucz i element są takie same, to algorytm zwraca jego indeks. Działa do momentu „przejścia” całej tablicy.

### Plusy algorytmu:
- Stosunkowo prosty w implementacji.

### Minusy algorytmu:
- Nieefektywny dla dużych zbiorów danych.

## Wyszukiwanie z hashowaniem

### Opis algorytmu

Wyszukiwanie z hashowaniem pozwala na szybkie znalezienie słowa w tekście, o ile użyliśmy dobrego algorytmu hashującego. Dla przykładu możemy utworzyć tablicę T dziesięcioelementową.

### Uzupełnianie tablicy

Chcąc umieścić słowo “kod”, dodajemy do siebie numery ASCII poszczególnych liter i uzyskujemy 107+111+100=318. Nasza tablica może pomieścić maksymalnie 10 elementów, dlatego na otrzymanej wartości wykonujemy operację modulo przez 10 i uzyskujemy 8. Słowo “kod” umieszczamy na ósmym miejscu tablicy.

![image](https://user-images.githubusercontent.com/57272901/169759054-14fea2ab-fab1-4ade-b972-bafdd881cfb0.png)

Następnym słowem będzie “oko”. 111+107+111=329. Reszta z dzielenia 329 przez 10 wynosi 9, więc umieszczamy na miejscu dziewiątym.

![image](https://user-images.githubusercontent.com/57272901/169759154-cf96ec62-993c-462e-8b63-469671c6b202.png)

Chcąc umieścić “pan” (112+97+110=319) zajdzie kolizja, ponieważ indeks 9 jest już zajęty przez słowo oko. W takiej sytuacji szukamy kolejnego wolnego indeksu w tablicy. Jako że 9 jest ostatnim indeksem, musimy zacząć od 0.

![image](https://user-images.githubusercontent.com/57272901/169759194-20649f0d-7b67-45ee-b806-cb818fcbac61.png)

### Wyszukiwanie

Wyszukiwanie w tablicy odbywa się z użyciem tej samej funkcji hashującej. Szukając słowa “pan” zaczniemy od indeksu 9. Program zobaczy, że nie tego szukamy, ale następny indeks (zerowy) nie jest pusty. Sprawdzając go znajdzie poszukiwane słowo.

![image](https://user-images.githubusercontent.com/57272901/169759262-40c6b169-0a5f-4db5-a87f-1a5defef7270.png)

Przy słowie “kot” (107+111+116=334) sprawdzi 4 indeks. Jest pusty, więc słowa nie ma w tablicy.

![image](https://user-images.githubusercontent.com/57272901/169759290-0613fd91-9909-46b2-8cb5-b630c37cf606.png)

Przy “dok” (100+111+107=318) sprawdzi 8 indeks. Nie będzie dopasowania, więc sprawdzi następny. Też nie znajdzie tego słowa, więc powtórzy krok. Indeks 0 również nie będzie odpowiadał. Indeks 1 natomiast jest pusty, co oznacza, że gdyby szukane słowo było w tablicy, to już byśmy je znaleźli. Słowa nie ma w tablicy.

![image](https://user-images.githubusercontent.com/57272901/169759324-640122df-a32f-4932-ad1f-6ca6bed3d7ee.png)

### Plusy algorytmu:
- Wielokrotne przeszukiwanie tego samego ciągu nie wymaga ponownego uzupełniania tablicy (dla ciągów znaków oddzielonych spacjami),
- Przy dobrej funkcji haszującej wyszukiwanie słów będzie szybkie (jeżeli funkcja maksymalnie ograniczy możliwość powtarzających się indeksów dla kolejnych słów),
- Skuteczny sposób rozwiązywania kolizji.

### Minusy algorytmu:
- Tablica słów potrzebuje dużo pamięci;
- Wprowadzenie słów do tablicy jest pracochłonne i wymaga wielu obliczeń (w szczególności, jeżeli trafimy na miejsce zajęte),
- Algorytm najlepiej sprawdza się przy wyszukiwaniu słów oddzielonych spacjami. W przypadku ciągu znaków musimy przygotować go do przeszukiwania (poszukiwany ciąg i słowa w tablicy muszą zaczynać się na tą samą literę i posiadać taką samą liczbę znaków).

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

## Metoda Knutha-Morrisa-Pratta

### Opis algorytmu
Algorytm KMP działa według zasady, że po wystąpieniu niezgodności ze wzorcem, wzorzec sam w sobie zawiera informację, gdzie rozpocząć kolejną próbę dopasowania. Oznacza to, że omija on już dopasowane znaki. Dzięki temu algorytm działa liniowo względem długości przeszukiwanego tekstu i wzorca. Występuje wtedy oszczędność czasu przeszukiwania szczególnie przy większych wzorcach.

### Plusy algorytmu:
- krótszy czas przeszukiwania
- łatwy do zrozumienia
### Minusy algorytmu:
- dłuższy czas obliczania tablicy
- istnieją wyjątki, kiedy nie jest zbyt efektywny

## Algorytm Boyera-Moore'a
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

Oczekiwany czas działania: I(p + T / p)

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

## Algorytm Rabina-Karpa
### Opis algorytmu

Algorytm Rabina-Karpa - to algorytm, który umożliwia użytkownikowi wyszukiwanie lub dopasowywanie łańcuchów poszczególnych wzorców w tekście za pomocą funkcji skrótu, czyli tak zwanego hashing-u. Jego charakterystyczny sposób działania opiera się na filtrowaniu znaków w ciągu. W początkowej fazie działania algorytmu nie przechodzi on przez każdy znak, jak to robi algorytm dopasowania ciągów naiwnych, tylko filtruje znaki, które nie pasują, a następnie przeprowadza porównanie.

Jego główna zasada działania opiera się na funkcji Hashowania czyli porównywaniu wartości ciągu przeszukiwanego z ciągiem poszukiwanym. Dopiero po zwróceniu takiej samej sumy wartości sprawdza czy ciąg jest identyczny. 

Przyjmujemy, że:

|wzorzec| = m, |tekst| = n oraz n >= m.

Funkcja mieszająca (haszująca) umożliwia bowiem obliczanie pewnej wartości (kodu) podsłowa teksti=tekst[i..i+m-1] tekstu wejściowego. Jeśli h(teksti)=h(wzorzec), to z bardzo dużym prawdopodobieństwem wzorzec występuje w tekscie na i-tym miejscu. Efektywność algorytmu wynika z możliwości szybkiego obliczenia wartości h(teksti+1), jeżeli wartość h(teksti) jest już znana.

Zakładamy, że alfabet składa się z r symboli i każdemu z nich przypisana jest wartość liczbowa (np. z tablicy znaków ASCII). Niech q będzie pewną, bardzo dużą liczbą pierwszą (np. taką, że q(r+1) nie powoduje nadmiaru). Jeśli z jest tekstem o długości m, to wówczas funkcję haszującą h definiujemy jako:

![image](https://user-images.githubusercontent.com/57272901/169762888-74ede1c0-59de-4ea3-bf8b-bbf8f995e34c.png)

### Plusy algorytmu:
- Dobrze przemyślana funkcja hashujaca może być efektywna i łatwa do implementacji,
- Znakomity w wyszukiwaniu wielowzorcowym. Jeżeli chcemy wyszukać w tekście wielokrotnie powtarzający się wzorzec, wystarczy stworzyć prostą wersję algorytmu Rabina-Karpa używającą filtru Blooma do sprawdzania czy skrót sprawdzanego podciągu jest równy skrótowi podciągu przez nas poszukiwanego.
### Minusy algorytmu:
- Istnieje znacznie więcej szybszych algorytmów dopasowujących wzorzec do podanego łańcucha znaków,
- Algorytm Rabina-Karpa jest gorszy w wyszukiwaniu pojedynczego wzorca od algorytmów takich jak Knutha-Morrisa-Pratta czy Boyer’a-Moore’a, ponieważ jest najwolniejszy w przypadku pesymistycznego ułożenia ciągu.

### Złożoność czasowa

O(N*M) jest najgorszym przypadkiem złożoności czasowej, w której cały podciąg jest równy łańcuchowi wzorca. Dzieje się tak, ponieważ sprawdzamy znak po znaku, gdy wartość skrótu jest taka sama, więc sprawdzenie każdego podciągu zajmuje O(M) czasu. Najlepsza i średnia jest złożoność czasowa O(N+M), gdzie N to długość ciągu tekstowego, a M to długość ciągu wzoru.

