<h1 align="center"><b>EnhancelyCompare - Benutzerhandbuch</b></h1>

**Vergleichen Sie zwei Bilder mit einem Vorher/Nachher-Schieberegler, zoomen Sie bis auf Pixelebene heran und teilen Sie das Ergebnis mit einem einfachen Link.**

Online-Anwendung: <https://enhancelycompare.pages.dev>

- Video-Tutorial: <https://www.youtube.com/watch?v=KWQblJgHV18>
- Autor: Harald de Luca

EnhancelyCompare ist ein leichtgewichtiges und intuitives Web-Tool zum Gegenüberstellen zweier Bilder. Es ermöglicht eine präzise visuelle Analyse per Zoom, bietet helle und dunkle Designs und funktioniert sowohl auf dem PC als auch auf Smartphone und Tablet. Ich habe es mithilfe von Google Gemini und anschließend mit Claude Sonnet entwickelt.

<img src="https://github.com/user-attachments/assets/945a2582-0628-40b4-9cf5-68e732d0bb8b" alt="image" style="max-width: 100%; height: auto;">

<br>

<img src="https://github.com/user-attachments/assets/917e2579-bd3a-4ee4-bbfb-876b018030b5" alt="image" style="max-width: 100%; height: auto;">

<br>

<img src="https://github.com/user-attachments/assets/3ae0f6f2-5e33-4d28-8a38-c368c58a9f63" alt="image" style="max-width: 100%; height: auto;">

<br>

<img src="https://github.com/user-attachments/assets/1d480391-19d7-4ff1-8763-9ad0850718b1" alt="image" style="max-width: 100%; height: auto;">

---

## Inhaltsverzeichnis

1. Erste Schritte in 1 Minute
2. Den Bildschirm entdecken
3. Ihre beiden Bilder hinzufügen
4. Einen Titel vergeben (automatisch übersetzt)
5. Den Vergleich anzeigen
6. Zoomen und verschieben
7. Das Anpassungspanel für das VORHER-Bild
8. Vollbild
9. Ihren Vergleich teilen
10. Der Verlauf (Seitenleiste)
11. Ihren Verlauf sichern und wiederherstellen
12. Sprache und Design
13. Häufig gestellte Fragen und Fehlerbehebung
14. Spickzettel für Gesten

---

## 1. Erste Schritte in 1 Minute

1. Öffnen Sie die Anwendung in Ihrem Browser (PC, Smartphone oder Tablet).
2. Klicken Sie auf **Durchsuchen (VORHER)** und wählen Sie Ihr erstes Bild, dann auf **Durchsuchen (NACHHER)** für das zweite.
3. Klicken Sie auf **Upload bestätigen**.
4. Ziehen Sie den weißen Schieberegler in der Mitte des Bildes, um zu vergleichen.
5. Klicken Sie auf **Freigabelink kopieren**, um den Vergleich an jemanden zu senden.

Das ist alles. Der Rest dieses Handbuchs erläutert jede Funktion im Detail.

> Video: Ein Tutorial zeigt, wie Sie Direktlinks von Bildhostern erhalten: <https://www.youtube.com/watch?v=KWQblJgHV18>

---

## 2. Den Bildschirm entdecken

| Bereich | Aufgabe |
| --- | --- |
| **Kopfzeile** (oben) | Name der Anwendung (Klick = zurück zur Startseite), PayPal-Spendenlink, Sprachauswahl, Umschalter für helles/dunkles Design |
| **Seitenleiste** (links, eingeklappt) | Ihr Vergleichsverlauf. Öffnen Sie sie mit dem Pfeil in der Mitte des linken Rands |
| **Erstellungspanel** (oben auf der Seite) | Titel, Auswahl des Importmodus, VORHER-/NACHHER-Felder, Schaltflächen zum Erstellen und Teilen |
| **Vergleichsbereich** (in der Mitte) | Beide Bilder, der Schieberegler, Zoom- und Vollbild-Schaltflächen |
| **Fußzeile** | Link zum GitHub-Wiki, Credits, Besucherzähler |

> Wenn Sie einen **geteilten Link** öffnen, wird nur der Vergleich angezeigt: Seitenleiste, Erstellungspanel und Anpassungspanel sind ausgeblendet.

