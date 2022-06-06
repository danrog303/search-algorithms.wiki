## Wyszukiwanie z hashowaniem
### Implementacja
> Implementację tego algorytmu można znaleźć w repozytorium GitHub, pod linkiem [HashSearch.cs](https://github.com/danrog303/search-algorithms/blob/main/src/SearchAlgorithms.Core/Algorithms/HashSearch.cs). Kod źródłowy zawiera komentarze, które umożliwiają łatwiejsze zinterpretowanie działania kodu.

**Algorytm działa poprawnie dla:**  
- znaków niestandardowych, na przykład polskich znaków
- łańcuchów o długości do 2147483648 (rozmiar zmiennej typu Int32)

**Algorytm nie działa poprawnie dla:**  
- _nie wykryto przypadków nieprawidłowego działania algorytmu_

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