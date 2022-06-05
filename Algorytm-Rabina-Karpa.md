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
Najgorszym możliwym przypadkiem w kontekście złożoności czasowej jest sytuacja, w której podciąg jest równy łańcuchowi wzorca (wszystkie znaki wzorca i tekstu są takie same ). Wtedy złożoność czasowa wynosi O ( N * M ), ponieważ kolejno sprawdzany jest znak po znaku.  

Przykład : pat[] = “AAA” oraz txt[] = “AAAAAAA”. 

Średni i najlepszy czas działania algorytmu Rabina-Karpa wynosi O (N + M) gdzie N to długość ciągu tekstowego, a M to długość ciągu wzoru.    

