<p style="text-align: center; font-size: 125%; color: #777; border-bottom: 1px solid #eee">**Graph (Abstrakter Datentyp)**</p>

Ein Graph ist ein abstrakter Datentyp in der Graphentheorie, der aus einer endlichen Menge von **Knoten** und **Kanten** (Verbindungen zweier Knoten) besteht.

Graphen verfügen über verschiedene Eigenschaften und werden u.a. unterteilt in *gerichtet/ungerichtet*, *ungewichtet/gewichtet*, *zussamenhängend/nicht-zusammenhängend* und *zyklisch/azyklisch*.

Bei einem *gerichteten Graphen* zeigen die Kanten in eine Richtung (->), wobei die Kanten eines *ungerichteten Graphen* ohne Pfeile dargestellt werden, somit also immer bidirektional sind.<br>
Die Kanten eines *gewichteten Graphen* verfügen wie der Name schon sagt über ein Gewicht (Wert/Kosten).<br>
Bei einem *zusammenhängenden Graphen* sind alle Knoten verbunden, es gibt also keine isolierten Knoten oder mehrere, isolierte Bäume.<br>
Ein *azyklischer Graph* besitzt keine Zykel (Kreise).

Durch diese Verschiedenheiten wird es schwierig eine allgemeine Datenstruktur für Graphen zu entwicklen, die alle Knoten verschiedenen Graphen einfach durchlaufen lässt.  
Auf diesem Grund versucht man die gemeinsame Eigenschaften der verschiedenen Graphen als Abstrakte Klasse zu bilden und so entsteht  den Abstrakter Datentyp (Graph). 

 
Ein Graph lässt sich durch eine Adjazenzliste oder Adjazenzmatrix darstellen.

Bei einer Adjazenzliste gibt es für jeden Knoten eine Liste mit ausgehenden Kanten.<br>
Die Adjazenzmatrix besitzt für jeden Knoten eine Zeile und eine Spalte. Besteht eine Verbindung zu einem Knoten wird in der jeweiligen Stelle eine 1 eingetragen oder das Gewicht bei gewichteten Graphen.


<br />

<table style="margin: 0 auto 0 auto; border-right: none; background-color: rgb(0, 0, 0, 0.01)">
<tr>
<td style="border: none; padding: 0">
[
<div style="font-size: 80%; padding: 0.25em">
<span style="font-size: 125%; padding: 0 0.25em 0 0.25em">→</span>&nbsp;ADT Priortiy Queue&nbsp;
</div>
](../Priortiy Queue)
</td>
</tr>
</table>

---

* Was sind die relevanten Fakten die man über Ihr Thema wissen sollte?
* Welche Konzepte müssen verstanden sein?
* Themenspezifisch relevante Lernziele
