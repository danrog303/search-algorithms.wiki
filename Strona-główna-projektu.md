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
