<p style="text-align: center; font-size: 125%; color: #777; border-bottom: 1px solid #eee">**Algorithmus von Robert C. Prim**</p>

[Jen] Der Algorithmus von Prim stammte vom tschechischen Mathematiker Vojtěch Jarník (22.12.1897 – 22.09.1970).
Jarník hat diesen Algorithmus im Jahr 1930 entwickelt. Im Jahr 1957 wurde es vom Robert C. Prim
wiederentdeckt. Er nannte diese Algorithmus nach ihm selbst. 1959 hat Edsger W. Dijkstra es auch entdeckt und
benannte diese Algorithmus den „DJP Algorithmus“ oder den „Jarnik Algorithmus“.

Um den Algorithmus von Prim auszuführen muss im Baum mit einem beliebigen Knoten als Startpunkt nehmen.
Man wählt dann von dem Startpunkt genau die Kante mit den geringsten Wert um den mit der neue Knoten im
Graph zu verbinden. Diese Schema wiederholt man bis alle Knoten verbunden sind. Aber man muss aufpassen, es
darf kein Zyklus entstehen. [Jen] 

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


![priml1](priml1.png)


![priml2](priml2.png)


![priml3](priml3.png)


![priml4](priml4.png)


![priml5](priml5.png)


![priml6](priml6.png)


![priml7](priml7.png)
