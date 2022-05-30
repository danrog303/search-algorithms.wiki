### Informacje na temat testów algorytmicznych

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

### Status  
![CI Badge](https://github.com/danrog303/search-algorithms/actions/workflows/ci.yml/badge.svg)  
Powyżej znajduje się odznaka statusu ciągłej integracji. Jeśli wyświetla ona napis `passing`, oznacza to, że ostatnio dodany kod źródłowy prawidłowo się kompiluje oraz żaden test jednostkowy nie wykrył nieprawidłowości. Jeśli odznaka wyświetla napis `failing`, oznacza to że musiał nastąpić jakiś krytyczny błąd w konfiguracji repozytorium. W normalnym wypadku odznaka nigdy nie powinna wskazać statusu `failing`, gdyż ewentualne nieprawidłowości powinny być wykrywane już na etapie zgłaszania pull requestów. 