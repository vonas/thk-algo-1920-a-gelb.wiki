<p style="text-align: left; font-size: 125%; color: #777; border-bottom: 1px solid #eee">**Graph (ADT)**</p>

Ein Graph ist ein abstrakter Datentyp in der Graphentheorie, der aus einer endlichen Menge von **Knoten** und **Kanten** (Verbindungen zweier Knoten) besteht.

Graphen verfügen über verschiedene Eigenschaften und werden u.a. unterteilt in *gerichtet/ungerichtet*, *ungewichtet/gewichtet*, *zussamenhängend/nicht-zusammenhängend* und *zyklisch/azyklisch*.

Bei einem *gerichteten Graphen* zeigen die Kanten in eine Richtung (->), wobei die Kanten eines *ungerichteten Graphen* ohne Pfeile dargestellt werden jedoch immer bidirektional sind.<br>
Die Kanten eines *gewichteten Graphen* verfügen wie der Name schon sagt über ein Gewicht (Wert/Kosten).<br>
Bei einem *zusammenhängenden Graphen* sind alle Knoten verbunden, es gibt also keine isolierten Knoten oder mehrere, isolierte Bäume.<br>
Ein *azyklischer Graph* besitzt keine Zykel (Kreise).

Durch diese Verschiedenheiten wird es schwierig eine allgemeine Datenstruktur für Graphen zu entwicklen, die alle Knoten verschiedenen Graphen einfach durchlaufen lässt.  
Auf diesem Grund versucht man die gemeinsame Eigenschaften der verschiedenen Graphen als Abstrakte Klasse zu bilden und so entsteht  den Abstrakter Datentyp (Graph).  
 
Ein gerichteter oder ungerichteter Graph G=(V,E) kann durch Adjazenzliste oder Adjazenzmatrix dargestellt werden.  


**<span style="color: pink; background-color: #555; padding: 3px; border-radius: 5px">NOTE</span>**

<br />

---

* Was sind die relevanten Fakten die man über Ihr Thema wissen sollte?
* Welche Konzepte müssen verstanden sein?
* Themenspezifisch relevante Lernziele
