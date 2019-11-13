<p style="text-align: center; font-size: 125%; color: #777; border-bottom: 1px solid #eee">**Einleitung**</p>

Willkommen auf der Wiki-Seite des Themas "MCST - Minimum-Cost Spanning Trees"!

Unser Team hat sich im Rahmen des Praktikums mit der Bestimmung sogenannter "minimal spannender Bäume" auseinandergesetzt. Dabei geht es darum eine Verbindung zwischen allen Knotenpunkten eines Graphen zu finden, welche die Kosten insgesamt minimal hält. Mit Kosten sind dabei die Summe aller Gewichte der jeweils verwendeten Verbindungen gemeint. Zu einer ausführlicheren und konkreteren Erklärung mit Beispielen kommen wir im späteren Teil dieser Dokumentation.

Dieses Problem ist bereits seit einigen Jahrhunderten bekannt, vor allem aber nimmt es im Rahmen der Globalisierung immer mehr Bedeutung an, da eine effiziente Nutzung von Ressourcen im Zeitalter des Reisens, Transports und erhöhtem Grad der Kommunikation unabdingbar ist.

Im Konkreten gehen wir auf die Entdeckungen und Entwicklungen der beiden Mathematiker Robert C. Prim und Joseph B. Kruskal ein, welche zu ihrer Zeit zwei recht intuitive Herangehensweisen an das Problem ausgeführt und veröffentlicht haben. Wir stellen ihre Algorithmen gegenüber, vergleichen ihre Stärken und Schwächen und gehen darauf ein in welchen Fällen welcher Algorithmus in der Anwendung besser geeignet ist. Im Weiteren betrachten wir sie in Form von einfachem Pseudocode, vergleichen ihre Laufzeit und implementieren eine Anwendung welche sie interaktiv und verständlich visualisiert.
In der Anwendung könnt Ihr direkt einen Graphen erstellen, bearbeiten, diese abspeichern, Beispiele laden, die Algorithmen Schritt für Schritt durchführen und anhand von Farben, einer Legende und Beschreibungstexten genaustens nachvollziehen wie jeder Algorithmus operiert.

Da beide Nutzen von bestimmten Datenstrukturen machen, Prim von einer Priority Queue (Prioritätsschlange) und Kruskal von einer Union-Find-Datenstruktur, werden wir diese ebenfalls genauer erläutern und erklären inwiefern sie für die Umsetzung relevant sind.

Wir wünschen euch viel Spaß beim weiteren Lesen dieser Dokumentation und viel Erfolg bei der Bearbeitung der nachfolgenden Aufgabe im Live Coding!

<br />

<table style="margin: 0 auto 0 auto; border-right: none; background-color: rgb(0, 0, 0, 0.01)">
<tr>
<td style="border: none; padding: 0">
[
<div style="font-size: 80%; padding: 0.25em">
<span style="font-size: 125%; padding: 0 0.25em 0 0.25em">→</span>&nbsp;Grundlagen&nbsp;
</div>
](../Grundlagen)
</td>
</tr>
</table>