---

## 3. Ihre beiden Bilder hinzufügen

Das **Modus**-Menü im Erstellungspanel bietet zwei Möglichkeiten, Ihre Bilder hinzuzufügen.

### Modus 1 - Datei hochladen (Standard)

1. Klicken Sie auf **Durchsuchen (VORHER)** oder **ziehen Sie eine Datei per Drag-and-drop** auf die Schaltfläche.

<img src="https://github.com/user-attachments/assets/bc662a64-12c7-4dbc-bd6d-fd11c77bb028" alt="image" style="max-width: 100%; height: auto;">

2. Gehen Sie für **NACHHER** genauso vor.

<img src="https://github.com/user-attachments/assets/3a58aba0-b4f5-4d5d-aa1c-df9c35e545d2" alt="image" style="max-width: 100%; height: auto;">

3. Der Dateiname erscheint in einem Badge. Das rote **x** bricht die Auswahl ab. Ist der Name zu lang, wird er mit „...“ gekürzt: Bewegen Sie den Mauszeiger darüber (Maus) oder tippen Sie darauf (Touchscreen), um ihn vollständig zu lesen.

<img src="https://github.com/user-attachments/assets/3303ec3d-eeb1-42fc-8f23-bc72188dd0b33" alt="image" style="max-width: 100%; height: auto;">

4. Klicken Sie auf **Upload bestätigen**. Das Bild wird in WebP komprimiert und anschließend auf den Hoster ImgBB hochgeladen. Während der Komprimierung und des Uploads auf den Hoster wird ein Fortschrittsbalken angezeigt.

Gut zu wissen:

- Unterstützte Formate: JPEG, PNG, WebP, GIF, AVIF.
- Maximale Größe pro Datei: **60 MB**. Das Bild wird vor dem Hochladen komprimiert, wodurch eine große PNG-Datei deutlich leichter wird.
- Beide Dateien sind nicht gleichzeitig erforderlich: Sie können nur eine der beiden hochladen und den vorhandenen Link für die andere beibehalten.
- Wenn die Vergleichsvorschau nicht angezeigt wird, müssen die Dateien nicht erneut hochgeladen werden. Die Links sind bereits erstellt. Wechseln Sie einfach in Modus 2 - Links einfügen (URL). Dort sehen Sie die Direktlinks. Klicken Sie dann einfach auf **Ansicht generieren**, um den Vergleich anzuzeigen.

### Modus 2 - Links einfügen (URL)

Wenn Ihre Bilder bereits online sind, stellen Sie das Menü auf **URL-Links einfügen** und fügen Sie in jedes Feld einen Link ein.

- Verwenden Sie **Direktlinks**, also Links, die auf die Bilddateiendung enden (`.png`, `.jpg`, `.jpeg`, `.webp` usw.).
- Empfohlene Hoster werden als Logos angeboten (Zupimages, Freeimage, Goopics, Imgur, Postimages, ImgBB). Klicken Sie auf ein Logo, um die Website zu öffnen, laden Sie dort Ihr Bild hoch und kopieren Sie dann den Direktlink.
- **Google-Drive**-Links (öffentliche Freigabe) und **Imgur**-Seiten werden ebenfalls automatisch erkannt und umgewandelt. Ohne Direktlink kann der Vergleich nicht generiert werden.

### VORHER und NACHHER tauschen

Die Schaltfläche mit dem Doppelpfeil zwischen den beiden Feldern tauscht die beiden Bilder mit einem Klick aus.

Bei falscher Reihenfolge muss nichts neu gemacht werden: Der Vergleich wird automatisch aktualisiert.

<img src="https://github.com/user-attachments/assets/deddff8e-bcb9-4e93-8809-9b1b7e41e18b" alt="image" style="max-width: 100%; height: auto;">

<br>

Der Vergleich hat wieder die richtige Reihenfolge.

<img src="https://github.com/user-attachments/assets/4f3ba6d7-66f0-438f-8556-408a572e9fbd" alt="image" style="max-width: 100%; height: auto;">

---

## 4. Einen Titel vergeben (automatisch übersetzt)

