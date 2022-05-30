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

