<p style="text-align: center; font-size: 125%; color: #777; border-bottom: 1px solid #eee">**Algorithmus von Joseph B. Kruskal zur Berechnung von MCST**</p>

[Jen]
Historisch:
 Der Algorithmus von Kruskal stammt vom US-Amerikanischen Statistiker und Mathematiker Joseph Bernard
Kruskal Jr. (29.1.1928 – 19.09.2010). Kruskal hat diesen Algorithmus im Jahr 1956 in seinen Bericht „On the shortest
spanning subtree of a graph and the traveling salesman problem“ als Artikel in der Zeitung  "Proceedings of the American Mathematical Society
Vol. 7" des Vereins der amerikanischer Mathematikern  veröffentlicht.

Beschreibung, Idee, Ziel:
Sein Algorithmus erstellt für einen ungerichteten Graph G, welcher von zusammenhängenden Knoten und gewichteten Kanten gebildet ist, einen Wald aus einzelnem Knoten bestehenden Bäumen.  Der gegliederte Greedy-Algorithmus erfüllt seinen Zweck indem er alle Knoten  des Graphen durch die geringsten gewichteten Kanten vebindet ohne Zyklen zu bilden. Dadurch entsteht ein sogenannten minimal spannenden Baum. 

Vorgehensweise:


 
Sein Algorithmus ermöglicht uns einen zusammenhängenden Graphen einfacher darzustellen. In der Graph muss
man den geringsten Wert markieren. Nachdem man den geringsten Wert markiert hat, markiert man den
nächsten geringsten Wert. Diesen Schema wiederholen wir bis alle Knoten verbunden sind aber kein Zyklus
entsteht. [Jen] 

Quelle:
Algorithmische Graphentheorie 4.Auflage Volker Turau, Christopher Weyer   (2015 Walther De Gruyter GmbH)



**<span style="color: yellow; background-color: #555; padding: 3px; border-radius: 5px">TODO</span>**
