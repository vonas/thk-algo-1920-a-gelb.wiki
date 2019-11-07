# Priority Queue

Die Prioritätswarteschlange ist eine FIFO dynamische abstrakte Datenstruktur auch bekannt als erweiterte queue, bei der jedem eingefügtem Element eine Schlüssel  bzw. ein ID vergeben wird, um die Reihenfolge der Elementen zu bestimmen, durch die vergebene IDs ist es möglich die Elemente mithilfe verschiedenen Operationen zu manipulieren.  
Priority queues erlauben verschiedenen Operationen so wie:

insert(), isEmpty(), pullHighest(), extractMin(), contains(), getMin() uvm.

Im Prims Algorithmus ist die priority queue als least-first-out definiert d.h. das Element mit dem kleinstem Gewicht wird zuest eingefügt und entfernt, falls mehrere Elemente gleiches kleinstes Gewicht in der queue stehen,
muss man sich entscheiden für ein Element zu entfernen und z.B. könnte das erste kleinste eingefügte Element  entfernt werden.  

Priority queues können auch als heap implementiert werden. Dafür kann die heap-Eigenschaften so definiert werden, dass die kleinsten Knoten parent werden also die Kinder haben größeren Werten.  
root--> 2, left--> 5, right--> 8  

Um den Algorithmus nutzbringend  bzw. vorteilhat zu implementieren, wäre dann sinnvoll, wenn die "kleinsten" Kante klugerweise einfacher gefunden und zum  Baum hinzugefügt werden könnten und mithilfe der priority queue kann man diese performance erschaffen.

Die Prims Effizienz im bezug zur Laufzeit hängt auch von der implemntierte Datenstruktur ab.

|  Datenstruktur  |  gesamte Laufzeit  | 
| --------|---------|
| Adjazenzmatrix | O[abs(V)^2]  |
| Tuesday | chicken |
| Tuesday | chicken |


Quelle:
https://cs.slu.edu/~holdener/fall2018/csci3100/slides/csci3100_day24.pdf   letzter Besuch: 05.11.2019
