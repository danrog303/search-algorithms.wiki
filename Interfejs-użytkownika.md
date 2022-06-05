## Wykorzystywane technologie.
Do wykonania interfejsu graficznego oraz konsolowego został wykorzystany język C# z frameworkiem .NET Framework 4.8. Aplikacja graficzna została zbudowana przy użyciu biblioteki WindowsForms.

Biblioteka WindowsForms posiada szereg przydatnych klas oraz funkcji do tworzenia i zarządzania
komunikacją z użytkownikiem. Wykorzystanie powyższych narzędzi podyktowane jest
prostotą, wydajnością oraz umiarkowanym stopniem skomplikowalności programowania. 
Dodatkową zaletą jest możliwość skorzystania z gotowych
rozwiązań dostarczanych za pomocą istniejących bibliotek uzupełniających. Dzięki takim narzędziom
tworzenie interfejsu jest zarówno efektywne, jak i efektowne.

## Interfejs konsolowy
Interfejs konsolowy jest realizowany przez projekt **SearchAlgorithms.Core**. Dzięki zaimplementowaniu interfejsu tekstowego, nasza aplikacja jest możliwa do uruchomienia na każdym systemie operacyjnym Windows, nawet na **Windows Server** bez środowiska graficznego. Jego wygląd i wszystkie funkcje są widoczne na poniższym zrzucie ekranu.

![obraz](https://user-images.githubusercontent.com/32397526/172070629-71dae950-c51c-4e58-9e96-a8bd86bdff8f.png)

Interfejs tekstowy wczytuje od użytkownika dwie wartości i wykonuje na nich wszystkie znane algorytmy wyszukiwania. Jako rezultat wyświetlana jest lista zwróconych indeksów, czas wykonania oraz informacja o poprawności zwróconych danych. 

## Interfejs graficzny
Interfejs konsolowy jest realizowany przez projekt **SearchAlgorithms.Interface**. 
![obraz](https://user-images.githubusercontent.com/32397526/172070673-52d9be43-18ed-4683-abc4-efe9f5cc4f7c.png)
Funkcjonalności interfejsu to: 
- możliwość wpisania tekstu szukanego oraz źródłowego
- możliwość wczytania tekstu źródłowego z pliku
- monitorowanie o ewentualnych błędach
- wyświetlanie czasu wykonania oraz indeksów zwróconych przez poszczególne algorytmy