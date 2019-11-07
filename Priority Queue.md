<p style="text-align: center; font-size: 125%; color: #777; border-bottom: 1px solid #eee">**Priority Queue**</p>

Die Prioritätswarteschlange ist eine FIFO dynamische abstrakte Datenstruktur auch bekannt als erweiterte queue, bei der jedem eingefügtem Element eine Schlüssel  bzw. ein ID vergeben wird, um die Reihenfolge der Elementen zu bestimmen, durch die vergebene IDs ist es möglich die Elemente mithilfe verschiedenen Operationen zu manipulieren.  
Priority queues erlauben verschiedenen Operationen so wie:

insert(), isEmpty(), pullHighest(), extractMin(), contains(), getMin() uvm.

Im Prims Algorithmus ist die priority queue als least-first-out definiert d.h. das Element mit dem kleinstem Gewicht wird zuest eingefügt und entfernt, falls mehrere Elemente gleiches kleinstes Gewicht in der queue stehen,
muss man sich entscheiden für ein Element zu entfernen und z.B. könnte das erste kleinste eingefügte Element  entfernt werden.  

Priority queues können auch als heap implementiert werden. Dafür kann die heap-Eigenschaften so definiert werden, dass die kleinsten Knoten parent werden also die Kinder haben größeren Werten.  
<img src="https://image.slidesharecdn.com/heapspriorityqueues-110321052255-phpapp01/95/heaps-priority-queues-50-728.jpg?cb=1300685007"
 style="width:500px;" alt="LaufzeitPrim"/>  
Um den Algorithmus nutzbringend  bzw. vorteilhat zu implementieren, wäre dann sinnvoll, wenn die "kleinsten" Kante klugerweise einfacher gefunden und zum  Baum hinzugefügt werden könnten und mithilfe der priority queue kann man diese performance erschaffen.  
##### Die Prims Effizienz im bezug zur Laufzeit hängt auch von der implemntierte Datenstruktur ab.  
<img src="https://images.slideplayer.com/20/5954251/slides/slide_44.jpg" style="width:700px;" alt="LaufzeitPrim"/>  
##### Algorithmus von Prim mit Prioritätswarteschlange 
<img src="https://i.stack.imgur.com/qmpMt.png" style="width:500px;" alt="PseudoWithPQ"/>  

Zeilen 1-5: Alle keys von den  Knoten-Attibut werden auf unendlich gesetzt außer  
das key von root-Attribut, dieses wird auf 0 gesetzt, damit der zuerst verarbeitet wird.  
Der Vater jedes Knoten wird auf Nil gesetzt und  die Prioritätswarteschlange wird  
initialisiert mit allen Knoten enthalten. 


Vor jede Iteration der while-Schleife Zeilen 6-11 gilt:  
1. A = {(v, v*π)  :  v ∈ V - {r} -Q}.  
2. Die Knoten, die bereits in MST sidnd, gehören zu V -Q.  
3. Für alle Knoten  v ∈ Q,  v*π != Nill , gilt v.key < oo und  
v.key ist Element einer leichten Kante (v, v*π), die v einem  
bereits gehörender MST-Knoten verbindet.


Zeile 7: Ein Knoten aus Menge Q wird entfernt .  
Zeile 8-11: Die for-Schleife aktualisiert für alle Knoten v  
die Atributte key und  π. Sie sind mit u benachbart aber gehören dem Baum nicht.  

Quelle:
https://cs.slu.edu/~holdener/fall2018/csci3100/slides/csci3100_day24.pdf   letzter Besuch: 05.11.2019  
"Priority queues with update and finding minimum spanning trees", Information Processing Letters, 4 Johnson, Donald B. (December 1975),  (3): Seite: 53–57  
Algorithmen  - Eine Einführung 4. Auflage (Thomas H. Cormen ,  Charles E. Leiserson, Ronald Rivest, Clifford Stein  - 2013 Oldenbourg Wissenschaftsverlag GmbH) Seite: 645-647
