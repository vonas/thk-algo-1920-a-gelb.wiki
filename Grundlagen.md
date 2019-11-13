<p style="text-align: center; font-size: 125%; color: #777; border-bottom: 1px solid #eee">**Minmal spannende Bäume**</p>

Nein, unser Thema handelt nicht davon einem Baum beim wachsen zuzusehen, was übrigens wirklich nur minimal spannend wäre, sondern dabei einen Graphen (aus der Graphentheorie/Mathematik) so umzuformen dass nurmehr ein Baum übrig bleibt der zwar immer noch alle Knoten enthält, aber nur die Kanten beinhaltet welche in der Summe das kleinste zu erreichende Gewicht bilden.

<p>
Ein "Spannbaum" eines ungerichteten Graphen ist ein Baum welcher alle anfänglich vorhandenen Knoten enthält. Wichtig hierbei ist, dass der resultierende Graph ein _Baum_ ist, das heißt es darf keine Zyklen/Schleifen geben bzw. zwei Knoten dürfen nicht auf mehr als einem Weg miteinander verbunden sein. Desweiteren gilt diese Definition nur für ungerichtete Graphen, wobei Knoten immer in beide Richtungen passierbar sind.<br />
Darüber hinaus lässt sich bei einem Graphen dessen Kanten _gewichtet_ sind ein minimaler Spannbaum (englisch: minimum spanning tree, MST) bestimmen. Dabei greift immer noch obige Definition, allerdings ist, wie bereits in der Einleitung und in vorangehendem Abschnitt beschrieben, die Summe aller Gewicht des Spannbaums _minimal_.<br />
</p>

<p>
In den beiden nachfolgenden Abbildungen seht Ihr zwei Beispiele welche die beiden Definitionen veranschaulichen sollen. Die blauen Kreise sind hierbei die Knoten welche eine Zahl zur Identifizierung enthalten und die Linien die Kanten die jeweils zwei Knoten verbinden. Die Zahl an einer Kante stellt hierbei das Gewicht der jeweiligen Kante dar. Grüne Kanten sind Teil des Spannbaums, Graue sind außen vorgelassen:
</p>

<table style="margin: 0 auto; border: none; font-family: serif">
<tr>
<td style="border: none; text-align: center">
<div style="max-width: 100ex">
<img style="padding: 1em" alt="Abb. 1" src="https://git.gm.fh-koeln.de/ALGO_2019_2020/A_Gelb_ALGO1920/wiki/_blob/spanning-tree.png"></img>
<div style="padding: 0 5em; text-align: center">**Abb. 1**:  Ein Spannbaum eines Graphen</div>
</div>
</td>
<td style="border: none; text-align: center">
<div style="max-width: 100ex">
<img style="padding: 1em" alt="Abb. 2" src="https://git.gm.fh-koeln.de/ALGO_2019_2020/A_Gelb_ALGO1920/wiki/_blob/minimal-spanning-tree.png"></img>
<div style="padding: 0 5em; text-align: center">**Abb. 2**: Minimaler Spannbaum eines Graphen</div>
</div>
</td>
</tr>
</table>

<br />
<p>
Wenn man die beiden Abbildungen genau betrachtet fällt einem vielleicht auf dass es eine Abhängigkeit zwischen der Anzahl der Knoten und der Anzahl der Kanten gibt. Um nämlich `n` Knoten miteinander zu verbinden braucht man genau `n-1` Kanten.
</p>
<p>
In den meisten Fällen kann man davon ausgehen dass es für einen gewichteten, ungerichteten Graphen auch nur einen bestimmten Spannbaum gibt welcher die Bedingungen erfüllt, allerdings kann es auch sein dass es mehrere Möglichkeiten gibt und man sich zwischen mehreren Lösungen entscheiden kann. Nehmen wir zum Beispiel den Graphen aus **<span style="font-family: serif">Abb. 2</span>**: Wenn die Kante mit dem Gewicht `17`, welche die Knoten `1` und `2` verbindet, zu einer Kante mit Gewicht `15` würde, dann gäbe es zwei Möglichkeiten den Knoten `1` mit dem Teilgraphen mit den Knoten `0`, `3` und `2` zu verbinden. Einmal wie es oben gezeigt ist, und einmal über die eben geänderte Kante.
</p>

