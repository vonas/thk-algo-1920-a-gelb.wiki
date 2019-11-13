<p>
Prim hingegen arbeitet ***knotenbasiert***. Zuerst wird für den zu erzeugenden minimalen Spammbaum **T** ein Wurzelknoten bestimmt, welcher der Startpunkt des Algorithmus ist.<br>
Bei jedem Schritt wird die günstigste der in **T** vorhandenen Knoten ausgehenden Kanten ausgewählt, die einen Knoten verbindet der noch nicht in **T** enthalten ist.<br>
Das wird wiederholt bis **T** alle Knoten enthält.
</p>

---

<p style="text-align: center; font-size: 125%; color: #777; border-bottom: 1px solid #eee">**Algorithmus von Robert C. Prim**</p>

Der Algorithmus von Prim stammte vom tschechischen Mathematiker Vojtěch Jarník (22.12.1897 – 22.09.1970).
Jarník hat diesen Algorithmus im Jahr 1930 entwickelt. Im Jahr 1957 wurde es vom Robert C. Prim
wiederentdeckt. Er nannte diese Algorithmus nach ihm selbst. 1959 hat Edsger W. Dijkstra es auch entdeckt und
benannte diese Algorithmus den „DJP Algorithmus“ oder den „Jarnik Algorithmus“.

Um den Algorithmus von Prim auszuführen muss im Baum mit einem beliebigen Knoten als Startpunkt nehmen.
Man wählt dann von dem Startpunkt genau die Kante mit den geringsten Wert um den mit der neue Knoten im
Graph zu verbinden. Diese Schema wiederholt man bis alle Knoten verbunden sind. Aber man muss aufpassen, es
darf kein Zyklus entstehen. 

**<span style="color: yellow; background-color: #555; padding: 3px; border-radius: 5px">TODO</span>**
- Anhand des Beispiels erläutern wie der Algorithmus funktioniert

<br />

<table style="margin: 0 auto; border: none; font-family: serif">
<tr>
<td style="border: none; text-align: center">
   <div style="max-width: 100ex">
    <table style="margin: 0 auto; border: none">
	    <tr>
    	    <td style="border: none; vertical-align: middle">
        	    <img style="padding: 1em; padding-bottom: 0" src="https://git.gm.fh-koeln.de/ALGO_2019_2020/A_Gelb_ALGO1920/raw/master/docs/wiki/prim/complete-labelled-graph.png">
<div style="text-align: center; color: black; font-family: monospace">**(a)**</div>
      	    </td>
            <td style="border: none; vertical-align: middle">
        	    <img style="padding: 1em; padding-bottom: 0" src="https://git.gm.fh-koeln.de/ALGO_2019_2020/A_Gelb_ALGO1920/raw/master/docs/wiki/prim/shortest-spanning-subtree.png">
<div style="text-align: center; color: black; font-family: monospace">**(b)**</div>
             </td>
        </tr>
    </table>
<div style="padding: 0 4em; text-align: center">**Abb. 1**: Beispiel eines minimal spannenden Teilbaums <span style="font-family: serif">**(b)**</span> eines beschrifteten und vollständigen Graphen <span style="font-family: serif">**(a)**</span>.<br />(Prim, 1957, S. 7)</div>
   </div>
</td>
</tr>
</table>

<br />

<table style="margin: 0 auto; border: none; font-family: serif"
<tr>
<td style="border: none; text-align: center">
<div style="max-width: 50ex">
<img style="padding: 1em" alt="Abb. 1" src="https://git.gm.fh-koeln.de/ALGO_2019_2020/A_Gelb_ALGO1920/raw/master/docs/wiki/prim/distance-table.png"></img>
<div style="padding: 0 4em; text-align: center">**Abb. 2**: Graph aus Abb. 1(a) als Entfernungstabelle.<br />(Prim, 1957, S. 11)</div>
</div>
</td>
</tr>
</table>

<br />

<table style="margin: 0 auto; border: none; font-family: serif"
<tr>
<td style="border: none">
<div style="max-width: 60ex">
<img style="padding: 1em" alt="Abb. 1" src="https://git.gm.fh-koeln.de/ALGO_2019_2020/A_Gelb_ALGO1920/raw/master/docs/wiki/prim/network-computation.png"></img>
<div style="padding: 0 4em; text-align: center">**Abb. 3**: Veraunschaulichung einer systematischen Bestimmung des minimal spannenden Baums aus Abb. 1(b).<br />(Prim, 1957, S. 11)</div>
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
<span style="font-size: 125%; padding: 0 0.25em 0 0.25em">→</span>&nbsp;Algorithmus von Joseph B. Kruskal&nbsp;
</div>
](../Kruskal)
</td>
</tr>
</table>

<br />


<img src="https://git.gm.fh-koeln.de/ALGO_2019_2020/A_Gelb_ALGO1920/wiki/_blob/priml2.png" style="width:490px;" alt="priml2"/>

Das hier ist unser Graph. Um den Algorithmus von Prim benutzen zu können, müssen wir von irgendein Knoten als Startpunkt benutzen. Der Startpunkt ist hier zum Beispiel der Knoten A. Wir kucken nun wo der niedrigsten Gewicht ist. Der niedrigsten ist von Knoten A zu B mit den Wert 2.

<img src="https://git.gm.fh-koeln.de/ALGO_2019_2020/A_Gelb_ALGO1920/wiki/_blob/priml3.png" style="width:490px;" alt="priml3"/>

Jetzt gehen wir ein Gewicht höher und markieren alle dreien von den Startpunkt A.

<img src="https://git.gm.fh-koeln.de/ALGO_2019_2020/A_Gelb_ALGO1920/wiki/_blob/priml4.png" style="width:490px;" alt="priml4"/>

Wir kucken jetzt, welche Gewicht am niedrigsten ist. Der Knoten C hat zwei niedrige Gewichte, einmal die Eins und einmal die Vier. 
Wir markieren die Eins aber nicht die Vier, da die Vier dafür sorgen würde das wir ein Zyklus begehen.

<img src="https://git.gm.fh-koeln.de/ALGO_2019_2020/A_Gelb_ALGO1920/wiki/_blob/priml5.png" style="width:490px;" alt="priml5"/>

Wir Markieren, von den schon erreichteten Knoten, den nächsten niedrigen Wert. Das wäre hier der Knoten F zu G.

<img src="https://git.gm.fh-koeln.de/ALGO_2019_2020/A_Gelb_ALGO1920/wiki/_blob/priml6.png" style="width:490px;" alt="priml6"/>

Nun markieren wir die letzten Knoten F zu G.

<img src="https://git.gm.fh-koeln.de/ALGO_2019_2020/A_Gelb_ALGO1920/wiki/_blob/priml7.png" style="width:490px;" alt="priml7"/>

Fertig sind wir. Das ist der Teilgraph wenn wir den Algorithmus von Prim benutzen würden.
