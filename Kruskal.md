<p>
Kruskal arbeitet ***kantenbasiert***. Es durchläuft die Kanten in der Reihenfolge aufsteigender Kantengewichte und wählt jede Kante, die mit allen zuvor gewählten Kanten keinen Kreis schließt.<br>
Um zu ermitteln ob eine Kante einen Kreis schließt, wird intern eine Union Find Datenstruktur verwendet.
</p>

---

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

<img src="https://git.gm.fh-koeln.de/ALGO_2019_2020/A_Gelb_ALGO1920/wiki/_blob/kruskal1.png" style="width:500px;" alt="kruskal1"/>

Das hier ist unser Graph. Um den Algorithmus von Kruskal anzuwenden müssen wir von den niedrigsten Gewicht anfangen.
 Also hier ist es zum Beispiel der Gewicht 2. Dieser Gewicht kommt von Knoten C und ist verbunden mit der Knoten D.

<img src="https://git.gm.fh-koeln.de/ALGO_2019_2020/A_Gelb_ALGO1920/wiki/_blob/kruskal2.png" style="width:500px;" alt="kruskal2"/>

Wir markieren nun alle zweien. Die nächste zwei geht von Knoten G zu H. Jetzt haben wir alle zweien Markiert.

<img src="https://git.gm.fh-koeln.de/ALGO_2019_2020/A_Gelb_ALGO1920/wiki/_blob/kruskal3.png" style="width:500px;" alt="kruskal3"/>

Wir sind aber noch nicht fertig. Wir müssen jetzt ein Gewicht höher gehen. Jetzt Markieren wir alle Gewichte die den Wert 3 besitzen.

<img src="https://git.gm.fh-koeln.de/ALGO_2019_2020/A_Gelb_ALGO1920/wiki/_blob/kruskal5.png" style="width:500px;" alt="kruskal5"/>

Jetzt müssen wir den Gewicht 4 markieren. Aber Vorsicht, F zu G darf man Markieren aber nicht den Gewicht von den Knoten A und B. 
Der Grund ist: es darf kein Zyklus ergeben.

<img src="https://git.gm.fh-koeln.de/ALGO_2019_2020/A_Gelb_ALGO1920/wiki/_blob/kruskal6.png" style="width:500px;" alt="kruskal6"/>

Wir gehen jetzt noch ein Wert höher, den Wert Fünf. Wir markieren die Knoten D zu G und G zu E. 
Den Knoten D zu A können wir nicht markieren, da es sonst ein Zyklus ergibt.
Mehr können wir nicht markieren, da wir alle markiert haben ohne ein Zyklus zu kriegen. 

<img src="https://git.gm.fh-koeln.de/ALGO_2019_2020/A_Gelb_ALGO1920/wiki/_blob/kruskal7.png" style="width:500px;" alt="kruskal7"/>

Hier ist unser Teilgraph. Das sind alle Knoten die wir für diesen Algorithmus gefunden haben.

<table style="margin: 0 auto 0 auto; border-right: none; background-color: rgb(0, 0, 0, 0.01)">
<tr>
<td style="border: none; padding: 0">
[
<div style="font-size: 80%; padding: 0.25em">
<span style="font-size: 125%; padding: 0 0.25em 0 0.25em">→</span>&nbsp;ADT Graph&nbsp;
</div>
](../Graph)
</td>
</tr>
</table>
