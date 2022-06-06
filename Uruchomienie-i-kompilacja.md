## Jak uruchomić projekt?

### Kompilacja przy użyciu Visual Studio 2019 (lub w wersji wyższej)
Najpierw należy pobrać kod źródłowy i uruchomić w programie Visual Studio plik **src/SearchAlgorithms.sln**.  
Na górnej belce programu Visual Studio powinna pojawić się możliwość wyboru dwóch projektów. Projekt Core zawiera interfejs tekstowy (terminalowy), natomiast projekt Interface to pełne graficzne środowisko użytkownika. Po kliknięciu zielonego przycisku rozpocznij kod źródłowy zostanie skompilowany, a program powinien zostać uruchomiony.  
![obraz](https://user-images.githubusercontent.com/32397526/172070313-3f360753-8fd1-4698-974a-49b38570f036.png)


### Kompilacja przy użyciu wiersza poleceń 
Aby skompilować projekt bez użycia Visual Studio należy zainstalować dwa programy: **Nuget** oraz **MSBuild**. Można je pobrać z oficjalnych stron producenta, a jeśli na komputerze jest zainstalowane Visual Studio, to programy te powinny być już zainstalowane na komputerze. **Nuget** odpowiada za pobieranie i synchronizowanie wersji wszystkich niezbędnych bibliotek, natomiast **MSBuild** to konsolowe narzędzie umożliwiające kompilację projektów **.NET Framework**.
```
$ cd search-algorithms/src
$ nuget restore
$ msbuild.exe
```

### Używając prekompilowanych paczek
Pod adresem https://github.com/danrog303/search-algorithms/releases można znaleźć gotowe, skompilowane pliki exe. Wystarczy je uruchomić, aby móc skorzystać ze wszystkich funkcji projektu. Przed uruchomieniem należy zainstalować **.NET Framework 4.8**. Pakiet ten można znaleźć na oficjalnej stronie wydawcy (Microsoftu).