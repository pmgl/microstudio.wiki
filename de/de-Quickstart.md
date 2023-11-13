*Die Übersetzung ist in Arbeit, bitte entschuldigen Sie Fehler, kann passieren.*

**microStudio** ist eine integrierte Entwicklungsumgebung für deine Videospiele.
Es enthält alle Werkzeuge die Sie zum Erstellen deines ersten Videospiels!
**microStudio** bietet folgenden Möglichkeiten:

* einen Sprite-Editor (in Pixel-Art)
* einen Map-Editor (für Karten oder Levels)
* einen Code-Editor zum Programmieren in microScript (oder anderen Sprachen), einer einfachen aber mächtigen Sprache
* 100%iger Online-Betrieb, der es dir erlaubt dein Spiel zu jedem Zeitpunkt der Entwicklung sofort zu testen
* die Möglichkeit das fertige, oder in Entwicklung befindliche Spiel einfach auf Android, Windows, Linux und MacOS zu installieren
* mit mehreren Personen an demselben Projekt zu arbeiten, mit sofortiger Synchronisation
* Community-Sharing-Funktionen, die es dir erlaubt die Projekte anderer zu erkunden, zu lernen, und alles was du brauchst für dein eigenes Projekt wiederzuverwenden

# Schnellstart

Im Bereich *Erkunden* kannst du damit beginnen Projekte zu erforschen, die von anderen Benutzern erstellt wurden.

Um dein erstes Spiel erstellen zu können, benötigst du einen Account. Wählen Sie einen originellen Nicknamen (benutze nicht deinen richtigen Name), deine E-Mail-Adresse ein (falls du dein Passwort vergessen hast, muss außerdem bestätigt werden um Projekte zu veröffentlichen) und los geht's!

## Erstes Projekt

Du kannst entweder ein neues, leeres Projekt im Bereich "Erstellen" anlegen, oder ein bestehendes Projekt im Bereich "Erkunden" auswählen, und auf die Schaltfläche "Klonen" klicken um deine eigene Kopie von diesem Projekt zu erstellen und mit den Anpassungen zu beginnen.

### Code

Nachdem du dein erstes Projekt erstellt haben, befinden Sie sich im Bereich "Code". Hier kannst du mit der Programmierung beginnen. Versuche den, den unten stehenden Code zu kopieren und einzufügen:

```
draw = function()
  screen.drawSprite("icon",0,0,100,100)
end
```

### Ausführen

Klicke anschließend auf die Schaltfläche "Play" (Das weiße Dreieck im grünen Quadrat rechts oben). Ihr Programm startet und du wirst sehen, dass der obige Code das aktuelle Projektsymbol in der Mitte des Bildschirms anzeigt. Ändere die Anzeigekoordinaten (die beiden Nullen in der Funktion), um zu sehen, wie die Position und die Abmessungen des Symbols variieren.

### Ändern Sie in Echtzeit

Nun kannst du dieses erste Programm interaktiver gestalten, indem Sie den folgenden Code kopieren und einfügen:

```
update = function()
  if keyboard.LEFT then x -= 1 end
  if tastatur.RIGHT then x += 1 end
  if keyboard.UP then y += 1 end
  if keyboard.DOWN then y -= 1 end
end

draw = function()
  screen.fillRect(0,0,400,400,"#000")
  screen.drawSprite("icon",x,y,20,20)
end
```

Diesmal erlaubt dir das Programm das Projektsymbol mit den Tastaturpfeilen zu verschieben. Die Bedeutung der Funktionen ```update``` und ```draw```, das Testen der Tastaturtasten mit ```keyboard```, das Zeichnen auf dem Bildschirm mit ```draw``` werden alle später in dieser Dokumentation noch einmal ausführlich erklärt.

Du kannst auch in den Abschnitt *Sprites* gehen, auf "icon" klicken und mit der Bearbeitung des Bildes beginnen. Wenn du in den Abschnitt *Code* zurückkehrst, wirst du sehen dass Ihre Änderungen sofort in dem gerade laufenden Programm berücksichtigt werden.

#Erkunden

