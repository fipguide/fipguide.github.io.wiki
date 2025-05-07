# Einstieg

Dieses Wiki beschreibt, wie Informationen im FIPGuide angepasst und hinzugefügt werden können. Bei weiteren Fragen helfen wir unter nextstop@fipguide.org gerne.

Dieser Guide richtet sich an Nutzerinnen und Nutzer ohne Vorerfahrung in der Nutzung von GitHub. Wenn du bereits Erfahrung mitbringst, kannst du deine eigene Entwicklungsumgebung nutzen und direkt zur [Bearbeitung](#bearbeitung) springen, um zu sehen, welche Dateien du anpassen kannst.

Wenn du Informationen beitragen möchtest, ohne sie selbst zu bearbeiten, schicke sie uns gerne einfach an nextstop@fipguide.org oder nutze unser [Kontaktformular](https://fipguide.org/de/contact)

Der aktuellen Bearbeitungsstand der Informationen für Betreiber ist hier zu finden: [Content Status](https://github.com/orgs/fipguide/projects/3)

# Vorbereitung

Diese [Github-Seite des Projekts](https://github.com/fipguide/fipguide.github.io) und ihr Inhalt wird im folgenden als _Repository_ bezeichnet.

1. Um Informationen bearbeiten zu können, musst du mit deinem GitHub Konto angemeldet sein. Wenn du noch kein kostenloses Konto besitzt, erstelle dir eins.
2. Zur Qualitätssicherung kann nicht jeder direkt in diesem Repository Informationen bearbeiten. Daher musst du dir vor der ersten Bearbeitung einen _Fork_ erstellen. Um einen Fork des Repositorys zu erstellen, öffne es zunächst: https://github.com/fipguide/fipguide.github.io
3. Erstelle einen Fork mit dem Button _Fork_:  
   ![Fork erstellen](images/fork1.png)
4. Wenn du bereits einen Fork in der Vergangenheit des Projekts erstellt hast, wird kein neuer Fork benötigt. Bitte aktualisiere deinen Fork aber über den Button _Sync Fork_:  
   ![Fork aktualisieren](images/sync.png)
5. Erstelle den Fork im Bereich deines persönlichen Nutzers als _Owner_. Die anderen Felder sind optional und können die Standardwerte behalten. Der Fork kann mit _Create Fork_ jetzt erstellt werden:  
   ![Fork erstellen Details](images/fork2.png)
6. Du verfügst jetzt über deine persönliche Kopie des FIPGuides. Um Dateien zu bearbeiten drücke die Taste "." auf der Tastatur während du deinen Fork geöffnet hast oder ändere das ".com" in der URL zu ".dev" (_https://github.com/YOURNAME/fipguide.github.io_ wird zu _https://github.dev/YOURNAME/fipguide.github.io_). Hier kannst du Dateien bearbeiten. Mehr dazu in unter [Informationen bearbeiten](#Informationen_bearbeiten). Du kannst auch die Preview Fuktion nutzen, um eine Vorschau deiner Änderungen zu sehen.
7. Nach deiner Bearbeitung der Dateien kannst du die Quellcodeverwaltung im Menü auf der linken Seite öffnen. Hier findest du einer Übersicht über alle deine vorgenommen Änderungen. Bitte stelle sicher, dass nur beabsichtigte Änderungen in dieser Übersicht sichtbar sind. Anschließend kannst du eine Nachricht eingeben. Diese dient als Kurzinfo über deiner vorgenommenen Änderungen zur späteren Identifizierung. Um die Anpassung zu Speichern drücke auf den Button _Commit und Push_, um die Änderungen in deinem Fork zu speichern:  
   ![Quellcodeverwaltung](images/commit.png)
8. Wechsel nun zurück in deinen Fork. Drücke dazu das Menü links und wähle _Zu Repository wechseln_:  
   ![Zurück zum Repository](images/back.png)
9. Nun kannst du zum späteren Zeitpunkt erneut Bearbeitungen vornehmen. Wenn die Änderungen auf der FIPGuide Website angezeigt werden sollen, müssen die Änderungen aus dem Fork in das Hauptrepository/projekt der Website überführt werden. Nutze dafür die Funktion _Contribute_ -> _Open Pull Request_:  
   ![Zum Hauptrepository contributen](images/contribute.png)
10. Hier kann jetzt die Überführung der Änderungen angefordert werden (Pull Request). Wir prüfen alle eingehenden Änderungen auf fachliche und technische Korrektheit. Im Idealfall gibst du uns dafür eine passende Überschrift und bei Bedarf Details zu den Änderungen im Beschreibungsfeld. Anschließend kannst du deine Änderungen an uns übermitteln:  
    ![Pull Request](images/pr.png)
11. Solange deine Änderungen noch nicht akzeptiert sind kannst du jederzeit noch Änderungen vornehmen, die Teil deines Pull Requests werden. Wir prüfen deine Änderungen und übernehmen sie anschließend in die Hauptwebsite. Vielen Dank für deiner Unterstützung. 🎉

# Bearbeitung

## Ordnerstruktur

Die Dateien sind nach folgender Ordnerstruktur aufgebaut

```bash
FIPGuide
├── ... (nicht relevant für fachliche Inhalte)
├── content
│   ├── country #1
│   │   └── <country X> #2
│   │       ├── images #3
│   │       │   └── <image X>.webp #4
│   │       ├── index.de.md #5
│   │       └── index.en.md #6
│   ├── news #7
│   │   └── <news X> #8
│   │       ├── images #9
│   │       │   └── <image X>.webp #10
│   │       ├── image.webp #11
│   │       ├── index.de.md #12
│   │       └── index.en.md #13
│   ├── operator #14
│   │   └── <operator X> #15
│   │       ├── images #16
│   │       │   └── <image X>.webp #17
│   │       ├── index.de.md #18
│   │       └── index.en.md #19
│   └── ... (weitere Dateien für Datenschutzerklärung, Impressum, Kontakt, Startseite, ...)
├── ... (nicht relevant für fachliche Inhalte)
```

**#1**: Übergeordneter Ordner für Länder.  
**#2**: Ein Ordner pro Land für Informationen über dieses. Bezeichnung: _Englischer Name des Landes_  
**#3**: Bilderordner des Landes. Bezeichnung: _images_  
**#4**: Alle Bilder eines Landes, bevorzugt im .webp Format.  
**#5**: Artikel mit Landesinformationen in deutscher Sprache. Bezeichnung: _index.de.md_  
**#6**: Artikel mit Landesinformationen in englischer Sprache. Bezeichnung: _index.en.md_  
**#7**: Übergeordneter Ordner für Newsartikel.  
**#8**: Ein Ordner pro Newsartikel. Bezeichnung: _aufsteigende Zahl_  
**#9**: Zusätzlicher Bilderordner des Newsartikels. Optional bei Bedarf. Bezeichnung: _images_  
**#10**: Zusätzliche Bilder eines Newsartikels, bevorzugt im .webp Format.  
**#11**: Vorschaubild eines Newsartikels welches auf der Artikelseite und in der Vorschau auf der Startseite angezeigt wird im .webp Format.  
**#12**: Newsartikel in deutscher Sprache. Bezeichnung: _index.de.md_  
**#13**: Newsartikel in englischer Sprache. Bezeichnung: _index.en.md_  
**#14**: Übergeordneter Ordner für Bahnbetreiber.  
**#15**: Ein Ordner pro Bahnbetreiber für Informationen über diesen. Bezeichnung: _Abkürzung des Bahnbetreibers_  
**#16**: Bilderordner des Bahnbetreibers. Bezeichnung: _images_  
**#17**: Alle Bilder eines Bahnbetreibers, bevorzugt im .webp Format.  
**#18**: Artikel mit Informationen zum Bahnbetreiber in deutscher Sprache. Bezeichnung: _index.de.md_  
**#19**: Artikel mit Informationen zum Bahnbetreiber in englischer Sprache. Bezeichnung: _index.en.md_

## Format

Für das Schreiben von Textinhalten wird das Markdown Format genutzt. Markdown ist eine einfache Auszeichnungssprache, die es ermöglicht, Text in einem leicht lesbaren und bearbeitbaren Format zu schreiben. Im Internet sind zahlreiche Anleitungen für die Formattierung mit Markdown zu finden, z.B. der [Github Markdown Guide](https://docs.github.com/de/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax).

## Mehrsprachigkeit

Inhalte in verschiedenen Sprachen werden durch die Verwendung von Sprachkürzeln in den Dateinamen codiert. Beispielsweise wird eine deutsche Version einer Datei mit dem Suffix `.de.md` und eine englische Version mit dem Suffix `.en.md` versehen. Diese Suffixe werden automatisch erkannt und die Inhalte werden in der entsprechend Spracheinstellungen der Website dargestellt.

## Lizenzrechte von Bildern

Es dürfen nur lizenzfreie Bilder verwendet werden, die für nicht-kommerzielle Nutzung freigegeben sind. Im Idealfall sollten diese Bilder keine Urhebernennung erfordern. Falls eine Urhebernennung notwendig ist, muss der Name des Erstellers im Text beim Bild angegeben werden.

## Informationen bearbeiten

Bestehende Informationen im Markdown Format können einfach angepasst werden. Wenn möglich sollten Informationen immer mindestens in Deutsch und Englisch angepasst werden.

Die bestehenden Vorlagen und Strukturen können als Orientierung genutzt werden, Abweichungen vom Standard sind in angemessenen Situationen möglich. Ein einheitliches Gesamtbild sollte jedoch zur einfacheren Orientierung versucht werden zu bewahren.

Eine Textseite beginnt immer mit einem Abschnitt aus mindestens folgenden Metadaten:

```
---
draft: <Veröffentlichungsstatus true/false>
title: "<Landesname oder Abkürzung der Bahngesellschaft in Sprache der Seite>"
description: "<Kurze Beschreibung des Inhalts für Vorschau/Suchmaschinen/Links>"
---
```

Soweit möglich sollen Informationen mit einer Quelle belegt werden:

```
Diese Information soll belegt werden. [^1]

... Am Ende der Seite...

[^1]: [Meine Quellenwebsite](https://www.bahn.de)
```

### Bahngesellschaft

Beim Bearbeiten einer Bahngesellschaft sind zusätzlich folgende Metadaten zu beachten:

```
country:
  - "<Name des Landes wo der Betreiber fährt in Englisch 1>"
  - "<Name des Landes wo der Betreiber fährt in Englisch 2>"
```

Die zusätzlichen Metadaten sind wichtig für die Zuordnung zwischen Betreiber <-> Land und zur automatischen Menügenerierung.

### Land

Beim Bearbeiten eines Landes sind zusätzlich folgende Metadaten als Gegenstück zur Bahngesellschaft zu beachten:

```
country: "<Name des Landes in Englisch>"
```

Die zusätzlichen Metadaten sind wichtig für die Zuordnung zwischen Betreiber <-> Land und zur automatischen Menügenerierung.

### Spezialformatierungen

Bestimmte Formatierungen können nativ nicht mit Markdown realisiert werden und erfordern benutzerdefinierte HTML Formatierungen. Einige Anwendungsfälle sind bereits als eigene FIP Vorlagen definiert:

#### Informationen ausklappen

Um Informationen nicht direkt anzuzeigen, sondern ausklappbar zu gestalen, kann der `expander` Shortcode verwendet werden.

```
{{% expander "<Überschrift>" <expander-gruppe> %}}
<Ausgeklappter Text>
{{% /expander %}}
```

Die expander-Gruppe dient zur Gruppierung mehrerer Expander. Es kann immer nur ein Expander pro Gruppe geöffnet sein. Wenn mehrere Expander in einer Gruppe vorhanden sind, wird der zuletzt geöffnete Expander geschlossen, wenn ein neuer Expander geöffnet wird.

Beispiel:  
![Informationen ausklappen](images/expander.png)

#### Texthervorhebungen

Um bestimmte Informationen hervorzuheben oder zu kennzeichnen kann der Shortcode `highlight` verwendet werden. Dabei sind die Hervorhebungsoptionen `tip`, `inofficial` und `important` verfügbar:

```
{{%  highlight "<Hervorhebungsoption>" %}}
<hervorgehobener Text>
{{%  /highlight %}}
```

Beispiel:  
![hervorgehobener Text](images/highlight.png)

Zusätzlich sind weitere [vordefinierte Shortcodes](https://gohugo.io/content-management/shortcodes/) verfügbar.
Weitere eigene Spezialformatierungen können mithilfe von [HUGO Shortcodes](https://gohugo.io/templates/shortcode/) erstellt werden.

## Neue Länder/Bahngesellschaften hinzufügen

Beim Hinzufügen von neuen Inhalt muss zunächst ein neuer Ordner für das Land oder die Bahngesellschaft angelegt werden ([Siehe Ordnerstruktur](#ordnerstruktur)). Anschließend kann für die Erstellung der Informationen die Vorlagen aus dem Ordner `/archetypes/` genutzt werden. Dabei sollte auch das Ausfüllen der erforderlichen Metadaten beachtet werden. Bei Newsartikel sollte auch das passende Vorschaubild als `.webp` hinterlegt werden.

Als Orientierung hilft die Ordnerstruktur und der Blick in bestehende Länder und Bahngesellschaften.

## Technische Anpassungen

Der FIPGuide nutzt HUGO als Website Generator. Für tiefergreifende Anpassungen und Formatierungen empfehlen wir die [offizielle Dokumentation](https://gohugo.io/documentation/) oder einen der vielen weiteren Anleitungen im Internet.

## FAQ - Häufige Fragen

### Wie kann ein Zeilenumbruch erzeugt werden?

<details>
<summary>Antwort</summary>

Ein Zeilenumbruch wird erzeugt, indem das Ende der Zeile mit ` \` abgeschlossen wird. Bitte keine doppelten Leerzeichen verwenden. Dies ist zwar gültiges Markdown, macht den Text im Editor jedoch weniger lesbar.

</details>
