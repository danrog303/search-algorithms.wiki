## Metoda Knutha-Morrisa-Pratta

### Opis algorytmu
Algorytm KMP działa według zasady, że po wystąpieniu niezgodności ze wzorcem, wzorzec sam w sobie zawiera informację, gdzie rozpocząć kolejną próbę dopasowania. Oznacza to, że omija on już dopasowane znaki. Dzięki temu algorytm działa liniowo względem długości przeszukiwanego tekstu i wzorca. Występuje wtedy oszczędność czasu przeszukiwania szczególnie przy większych wzorcach.

### Plusy algorytmu:
- krótszy czas przeszukiwania
- łatwy do zrozumienia
### Minusy algorytmu:
- dłuższy czas obliczania tablicy
- istnieją wyjątki, kiedy nie jest zbyt efektywny