Der Hauptbereich *Erkunden* ermöglicht es dir Projekte zu entdecken, die von anderen Benutzern erstellt wurden. Du kannst Beispiele für Spiele, wiederverwendbare Vorlagen, Sprite-Bibliotheken in verschiedenen Stilen und Themen finden. Wenn du dich für ein bestimmtes Projekt interessierst, kannst du es klonen, d.h. eine vollständige Kopie davon erstellen, die du dann verändern, und für deine eigenen Zwecke wiederverwenden kannst.

Wenn du zuvor eines Ihrer Projekte im Bereich *Erstellen* geöffnet haben, kannst du jedes Sprite, oder jede Quelldatei, der Projekte die Sie untersuchen, in Ihr aktuelles Projekt importieren. Auf diese Weise können Sie aus den öffentlichen Projekten der Community Bilder oder Funktionen auswählen, die dich interessieren und diese für eigenen Zwecke wiederverwenden.

# Ein Projekt erstellen

Du kannst ein leeres Projekt im Hauptbereich *Erstellen* erstellen. Das Projekt hat mehrere Abschnitte:

* **Code**: Hier schreibst du deinen Code und führst dein Projekt aus, um es zu testen und zu debuggen.
* **Sprites**: *Sprites* sind Bilder, die du in diesem Abschnitt zeichnest.
* **Maps**: Karten sind Szenen oder Levels die du erstellen kannst indem du deine Sprites auf einem Raster zusammensetzt. Diese kannst du einfach in deinem Programm auf dem Bildschirm anzeigen.
* **Doku**: Hier kannst du eine Dokumentation für Ihr Projekt schreiben. Das kann ein Dokument zum Spieldesign sein, ein Tutorial, eine Anleitung zur Wiederverwendung deines Projekts als Vorlage usw.
* **Optionen**: Hier sind verschiedene Optionen für Ihr Projekt. Du kannst auch andere Benutzer einladen um mit dir an deinem Projekt zu arbeiten.
* **Veröffentlichen**: Hier wird dein Projekt veröffentlicht. Vergesse nicht eine Beschreibung zu erstellen und Tags hinzuzufügen!

## Code

In diesem Bereich programmieren und testest du dein Projekt. Eine Quellcodedatei wird automatisch für dein Projekt erstellt. Du kannst weitere hinzufügen, um die Funktionalitäten Ihres Projekts in verschiedene Teilbereiche aufzuteilen.

Der Betrieb eines microStudio-Programms basiert auf der Implementierung von 3 wesentlichen Funktionen:

* die Funktion ```init``, in der Sie Ihre Videospiel initialisieren
* die Funktion ```Update``, in dem du den Kern deines Spieles hast
* die Funktion ```draw``, mit der du auf den Bildschirm renderst

<!--- help_start init = function --->
### Funktion ```init()```

Die init-Funktion wird nur einmal beim Start des Programms aufgerufen. Sie ist vor allem nützlich, um den Anfangszustand von globalen Variablen zu definieren, die im restlichen Programm verwendet werden können.
<!--- help_end --->
##### Beispiel
```
init = function()
  status = "willkommen"
  level = 1
  position_x = 0
  position_y = 0
end
```

### Funktion ```Update()```
<!--- help_start update = function --->
Die Funktion ```update``` wird 60 mal pro Sekunde aufgerufen. Der Körper dieser Funktion ist der beste Ort, um die Logik und Physik des Spiels zu programmieren: Zustandsänderungen, Sprite- oder Feindbewegungen, Kollisionserkennung, Tastatur, Auswertung von Touch- oder Gamepad-Eingaben, etc.
<!--- help_end --->

##### Beispiel
```
update = function()
  if keyboard.UP then y = y+1 end
end
```

Der obige Code erhöht den Wert der Variablen y jede 60stel Sekunden um 1, wenn die Taste ```UP`` auf der Tastatur gedrückt wird (Pfeil nach oben).

