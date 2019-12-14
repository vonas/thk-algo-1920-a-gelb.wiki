<p style="text-align: center; font-size: 125%; color: #777; border-bottom: 1px solid #eee">**Implementierung**</p>

<p style="text-align: center"><i>Eine Beschreibung zur Installation, wie man die Tests für die Live-Aufgabe und das Haupt-Programm ausführt findet ihr in der [readme-Datei im Hauptverzeichnis](../../#readme).</i></p>

---

Beim ersten Start des Programms öffnet sich folgendes Fenster:

<table style="margin: 0 auto; border: none; font-family: serif"
<tr>
<td style="border: none; text-align: center; padding-top: 0px; padding-bottom: 0px">
<div>
<img style="padding: 1em auto 1em auto" alt="Abb. 1" src="https://i.imgur.com/RjWbbdt.png"></img>
<div style="padding: 0 4em; text-align: center"></div>
</div>
</td>
</tr>
</table>

Dort finden sich folgende Optionen:

| Option | Beschreibung |
|-----------|-------------------|
| **Graph auswählen...** | Öffnet eine Dropdown-Liste mit Beispiel-Graphen die von uns mitgeliefert wurden und mit Graphen die du selber erstellt und abgespeichert hast |
| **Laden** | Lädt und öffnet den Graphen den du im eben genannten Menü ausgewählt hast |
| **Löschen** | Löscht den aktuell geladenen Graphen permanent. Die Operation kann nicht rückgängig gemacht werden. Beispiel-Graphen die von uns bereitgestellt wurden können nicht gelöscht werden |
| **Graph speichern** | Speichert den aktuell angezeigten Graphen unter dem Namen der im darunter gelegenen Textfeld eingetragen wurde |

Die beiden Tasten unten führen jeweils Prims und Kruskals Algorithmus auf den Graphen aus der aktuell im Fenster angezeigt wird. Die Ausführung derer sollte relativ selbsterklärend sein. Bei Prim muss zuerst ein Startknoten ausgewählt werden bevor die Schritte zur Lösung durchgegangen werden können. Beide Algorithmen ähneln sich in der Steuerung: Angefangen wird beim unveränderten Graphen, wobei man direkt zur Lösung und wieder zum Anfang springen kann. Ansonsten ist es möglich sich Schritt für Schritt zur Lösung zu arbeiten, wobei in jedem Schritt erklärt wird was und wieso etwas gemacht wird.


#### Einen eigenen Graphen erstellen
---

Die interessanteste Funktionalität unseres Programms besteht aber wohl darin dass man nicht nur vorgefertigte Graphen laden, sondern diese auch verändern oder einen Graphen von Grund auf nach seinen Wünschen erstellen kann. In folgender Tabelle finden sich alle Funktionen wieder die vom Programm unterstützt werden:

| | Taste | Aktion | Beschreibung |
|-|-|-|
| **Knoten erstellen** | Linke Maus | <u>Klicken</u> auf leere Fläche | Erstellt einen Knoten an der Position des Cursors |
| **Knoten löschen** | Rechte Maus | <u>Klicken</u> eines Knotens | Löscht den hervorgehobenen Knoten an der Cursor-Position |
| **Knoten verschieben** | Linke Maus | <u>Ziehen</u> eines Knotens | Verschiebt den Knoten an die Cursor-Position bis zum Loslassen der Maustaste |
| **Kante erstellen** | Linke Maus | <u>Klicken</u> eines Knotens | Färbt den Knoten orange und zeichnet eine Kante vom Knoten zum Cursor. Im nächsten Eintrag steht wie die Kante mit einem anderen Knoten verbunden werden kann |
| **Kante verbinden** | Linke Maus | <u>Klicken</u> eines anderen Knotens | Verbindet den zuvor geklickten Knoten mit dem Knoten an der Cursor-Position. Sofort danach wird ein Textfeld angezeigt in welchem man das Gewicht der Kante eintragen kann. |
| **Kante löschen** | Linke Maus | <u>Klicken</u> zweier Knoten | Die Prozedur ist die Gleiche wie die zum Erstellen eines Knotens. Um also eine Kante zu löschen muss man sie nur erneut erstellen |
| **Gewicht ändern** | Linke Maus | <u>Klicken</u> eines Gewichts-Labels | Das Label verhält sich wie ein normales Eingabefeld. Es werden nur gültige Dezimalzahlen akzeptiert |

**Weitere Funktionen**: Für den Fall dass ein Gewichts-Label an einer ungünstigen Stelle sein sollte, es z.B. mit einem anderen überlappt, dann ist es möglich dieses zu verschieben, genauso wie man einen Knoten verschieben kann. Außerdem kann man den gesamten Graphen verschieben indem man mit der Maus an einer leeren Stelle zieht.
