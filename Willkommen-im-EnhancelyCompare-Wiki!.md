<h1 align="center"><b>EnhancelyCompare - Benutzerhandbuch</b></h1>

**Vergleichen Sie zwei Bilder mit einem Vorher/Nachher-Schieberegler, zoomen Sie bis auf Pixelebene heran und teilen Sie das Ergebnis mit einem einfachen Link.**

Online-Anwendung: <https://enhancelycompare.pages.dev>

- Autor: Harald de Luca

EnhancelyCompare ist ein leichtgewichtiges und intuitives Web-Tool zum Gegenüberstellen zweier Bilder. Es ermöglicht eine präzise visuelle Analyse per Zoom, bietet helle und dunkle Designs und funktioniert sowohl auf dem PC als auch auf Smartphone und Tablet. Ich habe es mithilfe von Google Gemini und anschließend mit Claude Sonnet entwickelt.

---

## Inhaltsverzeichnis

1. [Erste Schritte in 1 Minute](#1-erste-schritte-in-1-minute)
2. [Den Bildschirm entdecken](#2-den-bildschirm-entdecken)
3. [Ihre beiden Bilder hinzufügen](#3-ihre-beiden-bilder-hinzufügen)
4. [Einen Titel vergeben (automatisch übersetzt)](#4-einen-titel-vergeben-automatisch-übersetzt)
5. [Den Vergleich anzeigen](#5-den-vergleich-anzeigen)
6. [Zoomen und verschieben](#6-zoomen-und-verschieben)
7. [Das Anpassungspanel für das VORHER-Bild](#7-das-anpassungspanel-für-das-vorher-bild)
8. [Vollbild](#8-vollbild)
9. [Ihren Vergleich teilen](#9-ihren-vergleich-teilen)
10. [Der Verlauf (Seitenleiste)](#10-der-verlauf-seitenleiste)
11. [Ihren Verlauf sichern und wiederherstellen](#11-ihren-verlauf-sichern-und-wiederherstellen)
12. [Sprache und Design](#12-sprache-und-design)
13. [Häufig gestellte Fragen und Fehlerbehebung](#13-häufig-gestellte-fragen-und-fehlerbehebung)
14. [Spickzettel für Gesten](#14-spickzettel-für-gesten)

---

# ✨ **Funktionen**

## 1. Erste Schritte in 1 Minute

1. Öffnen Sie die Anwendung in Ihrem Browser (PC, Smartphone oder Tablet).

<img src="https://github.com/user-attachments/assets/945a2582-0628-40b4-9cf5-68e732d0bb8b" alt="image" style="max-width: 100%; height: auto;">

<br>

<img src="https://github.com/user-attachments/assets/917e2579-bd3a-4ee4-bbfb-876b018030b5" alt="image" style="max-width: 100%; height: auto;">

<br>

<img src="https://github.com/user-attachments/assets/3ae0f6f2-5e33-4d28-8a38-c368c58a9f63" alt="image" style="max-width: 100%; height: auto;">

<br>

<img src="https://github.com/user-attachments/assets/1d480391-19d7-4ff1-8763-9ad0850718b1" alt="image" style="max-width: 100%; height: auto;">

2. Klicken Sie auf **Durchsuchen (VORHER)** und wählen Sie Ihr erstes Bild, dann auf **Durchsuchen (NACHHER)** für das zweite.
3. Klicken Sie auf **Upload bestätigen**.
4. Ziehen Sie den weißen Schieberegler in der Mitte des Bildes, um zu vergleichen.
5. Klicken Sie auf **Freigabelink kopieren**, um den Vergleich an jemanden zu senden.

Das ist alles. Der Rest dieses Handbuchs erläutert jede Funktion im Detail.

> Video: Ein Tutorial zeigt, wie Sie Direktlinks von Bildhostern erhalten: <https://www.youtube.com/watch?v=KWQblJgHV18>

[↑ Zurück zum Inhaltsverzeichnis](#inhaltsverzeichnis)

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

[↑ Zurück zum Inhaltsverzeichnis](#inhaltsverzeichnis)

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

Gut zu wissen:

Sie können Modus 1 und Modus 2 kombinieren. Wenn Sie beispielsweise bereits ein Bild im WebP-Format haben (ein erneutes Hochladen als WebP kann die Qualität leicht beeinträchtigen, da es bereits komprimiert ist, und eine erneute Komprimierung schadet wie bei jedem verlustbehafteten Format), erstellen Sie einen Link bei Ihrem Hoster und fügen Sie ihn in das Linkfeld von Modus 2 ein. Wechseln Sie anschließend zurück zu Modus 1, laden Sie Ihr 2. Bild hoch und bestätigen Sie die Übertragung. Umgekehrt funktioniert es ebenfalls, da jeder Upload über Modus 1 den Bildlink in Modus 2 erzeugt.

### VORHER und NACHHER tauschen

Die Schaltfläche mit dem Doppelpfeil zwischen den beiden Feldern tauscht die beiden Bilder mit einem Klick aus.

Bei falscher Reihenfolge muss nichts neu gemacht werden: Der Vergleich wird automatisch aktualisiert.

<img src="https://github.com/user-attachments/assets/deddff8e-bcb9-4e93-8809-9b1b7e41e18b" alt="image" style="max-width: 100%; height: auto;">

<br>

Der Vergleich hat wieder die richtige Reihenfolge.

<img src="https://github.com/user-attachments/assets/4f3ba6d7-66f0-438f-8556-408a572e9fbd" alt="image" style="max-width: 100%; height: auto;">

[↑ Zurück zum Inhaltsverzeichnis](#inhaltsverzeichnis)

---

## 4. Einen Titel vergeben (automatisch übersetzt)

Es gibt fünf Titelfelder: Französisch, Englisch, Deutsch, Italienisch, Spanisch.

- Geben Sie Ihren Titel in **ein einziges** Feld ein: Nach weniger als einer Sekunde werden die anderen vier **automatisch übersetzt** (DeepL-Übersetzung).
- Jede Person sieht den Titel in **ihrer** Sprache.
- Achtung: Wenn Sie ein Feld später bearbeiten, werden die anderen vier durch die neue Übersetzung **überschrieben**, selbst wenn Sie sie individuell angepasst hatten.
- Ein einzelnes Wort wird manchmal schlecht übersetzt: Bevorzugen Sie einen kurzen Satz.
- Ohne Titel wird ein Standardtitel angezeigt („Bildvergleich“).

[↑ Zurück zum Inhaltsverzeichnis](#inhaltsverzeichnis)

---

## 5. Den Vergleich anzeigen

Klicken Sie auf **Ansicht generieren** (oder **Upload bestätigen** im Dateimodus). Ein Ladekreis erscheint, dann wird der Vergleich angezeigt und ein neuer Eintrag zum Verlauf hinzugefügt.

Im Vergleichsbereich:

- Das Label **Vorher** befindet sich links, **Nachher** rechts.
- **Ziehen Sie den weißen Kreis** (den Schieberegler) nach links oder rechts, um das eine oder andere Bild sichtbar zu machen.
- Sie können ihn an jeder beliebigen Stelle entlang seiner vertikalen Linie greifen, sowohl mit der Maus als auch per Touch.

Gut zu wissen: Das VORHER-Bild wird **Pixel für Pixel** dargestellt (nützlich zur Beurteilung niedriger Auflösungen), während das NACHHER-Bild für eine klare Darstellung auch bei starkem Zoom **geglättet** wird.

[↑ Zurück zum Inhaltsverzeichnis](#inhaltsverzeichnis)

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

- Ein einfacher Klick auf **+** oder **-** zoomt um 50 %. Wird die Taste länger als eine Viertelsekunde gedrückt gehalten, wird der Zoom kontinuierlich und flüssig.

[zoom continu.webm](https://github.com/user-attachments/assets/3b0a320a-1d8d-4643-a0cc-fe3cca1ba2c1)

- Schneller 10x-Zoom

<img src="https://github.com/user-attachments/assets/109d017e-fe27-4110-af55-a5bed2afc7b2"
     alt="image"
     width="100%"
     height="auto">

[↑ Zurück zum Inhaltsverzeichnis](#inhaltsverzeichnis)

---

## 7. Anpassungspanel für das VORHER-Bild:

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

[Test des neuen Verriegelungsknopfs.webm](https://github.com/user-attachments/assets/170b808b-4aa2-47f3-8fe4-8140aefdc783)

Empfohlene Methode: Grobausrichtung mit der direkten Anpassung vornehmen, danach mit den Schiebereglern und eingegebenen Werten verfeinern.

[↑ Zurück zum Inhaltsverzeichnis](#inhaltsverzeichnis)

---

## 8. Vollbild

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

[↑ Zurück zum Inhaltsverzeichnis](#inhaltsverzeichnis)

---

## 9.  Ihren Vergleich teilen

1. Stellen Sie sicher, dass die Felder VORHER und NACHHER ausgefüllt sind (Links oder bereits hochgeladene Dateien).
2. Klicken Sie auf **Freigabelink kopieren**. Die Meldung „Link kopiert!“ bestätigt das Kopieren.
3. Fügen Sie den Link in eine Nachricht, eine E-Mail, ein soziales Netzwerk ein ...

Der erzeugte Link ist **kurz** (im Format `.../s/abcd1234`) und öffnet den Vergleich direkt. Er enthält Ihre Bilder, Ihre Titel in allen 5 Sprachen sowie Ihre Anpassungseinstellungen. Vorschauen (Discord, soziale Netzwerke ...) zeigen die Miniaturansicht der Anwendung.

Ihre Empfänger:

- sehen den Vergleich mit Schieberegler, Zoom und Vollbildmodus in ihrer eigenen Sprache;
- haben weder Zugriff auf Ihren Verlauf noch auf Ihre Erstellungseinstellungen.

> Die Bilder müssen unter ihrer Adresse online bleiben: Löscht der Host sie, zeigt der Link sie nicht mehr an.

[↑ Zurück zum Inhaltsverzeichnis](#inhaltsverzeichnis)

---

## 10. Der Verlauf (Seitenleiste)

Öffnen Sie die Seitenleiste mit dem Pfeil am linken Rand. Jeder erstellte Vergleich wird dort **automatisch** und **ausschließlich in Ihrem Browser** gespeichert.

<img src="https://github.com/user-attachments/assets/9c200996-6cc8-43cb-b7c5-cfc8106ceb3b" alt="image" style="max-width: 100%; height: auto;">

<br>

<img src="https://github.com/user-attachments/assets/b595a627-d3d0-430a-ac10-e185bc23252e" alt="image" style="max-width: 100%; height: auto;">

<br>

### Was jede Karte anzeigt

Miniaturansicht, Titel (in Ihrer Sprache), Aufnahmedatum des Fotos (falls in den EXIF-Metadaten vorhanden), Auflösung, Format und Dateigröße jedes Bildes, Erstellungsdatum (mit dem Hinweis „geändert“, falls Sie es bearbeitet haben).

### Aktionen

| Aktion | Wie |
| --- | --- |
| Einen Vergleich **öffnen** | Auf die Karte klicken |
| **Anheften** (bleibt oben in der Liste) | Mit der Maus über die Karte fahren und auf die Stecknadel klicken |
| **Duplizieren** | Kopiersymbol: Erstellt eine Kopie direkt unter dem Original |
| **Löschen** | Papierkorbsymbol |
| **Alle löschen** | Rote Schaltfläche oben in der Leiste (mit Bestätigung) |

<img src="https://github.com/user-attachments/assets/8c9514c9-1355-4e82-a8ea-1272c290135d" alt="image" style="max-width: 100%; height: auto;">

<br>

Wenn Sie auf die Kopieren-Schaltfläche klicken, erhält die kopierte Karte den Hinweis „(Kopie)“, um sie vom Original zu unterscheiden.

<img src="https://github.com/user-attachments/assets/38593077-4bf6-4610-9a6e-6f96648d25ec" alt="image" style="max-width: 100%; height: auto;">

### Bearbeitungsmodus

Beim Öffnen einer Karte befinden Sie sich im **Bearbeitungsmodus**: Jede Änderung an einem Titel, Link oder einer Einstellung wird direkt in diesem Eintrag gespeichert. Die grüne Schaltfläche **Bearbeitungsmodus beenden** bringt Sie zurück zu dem, was Sie vorher hatten, ohne den Eintrag zu verändern.

<img src="https://github.com/user-attachments/assets/7ffccbcd-42d7-4edf-a0bb-ea277ae09f40" alt="image" style="max-width: 100%; height: auto;">

* In diesem Modus können Sie Titel bearbeiten, die 2 Bilder vertauschen und Links bearbeiten. Entweder über Modus 1 oder über Modus 2.

### Mehrfachauswahl und Neuordnung

- **Langes Drücken** (ca. 2 Sekunden) auf eine Karte: aktiviert die Mehrfachauswahl. Kontrollkästchen erscheinen.

<img src="https://github.com/user-attachments/assets/34aa3d76-862a-475c-8e0b-185a904d1b56" alt="image" style="max-width: 100%; height: auto;">

- Wählen Sie anschließend einen oder mehrere Einträge zum Exportieren oder Löschen aus. Beispiel:

<img src="https://github.com/user-attachments/assets/dd696a8e-10a1-49e1-a9a5-897f0abc9a6f" alt="image" style="max-width: 100%; height: auto;">

- Eine kleine Leiste bietet: **Alle auswählen**, **Auswahl löschen**, **Abbrechen**. Die Schaltfläche **Exportieren** exportiert dann nur die Auswahl.

<img src="https://github.com/user-attachments/assets/ff6967c0-674e-4fa6-9844-87f6e7194fad" alt="image" style="max-width: 100%; height: auto;">

- **Alle auswählen** aktiviert alle Einträge mit einem Klick (praktisch, um danach einzelne abzuwählen).

<img src="https://github.com/user-attachments/assets/9ba11926-e6ac-427e-946c-87f7a264ebfd" alt="image" style="max-width: 100%; height: auto;">

- Die dritte Schaltfläche beendet einfach den Auswahlmodus.

<img src="https://github.com/user-attachments/assets/60551fc3-5281-4cc1-9ade-bbbe9d81354f" alt="image" style="max-width: 100%; height: auto;">

### Neuordnung der Historien-Einträge

**Ziehen Sie per Drag-and-drop** im Auswahlamodus eine Karte (oder eine gesamte ausgewählte Gruppe), um sie in der Liste zu verschieben. Ein gestrichelter Rahmen zeigt, wo sie landet, und die Liste scrollt an den Rändern automatisch.

<img src="https://github.com/user-attachments/assets/ce412b44-5a7d-4ccf-a194-c63105ba8926"
     alt="image"
     width="36%"
     height="auto">

[↑ Zurück zum Inhaltsverzeichnis](#inhaltsverzeichnis)

---

## 11. Ihren Verlauf sichern und wiederherstellen

Ihr Verlauf wird **in Ihrem Browser** gespeichert. Er verschwindet, wenn Sie Websitedaten löschen oder das Gerät wechseln. **Exportieren Sie ihn regelmäßig.**

- **Exportieren**: Lädt eine Datei `enhancely-history-JJJJ-MM-TT.json` herunter, die den gesamten Verlauf enthält.
- **Importieren**: Wählen Sie eine oder mehrere exportierte `.json`-Dateien aus. Neue Einträge werden hinten angefügt.
- Falls ein Eintrag bereits existiert (gleiche VORHER-/NACHHER-Bilder), bietet ein Fenster folgende Optionen:
  - **Ersetzen**: Der Import überschreibt den vorhandenen Eintrag;
  - **Kopie hinzufügen**: Behält beide Einträge, die Kopie wird unter dem Original platziert;
  - **Abbrechen** (oder das Schließen-Symbol): Bricht den gesamten Import ab.
- Der Schalter **„Auf gesamten Stapel anwenden“** verwandelt die Schaltflächen in **Alle ersetzen** / **Alle abbrechen**, damit Sie nicht erneut gefragt werden.

<img src="https://github.com/user-attachments/assets/030bed3f-e963-4008-a47b-3eb5a3bb7a9a" alt="image" style="max-width: 100%; height: auto;">
<img src="https://github.com/user-attachments/assets/67bf074b-0722-42c9-9dae-08b8e1ada38c" alt="image" style="max-width: 100%; height: auto;">

Tipp: Der Export/Import eignet sich auch, um Ihren Verlauf von einem PC auf ein Smartphone zu übertragen.

[↑ Zurück zum Inhaltsverzeichnis](#inhaltsverzeichnis)

---

## 12. Sprache und Design

- **Sprache**: Flaggenmenü in der Kopfzeile (Französisch, Englisch, Deutsch, Italienisch, Spanisch). Zu Beginn wird Ihre Browsersprache gewählt. Das Scrollen mit dem Mausrad über der Schaltfläche wechselt durch die Sprachen.

- **Design**: Schaltfläche **Helles Design / Dunkles Design** (Sonne oder Mond auf kleinen Bildschirmen). Ihre Auswahl wird gespeichert. Beim ersten Besuch richtet sich das Design nach Ihrem Browser oder System und die Sprache der Benutzeroberfläche nach Ihrem Browser (Englisch, falls nicht verfügbar).

### Weitere grafische Elemente

  - Besucherzähler unten auf der Seite, rechts neben den Credits (nicht sichtbar, wenn ein Werbeblocker aktiv ist).
  - GitHub-Link zur Dokumentation des Bildvergleichers, links neben den Credits.

[↑ Zurück zum Inhaltsverzeichnis](#inhaltsverzeichnis)

---

## 13. 🛠️ Häufig gestellte Fragen und Fehlerbehebung

- **„Fehler: Ungültiger Link oder großes Bild“**
Der Link ist kein Direktlink, das Bild existiert nicht mehr oder der Hoster blockiert es. Öffnen Sie den Link in einem neuen Tab: Sie sollten nur das Bild sehen, ohne umgebende Webseite.

- **Das Hochladen einer Datei schlägt fehl**
Überprüfen Sie das Format (JPEG, PNG, WebP, GIF, AVIF) und die Dateigröße (maximal 60 MB). Versuchen Sie es erneut oder laden Sie das Bild selbst auf einen Hoster hoch und nutzen Sie dann den URL-Modus.

- **„Zu viele Anfragen, versuchen Sie es in einigen Minuten erneut“**
Ein Limit schützt den Dienst (etwa 150 Anfragen alle 10 Minuten pro Verbindung). Warten Sie einige Minuten.

- **Mein Verlauf ist verschwunden**
Der Verlauf hängt von Ihrem Browser ab (gelöschte Websitedaten, privates Surfen, anderer Browser). Importieren Sie Ihre letzte `.json`-Sicherung.

- **Die beiden Bilder decken sich nicht richtig**
Nutzen Sie das Anpassungspanel (Abschnitt 7).

- **Der geteilte Link zeigt die Bilder nicht mehr an**
Der Hoster hat sie wahrscheinlich gelöscht. Laden Sie sie erneut hoch und erstellen Sie einen neuen Link.

- **Ein sehr großes Bild (über 100 Millionen Pixel) wirkt auf meinem Telefon weniger scharf**
Einige Geräte begrenzen den Grafikspeicher: Das Bild wird dort automatisch verkleinert. Auf PC und aktuellen Tablets bleibt die volle Auflösung erhalten.

- **Sind meine Bilder privat?**
Sie werden öffentlich beim Hoster (ImgBB) oder dem von Ihnen gewählten Hoster gespeichert: Jeder mit dem Link kann sie sehen. Laden Sie keine vertraulichen Bilder hoch. Die Anwendung verwendet keine Cookies.

---

## 📺 Video-Tutorial

Ein Video führt Schritt für Schritt durch das Tool: **Direktlinks** bei unterstützten Hostern abrufen (Zupimages, Freeimage.host, ImgBB, Postimages, Imgur), Titel in allen fünf Sprachen bearbeiten, den Vollbildmodus nutzen und einen Freigabelink erstellen:

![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)

<p align="center">

<a href="https://www.youtube.com/watch?v=KWQblJgHV18">

<img src="https://img.youtube.com/vi/KWQblJgHV18/maxresdefault.jpg" alt="Bildvergleich-Tutorial" width="100%">

[↑ Zurück zum Inhaltsverzeichnis](#inhaltsverzeichnis)

---

## 14. Spickzettel für Gesten

| Ich möchte ... | PC | Mobilgerät |
| --- | --- | --- |
| Vergleichen | Weißen Schieberegler ziehen | Weißen Schieberegler ziehen |
| Zoomen | Mausrad oder **+** / **-** | Pinchen oder **+** / **-** |
| Schnell auf einen Punkt zoomen | Doppelklick | Doppeltipp |
| Verschieben (gezoomt) | Ziehen | Ziehen |
| VORHER-Bild neu ausrichten | Zahnrad > entsperren > ziehen / Mausrad / Rechtsklick | Zahnrad > entsperren > ziehen / pinchen |
| Vollbild | Quadratschaltfläche oder **Esc** zum Beenden | Quadratschaltfläche |
| Teilen | **Freigabelink kopieren** | ebenso |
| Mehrfachauswahl | Langes Drücken auf eine Karte | Langes Drücken auf eine Karte |

[↑ Zurück zum Inhaltsverzeichnis](#inhaltsverzeichnis)

---

*EnhancelyCompare – Erstellt von Harald de Luca. Projekt unterstützen: <https://paypal.me/HaraldDL>*