<!--- help_start draw = function --->
### Funktion ```Zeichnen()```
Die Funktion ```draw`` wird so oft aufgerufen, wie der Bildschirm aufgefrischt werden kann. Hier müssen Sie Ihre Szene auf den Bildschirm zeichnen, zum Beispiel indem Sie ein großes farbiges Rechteck ausfüllen (also um den Bildschirm zu löschen), und dann ein paar Sprites oder Formen darauf zeichnen.
<!--- help_end --->

##### Beispiel
```
draw = function()
  // füllt den Bildschirm mit Schwarz
  screen.fillRect(0,0,screen.width,screen.width,screen.height, "rgb(0,0,0)")
  // das Sprite "icon" in der Mitte des Bildschirms zeichnen, in der Größe 100x100
  screen.drawSprite("icon",0,0,100,100)
end
```

In den meisten Fällen wird ```draw`` 60 mal pro Sekunde aufgerufen. Aber manche Computer oder Tablets können ihre Bildschirme 120 Mal pro Sekunde oder sogar mehr aktualisieren. Es kann auch vorkommen, dass das Gerät, auf dem das Programm läuft, überlastet ist und den Bildschirm weniger als 60 mal pro Sekunde auffrischen kann. In diesem Fall wird die Funktion ```draw`` weniger oft aufgerufen. Das ist der Grund, warum ```update`` und ```draw`` zwei getrennte Funktionen sind: egal was passiert, ```update`` wird genau 60 mal pro Sekunde aufgerufen; und wenn ```draw`` aufgerufen wird, ist es Zeit, den Bildschirm neu zu zeichnen.

###Ausführung

Im Bereich "Code" kannst du im rechten Teil des Bildschirms Ihr Programm in Aktion sehen, während du weiterhin den Quellcode änderest. Um das Programm zu starten, klicken Sie einfach auf die Schaltfläche <i class="fa-play"></i>. Du kannst die Ausführung Ihres Programms jederzeit unterbrechen, indem du auf die Schaltfläche <i class="fa-pause"></i> klickst.

### Konsole

Während der Ausführung deines Programms können Sie die Konsole nutzen, um einfache Befehle in *microScript* auszuführen. So können Sie z. B. einfach den Namen einer Variablen eingeben, um deren aktuellen Wert zu erfahren.

##### Beispiele
Den aktuellen Wert der Variable position_x erfahren
```
> position_x
34
>
```
Position ändern
```
> position_x = -10
-10
>
```
Rufe die Funktion draw() auf, um die Änderung von position_x und deren Auswirkung auf die Zeichnung auf dem Bildschirm zu sehen (unter der Annahme, dass die Ausführung pausiert ist)
```
> draw()
>
```

### Traces

In deinem Programmcode kannst du mit der Funktion ```print()``` jederzeit Text zur Anzeige auf der Konsole senden.

##### Beispiel
```
draw = function()
  // Ihre Zeichnungsimplementierung()

  print(position_x)
