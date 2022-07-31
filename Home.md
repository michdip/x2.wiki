## Historie
Die Ursprünge des X2 liegen in der Problemstellung wiederkehrend Befehlsketten auf der Konsole nacheinander zu starten und diese zu überwachen. Dabei musste der Return-Wert des Vorgängers berücksichtigt werden. Mit der Zeit wurden die Scripte, welche die einzelne Ketten zusammengefasst haben immer komplexer und die Übersicht ging verloren.
Zeitgleich wurde die Systemlandschaft komplexer, so dass die Prozessketten sich über Systemgrenzen hinweg erstreckten. Bei Fehlern war es kaum möglich das entsprechende Log-File (wenn vorhanden) zu finden.

Aus all diesen Problemstellungen entstand die Oberfläche und wurde über mehrere Jahre weiterentwickelt.

## X2 die Idee
### Objekte
Das X2 besteht aus 3 verschiedenen Objekten.

1. **Job**: Ein Job ist ein Befehl, der auf einer Konsole ausgeführt wird. 
2. **Template**: Ein Template kann als Script interpretiert werden. Es beinhaltet einen Baum von Jobs. An dessen Wurzel ist immer ein Starter-Job zu finden, der den Startzeitpunkt definiert
3. **Gruppe**: Eine Gruppe kann als Verzeichnis interpretiert werden. Es kann Templates und weitere Gruppen beinhalten

### Definition und Ausführung
Das X2 Unterscheidet 2 Sichten. Die Definitions-Sicht und die Ausführungs-Sicht. 

In der Definitions-Sicht werden Templates und Jobs definiert, erstellt und bearbeitet. Wird ein Template zur Ausführung gebracht, so wird eine Kopie der Definition in der Ausführungs-Sicht erstellt. Beide Seiten sind von da an ab unabhängig voneinander. Wird die Ausführung beendet, so ist die Ausführungs-Sicht nicht mehr veränderbar.

## Die Oberfläche
### Die Anzeigeoptionen
Die Anzeigeoptionen dienen dazu die eigene Prozessansicht zu optimieren. Hier können Schaltflächen individuell ein- / aus-geblendet werden

![](http://dippoldweb.de/X2/Anzeigeoptionen.png)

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

## Installation
Das Installationsverzeichnis kann individuell vergeben werden. 

Zum Beispiel kann es recht offen im Verzeichnis des Apache2 abgelegt werden

$APACHE_DIR = /var/www/html
$X2_HOME = $APACHE_DIR/X2

### MySQL Datenbank
1. Erstellen einer Datenbank: `create database x2;`
2. Erstellen eines DB-User: `create user x2 identified by 'xxxx';`
3. Rechte vergeben: `grant all privileges on x2.* to x2;`
4. Rechte flush'en: `flush privileges;`

### Smarty
`cd $APACHE_DIR`

`git clone https://github.com/smarty-php/smarty.git`

### GraphViz

`wget http://pear.php.net/go-pear.phar`

`php go-pear.phar`

`sudo pear install Image_GraphViz`

in der Datei `/etc/php/7.3/apache2/php.ini` den `include_path = ".:/usr/share/pear"` setzen

### SSH für PHP
`apt-get install php-ssh2`

### X2 
`cd $X2_HOME/lib`

`ln -s $APACHE_DIR/smarty/lib smarty`

`mkdir -p $X2_HOME/log $X2_HOME/tmp $X2_HOME/templates/templates_c $X2_HOME/templates/cache`

Die Konfiguration des X2 in den Dateien `$X2_HOME/conf.d/base.conf` `$X2_HOME/conf.d/databases.conf` und `$X2_HOME/conf.d/x2_host.conf`

einen SSH-Key für das X2 Erstellen

`cd $X2_HOME/conf.d`

`ssh-keygen -b 1024 -t rsa`