Es gibt fünf Titelfelder: Französisch, Englisch, Deutsch, Italienisch, Spanisch.

- Geben Sie Ihren Titel in **ein einziges** Feld ein: Nach weniger als einer Sekunde werden die anderen vier **automatisch übersetzt** (DeepL-Übersetzung).
- Jede Person sieht den Titel in **ihrer** Sprache.
- Achtung: Wenn Sie ein Feld später bearbeiten, werden die anderen vier durch die neue Übersetzung **überschrieben**, selbst wenn Sie sie individuell angepasst hatten.
- Ein einzelnes Wort wird manchmal schlecht übersetzt: Bevorzugen Sie einen kurzen Satz.
- Ohne Titel wird ein Standardtitel angezeigt („Bildvergleich“).

---

## 5. Den Vergleich anzeigen

Klicken Sie auf **Ansicht generieren** (oder **Upload bestätigen** im Dateimodus). Ein Ladekreis erscheint, dann wird der Vergleich angezeigt und ein neuer Eintrag zum Verlauf hinzugefügt.

Im Vergleichsbereich:

- Das Label **Vorher** befindet sich links, **Nachher** rechts.
- **Ziehen Sie den weißen Kreis** (den Schieberegler) nach links oder rechts, um das eine oder andere Bild sichtbar zu machen.
- Sie können ihn an jeder beliebigen Stelle entlang seiner vertikalen Linie greifen, sowohl mit der Maus als auch per Touch.

Gut zu wissen: Das VORHER-Bild wird **Pixel für Pixel** dargestellt (nützlich zur Beurteilung niedriger Auflösungen), während das NACHHER-Bild für eine klare Darstellung auch bei starkem Zoom **geglättet** wird.

---

## 6. Zoomen und verschieben

Der Zoom gilt für **beide Bilder gleichzeitig**, um exakt denselben Bereich zu vergleichen. Er reicht von 1x bis **40x**.

| Aktion | PC (Maus) | Smartphone / Tablet |
| --- | --- | --- |
| Hinein- / Herauszoomen | Mausrad oder Schaltflächen **+** und **-** | Zwei-Finger-Ziehen/Pinchen oder Schaltflächen **+** und **-** |
| Kontinuierlicher Zoom | Schaltfläche **+** oder **-** gedrückt halten | Schaltfläche **+** oder **-** gedrückt halten |
| Verschieben | Mit linker Maustaste ziehen | Mit einem Finger ziehen |
| Schneller 10x-Zoom | Doppelklick auf einen Punkt (erneuter Doppelklick = zurück zu 1x) | Doppeltipp auf einen Punkt (erneuter Doppeltipp = zurück zu 1x) |
| Alles zurücksetzen | Schaltfläche **Ansicht zurücksetzen** (erscheint, wenn gezoomt oder verschoben wurde) | ebenso |

Ein einfacher Klick auf **+** oder **-** zoomt um 50 %. Wird die Taste länger als eine Viertelsekunde gedrückt gehalten, wird der Zoom kontinuierlich und flüssig.