<br />
<p style="text-align: center; font-size: 125%; color: #777; border-bottom: 1px solid #eee">**Algorithmen**</p>

Die Algorithmen zur Bestimmung minimale Spannbäume die wir behandeln sind **Kruskal** und **Prim**.

<p>
Kruskal arbeitet ***kantenbasiert***. Es durchläuft die Kanten in der Reihenfolge aufsteigender Kantengewichte und wählt jede Kante, die mit allen zuvor gewählten Kanten keinen Kreis schließt.<br>
Um zu ermitteln ob eine Kante einen Kreis schließt, wird intern eine Union Find Datenstruktur verwendet.
</p>


<p>
Prim hingegen arbeitet ***knotenbasiert***. Zuerst wird für den zu erzeugenden minimalen Spammbaum **T** ein Wurzelknoten bestimmt, welcher der Startpunkt des Algorithmus ist.<br>
Bei jedem Schritt wird die günstigste der in **T** vorhandenen Knoten ausgehenden Kanten ausgewählt, die einen Knoten verbindet der noch nicht in **T** enthalten ist.<br>
Das wird wiederholt bis **T** alle Knoten enthält.
</p>

Bei beiden Algorithmen handelt es sich um Greedy Algorithmen.<br>
Greedy Algorithmen zeichnen sich dadurch aus, dass sie anstatt jede Möglichkeit einzeln zu testen, die zum Zeitpunkt der Wahl beste Entscheidung treffen.<br>
Dadurch schaffen sie es bei komplexen Problemen eine Lösung in endlicher Zeit zu liefern.<br>
Jedoch berechnen Sie wegen dieser Vorgehensweise jeweils nur ein lokales Optimum, welches nicht unbedingt die global beste Lösung sein muss.
<br />

<p style=" font-size: 125%; color: #777; border-bottom: 1px solid #eee">**Anwendungsfälle**</p>
Minimale Spannbäume finden u.a. praktische Anwendung beim Entwurf von Netzwerken und Schienenplänen.

<table style="margin: 0 auto; border: none; font-family: serif">
<tr>
<td style="border: none; text-align: center">
<div style="max-width: 100ex">
<img style="padding: 1em" alt="Abb. 1" src="https://git.gm.fh-koeln.de/ALGO_2019_2020/A_Gelb_ALGO1920/raw/master/docs/wiki/prim/map.png"></img>
<div style="padding: 0 5em; text-align: center">**Abb. 1**: Beispiel eines Netzwerks minimaler Länge anhand der Verbindung von Terminals zwischen allen Landeshauptstädten von Amerika (damals 48).<br />(Prim, 1957, S. 2)</div>
</div>
</td>
</tr>
</table>

<br />

<table style="margin: 0 auto 0 auto; border-right: none; background-color: rgb(0, 0, 0, 0.01)">
<tr>
<td style="border: none; padding: 0">
[
<div style="font-size: 80%; padding: 0.25em">
<span style="font-size: 125%; padding: 0 0.25em 0 0.25em">→</span>&nbsp;Praktische Relevanz & Beispiele&nbsp;
</div>
](../Praktische Relevanz & Beispiele)
</td>
</tr>
</table>

<br />

---

* Grundlagen aufbereitet?
* Bezug zur Primärliteratur?
* Geben Sie sich nicht mit einer einzigen Quelle zufrieden, suchen und vergleichen Sie (zu Ihrem eigenen Verständnis) mehrere Quellen.
* Geben Sie diese in einer Literaturliste an. Sofern Sie sich in Ihrer Dokumentation direkt darauf beziehen, geben Sie diese zusätzlich im Literaturverzeichnis an.
* Weiterführende Literatur?
