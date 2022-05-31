## Wstęp

Projekt ma na celu zaprezentowanie i porównanie sześciu algorytmów wyszukiwania podłańcuchów tekstu. Algorytmy będące przedmiotem porównania umożliwiają odnalezienie wszystkich wystąpień pewnego napisu w pewnym innym napisie.

W trakcie rozwoju projektu zostały zaimplementowane następujące algorytmy:
- sortowanie przez wstawianie
- wyszukiwanie z hashowaniem
- wyszukiwanie w drzewie binarnym
- metoda Knutha-Morrisa-Pratta
- algorytm Boyera Moore’a
- algorytm Rabina-Karpa

Stworzony przez nas kod źródłowy jest bardzo łatwy do rozbudowy, dzięki czemu w każdej chwili możliwym jest, aby zaimplementować nowy algorytm.

Ponadto, do wizualizacji rezultatów działania algorytmów zostały przygotowane dwa interfejsy użytkownika - interfejs tekstowy oraz interfejs graficzny (aplikacja okienkowa). Nad poprawnością działania kodu źródłowego działają testy jednostkowe, których działanie zostało opisane szerzej w następnym rozdziałach.

## Założenia projektowe

Podczas rozwoju projektu głównym celem było utrzymanie kodu o możliwie jak najlepszej jakości oraz trzymanie się poprawnych praktyk programistycznych. Dołożyliśmy wszelkich starań, aby kod nie łamał [oficjalnych wskazówek Microsoftu](https://docs.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions) dotyczących dobrych praktyk programowania w języku C#.

Stworzony przez nas kod źródłowy stara się przewidzieć wszelkie przypadki krytyczne, dzięki czemu zawsze mamy pewność, co dokładnie wydarzy się po wprowadzeniu pewnych danych.