end
```
## Sprites

Sprites sind Bilder, die sich auf dem Bildschirm bewegen können. Mit dem Zeichenwerkzeug in *microStudio* können Sie Sprites erstellen, die dann im Programmcode verwendet werden können, um sie an der gewünschten Position und Größe auf dem Bildschirm anzuzeigen.

### Ein Sprite erstellen
Jedes Projekt verfügt über ein Standard-Sprite, genannt "Icon", das als Symbol der Anwendung dient. Du kannst neue Sprites erstellen, indem du auf *Add a sprite* klickst. Diese kansnt du nach Belieben umbenennen und ihre Größe in Pixeln (Breite x Höhe) festlegen.

### Zeichnungsoptionen
*microStudio* bietet die klassischen Zeichenfunktionen: Bleistift, Füllen, Radiergummi, Aufhellen, Abdunkeln, Weichzeichnen, Kontrast erhöhen, Sättigung ändern.

Das Pipettenwerkzeug kann jederzeit durch Drücken der [Alt]-Taste auf der Tastatur verwendet werden.

Die Optionen *Kachel* und Symmetrie helfen dir, "wiederholbare" Sprites oder Sprites mit einer oder zwei Symmetrieachsen zu erstellen.

##### Tipp
Du kannst Bilder von deinem Computer in den microStudio-Projekt importieren. Ziehe dazu PNG- oder JPG-Dateien (bis zu einer Größe von 1024x1024 Pixel) per Drag & Drop in die Liste der Sprites.

## Karten
Eine Map in microStudio ist ein Raster zum Zusammenstellen von Sprites. Damit kannst du Dekor zusammenstellen oder einen Level erstellen.

### Erstellen einer Map
Maps können genau wie Sprites erstellt und umbenannt werden. Es ist möglich, die Größe des Rasters (in Anzahl der Zellen) zu verändern. Jede Zelle kann mit einem Sprite bemalt werden. Außerdem kann man die Pixelgröße jeder Zelle zu ändern, die im Allgemeinen die Größe der Sprites widerspiegeln sollte, die zum Malen des Rasters verwendet werden.


## Einstellungen
Auf der Registerkarte *Einstellungen* sind einige Elemente zum Anpassen deines Projektes.

### Optionen
Hier legst du den Titel deines Projekts fest, seinen Bezeichner (mit dem die URL, d.h. die Internetadresse, erstellt wird).

Du kannst auch entscheiden, ob Ihr Projekt im Hoch- oder Querformat verwendet werden soll. Diese Wahl wird berücksichtigt, wenn dein Spiel auf einem Smartphone oder Computer installiert wird.

Zudem kannst du auch die gewünschten Proportionen für den Anzeigebereich auf dem Bildschirm angeben. Dies ist eine Option, um sicherzustellen, dass die Anwendung immer gut aussieht, wenn sie auf Geräten mit Bildschirmen unterschiedlicher Proportionen installiert wird.

### Benutzer

Im Bereich "Benutzer" kannst du Freunde zur Teilnahme an Ihrem Projekt einladen. Du müssen den Spitznamen des Freundes kennen, den Sie einladen möchten. Sobald ein Freund eingeladen ist, hat er, wenn er Ihre Einladung annimmt, vollen Zugriff auf dein Projekt und kann alle gewünschten Änderungen vornehmen (Sprites, Maps, Code usw. ändern, hinzufügen, löschen). Die Änderung der Projektoptionen und der Teilnehmerliste ist jedoch dem Projektbesitzer vorbehalten.

## Veröffentlichen

*microStudio* bietet einige Optionen zum Veröffentlichen oder Exportieren deines Projekts. Du kannst dein Projekt als eigenständige HTML5-App exportieren, um es online, auf Ihrer Website oder auf Spielevertriebsplattformen zu verteilen. Es ist dir auch möglich dein Projekt auf *microStudio* öffentlich machen, so dass die Community damit spielen, es kommentieren, den Quellcode und die Assets erkunden kann... Aber es kann auch für Windows, MacOS, Android, und Linux exportiert werden. Weitere Exportoptionen sind für die Zukunft geplant.

### Projekt öffentlich machen

Um dein Projekt für alle zugänglich zu machen (bloß schreibgeschützt), klicke auf "Mein Projekt öffentlich machen". Sobald dein Projekt öffentlich ist, wird es auf der Registerkarte "Erkunden" der Microstudio-Website angezeigt. Jeder Besucher kann das Spiel ausführen, den Quellcode und andere Komponenten deines Projekts anzeigen und wiederverwenden.

Dein Spiel hat einen permanente URL in der Form ```https://microstudio.io/author_nickname/game_id/``. Du kannst den Link natürlich an jeden weitergeben oder du fügst das Spiel in das iframe einer bestehenden Website ein.

### Exportieren nach HTML5

Um dein komplettes Projekt in eine eigenständige HTML5-App zu exportieren, klicke auf "Export to HTML5". Dies löst den Download eines ZIP-Archivs aus, das alle Dateien enthält, die zum Ausführen Ihres Spiels erforderlich sind: Sprites, einige JavaScript-Dateien, Icons und eine Haupt-HTML-Datei "index.html". Ihr Spiel kann lokal ausgeführt werden (Doppelklick auf die Datei index.html) oder du kannst es auf deine bestehende Website hochladen. Es ist auch bereit, auf vielen Online-Spiele-Vertriebsplattformen veröffentlicht zu werden, die HTML5-Spiele akzeptieren (wir schlagen im HTML5-Export-Panel ein paar vor).
