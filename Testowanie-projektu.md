### Informacje na temat testów kodu źródłowego
Kod źródłowy z podprojektu **SearchAlgorithms.Core** jest testowany przez testy jednostkowe znajdujące się w podprojekcie **SearchAlgorithms.UnitTests**. Testy jednostkowe starają się przewidzieć każdy możliwy przypadek brzegowy i wykryć każde możliwe potencjalne nieprawidłowe działanie kodu. W repozytorium został wdrożony mechanizm **Github Actions**, którego użycie przeciwdziała dodaniu do repozytorium kodu, który nie przechodzi testów jednostkowych.

### Informacje na temat testowania interfejsu
Interfejs (graficzny oraz konsolowy) został przetestowany w sposób manualny. Nie przewiduje się tworzenia testów algorytmicznych dla interfejsu.

### Informacje na temat testowania algorytmów
Oprócz zaimplementowania szeregu szczegółowych testów jednostkowych, algorytmy są testowane jeszcze na dwa dodatkowe sposoby
- przy użyciu przestrzeni nazw **SearchAlgorithms.Core.Testing.Timers** mierzony jest czas wykonywania algorytmów; czas jest podawany nie w milisekundach, ale w _jednostkach referencyjnych pomiaru_ - jedna _referencyjna jednostka pomiaru_ odpowiada czasowi obliczenia 4500 liczb pierwszych i powinna być zbliżona na każdym komputerze.
- przy użyciu przestrzeni nazw **SearchAlgorithms.Core.Testing.Validators** sprawdzane jest, czy algorytm na pewno zwrócił poprawne wyniki (test jest realizowany poprzez porównanie zwróconych danych z danymi zwróconymi przez algorytm, o którym z góry wiadomo, że na pewno zawsze zwraca poprawne dane).

### Status  
![CI Badge](https://github.com/danrog303/search-algorithms/actions/workflows/ci.yml/badge.svg)  
Powyżej znajduje się odznaka statusu ciągłej integracji. Jeśli wyświetla ona napis `passing`, oznacza to, że ostatnio dodany kod źródłowy prawidłowo się kompiluje oraz żaden test jednostkowy nie wykrył nieprawidłowości. Jeśli odznaka wyświetla napis `failing`, oznacza to że musiał nastąpić jakiś krytyczny błąd w konfiguracji repozytorium. W normalnym wypadku odznaka nigdy nie powinna wskazać statusu `failing`, gdyż ewentualne nieprawidłowości powinny być wykrywane już na etapie zgłaszania pull requestów. 