# Das X2 Wiki befindet sich [hier](https://dippoldweb.de/wiki/doku.php?id=de:x2:x2)

## Die Oberfläche
### Die Anzeigeoptionen
Die Anzeigeoptionen dienen dazu die eigene Prozessansicht zu optimieren. Hier können Schaltflächen individuell ein- / aus-geblendet werden

Die Optionen im einzelnen von links nach Rechts:

**Beschreibung**

Hier ist es möglich an allen Objekten eine individuelle Beschreibung zu hinterlassen. Ist am Objekt eine Beschreibung vorhanden, so wird die Schaltfläche grün dargestellt.

**Historie**

Alle Ereignisse der Anlage, Änderung und Ausführung werden in einem separatem Log gespeichert und können über diese Schaltfläche aufgerufen werden

**Rechte**

Das X2 liefert eine Rechteverwaltung mit. Diese mit Gruppen und Berechtigungen zu füllen muss individuell ausimplementiert werden. Es gibt X2-Installationen, die eine Anbindung an ein MS AD, ein LDAP oder eine Eigenlösung haben. Über diese Schaltfläche lassen sich die Berechtigungen für das jeweilige Template festlegen.

**Editieren der Prozesskette**

Über das Zahnrad wird die Definitionsansicht einer Prozesskette geöffnet

**Variablen**

Über diese Schaltfläche lassen sich die Variablen eines Templates öffnen. Sind Variablen am Template / Gruppe definiert, so wird die Schaltfläche in grün dargestellt. Bei der Kopie eines Jobs aus der Definitions-Sicht in die Ausführungs-Sicht werden die Variablen via Suchen und Ersetzen auf den Befehl angewendet.

**Namensänderung**

Über das Stift-Symbol kann der Name eines Template / Gruppe geändert werden

**Duplizieren**

Es können nur Templates dupliziert werden. Dabei wird eine 1:1 Kopie der Definitions-Sicht des Template erstellt

**Verschieben**

Templates und Gruppen können mitsamt ihres Inhaltes in andere Gruppen verschoben werden

**Export**

Templates und Gruppen können in eine Datei exportiert werden. Beim Import auf dem selben oder einem anderen X2 wird die Definitions-Sicht erstellt

**Löschen**

Unter bestimmten Umständen kann ein Template / Gruppe gelöscht werden. Dazu gehört unter anderem, dass diese Leer sind und nicht ausgeführt werden.

**Link**

Die Schaltfläche wird angezeigt, wenn ein Template von einem Job referenziert wird.

**Mail**

Ein Template kann an die aufgelisteten Empfänger eine Mail versenden, wenn ein Job mit einem ReturnCode != / == 0 beendet wird.

**Mutex**

**Power**

über diese Schaltfläche kann ein Template aktiviert werden.

rot = das Template ist deaktiv. Die Definitionsansicht kann bearbeitet werden

blau = das Template ist aktiv. Es kann gestartet werden, wenn der Starter korrekt konfiguriert ist

**Kalender**

Nach dem Aktivieren eines Templates kann dieses nur manuell gestartet werden. Damit es auch von der Maschine selbst gestartet werden darf, muss diese Schaltfläche gedrückt werden. Ist der automatisierte Start aktiviert worden, erlischt die Schaltfläche.

**Play / Resume**

Mit dieser Schaltfläche kann die Ausführung des Templates (wieder) gestartet werden.

**Pause**

Mit dieser Schaltfläche kann die Ausführung des Templates pausiert werden. Es werden dann keine neuen Jobs mehr zur Ausführung gebracht. Laufende Jobs werden nicht abgebrochen oder angehalten

**Eject / Auswerfen**

Analog zum nostalgischen Kasseten-Player wird die Ausführung des Templates abgebrochen. Dabei werden alle noch nicht gestarteten Jobs als Erledigt gekennzeichnet.

**Lupe**

Die Schaltfläche der Lupe öffnet die Ausführungs-Sicht des Templates
