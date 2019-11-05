<p style="text-align: center; font-size: 125%; color: #777; border-bottom: 1px solid #eee">**Algorithmus von Joseph B. Kruskal zur Berechnung von MCST**</p>

Der Algorithmus von Kruskal stammt vom US-Amerikanischen Statistiker und Mathematiker Joseph Bernard
Kruskal Jr. (29.1.1928 – 19.09.2010). Kruskal hat diesen Algorithmus im Jahr 1956 in seinen Bericht „On the shortest
spanning subtree of a graph and the traveling salesman problem“ als Artikel in der Zeitung  "Proceedings of the American Mathematical Society
Vol. 7" des Vereins der amerikanischer Mathematikern  veröffentlicht.

  
Sein Algorithmus erstellt für einen ungerichteten Graph G, welcher von zusammenhängenden Knoten und gewichteten Kanten gebildet ist, einen Menge Wald aus einzelnem Knoten bestehenden Menge Bäumen. Also disjunkte Bäume.  Der gegliederte Greedy-Algorithmus erfüllt seinen Zweck indem er alle Knoten  des Graphen durch die geringsten gewichteten Kanten vebindet ohne Zyklen zu bilden. Dadurch entsteht ein so genannten minimal spannenden Baum. 

  
Nachdem die gewichtete Kanten des Graphen aufsteigend sortiert sind, werden sie in einer Warteschlange eingefügt. Eine Kante ist immer zu zwei Bäume zugewiesen. Der Algorithmus fängt an, die Warteschlange abzuarbeiten in dem er schrittweise eine Kante entfernt und zum Graph hinzugefügt wird,  dies verenigt zwei Bäume aus dem Graph und verringert die Anzahl der Baüme im Wald.  


Sobald diese hinzugefügte Kante zu zwei verschiedene Bäume gehört wird sie verwendet, sonst wird die Kante verworfen. Dadurch kann man feststellen, dass kein Zyklus im Graph gebildet wird. Diese Iteration läuft so lange die Warteschlange noch Kanten enthält oder die Anzahl der Bäume im Graph G gleich 1 ist.
D.h. es entsteht am Ende des Prozesses  einen MCST.   

Anwendungsbeispiel, Implementierung, Pseudo-Code

Quelle:  
"Proceedings of the American Mathematical Society Vol. 7" , No. 1 (Feb., 1956), Seiten. 48-50 
Algorithmische Graphentheorie 4.Auflage (Volker Turau, Christopher Weyer - 2015 Walther De Gruyter GmbH)
Algorithmen  - Eine Einführung 4. Auflage (Thomas H. Cormen ,  Charles E. Leiserson, Ronald Rivest, Clifford Stein  - 2013 Oldenbourg Wissenschaftsverlag GmbH)
https://www-m9.ma.tum.de/graph-algorithms/mst-kruskal/index_de.html  -  letzer Besuch: 01.11.2019 18:00

**<span style="color: yellow; background-color: #555; padding: 3px; border-radius: 5px">TODO</span>**

![kruskal1](kruskal1.png)

![kruskal2](kruskal2.png)

![kruskal3](kruskal3.png)

![kruskal4](kruskal4.png)

![kruskal5](kruskal5.png)

![kruskal6](kruskal6.png)

![kruskal7](kruskal7.png)
