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

###Was versteht man unter dem Begriff Ressource?
Eine Ressource kann ein materielles oder immaterielles Gut sein. Im WBA-Kontext kann zum Bespiel eine `html`-Datei eine Ressource sein.

###Was versteht man unter URL, URN, URI?
Sowohl `URL` als auch `URN` sind Untergruppen der `URI` (Uniform Resource Identifier). Die URL gibt dabei Auskunft über den Ort, an dem sich eine Ressource befindet. Die `URN` gibt Auskunft über die Identität dieser Ressource.

###Was ist die Rolle und sind die Vorteile des Domain Name System?
Das Domain Name System (`DNS`) ordnet IP-Adressen einen Lesbaren Namen zu. Man kann sich so Adressen von Seiten einfacher merken.

###Beschreiben Sie die wesentlichen Schritte des domain name address resolution process!
1. Der Browser überprüft, ob er die IP-Adresse für die geforderte Domain bereits in seinem Cache gespeichert hat.
2. Ist das nicht der Fall, leitet er die Anfrage an den DNS-Resolver (der Teil des Betriebssystems ist) weiter. Auch dieser überprüft seinen Cache.
3. Hat auch dieser keinen Erfolg, wird eine Anfrage an den lokale DNS-Server geschickt, dieser hat einen größeren Cache und überprüft diesen.
4. Hat auch der lokale DNS-Server keinen Eintrag in seinem Cache, fragt er andere lokale Server nach der Adresse.
5. Habe auch diese die Adresse nicht gespeichert, konsultiert der lokale DNS-Server den TLD-Server.
6. Hat der lokale DNS-Server die Adresse für den TLD-Server nicht gespeichert, muss er einen der 13 Root-Server nach der Adresse fragen (Die Root-Server sind öfter geklont worden, daher existieren physisch deutlich mehr als 13 Root-Server).
7. Der lokale DNS-Server fragt dann den TLD-Server nach der Adresse. 
8. Die Adresse wird dann durch alle Stationen zurück geschickt und jede Station speichert die Adresse in ihrem eigenen Cache.
9. Wenn der TLD-Server keine Adresse zur geforderten Domain hat, zeigt der Browser dem User einen Error an.

###Wie viele request Operationen werden zum Anzeigen einer einzelnen Web Seite ausgeführt?
Mindestens eine (die angeforderte `html`-Datei), in der Realität jedoch deutlich mehr (Bilder, Stylesheets, Skript-Dateien, ...)

###Erklären Sie den Unterschied zwischen statischen und dynamischen Web Seiten!
Statische Webseiten ändern ihren Content nicht bzw. maximal beim Reload der Seite, während dynamische Seiten auch ohne Reload den Content ändern können.

###Erklären sie die Begriffe Anwendungslogik und Präsentationslogik!
* Anwendungslogik: Die tatsächliche Verarbeitung von Daten, der Logische Kern der Anwendung
* Präsentationslogik: Die Darstellung der durchlaufenen Schritte nach außen hin.

###Erklären Sie das Konzept der HTTP Status Codes!
In a Nutshell:
* 1xx: hold on
* 2xx: here you go
* 3xx: go away
* 4xx: you fucked up
* 5xx: I fucked up  
(As seen in [this tweet](https://twitter.com/stevelosh/status/372740571749572610) by Steve Losh)

###Was versteht man unter einem Servlet?
Ein Servlet is ein kleines Java-Programm, das innerhalb eines Web-Server läuft. Dieses Programm kann Requests von Web-Clients erhalten und auf diese antworten.