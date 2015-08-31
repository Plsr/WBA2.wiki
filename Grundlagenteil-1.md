#Zusammenfassung
(tbd)

#Fragen

###Erklären Sie die fünf wesentlichen Elemente des frühen Web, die immer noch die Kernelemente des modernen Web sind!
1. Uniform Resource Locator (URL) um eine Ressource im WWW unverwechselbar zu bestimmen.
2. HTTP um zu regeln, wie sich Request und Response verhalten
3. Eine Software (später als Web-Server bekannt) die auf HTTP-Request antworten kann.
4. HTML um Dokumente zu veröffentlichen
5. Ein Programm (später Browser genannt), dass HTTP=Request auf URLs ausführen und das HTML, dass es als Antwort bekommen hat darstellen kann.

###Beschreiben Sie Vor- und Nachteile von Browser-basierten Anwendungen im Vergleich zu installierten Anwedungen!
**Vorteile**:  
* Können von jedem Internetfähigen Gerät aus aufgerufen werden
* Mit verschiedenen Betriebssystemen und Browsern kompatibel
* Updates sind einfacher zu verbreiten (es muss nur eine Stelle geupdated werden)
* Zentrale Datenspeicherung auf dem Server bedeutet weniger Sorgen um die Datensicherheit im lokalen Speicher.

**Nachteile**:
* Es ist eine Internetverbindung erforderlich
* Sorgen um Sicherheit wenn Daten über das Netz verschickt werden
* Sorgen über die Sicherheit, Speicherung und Lizenzierung von hochgeladenen Daten
* Probleme mit bestimmten Browser, die die UI nicht korrekt darstellen können
* Beschränkungen im Betriebssystem können Soft- und Hardware davon abhalten, korrekt zu arbeiten (y.B. Flash unter iOS)

###Was versteht man unter dem Begriff Request for Comments (RFC)?
Das RFC formuliert Vorschläge, die unter Umständen zu Internet-Standards werden können. Das RFC ist offen, d.h. jeder kann einen Vorschlag einreichen oder andere Vorschläge verbessern.

###Was versteht man unter dem Client/Server Paradigma der Interaktion? Wie ist es vom peer-to-peer Paradigma abzugrenzen?
Im Client-Server-Paradigma sind Maschinen in Clients und Server eingeteilt.
* **Clients**: Schicken Requests nach einer bestimmten URL an Server und warten auf dessen Response. In der Regel nur temporär aktiv.
* **Server**: Wartet auf einen Request von einem Client und Antwortet diesem dan angemessen. In der Regel die gesamte Zeit im Wartezustand.  
Das **Peer-to-Peer** Paradigma unterscheidet sich dadurch, das jede Maschine gleichzeitig Client und Server ist, also Daten Hoch- und Runterlädt.

###Beschreiben Sie Aufbau und Rolle des Uniform Ressource Locator!
Immer benötigt werden Protocol (`http`, `ftp`, ...) und Domain (`domain.tld`). Außerdem können folgende Teile vorkommen:
* Port: Der Port auf dem connected wird (muss idR nicht angegeben werden)
* Path: Der Pfad zu einem bestimmten Folder oder File auf dem Server
* Query String: Kann Daten (z. B. aus einem Input Field) an der Server weiter geben.
* Fragment: Anchor zu einem bestimmten Punkt auf der Seite