[zoom continu.webm](https://github.com/user-attachments/assets/3b0a320a-1d8d-4643-a0cc-fe3cca1ba2c1)

# ✨ **Funktionen**

### **Multimodaler Vergleich:**
Zeigen Sie zwei Bilder gleichzeitig an, um kleinste Unterschiede zu erkennen.

### **Interaktiver Zoom und Zurücksetzen:**

Erkunden Sie Details mit der integrierten Zoomfunktion über die Schaltflächen + und -. Eine Schaltfläche „Zurücksetzen“ erscheint automatisch, um zur ursprünglichen Ansicht zurückzukehren.
* Sie können auch das Mausrad zum Hinein- und Herauszoomen verwenden.
* Sie können auch auf Bereiche des Vergleichs doppelklicken. Dadurch wird zur Hälfte auf den angeklickten Bereich gezoomt. Ein Doppelklick entspricht „Ansicht zurücksetzen“.

<img src="https://github.com/user-attachments/assets/109d017e-fe27-4110-af55-a5bed2afc7b2"
     alt="image"
     width="100%"
     height="auto">

* Ein langes Drücken der Tasten + und - ermöglicht ebenfalls ein flüssiges Hinein- und Herauszoomen.

### **Anpassungspanel für das VORHER-Bild:**

Wenn Ihre beiden Bilder nicht perfekt deckungsgleich sind (leicht unterschiedlicher Bildausschnitt oder unterschiedliche Größe), können Sie mit diesem Panel das **VORHER-Bild** auf das NACHHER-Bild **ausrichten**.

**Öffnen**: Klicken Sie auf das **Zahnradsymbol** rechts neben dem Vergleichsbereich.

<img src="https://github.com/user-attachments/assets/b003dc58-fa33-46cf-9345-93b3283b3ca8" alt="image" style="max-width: 100%; height: auto;">

<br>
<br>

<img src="https://github.com/user-attachments/assets/c3db4cc3-cdc1-4ff3-a494-f4447d061828" alt="image" style="max-width: 100%; height: auto;">

<br>
<br>

Klicken Sie erneut darauf (oder an eine andere Stelle auf der Seite), um es zu schließen.

**Wofür ist es gut?** Es handelt sich um den „Format-agnostischen Modus (Omni-Format oder Poly-Format)“: Er ermöglicht den Vergleich von Bildern mit **unterschiedlichen Seitenverhältnissen**, beispielsweise einem Originalfoto und einer erweiterten Version mit zusätzlich KI-generiertem Inhalt oder einem anderen Zuschnitt. Vier Schieberegler passen das linke Bild relativ zum rechten an.

### Die vier Einstellungen

| Einstellung | Wirkung | Bereich |
| --- | --- | --- |
| **Zoom** | Vergrößert oder verkleinert das VORHER-Bild | -100 bis +100 |
| **Deckkraft** | Macht das VORHER-Bild transparent (praktisch zum Überlagern) | 0 bis 100 |
| **Horizontal** | Verschiebt das VORHER-Bild nach links/rechts | -100 bis +100 |
| **Vertikal** | Verschiebt das VORHER-Bild nach oben/unten | -100 bis +100 |

- Verschieben Sie den **Schieberegler** für jede Einstellung oder **klicken Sie auf die Zahl**, um einen genauen Wert einzugeben. In diesem Feld passen die kleinen Auf-/Ab-Pfeile auf ein Hundertstel genau an; halten Sie sie für schnelles Scrollen gedrückt.

<img src="https://github.com/user-attachments/assets/581a8eb8-765b-4f58-bf9b-6417481e3ae9" alt="image" style="max-width: 100%; height: auto;">

- Der kreisförmige Pfeil ↺ rechts neben einer Einstellung setzt sie auf null zurück. **Alle Werte zurücksetzen** setzt alles auf null zurück.
- **Präzisionstipp**: Ziehen Sie den **linken Rand** des Panels, um es zu verbreitern. Je länger der Schieberegler, desto feiner die Anpassung. Auf dem Smartphone im Hochformat erscheinen die Beschriftungen wieder, sobald das Panel breit genug ist.

<img src="https://github.com/user-attachments/assets/27ba5481-97e8-4c37-a7ba-9fe5a31c60d7"
     alt="image"
     width="55%"
     height="auto">

- Ihre Einstellungen werden **automatisch** im Verlaufseintrag **gespeichert** und **in den Freigabelink aufgenommen**.
- Die Pfeiltasten der Tastatur ermöglichen eine genauere Anpassung.

Sie können die Werte im Fenstermodus anpassen.

<img src="https://github.com/user-attachments/assets/d2d8c859-45e9-4aba-ab43-df862b14806b" alt="image" style="max-width: 100%; height: auto;">

Entweder aus dem Vollbild

<img src="https://github.com/user-attachments/assets/a35dfd06-0615-4914-ae8c-2dc6e0aa48bf" alt="image" style="max-width: 100%; height: auto;">

Je nach Bild werden die Werte zwischen Vollbild und Fenster aktualisiert. Logisch, weil wir im Vollbildmodus 16:9 sind und im Fenstermodus nach dem Endverhältnis des Bildes rechts.

Funktioniert auch auf Smartphones und Tablets mit Unterstützung für Bildschirmrotation (einschließlich Vollbild).

### Direkte Anpassung (mit Maus oder Finger)

Direkt unter dem Panel-Titel befindet sich eine kleine **Sperre** (ein Schiebeschalter). Standardmäßig ist sie **gesperrt**. Wenn Sie sie **entsperren** (Schalter nach links), können Sie das VORHER-Bild direkt anpassen, **nur im Bereich links vom Schieberegler**:

<img src="https://github.com/user-attachments/assets/a5ebd022-6857-437a-bbea-f31778d297ca" alt="image" style="max-width: 100%; height: auto;">

<br>
<br>

| Geste | Wirkung |
| --- | --- |
| Ziehen | Verschiebt das VORHER-Bild |
| Mausrad | Zoomt das VORHER-Bild, zentriert auf den Zeiger |
| Rechtsklick gedrückt halten + vertikale Bewegung (PC) | Feinzoom: nach oben = hineinzoomen, nach unten = herauszoomen |
| Zwei-Finger-Ziehen/Pinchen (Touch) | Zoomt und verschiebt das VORHER-Bild |

Rechts vom Schieberegler bleiben Zoom und Verschiebung die des gesamten Vergleichs. Die Sperre **springt beim Schließen des Panels automatisch zurück auf „gesperrt“**, um versehentliche Verschiebungen zu vermeiden, falls Sie vergessen, sie wieder zu sperren. Fahren Sie mit dem Mauszeiger über die Sperre, um ihren Zustand abzulesen.

Empfohlene Methode: Grobausrichtung mit der direkten Anpassung vornehmen, danach mit den Schiebereglern und eingegebenen Werten verfeinern.

## Vollbild

Die quadratische Schaltfläche unten rechts im Vergleichsbereich wechselt in den **Vollbildmodus** (und beendet ihn wieder). Sie können den Modus auch mit der **Esc**-Taste beenden.

<img src="https://github.com/user-attachments/assets/c2f70539-6400-4a7e-864a-57ac4ac5a578" alt="image" style="max-width: 100%; height: auto;">

- Zoom und Position bleiben während des Übergangs erhalten.
- Ihre Anpassungseinstellungen werden automatisch umgerechnet, um die Ausrichtung zwischen Fenster- und Vollbildmodus beizubehalten, selbst wenn die Seitenverhältnisse des Bildschirms abweichen.
- Auf dem Smartphone können Sie den Bildschirm drehen: Der gezoomte Bereich bleibt an seinem Platz.
- Wenn ein geöffnetes Anpassungspanel die Schaltfläche überdeckt, wechselt diese nach unten links.

<img src="https://github.com/user-attachments/assets/b2d2bc9b-d45a-48b1-9837-4362d2255c1f"
     alt="image"
     width="50%"
     height="auto">

---
## Ihren Vergleich teilen

1. Stellen Sie sicher, dass die Felder VORHER und NACHHER ausgefüllt sind (Links oder bereits hochgeladene Dateien).
2. Klicken Sie auf **Freigabelink kopieren**. Die Meldung „Link kopiert!“ bestätigt das Kopieren.
3. Fügen Sie den Link in eine Nachricht, eine E-Mail, ein soziales Netzwerk ein ...

Der erzeugte Link ist **kurz** (im Format `.../s/abcd1234`) und öffnet den Vergleich direkt. Er enthält Ihre Bilder, Ihre Titel in allen 5 Sprachen sowie Ihre Anpassungseinstellungen. Vorschauen (Discord, soziale Netzwerke ...) zeigen die Miniaturansicht der Anwendung.

Ihre Empfänger:

- sehen den Vergleich mit Schieberegler, Zoom und Vollbildmodus in ihrer eigenen Sprache;
- haben weder Zugriff auf Ihren Verlauf noch auf Ihre Erstellungseinstellungen.

> Die Bilder müssen unter ihrer Adresse online bleiben: Löscht der Host sie, zeigt der Link sie nicht mehr an.

---
### **Verlauf:**

Suchen und bearbeiten Sie Ihre Vergleiche mithilfe des Verlaufs in der Seitenleiste.

<img src="https://github.com/user-attachments/assets/9c200996-6cc8-43cb-b7c5-cfc8106ceb3b" alt="image" style="max-width: 100%; height: auto;">

<br>

<img src="https://github.com/user-attachments/assets/b595a627-d3d0-430a-ac10-e185bc23252e" alt="image" style="max-width: 100%; height: auto;">

<br>

Sie können jeden Vergleich einzeln löschen, kopieren oder anheften – oder aber alles über die rote Schaltfläche „Alles löschen“ entfernen (wodurch die gesamte Liste gelöscht wird). Zudem lässt sich der vollständige Verlauf im JSON-Format importieren und exportieren.

<img src="https://github.com/user-attachments/assets/8c9514c9-1355-4e82-a8ea-1272c290135d" alt="image" style="max-width: 100%; height: auto;">

<br>

Wenn Sie den Verlauf importieren, während Einträge vorhanden sind, die mit der JSON-Datei identisch sind, erscheint ein Popup-Fenster mit der Frage, ob Sie "ersetzen", "eine Kopie hinzufügen" oder einfach "abbrechen" möchten. Zudem gibt es einen Umschalter (standardmäßig deaktiviert), mit dem Sie in den Modus „Alles ersetzen“ / „Alles verwerfen“ wechseln können, um alle identischen Einträge auf einmal zu ersetzen. Sie können das Popup-Fenster jederzeit über das kleine Kreuz oben rechts schließen.

<img src="https://github.com/user-attachments/assets/030bed3f-e963-4008-a47b-3eb5a3bb7a9a" alt="image" style="max-width: 100%; height: auto;">
<img src="https://github.com/user-attachments/assets/67bf074b-0722-42c9-9dae-08b8e1ada38c" alt="image" style="max-width: 100%; height: auto;">

<br>

Wenn Sie einen Teil des Verlaufs mit ein oder zwei Klicks exportieren oder löschen möchten, können Sie einen der Einträge (+/- 2 Sekunden) gedrückt halten, wodurch alle Einträge in den Auswahlmodus versetzt werden.

<img src="https://github.com/user-attachments/assets/34aa3d76-862a-475c-8e0b-185a904d1b56" alt="image" style="max-width: 100%; height: auto;">

Anschließend können Sie einen oder mehrere Einträge auswählen, die Sie exportieren oder löschen möchten. Beispiel:

<img src="https://github.com/user-attachments/assets/dd696a8e-10a1-49e1-a9a5-897f0abc9a6f" alt="image" style="max-width: 150%; height: auto;">

Selbstverständlich steht Ihnen die Schaltfläche „Alle auswählen“ zur Verfügung, um alle Einträge auszuwählen. Dies ist ideal, wenn Sie einige wenige Einträge (z. B. 2 oder 3) aus einer großen Anzahl von Verlaufseinträgen entfernen möchten.

<img src="https://github.com/user-attachments/assets/9ba11926-e6ac-427e-946c-87f7a264ebfd" alt="image" style="max-width: 100%; height: auto;">

Mit der dritten Taste können Sie den Auswahlmodus einfach verlassen und den Vorgang abbrechen.

<img src="https://github.com/user-attachments/assets/60551fc3-5281-4cc1-9ade-bbbe9d81354f" alt="image" style="max-width: 100%; height: auto;">

### **Neuordnung der Historien-Einträge:**

Im Auswahlmodus können Sie Historien-Einträge verschieben – entweder einzeln oder in Gruppen.

<img src="https://github.com/user-attachments/assets/ce412b44-5a7d-4ccf-a194-c63105ba8926"
     alt="image"
     width="36%"
     height="auto">

### **Bearbeitungsmodus:**

Wenn Sie einen Vergleich über die erstellten Einträge öffnen, erscheint die Schaltfläche „Bearbeitungsmodus beenden“. Sie müssen die Seite also nicht neu laden, um den aktuell angezeigten Vergleich zu verlassen.

<img src="https://github.com/user-attachments/assets/7ffccbcd-42d7-4edf-a0bb-ea277ae09f40" alt="image" style="max-width: 100%; height: auto;">

### **Erweiterte Kompatibilität:**
Funktioniert mit Google Drive-Links sowie mit jedem externen Image-Hosting-Dienst, sofern es sich um Direktlinks handelt: Andernfalls kann der Vergleich nicht generiert werden. Läuft perfekt auf Touch-Geräten wie Smartphones und Tablets.

### **Anpassbare Benutzeroberfläche:**
* Wechseln Sie je nach Vorliebe zwischen Dunkel- und Hellmodus.
* Intelligente Theme-Steuerung basierend auf den Standardeinstellungen Ihres Browsers.

### **Mehrsprachig:**
* Integrierte Unterstützung für den Sprachwechsel mit einem Klick. Fünf Sprachen verfügbar:
    - Französisch
    - Englisch
    - Deutsch
    - Italienisch
    - Spanisch
* Intelligente Standard-Sprachsteuerung basierend auf der Browsersprache. Falls die Browsersprache nicht verfügbar ist, wird standardmäßig Englisch gewählt.

### **Weitere grafische Elemente:**
* Besucherzähler unten rechts neben den Credits hinzugefügt (Achtung: bei aktiviertem Werbeblocker nicht sichtbar).
* GitHub-Link zur Dokumentation links neben den Credits hinzugefügt.

# 🚀 **Bedienungsanleitung**

### **Links abrufen (wenn Modus „URL-Links einfügen“ aktiv ist):**
Kopieren Sie die URL Ihrer Bilder (Google Drive, Imgur oder andere).

### **Anzeige konfigurieren:**
Fügen Sie die Links in die entsprechenden Felder ein und geben Sie einen Vergleichstitel an. Dieser wird automatisch in die anderen Sprachen übersetzt, in die jeweiligen Titelfelder.

### **„Durchsuchen“ nutzen (wenn Modus „Upload via ImgBB“ aktiv ist):**
Navigieren Sie zum Ordner Ihrer Bilder, um diese zu importieren.
Oder ziehen Sie Ihre Bilder direkt per Drag-and-drop hinein.

### **Generieren:**
Klicken Sie im Modus „URL-Links einfügen“ auf die Schaltfläche „Anzeige generieren“, um den Vergleich anzuzeigen, oder im Modus „Upload via ImgBB“ auf „Hochladen bestätigen“.

### **Analysieren:**
Verwenden Sie am PC die Maus oder auf einem Touchscreen Ihre Finger, um bei Bedarf in bestimmte Bereiche hineinzuzoomen.

### **Link kopieren:**
Klicken Sie auf „Freigabelink kopieren“, um einen Freigabelink zu erstellen.


## 📺 Tutorial: Wie man das Vergleichstool nutzt

Lernen Sie, wie Sie Ihre Bilder integrieren und mit wenigen Klicks eine Vergleichsansicht erstellen. Dieses Video zeigt Ihnen, wie Sie **Direktlinks** von verschiedenen unterstützten Bildhosting-Diensten abrufen können.

![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)

<p align="center">
<a href="https://www.youtube.com/watch?v=KWQblJgHV18">
<img src="https://img.youtube.com/vi/KWQblJgHV18/maxresdefault.jpg" alt="Tutorial Bildvergleich" width="100%">
</a>
</p>

### 🛠️ Behandelte Kernpunkte:
* **Bildhosting:** Verwendung von Zupimages, Freeimage.host, ImgBB, PostImage und Imgur.
* **Extrahieren von Direktlinks:** Wie man die URL abruft, die auf `.jpg`, `.png` oder `.webp` endet (unerlässlich für die Anzeige).
* **Anpassung:** Ändern der Titel (FR, EN, IT, ES, DE) und Verwaltung des Vollbildmodus.
* **Teilen:** Generierung eines eindeutigen Links, um Ihren Vergleich zu teilen. Ich habe die TinyURL-API hinzugefügt, um den Freigabelink zu kürzen. Es öffnet sich also ein neues Fenster, aber Sie können auf den Vorschaubereich klicken, um direkt zum Bildvergleich zu gelangen.
* **Auflösung:** Unterstützung von hochauflösenden Bildern. Bitte beachten Sie, dass das Laden der Bilder etwas länger dauern kann, bevor sie angezeigt werden.