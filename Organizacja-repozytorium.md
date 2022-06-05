## Opis organizacji repozytorium

W celu zwiększenia przejrzystości oraz ułatwienia zarządzania projektem, kod źródłowy projektu został podzielony na trzy mniejsze podprojekty. Wewnątrz nich wydzielono kolejne podfoldery (przestrzenie nazw). Poniżej znajduje się opis katalogów wchodzących w skład projektu.

- **SearchAlgorithms.Core**  
Podprojekt przechowujący główną mechanikę działania projektu. To tutaj znajdują się implementacje algorytmów oraz cały kod odpowiadający za logikę działania projektu.  Znajduje się tutaj też prosty interfejs tekstowy, który pozwala na przetestowanie algorytmów na przykład w sytuacji, gdy niemożliwe jest skorzystanie z aplikacji okienkowej.
  - **SearchAlgorithms.Core.Algorithms**  
  Przestrzeń nazw przechowująca implementacje algorytmów wyszukiwania.
  - **SearchAlgorithms.Core.Utils**  
  Przestrzeń nazw przechowująca klasy pomocnicze (utility classes).
  - **SearchAlgorithms.Core.Testing**  
  Przestrzeń nazw przechowująca kod odpowiedzialny za testowanie algorytmów, ale niebędący testami jednostkowymi (te należą do osobnego podprojektu opisanego poniżej).  
    - **SearchAlgorithms.Core.Testing.Timers**  
    Przestrzeń nazw przechowująca kod odpowiedzialny za pomiar czasu wykonania algorytmów.
    - **SearchAlgorithms.Core.Testing.Validators**  
    Przestrzeń nazw przechowująca kod odpowiedzialny za walidację algorytmów (sprawdzanie czy zwróciły poprawne dane).
  
- **SearchAlgorithms.Interface**  
Podprojekt przechowjący graficzny interfejs użytkownika.

- **SearchAlgorithms.UnitTests**  
Podprojekt przechowujący testy jednostkowe. Projekt SearchAlgorithms.UnitTests zawiera taką samą strukturę katalogów, co projekt SearchAlgorithms.Core. Katalogi te przechowują testy jednostkowe dla kodu znajdującego się w SearchAlgorithms.Core.